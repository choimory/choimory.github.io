---
title: "PostgreSQL 클러스터"
date: 2026-12-12T00:00:00
toc: true
mermaid: true
categories: ["DB"]
tags: ["Postgres"]
---

## 개요

PostgreSQL에서 "클러스터"라는 말은 두 가지 뜻으로 쓰입니다.

- "Database Cluster": PostgreSQL 공식 용어입니다. 하나의 서버 인스턴스(postmaster)가 관리하는 데이터베이스들의 묶음과, 그 데이터가 저장된 디렉터리(PGDATA)를 가리킵니다.
- "HA/확장 클러스터": 실무에서 쓰는 뜻입니다. 여러 PostgreSQL 노드를 복제로 묶어 고가용성(HA), 읽기 분산, 수평 확장을 이루는 구성을 말합니다.

이 문서는 먼저 공식 용어인 Database Cluster를 짚고, 이어서 복제 방식, HA 구성, 확장 방식, 대표 도구 순서로 설명합니다.

---

## Database Cluster (공식 용어)

### 정의

`initdb`로 초기화한 하나의 데이터 디렉터리와, 그 디렉터리를 관리하는 하나의 서버 프로세스를 Database Cluster라고 부릅니다.
하나의 클러스터 안에 여러 데이터베이스(`postgres`, `template0`, `template1`, 사용자 DB 등)가 들어갑니다.

```mermaid
graph TD
    A[PostgreSQL 인스턴스<br/>postmaster, 포트 5432] --> B[Database Cluster<br/>PGDATA 디렉터리]
    B --> C[postgres DB]
    B --> D[template0]
    B --> E[template1]
    B --> F[app_db]
    F --> G[schema: public]
    F --> H[schema: sales]
    B -.공유 객체.-> I[Roles / Tablespaces]
```

### 클러스터 수준에서 공유되는 것

#### 전역 객체

- 롤(Role, 사용자/그룹)
- 테이블스페이스
- 이 객체들은 `pg_authid`, `pg_tablespace` 같은 공유 카탈로그에 저장됩니다.

#### 공유 자원

- WAL(Write-Ahead Log): 클러스터 전체에서 하나의 WAL 스트림을 씁니다.
- shared_buffers, 백그라운드 프로세스(checkpointer, walwriter, autovacuum 등)
- `postgresql.conf`, `pg_hba.conf` 설정

#### 이 구조가 중요한 이유

WAL이 클러스터 단위라서 물리 복제도 "특정 DB 하나"가 아니라 "클러스터 전체" 단위로 이루어집니다.
DB 하나만 복제하고 싶다면 논리 복제를 써야 합니다.

### PGDATA 디렉터리 구조

| 경로 | 역할 |
| --- | --- |
| `base/` | 각 데이터베이스의 테이블/인덱스 파일 |
| `global/` | 클러스터 공유 카탈로그 |
| `pg_wal/` | WAL 세그먼트 파일 |
| `pg_xact/` | 트랜잭션 커밋 상태 |
| `postgresql.conf` | 서버 설정 |
| `pg_hba.conf` | 클라이언트 인증 설정 |

---

## 복제 (Replication)

HA 클러스터의 바탕은 복제입니다. PostgreSQL은 크게 물리 복제와 논리 복제를 지원합니다.

### 물리 복제 (Streaming Replication)

#### 동작 원리

Primary가 만든 WAL을 Standby가 실시간으로 받아 그대로 재생(replay)합니다.
결과적으로 Standby는 Primary와 바이트 단위로 같은 복사본이 됩니다.

```mermaid
sequenceDiagram
    participant C as Client
    participant P as Primary
    participant W as walsender
    participant R as walreceiver (Standby)
    participant S as startup (Standby replay)

    C->>P: INSERT / UPDATE
    P->>P: WAL 기록
    P->>W: WAL 전달
    W->>R: WAL 스트리밍
    R->>S: WAL 디스크 기록
    S->>S: WAL 재생 (데이터 반영)
    R-->>W: 수신/반영 위치 응답 (LSN)
```

