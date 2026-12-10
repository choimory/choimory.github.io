---
title: "PostgreSQL vs MySQL 주요 차이점"
date: 2026-12-11T00:00:00
toc: true
mermaid: true
categories: ["DB"]
tags: ["Postgres"]
---

## 개요

PostgreSQL과 MySQL은 모두 대표적인 오픈소스 관계형 데이터베이스 관리 시스템(RDBMS)이며, 트랜잭션, 인덱스, 복제, JSON, 파티셔닝 등 대부분의 핵심 기능을 지원합니다.

다만 두 DBMS는 "데이터를 저장하는 방식", "동시성을 처리하는 방식", "SQL 기능의 확장성", "데이터베이스 구조", "운영 및 유지보수 방식"에서 중요한 차이가 있습니다.

- "MySQL": InnoDB 기반의 전형적인 OLTP 서비스, 단순한 CRUD, Primary Key 중심의 데이터 접근에 적합합니다.
- "PostgreSQL": 복잡한 SQL, 다양한 인덱스, JSONB, 엄격한 데이터 모델링, 복합적인 조회 요구사항에 강점이 있습니다.

이는 절대적인 성능 우열이 아니라 각각의 설계 특성과 기능상 강점을 의미합니다.

---

## 1. 주요 차이점 비교표

| 구분 | MySQL | PostgreSQL |
| --- | --- | --- |
| 기본 성격 | 범용 RDBMS, OLTP 중심 활용 | 범용 객체 관계형 DBMS, 높은 확장성 |
| 기본 스토리지 | InnoDB | PostgreSQL 내장 스토리지 |
| DB 구조 | Database ≒ Schema | Database 안에 여러 Schema |
| MVCC | Undo Log 기반 | Tuple Version 기반 |
| 기본 격리 수준 | REPEATABLE READ | READ COMMITTED |
| PK 인덱스 | Clustered Index | 일반적으로 별도 B-tree Index |
| 보조 인덱스 | PK 값을 이용해 레코드 접근 | TID를 이용해 Heap 접근 |
| 인덱스 종류 | 주로 B-tree, FULLTEXT, SPATIAL | B-tree, Hash, GIN, GiST, BRIN 등 |
| 부분 인덱스 | 직접 지원하지 않음 | 지원 |
| JSON | JSON 타입 및 JSON 함수 | JSON, JSONB 및 다양한 연산자 |
| 배열 타입 | 독립적인 배열 타입 없음 | ARRAY 지원 |
| UUID | 주로 BINARY(16), CHAR(36) | UUID 타입 |
| Materialized View | 기본 내장 지원 없음 | 지원 |
| DDL 트랜잭션 | 일반적으로 암묵적 COMMIT | 대부분 트랜잭션으로 제어 가능 |
| UPSERT | ON DUPLICATE KEY UPDATE | ON CONFLICT |
| 복제 | Binary Log 기반 복제 | WAL 기반 물리/논리 복제 |
| 유지보수 | Undo/Purge, 통계, 테이블 관리 | VACUUM, ANALYZE, Bloat 관리 |
| 확장 기능 | 플러그인 및 컴포넌트 | Extension 생태계 |
| 대표 확장 | HeatWave 등 별도 제품/기능 | PostGIS, pgvector 등 |

비교 기준은 MySQL 8.4 LTS(InnoDB)와 PostgreSQL 18 계열이며, 구체적인 기능은 버전에 따라 차이가 있을 수 있습니다.

---

## 2. Database와 Schema 구조 차이

### 2.1 MySQL

MySQL은 일반적인 사용 환경에서 `DATABASE`와 `SCHEMA`를 동일한 개념으로 취급합니다.

```mermaid
flowchart TD
    A["MySQL Server"]
    A --> B["Database: user_db"]
    A --> C["Database: order_db"]
    B --> D["users"]
    B --> E["user_profiles"]
    C --> F["orders"]
    C --> G["order_items"]
```

MySQL에서는 서로 다른 Database를 생성해 논리적인 데이터 영역을 구분합니다.

```sql
CREATE DATABASE user_db;
CREATE DATABASE order_db;

SELECT * FROM user_db.users;
SELECT * FROM order_db.orders;
```

같은 MySQL 인스턴스 내의 다른 Database 테이블을 직접 참조할 수 있습니다.

### 2.2 PostgreSQL

PostgreSQL은 Database와 Schema가 명확하게 분리된 계층 구조입니다.

```mermaid
flowchart TD
    A["PostgreSQL Cluster"]
    A --> B["Database: service_db"]
    A --> C["Database: analytics_db"]
    B --> D["Schema: user"]
    B --> E["Schema: orders"]
    D --> F["users"]
    E --> G["orders"]
    C --> H["Schema: public"]
    H --> I["reports"]
```

PostgreSQL에서는 하나의 Database 안에 여러 Schema를 만들어 논리적으로 구분할 수 있습니다.

