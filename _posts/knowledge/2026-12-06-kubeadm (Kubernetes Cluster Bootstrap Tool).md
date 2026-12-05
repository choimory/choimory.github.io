---
title: "kubeadm (Kubernetes Cluster Bootstrap Tool)"
date: 2026-12-06T00:00:00
toc: true
mermaid: true
categories: ["DevOps"]
tags: ["Kubernetes", "kubeadm"]
---

## 개요

kubeadm은 Kubernetes 클러스터를 구축하고 초기화하기 위한 Kubernetes 공식 CLI 도구입니다.

Kubernetes 클러스터를 직접 구축하려면 API Server, etcd, Scheduler, Controller Manager, TLS 인증서, kubelet 등 다양한 구성 요소를 설치하고 서로 연동해야 합니다.

kubeadm은 이러한 복잡한 초기 구성 과정을 표준화하고 자동화하는 역할을 수행합니다.

대표적으로 다음과 같은 기능을 제공합니다.

- Kubernetes Control Plane 초기화
- Worker Node 및 Control Plane Node 가입
- TLS 인증서 생성 및 관리
- Bootstrap Token 관리
- Kubernetes 클러스터 업그레이드
- 클러스터 구성 초기화 및 제거

다만 kubeadm은 Kubernetes 클러스터를 구축하기 위한 도구이지, 인프라 프로비저닝부터 운영까지 모두 담당하는 도구는 아닙니다.

---

## 1. kubeadm의 역할

### 1.1 Kubernetes 클러스터 구축 구조

```mermaid
flowchart TD
    A[kubeadm] -->|init| CP
    subgraph CP[Control Plane Node]
        B[API Server]
        C[etcd]
        D[Scheduler]
        E[Controller Manager]
    end
    CP -->|join| W1
    CP -->|join| W2
    subgraph W1[Worker Node 1]
        F[kubelet]
        G[Container Runtime]
    end
    subgraph W2[Worker Node 2]
        H[kubelet]
        I[Container Runtime]
    end
```

kubeadm을 이용한 Kubernetes 클러스터 초기화 및 노드 가입

kubeadm은 Control Plane의 구성 요소를 초기화하고, 다른 노드들이 해당 클러스터에 가입할 수 있도록 구성합니다.

클러스터가 구축된 이후에는 kubeadm이 상시 실행되면서 클러스터를 제어하는 것이 아닙니다.

실제 클러스터 운영은 API Server, Controller Manager, Scheduler, kubelet 등의 구성 요소가 담당합니다.

즉, kubeadm은 클러스터 운영 데몬이 아닌 Bootstrap 도구입니다.

### 1.2 kubeadm, kubelet, kubectl의 차이

Kubernetes를 직접 구축할 때 일반적으로 세 가지 도구를 함께 설치합니다.

| 구성 요소 | 역할 | 실행 형태 |
| --- | --- | --- |
| kubeadm | 클러스터 구축 및 초기화 | CLI |
| kubelet | 노드 및 Pod 실행 관리 | 상시 실행 데몬 |
| kubectl | Kubernetes API를 통한 리소스 관리 | CLI |

```mermaid
flowchart TD
    A["kubeadm<br/>클러스터 구축"] --> C[Kubernetes API Server]
    B["kubectl<br/>리소스 관리"] --> C
    C <--> D["kubelet<br/>Pod 및 컨테이너 관리"]
```

- kubeadm: Kubernetes 클러스터를 만드는 도구입니다.
- kubelet: Kubernetes 노드를 동작시키는 도구입니다.
- kubectl: 만들어진 Kubernetes 클러스터를 사용하는 도구입니다.

---

## 2. kubeadm이 관리하는 범위

kubeadm은 Kubernetes 클러스터 구축에 필요한 최소한의 구성 요소를 구성하는 것을 목적으로 합니다.

| 구성 요소 | kubeadm 관리 여부 |
| --- | --- |
| kube-apiserver | O |
| kube-controller-manager | O |
| kube-scheduler | O |
| etcd | O (기본 구성 기준) |
| CoreDNS | O |
| kube-proxy | O |
| TLS 인증서 | O |
| Bootstrap Token | O |
| kubelet 설정 | O |
| kubelet 패키지 설치 | X |
| Container Runtime 설치 | X |
| CNI 설치 | X |
| CSI 설치 | X |
| Ingress Controller 설치 | X |
| 물리 서버 및 VM 프로비저닝 | X |
| 운영체제 설정 | X |