#### 특징

- 클러스터 전체를 복제하고, 테이블 단위로는 고를 수 없습니다.
- Primary와 Standby의 메이저 버전이 같아야 합니다.
- Standby는 Hot Standby 모드에서 읽기 전용 쿼리를 받을 수 있습니다.
- Replication Slot을 쓰면 Standby가 아직 받지 않은 WAL이 Primary에서 지워지지 않습니다. 대신 Standby가 오래 끊겨 있으면 Primary 디스크가 찰 수 있으니 주의해야 합니다.

#### 동기 vs 비동기

| 구분 | 비동기 (기본값) | 동기 |
| --- | --- | --- |
| 커밋 시점 | Primary 로컬 WAL 기록 후 즉시 | Standby 확인 후 |
| 성능 | 빠름 | 네트워크 왕복만큼 느림 |
| 데이터 유실 | 장애 시 일부 유실 가능 | 유실 없음 (RPO = 0) |
| 설정 | 기본 | `synchronous_standby_names` |

`synchronous_commit` 값(`remote_write`, `on`, `remote_apply`)으로 어디까지 기다릴지를 세밀하게 조절할 수 있습니다.

### 논리 복제 (Logical Replication)

#### 동작 원리

WAL을 디코딩해서 "어떤 테이블의 어떤 행이 바뀌었는지"라는 논리적 변경으로 바꾼 뒤 전달합니다.
Publication(발행)과 Subscription(구독) 모델을 씁니다.

#### 특징

- 테이블 단위로 고를 수 있습니다.
- 메이저 버전이 달라도 됩니다. 그래서 무중단 업그레이드에 자주 쓰입니다.
- 구독 쪽도 쓰기가 가능한 독립 DB입니다.
- DDL은 복제되지 않고, 시퀀스 값도 기본적으로 따라가지 않습니다.

### 물리 vs 논리 비교

| 항목 | 물리 복제 | 논리 복제 |
| --- | --- | --- |
| 단위 | 클러스터 전체 | 테이블 |
| 버전 호환 | 같은 메이저 버전 | 다른 버전 가능 |
| 대상 쓰기 | X (읽기 전용) | O |
| DDL 복제 | O | X |
| 주 용도 | HA, 읽기 분산 | 업그레이드, 부분 동기화, 데이터 통합 |

---

## 고가용성(HA) 클러스터

### 왜 별도 도구가 필요한가

PostgreSQL 자체에는 "Primary가 죽으면 Standby를 자동으로 승격"하는 기능이 없습니다.
복제는 제공하지만, 장애 감지, 리더 선출, 승격, 클라이언트 라우팅은 외부 도구가 맡아야 합니다.

### HA 클러스터의 구성 요소

```mermaid
graph TB
    App[애플리케이션] --> LB[라우팅 계층<br/>HAProxy / PgBouncer / VIP]
    LB -->|쓰기| P[(Primary)]
    LB -->|읽기| S1[(Standby 1)]
    LB -->|읽기| S2[(Standby 2)]
    P -->|WAL Streaming| S1
    P -->|WAL Streaming| S2

    subgraph 합의 저장소
        E1[etcd]
        E2[etcd]
        E3[etcd]
    end

    PA[Patroni] --- P
    PB[Patroni] --- S1
    PC[Patroni] --- S2
    PA <--> E1
    PB <--> E2
    PC <--> E3
```

#### 장애 감지와 리더 선출

각 노드의 에이전트(예: Patroni)가 DCS(분산 합의 저장소: etcd, Consul, ZooKeeper)에 리더 락을 TTL과 함께 잡아 둡니다.
Primary가 락을 갱신하지 못하면 락이 만료되고, 가장 최신 WAL을 가진 Standby가 락을 얻어 승격됩니다.

#### Split-Brain 방지

Primary가 둘이 되는 상황을 "Split-Brain"이라고 합니다. 데이터가 갈라지는 가장 위험한 장애입니다.

