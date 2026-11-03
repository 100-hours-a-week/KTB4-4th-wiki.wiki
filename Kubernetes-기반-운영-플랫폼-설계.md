## 1. Kubernetes 도입 판단

V2는 Backend·Frontend·AI Server를 ECS와 Fargate의 독립 Service로 운영합니다. V3에서는 여러 팀이 서로 다른 배포 주기로 API, WebSocket/SSE, Queue Worker, Batch를 운영한다고 가정합니다.

트래픽 증가, Queue 기반 확장, WebSocket/SSE, Workload별 IAM 권한은 ECS에서도 구현할 수 있습니다. 따라서 이러한 기능만으로 Kubernetes 도입이 정당화되지는 않습니다.

Need U가 Kubernetes를 도입하는 핵심 이유는 다음과 같습니다.

- Namespace·RBAC·ResourceQuota로 팀별 자원과 권한 정책 표준화
- Helm·Argo CD로 배포 방식과 Kubernetes Resource 정의 표준화
- API, Worker, Batch 등 서로 다른 Workload를 공통 운영 모델로 관리

V3는 여러 팀이 같은 인프라를 공유하면서도 배포와 자원 정책을 독립적으로 관리해야 하는 상황을 가정합니다. 이에 Kubernetes의 멀티팀 운영 모델을 사용합니다.

### 결정

> V3에서는 트래픽 증가 자체가 아니라 여러 팀의 자원·권한·배포 정책을 공통 플랫폼으로 표준화하기 위해 Kubernetes를 도입합니다.
> 