따라서 kubeadm을 사용하기 전에는 운영체제, 컨테이너 런타임 등의 실행 환경을 직접 준비해야 하며, 클러스터 초기화 이후에는 CNI 등의 추가 구성 요소를 설치해야 합니다.

```mermaid
flowchart TD
    A["인프라 프로비저닝<br/>Terraform · VM · Bare Metal"] --> B["노드 실행 환경 구성<br/>Linux · containerd · kubelet"]
    B --> C["Kubernetes Bootstrap<br/>Control Plane · PKI · Node Join<br/>kubeadm 담당 영역"]
    C --> D["클러스터 확장 및 운영<br/>CNI · CSI · Ingress · Monitoring"]
    style C fill:#326CE5,color:#fff
```

이러한 구조 때문에 kubeadm은 Terraform, Ansible 등의 인프라 자동화 도구와 함께 사용하기도 합니다.

---

## 3. kubeadm의 동작 원리

### 3.1 kubeadm init

`kubeadm init`은 새로운 Kubernetes 클러스터의 첫 번째 Control Plane Node를 초기화하는 명령어입니다.

```mermaid
flowchart TD
    A[kubeadm init] --> B[Preflight Check]
    B --> C[TLS 인증서 생성]
    C --> D[kubeconfig 생성]
    D --> E[kubelet 설정]
    E --> F[Static Pod Manifest 생성]
    F --> G[kubelet이 Control Plane 실행]
    G --> H[API Server 활성화]
    H --> I[Bootstrap Token 및 RBAC 구성]
    I --> J[CoreDNS 및 kube-proxy 구성]
    J --> K[Control Plane 초기화 완료]
```

각 단계의 주요 역할은 다음과 같습니다.

| 단계 | 설명 |
| --- | --- |
| Preflight Check | 포트, 시스템 환경, 런타임 등의 사전 검사 |
| PKI 생성 | 구성 요소 간 통신을 위한 인증서 생성 |
| kubeconfig 생성 | API Server 접근을 위한 인증 설정 |
| kubelet 설정 | 노드의 kubelet 실행 환경 구성 |
| Static Pod 생성 | Control Plane 구성 요소의 Manifest 생성 |
| Control Plane 실행 | kubelet을 통한 Control Plane 구동 |
| Bootstrap 구성 | 다른 노드가 가입할 수 있도록 인증 환경 구성 |
| Addon 구성 | CoreDNS 및 kube-proxy 배포 |

초기화 과정은 여러 Phase로 나누어져 있으며, 필요한 경우 특정 Phase만 개별적으로 실행할 수도 있습니다.

### 3.2 Static Pod를 통한 Control Plane 실행

kubeadm의 동작 원리를 이해할 때 가장 중요한 개념 중 하나는 Static Pod입니다.

일반적인 Kubernetes Pod는 API Server에 리소스를 등록하고 Scheduler가 실행할 노드를 결정하는 방식으로 생성됩니다.

그러나 Kubernetes 클러스터를 처음 구축하는 시점에는 API Server와 Scheduler가 존재하지 않습니다.

따라서 kubeadm은 API Server를 비롯한 Control Plane 구성 요소를 Static Pod 방식으로 실행합니다.

```mermaid
flowchart TD
    A[kubeadm init] -->|파일 생성| B["/etc/kubernetes/manifests/<br/>kube-apiserver.yaml<br/>kube-controller-manager.yaml<br/>kube-scheduler.yaml<br/>etcd.yaml"]
    B -->|디렉터리 감시| C[kubelet]
    C --> D[Container Runtime]
    D --> E[Static Pods]
```

kubeadm은 `/etc/kubernetes/manifests/` 경로에 YAML 파일을 생성하고, kubelet은 해당 디렉터리를 감시하면서 컨테이너 런타임을 통해 Pod를 실행합니다.

즉, API Server가 존재하지 않는 상태에서도 kubelet만으로 API Server를 실행할 수 있습니다.