- 합의 저장소의 과반수(quorum)를 얻은 쪽만 리더가 될 수 있습니다.
- 락을 잃은 기존 Primary는 스스로 읽기 전용으로 내려가거나 중지됩니다. 필요하면 watchdog으로 강제 종료합니다.

#### 클라이언트 라우팅

장애 조치 후 애플리케이션이 새 Primary를 찾아가야 합니다.

- HAProxy가 Patroni REST API(`/primary`, `/replica`)로 헬스체크해서 라우팅합니다.
- 가상 IP(VIP)를 새 Primary로 옮기는 방식도 있습니다.
- libpq의 멀티 호스트 연결 문자열에 `target_session_attrs=read-write`를 주는 방식도 있습니다.

#### 노드 재합류

죽었던 이전 Primary는 새 Primary와 타임라인이 갈라졌을 수 있습니다.
`pg_rewind`로 갈라진 부분을 되감은 뒤 Standby로 다시 붙입니다.

### Failover 흐름

```mermaid
stateDiagram-v2
    [*] --> 정상
    정상 --> 장애감지: Primary 리더 락 갱신 실패
    장애감지 --> 리더선출: TTL 만료
    리더선출 --> 승격: 가장 앞선 Standby 선택
    승격 --> 라우팅전환: HAProxy/VIP 갱신
    라우팅전환 --> 정상
    정상 --> 재합류: 기존 Primary 복구
    재합류 --> 정상: pg_rewind 후 Standby로 합류
```

---

## 수평 확장 (Scale-out)

### 읽기 확장

Standby를 늘리고 읽기 쿼리를 분산합니다. 가장 간단한 확장 방법입니다.
다만 비동기 복제 지연(replication lag) 때문에 방금 쓴 데이터가 Standby에서 안 보일 수 있습니다. 이른바 "Read-your-writes" 문제입니다.

### 쓰기 확장 (샤딩)

PostgreSQL 단일 Primary는 쓰기 처리량에 한계가 있습니다. 쓰기를 확장하려면 샤딩이 필요합니다.

#### Citus

PostgreSQL 확장(extension)으로 동작하는 분산 DB입니다.
코디네이터 노드가 쿼리를 받아 분산 키 기준으로 워커 노드들에 나눠 보냅니다.

```mermaid
graph TD
    C[Client] --> CO[Coordinator]
    CO --> W1[Worker 1<br/>shard 1, 3]
    CO --> W2[Worker 2<br/>shard 2, 4]
    CO --> W3[Worker 3<br/>shard 5, 6]
```

#### 기타 방식

- 애플리케이션 레벨 샤딩: 앱이 직접 샤드를 고릅니다.
- postgres_fdw 기반 파티셔닝: 파티션을 원격 서버 테이블로 둡니다.

### 멀티 마스터

여러 노드에서 동시에 쓰는 구성입니다(예: EDB Postgres Distributed, pgEdge 등).
충돌 해결이 복잡하고 일관성 모델에 제약이 생기기 때문에 정말 필요할 때만 검토하는 편입니다.

---

## 대표 도구와 운영 방식

### 도구 비교

| 도구 | 역할 | 특징 |
| --- | --- | --- |
| Patroni | HA 오케스트레이션 | 사실상 표준, etcd/Consul 연동, REST API 제공 |
| repmgr | 복제/Failover 관리 | 가볍고 단순, 합의 저장소 없이도 동작 |
| pg_auto_failover | 자동 Failover | Monitor 노드 기반, 구성 단순 |
| CloudNativePG | Kubernetes Operator | K8s 네이티브, 백업/복구 통합 |
| Zalando / Crunchy Operator | Kubernetes Operator | Patroni 기반 |
| PgBouncer | 커넥션 풀러 | 커넥션 수 절감, HA 앞단에 자주 배치 |
| Pgpool-II | 풀링 + 라우팅 + Failover | 기능이 많지만 구성이 복잡 |
| Citus | 샤딩 | 쓰기 수평 확장 |

### 관리형 서비스