```sql
CREATE DATABASE service_db;

-- service_db 접속 후
CREATE SCHEMA "user";
CREATE SCHEMA orders;

SELECT * FROM "user".users;
SELECT * FROM orders.orders;
```

중요한 차이는 PostgreSQL의 서로 다른 Database 간에는 일반적인 SQL로 직접 JOIN할 수 없지만, 동일 Database의 서로 다른 Schema 간에는 JOIN이 가능하다는 점입니다.

### 2.3 MSA 설계 관점

| 설계 방식 | MySQL | PostgreSQL |
| --- | --- | --- |
| 도메인별 논리 분리 | Database | Database 또는 Schema |
| 도메인별 권한 분리 | Database 단위 권한 | Database/Schema 단위 권한 |
| 동일 DBMS 인스턴스 공유 | 가능 | 가능 |
| 완전한 자원 격리 | 별도 인스턴스 필요 | 별도 인스턴스 필요 |

MSA에서 도메인별 독립성이 중요하다면 PostgreSQL에서도 Schema 분리만으로 충분하다고 볼 수 없습니다.

Schema는 논리적인 네임스페이스이지 CPU, 메모리, 장애 또는 트랜잭션을 독립적으로 격리하는 단위가 아니기 때문입니다.

---

## 3. 데이터 저장 구조와 Primary Key

두 DBMS의 가장 중요한 내부 구조 차이 중 하나입니다.

### 3.1 MySQL: Clustered Index

MySQL의 InnoDB는 Primary Key를 기준으로 테이블 데이터를 저장하는 "Clustered Index" 구조를 사용합니다.

```mermaid
flowchart TD
    A["InnoDB Table"]
    A --> B["Clustered Index: Primary Key"]
    A --> C["Secondary Index"]
    B --> D["Leaf Page"]
    D --> E["PK + Row Data"]
    C --> F["Index Key + PK"]
    F --> B
```

특징은 다음과 같습니다.

- Primary Key B-tree의 Leaf Page에 실제 Row 데이터가 저장됩니다.
- PK 기반 조회는 해당 인덱스에서 레코드 데이터를 얻을 수 있습니다.
- Secondary Index는 일반적으로 PK 값을 저장합니다.
- Secondary Index로 검색한 뒤 PK를 통해 다시 조회하는 경우가 있습니다.

따라서 InnoDB에서는 PK 설계가 데이터 접근 성능과 Secondary Index의 저장 공간에 영향을 줍니다.

### 3.2 PostgreSQL: Heap + Index

PostgreSQL은 일반적인 테이블에서 Heap과 Index가 분리되어 있습니다.

```mermaid
flowchart TD
    A["PostgreSQL Table"]
    A --> B["Heap"]
    A --> C["Primary Key Index"]
    A --> D["Secondary Index"]
    C --> E["TID"]
    D --> F["TID"]
    E --> B
    F --> B
```

특징은 다음과 같습니다.

- 실제 Row 데이터는 Heap에 저장됩니다.
- Primary Key도 일반적으로 Unique B-tree 인덱스입니다.
- 인덱스 엔트리는 Heap의 Row 위치를 가리키는 TID를 사용합니다.
- Index Scan 후 Heap에 접근할 수 있습니다.
- 조건이 충족되면 Index Only Scan으로 Heap 접근을 줄일 수 있습니다.

PostgreSQL에서 `CLUSTER` 명령으로 테이블을 인덱스 순서에 따라 물리적으로 재배치할 수 있지만, InnoDB처럼 지속적으로 Clustered Index 구조를 유지하는 방식은 아닙니다.

이러한 구조적 차이 때문에 동일한 PK 조회, Secondary Index 조회라도 실행계획과 I/O 양상이 달라질 수 있습니다.

---

## 4. MVCC와 UPDATE 처리 방식

두 DBMS 모두 MVCC(Multi-Version Concurrency Control)를 지원합니다.

MVCC는 여러 트랜잭션이 동시에 데이터를 읽고 수정할 때, 데이터의 여러 버전을 이용하여 일관된 조회를 제공하는 동시성 제어 기술입니다.

하지만 과거 데이터 버전을 관리하는 위치가 다릅니다.

### 4.1 MySQL: Undo Log 기반

```mermaid
flowchart TD
    A["UPDATE users"]
    A --> B["InnoDB 레코드 변경"]
    A --> C["Undo Log에 이전 버전 정보 기록"]
    D["이전 스냅샷을 읽는 트랜잭션"] --> C
    E["최신 버전을 읽는 트랜잭션"] --> B
    C --> F["불필요한 Undo 기록 Purge"]
```

MySQL의 InnoDB는 변경 전 데이터를 복원하는 데 필요한 정보를 Undo Log에 저장합니다.

- 레코드가 수정되면 현재 버전이 변경됩니다.
- 과거 버전은 Undo Log를 이용하여 재구성합니다.
- 불필요한 Undo 기록은 Purge 과정에서 정리됩니다.
- 장시간 실행되는 트랜잭션은 Undo 정리를 지연시킬 수 있습니다.