Control Plane의 Static Pod는 `hostNetwork: true`를 사용하기 때문에 CNI가 설치되지 않은 초기 상태에서도 실행할 수 있습니다.

### 3.3 kubeadm join

`kubeadm join`은 이미 구축된 Kubernetes 클러스터에 새로운 노드를 가입시키는 명령어입니다.

Worker Node뿐만 아니라 추가 Control Plane Node도 가입시킬 수 있습니다.

```mermaid
sequenceDiagram
    participant W as 신규 Node
    participant A as API Server
    participant C as Controller Manager
    W->>A: Cluster Discovery
    A-->>W: Cluster 정보 및 CA 정보
    Note over W: CA 공개키 해시 검증
    W->>A: Bootstrap Token 인증
    W->>A: CSR 제출
    A->>C: 인증서 서명 요청 처리
    C-->>A: 서명된 인증서
    A-->>W: kubelet Client 인증서
    W->>A: 인증서를 통한 Node 등록
    Note over W,A: 정상적인 클러스터 통신
```

노드 가입에는 크게 두 가지 인증 과정이 존재합니다.

| 인증 방식 | 역할 |
| --- | --- |
| Discovery | 신규 노드가 가입하려는 클러스터를 신뢰할 수 있는지 확인 |
| TLS Bootstrap | 클러스터가 신규 노드의 초기 인증을 처리하고 kubelet 인증서 발급 |

Bootstrap Token은 일반적으로 24시간의 기본 유효기간을 가지며, 노드 가입 이후에는 발급받은 인증서를 사용하여 통신합니다.

---

## 4. kubeadm의 주요 디렉터리 구조

kubeadm으로 Kubernetes 클러스터를 구축하면 노드에 다양한 설정 파일과 인증서가 생성됩니다.

```
/etc/kubernetes/
├── admin.conf
├── kubelet.conf
├── controller-manager.conf
├── scheduler.conf
├── manifests/
│   ├── kube-apiserver.yaml
│   ├── kube-controller-manager.yaml
│   ├── kube-scheduler.yaml
│   └── etcd.yaml
└── pki/
    ├── ca.crt
    ├── ca.key
    ├── apiserver.crt
    ├── apiserver.key
    ├── sa.key
    ├── sa.pub
    └── etcd/
```

위 구조는 로컬 etcd를 사용하는 Control Plane Node의 주요 파일을 간략화한 것입니다.

| 경로 | 역할 |
| --- | --- |
| `/etc/kubernetes/manifests/` | Control Plane Static Pod 정의 |
| `/etc/kubernetes/pki/` | Kubernetes 인증서 및 개인키 |
| `/etc/kubernetes/admin.conf` | 관리자용 kubeconfig |
| `/etc/kubernetes/kubelet.conf` | kubelet 인증 설정 |
| `/var/lib/kubelet/` | kubelet 설정 및 상태 데이터 |
| `/var/lib/etcd/` | 로컬 etcd 데이터 |
| `/etc/cni/net.d/` | CNI 네트워크 설정 |

특히 `/etc/kubernetes/pki/`와 `/var/lib/etcd/`는 클러스터 장애 복구 및 백업 관점에서 중요한 경로입니다.

---

## 5. kubeadm과 CNI의 관계

kubeadm은 Kubernetes 클러스터를 초기화하지만 Pod 간 네트워크를 직접 구성하지 않습니다.

따라서 `kubeadm init`이 정상적으로 완료되더라도 CNI가 설치되지 않으면 일반적으로 Node는 `NotReady` 상태로 표시됩니다.

```mermaid
flowchart LR
    subgraph Before[CNI 설치 이전]
        A[Control Plane] -.-> B[Pod Network 없음]
        C[Pod 1] -.- D[Pod 2]
        B --> E[NotReady]
    end
    subgraph After[CNI 설치 이후]
        F[Control Plane] --> G[Pod Network]
        G --> H[Pod 1]
        G --> I[Pod 2]
        H <--> I
        G --> J[Ready]
    end
    style E fill:#dc2626,color:#fff
    style J fill:#16a34a,color:#fff
```

