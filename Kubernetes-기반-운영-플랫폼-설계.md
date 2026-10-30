## 1. Kubernetes 도입 판단

V2는 Backend·Frontend·AI Server를 ECS+Fargate의 독립 Service로 운영한다. V3에서는 여러 팀이 서로 다른 배포 주기로 API, WebSocket/SSE, Queue Worker, Batch를 운영한다고 가정한다.

트래픽 증가, Queue 기반 확장, WebSocket/SSE와 Workload별 IAM 권한은 ECS에서도 구현할 수 있다. ECS는 SQS Backlog를 기준으로 Service를 확장하고 Task별 IAM Role을 부여할 수 있으므로, 이러한 기능만으로 Kubernetes 도입이 정당화되지는 않는다.

- [Amazon ECS — SQS Queue 기반 Auto Scaling](https://docs.aws.amazon.com/autoscaling/application/userguide/scale-sqs-queue-cli.html)
- [Amazon ECS — Task IAM Role](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task-iam-roles.html)

Need U가 Kubernetes를 도입하는 핵심 이유는 다음과 같다.

- Namespace·RBAC·ResourceQuota를 통한 **팀별 자원과 권한 정책 표준화**
- Helm·Argo CD를 통한 배포 방식과 Kubernetes Resource 정의 표준화
- API, Worker, Batch 등 서로 다른 Workload를 공통 운영 모델로 관리

Kubernetes는 멀티팀 환경에서 Namespace, RBAC와 ResourceQuota를 이용해 팀별 접근 범위와 자원 독점을 제한할 수 있다. Need U V3는 여러 팀이 동일한 인프라를 공유하면서도 배포와 자원 정책을 독립적으로 관리해야 하므로 이 운영 모델을 사용한다.

[Kubernetes Multi-tenancy](https://kubernetes.io/docs/concepts/security/multi-tenancy/)

### 결정

> V3에서는 트래픽 증가 자체가 아니라 여러 팀의 자원·권한·배포 정책을 공통 플랫폼으로 표준화하기 위해 Kubernetes를 도입한다.

---

## 2. V3 서비스 규모

| 항목 | V2 | V3 |
| --- | ---: | ---: |
| MAU | 약 291,900 | 약 29,000,000 |
| DAU | 약 72,975 | 약 7,250,000 |
| Peak Hour 사용자 | 약 14,595 | 약 1,450,000 |
| Peak API | 약 101~122 RPS | 약 10,800~13,000 RPS |
| AI Inference | 약 4.87 RPS | 약 520 RPS |

V3에서는 국내 대표 선물 서비스 규모를 가정한다. DAU/MAU 25%, Peak Hour 20%, 사용자당 API 25~30회, AI 이용률 40%, 사용자당 추론 3회를 적용해 인프라 설계 기준을 산정했다.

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

Need U의 주요 인프라는 ALB, RDS, ElastiCache for Valkey, ECR, CloudFront·WAF와 IAM 등 AWS에 구성된다. 따라서 Kubernetes도 AWS IAM·VPC·Load Balancer·Storage와 직접 연동할 수 있는 EKS를 사용하면 별도의 연동 계층을 직접 구축하는 범위를 줄일 수 있다.

또한 V3 플랫폼 팀이 집중해야 하는 대상은 Kubernetes Control Plane 자체가 아니라 기능별 Workload의 배포·확장·관측과 장애 대응이다. kubeadm을 선택하면 API Server·etcd의 고가용성, 인증서, Backup·복구, Version Upgrade까지 팀이 직접 책임져야 하지만, EKS는 Control Plane과 etcd 운영을 AWS가 담당한다.

EKS의 주요 장점은 다음과 같다.

- EKS Pod Identity를 이용한 Workload별 AWS 권한 관리
- AWS VPC CNI를 통한 VPC 기반 Pod Network
- AWS Load Balancer Controller를 통한 ALB 연동
- Managed Node Group을 통한 Node 등록·업데이트·교체 관리
- EKS Add-on을 통한 CoreDNS·VPC CNI 등 핵심 구성요소 관리

반면 EKS는 Cluster 비용이 발생하고, 지원 Version과 Control Plane 설정에 제약이 있으며 AWS 의존성이 커진다. Need U에는 Scheduler·API Server·etcd를 직접 변경해야 할 요구가 없고 이미 주요 데이터·네트워크가 AWS에 있으므로, 이러한 제약보다 Control Plane 장애 위험과 운영 부담을 줄이는 이점이 크다고 판단했다.

> Need U는 AWS 서비스와의 통합성을 유지하고 플랫폼 팀이 애플리케이션 운영에 집중하기 위해 Amazon EKS를 선택한다.

[Amazon EKS](https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html) · [EKS Pod Identity](https://docs.aws.amazon.com/eks/latest/userguide/pod-identities.html)

### 3.2 Pod 실행 환경

| 방식 | 장점 | 단점 | 판단 |
| --- | --- | --- | --- |
| EC2 Node | DaemonSet·스토리지·네트워크 구성 제어 | Node 용량 관리 필요 | 선택 |
| Fargate | Node 운영 부담 감소 | DaemonSet·EBS 등 제약 | 제외 |
| Hybrid Node | 외부·온프레미스 서버 활용 | 외부 서버 운영 필요 | 제외 |

Need U는 모니터링 Agent와 Istio `ztunnel` 등 Node 단위 구성요소를 사용하므로 EC2 Node를 선택한다.

### 3.3 EC2 Node 확장 방식

| 항목 | MNG + Cluster Autoscaler | MNG + Karpenter | EKS Auto Mode |
| --- | --- | --- | --- |
| 확장 기준 | 미리 정의한 Node Group | Pod 요구사항에 맞는 EC2 | AWS 관리형 자동 공급 |
| 장점 | 단순하고 예측하기 쉬움 | 다양한 Instance·Spot·통합에 유리 | 운영 부담이 가장 낮음 |
| 단점 | 유연한 비용 최적화가 제한적 | Controller·NodePool 운영 필요 | 추가 관리 요금, 제어 범위 감소 |

기본 용량은 Managed Node Group으로 사전에 확보한다. 추가 Node 공급은 Cluster Autoscaler와 Karpenter 중 하나만 사용하며, 같은 Node Group을 두 도구가 동시에 제어하지 않는다.

---

## 4. Cluster와 AZ 구성

### 4.1 가용성 목표

Need U의 가용성 SLI는 대표 사용자 요청의 성공률로 측정하고, 월간 가용성 SLO는 **99.9%**로 설정한다. 이는 30일 기준 약 **43.2분의 오류 예산**을 의미한다.

| 항목 | 기준 |
| --- | --- |
| SLI | 대표 사용자 요청 중 정상 응답 비율 |
| SLO | 월간 99.9% |
| 오류 예산 | 30일 기준 약 43.2분 |
| 장애 목표 | Application Pod 1개와 AZ 1개 장애 시 서비스 지속 |

99.9% SLO가 3 AZ를 의무화하는 것은 아니다. 다만 Need U는 국내 대표 선물 서비스 규모에서 인증·추천·친구·익명 대화 등 주요 사용자 기능을 제공하므로, 발생 빈도는 낮아도 영향이 큰 AZ 장애를 설계 범위에 포함한다.

### 4.2 Dev·Production Cluster 분리

| 환경 | 구성 | 목적 |
| --- | --- | --- |
| Dev | 별도 EKS, 2 AZ | 기능 통합·배포·Kubernetes 구성 확인 |
| Production | 별도 EKS, 3 AZ·초기 5 Node | 실제 서비스와 장애 대응 |
| Staging | 초기 미구축 |  부하테스트 때 추가 |

#### 동일 Cluster와 별도 Cluster 비교

| 항목 | 하나의 Cluster에서 Namespace로 분리 | Dev·Production 별도 Cluster |
| --- | --- | --- |
| 비용 | 낮음 | Cluster·Node 비용 증가 |
| 운영 대상 | 적음 | Cluster별 Upgrade·Add-on 관리 필요 |
| 장애 범위 | Control Plane 설정과 Cluster 구성요소 공유 | 환경별로 격리 |
| Production 보호 | Dev의 자원 고갈·정책 오류가 영향을 줄 수 있음 | Dev 변경이 Production에 직접 전파되지 않음 |
| 환경 일관성 | 같은 Cluster라 동일함 | GitOps·Terraform으로 별도 관리 필요 |

Namespace는 애플리케이션 권한과 자원을 논리적으로 구분하지만 Cluster 전체 장애 범위를 분리하지는 않는다. V3에서 사용하는 VPC CNI, NetworkPolicy, GatewayClass, Istio, KEDA와 각종 Controller는 Cluster 수준에 영향을 줄 수 있다. Dev에서 이러한 구성이나 권한을 잘못 변경하면 같은 Cluster의 Production Workload까지 영향을 받을 수 있다.

별도 Cluster는 비용과 Upgrade·Add-on 관리가 늘고 Dev와 Production 사이에 설정 차이가 생길 수 있다는 단점이 있다. 그러나 Need U는 여러 팀이 Kubernetes 구성을 변경하고 Gateway API·Service Mesh·NetworkPolicy를 운영하므로, Production의 장애 범위를 분리하는 장점이 더 크다. 환경 차이는 Terraform Module, Helm Chart와 Argo CD로 줄인다.

상시 Staging Cluster까지 운영하면 비용과 관리 대상이 더 증가하므로 초기에는 두지 않고, Production 전환 리허설이 필요할 때만 추가한다.

Dev는 Production 수준의 SLO와 Peak 처리 용량을 보장하는 환경이 아니라 기능·배포·네트워크 정책을 확인하는 환경이다. 따라서 Multi-AZ 동작은 확인할 수 있으면서 Node·NAT Gateway 등 상시 비용을 줄일 수 있는 **2 AZ**로 구성한다. Production의 3 AZ Static Stability와 정확히 같은 장애 용량 시험은 Dev의 목적에 포함하지 않는다.

> Dev는 2 AZ, Production은 3 AZ의 별도 EKS Cluster로 구성하고, Staging은 필요할 때 구축한다.

### 4.3 Production 3 AZ 선택

목표는 단일 AZ 장애 직후에도 Auto Scaling으로 새 Node가 만들어질 때까지 기다리지 않고, 장애 전에 확보한 용량으로 Peak 트래픽을 처리하는 것이다. 이는 AWS가 설명하는 Static Stability 원칙에 해당한다.

| AZ 수 | AZ 1개 장애 후 | AZ별 필요 용량 | 전체 사전 용량 |
| ---: | --- | ---: | ---: |
| 2 | 1개 AZ로 처리 | Peak 100% | Peak 200% |
| **3** | **2개 AZ로 분산** | **Peak 50%** | **Peak 150%** |
| 4 | 3개 AZ로 분산 | Peak 33.3% | Peak 133.3% |

#### 장점

- AZ 하나가 중단되어도 두 AZ에 트래픽과 Pod를 분산할 수 있다.
- 단일 AZ 장애를 대비한 전체 사전 용량을 2 AZ의 200%보다 낮은 150%로 구성할 수 있다.
- 장애 후 한 AZ에 모든 서비스가 집중되는 2 AZ 구조보다 Node·Pod 분산 선택지가 많다.

#### 단점

- 최소 Node와 NAT Gateway 등 AZ별 비용이 증가할 수 있다.
- Pod 수가 적으면 AZ별로 나뉘어 자원 활용률이 낮아질 수 있다.
- `topologySpreadConstraints`, Node Group과 Network 구성이 복잡해진다.
- RDS·Valkey·EBS 등 AZ 특성을 가진 자원과 데이터 전송 비용을 함께 고려해야 한다.

3 AZ가 99.9% SLO를 자동으로 보장하는 것은 아니다. 그러나 Need U는 Peak 트래픽이 크고 AZ 장애 시 Auto Scaling 완료를 기다리는 동안 오류 예산을 빠르게 소진할 수 있다. 2 AZ에서 Peak의 200%를 준비하는 비용과 장애 후 한 AZ에 집중되는 위험, 4 AZ의 추가 운영 복잡성을 비교해 **3 AZ와 150% 사전 용량**을 선택한다.

> Production은 3 AZ로 구성하고, 각 AZ에 Peak의 50%를 처리할 기본 용량을 확보한다. AZ 하나가 중단되면 남은 두 AZ가 Peak의 100%를 처리한다.

[AWS Builders' Library — Static Stability](https://aws.amazon.com/builders-library/static-stability-using-availability-zones/) · [AWS Prescriptive Guidance — EKS Multi-AZ](https://docs.aws.amazon.com/prescriptive-guidance/latest/ha-resiliency-amazon-eks-apps/pod-eviction.html)

### 4.4 초기 Node 배치

| 구분 | 초기 수량 | 역할 |
| --- | ---: | --- |
| `system-ng` | 2 | Argo CD, KEDA, Controller, 수집기, `istiod` 후보 |
| `application-ng` | 3 | Frontend, Backend API, AI Worker, `ztunnel` |

System Node 2개는 서로 다른 AZ에 배치해 플랫폼 Controller를 이중화하고, Application Node는 3 AZ에 하나씩 배치해 애플리케이션 Pod를 분산한다. System Node를 분리하는 이유는 애플리케이션의 높은 부하가 배포·확장·관측 기능에 영향을 주지 않도록 하기 위해서다.

---

## 5. Namespace, Deployment, Service와 Node Group

### 5.1 Namespace

| Namespace | 역할 | 분리 이유 |
| --- | --- | --- |
| `frontend` | Next.js, Frontend Route | Repository·배포 주기 분리 |
| `backend` | Spring API, AI Worker, 내부 Route | 동일 Backend Image와 권한 관리 |
| `platform` | Gateway·ALB 설정 | 플랫폼 팀만 외부 진입점 관리 |
| `argocd` | GitOps Controller | 배포 권한 분리 |
| `monitoring` | Metrics·Logs 수집기 | 관측 구성요소 분리 |
| `keda` | KEDA Controller | Queue Scaling 관리 |
| `istio-system` | Istio 구성요소 | Service Mesh 관리 |
| `kube-system` | CoreDNS·VPC CNI 등 | Kubernetes 핵심 구성요소 |

`frontend`와 `backend`에는 각각 RBAC, ResourceQuota와 LimitRange를 적용한다.

- **ResourceQuota:** Namespace 전체가 사용할 수 있는 CPU·Memory·Pod 수의 상한
- **LimitRange:** 개별 Container의 Requests·Limits 기본값과 허용 범위

### 5.2 Deployment

| Namespace | Deployment | Image | 역할 |
| --- | --- | --- | --- |
| `frontend` | `frontend` | Next.js | SSR·Frontend 요청 처리 |
| `backend` | `auth-api` | 동일 Spring Image | 인증 요청 Pool |
| `backend` | `recommendation-api` | 동일 Spring Image | 추천 요청 Pool |
| `backend` | `social-api` | 동일 Spring Image | 친구·익명 대화 요청 Pool |
| `backend` | `ai-worker` | 동일 Spring Image | Stream 소비·Vertex AI 호출 |

Backend Deployment는 동일한 Spring Image를 사용한다. 기능별 Deployment 분리는 코드나 DB를 분리하는 MSA 전환이 아니라 **Replica·배포·Service·Auto Scaling을 독립적으로 관리하기 위한 실행 Pool 분리**다.

### 5.3 Kubernetes Service 타입 비교

| 타입 | 동작 | 장점 | 단점 | Need U 판단 |
| --- | --- | --- | --- | --- |
| **ClusterIP** | Cluster 내부 전용 가상 IP 제공 | 내부 노출만 허용하고 Pod 교체에도 고정 주소 유지 | Cluster 외부에서 직접 접근 불가 | 선택 |
| **NodePort** | 모든 Node의 특정 Port를 외부에 개방 | 구성이 단순하고 외부에서 Node로 접근 가능 | Node Port 노출, Port 관리와 보안 부담 증가 | 제외 |
| **LoadBalancer** | Service마다 Cloud Load Balancer 생성 | Service를 외부에 바로 공개하기 쉬움 | 기능별 ALB·NLB가 늘어 비용과 관리 지점 증가 | 제외 |
| **ExternalName** | 외부 DNS 이름을 Kubernetes Service 이름으로 연결 | 외부 서비스를 내부 이름처럼 참조 가능 | Proxy·Health Check가 없고 일부 프로토콜에서 주의 필요 | 현재 불필요 |

Headless Service는 `clusterIP: None`으로 설정해 가상 IP와 기본 Load Balancing 없이 개별 Pod 주소를 DNS로 반환하는 형태다. StatefulSet처럼 각 Pod를 직접 찾아야 할 때 유용하지만, Need U의 API Pod는 개별 Pod가 아니라 정상 Replica 집합으로 접근하므로 사용하지 않는다.

Need U는 외부 진입점을 CloudFront·WAF와 하나의 ALB로 통합하고 Gateway API가 경로별 Backend를 선택한다. 따라서 Frontend와 기능별 Backend Service를 각각 외부에 공개할 필요가 없으며, Cluster 내부에서만 접근 가능한 `ClusterIP`가 적합하다.

Service마다 `LoadBalancer`를 사용하면 `auth`, `recommendation`, `social`마다 별도 Load Balancer가 생성될 수 있다. Need U는 하나의 ALB에서 HTTP 경로를 분기하므로 Load Balancer 수와 비용, 인증서·WAF·보안 설정의 관리 지점을 줄일 수 있다. `NodePort`도 ALB `ip` Target이 Pod에 직접 전달하는 구조에서는 중간 경로로 사용할 이유가 없다.

[Kubernetes Service](https://kubernetes.io/docs/concepts/services-networking/service/)

### 5.4 ClusterIP 적용

Frontend와 기능별 Backend 앞에는 `ClusterIP` Service를 둔다.

```text
Gateway 또는 내부 Workload
        ↓
ClusterIP Service
        ↓
Label이 일치하는 정상 Pod
```

| Deployment | ClusterIP Service |
| --- | --- |
| `frontend` | `frontend` |
| `auth-api` | `auth` |
| `recommendation-api` | `recommendation` |
| `social-api` | `social` |
| `ai-worker` | 없음 |

ClusterIP는 Pod의 변경 가능한 IP 대신 고정된 이름과 주소를 제공한다. `ai-worker`는 외부 요청을 받지 않고 Stream을 소비하므로 일반 Service를 두지 않는다.

### 5.5 Node Group

Node Group은 팀이 아니라 EC2 사양·중요도·구매 방식이 다를 때 분리한다.

| Node Group | 배치 대상 | 분리 이유 |
| --- | --- | --- |
| `system-ng` | 플랫폼 Controller·수집기 | 애플리케이션 부하에서 플랫폼 기능 보호 |
| `application-ng` | Frontend·Backend·AI Worker | 범용 On-Demand 자원을 공유해 파편화 방지 |

`system-ng`에는 Taint를 적용해 플랫폼 Pod만 배치한다. AI Worker의 자원 경합이나 Spot 요구가 확인되면 별도 Worker Node Group을 추가한다.

---

## 6. 외부 트래픽과 Gateway API

### 6.1 요청 구조

```text
사용자
  ↓
CloudFront + WAF
  ↓ HTTPS
ALB
  ↓ Gateway API HTTPRoute
 ├─ /*                        → frontend ClusterIP
 ├─ /api/v1/auth/*            → auth ClusterIP
 ├─ /api/v1/recommendation/*  → recommendation ClusterIP
 ├─ /api/v1/social/*          → social ClusterIP
 └─ /ws/*                     → social ClusterIP
```

세부 경로는 Backend 코드의 실제 prefix를 확인한 후 확정한다.

### 6.2 외부 진입 방식 비교

| 방식 | 장점 | 단점 | 판단 |
| --- | --- | --- | --- |
| ALB | HTTP 경로 Routing, WebSocket, AWS 연동 | TCP·고정 IP 요구에는 부적합 | 선택 |
| NLB | TCP·UDP, 고정 IP | HTTP 경로 Routing 기능 부족 | 제외 |
| API Gateway | API Key·사용량 관리 | ALB와 기능 중복, 추가 비용 | 제외 |
| ALB + NGINX | 세밀한 Proxy 제어 | Network Hop·운영 부담 증가 | 제외 |

### 6.3 ALB Ingress와 Gateway API

| 항목 | ALB Ingress | Gateway API |
| --- | --- | --- |
| Resource | Ingress | GatewayClass·Gateway·HTTPRoute |
| 관리 구조 | 인프라와 Route 결합 | Gateway와 Route 소유권 분리 |
| Namespace 위임 | 제한적 | `allowedRoutes` 제공 |
| 운영 난이도 | 단순 | Resource와 검증 항목 증가 |
| 장점 | 검증된 기존 방식 | 팀별 Route 관리와 확장에 유리 |

플랫폼 팀은 `platform` Namespace에서 Gateway·TLS·ALB를 관리하고, 애플리케이션 팀은 각 Namespace의 HTTPRoute를 관리한다.

### 6.4 ALB Target Type

```text
instance: ALB → NodePort → Service → Pod
ip:       ALB → Pod IP
```

NodePort 경유를 제거하고 Pod 상태를 직접 확인하기 위해 `ip`를 선택한다. `TargetGroupConfiguration`에 `targetType: ip`와 Health Check를 명시한다.

### 6.5 CloudFront·WAF

- `/_next/static/*`와 버전 고정 정적 자산만 캐시한다.
- API, 로그인, 사용자별 SSR, WebSocket·SSE는 캐시하지 않는다.
- WAF Managed Rule과 Rate-based Rule을 적용한다.
- ALB Security Group은 CloudFront Managed Prefix List만 허용한다.
- CloudFront 전용 비밀 Header가 없으면 ALB에서 `403`을 반환한다.

### 결정

> Need U는 플랫폼 팀과 애플리케이션 팀의 라우팅 관리 범위를 분리하고, 기능별 Route를 독립적으로 관리하기 위해 Gateway API + ALB를 사용한다. ALB는 HTTP 경로 Routing과 WebSocket을 지원하며, `ip` Target Type으로 Pod에 직접 전달한다.

---

## 7. Service Mesh: Istio Ambient

### 7.1 통신 방식의 역할

| 구성요소 | 역할 |
| --- | --- |
| ClusterIP | 대상 Pod 그룹의 고정 주소 제공 |
| `ztunnel` | Ambient의 mTLS·서비스 신원·L4 관측 |
| Waypoint | Backend 경로 기반 Routing·L7 관측·정책 |

Istio는 ClusterIP를 대체하지 않는다. ClusterIP 통신 경로에 보안·관측·트래픽 제어를 추가한다.

### 7.2 미도입·Sidecar·Ambient 비교

| 항목 | 미도입 | Sidecar | Ambient |
| --- | --- | --- | --- |
| Proxy | 없음 | Pod마다 Envoy | Node별 `ztunnel`, 필요 시 Waypoint |
| 자원 사용 | 가장 적음 | Pod 수에 비례 | Node·Waypoint 수에 비례 |
| mTLS·관측 | 별도 구현 | 지원 | 지원 |
| L7 Routing | 별도 Gateway 필요 | Sidecar 처리 | Waypoint 처리 |
| 운영 난이도 | 가장 낮음 | 높음 | 구성요소 증가, 비교적 새로운 방식 |

### 7.3 적용 방향

```text
일반 내부 통신
Workload → ztunnel → ClusterIP → Workload

Frontend SSR의 Backend 호출
Frontend → ztunnel → Backend Waypoint
                       ├─ /auth           → auth ClusterIP
                       ├─ /recommendation → recommendation ClusterIP
                       └─ /social         → social ClusterIP
```

- 애플리케이션 Namespace의 필요한 Workload를 Ambient에 등록한다.
- 기본 mTLS와 L4 관측은 `ztunnel`이 담당한다.
- Frontend SSR 요청을 기능별 Backend Service로 분기하고 L7 지표를 수집하기 위해 Backend 경로에 Waypoint를 둔다.
- Redis Streams를 소비하는 AI Worker는 Waypoint 대상에서 제외한다.
- Retry는 중복 실행에 안전한 조회 요청에만 제한한다.

### 장단점

| 장점 | 단점 |
| --- | --- |
| Pod마다 Sidecar를 추가하지 않음 | `istiod`·`ztunnel`·Waypoint 운영 필요 |
| mTLS와 서비스 호출 지표 제공 | Waypoint가 지연·장애 지점으로 추가됨 |
| 필요한 Service에만 L7 제어 적용 | NetworkPolicy와 HBONE 통신 조정 필요 |
| 기능별 Backend 경로 Routing과 L7 지표 제공 | Sidecar보다 비교적 새로운 운영 방식 |

### 결정

> Need U는 Sidecar와 Ambient를 혼합하지 않고 Ambient로 통일한다. 애플리케이션 Pod 수가 증가해도 Pod마다 Proxy가 추가되지 않으며, 전체 서비스 통신에는 `ztunnel` 기반 mTLS와 관측을 적용하고 Frontend SSR 요청의 기능별 Routing과 L7 관측이 필요한 Backend 경로에만 Waypoint를 둘 수 있기 때문이다.

외부 ALB용 HTTPRoute와 내부 Istio용 HTTPRoute는 서로 다른 Resource이며 자동으로 동기화되지 않는다.

---

## 8. Pod Network: AWS VPC CNI

### 8.1 비교 대상

EKS의 Pod Network는 VPC CNI 외에도 Calico, Cilium과 Antrea 같은 호환 CNI를 설치할 수 있다. 다만 Calico·Cilium·Antrea는 VPC CNI를 완전히 교체할 수도 있고, VPC CNI는 유지한 채 NetworkPolicy 기능만 추가할 수도 있어 두 역할을 구분해야 한다.

| 방식 | 주요 특징 | 장점 | Need U 관점의 단점 |
| --- | --- | --- | --- |
| **AWS VPC CNI** | Pod에 VPC IP 직접 할당 | EKS·ALB `ip` Target·AWS Network와 가장 단순하게 연동 | VPC IP 소비, 기본 정책은 L3·L4 중심 |
| **Calico** | BGP·VXLAN Network 또는 Policy 전용 사용 | 확장 NetworkPolicy와 FQDN 등 세밀한 정책 | Tigera 구성요소와 정책 체계를 추가 운영해야 함 |
| **Cilium** | eBPF 기반 Network·Policy·Hubble 관측 | L3~L7 정책, 상세 Network 관측, kube-proxy 대체 가능 | eBPF와 Cilium Agent·Hubble 운영 필요, Istio 관측과 일부 기능 중복 |
| **Antrea** | Open vSwitch 기반 Network·Policy | Policy 전용 모드와 확장 정책 지원 | OVS·Antrea 구성요소를 운영해야 하고 현재 요구에 고유한 이점이 적음 |

Flannel은 단순 Overlay Network에 적합하지만 NetworkPolicy를 직접 제공하지 않고 AWS 관리형 서비스와의 통합 이점도 적다. Weave Net 등 기존 Overlay CNI도 EKS에서 새 Production 설계의 우선 후보로 삼을 근거가 없어 비교 대상에서 제외한다.

AWS는 EC2 기반 EKS에서 VPC CNI만 직접 지원하며, 대체 CNI를 사용하려면 상용 지원 또는 자체 문제 해결 역량을 갖출 것을 권고한다. Calico·Cilium·Antrea를 설치할 수 없다는 뜻은 아니지만, 장애 분석과 Upgrade 책임이 플랫폼 팀으로 더 많이 이동한다.

[EKS 대체 CNI 플러그인](https://docs.aws.amazon.com/eks/latest/userguide/alternate-cni-plugins.html) · [Cilium AWS VPC CNI Chaining](https://docs.cilium.io/en/stable/installation/cni-chaining-aws-cni/) · [Calico on EKS](https://docs.tigera.io/calico/latest/getting-started/kubernetes/managed-public-cloud/eks/)

### 8.2 선택

Need U는 다음 이유로 **AWS VPC CNI와 내장 Kubernetes NetworkPolicy**를 선택한다.

- ALB `ip` Target이 Pod의 VPC IP로 직접 요청을 전달하는 현재 구조와 잘 맞는다.
- RDS·Valkey 등 VPC 내부 AWS Resource와 별도 Overlay 없이 통신할 수 있다.
- EKS Add-on으로 Version과 설정을 관리할 수 있다.
- 현재 필요한 격리는 Namespace와 Workload 간 L3·L4 접근 제한이며 Calico의 확장 정책이 필수적이지 않다.
- 서비스 간 mTLS와 L7 관측은 Istio Ambient가 담당하므로 Cilium의 L7 정책·Hubble을 함께 도입하면 역할과 운영 도구가 중복된다.
- Antrea를 추가해 얻을 고유한 요구사항이 현재 없다.

VPC CNI의 단점은 Pod가 VPC IP를 사용해 Subnet IP와 ENI 한도를 관리해야 하고, 고급 L7·FQDN 정책을 제공하지 않는다는 점이다. Need U는 VPC 주소 용량을 사전에 산정하고, L7 통신 정책은 Istio가 담당하도록 역할을 나눈다.

### 8.3 정책 원칙

1. Namespace에 기본 Deny 적용
2. 필요한 Workload 간 통신만 허용
3. CoreDNS, RDS, Valkey와 외부 API 통신 허용
4. Ambient HBONE `15008`과 Health Probe 통신 허용

NetworkPolicy는 기본 Deny로 시작하되 DNS와 Ambient 통신이 차단되지 않도록 정책을 함께 구성한다.

---

## 9. Auto Scaling과 Replica

| Deployment | 최소 | 초기 최대 | 방식 | 주요 지표 |
| --- | ---: | ---: | --- | --- |
| `frontend` | 3 | 6 | HPA | CPU·RPS·p95 |
| `auth-api` | 3 | 6 | HPA | CPU·RPS·오류율 |
| `recommendation-api` | 3 | 6 | HPA | CPU·RPS·DB Pool 대기 |
| `social-api` | 3 | 6 | HPA | CPU·RPS·WebSocket 연결 수 |
| `ai-worker` | 2 | 4 | KEDA | Stream Lag·Pending 시간 |

- API 최소 3개는 3 AZ 분산을 위한 초기 가용성 값이다.
- API 최대 6개는 AZ당 1개에서 2개로 확장하도록 정한 초기 상한이다.
- HPA CPU Target은 60%로 시작한다.
- `topologySpreadConstraints`로 AZ 분산을 제어한다.
- VPA는 추천값만 수집하고 Helm Values에 수동 반영한다.

Frontend와 Backend API는 요청 처리량이 CPU 사용량과 함께 증가하므로 HPA를 사용한다. AI Worker는 Vertex AI 응답을 기다리는 동안 CPU가 낮아도 작업이 쌓일 수 있으므로 CPU가 아니라 Valkey Streams Lag를 기준으로 KEDA가 확장한다. 최대 Worker 수는 Vertex AI Quota와 전역 동시 요청 제한을 넘지 않아야 한다.

---

## 10. AI 추론 플랫폼

```text
Backend API
→ Valkey Stream
→ AI Worker
→ Vertex AI Endpoint
→ RDS 결과 저장
→ Valkey Pub/Sub
→ Backend SSE
→ 사용자
```

- Vertex AI에서 vLLM Custom Container로 모델을 서빙한다.
- 모델 Artifact는 GCS, Container Image는 Artifact Registry에 저장한다.
- EKS AI Worker는 모델을 실행하지 않고 Vertex AI Endpoint를 호출한다.
- 인증은 장기 Key 대신 Workload Identity Federation을 사용한다.
- 시작 시간이 약 8분이므로 Scale-to-zero는 사용하지 않는다.
- GPU·Region·Replica·Quota·장애 정책은 별도 설계에서 관리한다.

[AI 추론 플랫폼 및 멀티 클라우드 도입 결정](https://github.com/100-hours-a-week/KTB4-4th-wiki/wiki/AI-%EC%B6%94%EB%A1%A0-%ED%94%8C%EB%9E%AB%ED%8F%BC-%EB%B0%8F-%EB%A9%80%ED%8B%B0-%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-%EB%8F%84%EC%9E%85-%EA%B2%B0%EC%A0%95)

---

## 11. Valkey와 Worker 복구

### 11.1 Redis OSS와 Valkey

| 항목 | Redis OSS | Valkey |
| --- | --- | --- |
| 관리 | Redis Ltd. 중심 | Linux Foundation 산하 |
| 라이선스 | 버전별 상이 | BSD 3-Clause |
| Pub/Sub·Lock·Streams | 지원 | 호환 지원 |
| ElastiCache | 지원 | 지원, 비용상 이점 |

기존 Redis 명령과 Spring Data Redis 호환성을 유지하면서 라이선스와 AWS 비용을 고려해 ElastiCache for Valkey를 선택한다.

### 11.2 Cluster 분리

| 저장소 | 역할 |
| --- | --- |
| Valkey A | OAuth, Rate Limit, Cooldown, 일반 Lock, Pub/Sub |
| Valkey B | AI·대량 알림 Stream, Consumer Group, AI 대화 Lock |

Cache·실시간 전달과 작업 Queue를 분리해 Queue 부하가 로그인·Rate Limit에 전파되는 범위를 줄인다. 두 Cluster는 Multi-AZ와 Automatic Failover를 적용한다.

### 11.3 전환과 복구

V2 Redis OSS를 즉시 제거하지 않고 Stream용 Valkey B 도입 → AI 작업 전환 → Valkey A 이전 → 기존 Redis 제거 순서로 전환한다.

```text
AI 요청
→ RDS PENDING 저장
→ Valkey Stream 등록
→ Worker 처리
→ Vertex AI 호출
→ RDS 결과 저장
→ XACK
```

- Worker 중단 시 다른 Worker가 Pending 작업을 회수한다.
- 애플리케이션 작업 ID로 멱등성을 보장한다.
- Valkey 데이터 유실 시 RDS의 미완료 작업을 다시 등록한다.
- Queue 적체 시 KEDA Scale-out 후 한도를 넘으면 신규 요청을 제한한다.

---

## 12. Database와 Batch

### Database

영구 데이터는 EKS 밖의 RDS for MySQL Multi-AZ에 저장한다. MySQL 복제·백업·Failover를 Kubernetes에서 직접 운영할 필요가 없기 때문이다.

Pod 증가에 따라 DB 연결 수도 증가하므로 다음을 함께 산정한다.

```text
최대 Backend Pod 수 × Pod별 Hikari Pool 크기
≤ RDS 허용 연결 수
```

### AI 상품 카탈로그 Batch

API Pod 내부 Scheduler 대신 Kubernetes CronJob으로 실행한다.

- API Pod 확장에 따른 중복 실행 방지
- API와 Batch의 CPU·Memory 분리
- 실행 결과와 실패를 독립적으로 관리
- `catalog_sync` 이후 `catalog_enrich` 순차 실행
- 재실행 가능한 멱등 처리와 실패 Alert 적용

---

## 13. GitOps와 CI/CD 배포 전략

### 13.1 도구별 역할

| 도구 | 역할 |
| --- | --- |
| Terraform | VPC, EKS, Node Group, RDS, Valkey, IAM, CloudFront·WAF, GCP 인프라 |
| Helm | Deployment, Service, Gateway, HTTPRoute, NetworkPolicy, HPA, KEDA, CronJob Template |
| GitHub Actions | Test, Image Build, ECR Push, 배포 승인과 GitOps 값 갱신 |
| Argo CD | GitOps 저장소의 Helm 설정을 EKS에 지속 동기화 |

Terraform은 Cloud Infrastructure와 Argo CD Bootstrap까지만 관리한다. 애플리케이션 Kubernetes Resource는 Helm으로 정의하고 Argo CD만 Cluster에 반영한다. CI가 Production Cluster에 직접 `kubectl apply`하지 않으므로 Git이 배포 상태의 기준이 된다.

### 13.2 GitOps 도구 비교

| 방식 | 장점 | 단점 | 판단 |
| --- | --- | --- | --- |
| Argo CD | Web UI, Application Health, Drift 감지·Self Heal | Controller 운영 필요 | 선택 |
| Flux CD | Git 중심 자동화가 단순함 | 기본 Web UI가 없음 | 제외 |
| GitHub Actions 직접 배포 | Pipeline이 단순함 | Cluster 자격 증명이 필요하고 지속적인 Drift 감지 없음 | 제외 |

Need U는 기능별 Deployment와 Dev·Production의 Sync·Health 상태를 한 화면에서 확인하고, 수동 변경으로 생긴 Git과 Cluster의 차이를 감지하기 위해 Argo CD를 선택한다.

### 13.3 Helm Chart 구조

Need U는 **공통 Application Chart와 서비스·환경별 Values**를 사용한다. Frontend와 Backend API는 Deployment·Service·Probe·Auto Scaling 구조가 유사하므로 공통 Template을 재사용하고 차이만 Values로 관리한다.

```text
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
│  │  └─ ai-worker.yaml
│  └─ production/
│     ├─ frontend.yaml
│     ├─ backend-image.yaml
│     ├─ auth-api.yaml
│     ├─ recommendation-api.yaml
│     ├─ social-api.yaml
│     └─ ai-worker.yaml
└─ platform/
   ├─ argocd/
   ├─ gateway/
   ├─ istio/
   └─ network-policy/
```

| 구분 | 관리 방식 |
| --- | --- |
| Frontend·API | Deployment, ClusterIP Service, HPA, Probe 사용 |
| AI Worker | Service와 HPA 비활성화, KEDA와 Worker Probe 사용 |
| Gateway·Istio·NetworkPolicy | Application Chart와 분리해 플랫폼 영역에서 관리 |

AI Worker에 HTTP Service와 HPA가 자동 생성되지 않도록 Template을 조건부로 구성한다. Gateway와 Waypoint는 애플리케이션 배포 때마다 함께 변경되지 않도록 별도 Chart 또는 Argo CD Application으로 관리한다.

### 13.4 Argo CD Application 구성

Argo CD Application은 환경과 독립 배포 단위별로 구성한다.

```text
Argo CD
├─ Dev Cluster
│  ├─ frontend
│  ├─ auth-api
│  ├─ recommendation-api
│  ├─ social-api
│  ├─ ai-worker
│  └─ platform
└─ Production Cluster
   ├─ frontend
   ├─ auth-api
   ├─ recommendation-api
   ├─ social-api
   ├─ ai-worker
   └─ platform
```

애플리케이션 Workload는 기능별 Sync·Health와 Rollback 범위를 분리한다. Gateway·Istio·NetworkPolicy는 플랫폼 팀이 관리하는 별도 Application으로 두어 애플리케이션 배포 권한과 분리한다. 반복되는 Application 정의는 ApplicationSet으로 생성할 수 있다.

Namespace, RBAC, ResourceQuota와 LimitRange는 플랫폼 Application이 먼저 생성한다. Workload Application은 이미 존재하는 `frontend`, `backend` Namespace에 배포하며 임의로 Namespace를 생성하지 않는다.

Workload Application에서는 `CreateNamespace=true`를 사용하지 않는다. Argo CD Sync 순서는 플랫폼 Application을 먼저 적용한 뒤 Workload Application을 배포하도록 구성한다.

### 13.5 V2에서 V3로 변경되는 부분

V2의 GitHub Actions는 Test·Image Build·ECR Push·환경별 승인을 이미 담당한다. V3에서는 이 흐름을 유지하면서 실제 배포 명령만 GitOps 방식으로 변경한다.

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

```text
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

Staging Cluster는 초기에는 운영하지 않으므로 기본 배포 경로는 Dev와 Production 두 단계다. 부하테스트 때 필요해지면 Staging을 같은 Image를 재빌드하지 않고 동일 SHA를 승격한다.

### 13.6 GitOps 저장소와 동시 변경

FE와 Backend Workflow가 같은 파일을 동시에 수정하지 않도록 Values를 Component별로 분리한다. 동일 Component의 배포가 겹치지 않도록 GitHub Actions `concurrency`를 적용하고, Push 충돌 시 최신 변경을 다시 받아 재시도한다.

Backend 네 Deployment는 하나의 `needu-backend` Spring Image를 공유한다. Image Digest는 환경별 `backend-image.yaml` 한 곳에서 관리하고 `auth-api`, `recommendation-api`, `social-api`, `ai-worker`가 공통으로 참조한다. Image가 변경되면 네 Deployment가 함께 업데이트될 수 있지만 Replica, Probe, HPA·KEDA, Resource와 실행 역할은 서비스별 Values에서 독립적으로 관리한다. 이렇게 하면 동일한 Backend Version을 유지하면서도 Workload별 운영 정책을 분리할 수 있다.

Production 승인은 Application Repository의 GitHub Environment에서 한 번만 수행한다. 승인된 Workflow가 전용 Bot 계정으로 GitOps 저장소를 갱신하며, Bot 이외의 직접 변경은 Branch Protection으로 제한한다.

### 13.7 Image Tag·Digest와 승격

| 방식 | 판단 이유 |
| --- | --- |
| `latest` | 같은 Tag의 내용이 바뀌어 추적·Rollback이 어려우므로 사용하지 않음 |
| Version Tag | Release 번호 관리가 추가로 필요 |
| Git SHA | Source Commit과 Image를 바로 연결할 수 있어 선택 |
| Image Digest | 가장 정확한 식별자이므로 SHA Tag와 함께 기록 |

- ECR Tag는 Git SHA를 사용하고 Tag Immutability를 활성화한다.
- Dev에서 확인한 Image를 재빌드하지 않고 Production으로 승격한다.
- Backend의 `auth-api`, `recommendation-api`, `social-api`, `ai-worker`는 동일 Spring Image를 사용하므로 같은 Backend Image Tag를 공유한다.
- Helm Values에는 가능하면 `repository@sha256:digest`를 기록해 실제 배포 Image를 고정하고, Git SHA Tag는 사람이 Source Commit을 추적하는 용도로 함께 남긴다.

### 13.8 Rollout 방식

| 방식 | 장점 | 단점 | 판단 |
| --- | --- | --- | --- |
| Rolling Update | Kubernetes 기본 기능, 추가 도구 불필요 | 구·신 버전이 잠시 함께 실행됨 | 선택 |
| Blue/Green | 전환과 원복이 빠름 | 순간적으로 약 2배의 Pod 자원 필요 | 제외 |
| Canary | 일부 트래픽으로 점진적 확인 | Traffic Weight와 별도 Controller 필요 | 제외 |

Need U는 카나리 배포를 요구하지 않고, Blue/Green의 추가 자원도 필요하지 않으므로 Deployment의 Rolling Update를 사용한다.

```yaml
maxSurge: 1
maxUnavailable: 0
minReadySeconds: 10
progressDeadlineSeconds: 600
```

새 Pod가 Startup·Readiness Probe를 통과하고 10초 동안 Ready 상태를 유지한 후 기존 Pod를 종료한다. 600초 안에 Rollout이 진행되지 않으면 실패 상태로 표시한다. 기능별 Backend Deployment가 동시에 배포되면 Deployment마다 Surge Pod가 생기므로 Application Node에 여유 자원을 확보한다.

### 13.9 Production 승격과 Rollback

Production 배포는 다음 조건을 만족하는 SHA만 허용한다.

- `main` 이력에 포함된 Commit
- ECR에 존재하는 불변 Image
- Dev에 배포된 이력이 있는 Image

Rollback은 이전에 Production에 배포했던 SHA로 Production Values를 되돌리는 전용 Workflow를 사용한다. 긴급 상황을 제외하면 GitOps 저장소를 사람이 직접 수정하지 않는다.

Rollback Workflow는 Dev와 동일 SHA인지 확인하는 조건만 생략하고, 다음 조건은 유지한다.

- `main` 이력에 포함됨
- ECR Image가 존재함
- 과거 Production 배포 이력이 있음
- GitHub Environment 승인 완료

Argo CD는 변경된 이전 SHA를 다시 Rolling Update하므로 즉시 전환되는 방식은 아니다. Rollback 완료 여부도 Argo CD Sync·Health와 서비스 지표로 확인한다.

### 13.10 배포 안전장치

- `progressDeadlineSeconds`를 설정해 새 Pod가 계속 Ready가 되지 않는 배포를 감지한다.
- Argo CD `Degraded`, Rollout 진행 제한 초과와 배포 중 5xx 증가를 Alert 대상으로 삼는다.
- GitHub Actions는 제한된 Argo CD API Token으로 대상 Application의 Sync·Health 완료를 기다리며 Cluster `kubeconfig`는 갖지 않는다.
- GitHub Actions의 AWS 접근에는 OIDC를 사용하고 장기 Access Key를 저장하지 않는다.
- Production 승격 전에 Container Image 취약점 Scan을 수행하고 Critical 취약점 처리 기준을 정한다.
- ALB Target 해제 전에 Pod가 종료되지 않도록 `preStop`, `terminationGracePeriodSeconds`와 Target Group Deregistration Delay를 함께 조정한다.
- Spring Backend는 `server.shutdown=graceful`을 사용하고 종료 단계 제한 시간을 설정해 처리 중 요청을 가능한 범위에서 완료한다.
- SSE·WebSocket은 배포 중 연결 종료 가능성을 허용하고 Client 재연결로 복구한다.
- Rolling Update 중 구·신 Backend가 같은 Valkey Channel과 Stream을 사용하므로 Message Schema는 하위 호환되게 변경한다.
- DB Schema는 기존 Version과 새 Version이 함께 동작할 수 있도록 Expand/Contract 방식으로 변경한다.

DB 변경을 수동 SQL로만 계속 관리하면 실행 누락과 적용 이력 확인이 어렵다. 현재 `db/manual` 절차를 유지하더라도 장기적으로는 Flyway 또는 Liquibase로 Version과 적용 이력을 관리하는 방안을 검토한다. Rollback 시 Database를 자동으로 되돌리지 않으므로 Column 삭제·이름 변경보다 기존 코드가 무시할 수 있는 Column 추가를 먼저 배포한다.

### 13.11 Terraform 변경 흐름

애플리케이션 배포와 인프라 변경은 같은 Workflow에서 처리하지 않는다.

```text
Terraform 변경 PR
→ fmt·validate·정적 검사
→ terraform plan 생성
→ Review·승인
→ main Merge
→ Production Environment 승인
→ terraform apply
```

- Dev와 Production의 State를 분리해 잘못된 변경의 범위를 제한한다.
- Apply는 저장된 Plan과 동일한 변경만 실행한다.
- Production Apply는 GitHub Environment 승인을 요구한다.
- EKS 내부 애플리케이션 Resource는 Terraform으로 중복 관리하지 않는다.

### 결정

> GitHub Actions는 Test·Image Build·승인을 담당하고, Argo CD는 GitOps 저장소의 선언 상태를 EKS에 반영한다. Image는 Git SHA로 식별해 Dev에서 확인한 동일 Image를 Production에 승격한다. Production은 승인 후 Rolling Update로 배포하고, 이전 Production SHA를 지정하는 전용 Workflow로 Rollback한다.

---

## 14. ConfigMap·Secret·IAM

| 종류 | 관리 위치 |
| --- | --- |
| 비밀이 아닌 애플리케이션 설정 | ConfigMap |
| 여러 서비스가 공유하는 운영 설정 | Parameter Store |
| 기존 비밀값 | Parameter Store SecureString 유지 |
| 자동 교체가 필요한 비밀값 | Secrets Manager |

모든 비밀값을 즉시 Secrets Manager로 이전하지 않는다. Git·Helm Values·Terraform 코드에는 Secret 원문을 저장하지 않는다.

- AWS 권한은 Workload별 ServiceAccount와 EKS Pod Identity로 최소화한다.
- Vertex AI 접근은 GCP Workload Identity Federation을 사용한다.
- 같은 Spring Image에 공통 비밀값이 필요한 한계는 NetworkPolicy와 최소 권한으로 보완한다.

---

## 15. Monitoring

EKS 내부에는 수집기만 두고 장기 저장소와 Dashboard는 Cluster 외부의 관리형 서비스로 구성한다. EKS 장애 시 모니터링 시스템까지 함께 사라지는 것을 방지하고, Prometheus·Grafana의 저장소와 고가용성을 직접 운영하지 않기 위해서다.

| 영역 | 구성 |
| --- | --- |
| Metrics | Amazon Managed Service for Prometheus |
| Logs | CloudWatch Logs |
| Traces | AWS X-Ray 또는 ADOT |
| Dashboard | Amazon Managed Grafana |
| Alert | CloudWatch Alarm·Alertmanager → SNS |

필수 관측 대상은 요청 성공률·p95, Pod Restart·Pending, Node 자원, DB 연결 대기, Valkey Lag·Pending, AI Worker 실패, Vertex AI 지연·오류, ALB Target과 Waypoint 상태다.

---

## 16. 배포 안정성과 장애 대응

### 16.1 Probe

Probe는 Container의 상태를 Kubernetes에 알려주는 검사다. 세 Probe는 목적과 실패 시 동작이 다르므로 같은 기준으로 구성하지 않는다.

| Probe | 확인 대상 | 실패 시 동작 | Need U 적용 목적 |
| --- | --- | --- | --- |
| **Startup** | 애플리케이션 초기화 완료 여부 | 성공할 때까지 Liveness·Readiness 실행 보류 | Spring Boot의 느린 시작 중 불필요한 재시작 방지 |
| **Liveness** | Process가 재시작해야만 복구되는 상태인지 | Kubelet이 Container 재시작 | Deadlock·Event Loop 중단 등 내부 장애 복구 |
| **Readiness** | 현재 새 요청이나 작업을 받을 준비가 됐는지 | Service·ALB 대상에서 제외, 재시작하지 않음 | 시작·배포 중인 Pod로 트래픽 유입 방지 |

```text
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

Rolling Update에서는 Readiness를 통과한 새 Pod만 가용 Replica로 인정한다. 따라서 Probe는 단순 모니터링이 아니라 `maxUnavailable: 0` 배포의 안전장치다.

#### 외부 의존성을 Probe에서 제외하는 이유

RDS·Valkey·Vertex AI와 같은 공유 외부 서비스의 장애를 Liveness에 포함하지 않는다. Pod를 재시작해도 외부 서비스는 복구되지 않으며, 모든 Pod가 동시에 재시작되는 연쇄 장애가 발생할 수 있기 때문이다.

Readiness에서도 공유 외부 서비스의 전체 장애를 직접 기준으로 삼지 않는다.

- RDS 장애 시 모든 Backend Pod가 동시에 Not Ready가 되어도 Database가 복구되는 것은 아니다.
- Valkey A 장애를 Readiness에 넣으면 인증·추천·소셜 Pod가 모두 제외될 수 있다.
- Valkey B와 Vertex AI 장애는 AI 기능의 문제인데 전체 Backend까지 제외하면 장애 범위가 커진다.

외부 의존성 상태는 Metrics와 Alert로 관측하고, 애플리케이션에서는 Timeout·Circuit Breaker·기능별 오류 응답으로 처리한다. 단, 특정 Pod만 RDS 또는 Valkey에 연결하지 못하는 상태를 구분할 수 있다면 별도의 Readiness Health Indicator를 검토할 수 있다.

### 16.2 Workload별 Probe 설계

여기서 Workload는 팀이나 사용자 기능이 아니라 **독립적으로 실행·배포·확장되는 Kubernetes 실행 단위**를 뜻한다. 5장에서 정한 장기 실행 Deployment를 기준으로 `frontend`, 기능별 Backend API와 `ai-worker`를 구분했다.

- `frontend`: Next.js Container로 별도 배포·확장
- `auth-api`·`recommendation-api`·`social-api`: 같은 Spring Image를 사용하지만 Deployment와 Replica를 독립 관리
- `ai-worker`: HTTP 요청이 아니라 Stream을 소비하므로 API Pod와 상태 판단 기준이 다름

CronJob인 AI 상품 카탈로그 Batch는 계속 실행되는 Pod가 아니므로 이 Probe 표에서 제외한다. Batch는 Probe 대신 Job 완료·실패 상태와 실행 시간으로 판단한다. RDS·Valkey·Vertex AI는 EKS Workload가 아닌 외부 관리형 서비스이므로 각 서비스의 Metrics와 Alarm으로 관측한다.

| 대상 | Startup | Liveness | Readiness |
| --- | --- | --- | --- |
| `auth-api`·`recommendation-api`·`social-api` | `/livez` | `/livez` | `/readyz` |
| `frontend` | 시작이 충분히 빠르면 생략 | `/api/health/live` | `/api/health/ready` |
| `ai-worker` | `/livez` | `/livez` | `/readyz` |
| ALB Target Group | 해당 없음 | 해당 없음 | Backend·Frontend의 HTTP Health 경로 사용 |

#### Backend

- Startup Probe와 Liveness Probe는 `/livez`, Readiness Probe는 `/readyz`를 사용한다.
- `/livez`는 Spring Process와 애플리케이션 내부 상태만 확인하고 RDS·Valkey·Vertex AI 상태를 포함하지 않는다.
- `/readyz`는 Web Server, 필수 Bean과 요청 처리 준비 상태를 확인한다.
- 두 경로는 인증 없이 Kubernetes와 ALB에서 접근할 수 있게 하되 상세 Component 정보는 노출하지 않는다.
- 현재 Spring Security는 `/actuator/health`만 허용하므로 `/livez`와 `/readyz` Endpoint 구현 및 Security 예외 설정이 필요하다.
- 세 Backend Deployment는 같은 Spring Image를 사용하므로 Probe 구조는 공통으로 관리한다.

현재 `/actuator/health`는 Redis와 Database Health Indicator가 함께 포함될 수 있어 Probe 경로로 그대로 사용하지 않는다. Actuator Health Group 또는 별도 Endpoint를 이용해 `/livez`와 `/readyz`를 분리한다.

#### Frontend

- Liveness Probe는 `/api/health/live`, Readiness Probe와 ALB Health Check는 `/api/health/ready`를 사용한다.
- 두 경로는 인증·Cookie 없이 접근할 수 있으며 Redirect하지 않는다.
- Backend·Database·Redis·외부 인증 서비스 등 외부 의존성을 호출하지 않고 Next.js Process의 상태만 확인한다.
- Health 응답은 캐시하지 않으며 민감한 정보나 상세 내부 상태를 노출하지 않는다.
- 시작 시간이 충분히 짧으면 Startup Probe는 생략하고, 초기화 시간이 길어지면 추가한다.

#### AI Worker

- AI Worker는 외부 HTTP 요청을 받지 않아 ClusterIP Service가 없지만, Readiness는 Rolling Update에서 새 Worker가 작업을 소비할 준비가 됐는지 판단하는 데 사용한다.
- HTTP Health Endpoint가 정상이어도 Redis Streams Consumer Loop가 멈출 수 있으므로 Process 상태만으로는 충분하지 않다.
- 초기에는 `/livez`와 `/readyz` 기반 Actuator Probe를 사용하고, Stream Lag·Pending 수·가장 오래된 Pending 시간을 Alert로 관측한다.
- Consumer Heartbeat는 Redis Streams Consumer Loop의 최근 Poll 시각을 기록해 Worker Process는 살아 있지만 작업 소비가 중단된 상태를 감지하는 방식이다. 현재 구현된 기능이 아니므로 초기 필수 범위에는 포함하지 않는다.
- 운영 중 Process Probe는 정상이지만 Consumer 중단을 탐지하지 못하는 사례가 확인되면 Consumer Health Indicator와 Heartbeat를 추가한다.
- Worker 종료 시 새 작업 소비를 먼저 중단하고 처리 중 작업을 완료하거나 Pending으로 남겨 다른 Worker가 회수하게 한다.

#### ALB Health Check와 Readiness

ALB Health Check는 Kubernetes Probe가 아니지만 같은 준비 상태를 판단해야 한다. Backend Target Group은 `/readyz`, Frontend Target Group은 `/api/health/ready`를 사용한다.

```text
Readiness 성공
→ Pod가 Service Endpoint에 포함
→ ALB Target Health Check 성공
→ 외부 요청 수신
```

ALB Health Check는 WebSocket이 아닌 일반 HTTP 경로를 사용한다. 새 Pod가 ALB에서 Healthy 상태가 되기 전에 기존 Pod가 종료되지 않도록 Pod Readiness Gate 적용 여부도 함께 확인한다.

#### 초기 설정 기준

| 항목 | 초기 기준 | 의미 |
| --- | --- | --- |
| Startup | `periodSeconds: 10`, `failureThreshold: 30` | 최대 300초 동안 시작 허용 |
| Liveness | `periodSeconds: 10`, `timeoutSeconds: 2`, `failureThreshold: 3` | 약 30초 연속 실패 시 재시작 |
| Readiness | `periodSeconds: 5`, `timeoutSeconds: 2`, `failureThreshold: 3` | 준비되지 않은 Pod를 빠르게 요청 대상에서 제외 |

Startup 허용시간은 다음 원칙으로 정한다.

```text
Startup 허용시간 = 실제 기동시간 p99 × 안전계수
failureThreshold = ceil(Startup 허용시간 ÷ periodSeconds)
```

안전계수는 공식 고정값이 아니므로 실제 기동시간 분포를 기준으로 정한다. 현재 값은 시작점이며 Spring·Next.js 시작 시간과 Health Endpoint 응답 지연을 측정해 조정한다. Timeout을 지나치게 짧게 잡으면 일시적인 CPU 지연으로 정상 Pod가 제외되거나 재시작될 수 있고, 지나치게 길면 장애 감지가 늦어진다.

### 16.3 Rolling Update와 PDB

- Frontend·Backend는 `maxSurge: 1`, `maxUnavailable: 0`으로 Rolling Update한다.
- 자발적 Node Drain에 대비해 `maxUnavailable: 1` PDB를 적용한다.
- PDB는 Node·AZ 장애 같은 비자발적 장애를 막지 못한다.
- AI Worker는 PDB보다 Pending 회수·멱등성·Graceful Shutdown을 우선한다.
- 종료 순서는 13장의 `preStop`, 종료 유예시간과 ALB Target 해제 정책을 따른다.

[Kubernetes — Liveness, Readiness and Startup Probes](https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/)

---

## 최종 구조

<img width="850" height="450" alt="image" src="https://github.com/user-attachments/assets/c288426d-d2ae-40b1-aeb7-335cbafa6a53" />


> Need U V3는 Dev·Production EKS를 분리하고 Production을 3 AZ로 구성한다. 기능별 Backend Deployment는 동일한 Spring Image를 유지하면서 독립적인 ClusterIP Service·Replica·배포·Auto Scaling 정책을 갖는다. 외부 요청은 Gateway API와 ALB, 내부 통신은 ClusterIP와 Istio Ambient, Pod 네트워크는 AWS VPC CNI와 NetworkPolicy를 사용한다.