### 4.2 PostgreSQL: Tuple Version 기반

```mermaid
flowchart TD
    A["UPDATE users"]
    A --> B["기존 Tuple의 가시성 종료 정보 갱신"]
    A --> C["새로운 Tuple Version 생성"]
    D["이전 스냅샷을 읽는 트랜잭션"] --> B
    E["새 버전을 볼 수 있는 트랜잭션"] --> C
    B --> F["VACUUM으로 Dead Tuple 정리"]
```

PostgreSQL은 UPDATE 시 Heap에 새로운 Row 버전을 생성하는 방식입니다.

- 기존 Tuple은 즉시 제거되지 않습니다.
- 새로운 Tuple이 생성됩니다.
- 트랜잭션 스냅샷에 따라 보이는 Tuple이 달라집니다.
- 더 이상 필요 없는 Tuple은 VACUUM으로 정리합니다.
- 조건을 충족하는 UPDATE는 HOT(Heap-Only Tuple) 최적화로 인덱스 변경을 줄일 수 있습니다.

### 4.3 운영상 차이

| 관점 | MySQL | PostgreSQL |
| --- | --- | --- |
| 과거 버전 관리 | Undo Log | Heap 내 Tuple |
| 불필요한 버전 정리 | Purge | VACUUM |
| 주요 관리 대상 | Undo History, Purge 지연 | Dead Tuple, Table Bloat |
| 장기 트랜잭션 영향 | Undo 정리 지연 | VACUUM 정리 지연 |
| UPDATE 최적화 | InnoDB 내부 레코드 관리 | HOT UPDATE 등 |

따라서 PostgreSQL을 운영할 때는 "Autovacuum 설정과 테이블 팽창(Bloat) 관리"가 중요한 운영 주제입니다.

MySQL에도 Undo History가 계속 증가하는 문제는 존재하지만, PostgreSQL과 내부적인 원인 및 해결 방법은 다릅니다.

---

## 5. 트랜잭션 격리 수준과 Lock

### 5.1 기본 격리 수준

MySQL과 PostgreSQL은 기본 트랜잭션 격리 수준부터 다릅니다.

| 격리 수준 | MySQL InnoDB | PostgreSQL |
| --- | --- | --- |
| READ UNCOMMITTED | 지원 | READ COMMITTED처럼 동작 |
| READ COMMITTED | 지원 | 기본값 |
| REPEATABLE READ | 기본값 | 지원 |
| SERIALIZABLE | 지원 | 지원 |

### 5.2 기본 격리 수준이 미치는 영향

예를 들어 다음 상황을 가정하겠습니다.

```mermaid
sequenceDiagram
    participant A as Transaction A
    participant B as Transaction B
    A->>A: BEGIN
    A->>A: SELECT balance → 100
    B->>B: UPDATE balance = 200
    B->>B: COMMIT
    A->>A: SELECT balance
    Note over A: MySQL RR: 100<br/>PostgreSQL RC: 200
```

일반적인 MVCC 일관 읽기(`SELECT`)를 기준으로 다음과 같은 차이가 발생합니다.

- MySQL의 REPEATABLE READ에서는 동일 트랜잭션의 두 번째 조회에서도 이전 스냅샷의 값인 100을 읽습니다.
- PostgreSQL의 READ COMMITTED에서는 SQL 문장마다 새로운 스냅샷을 사용하기 때문에 두 번째 조회에서 200을 읽을 수 있습니다.

물론 PostgreSQL도 REPEATABLE READ로 설정하면 동일한 트랜잭션 스냅샷을 사용합니다.

### 5.3 Lock 동작 차이

MySQL InnoDB는 다음과 같은 Lock을 사용합니다.

- Record Lock: 개별 인덱스 레코드 잠금
- Gap Lock: 인덱스 레코드 사이의 간격 잠금
- Next-Key Lock: Record Lock과 Gap Lock의 조합
- Insert Intention Lock: 삽입을 위한 잠금 의사 표시

특히 REPEATABLE READ에서 범위 검색을 수반하는 잠금 읽기나 UPDATE가 Next-Key Lock을 사용하면, 예상하지 못한 INSERT 대기가 발생할 수 있습니다.

PostgreSQL은 일반적인 MVCC 읽기와 Row-level Lock 외에 SERIALIZABLE 격리 수준에서 SSI(Serializable Snapshot Isolation)를 사용합니다.

SSI는 직렬화 불가능한 트랜잭션 실행을 감지하여 일부 트랜잭션에 직렬화 실패를 발생시키는 방식입니다.

| 상황 | MySQL | PostgreSQL |
| --- | --- | --- |
| 일반 SELECT | MVCC 기반 | MVCC 기반 |
| 동시 UPDATE | Row Lock 충돌 가능 | Row Lock 충돌 가능 |
| 범위 조건 UPDATE | Gap/Next-Key Lock 주의 | Row Lock과 격리 수준별 동시성 제어 |
| SERIALIZABLE | 강한 잠금 중심의 제어 | SSI 기반 직렬화 검증 |
| 재시도 처리 | Deadlock, Lock Timeout 등 | Deadlock, Serialization Failure 등 |