대표적인 CNI 구현체는 다음과 같습니다.

| CNI | 특징 |
| --- | --- |
| Flannel | 단순한 Pod 네트워크 구성 |
| Calico | 라우팅 및 Network Policy |
| Cilium | eBPF 기반 네트워킹 및 보안 |
| Antrea | Open vSwitch 기반 네트워킹 |

kubeadm은 특정 CNI 구현체에 종속되지 않으므로 사용자가 클러스터의 목적에 따라 선택할 수 있습니다.

---

## 6. kubeadm을 통한 고가용성(HA) 구성

kubeadm은 단일 Control Plane뿐만 아니라 여러 Control Plane으로 구성된 고가용성 클러스터 구축도 지원합니다.

### 6.1 Stacked etcd 구조

Control Plane Node마다 etcd를 함께 실행하는 방식입니다.

kubeadm의 기본 로컬 etcd 구성에 해당합니다.

```mermaid
flowchart TD
    L[Load Balancer] --> A1
    L --> A2
    L --> A3
    subgraph CP1[Control Plane 1]
        A1[API Server / CM / Scheduler] --> E1[etcd 1]
    end
    subgraph CP2[Control Plane 2]
        A2[API Server / CM / Scheduler] --> E2[etcd 2]
    end
    subgraph CP3[Control Plane 3]
        A3[API Server / CM / Scheduler] --> E3[etcd 3]
    end
    E1 <-.->|Raft Replication| E2
    E2 <-.-> E3
    E3 <-.-> E1
```

Control Plane과 etcd를 동일한 노드에 배치하므로 필요한 서버 수가 적고 관리 구조가 비교적 단순합니다.

다만 Control Plane Node에 장애가 발생하면 해당 노드의 etcd 멤버도 동시에 영향을 받습니다.

### 6.2 External etcd 구조

Control Plane Node와 etcd Node를 분리하여 구성하는 방식입니다.

```mermaid
flowchart TD
    L[Load Balancer] --> A1
    L --> A2
    L --> A3
    A1["Control Plane 1<br/>API Server / CM / Scheduler"] --> EC
    A2["Control Plane 2<br/>API Server / CM / Scheduler"] --> EC
    A3["Control Plane 3<br/>API Server / CM / Scheduler"] --> EC
    subgraph EC[External etcd Cluster]
        E1[etcd Node 1] <-.-> E2[etcd Node 2]
        E2 <-.-> E3[etcd Node 3]
        E3 <-.-> E1
    end
```

Control Plane과 데이터 저장 계층을 분리하므로 장애 영역을 분리하고 독립적인 리소스 관리가 가능합니다.

| 비교 항목 | Stacked etcd | External etcd |
| --- | --- | --- |
| etcd 위치 | Control Plane 내부 | 별도의 노드 |
| HA 구성 서버 수 | 최소 3대 | 일반적으로 최소 6대 |
| 구축 복잡도 | 낮음 | 높음 |
| 운영 복잡도 | 비교적 낮음 | 높음 |
| 장애 영역 분리 | 제한적 | 유리 |
| 인프라 비용 | 비교적 낮음 | 높음 |

여러 Control Plane을 구성할 계획이라면 초기 구축 시점부터 공통 API Server 접근 주소인 `controlPlaneEndpoint`를 설정하는 것이 중요합니다.

---

## 7. kubeadm의 주요 명령어

| 명령어 | 역할 |
| --- | --- |
| `kubeadm init` | Control Plane 초기화 |
| `kubeadm join` | 클러스터에 노드 가입 |
| `kubeadm reset` | 노드의 kubeadm 구성 제거 |
| `kubeadm upgrade plan` | 업그레이드 가능 버전 확인 |
| `kubeadm upgrade apply` | 클러스터 업그레이드 적용 |
| `kubeadm upgrade node` | 추가 노드 업그레이드 구성 |
| `kubeadm token create` | Bootstrap Token 생성 |
| `kubeadm token list` | Bootstrap Token 조회 |
| `kubeadm certs check-expiration` | 인증서 만료일 확인 |
| `kubeadm certs renew all` | kubeadm 관리 인증서 갱신 |
| `kubeadm config print` | 기본 구성 출력 |
| `kubeadm config images pull` | 필요 컨테이너 이미지 다운로드 |