참고: [Amazon ECS — SQS 기반 Auto Scaling](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/scale-service-based-on-sqs-queue.html) · [Amazon ECS Task IAM Role](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task-iam-roles.html) · [Kubernetes Multi-tenancy](https://kubernetes.io/docs/concepts/security/multi-tenancy/)

---

## 2. V3 서비스 규모

| 항목 | V2 | V3 |
| --- | --- | --- |
| MAU | 약 291,900 | 약 29,000,000 |
| DAU | 약 72,975 | 약 7,250,000 |
| Peak Hour 사용자 | 약 14,595 | 약 1,450,000 |
| Peak API | 약 101~122 RPS | 약 10,800~13,000 RPS |
| AI Inference | 약 4.87 RPS | 약 483 RPS |

V3는 국내 대표 선물 서비스 규모를 가정합니다. DAU/MAU 25%, Peak Hour 20%, 사용자당 API 25~30회, AI 이용률 40%, 사용자당 추론 3회를 적용해 인프라 설계 기준을 산정했습니다.

AI 추론량은 `Peak Hour 사용자 1,450,000 × AI 이용률 40% × 3회 ÷ 3,600초 ≈ 483 RPS`로 계산합니다.

---

## 3. EKS와 Node 공급 방식

### 3.1 kubeadm과 EKS

| 항목 | kubeadm | Amazon EKS |
| --- | --- | --- |
| Control Plane·etcd | 직접 운영 | AWS 관리 |
| Upgrade·인증서·백업 | 직접 관리 | EKS 관리 절차 활용 |
| IAM·AWS 서비스 연동 | 별도 구성 | EKS 기능과 Controller 활용 |
| 운영 자유도 | 높음 | 일부 제한 |
| 운영 부담 | 높음 | 상대적으로 낮음 |

Need U의 주요 인프라는 ALB, RDS, ElastiCache for Valkey, ECR, WAF와 IAM 등 AWS에 구성됩니다. Kubernetes도 AWS IAM·VPC·Load Balancer·Storage와 연동되는 EKS를 사용하면 별도의 연동 계층을 직접 구축하는 범위를 줄일 수 있습니다.

V3 플랫폼 팀은 Control Plane 자체보다 Workload의 배포·확장·관측과 장애 대응에 집중합니다. kubeadm은 API Server·etcd 고가용성, 인증서, Backup·복구, Version Upgrade를 직접 관리해야 하지만, EKS는 Control Plane과 etcd 운영을 AWS가 담당합니다.

EKS의 주요 이점은 다음과 같습니다.

- EKS Pod Identity를 이용한 Workload별 AWS 권한 관리
- AWS VPC CNI를 통한 VPC 기반 Pod Network
- AWS Load Balancer Controller를 통한 ALB 연동
- Managed Node Group을 통한 Node 등록·업데이트·교체 관리
- EKS Add-on을 통한 CoreDNS·VPC CNI 등 핵심 구성요소 관리

EKS는 Cluster 비용이 발생하고 지원 Version과 Control Plane 설정에 제약이 있으며 AWS 의존성이 커집니다. Need U에는 Scheduler·API Server·etcd를 직접 변경할 요구가 없고 주요 데이터·네트워크도 AWS에 있으므로, 제약보다 Control Plane 운영 부담을 줄이는 이점이 크다고 판단했습니다.

> Need U는 AWS 서비스 통합성을 유지하고 플랫폼 팀이 애플리케이션 운영에 집중하기 위해 Amazon EKS를 선택합니다.
> 

참고: [Amazon EKS](https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html) · [EKS Pod Identity](https://docs.aws.amazon.com/eks/latest/userguide/pod-identities.html)

### 3.2 Pod 실행 환경

| 방식 | 장점 | 단점 | 판단 |
| --- | --- | --- | --- |
| EC2 Node | DaemonSet·스토리지·네트워크 구성 제어 | Node 용량 관리 필요 | 선택 |
| Fargate | Node 운영 부담 감소 | DaemonSet·EBS 등 제약 | 제외 |
| Hybrid Node | 외부·온프레미스 서버 활용 | 외부 서버 운영 필요 | 제외 |

Need U는 모니터링 Agent와 네트워크·스토리지 관련 Node 구성요소를 사용할 수 있어 EC2 Node를 선택합니다.

### 3.3 EC2 Node 확장 방식

| 항목 | MNG + Cluster Autoscaler | MNG + Karpenter | EKS Auto Mode |
| --- | --- | --- | --- |
| 확장 기준 | 미리 정의한 Node Group | Pod 요구사항에 맞는 EC2 | AWS 관리형 자동 공급 |
| 장점 | 단순하고 예측하기 쉬움 | 다양한 Instance·Spot·통합에 유리 | 운영 부담이 가장 낮음 |
| 단점 | 유연한 비용 최적화가 제한적 | Controller·NodePool 운영 필요 | 추가 관리 요금, 제어 범위 감소 |

기본 용량은 Managed Node Group으로 사전에 확보합니다. 추가 Node 공급은 Cluster Autoscaler와 Karpenter 중 하나를 사용하며, 같은 Node Group을 두 도구가 동시에 제어하지 않습니다.


---

## 4. Cluster와 AZ 구성

### 4.1 가용성 목표

Need U의 가용성 SLI는 대표 사용자 요청의 성공률로 측정하고 월간 SLO는 **99.9%**로 설정합니다. 이는 30일 기준 약 **43.2분의 오류 예산**을 의미합니다.

| 항목 | 기준 |
| --- | --- |
| SLI | 대표 사용자 요청 중 정상 응답 비율 |
| SLO | 월간 99.9% |
| 오류 예산 | 30일 기준 약 43.2분 |
| 장애 목표 | Application Pod 1개와 AZ 1개 장애 시 서비스 지속 |

99.9% SLO가 3 AZ를 의무화하는 것은 아닙니다. 다만 Need U는 국내 대표 선물 서비스 규모에서 인증·추천·친구·익명 대화 등 주요 기능을 제공하므로, 발생 빈도는 낮아도 영향이 큰 AZ 장애를 설계 범위에 포함합니다.

### 4.2 Dev·Production Cluster 분리

| 환경 | 구성 | 목적 |
| --- | --- | --- |
| Dev | 별도 EKS, 2 AZ | 기능 통합·배포·Kubernetes 구성 확인 |
| Production | 별도 EKS, 3 AZ·초기 5 Node | 실제 서비스와 장애 대응 |
| Staging | 초기 미구축 | 부하테스트 때 추가 |

#### 동일 Cluster와 별도 Cluster 비교

| 항목 | 하나의 Cluster에서 Namespace로 분리 | Dev·Production 별도 Cluster |
| --- | --- | --- |
| 비용 | 낮음 | Cluster·Node 비용 증가 |
| 운영 대상 | 적음 | Cluster별 Upgrade·Add-on 관리 필요 |
| 장애 범위 | Control Plane 설정과 Cluster 구성요소 공유 | 환경별로 격리 |
| Production 보호 | Dev 자원 고갈·정책 오류가 영향을 줄 수 있음 | Dev 변경이 Production에 직접 전파되지 않음 |
| 환경 일관성 | 같은 Cluster라 동일함 | GitOps·Terraform으로 별도 관리 필요 |

Namespace는 애플리케이션 권한과 자원을 논리적으로 구분하지만 Cluster 전체 장애 범위를 분리하지는 않습니다. V3의 VPC CNI, NetworkPolicy, IngressClass, KEDA와 Controller는 Cluster 수준에 영향을 줄 수 있습니다. Dev에서 이를 잘못 변경하면 같은 Cluster의 Production Workload까지 영향을 받을 수 있습니다.

별도 Cluster는 비용과 Upgrade·Add-on 관리가 늘고 Dev와 Production 사이에 설정 차이가 생길 수 있습니다. 그러나 여러 팀이 Kubernetes 구성을 변경하므로 Production의 장애 범위를 분리하는 장점이 더 크다고 판단했습니다. Terraform Module, Helm Chart와 Argo CD로 환경 차이를 줄입니다.

상시 Staging Cluster는 비용과 관리 대상이 늘어나므로 초기에는 두지 않고 Production 전환 리허설이 필요할 때 추가합니다.

Dev는 Production 수준의 SLO와 Peak 처리 용량을 보장하는 환경이 아니라 기능·배포·네트워크 정책을 확인하는 환경입니다. Multi-AZ 동작은 확인하면서 Node·NAT Gateway 등 상시 비용을 줄이기 위해 **2 AZ**로 구성합니다. Production의 3 AZ 장애 용량 시험은 Dev의 목적에 포함하지 않습니다.

> Dev는 2 AZ, Production은 3 AZ의 별도 EKS Cluster로 구성하고 Staging은 필요할 때 구축합니다.
> 

### 4.3 Production 3 AZ 선택

목표는 단일 AZ 장애 직후 Auto Scaling으로 새 Node가 만들어질 때까지 기다리지 않고, 장애 전에 확보한 용량으로 Peak 트래픽을 처리하는 것입니다. 이는 AWS의 Static Stability 원칙과 관련됩니다.

| AZ 수 | AZ 1개 장애 후 | AZ별 필요 용량 | 전체 사전 용량 |
| --- | --- | --- | --- |
| 2 | 1개 AZ로 처리 | Peak 100% | Peak 200% |
| **3** | **2개 AZ로 분산** | **Peak 50%** | **Peak 150%** |
| 4 | 3개 AZ로 분산 | Peak 33.3% | Peak 133.3% |

**장점**

- AZ 하나가 중단되어도 두 AZ에 트래픽과 Pod를 분산할 수 있습니다.
- 단일 AZ 장애를 대비한 전체 사전 용량을 2 AZ의 200%보다 낮은 150%로 구성할 수 있습니다.
- 장애 후 한 AZ에 모든 서비스가 집중되는 2 AZ 구조보다 Node·Pod 배치 선택지가 많습니다.

**단점**

- 최소 Node와 NAT Gateway 등 AZ별 비용이 증가할 수 있습니다.
- Pod 수가 적으면 AZ별로 나뉘어 자원 활용률이 낮아질 수 있습니다.
- Node Group과 Network 구성 등이 복잡해집니다.
- RDS·Valkey·EBS 등 AZ 특성을 가진 자원과 데이터 전송 비용을 함께 고려해야 합니다.

3 AZ가 99.9% SLO를 자동으로 보장하지는 않습니다. Need U는 Peak 트래픽이 크고, AZ 장애 시 Auto Scaling 완료를 기다리는 동안 오류 예산을 소진할 수 있습니다. 2 AZ에서 Peak의 200%를 준비하는 비용과 장애 후 한 AZ에 집중되는 위험, 4 AZ의 추가 운영 복잡성을 비교해 **3 AZ와 150% 사전 용량**을 선택합니다.

> Production은 3 AZ로 구성하고 각 AZ에 Peak의 50%를 처리할 용량 확보를 목표로 합니다. 초기 Node·Pod 수가 이 용량을 보장하지는 않으며, 실제 처리량을 측정해 필요한 수량을 확정합니다.
> 

참고: [AWS Builders' Library — Static Stability](https://aws.amazon.com/builders-library/static-stability-using-availability-zones/) · [AWS Prescriptive Guidance — EKS Multi-AZ](https://docs.aws.amazon.com/prescriptive-guidance/latest/ha-resiliency-amazon-eks-apps/pod-eviction.html)

### 4.4 초기 Node 배치

| 구분 | 초기 수량 | 역할 |
| --- | --- | --- |
| `system-ng` | 2 | Argo CD, KEDA, Controller, 수집기 |
| `application-ng` | 3 | Frontend, Backend API, AI Worker, AI FastAPI |

System Node 2개는 서로 다른 AZ에 배치하고, Application Node는 초기에는 3 AZ에 하나씩 배치합니다. 이 수량은 배치 예시이며, AZ당 Peak 50% 처리 용량을 검증한 결과가 아닙니다. System Node를 분리하는 이유는 애플리케이션의 높은 부하가 배포·확장·관측 기능에 영향을 주지 않도록 하기 위해서입니다.

---

## 5. Namespace, Deployment, Service와 Node Group

### 5.1 Namespace

| Namespace | 역할 | 분리 이유 |
| --- | --- | --- |
| `frontend` | Next.js, 화면 경로용 Ingress | Repository·배포 주기 분리 |
| `backend` | Spring API·AI Worker·AI FastAPI, API 경로용 Ingress | 애플리케이션 실행 단위를 함께 관리하되 Image와 권한은 Workload별로 구분 |
| `argocd` | GitOps Controller | 배포 권한 분리 |
| `monitoring` | Metrics·Logs 수집기 | 관측 구성요소 분리 |
| `keda` | KEDA Controller | Queue Scaling 관리 |
| `kube-system` | CoreDNS·VPC CNI 등 | Kubernetes 핵심 구성요소 |

`frontend`와 `backend`에는 각각 RBAC, ResourceQuota와 LimitRange를 적용합니다.

- **ResourceQuota:** Namespace 전체가 사용할 수 있는 CPU·Memory·Pod 수의 상한
- **LimitRange:** 개별 Container의 Requests·Limits 기본값과 허용 범위

### 5.2 Deployment

| Namespace | Deployment | Image | 역할 |
| --- | --- | --- | --- |
| `frontend` | `frontend` | Next.js | SSR·Frontend 요청 처리 |
| `backend` | `auth-api` | 동일 Spring Image | 인증 요청 Pool |
| `backend` | `recommendation-api` | 동일 Spring Image | 추천 요청 Pool |
| `backend` | `social-api` | 동일 Spring Image | 친구·알림 요청 Pool |
| `backend` | `ai-api` | 동일 Spring Image | AI 대화 요청·SSE 연결 Pool |
| `backend` | `ai-worker` | 동일 Spring Image | V3 Stream 소비·AI FastAPI 호출(구현 예정) |
| `backend` | `ai-fastapi` | 별도 AI FastAPI Image | 대화·추천 로직, Vertex AI 모델 호출 |

Backend API Deployment는 동일한 Spring Image를 사용합니다. 각 Pod에는 현재 모든 API 코드가 들어 있지만, ALB가 Ingress의 URL 경로 규칙에 따라 서로 다른 실행 Pool로 요청을 보냅니다. 이를 통해 Pool별 Replica·Service·Auto Scaling을 조정할 수 있습니다. **기능 코드나 DB가 분리되는 MSA 전환은 아닙니다.**

현재 Spring 애플리케이션의 `@Scheduled` 작업과 Redis Pub/Sub 구독은 같은 Image를 사용하는 각 Pod에서도 시작될 수 있습니다. API Pool은 계획대로 분리하고, 스케줄러의 중복 실행 방지와 SSE 이벤트 전달이 의도대로 동작하는지는 **Dev 배포에서 검증**합니다. `ai-worker`는 V3 Stream 소비 기능과 AI FastAPI 호출 방식이 구현되면 별도 Deployment로 배포합니다.

### 5.3 Kubernetes Service 타입 비교

| 타입 | 동작 | 장점 | 단점 | Need U 판단 |
| --- | --- | --- | --- | --- |
| **ClusterIP** | Cluster 내부 전용 가상 IP 제공 | 내부 노출만 허용하고 Pod 교체에도 고정 주소 유지 | Cluster 외부에서 직접 접근 불가 | 선택 |
| **NodePort** | 모든 Node의 특정 Port를 외부에 개방 | 구성이 단순하고 외부에서 Node로 접근 가능 | Node Port 노출, Port 관리와 보안 부담 증가 | 제외 |
| **LoadBalancer** | Service마다 Cloud Load Balancer 생성 | Service를 외부에 바로 공개하기 쉬움 | 기능별 ALB·NLB가 늘어 비용과 관리 지점 증가 | 제외 |
| **ExternalName** | 외부 DNS 이름을 Kubernetes Service 이름으로 연결 | 외부 서비스를 내부 이름처럼 참조 가능 | Proxy·Health Check가 없고 일부 프로토콜에서 주의 필요 | 현재 불필요 |

Headless Service는 `clusterIP: None`으로 설정해 가상 IP와 기본 Load Balancing 없이 개별 Pod 주소를 DNS로 반환합니다. StatefulSet처럼 각 Pod를 직접 찾아야 할 때 유용하지만, Need U의 API는 정상 Replica 집합으로 접근하므로 사용하지 않습니다.

Need U는 공개 ALB를 외부 진입점으로 사용하고 WAF를 ALB에 연결합니다. ALB는 Ingress 규칙에 따라 경로별 Backend를 선택합니다. 따라서 Frontend와 기능별 Backend Service를 각각 외부에 공개할 필요가 없으며 내부에서만 접근 가능한 `ClusterIP`가 적합합니다.

Service마다 `LoadBalancer`를 사용하면 `auth`, `recommendation`, `social`마다 별도 Load Balancer가 생길 수 있습니다. 하나의 ALB에서 HTTP 경로를 분기해 Load Balancer 수와 비용, 인증서·WAF·보안 설정의 관리 지점을 줄입니다. ALB `ip` Target이 Pod에 직접 전달하므로 `NodePort`를 중간 경로로 사용할 이유도 없습니다.

참고: [Kubernetes Service](https://kubernetes.io/docs/concepts/services-networking/service/)

### 5.4 ClusterIP 적용

Frontend와 기능별 Backend 앞에는 `ClusterIP` Service를 둡니다.

```
외부 요청: ALB → 정상 Pod IP (`ip` Target)
내부 요청: Workload → ClusterIP Service → 정상 Pod
```

| Deployment | ClusterIP Service |
| --- | --- |
| `frontend` | `frontend` |
| `auth-api` | `auth` |
| `recommendation-api` | `recommendation` |
| `social-api` | `social` |
| `ai-api` | `ai` |
| `ai-fastapi` | `ai-fastapi` (내부 전용) |
| `ai-worker` | 없음 |

ClusterIP는 Pod의 변경 가능한 IP 대신 고정된 이름과 주소를 제공합니다. `ai-worker`는 외부 요청을 받지 않고 Stream을 소비하므로 일반 Service를 두지 않습니다. `ai-fastapi`는 Worker가 호출할 내부 `ClusterIP` Service만 두고 외부 Ingress에는 연결하지 않습니다.

### 5.5 Node Group

Node Group은 팀이 아니라 EC2 사양·중요도·구매 방식이 다를 때 분리합니다.

| Node Group | 배치 대상 | 분리 이유 |
| --- | --- | --- |
| `system-ng` | 플랫폼 Controller·수집기 | 애플리케이션 부하에서 플랫폼 기능 보호 |
| `application-ng` | Frontend·Backend·AI Worker·AI FastAPI | 범용 On-Demand 자원을 공유해 파편화 방지 |

---

## 6. 외부 트래픽과 Ingress

### 6.1 요청 경로

```text
브라우저 ──────────────────────────┐
Next.js SSR → NAT → 공개 도메인 ───┤
                                  ▼
                              ALB + WAF
                                  ├─ 화면 → frontend
                                  ├─ 인증 → auth
                                  ├─ 상품·추천 → recommendation
                                  ├─ 친구·알림 → social
                                  └─ AI 대화 → ai-api
```

브라우저와 SSR은 같은 공개 도메인과 경로 규칙을 사용합니다. Next.js의 `BACKEND_API_BASE_URL`에 공개 도메인을 설정하면 단일 Backend 주소를 유지할 수 있습니다. 다만 SSR은 NAT를 거쳐 ALB로 돌아오므로 지연·전송 비용과 NAT 가용성을 관측합니다. 내부 ALB는 두지 않습니다.

### 6.2 기능별 경로

| Service | 담당 경로 |
| --- | --- |
| `frontend` | API 이외의 화면 경로 |
| `auth` | `/api/v1/auth/...`, 기본 `/api/v1/users/...`, `/api/v1/guidance` |
| `recommendation` | 상품·추천·구매 확인 경로 |
| `social` | 친구·알림·푸시 구독 경로 |
| `ai` | `/api/v1/ai/conversations/...` |

`/api/v1/users/me/...`에 기능이 섞여 있어 구체적인 경로를 먼저 매칭합니다. 가변 ID가 들어간 `/api/v1/users/{userId}/gift-recommendations`는 초기에는 `auth`로 보냅니다. Backend Pool은 동일한 Spring Image를 실행하므로 처리할 수 있습니다. 배포 전 Controller 경로와 Ingress 규칙을 대조합니다. `ai-worker`는 Stream 소비자이므로 외부 경로가 없습니다. [Kubernetes Ingress 경로 매칭](https://kubernetes.io/docs/concepts/services-networking/ingress/#path-types)


### 6.3 외부 진입 방식 비교

Need U는 하나의 공개 주소로 들어온 HTTP 요청을 URL 경로에 따라 Frontend와 기능별 Backend로 분기해야 합니다. 외부 진입 방식과 경로 분기를 담당하는 위치를 함께 비교했습니다.

| 방식 | HTTP 경로 분기 | 장점 | Need U 판단 |
| --- | --- | --- | --- |
| **ALB** | ALB가 직접 분기 | 공개 진입점에서 Pod로 바로 전달하고 WAF를 연결할 수 있음 | **선택** |
| NLB | NLB 자체는 분기하지 못함 | TCP·UDP와 고정 IP가 필요한 서비스에 적합 | 단독으로는 URL 경로 분기 요구를 처리할 수 없음 |
| API Gateway | API Gateway가 직접 분기 | API Key·사용량 관리 등 API 관리 기능 제공 | 현재 요구에는 관리 계층과 비용이 추가됨 |
| NLB + Envoy | EKS의 Envoy Pod가 분기 | 재시도·타임아웃·Rate Limit 등 세밀한 트래픽 정책 제공 | 프록시 Pod의 용량·배포·장애 대응이 추가됨 |
| NLB + HAProxy | EKS의 HAProxy Pod가 분기 | HTTP 요청 조건에 따른 세밀한 분기 가능 | 현재 경로는 ALB로 처리할 수 있어 운영 부담이 추가됨 |
| NLB + NGINX | EKS의 NGINX Pod가 분기 | HTTP 프록시 설정과 경로 제어가 유연함 | 현재 경로는 ALB로 처리할 수 있어 운영 부담이 추가됨 |

```text
ALB:          사용자 → ALB(경로 분기) → Pod
API Gateway:  사용자 → API Gateway(경로 분기) → Backend
NLB + 프록시:  사용자 → NLB → 프록시 Pod(경로 분기) → Pod
```

NLB + 프록시는 가능한 구성 예시이며, Envoy·HAProxy·NGINX에 NLB가 반드시 필요한 것은 아닙니다. 이 구성에서는 프록시가 URL 경로를 읽고, NLB는 요청을 프록시까지 전달합니다. AWS WAF는 NLB에 직접 연결할 수 없으므로 WAF를 적용하려면 별도의 공개 진입 구성을 검토해야 합니다.

Need U는 현재 URL 경로 분기, WebSocket·SSE 전달, Health Check가 필요합니다. **ALB가 이 요구를 처리**하고, IngressGroup으로 Frontend와 Backend가 ALB 하나를 공유할 수 있습니다. 따라서 프록시 Pod와 별도 API 관리 계층을 추가하지 않는 ALB를 선택합니다. 향후 게이트웨이 차원의 세밀한 정책이나 ALB 한도 문제가 실제로 생기면 다른 방식을 다시 검토합니다.

[ALB 경로 규칙](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/rule-condition-types.html)·[AWS WAF 보호 대상](https://docs.aws.amazon.com/waf/latest/developerguide/how-aws-waf-works-resources.html)·[Envoy Gateway](https://gateway.envoyproxy.io/docs/concepts/)·[HAProxy Ingress Controller](https://www.haproxy.com/documentation/kubernetes-ingress/)· [IngressGroup](https://kubernetes-sigs.github.io/aws-load-balancer-controller/latest/guide/ingress/annotations/#ingressgroup)

### 6.4 Ingress 선택과 ALB 관리

| 방식 | 경로·권한 관리 | 판단 |
| --- | --- | --- |
| **Ingress + IngressGroup** | Namespace별 Ingress를 공유 ALB에 묶고 플랫폼 팀이 변경 검토 | 현재 경로와 운영 방식에 적합 |
| Gateway API | Gateway와 HTTPRoute의 소유권을 분리 | 현재는 추가 리소스·검증 부담이 큼 |

`frontend`와 `backend` Namespace에 각각 Ingress를 두고 IngressGroup으로 **ALB 하나를 공유**합니다. 플랫폼 팀은 공통 설정·변경 권한·경로 충돌을 관리합니다. Backend의 구체적인 `/api/v1/...` 규칙이 Frontend의 `/`보다 우선하도록 검증합니다. [IngressGroup](https://kubernetes-sigs.github.io/aws-load-balancer-controller/latest/guide/ingress/annotations/#ingressgroup)

공통 설정은 `IngressClassParams`에 둡니다. 애플리케이션 Ingress에는 경로 규칙만 둡니다.

| 설정 주체 | 관리 항목 |
| --- | --- |
| Terraform | ACM 인증서·WAF Web ACL과 규칙 생성 |
| 플랫폼 팀의 `IngressClassParams` | IngressGroup, 인증서 ARN, HTTPS 전환, WAF ARN, 공개 ALB, `ip` Target, 유휴 시간, 허용 Namespace |
| 애플리케이션 Ingress | 담당 URL 경로와 `ClusterIP` Service |

Terraform 출력의 인증서·WAF ARN은 환경별 GitOps `platform/ingress` Values에 기록해 Helm 설정으로 전달합니다. ACM 관리형 갱신에서는 인증서 ARN이 유지되므로 재발급·교체 시에만 Values를 바꿉니다. [ACM 관리형 갱신](https://docs.aws.amazon.com/acm/latest/userguide/managed-renewal.html) `ip` Target은 ALB가 NodePort 대신 Pod IP로 보내고 Pod 상태를 직접 확인하도록 합니다. 사용 중인 Controller 버전에서 `IngressClassParams` 필드 지원을 확인합니다. [IngressClassParams](https://kubernetes-sigs.github.io/aws-load-balancer-controller/latest/guide/ingress/ingress_class/) · [ALB Target Type](https://kubernetes-sigs.github.io/aws-load-balancer-controller/latest/guide/ingress/annotations/#traffic-routing)

### 6.5 HTTPS·WAF·NAT

- **HTTPS:** 사용자가 ALB에 접속하는 구간을 암호화합니다. 현재 ALB와 Pod 사이는 VPC 내부에서 HTTP로 통신합니다. [ACM 인증서 갱신](https://docs.aws.amazon.com/acm/latest/userguide/managed-renewal.html)
- **WAF:** 들어오는 요청을 검사합니다. 요청 제한 규칙은 처음에 차단하지 않고 기록만 보며 확인한 뒤 적용합니다. [AWS WAF 규칙 시험](https://docs.aws.amazon.com/waf/latest/developerguide/web-acl-testing-prep.html)
- **NAT:** Next.js가 공개 주소로 Backend를 부를 때 거치는 출구입니다. 이 때문에 WAF가 여러 SSR 요청을 한 IP의 요청으로 셀 수 있습니다. Production에는 AZ별 NAT를 둡니다. [WAF IP 집계](https://docs.aws.amazon.com/waf/latest/developerguide/waf-rule-statement-type-rate-based-aggregation-options.html)

### 6.6 SSE·WebSocket

ALB의 기본 유휴 시간은 60초입니다. 현재 Backend SSE Heartbeat 기본값은 25초입니다. WebSocket Heartbeat는 구현 후 확인하고 필요하면 ALB 유휴 시간을 조정합니다. Health Check는 일반 HTTP 경로를 사용합니다. [ALB 유휴 시간](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/edit-load-balancer-attributes.html)

### 결정

> 공개 ALB 하나와 WAF를 진입점으로 사용합니다. Namespace별 Ingress는 IngressGroup으로 공유하고, 공통 설정은 플랫폼 팀이 관리합니다. 브라우저와 SSR은 같은 경로 규칙을 사용하며 SSR의 NAT 경로와 WAF 집계를 운영 지표로 확인합니다.

---

## 7. Pod Network: AWS VPC CNI

### 7.1 네트워크 구성요소의 역할

| 구성요소 | 역할 |
| --- | --- |
| **CNI** | Pod에 IP를 할당하고 통신 경로를 구성 |
| **ALB·Ingress** | URL 경로에 따라 요청을 받을 Pod 집합 선택 |
| **NetworkPolicy** | Pod의 수신·송신 연결을 IP·Port 기준으로 제한 |

Ingress는 `/api/v1/products/...` 같은 **HTTP 경로**를 구분합니다. NetworkPolicy는 URL을 구분하지 않으며, 선택한 Pod가 연결을 주고받을 수 있는지만 제어합니다. [Kubernetes NetworkPolicy](https://kubernetes.io/docs/concepts/services-networking/network-policies/)

### 7.2 CNI 비교와 선택

| 방식 | Pod 네트워크 구성 | Need U 판단 |
| --- | --- | --- |
| **AWS VPC CNI** | Pod에 VPC IP 할당 | AWS VPC·ALB `ip` Target과 연동이 단순해 선택 |
| **Calico** | 직접 라우팅 또는 IP-in-IP·VXLAN 등 사용 | 다양한 연결 방식과 확장 정책이 현재 필수 요구는 아님 |
| **Cilium** | eBPF 기반 네트워크·정책·관측 | 고급 정책·관측을 위해 별도 구성요소를 운영해야 함 |
| **Antrea** | Open vSwitch 기반 네트워크·정책 | OVS 기반 기능 요구가 없음 |

Flannel은 Pod 연결에 집중하며 단독으로는 NetworkPolicy를 집행하지 않아 우선 후보에서 제외합니다. AWS는 EC2 기반 EKS에서 VPC CNI를 직접 지원하며, 대체 CNI 사용 시 자체 문제 해결 역량이나 별도 지원을 권고합니다. [AWS — EKS 대체 CNI](https://docs.aws.amazon.com/eks/latest/userguide/alternate-cni-plugins.html)

**Need U의 선택 근거는 애플리케이션 Pod끼리 다른 Node에서 직접 호출하기 때문이 아닙니다.**

현재 주요 경로는 `ALB → Pod`, `Pod → RDS·Valkey`, `AI Worker → Valkey·AI FastAPI`, `AI FastAPI → Vertex AI`입니다. Pod에 VPC IP를 부여하는 AWS VPC CNI가 이 AWS 중심 구성에 적합하므로 선택합니다. 다른 Node의 Pod와 통신할 수 있는 기능은 유지하지만, 현재 애플리케이션의 주요 호출 경로로 가정하지 않습니다.

VPC CNI는 Pod가 VPC IP를 사용하므로 3개 AZ의 Subnet IP 여유와 Node당 Pod 수를 산정해야 합니다. ALB의 `ip` Target이 VPC CNI에서만 가능한 기능이라는 의미는 아닙니다. [AWS — EKS 네트워킹](https://docs.aws.amazon.com/eks/latest/best-practices/networking.html)

### 7.3 실제 통신과 접근 정책

| 통신 | 실제 용도 | 확인할 정책 |
| --- | --- | --- |
| 브라우저 → WAF가 연결된 ALB → API Pod | 일반 API·SSE·WebSocket | Ingress 경로, ALB 보안 설정, Pod 수신 허용 |
| Next.js Pod → 공개 도메인 → WAF가 연결된 ALB → API Pod | 인증·SSR 데이터 조회 | Next.js 송신과 ALB에서 Pod로 들어오는 연결 허용 |
| API Pod → RDS·Valkey | DB·Cache·Lock·Pub/Sub | Pod 송신 정책과 대상 Security Group |
| AI Worker → Valkey·AI FastAPI | Stream 소비·AI 로직 호출 | Worker의 송신과 FastAPI의 수신 허용 |
| AI FastAPI → Vertex AI | GPU 모델 추론 호출 | 외부 HTTPS 송신과 GCP 인증 |
| Pod → CoreDNS | DNS 이름 조회 | DNS 통신 허용 |

V3에서는 Next.js의 `BACKEND_API_BASE_URL`을 공개 도메인으로 설정하므로 Frontend Pod가 Backend Pod를 직접 호출하는 정책을 가정하지 않습니다. 현재 코드에서 Backend Pod 사이의 직접 HTTP 호출은 확인되지 않았습니다. Redis Pub/Sub를 통한 이벤트 공유는 Pod 간 직접 HTTP 호출과 구분합니다.

NetworkPolicy는 Label로 적용할 Pod를 선택합니다. 기본 Deny를 적용할 때는 위 표의 통신과 Health Check를 함께 허용해야 합니다. 특히 ALB `ip` Target의 요청·Health Check가 차단되지 않는지 Dev에서 확인합니다. [Kubernetes NetworkPolicy](https://kubernetes.io/docs/concepts/services-networking/network-policies/)

VPC CNI의 NetworkPolicy 기능은 별도 활성화가 필요합니다. 새 Pod에 정책이 적용되기 전 잠시 통신이 허용되는 동작을 피하려면 `strict` 모드를 검토합니다. 이 경우 DNS 등 필수 허용 정책을 먼저 준비해야 합니다. [AWS — EKS NetworkPolicy 적용 모드](https://docs.aws.amazon.com/eks/latest/userguide/cni-network-policy-configure.html)

### 결정

> Need U는 ALB가 Pod IP로 요청을 전달하고 Pod가 AWS 자원과 통신할 네트워크로 **AWS VPC CNI**를 사용합니다. HTTP 경로별 분기는 **ALB·Ingress**, 필요한 연결의 허용 범위는 **NetworkPolicy**가 담당합니다. 접근 정책은 실제로 확인된 통신을 기준으로 작성합니다.
> 

---

## 8. Auto Scaling과 Replica

| Deployment | 최소 | 초기 최대 | 확장 기준 | 함께 관측할 지표 |
| --- | --- | --- | --- | --- |
| `frontend` | 3 | 6 | HPA: CPU 60% | RPS·p95 |
| `auth-api` | 3 | 6 | HPA: CPU 60% | RPS·오류율 |
| `recommendation-api` | 3 | 6 | HPA: CPU 60% | RPS·DB Pool 대기 |
| `social-api` | 3 | 6 | HPA: CPU 60% | RPS·알림 SSE 연결 수 |
| `ai-api` | 3 | 6 | HPA: CPU 60% | RPS·AI 대화 SSE 연결 수 |
| `ai-worker` | 2 | 4 | KEDA: Stream Lag | Pending 수·대기시간 |
| `ai-fastapi` | 미정 | 미정 | 호출량·응답시간 측정 후 결정 | p95·오류율·Vertex AI 동시 호출 |
- Frontend와 각 API의 최소 3개는 3 AZ 분산을 위한 초기 가용성 값이며, AZ 장애 후 Peak 처리 용량을 보장하는 수치는 아닙니다.
- Frontend와 각 API의 최대 6개는 AZ당 1개에서 2개로 확장하는 초기 검증 상한입니다.
- HPA CPU Target은 60%로 시작합니다.
- `topologySpreadConstraints`로 AZ 분산을 제어합니다.
- VPA는 추천값만 수집하고 Helm Values에 수동 반영합니다.

Frontend와 Backend API는 요청 처리량이 CPU 사용량과 함께 증가하므로 HPA를 사용합니다. AI FastAPI의 최소·최대 Replica와 확장 기준은 호출량·응답시간 측정 후 정합니다. AI Worker는 Vertex AI 응답을 기다리는 동안 CPU가 낮아도 작업이 쌓일 수 있으므로 CPU가 아니라 Valkey Streams Lag를 기준으로 KEDA가 확장합니다. 최대 Worker 수는 Vertex AI Quota와 전역 동시 요청 제한을 넘지 않아야 합니다.

---

## 9. AI 추론 플랫폼

```text
Backend API → Valkey Stream → AI Worker → AI FastAPI(EKS)
                                           ↓ HTTPS + GCP WIF
                                   Vertex AI Endpoint·vLLM
                                           ↓ 결과 반환
                                   AI Worker → RDS·Pub/Sub → Backend SSE → 사용자
```

- **AI FastAPI는 EKS**에서 대화·추천 로직을 실행하고, GPU 모델만 **GCP Vertex AI**의 vLLM Custom Container에서 서빙합니다.
- AI Worker는 Stream 작업을 소비하고 FastAPI의 내부 Service를 호출합니다. Worker→FastAPI 요청·응답과 **RDS 결과 저장·이벤트 발행 주체**는 AI·Backend 팀이 구현 전에 확정합니다. 위 결과 경로는 목표 흐름이며 현재 구현 완료를 의미하지 않습니다.
- 모델 Artifact는 GCS, Container Image는 Artifact Registry에 저장합니다. Vertex AI 호출 인증은 AI FastAPI의 GCP Workload Identity Federation을 사용합니다.
- 약 8분의 모델 기동시간을 고려해 Production에서는 Scale-to-zero를 사용하지 않습니다. GPU·Region·Replica·Quota·장애 정책은 별도 설계에서 관리합니다.

상세 설계: [AI 추론 플랫폼 및 멀티 클라우드 도입 결정](https://github.com/100-hours-a-week/KTB4-4th-wiki/wiki/AI-%EC%B6%94%EB%A1%A0-%ED%94%8C%EB%9E%AB%ED%8F%BC-%EB%B0%8F-%EB%A9%80%ED%8B%B0-%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-%EB%8F%84%EC%9E%85-%EA%B2%B0%EC%A0%95)

---

## 10. Valkey와 Worker 복구

### 10.1 Redis OSS와 Valkey

| 항목 | Redis OSS | Valkey |
| --- | --- | --- |
| 관리 | Redis Ltd. 중심 | Linux Foundation 산하 |
| 라이선스 | 버전별 상이 | BSD 3-Clause |
| Pub/Sub·Lock·Streams | 지원 | 호환 지원 |
| ElastiCache | 지원 | 지원, 비용상 이점 |

<img width="940" height="314" alt="Redis OSS와 Valkey 비용 비교" src="https://github.com/user-attachments/assets/a34decac-ddd7-452a-a26c-156f0d74b99a" />

두 엔진 모두 Need U에 필요한 Pub/Sub·Lock·Streams를 지원합니다. 서울 리전 온디맨드 가격표(2026-10-28 확인 기준)의 `cache.t4g.small` 시간당 단가를 Redis OSS $0.0470, Valkey $0.0376으로 두면, 노드 4개를 월 730시간 운영할 때 각각 $137.24와 $109.79로 Valkey가 20% 낮습니다. 이는 A·B 각각 Primary 1대와 Replica 1대를 둔 비교값이며 실제 청구액에는 데이터 전송 등 다른 항목이 추가될 수 있습니다. 기존 Spring Redis Client와 명령 호환성을 검증하는 조건으로 V3에는 ElastiCache for Valkey를 선택합니다. 이 금액은 비교한 구성의 예상치이며, V3의 두 Cluster와 복제 Node를 포함한 총비용은 별도 산정합니다.

### 10.2 Cluster 분리

| 저장소 | 역할 |
| --- | --- |
| Valkey A | OAuth, Rate Limit, Cooldown, 일반 Lock, Pub/Sub |
| Valkey B | AI·대량 알림 Stream, Consumer Group, AI 대화 Lock |

사용자 요청·실시간 전달용 A와 작업의 대기·완료 여부를 추적하는 B를 분리해 Queue 부하가 로그인·Rate Limit에 전파되는 범위를 줄입니다. AI 대화 Lock은 Stream 작업 등록과 함께 처리하므로 B에 둡니다. 두 Cluster는 Multi-AZ와 Automatic Failover를 적용합니다.

### 10.3 전환과 복구

Stream용 Valkey B를 새로 도입해 AI 작업을 전환합니다. 기존 V2 ElastiCache Redis OSS는 백업·호환성·재연결 동작을 확인한 뒤 Valkey 엔진으로 업그레이드하여 A로 사용합니다. 현재 V2는 단일 Node이므로 엔진 전환 중 요청 중단 가능성을 고려해 작업 시간을 정합니다. 기존 저장소를 A로 전환하므로 별도의 ‘기존 Redis 제거’ 단계는 없습니다. [ElastiCache Redis OSS → Valkey 전환 및 업그레이드 주의사항](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/VersionManagement.HowTo.html)

```
AI 요청
→ RDS PENDING 저장
→ Valkey Stream 등록
→ Worker가 AI FastAPI 호출
→ AI FastAPI가 Vertex AI 호출 후 결과 반환
→ RDS 결과 저장·이벤트 발행(담당 주체 확정 필요)
→ XACK
```

- Worker 중단 시 다른 Worker가 Pending 작업을 회수합니다.
- 애플리케이션 작업 ID로 멱등성을 보장합니다.
- RDS에는 `PENDING`인데 Stream에 없는 작업이나 Valkey 데이터 유실로 사라진 작업은 RDS 기록을 기준으로 다시 등록합니다.
- Queue 적체 시 KEDA Scale-out 후 한도를 넘으면 신규 요청을 제한합니다.

---

## 11. Database와 Batch

### Database

영구 데이터는 EKS 밖의 RDS for MySQL Multi-AZ에 저장합니다. MySQL 복제·백업·Failover를 Kubernetes에서 직접 운영할 필요가 없기 때문입니다.

Pod 증가에 따라 DB 연결 수도 증가하므로 다음을 함께 산정합니다.

```
최대 Backend Pod 수 × Pod별 Hikari Pool 크기
≤ RDS 허용 연결 수
```

### AI 상품 카탈로그 Batch

API Pod 내부 Scheduler 대신 Kubernetes CronJob으로 실행합니다.

- API Pod 확장에 따른 중복 실행을 줄입니다.
- API와 Batch의 CPU·Memory를 분리합니다.
- 실행 결과와 실패를 독립적으로 관리합니다.
- `catalog_sync` 이후 `catalog_enrich`를 순차 실행합니다.
- 재실행 가능한 멱등 처리와 실패 Alert를 적용합니다.

---

## 12. GitOps와 CI/CD 배포 전략

### 12.1 도구별 역할

| 도구 | 역할 |
| --- | --- |
| Terraform | VPC, EKS, Node Group, RDS, Valkey, IAM, WAF와 ALB 관련 보안 설정, GCP 인프라 |
| Helm | Deployment, Service, Ingress, NetworkPolicy, HPA, KEDA, CronJob Template |
| GitHub Actions | Test, Image Build, ECR Push, 배포 승인과 GitOps 값 갱신 |
| Argo CD | GitOps 저장소의 Helm 설정을 EKS에 지속 동기화 |

Terraform은 Cloud Infrastructure와 Argo CD Bootstrap까지만 관리합니다. 애플리케이션 Kubernetes Resource는 Helm으로 정의하고 Argo CD만 Cluster에 반영합니다. CI가 Production Cluster에 직접 `kubectl apply`하지 않으므로 Git이 배포 상태의 기준입니다.

### 12.2 GitOps 도구 비교

| 방식 | 장점 | 단점 | 판단 |
| --- | --- | --- | --- |
| Argo CD | Web UI, Application Health, Drift 감지·Self Heal | Controller 운영 필요 | 선택 |
| Flux CD | Git 중심 자동화가 단순함 | 기본 Web UI가 없음 | 제외 |
| GitHub Actions 직접 배포 | Pipeline이 단순함 | Cluster 자격 증명이 필요하고 지속적인 Drift 감지 없음 | 제외 |

Need U는 기능별 Deployment와 Dev·Production의 Sync·Health 상태를 한 화면에서 확인하고, 수동 변경으로 생긴 Git과 Cluster의 차이를 감지하기 위해 Argo CD를 선택합니다.

### 12.3 Helm Chart 구조

Need U는 **공통 Application Chart와 서비스·환경별 Values**를 사용합니다. Frontend와 Backend API는 Deployment·Service·Probe·Auto Scaling 구조가 유사하므로 공통 Template을 재사용하고 차이만 Values로 관리합니다.

```
gitops/
├─ charts/
│  └─ application/
│     ├─ Chart.yaml
│     ├─ values.yaml
│     └─ templates/
│        ├─ deployment.yaml
│        ├─ service.yaml
│        ├─ serviceaccount.yaml
│        ├─ configmap.yaml
│        ├─ hpa.yaml
│        ├─ scaledobject.yaml
│        └─ pdb.yaml
├─ environments/
│  ├─ dev/
│  │  ├─ frontend.yaml
│  │  ├─ backend-image.yaml
│  │  ├─ auth-api.yaml
│  │  ├─ recommendation-api.yaml
│  │  ├─ social-api.yaml
│  │  ├─ ai-api.yaml
│  │  ├─ ai-worker.yaml
│  │  └─ ai-fastapi.yaml
│  └─ production/
│     ├─ frontend.yaml
│     ├─ backend-image.yaml
│     ├─ auth-api.yaml
│     ├─ recommendation-api.yaml
│     ├─ social-api.yaml
│     ├─ ai-api.yaml
│     ├─ ai-worker.yaml
│     └─ ai-fastapi.yaml
└─ platform/
   ├─ argocd/
   ├─ ingress/
   └─ network-policy/
```

| 구분 | 관리 방식 |
| --- | --- |
| Frontend·API | Deployment, ClusterIP Service, HPA, Probe 사용 |
| AI Worker | Service와 HPA 비활성화, KEDA와 Worker Probe 사용 |
| AI FastAPI | 별도 Image·Deployment, 내부 ClusterIP Service와 Probe 사용; 확장값은 검증 후 결정 |
| Ingress·NetworkPolicy | Application Chart와 분리해 플랫폼 영역에서 관리 |

AI Worker에 HTTP Service와 HPA가 자동 생성되지 않도록 Template을 조건부로 구성합니다. 공유 ALB의 Ingress 설정은 애플리케이션 배포 때마다 함께 변경되지 않도록 별도 Chart 또는 Argo CD Application으로 관리합니다.

### 12.4 Argo CD Application 구성

Argo CD Application은 환경과 독립 배포 단위별로 구성합니다.

```
Argo CD
├─ Dev Cluster
│  ├─ frontend
│  ├─ auth-api
│  ├─ recommendation-api
│  ├─ social-api
│  ├─ ai-api
│  ├─ ai-worker
│  ├─ ai-fastapi
│  └─ platform
└─ Production Cluster
   ├─ frontend
   ├─ auth-api
   ├─ recommendation-api
   ├─ social-api
   ├─ ai-api
   ├─ ai-worker
   ├─ ai-fastapi
   └─ platform
```

애플리케이션 Workload는 기능별 Sync·Health와 Rollback 범위를 분리합니다. Ingress·NetworkPolicy는 플랫폼 팀이 관리하는 별도 Application으로 두어 애플리케이션 배포 권한과 분리합니다. 반복되는 Application 정의는 ApplicationSet으로 생성할 수 있습니다.

Namespace, RBAC, ResourceQuota와 LimitRange는 플랫폼 Application이 먼저 생성합니다. Workload Application은 이미 존재하는 `frontend`, `backend` Namespace에 배포하며 임의로 Namespace를 생성하지 않습니다.

Workload Application에서는 `CreateNamespace=true`를 사용하지 않습니다. Argo CD Sync 순서는 플랫폼 Application을 먼저 적용한 뒤 Workload Application을 배포하도록 구성합니다.

### 12.5 V2에서 V3로 변경되는 부분

V2의 GitHub Actions는 Test·Image Build·ECR Push·환경별 승인을 이미 담당합니다. V3에서는 이 흐름을 유지하면서 실제 배포 명령을 GitOps 방식으로 변경합니다.

| 시점 | 확인 항목 |
| --- | --- |
| Application PR | Lint, Unit Test, Build Test |
| GitOps 값 변경 | `helm lint`, `helm template`, Manifest Schema 검사 |
| Merge 후 | Docker Build, 취약점 Scan, ECR Push, Digest 추출 |
| Dev 배포 후 | Argo CD Sync·Health, Probe, Smoke Test |
| Production 승격 | SHA·Digest·Dev 배포 이력 확인, 승인 |

| V2 ECS | V3 EKS |
| --- | --- |
| `aws ecs update-service`로 배포 | GitOps 값 파일의 Image Tag 변경 |
| ECS Service 안정 상태 확인 | Argo CD Sync·Health 확인 |
| 이전 Task Definition으로 롤백 | 이전 Production SHA로 GitOps 값 복원 |

<img width="1100" height="500" alt="V2 ECS와 V3 EKS 배포 흐름 비교" src="https://github.com/user-attachments/assets/872661db-94ca-4673-8322-7107ab861a84" />



```
dev Branch Merge
→ GitHub Actions Test
→ Image Build
→ Git SHA Tag로 ECR Push
→ GitOps Repository의 Dev Values 변경
→ Argo CD가 Dev EKS에 Sync
→ Dev 확인

Production 배포 실행
→ 배포할 SHA 입력
→ main 이력·Dev 배포 이력·ECR Image 존재 확인
→ GitHub Environment 승인
→ Production Values의 Image Tag 변경
→ Argo CD가 Production EKS에 Sync
→ Rolling Update
→ Sync·Health와 서비스 지표 확인
```

Staging Cluster는 초기에는 운영하지 않으므로 기본 배포 경로는 Dev와 Production 두 단계입니다. 부하테스트 때 필요해지면 Staging을 추가하고 같은 Image를 재빌드하지 않고 승격합니다.

### 12.6 GitOps 저장소와 동시 변경

FE와 Backend Workflow가 같은 파일을 동시에 수정하지 않도록 Values를 Component별로 분리합니다. 동일 Component의 배포가 겹치지 않도록 GitHub Actions `concurrency`를 적용하고, Push 충돌 시 최신 변경을 다시 받아 재시도합니다.

Backend의 API Pool 네 개와 AI Worker는 하나의 `needu-backend` Spring Image를 공유하고, AI FastAPI는 별도 Image로 배포합니다. Image Digest는 환경별 `backend-image.yaml` 한 곳에서 관리합니다. Image 변경 시 모든 Backend Deployment가 함께 업데이트될 수 있습니다. Replica·Probe·HPA는 Pool별로 설정하지만, 실제 실행 역할까지 분리하려면 Worker 전용 실행 설정과 기존 Scheduler·Subscriber의 중복 실행 방지 검증이 필요합니다.

Production 승인은 Application Repository의 GitHub Environment에서 한 번만 수행합니다. 승인된 Workflow가 전용 Bot 계정으로 GitOps 저장소를 갱신하며 Bot 이외의 직접 변경은 Branch Protection으로 제한합니다.

### 12.7 Image Tag·Digest와 승격

| 방식 | 판단 이유 |
| --- | --- |
| `latest` | 같은 Tag의 내용이 바뀌어 추적·Rollback이 어려우므로 사용하지 않음 |
| Version Tag | Release 번호 관리가 추가로 필요 |
| Git SHA | Source Commit과 Image를 바로 연결할 수 있어 선택 |
| Image Digest | 가장 정확한 식별자이므로 SHA Tag와 함께 기록 |
- ECR Tag는 Git SHA를 사용하고 Tag Immutability를 활성화합니다.
- Dev에서 확인한 Image를 재빌드하지 않고 Production으로 승격합니다.
- Backend Deployment는 같은 Backend Image Tag를 공유합니다.
- Helm Values에는 가능하면 `repository@sha256:digest`를 기록해 배포 Image를 고정하고, Git SHA Tag는 Source Commit 추적에 사용합니다.

### 12.8 Rollout 방식

| 방식 | 장점 | 단점 | 판단 |
| --- | --- | --- | --- |
| Rolling Update | Kubernetes 기본 기능, 추가 도구 불필요 | 구·신 버전이 잠시 함께 실행됨 | 선택 |
| Blue/Green | 전환과 원복이 빠름 | 순간적으로 약 2배의 Pod 자원 필요 | 제외 |
| Canary | 일부 트래픽으로 점진적 확인 | Traffic Weight와 별도 Controller 필요 | 제외 |

Need U는 카나리 배포를 요구하지 않고 Blue/Green의 추가 자원도 필요하지 않으므로 Deployment의 Rolling Update를 사용합니다.

```yaml
maxSurge: 1
maxUnavailable: 0
minReadySeconds: 10
progressDeadlineSeconds: 600
```

새 Pod가 Startup·Readiness Probe를 통과하고 10초 동안 Ready 상태를 유지한 후 기존 Pod를 종료합니다. 600초 안에 Rollout이 진행되지 않으면 실패 상태로 표시합니다. 기능별 Backend Deployment가 동시에 배포되면 Deployment마다 Surge Pod가 생기므로 Application Node에 여유 자원을 확보합니다.

### 12.9 Production 승격과 Rollback

Production 배포는 다음 조건을 만족하는 SHA만 허용합니다.

- `main` 이력에 포함된 Commit
- ECR에 존재하는 불변 Image
- Dev에 배포된 이력이 있는 Image

Rollback은 이전 Production SHA로 Production Values를 되돌리는 전용 Workflow를 사용합니다. 긴급 상황을 제외하면 GitOps 저장소를 사람이 직접 수정하지 않습니다.

Rollback Workflow는 Dev와 동일 SHA인지 확인하는 조건만 생략하고, 다음 조건은 유지합니다.

- `main` 이력에 포함됨
- ECR Image가 존재함
- 과거 Production 배포 이력이 있음
- GitHub Environment 승인 완료

Argo CD는 이전 SHA를 다시 Rolling Update하므로 즉시 전환되지는 않습니다. Rollback 완료 여부도 Argo CD Sync·Health와 서비스 지표로 확인합니다.

### 12.10 배포 안전장치

- 새 Pod가 준비되지 않거나 배포 중 5xx가 증가하면 배포 실패로 감지하고 알립니다.
- Production 배포 전 Image 취약점을 검사하고, Argo CD의 배포 상태를 확인합니다.
- 기존 Pod는 새 요청을 중단한 뒤 처리 중인 요청을 마칠 시간을 두고 종료합니다.
- GitHub Actions는 OIDC로 AWS에 접근하며 Cluster 자격 증명을 보관하지 않습니다.

SSE·WebSocket 재연결과 메시지 호환 방식은 애플리케이션 설계에서 정합니다.

### 12.11 Terraform 변경 흐름

애플리케이션 배포와 인프라 변경은 같은 Workflow에서 처리하지 않습니다.

```
Terraform 변경 PR
→ fmt·validate·정적 검사
→ terraform plan 생성
→ Review·승인
→ main Merge
→ Production Environment 승인
→ terraform apply
```

- Dev와 Production의 State를 분리해 잘못된 변경의 범위를 제한합니다.
- Apply는 저장된 Plan과 동일한 변경만 실행합니다.
- Production Apply는 GitHub Environment 승인을 요구합니다.
- EKS 내부 애플리케이션 Resource는 Terraform으로 중복 관리하지 않습니다.

### 결정

> GitHub Actions는 Test·Image Build·승인을 담당하고 Argo CD는 GitOps 저장소의 선언 상태를 EKS에 반영합니다. Image는 Git SHA로 식별해 Dev에서 확인한 동일 Image를 Production에 승격합니다. Production은 승인 후 Rolling Update로 배포하고 이전 Production SHA를 지정하는 전용 Workflow로 Rollback합니다.
> 

---

## 13. ConfigMap·Secret·IAM

| 종류 | 관리 위치 |
| --- | --- |
| 비밀이 아닌 애플리케이션 설정 | ConfigMap |
| 여러 서비스가 공유하는 운영 설정 | Parameter Store |
| 기존 비밀값 | Parameter Store SecureString 유지 |
| 자동 교체가 필요한 비밀값 | Secrets Manager |

모든 비밀값을 즉시 Secrets Manager로 이전하지 않습니다. Git·Helm Values·Terraform 코드에는 Secret 원문을 저장하지 않습니다.

- AWS 권한은 Workload별 ServiceAccount와 EKS Pod Identity로 최소화합니다.
- Vertex AI를 호출하는 AI FastAPI Pod는 EKS Kubernetes ServiceAccount의 OIDC 토큰을 GCP Workload Identity Federation에 연결합니다. AWS 접근용 EKS Pod Identity와는 별개입니다.
- 같은 Spring Image에서 공통 비밀값을 사용하는 한계는 NetworkPolicy와 최소 권한으로 보완합니다.

---

## 14. Monitoring

Pod는 교체되므로 Node에 접속하거나 현재 Pod의 로그만 확인해서는 지난 장애를 분석하기 어렵습니다. Need U는 EKS 내부에서 데이터를 수집하고, 저장소와 Dashboard는 Cluster 밖의 관리형 서비스로 운영합니다. EKS 장애 중에도 저장된 관측 데이터를 확인하고 Prometheus·Grafana의 저장소와 고가용성을 직접 관리하지 않기 위해서입니다.

### 14.1 관측 데이터와 수집 흐름

| 데이터 | 확인하는 것 | 수집·저장 흐름 |
| --- | --- | --- |
| **Metrics** | 요청 성공률·응답시간, Pod·Node 자원, Queue 적체 | EKS 수집기 → Amazon Managed Service for Prometheus(AMP) |
| **Logs** | 오류 내용과 발생 시점 | Pod 로그 → Fluent Bit → CloudWatch Logs |
| **Traces** | 한 요청이 여러 구간을 거치며 지연된 위치 | 애플리케이션 계측 → ADOT → AWS X-Ray |
| **Dashboard** | 위 데이터를 한 화면에서 조회 | Amazon Managed Grafana → AMP·CloudWatch·X-Ray |

메트릭 수집기는 애플리케이션 메트릭과 `kube-state-metrics`의 Pod·Deployment 상태, Node 메트릭을 수집해 AMP로 보냅니다. Fluent Bit는 Node의 컨테이너 로그를 수집하므로 Pod가 교체된 뒤에도 CloudWatch Logs에서 이전 로그를 확인할 수 있습니다. [AMP 수집기](https://docs.aws.amazon.com/prometheus/latest/userguide/self-managed-collectors.html) · [EKS 로그 수집](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Container-Insights-EKS-logs.html)

**PLG Stack**과 비교하면 Prometheus·Grafana의 역할은 유지하되, Need U는 Loki 대신 CloudWatch Logs를 사용합니다. Grafana는 데이터를 직접 저장하지 않고 각 저장소를 조회합니다. Traces는 PLG 기본 구성에 없으므로 별도 수집·저장이 필요합니다. [Amazon Managed Grafana 데이터 소스](https://docs.aws.amazon.com/grafana/latest/userguide/AMG-data-sources-builtin.html)

### 14.2 Need U 필수 관측 대상

| 범위 | 주요 지표 |
| --- | --- |
| 사용자 요청 | 기능별 성공률·5xx·p95 응답시간, ALB Target 상태 |
| EKS | Pod Restart·Pending·Ready 수, Node CPU·Memory |
| 데이터·Queue | DB 연결 대기, Valkey 사용량, Stream Lag·Pending 작업의 대기시간 |
| AI | Worker 처리 실패·재시도, Vertex AI 지연·오류 |

특히 **Stream Lag**는 아직 Worker가 가져가지 않은 작업, **Pending**은 가져갔지만 완료하지 않은 작업을 구분해 확인합니다. Vertex AI는 GCP에서 실행되므로 AWS 지표와 함께 볼 수 있는 수집·Dashboard 연결 방식을 별도로 구성합니다.

### 14.3 Alert

요청 오류 증가, Ready Pod 부족, Queue 적체, Worker 실패처럼 사용자 기능에 영향을 주는 상태를 Alert로 설정합니다. CloudWatch Alarm 등의 알림은 SNS로 전달하며, Dashboard는 원인 분석에 사용합니다.

---

## 15. 배포 안정성과 장애 대응

### 15.1 Probe

Probe는 Container의 상태를 Kubernetes에 알려주는 검사입니다. 세 Probe는 목적과 실패 시 동작이 다릅니다.

| Probe | 확인 대상 | 실패 시 동작 | Need U 적용 목적 |
| --- | --- | --- | --- |
| **Startup** | 애플리케이션 초기화 완료 여부 | 성공할 때까지 Liveness·Readiness 실행 보류 | Spring Boot의 느린 시작 중 불필요한 재시작 방지 |
| **Liveness** | Process가 재시작해야만 복구되는 상태인지 | Kubelet이 Container 재시작 | Deadlock·Event Loop 중단 등 내부 장애 복구 |
| **Readiness** | 새 요청이나 작업을 받을 준비가 됐는지 | Service·ALB 대상에서 제외, 재시작하지 않음 | 시작·배포 중인 Pod로 트래픽 유입 방지 |

```
Pod 시작
→ Startup 성공
→ Liveness·Readiness 시작
→ Readiness 성공
→ ClusterIP와 ALB가 요청 전달

Readiness 실패
→ 요청 대상에서만 제외

Liveness 반복 실패
→ Container 재시작
```

Rolling Update에서는 Readiness를 통과한 새 Pod만 가용 Replica로 인정합니다. 따라서 Probe는 `maxUnavailable: 0` 배포의 안전장치입니다.

#### 외부 의존성을 Probe에서 제외하는 이유

RDS·Valkey·Vertex AI 같은 공유 외부 서비스의 장애를 Liveness에 포함하지 않습니다. Pod를 재시작해도 외부 서비스는 복구되지 않으며 모든 Pod가 동시에 재시작되는 연쇄 장애가 발생할 수 있기 때문입니다.

Readiness에서도 공유 외부 서비스의 전체 장애를 직접 기준으로 삼지 않습니다.

- RDS 장애 시 모든 Backend Pod가 동시에 Not Ready가 되어도 Database가 복구되는 것은 아닙니다.
- Valkey A 장애를 Readiness에 넣으면 인증·추천·소셜 Pod가 모두 제외될 수 있습니다.
- Valkey B와 Vertex AI 장애는 AI 기능 문제인데 전체 Backend까지 제외하면 장애 범위가 커집니다.

외부 의존성 상태는 Metrics와 Alert로 관측하고, 애플리케이션에서는 Timeout·Circuit Breaker·기능별 오류 응답으로 처리합니다. 특정 Pod만 RDS 또는 Valkey에 연결하지 못하는 상태를 구분할 수 있다면 별도의 Readiness Health Indicator를 검토할 수 있습니다.

### 15.2 Workload별 Probe 설계

Workload는 팀이나 사용자 기능이 아니라 독립적으로 실행·배포·확장되는 Kubernetes 실행 단위입니다. 5장에서 정한 장기 실행 Deployment인 `frontend`, 기능별 Backend API와 `ai-worker`를 대상으로 합니다.

CronJob인 AI 상품 카탈로그 Batch는 계속 실행되는 Pod가 아니므로 Probe 표에서 제외합니다. Batch는 Job 완료·실패 상태와 실행 시간으로 판단합니다. RDS·Valkey·Vertex AI는 EKS Workload가 아닌 외부 관리형 서비스이므로 각 서비스의 Metrics와 Alarm으로 관측합니다.

| 대상 | Startup | Liveness | Readiness |
| --- | --- | --- | --- |
| `auth-api`·`recommendation-api`·`social-api`·`ai-api` | `/livez` | `/livez` | `/readyz` |
| `frontend` | 시작이 충분히 빠르면 생략 | `/api/health/live` | `/api/health/ready` |
| `ai-worker` | `/livez` | `/livez` | `/readyz` |
| ALB Target Group | 해당 없음 | 해당 없음 | Backend·Frontend의 HTTP Health 경로 사용 |

#### Backend

- Startup Probe와 Liveness Probe는 `/livez`, Readiness Probe는 `/readyz`를 사용합니다.
- `/livez`는 Spring Process와 애플리케이션 내부 상태만 확인하고 RDS·Valkey·Vertex AI 상태를 포함하지 않습니다.
- `/readyz`는 Web Server, 필수 Bean과 요청 처리 준비 상태를 확인합니다.
- 두 경로는 인증 없이 Kubernetes와 ALB에서 접근할 수 있게 하되 상세 Component 정보는 노출하지 않습니다.
- 현재 Spring Security는 `/actuator/health`만 허용하므로 `/livez`와 `/readyz` Endpoint 구현 및 Security 예외 설정이 필요합니다.
- 네 Backend API Deployment는 같은 Spring Image를 사용하므로 Probe 구조는 공통으로 관리합니다.

현재 `/actuator/health`는 Redis와 Database Health Indicator가 포함될 수 있어 Probe 경로로 그대로 사용하지 않습니다. Actuator Health Group 또는 별도 Endpoint를 이용해 `/livez`와 `/readyz`를 분리합니다.

#### Frontend

- Liveness Probe는 `/api/health/live`, Readiness Probe와 ALB Health Check는 `/api/health/ready`를 사용합니다.
- 두 경로는 인증·Cookie 없이 접근할 수 있으며 Redirect하지 않습니다.
- Backend·Database·Redis·외부 인증 서비스 등 외부 의존성을 호출하지 않고 Next.js Process 상태만 확인합니다.
- Health 응답은 캐시하지 않으며 민감한 정보나 상세 내부 상태를 노출하지 않습니다.
- 시작 시간이 충분히 짧으면 Startup Probe는 생략하고 초기화 시간이 길어지면 추가합니다.

#### AI Worker

- AI Worker는 외부 HTTP 요청을 받지 않아 ClusterIP Service가 없지만, Readiness는 Rolling Update에서 새 Worker가 작업을 소비할 준비가 됐는지 판단하는 데 사용합니다.
- HTTP Health Endpoint가 정상이어도 Redis Streams Consumer Loop가 멈출 수 있으므로 Process 상태만으로는 충분하지 않습니다.
- 초기에는 `/livez`와 `/readyz` 기반 Actuator Probe를 사용하고 Stream Lag·Pending 수·가장 오래된 Pending 시간을 Alert로 관측합니다.
- Consumer Heartbeat는 Redis Streams Consumer Loop의 최근 Poll 시각을 기록해 Worker Process는 살아 있지만 작업 소비가 중단된 상태를 감지하는 방식입니다. 현재 구현된 기능이 아니므로 초기 필수 범위에는 포함하지 않습니다.
- 운영 중 Process Probe는 정상이지만 Consumer 중단을 탐지하지 못하는 사례가 확인되면 Consumer Health Indicator와 Heartbeat를 추가합니다.
- Worker 종료 시 새 작업 소비를 먼저 중단하고 처리 중 작업을 완료하거나 Pending으로 남겨 다른 Worker가 회수하게 합니다.

#### ALB Health Check와 Readiness

ALB Health Check는 Kubernetes Probe가 아니지만 같은 준비 상태를 판단해야 합니다. Backend Target Group은 `/readyz`, Frontend Target Group은 `/api/health/ready`를 사용합니다.

```
Readiness 성공
→ Pod가 Service Endpoint에 포함
→ ALB Target Health Check 성공
→ 외부 요청 수신
```

ALB Health Check는 WebSocket이 아닌 일반 HTTP 경로를 사용합니다. 새 Pod가 ALB에서 Healthy 상태가 되기 전에 기존 Pod가 종료되지 않도록 Pod Readiness Gate 적용 여부도 함께 확인합니다.

#### 초기 설정 기준

| 항목 | 초기 기준 | 의미 |
| --- | --- | --- |
| Startup | `periodSeconds: 10`, `failureThreshold: 30` | 최대 300초 동안 시작 허용 |
| Liveness | `periodSeconds: 10`, `timeoutSeconds: 2`, `failureThreshold: 3` | 약 30초 연속 실패 시 재시작 |
| Readiness | `periodSeconds: 5`, `timeoutSeconds: 2`, `failureThreshold: 3` | 준비되지 않은 Pod를 빠르게 요청 대상에서 제외 |

Startup 허용시간은 다음 원칙으로 정합니다.

```
Startup 허용시간 = 실제 기동시간 p99 × 안전계수
failureThreshold = ceil(Startup 허용시간 ÷ periodSeconds)
```

안전계수는 공식 고정값이 아니므로 실제 기동시간 분포를 기준으로 정합니다. 현재 값은 시작점이며 Spring·Next.js 시작 시간과 Health Endpoint 응답 지연을 측정해 조정합니다. Timeout이 지나치게 짧으면 정상 Pod가 제외되거나 재시작될 수 있고, 지나치게 길면 장애 감지가 늦어집니다.

### 15.3 Rolling Update와 PDB

- Frontend·Backend는 `maxSurge: 1`, `maxUnavailable: 0`으로 Rolling Update합니다.
- 자발적 Node Drain에 대비해 `maxUnavailable: 1` PDB를 적용합니다.
- PDB는 Node·AZ 장애 같은 비자발적 장애를 막지 못합니다.
- AI Worker는 PDB보다 Pending 회수·멱등성·Graceful Shutdown을 우선합니다.
- 종료 시 ALB Target에 새 요청이 들어오지 않도록 `preStop` 대기와 종료 유예시간을 조정하고, 처리 중인 요청을 마칠 시간을 확보합니다. Target 해제 지연의 기본값은 300초지만 `preStop`을 반드시 그보다 길게 둘 필요는 없습니다. SSE·WebSocket 재연결을 포함해 Dev 롤아웃의 5xx·연결 종료를 확인한 뒤 값을 정합니다. [ALB Target 해제 지연](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/edit-target-group-attributes.html)

참고: [Kubernetes — Liveness, Readiness and Startup Probes](https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/)

---

## 최종 구조

<img width="900" alt="image" src="https://github.com/user-attachments/assets/a47aa2f9-524b-41f3-af7c-fbaf669779ba" />

> Need U V3는 Dev·Production EKS를 분리하고 Production을 3 AZ로 구성합니다. 기능별 Backend Deployment는 동일한 Spring Image를 유지하면서 독립적인 ClusterIP Service·Replica·배포·Auto Scaling 정책을 갖습니다. 외부 요청은 Ingress와 ALB로 라우팅하고, Pod 네트워크와 접근 제한은 AWS VPC CNI와 NetworkPolicy로 구성합니다.
>