"PostgreSQL은 Lock이 없다"거나 "MySQL은 모든 읽기에 Lock을 건다"는 설명은 모두 잘못된 이해입니다.

두 DBMS 모두 MVCC를 사용하지만, Lock을 획득하는 조건과 충돌을 해결하는 방법이 다릅니다.

---

## 6. 인덱스 종류와 활용 방식

PostgreSQL의 대표적인 강점 중 하나가 다양한 인덱스 구조입니다.

### 6.1 지원 인덱스 비교

| 인덱스 | MySQL | PostgreSQL |
| --- | --- | --- |
| B-tree | 지원 | 지원 |
| Hash | MEMORY 엔진 등에서 지원 | 지원 |
| GIN | 미지원 | 지원 |
| GiST | 미지원 | 지원 |
| BRIN | 미지원 | 지원 |
| Full-text | FULLTEXT | tsvector + GIN/GiST 등 |
| Spatial | SPATIAL | GiST/SP-GiST 등 |
| Expression Index | 지원 | 지원 |
| Partial Index | 직접 지원하지 않음 | 지원 |
| Composite Index | 지원 | 지원 |

### 6.2 PostgreSQL의 다양한 인덱스

- B-tree: 일반적인 동등 비교, 범위 비교, 정렬에 활용합니다. MySQL과 PostgreSQL에서 가장 기본적인 인덱스입니다.
- GIN (Generalized Inverted Index): JSONB, 배열, 전문 검색처럼 하나의 Row에서 여러 검색 키를 추출할 수 있는 데이터에 적합합니다.
- GiST (Generalized Search Tree): 공간 데이터, 범위 데이터, 근접 검색 등 다양한 검색 연산을 지원하는 인덱스 프레임워크입니다.
- BRIN (Block Range Index): 데이터가 물리적 저장 순서와 높은 상관관계를 가질 때 적은 공간으로 큰 테이블을 조회하는 데 유리합니다.

### 6.3 Partial Index

PostgreSQL에서는 조건을 만족하는 일부 Row만 인덱싱할 수 있습니다.

예를 들어 주문 중 미완료 상태만 자주 검색하는 경우입니다.

```sql
-- PostgreSQL
CREATE INDEX idx_pending_orders
ON orders (created_at)
WHERE status = 'PENDING';
```

전체 주문이 1,000만 건인데 미완료 주문이 10만 건이라면, 해당 조건을 만족하는 데이터만 인덱스에 포함할 수 있습니다.

MySQL은 동일한 형태의 Partial Index를 직접 지원하지 않으므로 복합 인덱스 등 다른 방식으로 접근해야 합니다.

```sql
-- MySQL
CREATE INDEX idx_orders_status_created
ON orders (status, created_at);
```

두 인덱스는 같은 구조가 아니며 저장 공간, 유지보수 비용, 활용 가능한 쿼리에서 차이가 발생합니다.

이처럼 PostgreSQL은 단순히 인덱스 종류가 많은 것을 넘어, 데이터의 특성과 조회 조건에 따라 더 다양한 인덱스 전략을 선택할 수 있습니다.

---

## 7. JSON과 데이터 타입

### 7.1 JSON 저장 방식

MySQL은 네이티브 JSON 타입을 제공하고, PostgreSQL은 JSON과 JSONB 두 가지 타입을 제공합니다.

| 비교 | MySQL JSON | PostgreSQL JSON | PostgreSQL JSONB |
| --- | --- | --- | --- |
| 저장 방식 | 내부 바이너리 표현 | 입력 텍스트 보존 | 분해된 바이너리 표현 |
| 키 순서 보존 | 보장하지 않음 | 보존 | 보존하지 않음 |
| 중복 키 보존 | 보존하지 않음 | 보존 | 마지막 값만 유지 |
| 검색 연산 | JSON 함수 및 연산자 | JSON 연산자 | 풍부한 연산자 |
| 인덱싱 | 표현식/생성 컬럼, 배열용 다중값 인덱스 등 | 표현식 인덱스 등 | GIN, 표현식 인덱스 등 |

PostgreSQL의 JSONB는 JSON 데이터를 검색하거나 특정 필드의 포함 여부를 확인하는 경우에 특히 유용합니다.

```sql
-- PostgreSQL
CREATE INDEX idx_metadata
ON products USING GIN (metadata);

SELECT *
FROM products
WHERE metadata @> '{"color": "red"}';
```

MySQL도 JSON 경로 기반 조회와 표현식 인덱싱을 지원하지만, PostgreSQL JSONB의 범용적인 GIN 인덱싱과는 접근 방식이 다릅니다.

### 7.2 기타 데이터 타입 차이