kubeadm은 클러스터 생성 이후에도 버전 업그레이드, 인증서 갱신, 신규 노드 가입 등의 관리 목적으로 사용됩니다.

단, 업그레이드 시 kubelet과 kubectl 등의 패키지 버전까지 자동으로 변경하는 것은 아니므로 별도로 관리해야 합니다.

---

## 8. kubeadm 기반 클러스터의 생명주기

```mermaid
flowchart TD
    A[인프라 준비] --> B[Container Runtime 및 패키지 설치]
    B --> C[kubeadm init]
    C --> D[CNI 설치]
    D --> E[kubeadm join]
    E --> F[클러스터 운영]
    F --> G[노드 추가]
    F --> H[인증서 갱신]
    F --> I[버전 업그레이드]
    G --> F
    H --> F
    I --> F
    F --> J[노드 제거 및 kubeadm reset]
```

kubeadm은 클러스터의 생명주기 중 초기 구축, 노드 가입, 업그레이드, 인증서 관리, 초기화 등의 영역에 관여합니다.

애플리케이션 배포나 오토스케일링, 서비스 장애 복구 등의 일상적인 클러스터 운영은 Kubernetes 자체 구성 요소가 담당합니다.

---

## 9. 다른 Kubernetes 구축 도구와의 비교

| 도구 | 주요 목적 | 특징 |
| --- | --- | --- |
| kubeadm | 표준 Kubernetes 구축 | 직접 구성 및 관리 |
| Kubespray | Kubernetes 구축 자동화 | Ansible 기반 자동화 |
| K3s | 경량 Kubernetes 배포 | 소규모 및 Edge 환경 |
| RKE2 | Kubernetes 배포판 | 보안 및 운영 편의성 |
| Minikube | 로컬 개발 환경 | 개발 및 학습 |
| Kind | 컨테이너 기반 클러스터 | 개발 및 CI 테스트 |
| EKS | AWS 관리형 Kubernetes | Control Plane 관리 위임 |
| GKE | Google Cloud 관리형 Kubernetes | Control Plane 관리 위임 |
| AKS | Azure 관리형 Kubernetes | Control Plane 관리 위임 |

### 9.1 kubeadm과 Kubespray의 관계

Kubespray는 Ansible을 활용하여 Kubernetes 클러스터 구축 과정을 자동화하는 프로젝트이며, kubeadm을 활용하여 클러스터를 구성합니다.

```mermaid
flowchart TD
    A[Kubespray] --> B[Ansible]
    B --> C[OS 환경 설정]
    B --> D[Container Runtime 설치]
    B --> E[Kubernetes 패키지 설치]
    B --> F[kubeadm]
    B --> G[CNI 설치]
    F --> H[Control Plane 초기화]
    F --> I[Node 가입]
```

kubeadm이 Kubernetes 자체의 Bootstrap을 담당한다면, Kubespray는 Bootstrap 전후의 작업까지 포함하여 클러스터 구축을 자동화하는 도구입니다.

### 9.2 kubeadm과 K3s의 차이

kubeadm은 Kubernetes의 구성 요소들을 표준적인 방식으로 구성하는 도구입니다.

반면 K3s는 Kubernetes 구성 요소와 여러 의존성을 통합하여 설치 및 운영을 단순화한 경량 Kubernetes 배포판입니다.

| 비교 항목 | kubeadm | K3s |
| --- | --- | --- |
| 분류 | Bootstrap 도구 | Kubernetes 배포판 |
| Container Runtime | 별도 설치 | 기본 제공 |
| CNI | 별도 설치 | 기본 제공 |
| 데이터 저장소 | 기본 etcd | 기본 단일 서버 SQLite, HA 등은 별도 구성 |
| 구성 자유도 | 높음 | 통합된 기본 구성 제공 |
| 구축 난이도 | 비교적 높음 | 비교적 낮음 |
| 주요 목적 | 표준 클러스터 직접 구축 | 간편한 클러스터 구축 |

---

## 10. kubeadm의 장단점

### 10.1 장점

