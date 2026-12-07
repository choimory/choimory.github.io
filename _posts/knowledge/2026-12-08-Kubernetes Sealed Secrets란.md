---
title: "Kubernetes Sealed Secrets란"
date: 2026-12-08T00:00:00
toc: true
mermaid: true
categories: ["DevOps"]
tags: ["Kubernetes", "Kubernetes Secret]
---

## 개요

"Sealed Secrets"는 Kubernetes의 Secret을 암호화하여 Git 저장소에 안전하게 저장하고, Kubernetes 클러스터 내부에서만 복호화할 수 있도록 해주는 오픈소스 도구입니다.

Kubernetes Secret은 기본적으로 Base64 인코딩만 적용되므로 Git 저장소에 그대로 저장하면 보안 문제가 발생할 수 있습니다. Sealed Secrets는 GitOps 환경에서 Secret을 안전하게 관리하기 위해 사용합니다.

- "Secret": 민감한 정보를 저장하는 Kubernetes 기본 리소스입니다.
- "SealedSecret": 암호화된 Secret을 저장하는 CRD입니다.
- "kubeseal": Secret을 SealedSecret으로 암호화하는 CLI 도구입니다.
- "Sealed Secrets Controller": 클러스터 내부에서 SealedSecret을 복호화하여 일반 Secret을 생성합니다.

즉, Git에는 암호화된 `SealedSecret`을 저장하고 Kubernetes에는 복호화된 `Secret`을 생성하는 구조입니다.

---

## 1. Kubernetes Secret의 문제점

### 1.1 Kubernetes Secret은 암호화된 데이터가 아님

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
  namespace: production
type: Opaque
data:
  username: YWRtaW4=
  password: cGFzc3dvcmQxMjM=
```

| 필드 | Base64 값 | 실제 값 |
| --- | --- | --- |
| username | `YWRtaW4=` | `admin` |
| password | `cGFzc3dvcmQxMjM=` | `password123` |

Base64는 암호화가 아닌 인코딩입니다. 누구나 복호화 도구 없이 디코딩할 수 있습니다.

```bash
echo "cGFzc3dvcmQxMjM=" | base64 -d
```

```
password123
```

단, Kubernetes는 별도 설정으로 etcd에 저장되는 Secret을 암호화할 수 있습니다. 여기서 다루는 문제는 "Git에 저장하는 Secret 매니페스트의 기밀성"입니다.

### 1.2 GitOps 환경에서의 문제

Argo CD나 Flux CD에서는 Git 저장소가 Kubernetes 리소스의 선언적 관리 기준이 됩니다.

```mermaid
flowchart TD
    R["Git Repository"] --> D["deployment.yaml"]
    R --> S["service.yaml"]
    R --> I["ingress.yaml"]
    R --> C["configmap.yaml"]
    R --> X["secret.yaml (평문 Secret)"]
```

Secret만 Git에서 제외하면 별도 관리가 필요합니다. Sealed Secrets를 도입하면 다음처럼 관리할 수 있습니다.

```mermaid
flowchart TD
    R["Git Repository"] --> D["deployment.yaml"]
    R --> S["service.yaml"]
    R --> I["ingress.yaml"]
    R --> C["configmap.yaml"]
    R --> X["sealed-secret.yaml (암호화)"]
```

---

## 2. Sealed Secrets 아키텍처

### 2.1 kubeseal

`kubeseal`은 개발자 로컬 환경 또는 CI 환경에서 사용되는 CLI입니다.

1. Secret 매니페스트를 입력받습니다.
2. Controller의 공개키로 데이터를 암호화합니다.
3. 암호화된 SealedSecret 매니페스트를 생성합니다.

### 2.2 Sealed Secrets Controller

클러스터에 설치되는 컨트롤러로 다음 역할을 담당합니다.

1. 공개키와 개인키로 구성된 키 쌍을 관리합니다.
2. SealedSecret 리소스를 감시합니다.
3. 개인키로 암호문을 복호화합니다.
4. 일반 Kubernetes Secret을 생성하거나 갱신합니다.

### 2.3 전체 동작 구조

```mermaid
flowchart TD
    A["Developer / CI<br/>Secret + kubeseal (공개키)"] --> B["Git Repository<br/>SealedSecret (암호문)"]
    B --> C["Argo CD / Flux CD<br/>GitOps 동기화"]
    subgraph K["Kubernetes Cluster"]
      D["SealedSecret"] --> E["Sealed Secrets Controller<br/>개인키로 복호화"]
      E --> F["Kubernetes Secret"]
    end
    C --> D
```

Argo CD는 Secret을 복호화하지 않고 SealedSecret을 배포하기만 합니다. 복호화는 클러스터의 Controller가 수행합니다.

---

## 3. Sealed Secrets의 암호화 원리

### 3.1 비대칭키 암호화

공개키(Public Key)로 암호화하고 개인키(Private Key)로 복호화합니다. 실제 구현은 비대칭키 기반의 하이브리드 암호화입니다.

| 구분 | 공개키 | 개인키 |
| --- | --- | --- |
| 목적 | Secret 암호화 | Secret 복호화 |
| 보관 위치 | 개발자, CI, 클러스터 | 클러스터 내부 |
| 외부 공개 | 가능 | 금지 |
| Git 저장 | 가능 | 금지 |

공개키로 암호화된 SealedSecret은 대응하는 개인키를 가진 Controller만 복호화할 수 있습니다.

### 3.2 암호화 범위(Scope)

| Scope | 이름 변경 | Namespace 변경 | 특징 |
| --- | --- | --- | --- |
| `strict` | 불가능 | 불가능 | 기본값, 가장 제한적 |
| `namespace-wide` | 가능 | 불가능 | 동일 Namespace 내에서 사용 |
| `cluster-wide` | 가능 | 가능 | 동일 키를 사용하는 클러스터 내에서 사용 |

기본값인 `strict`에서는 Secret 이름과 Namespace가 암호화에 연결됩니다. 따라서 다른 이름 또는 Namespace로 바꿀 수 없습니다.

운영 환경에서는 특별한 이유가 없다면 `strict`가 적절합니다. `cluster-wide`도 다른 개인키를 사용하는 클러스터에서 자동으로 복호화되는 것은 아닙니다.

---

## 4. Sealed Secrets와 Kubernetes Secret의 차이

| 항목 | Secret | SealedSecret |
| --- | --- | --- |
| Kubernetes 리소스 | 기본 리소스 | CRD |
| API Kind | `Secret` | `SealedSecret` |
| 데이터 표현 | Base64 인코딩 | 암호화된 데이터 |
| Git 저장 | 원칙적으로 비권장 | 가능 |
| 별도 컨트롤러 | 불필요 | 필요 |
| Pod에서 직접 참조 | 가능 | 불가능 |
| 주요 목적 | 애플리케이션에 비밀정보 제공 | Secret의 안전한 선언적 관리 |

SealedSecret은 Secret을 대체하는 것이 아니라 Secret을 생성·관리하기 위한 상위 리소스입니다.

```mermaid
flowchart TD
    A["SealedSecret"] -->|Controller 복호화| B["Secret"]
    B --> C["env.valueFrom.secretKeyRef"]
    B --> D["Secret Volume"]
    C --> E["Pod"]
    D --> E
```

애플리케이션 코드는 변경하지 않아도 됩니다.

---

## 5. Argo CD와 Sealed Secrets 연동

### 5.1 역할 분리

| 구성 요소 | 역할 |
| --- | --- |
| Git | 암호화된 SealedSecret YAML 저장 |
| Argo CD | SealedSecret을 클러스터에 배포 |
| Sealed Secrets Controller | 복호화 및 Secret 생성 |
| Kubernetes Secret | 애플리케이션에 비밀정보 제공 |
| Deployment / Pod | Secret 참조 및 사용 |

### 5.2 GitOps Repository 구성

```mermaid
flowchart TD
    R["gitops/"] --> I["infrastructure/"]
    I --> IA["argocd/"]
    I --> IS["sealed-secrets/"]
    R --> A["applications/"]
    A --> DEV["development/"]
    A --> PROD["production/"]
    DEV --> DA["api-server/"]
    PROD --> PA["api-server/"]
    DA --> DD["deployment.yaml"]
    DA --> DS["service.yaml"]
    DA --> DX["sealed-secret.yaml"]
    PA --> PD["deployment.yaml"]
    PA --> PS["service.yaml"]
    PA --> PX["sealed-secret.yaml"]
```

### 5.3 다중 클러스터 환경

```mermaid
flowchart TD
    G["GitOps Repository"] --> D1
    G --> P1
    subgraph DEV["Development Cluster"]
      D1["Sealed Secrets Controller"] --> D2["Private Key A"]
      D1 --> D3["Secret(dev)"]
    end
    subgraph PROD["Production Cluster"]
      P1["Sealed Secrets Controller"] --> P2["Private Key B"]
      P1 --> P3["Secret(prod)"]
    end
```

개발과 운영 클러스터에서 독립된 개인키를 사용하면 한 클러스터의 개인키 유출이 다른 클러스터에 미치는 영향을 줄일 수 있습니다.

---

## 6. Sealed Secrets 사용 방법

### 6.1 Sealed Secrets Controller 설치

```bash
helm repo add sealed-secrets https://bitnami.github.io/sealed-secrets
helm repo update

helm install sealed-secrets sealed-secrets/sealed-secrets \
  --namespace kube-system \
  --set fullnameOverride=sealed-secrets-controller
```

```bash
kubectl get pods -n kube-system
kubectl get crd sealedsecrets.bitnami.com
```

### 6.2 공개키 가져오기

```bash
kubeseal --fetch-cert \
  --controller-name sealed-secrets-controller \
  --controller-namespace kube-system \
  > sealed-secrets-cert.pem
```

### 6.3 Secret 생성 및 암호화

```bash
kubectl create secret generic db-secret \
  --namespace production \
  --from-literal=username=admin \
  --from-literal=password=password123 \
  --dry-run=client \
  -o yaml > secret.yaml
```

`production` Namespace는 미리 생성되어 있어야 합니다.

```bash
kubeseal \
  --format yaml \
  --cert sealed-secrets-cert.pem \
  < secret.yaml > sealed-secret.yaml
```

결과 예시:

```yaml
apiVersion: bitnami.com/v1alpha1
kind: SealedSecret
metadata:
  name: db-secret
  namespace: production
spec:
  encryptedData:
    username: AgBxxxxxxxxxxxx
    password: AgByyyyyyyyyyyy
  template:
    metadata:
      name: db-secret
      namespace: production
    type: Opaque
```

`encryptedData`의 값은 예시 암호문입니다. SealedSecret은 Git에 커밋할 수 있지만 평문 `secret.yaml`은 커밋하면 안 됩니다. 실무에서는 평문 임시 파일을 남기지 않는 방식이 권장됩니다.

### 6.4 SealedSecret 배포

```bash
kubectl apply -f sealed-secret.yaml
kubectl get sealedsecret -n production
kubectl get secret db-secret -n production
```

### 6.5 Deployment에서 Secret 참조

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-server
  namespace: production
spec:
  replicas: 1
  selector:
    matchLabels:
      app: api-server
  template:
    metadata:
      labels:
        app: api-server
    spec:
      containers:
        - name: api-server
          image: nginx:stable
          env:
            - name: DB_USERNAME
              valueFrom:
                secretKeyRef:
                  name: db-secret
                  key: username
            - name: DB_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: db-secret
                  key: password
```

Pod는 SealedSecret이 아닌 일반 Kubernetes Secret을 참조합니다.

---

## 7. Sealed Secrets 운영 시 주의사항

### 7.1 개인키 백업은 필수

Controller의 개인키가 유실되면 기존 SealedSecret을 복호화하지 못할 수 있습니다.

- Controller 개인키 백업
- 키 갱신 후 백업 업데이트
- 안전한 외부 보관
- 장애 복구 시 복원 절차
- 개인키 접근 권한 제한

Git에 SealedSecret이 남아 있다는 것만으로 복구가 보장되지는 않습니다.

### 7.2 키 갱신과 Secret 값 변경은 다름

Controller는 기본적으로 30일마다 새로운 Sealing Key를 생성합니다.

| 구분 | Sealing Key 갱신 | Secret Rotation |
| --- | --- | --- |
| 변경 대상 | 암호화 키 쌍 | DB 비밀번호, API Key 등 |
| 목적 | 새로운 암호화 키 사용 | 실제 인증정보 교체 |
| 자동화 | 기본적으로 키 자동 생성 | 별도 구현 필요 |
| 기존 인증정보 | 변경되지 않음 | 변경됨 |

새 키가 생성되어도 기존 키는 자동 삭제되지 않아 예전 SealedSecret을 복호화할 수 있습니다.

### 7.3 Sealed Secrets가 모든 Secret 보안을 해결하지는 않음

주로 "Git 저장소에 Secret을 안전하게 저장하는 문제"를 해결합니다. 복호화 후에는 일반 Secret이므로 다음 보안 통제가 필요합니다.

- Kubernetes RBAC
- etcd Encryption at Rest
- API Server 접근 제어
- Pod 권한 최소화
- 감사 로그

개인키가 유출되면 과거 Git의 암호문도 위험해지므로 실제 비밀번호와 토큰도 교체해야 합니다.

---

## 8. Sealed Secrets와 다른 Secret 관리 도구 비교

| 항목 | Sealed Secrets | External Secrets Operator | SOPS |
| --- | --- | --- | --- |
| 주요 역할 | Secret 암호화 및 복호화 | 외부 Secret 저장소와 동기화 | 파일 암호화 |
| Git에 저장 | 암호화된 Secret | ExternalSecret 정의 | 암호화된 파일 |
| 외부 Secret 저장소 | 불필요 | 일반적으로 필요 | 선택 가능 |
| Kubernetes Controller | 필요 | 필요 | 기본적으로 불필요 |
| GitOps 연동 | 우수 | 우수 | 우수 |
| 주요 키 관리 | 클러스터 개인키 | 외부 저장소 인증 및 권한 | age, KMS 등 |
| 적합한 환경 | 단순한 GitOps Secret 관리 | 중앙 집중식 Secret 관리 | 다양한 설정 파일 암호화 |

### 어떤 도구를 선택해야 할까?

"Sealed Secrets"는 GitOps 중심이며 별도 Secret 저장소를 운영하고 싶지 않은 환경에 적합합니다.

"External Secrets Operator"는 AWS Secrets Manager, HashiCorp Vault 등 외부 시스템에서 Secret을 중앙 집중적으로 관리하는 환경에 적합합니다.

"SOPS"는 Kubernetes Secret뿐 아니라 일반 YAML, JSON 설정 파일까지 암호화하는 환경에 적합합니다.

---

## 전체 요약

Sealed Secrets는 "Kubernetes Secret을 암호화하여 GitOps 환경에서 안전하게 관리하기 위한 도구"입니다.

| 항목 | 내용 |
| --- | --- |
| 목적 | Kubernetes Secret의 GitOps 관리 |
| 주요 리소스 | `SealedSecret` |
| 암호화 도구 | `kubeseal` |
| 복호화 주체 | Sealed Secrets Controller |
| 암호화 방식 | 비대칭키 기반 암호화 |
| Git 저장 대상 | 암호화된 SealedSecret |
| Pod 참조 대상 | 복호화된 일반 Secret |
| Argo CD 역할 | SealedSecret 배포 및 동기화 |
| 핵심 운영 사항 | 개인키 백업 및 Secret Rotation |

```mermaid
flowchart TD
    A["Secret"] -->|"kubeseal (공개키)"| B["SealedSecret"]
    B -->|"Git Commit"| C["Git Repository"]
    C -->|"Argo CD Sync"| D["Kubernetes SealedSecret"]
    D -->|"Controller (개인키)"| E["Kubernetes Secret"]
    E --> F["Pod"]
```

결론적으로 Sealed Secrets는 Kubernetes Secret 자체를 대체하는 것이 아니라, "Secret을 Git으로 안전하게 선언적 관리할 수 있도록 하는 암호화 계층"입니다.

공식 자료: Bitnami Sealed Secrets GitHub