PostgreSQL은 상대적으로 풍부한 네이티브 타입과 사용자 정의 타입 기능을 제공합니다.

| 데이터 종류 | MySQL | PostgreSQL |
| --- | --- | --- |
| UUID | CHAR/BINARY 활용 | UUID |
| 배열 | JSON 배열 등 활용 | ARRAY |
| Boolean | BOOL/BOOLEAN은 TINYINT(1) 별칭 | BOOLEAN 독립 타입 |
| 네트워크 주소 | 문자열/BINARY 등 활용 | INET, CIDR |
| 시간대 포함 시각 | TIMESTAMP (세션 시간대 변환) | TIMESTAMPTZ |
| 사용자 정의 타입 | ENUM, SET 등 | ENUM, DOMAIN, COMPOSITE |
| 범위 타입 | 별도 모델링 | RANGE, MULTIRANGE |

주의할 점은 MySQL의 `TIMESTAMP`와 PostgreSQL의 `TIMESTAMPTZ`가 모두 시간대와 관련된 동작을 제공하더라도 저장 범위, 정밀도, SQL 의미가 완전히 같은 것은 아니라는 점입니다.

---

## 8. SQL 기능과 복잡한 쿼리

과거에는 PostgreSQL이 SQL 표준 기능에서 훨씬 앞서 있다는 평가가 많았지만, 최신 MySQL도 CTE, Window Function, Recursive CTE, JSON 함수 등을 지원합니다.

따라서 "MySQL은 복잡한 SQL을 지원하지 않는다"는 설명은 맞지 않습니다.

다만 PostgreSQL은 SQL 확장성 및 일부 고급 기능에서 여전히 장점이 있습니다.

| 기능 | MySQL | PostgreSQL |
| --- | --- | --- |
| CTE (`WITH`) | 지원 | 지원 |
| Recursive CTE | 지원 | 지원 |
| Window Function | 지원 | 지원 |
| LATERAL | 지원 | 지원 |
| FULL OUTER JOIN | 직접 지원하지 않음 | 지원 |
| RETURNING | 일반적인 DML RETURNING 미지원 | INSERT/UPDATE/DELETE 등 지원 |
| Materialized View | 직접 지원하지 않음 | 지원 |
| GROUPING SETS / ROLLUP / CUBE | ROLLUP 중심 | 지원 |
| 사용자 정의 함수 | 지원 | 다양한 언어 및 확장 기능 지원 |

### Materialized View 차이

PostgreSQL은 쿼리 결과를 물리적으로 저장하는 Materialized View를 지원합니다.

```mermaid
flowchart TD
    A["orders"] --> C["집계 SQL"]
    B["order_items"] --> C
    C --> D["Materialized View"]
    D --> E["통계 조회"]
    F["REFRESH"] --> D
```

일반 View는 조회 시 정의된 SQL이 실행되는 반면, Materialized View는 미리 계산해 저장한 결과를 조회합니다.

다만 원본 테이블이 변경되어도 PostgreSQL의 Materialized View는 자동 갱신되지 않으며, 별도의 REFRESH 작업이 필요합니다.

MySQL에서는 보통 집계 테이블을 직접 관리하거나 별도의 데이터 처리 시스템을 활용하여 유사한 구조를 구현합니다.

---

## 9. DDL과 트랜잭션 처리

운영 및 배포 과정에서 매우 중요한 차이입니다.

### 9.1 MySQL의 DDL

MySQL은 많은 DDL 문장이 암묵적 COMMIT을 발생시킵니다.

```sql
START TRANSACTION;

INSERT INTO users (name)
VALUES ('Kim');

CREATE TABLE test_table (
    id BIGINT PRIMARY KEY
);

ROLLBACK;
```

위 코드에서 `ROLLBACK`을 실행해도 앞서 실행한 `INSERT`는 이미 COMMIT되었을 수 있습니다.

MySQL 8.0 이후에는 Atomic DDL을 지원하지만, 여기서 Atomic은 개별 DDL 명령의 원자적 실행과 복구를 의미하며, 여러 DDL/DML을 하나의 사용자 트랜잭션으로 묶어 ROLLBACK할 수 있다는 의미가 아닙니다.

### 9.2 PostgreSQL의 DDL

PostgreSQL은 대부분의 DDL을 일반 트랜잭션에서 실행하고 ROLLBACK할 수 있습니다.

```sql
BEGIN;

INSERT INTO users (name)
VALUES ('Kim');

CREATE TABLE test_table (
    id BIGINT PRIMARY KEY
);

ROLLBACK;
```

위 트랜잭션의 INSERT와 CREATE TABLE 모두 취소할 수 있습니다.

단, `CREATE DATABASE`, `VACUUM`, 일부 동시성 관련 인덱스 명령 등 트랜잭션 블록 내에서 실행할 수 없는 명령도 있습니다.

### 9.3 실무 영향

Flyway나 Liquibase와 같은 DB Migration 도구를 활용하는 경우 다음을 고려해야 합니다.