- Kubernetes 공식 프로젝트에서 제공하는 표준 구축 도구입니다.
- Kubernetes 내부 구성 요소를 직접 이해하고 관리하기 좋습니다.
- 특정 클라우드나 인프라 환경에 종속되지 않습니다.
- CNI, CSI, Container Runtime 등을 자유롭게 선택할 수 있습니다.
- 다중 Control Plane 및 고가용성 구성을 지원합니다.
- 인증서 및 클러스터 업그레이드 관리 기능을 제공합니다.

### 10.2 단점

- 운영체제 및 인프라 환경을 직접 준비해야 합니다.
- CNI, CSI, Ingress 등의 구성 요소를 별도로 설치해야 합니다.
- Control Plane과 etcd의 장애 복구 및 백업을 직접 관리해야 합니다.
- 대규모 클러스터 구축 시 별도의 자동화 도구가 필요할 수 있습니다.
- 관리형 Kubernetes에 비해 운영 부담이 높습니다.

---

## 11. kubeadm 사용 예시

아래 예시는 containerd를 사용하는 Control Plane 1대와 Worker Node 2대의 기본 클러스터를 가정한 것입니다.

운영체제별 패키지 설치 과정은 생략하고 핵심 구축 과정만 설명합니다.

### 11.1 전체 구축 구조

```mermaid
flowchart TD
    subgraph CP["Control Plane · 192.168.0.10"]
        A[API Server]
        E[etcd]
        C[Controller Manager]
        S[Scheduler]
        K[kubelet · containerd]
    end
    CP --> W1["Worker Node 1<br/>192.168.0.11<br/>kubelet · containerd"]
    CP --> W2["Worker Node 2<br/>192.168.0.12<br/>kubelet · containerd"]
    W1 <-.->|CNI Network| W2
```

### 11.2 사전 준비

모든 노드에 다음 구성 요소가 준비되어 있어야 합니다.

```
Linux
containerd
kubeadm
kubelet
kubectl (관리 작업용)
```

Container Runtime의 cgroup 설정, IP Forwarding, 방화벽, Swap 정책 등도 Kubernetes 실행 환경에 맞게 구성해야 합니다.

### 11.3 Control Plane 초기화

```bash
sudo kubeadm init \
  --apiserver-advertise-address=192.168.0.10 \
  --pod-network-cidr=10.244.0.0/16
```

여기서는 Flannel의 기본 Pod CIDR을 예시로 사용합니다. 실제 Pod CIDR은 사용할 CNI에 맞게 설정해야 합니다.

### 11.4 kubectl 접근 설정

```bash
mkdir -p $HOME/.kube

sudo cp /etc/kubernetes/admin.conf \
  $HOME/.kube/config

sudo chown $(id -u):$(id -g) \
  $HOME/.kube/config
```

클러스터 상태를 확인합니다.

```bash
kubectl get nodes
```

```
NAME           STATUS     ROLES
control-plane  NotReady   control-plane
```

아직 CNI가 설치되지 않은 상태입니다.

### 11.5 CNI 설치

Flannel을 설치하는 예시입니다.

```bash
kubectl apply -f \
  https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml
```

```bash
kubectl get nodes
```

```
NAME           STATUS   ROLES
control-plane  Ready    control-plane
```

실제 운영 환경에서는 `latest` 대신 검증된 특정 버전의 Manifest를 사용하는 것이 좋습니다.

### 11.6 Worker Node 가입

Control Plane에서 노드 가입 명령어를 생성합니다.

```bash
kubeadm token create --print-join-command
```

출력된 명령어를 각 Worker Node에서 실행합니다.

```bash
sudo kubeadm join 192.168.0.10:6443 \
  --token <bootstrap-token> \
  --discovery-token-ca-cert-hash sha256:<hash>
```

이후 Control Plane에서 전체 노드를 확인합니다.

```bash
kubectl get nodes
```

```
NAME           STATUS   ROLES
control-plane  Ready    control-plane
worker-01      Ready    <none>
worker-02      Ready    <none>
```

위 출력은 정상적으로 구축되었을 때의 예시이며 실제 실행 결과는 아닙니다.

### 11.7 YAML 기반 클러스터 구축