AWS RDS / Aurora, Google Cloud SQL / AlloyDB, Azure Database for PostgreSQL 같은 관리형 서비스는 위의 HA 구성을 대신 운영해 줍니다.
특히 Aurora와 AlloyDB는 스토리지 계층을 분리하고 공유하는 구조라서, 일반 Streaming Replication과 내부 동작이 다릅니다.

---

## 구성 예시

### Streaming Replication 수동 구성

#### Primary 설정

```
# postgresql.conf
wal_level = replica
max_wal_senders = 10
max_replication_slots = 10
synchronous_standby_names = ''   # 비동기
```

```
# pg_hba.conf
host replication replicator 10.0.0.0/24 scram-sha-256
```

```sql
CREATE ROLE replicator WITH REPLICATION LOGIN PASSWORD 'secret';
SELECT pg_create_physical_replication_slot('standby1_slot');
```

#### Standby 생성

```bash
# -R: standby.signal과 primary_conninfo를 자동 생성
pg_basebackup -h 10.0.0.1 -U replicator -D /var/lib/postgresql/data \
  -X stream -S standby1_slot -R -P
```

#### 상태 확인

```sql
-- Primary에서: 연결된 Standby와 지연 확인
SELECT client_addr, state, sync_state,
       pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn) AS lag_bytes
FROM pg_stat_replication;

-- Standby에서: 복구 모드 여부
SELECT pg_is_in_recovery();
```

### 논리 복제

```sql
-- 발행 측
CREATE PUBLICATION orders_pub FOR TABLE orders, order_items;

-- 구독 측 (같은 테이블 스키마를 미리 만들어 둬야 함)
CREATE SUBSCRIPTION orders_sub
  CONNECTION 'host=10.0.0.1 dbname=shop user=replicator password=secret'
  PUBLICATION orders_pub;
```

### Patroni 설정 (핵심 부분)

```yaml
scope: pg-cluster
name: node1

restapi:
  listen: 0.0.0.0:8008

etcd3:
  hosts: 10.0.0.11:2379,10.0.0.12:2379,10.0.0.13:2379

bootstrap:
  dcs:
    ttl: 30
    loop_wait: 10
    maximum_lag_on_failover: 1048576
    postgresql:
      use_pg_rewind: true

postgresql:
  listen: 0.0.0.0:5432
  data_dir: /var/lib/postgresql/data
```

```bash
patronictl -c /etc/patroni.yml list          # 클러스터 상태
patronictl -c /etc/patroni.yml switchover    # 계획된 Primary 전환
```

### libpq 멀티 호스트 연결

```
postgresql://app@node1:5432,node2:5432,node3:5432/shop?target_session_attrs=read-write
```

---

## 전체 요약

| 구분 | 핵심 내용 |
| --- | --- |
| Database Cluster | 하나의 인스턴스가 관리하는 DB 묶음과 PGDATA. 롤, 테이블스페이스, WAL을 공유 |
| 물리 복제 | WAL을 그대로 재생. 클러스터 전체 단위, 같은 버전, Standby는 읽기 전용 |
| 논리 복제 | 테이블 단위 변경 전달. 버전이 달라도 됨, 업그레이드와 부분 동기화에 활용 |
| 동기/비동기 | 성능과 데이터 유실(RPO) 사이의 트레이드오프 |
| HA | PostgreSQL 자체에는 자동 Failover가 없어 Patroni + etcd + HAProxy 조합이 표준 |
| Split-Brain | 합의 저장소의 과반수와 리더 락 TTL로 방지 |
| 재합류 | `pg_rewind`로 갈라진 타임라인을 정리한 뒤 Standby로 복귀 |
| 읽기 확장 | Standby를 추가. 복제 지연 주의 |
| 쓰기 확장 | Citus 같은 샤딩 필요 |
| K8s 환경 | CloudNativePG 같은 Operator 활용 |

정리하면 PostgreSQL 클러스터 구성은 "복제로 데이터를 복사하고, 외부 도구로 장애 조치와 라우팅을 자동화하고, 필요하면 샤딩으로 쓰기를 확장하는" 세 층으로 볼 수 있습니다.