- PostgreSQL: 트랜잭션으로 실행 가능한 마이그레이션은 실패 시 일괄 롤백하기 상대적으로 유리합니다.
- MySQL: DDL 실패 전후의 상태를 확인하고 복구 절차를 별도로 고려해야 하는 경우가 많습니다.

따라서 배포 자동화 관점에서도 DDL 트랜잭션 차이는 중요한 선택 요소입니다.

---

## 10. Replication과 고가용성 구성

두 DBMS 모두 Primary-Replica 구조를 지원하지만, 데이터 변경 사항을 전달하는 방식에 차이가 있습니다.

### 10.1 MySQL Replication

MySQL은 Binary Log(Binlog)를 중심으로 복제를 구성합니다.

```mermaid
flowchart TD
    A["Application"]
    A --> B["MySQL Primary"]
    B --> C["Binary Log"]
    C --> D["MySQL Replica 1"]
    C --> E["MySQL Replica 2"]
    F["Read Request"] --> D
    F --> E
```

- Binary Log에는 데이터 변경 이벤트가 기록됩니다.
- Replica는 변경 이벤트를 받아 자신의 데이터에 적용합니다.
- 일반적인 복제는 비동기식으로 구성됩니다.
- GTID를 사용하여 복제 위치와 트랜잭션을 추적할 수 있습니다.
- Group Replication, InnoDB Cluster 등의 고가용성 솔루션도 제공합니다.

### 10.2 PostgreSQL Replication

PostgreSQL은 WAL(Write-Ahead Log)을 기반으로 복제를 구성합니다.

```mermaid
flowchart TD
    A["Application"]
    A --> B["PostgreSQL Primary"]
    B --> C["WAL"]
    C --> D["Physical Replication"]
    C --> E["Logical Replication"]
    D --> F["Standby 1"]
    D --> G["Standby 2"]
    E --> H["Subscriber"]
```

PostgreSQL에는 대표적으로 두 종류의 복제가 있습니다.

| 구분 | Physical Replication | Logical Replication |
| --- | --- | --- |
| 복제 대상 | 물리적 데이터 변경 | 논리적 데이터 변경 |
| 복제 범위 | 기본적으로 클러스터 전체 | 선택한 테이블 등 |
| 주요 용도 | Standby, HA, Read Replica | 선택적 데이터 복제, 데이터 통합 |
| 저장 구조 | 물리적으로 동일한 구조 기반 | 논리적 변경 적용 |

PostgreSQL에서 Physical Replication은 WAL에 기록된 변경 사항을 Standby에 재생하는 방식입니다.

Logical Replication은 Publication과 Subscription을 통해 선택한 테이블의 변경 사항을 전달할 수 있습니다.

PostgreSQL에도 동기 복제가 있으며, MySQL에도 다양한 고가용성 및 복제 방식이 있으므로 둘 중 하나가 무조건 고가용성에 더 유리하다고 단정할 수는 없습니다.

---

## 11. 실행계획과 쿼리 최적화

두 DBMS 모두 비용 기반 옵티마이저(Cost-Based Optimizer)를 사용합니다.

실행계획을 확인하는 방법에도 차이가 있습니다.

### 11.1 MySQL

MySQL에서는 `EXPLAIN`과 `EXPLAIN ANALYZE`를 활용합니다.

```sql
EXPLAIN ANALYZE
SELECT *
FROM orders
WHERE user_id = 100;
```

주로 다음을 확인합니다.

- Index 사용 여부
- 접근 방식
- JOIN 순서
- 예상 Rows
- 실제 실행 시간
- 정렬 및 임시 테이블 사용 여부

### 11.2 PostgreSQL