CLI 옵션 대신 kubeadm Configuration API를 사용하여 선언적으로 초기 구성을 정의할 수도 있습니다.

```yaml
apiVersion: kubeadm.k8s.io/v1beta4
kind: InitConfiguration
localAPIEndpoint:
  advertiseAddress: 192.168.0.10
  bindPort: 6443
---
apiVersion: kubeadm.k8s.io/v1beta4
kind: ClusterConfiguration
controlPlaneEndpoint: "192.168.0.10:6443"
networking:
  podSubnet: "10.244.0.0/16"
  serviceSubnet: "10.96.0.0/12"
```

```bash
sudo kubeadm init --config kubeadm.yaml
```

설정을 YAML 파일로 관리하면 Git을 통한 버전 관리, 구축 과정의 재현성 확보, 자동화 도구와의 연계가 편리해집니다.

단, 일반적인 Kubernetes Manifest처럼 지속적으로 Desired State를 Reconcile하는 구조는 아닙니다. kubeadm 명령어가 실행될 때 해당 설정을 활용하는 방식입니다.

HA 환경에서는 `controlPlaneEndpoint`를 특정 Control Plane IP가 아닌 Load Balancer의 공통 주소로 지정합니다.

---

## 12. 클러스터 관리 예시

### 12.1 인증서 만료일 확인 및 갱신

```bash
sudo kubeadm certs check-expiration
```

```bash
sudo kubeadm certs renew all
```

인증서 갱신 이후에는 갱신된 인증서를 사용하도록 관련 Control Plane 구성 요소를 재시작해야 할 수 있습니다.

### 12.2 Kubernetes 버전 업그레이드

```bash
sudo kubeadm upgrade plan
```

```bash
sudo kubeadm upgrade apply vX.Y.Z
```

실제 업그레이드 시에는 kubeadm 패키지 업그레이드, Node Drain, kubelet 패키지 업그레이드, 재시작, Uncordon 등의 작업도 필요합니다.

Kubernetes Minor Version을 건너뛰는 업그레이드는 지원되지 않으므로 순차적으로 진행해야 합니다.

### 12.3 노드 초기화

```bash
sudo kubeadm reset
```

해당 노드에서 kubeadm의 초기화 및 가입 과정에 의해 생성된 구성을 제거합니다.

다만 CNI 설정, 네트워크 규칙, 사용자 kubeconfig 등이 모두 자동으로 제거되는 것은 아닙니다.

또한 기존 클러스터에서 노드를 제거하는 경우에는 Drain 및 Node 리소스 삭제 등의 작업이 별도로 필요합니다.

---

## 전체 요약

| 항목 | 내용 |
| --- | --- |
| 정의 | Kubernetes 공식 Cluster Bootstrap 도구 |
| 주요 목적 | Kubernetes 클러스터 구축 및 생명주기 관리 |
| Control Plane 실행 방식 | Static Pod |
| 컨테이너 실행 주체 | kubelet과 Container Runtime |
| 노드 가입 방식 | Bootstrap Token 및 TLS Bootstrap |
| 네트워크 구성 | 별도의 CNI 설치 필요 |
| 고가용성 | Stacked etcd, External etcd 지원 |
| 자동화 연계 | Terraform, Ansible, Kubespray |
| 실행 형태 | 필요할 때 실행하는 CLI |
| 주요 활용 환경 | On-Premise, Bare Metal, Self-managed Kubernetes |

```mermaid
flowchart TD
    A["Terraform / Ansible<br/>인프라 및 실행 환경 구성"] --> B["kubeadm<br/>Kubernetes Bootstrap"]
    B --> C["Kubernetes Cluster<br/>Control Plane + Worker Nodes"]
    C --> D["Workloads<br/>Deployment · Service · StatefulSet"]
```

결론적으로 kubeadm은 Kubernetes 자체를 대체하거나 운영하는 도구가 아니라, Kubernetes가 스스로 동작할 수 있는 초기 환경을 구축하는 도구입니다.

Kubernetes 내부 아키텍처와 각 구성 요소의 동작 원리를 이해하거나 직접 Kubernetes 클러스터를 구축하고 운영하는 환경에서 유용합니다.

공식 문서: Kubernetes - kubeadm