## 1. Kubernetes 도입 판단

V2는 Backend·Frontend·AI Server를 ECS+Fargate의 독립 Service로 운영한다. V3에서는 여러 팀이 서로 다른 배포 주기로 API, WebSocket/SSE, Queue Worker, Batch를 운영한다고 가정한다.

트래픽 증가, Queue 기반 확장, WebSocket/SSE, Workload별 IAM 권한은 ECS에서도 구현할 수 있다. ECS는 SQS backlog를 기준으로 Service를 확장하고 Task별 IAM Role을 부여할 수 있다. 따라서 이것만으로 Kubernetes 도입을 정당화되지는 않는다.

- [Amazon ECS — SQS Queue 기반 Auto Scaling](https://docs.aws.amazon.com/autoscaling/application/userguide/scale-sqs-queue-cli.html)
- [Amazon ECS — Task IAM Role](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task-iam-roles.html)

Need U가 Kubernetes를 도입하는 핵심 이유는 다음과 같다.

- Namespace·RBAC·ResourceQuota를 통한 **팀별 자원과 권한 정책 표준화**
- Helm·Argo CD를 통한 배포 방식과 Kubernetes Resource 정의 표준화
- API, Worker, Batch 등 서로 다른 Workload를 공통 운영 모델로 관리

Kubernetes 공식 문서는 멀티팀 환경에서 Namespace, RBAC, ResourceQuota를 이용해 접근 범위와 자원 독점을 제한하는 방식을 설명한다. [Kubernetes Multi-tenancy](https://kubernetes.io/docs/concepts/security/multi-tenancy/)

### 결정

> V3에서는 트래픽 증가 자체가 아니라 여러 팀의 자원·권한·배포 정책을 공통 플랫폼으로 표준화하기 위해 Kubernetes를 도입한다.
>

---

## 2. V3 서비스 규모 가정

2025년 12월 중순 기준 카카오톡 선물하기의 평균 MAU가 약 2,900만 명을 넘었다는 보도를 참고해 V3 상한을 설정한다. 전자신문 — 카카오톡 선물하기 MAU

| 항목 | V2 | V3 상한 시나리오 |
| --- | --- | --- |
| MAU | 약 291,900 | 약 29,000,000 |
| DAU | 약 72,975 | 약 7,250,000 |
| Peak Hour 사용자 | 약 14,595 | 약 1,450,000 |
| Peak API | 약 101~122 RPS | 기준 Stress 약 10,800~13,000 RPS |
| AI Inference | 약 4.87 RPS | 기준 Stress 약 520 RPS |
| DB QPS | 약 243 | 요청당 실제 Query 수 측정 후 확정 |

산정 가정은 DAU/MAU 25%, Peak Hour 사용자 비율 20%, 사용자당 API 25~30회, AI 이용률 40%, AI 사용자당 추론 3회다. 공개 실측값이 아니므로 부하 테스트 전 가설로만 사용한다.

> MAU와 RPS 증가는 Kubernetes 도입 근거가 아니라 용량 시험 범위를 정하기 위한 값이다.
>

---

## 3. 조직과 실행 단위

### 조직 가정

| 팀 | 담당 영역 |
| --- | --- |
| 추천·AI 팀 | 추천, 상품, AI 대화·분석 |
| 소셜 팀 | 회원·인증, 친구, 익명 대화 |
| 알림·일정 팀 | 알림, 캘린더·이벤트 |
| 플랫폼 팀 | 공통 배포 환경, 권한, 자원 정책 |

팀 구분이 곧 MSA 분리를 의미하지 않는다. Backend는 하나의 Spring Boot Repository와 Docker Image를 유지하고, Kubernetes에서는 역할별 Deployment와 Label로 실행 Pool만 구분한다.

### 현재 실행 단위

| Workload | 실행 방식 | 확장 기준 |
| --- | --- | --- |
| `frontend` | Next.js 상시 서버 | CPU·RPS |
| `backend-api` | Spring API, WebSocket/SSE | CPU·RPS·동시 연결 |
| `ai-worker` | Redis Streams Consumer | Consumer Group Lag |
| `ai-catalog-batch` | AI Batch Image 기반 주기 실행 | Schedule |

`backend-api`와 `ai-worker`는 같은 Spring Image를 사용할 수 있지만 Spring Profile·조건부 Bean 등으로 실제 실행 역할이 달라져야 한다. Label만 다르게 붙여서는 기능이 분리되지 않는다. AI 상품 카탈로그 Batch는 AI Repository의 별도 Batch Image를 사용한다.

---

## 4. Kubernetes 운영 플랫폼과 Node 공급 방식

### 4.1 kubeadm과 Amazon EKS 비교

| 항목 | kubeadm | Amazon EKS |
| --- | --- | --- |
| Control Plane·etcd | 직접 설치·운영 | AWS 관리 |
| Upgrade·인증서·백업 | 직접 관리 | EKS 관리 절차 사용 |
| AWS IAM 연동 | 별도 구성 | [EKS Pod Identity](https://docs.aws.amazon.com/eks/latest/userguide/pod-identities.html) 지원 |
| AWS Network·Storage 연동 | 직접 구성 | EKS Add-on·Controller 활용 |
| 운영 자유도 | 높음 | 일부 제한 |
| 운영 부담 | 높음 | 상대적으로 낮음 |

Need U는 Scheduler, Control Plane, etcd를 직접 수정해야 할 요구가 없다. 따라서 Control Plane 운영은 AWS에 맡기고 애플리케이션 배포·확장·관측에 집중하기 위해 **Amazon EKS**를 선택한다.

### 4.2 EKS Workload 실행 방식

EKS에서 Pod를 실행하는 주요 방식은 다음과 같다.

- **EC2 Node:** EC2 Instance를 Kubernetes Worker Node로 사용
- **Fargate:** Node를 직접 관리하지 않고 Pod 단위로 실행
- **Hybrid Node:** 온프레미스 또는 외부 서버를 EKS에 연결

Need U는 온프레미스 서버를 운영하지 않으므로 Hybrid Node를 제외한다.

Fargate는 Node 관리 부담이 낮지만 DaemonSet과 EBS Volume 사용 등에 제약이 있다. Need U는 모니터링 Agent와 Network·Storage 관련 Node 구성요소를 사용하므로 **EC2 Node를 기본 실행 환경으로 선택한다.**

[EKS Compute Options](https://docs.aws.amazon.com/eks/latest/userguide/eks-compute.html) · [EKS Fargate](https://docs.aws.amazon.com/eks/latest/userguide/fargate.html)

### 4.3 EC2 Node 공급·확장 방식 비교

| 항목 | MNG + Cluster Autoscaler | Karpenter | EKS Auto Mode |
| --- | --- | --- | --- |
| 기본 구조 | 미리 정의한 Node Group 사용 | Pod 요구사항에 맞는 EC2 생성 | AWS 관리형 Karpenter 기반 |
| 확장 방식 | Node Group의 수량 조절 | 필요한 사양의 EC2 직접 선택 | AWS가 필요한 EC2 선택 |
| 적합한 환경 | 비교적 일정한 Workload | 변화가 크고 Compute 요구가 다양한 환경 | Node 운영 부담을 최소화하려는 환경 |
| 운영 책임 | Node Group·CA 설정 | Controller·IAM·NodePool 관리 | Node 공급 구성요소를 AWS가 관리 |
| 비용 최적화 | 미리 정의한 Instance 범위 | 다양한 Instance·Spot·Node 통합에 유리 | 자동 통합 지원, 관리 요금 추가 |
| 제어·가시성 | 높음 | 높음 | 상대적으로 제한적 |

Karpenter는 Worker Node 종류가 아니라, Pending Pod의 Resource와 Scheduling 조건에 적합한 EC2 Node를 생성하고 불필요한 Node를 제거하는 Node Provisioner다.

EKS Auto Mode는 Karpenter뿐만 아니라 Node OS, VPC CNI, EBS CSI, Load Balancer Controller 등을 AWS가 관리한다. 운영 부담은 낮지만 Auto Mode 관리 요금이 추가되고, Node와 관리형 구성요소에 대한 직접 제어·가시성이 줄어든다.

[AWS Karpenter Best Practices](https://docs.aws.amazon.com/eks/latest/best-practices/karpenter.html) · [EKS Auto Mode](https://docs.aws.amazon.com/eks/latest/best-practices/automode.html)

### 4.4 Node 공급·확장 방식 선택

초기에는 **Managed Node Group과 Cluster Autoscaler**를 사용한다.

- Managed Node Group으로 평상시와 단일 AZ 장애에 필요한 기본 용량을 확보한다.
- Cluster Autoscaler가 설정된 최소·최대 범위 안에서 Node 수를 조절한다.
- MNG 최대 용량 도달이 반복되거나 다양한 Instance·Spot 최적화가 필요해지면 Karpenter를 재검토한다.

EKS Auto Mode는 운영 부담이 낮지만 추가 관리 요금과 제어·가시성 제약을 고려해 선택하지 않는다.

[EKS Managed Node Groups](https://docs.aws.amazon.com/eks/latest/userguide/managed-node-groups.html) · [EKS Cluster Autoscaler Best Practices](https://docs.aws.amazon.com/eks/latest/best-practices/cas.html) · [AWS Karpenter Best Practices](https://docs.aws.amazon.com/eks/latest/best-practices/karpenter.html)

### 결정

> Kubernetes 운영 플랫폼은 Amazon EKS, Workload 실행 환경은 EC2 Node를 사용한다. 초기 Node 공급과 확장은 Managed Node Group과 Cluster Autoscaler를 사용하고, 추가 최적화 요구가 확인되면 Karpenter를 검토한다.
>

---

## 5. Production AZ 구성

### 5.1 목표

- 월간 가용성 SLO: 99.9%
- 시간으로 환산한 월간 오류 예산: 약 43.2분
- 단일 AZ 장애 직후에도 Peak 트래픽 100% 처리
- 장애 복구를 신규 Node 생성에 의존하지 않는 Static Stability

AWS는 AZ별 장애 확률을 공개하지 않는다. 따라서 정확한 확률이 아니라 **발생 가능성은 낮지만 영향이 큰 단일 AZ 장애**를 기준으로 설계한다.

실제로 2011년 US-EAST-1의 단일 AZ 전원 장애로 해당 리전 EC2 Instance의 약 7%가 영향을 받았으며, AWS는 Multi-AZ로 구성한 애플리케이션은 영향을 피할 수 있었다고 설명했다.

[AWS 장애 보고서](https://aws.amazon.com/message/67457/)

2021년 12월에도 US-EAST-1의 단일 AZ 데이터센터 전원 장애로 Slack, Epic Games Store 등 여러 서비스가 영향을 받았다.

[Ars Technica — AWS 단일 AZ 장애 사례](https://arstechnica.com/information-technology/2021/12/aws-suffers-third-outage-of-the-month/)

이러한 사례는 AZ 장애가 자주 발생한다는 의미가 아니라, 실제 발생했을 때 단일 AZ 의존 서비스의 영향이 크다는 것을 보여준다.

### 5.2 3개 AZ 선택 근거

AWS의 Static Stability 원칙은 AZ 장애가 발생한 후 Auto Scaling으로 새 EC2를 생성하는 것에만 의존하지 않고, 정상 AZ에 필요한 용량을 미리 확보하도록 권고한다.

다음 계산은 트래픽과 용량이 AZ별로 균등하게 분산되고, AZ 하나가 중단되어도 Peak 트래픽 전체를 처리한다는 조건을 전제로 한다.

| AZ 수 | AZ 1개 장애 후 | AZ별 사전 확보 용량 | 전체 사전 확보 용량 |
| --- | --- | --- | --- |
| 2 | 1개 AZ로 처리 | Peak의 100% | Peak의 200% |
| **3** | **2개 AZ로 분산 처리** | **Peak의 50%** | **Peak의 150%** |
| 4 | 3개 AZ로 분산 처리 | Peak의 33.3% | Peak의 133.3% |

3개 AZ에서 각 AZ에 Peak의 50%를 처리할 용량을 확보하면 다음과 같이 동작한다.

```
정상 상태
AZ-A 50% + AZ-B 50% + AZ-C 50% = 150%

AZ-A 장애
AZ-B 50% + AZ-C 50% = 100%
```

2개 AZ는 각 AZ에 Peak의 100%를 준비해야 하므로 전체 200% 용량이 필요하다. 4개 AZ는 예비 용량을 줄일 수 있지만 AZ별 네트워크와 운영 복잡성이 증가한다.

따라서 Need U는 장애 후 두 AZ에 트래픽을 분산하면서 예비 용량과 운영 복잡성의 균형을 맞추기 위해 3개 AZ를 선택한다.

[AWS Builders' Library — Static Stability](https://aws.amazon.com/builders-library/static-stability-using-availability-zones/)

AWS EKS 가이드도 Worker Node를 최소 3개 AZ에 분산하고, AZ 하나가 제외되더라도 정상 AZ가 전체 Workload를 처리할 용량을 미리 확보하도록 권고한다.

[AWS Prescriptive Guidance — EKS Multi-AZ](https://docs.aws.amazon.com/prescriptive-guidance/latest/ha-resiliency-amazon-eks-apps/pod-eviction.html)

### 5.3 Node 수와 Auto Scaling

AZ별 정확한 Node 수는 아직 결정하지 않는다. 필요한 Node 수는 EC2 Instance Type, Pod Resource Requests 및 Node 한 대의 안전 처리량에 따라 달라지기 때문이다.

> 각 AZ에는 Peak 트래픽의 50%를 처리할 수 있는 기본 용량을 Managed Node Group으로 확보하고, 정확한 Node 수는 부하 테스트 결과를 기반으로 결정한다.
>

Cluster Autoscaler는 정상적인 트래픽 변화에 따라 MNG를 설정된 범위 안에서 확장한다. AZ 장애 직후에는 새 EC2 생성이 지연되거나 실패할 수 있으므로 장애 복구를 Auto Scaling에만 의존하지 않는다.

- **3개 AZ + MNG 기본 용량:** AZ 장애에 즉시 대응
- **Cluster Autoscaler:** 설정된 범위 안에서 추가 Node 확장

### 결정

> Production EKS는 3개 AZ로 구성한다. 각 AZ에는 Peak 트래픽의 50%를 처리할 기본 용량을 Managed Node Group으로 사전 확보한다. 정확한 Node 수는 부하 테스트로 확정하며, 추가 Node는 Cluster Autoscaler가 MNG의 최대 범위까지 확장한다.
>

---

## 6. Namespace, Deployment와 Node Group

### 6.1 Namespace

Namespace는 Repository, 담당 영역, 배포 권한과 ResourceQuota를 독립적으로 관리할 필요가 있는 단위로 나눈다.

| Namespace | 역할 | 분리 이유 |
| --- | --- | --- |
| `frontend` | Next.js Frontend | Repository·실행 환경·배포 주기가 Backend와 다름 |
| `backend` | Spring API, AI Worker | 하나의 Spring Repository와 Docker Image 공유 |
| `argocd` | GitOps Controller | 애플리케이션과 배포 관리 권한 분리 |
| `monitoring` | Metrics·Logs Collector | 관측 구성요소와 애플리케이션 분리 |
| `keda` | KEDA Controller | Queue 기반 Worker Scaling 관리 |
| `kube-system` | Kubernetes·AWS 시스템 구성요소 | CoreDNS, VPC CNI 등 핵심 구성요소 관리 |

Frontend와 Backend는 Repository, 실행 환경과 배포 주기가 다르므로 Namespace를 분리한다. 이를 통해 RBAC, ResourceQuota, LimitRange, Secret과 Argo CD 배포 권한을 독립적으로 관리한다.

인증·추천·소셜 기능은 같은 Spring Repository와 Docker Image를 사용하므로 기능별 Namespace로 나누지 않는다.

AI 모델은 GCP Vertex AI에서 실행하므로 EKS에 AI Model Serving Namespace를 두지 않는다. Vertex AI를 호출하는 AI Worker만 `backend` Namespace에서 실행한다.

### 6.2 Deployment

Deployment는 같은 역할의 Pod를 생성하고 Replica, 배포 방식과 Auto Scaling 정책을 관리한다.

| Namespace | Deployment | Image | 역할 |
| --- | --- | --- | --- |
| `frontend` | `frontend` | Next.js Image | SSR·Frontend 요청 처리 |
| `backend` | `auth-api` | 동일한 Spring Image | 인증 요청 처리 |
| `backend` | `recommendation-api` | 동일한 Spring Image | 상품 추천 요청 처리 |
| `backend` | `social-api` | 동일한 Spring Image | 친구·익명 대화 요청 처리 |
| `backend` | `ai-worker` | 동일한 Spring Image | Redis Streams 소비 및 Vertex AI 호출 |

Backend Deployment는 하나의 Spring Repository에서 생성한 동일한 Docker Image를 사용하고 Label로 실행 역할을 구분한다.

```
needu-backend:v3
├─ auth-api             domain=auth
├─ recommendation-api   domain=recommendation
├─ social-api           domain=social
└─ ai-worker            role=ai-worker
```

기능별 Service는 Label Selector로 대상 Pod를 선택한다.

```
/api/v1/auth/*           → auth Service           → domain=auth Pod
/api/v1/recommendation/* → recommendation Service → domain=recommendation Pod
/api/v1/social/*         → social Service         → domain=social Pod
```

이는 Repository와 Docker Image를 분리하지 않고 기능별 Replica와 확장 정책만 구분하는 구조다.

AI 상품 카탈로그 Batch는 AI Repository의 Batch Image를 사용하는 [Kubernetes CronJob](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/)으로 실행한다.

### 6.3 Resource 관리

`frontend`, `backend` Namespace에 각각 ResourceQuota와 LimitRange를 적용한다.

- **ResourceQuota:** Namespace 전체의 CPU·Memory·Pod 수 한도
- **LimitRange:** 개별 Container의 Requests·Limits 기본값과 허용 범위

기능별 Deployment에는 Requests·Limits와 HPA·KEDA 최대 Replica를 설정한다. 기능별로 독립적인 권한과 ResourceQuota가 필요해지면 팀 단위 Namespace 분리를 재검토한다.

### 6.4 Node Group

Node Group은 **필요한 EC2 사양, 중요도와 구매 방식**이 다를 때 분리한다.

| 구분 | 공급 방식 | 배치 대상 | 분리 이유 |
| --- | --- | --- | --- |
| `system-ng` | MNG·On-Demand | Argo CD, KEDA, Cluster Autoscaler, Load Balancer Controller, 수집기 | 애플리케이션 부하로부터 플랫폼 기능 보호 |
| `application-ng` | MNG·On-Demand | Frontend, Backend API, AI Worker | 평상시와 단일 AZ 장애에 필요한 기본 용량 유지 |

Frontend와 Backend는 현재 동일한 범용 On-Demand EC2를 사용할 수 있으므로 `application-ng`를 공유한다. 팀·애플리케이션별로 Node Group을 만들지 않아 자원 파편화와 운영 복잡성을 줄인다.

`system-ng`에는 Taint를 적용하고 플랫폼 Pod만 배치한다. `application-ng`는 3개 AZ에 분산하고, AZ 하나가 중단돼도 남은 두 AZ가 Peak 트래픽을 처리할 기본 용량을 확보한다.

추가 트래픽으로 Pod가 증가하고 기존 Node에 공간이 부족하면 Cluster Autoscaler가 `application-ng`를 설정된 최대 범위까지 확장한다.

Frontend, Backend 또는 AI Worker에 서로 다른 Instance·Spot·보안 격리가 필요하다는 것이 부하 테스트에서 확인되면 전용 Node Group이나 Karpenter 도입을 검토한다.

[AWS Cluster Autoscaler Best Practices](https://docs.aws.amazon.com/eks/latest/best-practices/cas.html) · [AWS Karpenter Best Practices](https://docs.aws.amazon.com/eks/latest/best-practices/karpenter.html)

### 결정

> 애플리케이션 Namespace는 `frontend`, `backend`로 구분하고, Backend 기능은 동일한 Spring Image를 사용하는 역할별 Deployment와 Label로 나눈다. Node는 플랫폼용 `system-ng`와 서비스용 `application-ng`로 분리하며 Cluster Autoscaler로 확장한다.
>

---

## 7. 외부 트래픽과 라우팅

### 7.1 기본 구조

```
사용자
  ↓
CloudFront + WAF
  ↓ HTTPS
ALB
├─ /*                        → frontend Service
├─ /api/v1/auth/*            → auth Service
├─ /api/v1/recommendation/*  → recommendation Service
├─ /api/v1/social/*          → social Service
└─ /ws/*                     → social Service
                                   ↓
                                  Pod
```

`ai-worker`는 Redis Streams의 작업을 소비하므로 외부 Route와 Service를 두지 않는다.

CloudFront에서 HTTP 요청은 HTTPS로 Redirect하고, CloudFront와 ALB 사이도 HTTPS를 사용한다.

### 7.2 Namespace별 Ingress

Ingress는 다른 Namespace의 Service를 직접 참조하지 못한다. 따라서 `frontend`, `backend` Namespace에 각각 Ingress를 만들고 AWS Load Balancer Controller의 IngressGroup으로 하나의 ALB를 공유한다.

```
frontend Namespace
└─ frontend Ingress
   └─ /* → frontend Service

backend Namespace
└─ backend Ingress
   ├─ /api/v1/auth/*           → auth Service
   ├─ /api/v1/recommendation/* → recommendation Service
   ├─ /api/v1/social/*         → social Service
   └─ /ws/*                    → social Service

두 Ingress
└─ 하나의 Public ALB 공유
```

공유 ALB의 Rule을 다른 사용자가 변경하지 못하도록 Ingress 생성·수정 권한은 플랫폼 팀으로 제한하고, IngressClass의 Namespace Selector로 허용할 Namespace를 지정한다.

[AWS Load Balancer Controller — IngressGroup](https://kubernetes-sigs.github.io/aws-load-balancer-controller/latest/guide/ingress/annotations/)

### 7.3 외부 진입 방식 비교

| 방식 | 특징 | 판단 |
| --- | --- | --- |
| ALB | HTTP·HTTPS, 경로 기반 Routing, WebSocket 지원 | `선택` |
| NLB | TCP·UDP, 고정 IP, Source IP 보존 | 현재 요구 없음 |
| API Gateway | API Key, 사용량 제한 등 API 관리 기능 | ALB와 기능 중복 및 추가 비용으로 제외 |
| ALB + NGINX | 세밀한 Rewrite·Retry·Proxy 제어 | Network Hop과 운영 부담 증가로 제외 |

Need U는 HTTP 경로 기반 L7 Routing이 필요하므로 ALB를 사용한다. TCP·UDP 또는 고정 IP 요구가 없어 NLB를 추가하지 않는다.

NGINX가 제공하는 복잡한 Rewrite·Retry·Proxy 정책도 현재 필요하지 않으므로 별도 Ingress Proxy를 운영하지 않는다.

[EKS Load Balancing Best Practices](https://docs.aws.amazon.com/eks/latest/best-practices/load-balancing.html)

### 7.4 ALB Target Type

ALB Target Type은 `ip`를 사용한다.

```
instance 방식
ALB → NodePort → Service → Pod

ip 방식
ALB → Pod IP
```

`ip` 방식은 NodePort와 `kube-proxy` 경유를 제거해 Network Path를 단순화하고, ALB Health Check가 Pod 상태를 직접 확인할 수 있다.

Pod Readiness Gate를 적용해 새 Pod가 ALB Target Group에서 Healthy 상태가 된 후 기존 Pod를 종료하도록 구성한다.

[EKS ALB IP Target](https://docs.aws.amazon.com/eks/latest/best-practices/load-balancing.html)

### 7.5 Ingress 선택

현재 Route는 단순한 경로 기반 Routing이며 플랫폼 팀이 중앙 관리하므로 Ingress를 사용한다.

Gateway API의 팀별 Route 위임, Header Routing과 가중치 Routing은 아직 필요하지 않다. 또한 AWS Load Balancer Controller는 Gateway API 조합을 Production Workload에 아직 권장하지 않고 있다.

다음 조건이 생기면 Gateway API를 재검토한다.

- 기능 팀이 공통 Gateway를 수정하지 않고 Route를 직접 관리해야 하는 경우
- Namespace별 Route 권한 위임이 필요한 경우
- Header·가중치 기반 Routing이 필요한 경우

[Kubernetes Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/) · [AWS Load Balancer Controller — Gateway API](https://kubernetes-sigs.github.io/aws-load-balancer-controller/v2.14/guide/gateway/gateway/)

### 7.6 CloudFront·WAF

CloudFront는 다음 경로만 캐시한다.

- `/_next/static/*`
- 버전이 고정된 이미지·JavaScript·Font 등 정적 자산

다음 요청은 CloudFront를 통과하지만 캐시하지 않는다.

- API
- 로그인 요청
- 사용자별 SSR
- WebSocket·SSE

WAF는 CloudFront에 연결하고 Managed Rule과 Rate-based Rule을 적용한다. AI API에는 별도 Rate-based Rule을 검토한다.

WebSocket은 CloudFront와 ALB가 지원하므로 NLB를 추가하지 않는다. WebSocket Cache Behavior에는 필요한 Upgrade Header를 전달하고, ALB Idle Timeout과 애플리케이션 Heartbeat를 함께 설정한다.

[CloudFront WebSocket](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/distribution-working-with.websockets.html) · [AWS WAF Rate-based Rules](https://docs.aws.amazon.com/waf/latest/developerguide/waf-rule-statement-type-rate-based.html)

ALB 직접 접근은 다음 두 설정으로 제한한다.

- ALB Security Group은 CloudFront Managed Prefix List만 허용
- CloudFront가 추가한 비밀 Custom Header가 없는 요청은 ALB에서 `403` 반환

Custom Header 값은 Secret으로 관리하고 주기적으로 교체한다.

[CloudFront — ALB Origin 접근 제한](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/restrict-access-to-load-balancer.html)

### 결정

> CloudFront와 WAF를 외부 진입점으로 사용하고, AWS Load Balancer Controller가 관리하는 하나의 ALB와 Ingress로 HTTP 경로 기반 Routing을 구성한다. Namespace별 Ingress는 IngressGroup으로 ALB를 공유하며 플랫폼 팀만 수정할 수 있다. ALB는 `ip` Target Type으로 Pod에 직접 전달하고, 기능별 Service를 통해 각 Deployment로 요청을 Routing한다.
>

---

## 8. Auto Scaling

Auto Scaling은 Pod와 Node를 순서대로 확장한다.

```
HPA·KEDA → Pod 수 증가
              ↓
기존 Node에 공간이 없으면 Pod Pending
              ↓
Cluster Autoscaler → MNG Node 증가
```

### 8.1 Frontend·Backend HPA

| Deployment | 초기 Scaling 기준 | 추가 관측 지표 |
| --- | --- | --- |
| `frontend` | CPU 60% | Memory, RPS, p95 |
| `auth-api` | CPU 60% | RPS, p95, 오류율 |
| `recommendation-api` | CPU 60% | RPS, p95, HikariCP Pending |
| `social-api` | CPU 60% | RPS, p95, WebSocket 연결 수 |

초기 검증 범위는 Deployment별 `minReplicas: 3`, `maxReplicas: 6`으로 설정한다.

CPU 사용률이 60%를 지속적으로 넘으면 HPA가 해당 Deployment의 Pod를 늘리고, 트래픽이 감소하면 최소 Replica까지 줄인다.

CPU 60%와 Replica 3~6개는 Production 확정값이 아니다. CPU 50·60·70%에서 응답시간, 오류율과 확장 지연을 비교하고 Pod당 안전 처리량을 측정한 후 확정한다.

`minReplicas: 3`은 3개 AZ 분산을 위한 초기 기준이며, 실제 AZ 분산에는 Topology Spread Constraints를 적용한다. 단일 AZ 장애 후 Peak 트래픽을 처리하기 위한 최소 Replica는 부하 테스트 결과로 결정한다.

HPA의 CPU 사용률은 CPU Request 대비 사용률이므로 모든 Container에 Requests 설정이 선행되어야 한다.

[Kubernetes HPA](https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/)

---

### 8.2 AI Worker KEDA

AI Worker는 CPU가 아니라 Redis Streams의 Consumer Group Lag를 기준으로 확장한다.

```
Redis Streams 작업 증가
→ Consumer Group Lag 증가
→ KEDA가 AI Worker Pod 증가
→ Worker가 Vertex AI 호출
```

- 초기 최대 Replica: 5개
- Worker당 동시 처리: 2건
- Vertex AI 전역 동시 요청 수와 Rate Limit 별도 적용
- Pending 수와 가장 오래된 Pending 시간을 Alert로 관측

Consumer Group Lag는 아직 Worker에 전달되지 않은 작업이고, Pending은 Worker가 가져갔지만 완료하지 않은 작업이다.

최대 5개와 동시 처리 2건은 초기 검증값이다. Queue 대기시간, Vertex AI 응답시간과 Quota를 측정한 후 확정한다.

[KEDA Redis Streams Scaler](https://keda.sh/docs/2.21/scalers/redis-streams/)

---

### 8.3 Node Scaling

단일 AZ 장애에 필요한 기본 Node 용량은 Managed Node Group으로 사전에 확보한다.

HPA·KEDA가 Pod를 늘렸지만 기존 Node에 공간이 없으면 Pod가 Pending 상태가 된다. Cluster Autoscaler는 이를 감지하고 설정된 범위 안에서 Managed Node Group의 Node 수를 늘린다.

```
MNG 최소 Node
→ 평상시와 AZ 장애에 필요한 기본 용량

Cluster Autoscaler
→ 최소·최대 범위에서 MNG Node 수 조절
```

MNG가 최대 Node 수에 도달하면 더 이상 확장되지 않으며, 추가 Pod는 Pending 상태로 남을 수 있다. 따라서 다음 항목을 Alert로 관측한다.

- MNG Node 수가 최대값에 근접
- Pending Pod 발생 및 지속시간
- Node CPU·Memory 사용률
- Node 생성 및 Pod 배치 시간

최대 Node 도달이 반복되면 다음 순서로 대응한다.

1. Requests와 실제 사용량 확인
2. MNG 최대 Node 수 또는 Instance Type 조정
3. 다양한 Instance·Spot과 빠른 Node 공급이 필요하면 Karpenter 도입 검토

Karpenter는 초기 구성에 포함하지 않으며, Cluster Autoscaler로 해결하기 어려운 확장 요구가 확인될 때 도입한다.

[EKS Cluster Autoscaler Best Practices](https://docs.aws.amazon.com/eks/latest/best-practices/cas.html) · [EKS Karpenter Best Practices](https://docs.aws.amazon.com/eks/latest/best-practices/karpenter.html)

---

### 8.4 VPA

VPA는 Requests·Limits를 자동 변경하지 않고 추천값만 수집한다.

VPA가 Requests를 자동 변경하면 Pod 재시작이 발생하고 CPU Request를 기준으로 계산하는 HPA에도 영향을 줄 수 있다. 따라서 추천값을 검토한 후 Helm Values에 수동 반영한다.

[Kubernetes VPA](https://github.com/kubernetes/autoscaler/tree/master/vertical-pod-autoscaler)

### 결정

> Frontend와 기능별 Backend API는 CPU 기반 HPA, AI Worker는 Redis Streams Lag 기반 KEDA로 Pod 수를 조절한다. 기본 Node 용량은 Managed Node Group으로 확보하고, 추가 Pod를 배치할 공간이 부족하면 Cluster Autoscaler가 설정된 최대 범위까지 MNG Node를 확장한다. 최대 Node 도달이 반복되면 용량 설정을 조정하고 Karpenter 도입을 검토한다. 모든 초기 수치는 부하 테스트 후 확정한다.
>

---

## 9. AI 추론 플랫폼

AI 모델은 GCP Vertex AI의 GPU 환경에서 vLLM Custom Container로 서빙한다.

```
EKS Backend API
→ Redis Streams 작업 등록
→ AI Worker가 작업 소비
→ Vertex AI Endpoint 호출
→ 답변 저장 및 사용자 전달
```

- 검증된 모델 Artifact는 GCS에 버전별로 저장한다.
- vLLM Container Image는 Artifact Registry에서 관리한다.
- EKS의 `ai-worker`는 모델을 직접 실행하지 않고 Vertex AI Endpoint를 호출한다.
- AWS와 GCP 인증에는 장기 Service Account Key 대신 Workload Identity Federation을 사용한다.
- 모델 시작에 약 8분이 걸리므로 Scale-to-zero는 사용하지 않는다.
- GCP Region, GPU 종류, 최소·최대 Replica와 Quota는 VRAM·지연시간·비용 및 부하 테스트 후 확정한다.
- Timeout·Retry·중복 저장 방지와 모델 배포·Rollback 정책은 상세 설계에서 정의한다.

Google은 GCS 또는 Hugging Face 모델을 vLLM Custom Container로 Vertex AI Endpoint에 배포하는 방법과 EKS OIDC 기반 Workload Identity Federation을 지원한다.

[Vertex AI — vLLM Custom Container](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/open-models/deploy-custom-vllm) · [Google Cloud — WIF with Kubernetes/EKS](https://docs.cloud.google.com/iam/docs/workload-identity-federation-with-kubernetes)

GPU 선택 근거, 플랫폼 비교, 인증 흐름, Auto Scaling과 장애 처리에 관한 내용은 별도 문서에서 다룬다.

[AI 추론 플랫폼 및 멀티 클라우드 도입 결정](https://github.com/100-hours-a-week/KTB4-4th-wiki/wiki/AI-%EC%B6%94%EB%A1%A0-%ED%94%8C%EB%9E%AB%ED%8F%BC-%EB%B0%8F-%EB%A9%80%ED%8B%B0-%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-%EB%8F%84%EC%9E%85-%EA%B2%B0%EC%A0%95)

### 결정

> AI 모델은 GCP Vertex AI에서 vLLM Custom Container로 서빙한다. EKS의 AI Worker는 Redis Streams 작업을 가져와 Workload Identity Federation으로 Vertex AI Endpoint를 호출한다. 세부 GPU·Replica·Region과 장애 정책은 별도 AI 추론 플랫폼 설계에서 관리한다.
>

---

## 10. Valkey Streams와 Worker 복구

### 10.1 Redis OSS와 Valkey 비교 및 선정

| 항목 | Redis OSS | Valkey |
| --- | --- | --- |
| 개발·관리 | Redis Ltd. 중심 | Linux Foundation 산하 |
| 라이선스 | 버전에 따라 다름 | BSD 3-Clause |
| Pub/Sub·Lock·Streams | 지원 | 지원 |
| Spring Data Redis | 지원 | Redis 명령어 호환 |
| ElastiCache | 지원 | 지원, 비용상 이점 |
| Multi-AZ·Failover | 지원 | 지원 |

V2에서는 ElastiCache for Redis OSS를 OAuth 상태, Rate Limit, Cooldown, 분산 Lock, Pub/Sub에 사용한다.

V3에서는 기존 Redis 기능을 유지하면서 AI 작업 Queue를 위한 Streams와 Consumer Group도 사용해야 하므로 **ElastiCache for Valkey**를 선택한다.

Valkey 선정 이유는 다음과 같다.

- 기존 Redis 기반 기능을 대부분 그대로 사용할 수 있다.
- Streams와 Consumer Group을 이용해 AI 작업 Queue를 구성할 수 있다.
- Redis OSS 대비 비용 측면에서 이점이 있다.
- 오픈소스 기반으로 장기적인 운영이 가능하다.

### 10.2 저장소 분리

| 저장소 | 역할 |
| --- | --- |
| Valkey A | OAuth, Rate Limit, Cooldown, 일반 Lock, Pub/Sub |
| Valkey B | AI 작업 Stream, Consumer Group, AI 대화 Lock |

AI Queue의 부하나 장애가 로그인, Rate Limit, 알림 기능에 영향을 주지 않도록 두 클러스터를 분리한다.

두 클러스터 모두 Multi-AZ와 Automatic Failover를 적용한다.

### 10.3 V2 Redis 전환

V2 Redis OSS를 즉시 제거하지 않고 단계적으로 전환한다.

```
기존 Redis OSS 유지
↓
AI Stream용 Valkey B 도입
↓
AI 작업 처리 방식 전환
↓
안정화 확인
↓
기존 Redis 기능을 Valkey A로 이전
↓
기존 Redis 제거
```

Pub/Sub은 메시지를 저장하지 않기 때문에 전환 기간에는 기존 연결을 유지해 이벤트 누락을 방지한다.

### 10.4 AI 작업 처리와 복구

```
사용자 AI 요청
↓
RDS에 PENDING 저장
↓
Valkey Stream에 작업 등록
↓
AI Worker 처리
↓
Vertex AI 호출
↓
결과를 RDS에 저장
↓
완료 처리
```

Worker가 중단되면 다른 Worker가 미완료 작업을 다시 처리한다.

같은 작업이 중복 처리될 수 있으므로 `messageId`를 기준으로 중복 저장을 방지한다.

Valkey 데이터가 유실되더라도 RDS의 `PENDING` 데이터를 기준으로 작업을 다시 등록해 복구한다.

### 10.5 Backpressure

AI 요청이 처리 속도보다 빠르게 증가하면 Queue에 작업이 쌓일 수 있다.

```
Queue 증가
↓
KEDA가 Worker Scale-Out
↓
최대 처리량 초과
↓
신규 요청 제한 또는 재시도 안내
```

Worker 최대 수와 Queue 한도는 Vertex AI 처리량과 부하 테스트 결과를 기준으로 결정한다.

### 결정

> V3에서는 ElastiCache for Valkey를 사용한다. Redis OSS와의 호환성을 유지하면서 AI 작업 Queue를 위한 Streams를 추가하고, 일반 서비스 기능과 AI 작업을 Valkey A/B로 분리한다. AI 작업 장애는 RDS의 미완료 데이터를 기준으로 복구하며, V2 Redis OSS는 단계적으로 Valkey로 전환한다.
>

---

## 11. Database와 Batch

### 11.1 Database

사용자·친구·대화·알림 등 영구 데이터는 EKS 외부의 **Amazon RDS for MySQL Multi-AZ**에 저장한다.

Primary 장애 시 다른 AZ의 Standby로 자동 Failover한다. 일반적인 Failover 시간은 60~120초이며 DB 상태에 따라 더 길어질 수 있다.

Need U는 MySQL 복제·백업·Failover를 직접 운영할 요구와 전담 인력이 없으므로 Database를 EKS 내부에 배치하지 않는다. Failover 시험을 통해 Spring Connection 재수립과 JVM DNS Cache 동작을 검증한다.

[Amazon RDS Multi-AZ Failover](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.Failover.html)

### 11.2 AI 상품 카탈로그 Batch

AI 상품 카탈로그 작업은 API Pod 내부 Scheduler가 아니라 **[Kubernetes CronJob](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/)**으로 실행한다.

API Pod 내부에서 실행하면 Pod가 여러 개로 확장될 때 작업이 중복 실행될 수 있고, 카탈로그 동기화의 CPU·Memory 사용량이 사용자 API 처리에 영향을 줄 수 있다. CronJob으로 분리하면 API 배포·확장과 관계없이 정해진 일정에 한 번 실행하고, Batch에 별도 자원을 할당하며 실행 결과와 실패를 독립적으로 관리할 수 있다.

상품 동기화 코드는 AI Repository의 **AI Batch Image**를 사용한다.

```
CronJob
  ↓
catalog_sync
  ↓ 성공
catalog_enrich
```

`catalog_sync`와 `catalog_enrich`는 실행 순서가 있으므로 하나의 Job에서 순차적으로 처리한다. 작업은 재실행되더라도 결과가 잘못되지 않도록 멱등성을 보장하고, 최종 실패 시 Alert를 전송한다.

[Kubernetes CronJob](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/)

### 결정

> 영구 데이터는 RDS for MySQL Multi-AZ에 저장한다. API와 Batch의 자원 및 실행 주기를 분리하고, API Pod 확장에 따른 중복 실행을 방지하기 위해 AI 상품 카탈로그 작업을 [Kubernetes CronJob](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/)으로 실행한다.
>

---

## 12. GitOps와 Terraform

### 12.1 도구별 역할

| 도구 | 관리 대상 |
| --- | --- |
| Terraform | VPC, EKS, Node Group, RDS, ElastiCache, ECR, IAM, CloudFront·WAF, GCP 인프라 |
| Helm | Deployment, Service, Ingress, HPA, KEDA, CronJob Template |
| Argo CD | Git의 Helm 설정과 EKS 상태 동기화 |
| GitHub Actions | Test, Image Build, ECR Push, Terraform 검증 |

### 12.2 GitOps 도구 비교 및 Argo CD 선정

| 항목 | Argo CD | Flux CD | GitHub Actions |
| --- | --- | --- | --- |
| Helm 배포 | 지원 | 지원 | 지원 |
| Git 상태 지속 동기화 | 지원 | 지원 | 별도 구현 |
| Drift 감지·복구 | 지원 | 지원 | 별도 구현 |
| Web UI | 기본 제공 | 별도 구성 | Workflow 기록 중심 |
| 운영 중심 | Application·배포 상태 | Kubernetes Controller | CI/CD Pipeline |

**선정 이유**

- **운영 가시성:** Frontend·Backend API·AI Worker의 배포 및 Health 상태를 Web UI에서 통합 확인할 수 있다.
- **배포 책임 분리:** GitHub Actions는 CI·Image Build를, Argo CD는 EKS 배포를 담당한다.
- **설정 일관성:** Git과 실제 EKS 상태의 차이를 감지하고 Self Heal 설정으로 수동 변경을 복구할 수 있다.

### 12.3 CI/CD 및 GitOps 배포 흐름

```
Application Repository
  → GitHub Actions Test·Build
  → Commit SHA Tag로 ECR Push
  → GitOps Repository Helm Values 변경 PR
  → 승인·Merge
  → Argo CD Auto Sync
  → EKS Rolling Update
```

- CI가 Production Cluster에 직접 `kubectl apply`하지 않는다.
- Production은 Helm Values 변경 PR 승인 후 배포한다.
- Rollback은 Git Revert로 이전 Image Tag를 복원한다.
- Terraform은 Cloud Infrastructure와 Argo CD Bootstrap까지만 관리한다.
- Application Kubernetes Resource는 Argo CD만 관리한다.

Argo CD Auto Sync를 사용하면 CI가 Cluster API에 직접 접근하지 않고 Git 변경만으로 배포할 수 있다.

[Argo CD Automated Sync](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/)

Helm은 Template과 Values를 분리해 여러 환경에서 공통 Kubernetes Resource 구조를 재사용한다.

[Helm Chart Template Guide](https://helm.sh/docs/chart_template_guide/)

### **결정**

> Terraform은 클라우드 인프라, GitHub Actions는 검증과 Image Build, Helm은 Kubernetes Template, Argo CD는 EKS 배포와 지속 동기화를 담당한다. Production 변경은 Git PR 승인을 기준으로 추적하고 복구한다.
>

---

## 13. ConfigMap·Secret·IAM

### 설정과 Secret 관리

- **ConfigMap:** 비밀번호나 API Key가 아닌 일반 설정을 관리한다.
- **Parameter Store:** 여러 서비스에서 사용하는 설정을 관리한다.
- **Parameter Store SecureString:** V2에서 사용하던 비밀번호와 API Key를 그대로 유지한다.
- **Secrets Manager:** 비밀번호 자동 변경 등 별도 관리가 필요한 경우에 사용한다.
- 비밀번호와 API Key는 Git이나 배포 설정 파일에 직접 저장하지 않는다.
- EKS에서도 기존 Parameter Store와 Secrets Manager의 값을 사용할 수 있도록 연결한다.

### 권한 관리

- **AWS:** 각 서비스가 필요한 AWS 리소스에만 접근할 수 있도록 권한을 설정한다.
- **GCP:** AI Worker가 별도의 인증 키 파일 없이 Vertex AI에 접근할 수 있도록 설정한다.

### 결정

> V3에서는 기존 Parameter Store를 유지하고, 모든 비밀값을 Secrets Manager로 이전하지 않는다. 자동 변경 등 추가 관리가 필요한 비밀값에만 Secrets Manager를 사용한다. AWS와 GCP 접근 권한은 서비스별로 필요한 범위만 허용한다.
>

### 참고 자료

- [EKS와 Secrets Manager·Parameter Store 연동](https://docs.aws.amazon.com/eks/latest/userguide/manage-secrets.html)
- [EKS Pod Identity](https://docs.aws.amazon.com/eks/latest/userguide/pod-identities.html)

---

## 14. Monitoring

### 모니터링 구성

EKS에서 실행되는 서비스의 상태와 오류를 확인하기 위해 모니터링 환경을 구성한다.

모니터링 데이터는 EKS 외부의 AWS 관리형 서비스에 저장한다. 이를 통해 EKS에 장애가 발생하더라도 이전에 수집한 데이터와 로그를 확인할 수 있도록 한다.

| 영역 | 구성 | 목적 |
| --- | --- | --- |
| 성능 지표 | Prometheus(AMP) | CPU 사용량, 요청 수, 응답시간 등 확인 |
| 로그 | CloudWatch Logs | 애플리케이션 오류 및 장애 원인 확인 |
| 요청 추적 | AWS X-Ray | 서비스 간 요청에서 지연이 발생한 구간 확인 |
| 대시보드 | Amazon Managed Grafana | 모니터링 데이터를 한 화면에서 확인 |
| 알림 | CloudWatch Alarm → SNS | 장애나 이상 상태 발생 시 알림 |

성능 지표와 로그는 EKS 내부의 수집 도구를 통해 각 저장소로 전달한다.

AWS 서비스뿐 아니라 GCP Vertex AI의 상태도 함께 확인할 수 있도록 모니터링 연동을 검토한다.

### 주요 모니터링 항목

- **서비스 상태:** 요청 성공률, 응답시간, 오류 발생 여부
- **Kubernetes 상태:** Pod 재시작, 실행 실패, Node CPU·Memory
- **데이터베이스:** DB 연결 수와 연결 대기 상태
- **AI 처리:** 작업 대기량, 처리 실패 및 재시도
- **Vertex AI:** 요청 오류율, 응답시간, 실행 중인 인스턴스 수

### 결정

> V3에서는 모니터링 데이터의 저장소와 대시보드를 EKS 외부의 관리형 서비스로 구성한다. 서비스 상태, Kubernetes 자원, 데이터베이스 및 AI 처리 현황을 확인하고 장애 발생 시 원인을 분석할 수 있도록 한다.
>

### 참고 자료

- [Amazon Managed Service for Prometheus](https://docs.aws.amazon.com/prometheus/latest/userguide/what-is-Amazon-Managed-Service-Prometheus.html)
- [Amazon EKS Observability](https://docs.aws.amazon.com/eks/latest/userguide/eks-observe.html)

---

## 15. 배포 안정성과 장애 대응

### Probe

- **Startup Probe:** Spring Boot 초기 구동이 끝날 때까지 다른 Probe를 실행시키지 않는다.
- **Readiness Probe:** 요청을 처리할 수 있는 Pod에만 트래픽을 전달한다.
- **Liveness Probe:** 재시작해야 복구되는 애플리케이션 정지를 감지한다.

RDS·Valkey·Vertex AI 같은 외부 서비스 장애를 Liveness 실패로 연결하지 않는다. 외부 장애 때문에 정상적인 Pod까지 반복 재시작되는 것을 방지하기 위해서다.

[Kubernetes Probes](https://kubernetes.io/docs/concepts/workloads/pods/probes/)

### Rolling Update와 PDB

Frontend와 Backend Deployment는 Rolling Update에서 동시에 많은 Pod가 종료되지 않도록 `maxUnavailable`과 `maxSurge`를 설정한다.

또한 Node Drain과 Managed Node Group Update 같은 자발적 중단에서 가용 Pod 수를 보호하기 위해 Frontend와 Backend에 `maxUnavailable: 1` PDB를 적용한다.

PDB는 Node·AZ 장애 같은 비자발적 장애를 막지 못한다. AI Worker는 PDB보다 Queue의 Pending 작업 회수, 멱등 처리와 Graceful Shutdown으로 복구한다.

[Kubernetes Disruptions](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/)

### 결정

> Probe로 비정상 Pod의 트래픽 유입과 재시작을 제어한다. Frontend·Backend에는 Rolling Update 정책과 PDB를 적용하고, AI Worker는 Queue 기반 작업 복구를 우선한다.
>