PostgreSQL도 `EXPLAIN ANALYZE`를 사용하지만, 버퍼 접근 정보 등을 함께 확인하는 경우가 많습니다.

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM orders
WHERE user_id = 100;
```

PostgreSQL은 다음과 같은 다양한 Scan 유형을 제공합니다.

| 실행계획 | 의미 |
| --- | --- |
| Seq Scan | 테이블 순차 스캔 |
| Index Scan | 인덱스 탐색 후 Heap 접근 |
| Index Only Scan | 조건에 따라 Heap 접근을 생략 |
| Bitmap Index Scan | 조건에 맞는 위치 정보를 Bitmap으로 생성 |
| Bitmap Heap Scan | Bitmap을 이용하여 Heap 접근 |

PostgreSQL의 실행계획에는 `cost`, `rows`, `width`, `actual time`, `loops`, `Buffers` 등의 정보가 나타납니다.

MySQL과 PostgreSQL은 같은 SQL이라도 통계 수집 방식, 저장 구조, 인덱스 기능, 비용 추정 방식이 달라 서로 다른 실행계획을 선택할 수 있습니다.

따라서 DBMS를 변경한다면 기존 인덱스 설계를 그대로 유지하는 것보다 핵심 SQL에 대해 실행계획을 다시 검토하는 것이 좋습니다.

---

## 12. 성능 차이와 적합한 워크로드

"PostgreSQL이 MySQL보다 빠르다" 또는 "MySQL이 PostgreSQL보다 빠르다"는 일반화는 정확하지 않습니다.

성능은 워크로드, 쿼리 구조, 데이터 분포, 인덱스 구성, 동시 요청 수, 하드웨어 등에 따라 달라집니다.

다만 아키텍처에 따라 유리한 상황은 존재합니다.

| 워크로드 | MySQL | PostgreSQL |
| --- | --- | --- |
| PK 중심 단순 CRUD | 강점 | 우수 |
| 대량 INSERT | 우수 | 우수, COPY 활용 가능 |
| 복잡한 JOIN 및 집계 | 지원 | 다양한 SQL 및 실행계획 활용 |
| JSON 내부 조건 검색 | 지원 | JSONB + GIN 강점 |
| 공간 데이터 처리 | 지원 | PostGIS 확장 강점 |
| 대규모 시계열 데이터 | 가능 | BRIN, 파티셔닝, 확장 활용 |
| 높은 UPDATE 빈도 | Undo/Purge 관리 중요 | HOT/VACUUM 관리 중요 |
| 복잡한 데이터 무결성 | 지원 | 다양한 제약조건 및 타입 활용 |

성능을 비교할 때는 실제 워크로드의 지표를 기준으로 평가해야 합니다.

비교해야 할 주요 지표는 TPS(초당 트랜잭션 수), p95/p99 응답 시간, CPU 사용률, I/O, Lock 대기, 디스크 사용량, 복제 지연 등입니다. 테스트 환경과 SQL이 같지 않으면 수치 비교가 의미 없을 수 있습니다.

---

## 13. 운영 및 유지보수 차이

운영 관점에서는 PostgreSQL의 VACUUM과 MySQL InnoDB의 Undo/Purge 메커니즘을 이해하는 것이 중요합니다.

| 관리 항목 | MySQL | PostgreSQL |
| --- | --- | --- |
| 통계 갱신 | ANALYZE TABLE | ANALYZE |
| 불필요한 버전 정리 | InnoDB Purge | VACUUM / Autovacuum |
| 테이블 공간 회수 | OPTIMIZE TABLE 등 | VACUUM FULL, 재작성 등 |
| 복제 지연 | Replica Lag | WAL Replay Lag |
| 주요 로그 | Binary Log, Redo Log, Undo Log | WAL |
| 커넥션 관리 | Thread 기반 연결 처리 | Backend Process 기반 |
| 모니터링 | Performance Schema 등 | pg_stat 계열 뷰 |

PostgreSQL은 연결마다 기본적으로 Backend Process를 생성하므로 연결 수가 많을 때 PgBouncer 등의 Connection Pooler를 도입하기도 합니다.

MySQL도 커넥션 수가 증가하면 스레드, 메모리, 스케줄링 비용이 발생하므로 애플리케이션 수준의 Connection Pool을 적절히 구성해야 합니다.

운영 관점의 차이는 단순히 유지보수 명령어가 다르다는 의미가 아니라, "데이터 변경에 따른 내부 자원 소비와 정리 작업의 특성이 다르다"는 점에 있습니다.

---

## 14. Spring Boot / JPA 관점

Spring Boot와 JPA를 사용하는 경우 두 DBMS 모두 기본적인 CRUD 개발 경험은 상당히 비슷합니다.

다만 실제 운영 단계에서는 다음과 같은 차이를 고려해야 합니다.

### 14.1 ID 생성 전략

MySQL에서는 `AUTO_INCREMENT` 기반 IDENTITY 전략을 흔히 사용합니다.

```java
@Id
@GeneratedValue(strategy = GenerationType.IDENTITY)
private Long id;
```

PostgreSQL에서는 IDENTITY 외에도 Sequence를 활용할 수 있습니다.

```java
@Id
@GeneratedValue(strategy = GenerationType.SEQUENCE)
private Long id;
```

Hibernate에서 IDENTITY 방식은 INSERT 전에 식별자를 얻기 어렵기 때문에 JDBC INSERT Batching에 제약이 발생할 수 있습니다.

반면 Sequence 전략은 INSERT 전에 ID를 확보할 수 있어 배치 최적화에 유리할 수 있습니다.

단, PostgreSQL이라고 반드시 Sequence를 사용해야 하는 것은 아니며, MySQL 역시 애플리케이션에서 식별자를 미리 생성하는 전략을 사용할 수 있습니다.

### 14.2 Native Query와 데이터 타입

JPA의 JPQL로 표현하지 못하는 DBMS 고유 기능을 사용할 때 차이가 나타납니다.

PostgreSQL에서는 다음 기능을 활용할 수 있습니다.

- JSONB 연산자
- 배열 타입
- PostgreSQL 특화 SQL
- PostGIS 공간 연산
- `ON CONFLICT`

MySQL에서는 다음 기능을 활용할 수 있습니다.

- JSON 함수
- `ON DUPLICATE KEY UPDATE`
- MySQL 고유 함수
- 특정 InnoDB 최적화 기능

이러한 기능을 Native Query에 직접 사용한다면 향후 DBMS 전환 비용이 증가할 수 있습니다.

### 14.3 실무에서 주의할 점

Spring Boot/JPA 기반 서비스에서 DBMS를 변경할 때는 다음을 반드시 검토해야 합니다.

1. Hibernate Dialect 및 JDBC 드라이버
2. ID 생성 전략과 Batch INSERT
3. 기본 트랜잭션 격리 수준
4. Native Query 호환성
5. 날짜 및 시간 타입
6. 인덱스와 실행계획
7. DDL Migration
8. 대소문자 및 Collation 처리

---

## 15. 실제 서비스에서 무엇을 선택해야 할까?

아래는 일반적인 기술적 특성에 근거한 선택 가이드이며, 서비스 유형만으로 DBMS가 결정되는 것은 아닙니다.

| 서비스 유형 | 고려할 DBMS | 주요 이유 |
| --- | --- | --- |
| 일반적인 커머스 백엔드 | 둘 다 | 트랜잭션과 CRUD 중심 |
| 회원 및 인증 서비스 | 둘 다 | PK/Unique 조회 중심 |
| 주문 및 결제 서비스 | 둘 다 | 트랜잭션 일관성과 운영 안정성 |
| 복잡한 검색 조건의 서비스 | PostgreSQL 우선 검토 | Partial Index, GIN 등 |
| JSON 중심 데이터 모델 | PostgreSQL 우선 검토 | JSONB와 인덱스 |
| GIS / 위치 기반 서비스 | PostgreSQL + PostGIS | 공간 데이터 처리 |
| 복잡한 집계 서비스 | PostgreSQL 우선 검토 | SQL 기능과 다양한 실행계획 |
| 기존 MySQL 기반 서비스 | MySQL 유지 검토 | 운영 경험 및 마이그레이션 비용 |

특히 MSA 환경에서는 도메인 특성에 따라 다른 DBMS를 선택하는 Polyglot Persistence 전략도 가능합니다.

```mermaid
flowchart TD
    A["API Gateway"] --> B["User Service"]
    A --> C["Order Service"]
    A --> D["Search Service"]
    B --> E[("MySQL")]
    C --> F[("MySQL")]
    D --> G[("PostgreSQL")]
```

다만 단순히 PostgreSQL이 복잡한 쿼리에 유리하다는 이유만으로 서비스별 DBMS를 다르게 선택할 필요는 없습니다.

DBMS가 다양해지면 백업, 모니터링, 장애 대응, 마이그레이션, 개발자 역량 관리 비용도 증가하기 때문입니다.

초기에는 팀이 잘 다룰 수 있는 DBMS를 표준으로 사용하고, 특정 도메인에서 명확한 기술적 요구가 발생했을 때 다른 DBMS를 도입하는 것이 일반적으로 합리적입니다.

---

## 전체 요약

PostgreSQL과 MySQL의 핵심 차이를 중요도에 따라 정리하면 다음과 같습니다.

| 우선순위 | 핵심 차이 | 실무 영향 |
| --- | --- | --- |
| 1 | Clustered Index vs Heap | PK 조회, Secondary Index 접근 방식 |
| 2 | Undo 기반 MVCC vs Tuple 기반 MVCC | UPDATE 처리와 유지보수 |
| 3 | 기본 격리 수준 차이 | 트랜잭션의 조회 결과와 동시성 |
| 4 | Database / Schema 계층 | MSA의 데이터 분리 전략 |
| 5 | 인덱스 기능 차이 | 복잡한 검색의 최적화 전략 |
| 6 | JSONB 및 확장 타입 | 유연한 데이터 모델링 |
| 7 | DDL 트랜잭션 지원 | 스키마 마이그레이션 안정성 |
| 8 | Binary Log vs WAL | 복제 및 장애 복구 설계 |
| 9 | SQL 및 확장 기능 | 복잡한 SQL과 특수 워크로드 |
| 10 | 운영 메커니즘 | VACUUM/Purge, 모니터링 및 튜닝 |

결론적으로, MySQL은 InnoDB 기반의 일반적인 트랜잭션 서비스에 충분히 강력한 DBMS이며, PostgreSQL은 여기에 더해 복잡한 데이터 모델링, 다양한 인덱스, 풍부한 SQL 기능 및 확장성이 요구되는 환경에서 매력적인 선택지입니다.

백엔드 개발자 관점에서 가장 먼저 깊이 있게 이해할 차이는 "저장 구조", "MVCC", "트랜잭션 격리 수준", "인덱스" 네 가지입니다. 이 차이들이 실제 쿼리 성능과 동시성 문제에 직접적인 영향을 주기 때문입니다.