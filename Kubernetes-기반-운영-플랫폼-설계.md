> Need U가 국내 대표 선물 서비스 규모로 성장한 상황을 검토하는 Stress Scenario다. 사용자 수와 트래픽은 예측값이 아니라 설계 상한이다.

---

## 1. Kubernetes 도입 판단

V2는 Backend·Frontend·AI Server를 ECS+Fargate의 독립 Service로 운영한다. V3에서는 여러 팀이 서로 다른 배포 주기로 API, WebSocket/SSE, Queue Worker, Batch를 운영한다고 가정한다.

트래픽 증가, Queue 기반 확장, WebSocket/SSE, Workload별 IAM 권한은 ECS에서도 구현할 수 있다. ECS는 SQS backlog를 기준으로 Service를 확장하고 Task별 IAM Role을 부여할 수 있다. 따라서 이것만으로 Kubernetes 도입을 정당화하지 않는다.

- [Amazon ECS — SQS Queue 기반 Auto Scaling](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service-autoscaling-queue.html)
- [Amazon ECS — Task IAM Role](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task-iam-roles.html)

Need U가 Kubernetes를 도입하는 핵심 이유는 다음과 같다.

- Namespace·RBAC·ResourceQuota를 통한 팀별 자원과 권한 정책 표준화
- Helm·Argo CD를 통한 배포 방식과 Kubernetes Resource 정의 표준화
- API, Worker, Batch 등 서로 다른 Workload를 공통 운영 모델로 관리

Kubernetes 공식 문서는 멀티팀 환경에서 Namespace, RBAC, ResourceQuota를 이용해 접근 범위와 자원 독점을 제한하는 방식을 설명한다. [Kubernetes Multi-tenancy](https://kubernetes.io/docs/concepts/security/multi-tenancy/)

### 결정

> V3에서는 트래픽 증가 자체가 아니라 여러 팀의 자원·권한·배포 정책을 공통 플랫폼으로 표준화하기 위해 Kubernetes를 도입한다.

---

## 2. V3 서비스 규모 가정

2025년 12월 중순 기준 카카오톡 선물하기의 평균 MAU가 약 2,900만 명을 넘었다는 보도를 참고해 V3 상한을 설정한다. [전자신문 — 카카오톡 선물하기 MAU](https://www.etnews.com/20260106000263)

| 항목 | V2 | V3 상한 시나리오 |
|---|---:|---:|
| MAU | 약 291,900 | 약 29,000,000 |
| DAU | 약 72,975 | 약 7,250,000 |
| Peak Hour 사용자 | 약 14,595 | 약 1,450,000 |
| Peak API | 약 101~122 RPS | 약 10,100~12,100 RPS |
| AI Inference | 약 4.87 RPS | 약 480 RPS |
| DB QPS | 약 243 | 약 24,200 |

산정 가정은 DAU/MAU 25%, Peak Hour 사용자 비율 20%, 사용자당 API 25~30회, AI 이용률 40%, AI 사용자당 추론 3회다. 공개 실측값이 아니므로 부하 테스트 전 가설로만 사용한다.

> MAU와 RPS 증가는 Kubernetes 도입 근거가 아니라 용량 시험 범위를 정하기 위한 값이다.

---

## 3. 조직과 실행 단위

### 조직 가정

| 팀 | 담당 영역 |
|---|---|
| 추천·AI 팀 | 추천, 상품, AI 대화·분석 |
| 소셜 팀 | 회원·인증, 친구, 익명 대화 |
| 알림·일정 팀 | 알림, 캘린더·이벤트 |
| 플랫폼 팀 | 공통 배포 환경, 권한, 자원 정책 |

팀 구분이 곧 MSA 분리를 의미하지 않는다. 현재 Spring Boot Repository와 Docker Image가 하나이므로 기능별 API Pod를 임의로 만들지 않는다.

### 현재 실행 단위

| Workload | 실행 방식 | 확장 기준 |
|---|---|---|
| `frontend` | Next.js 상시 서버 | CPU·RPS |
| `backend-api` | Spring API, WebSocket/SSE | CPU·RPS·동시 연결 |
| `ai-worker` | Redis Streams Consumer | Consumer Group Lag |
| `batch` | 주기 실행 | Schedule |

`backend-api`, `ai-worker`, `batch`는 같은 이미지를 사용할 수 있지만 Spring Profile·조건부 Bean 등으로 실제 실행 역할이 달라져야 한다. Label만 다르게 붙여서는 기능이 분리되지 않는다.

---

## 4. EKS 선택

### kubeadm과 EKS

| 항목 | kubeadm | Amazon EKS |
|---|---|---|
| Control Plane·etcd | 직접 운영 | AWS 관리 |
| Upgrade·인증서 | 직접 관리 | EKS 절차 사용 |
| Worker Node | 직접 구성 | Managed Node Group 사용 가능 |
| AWS IAM 연동 | 별도 구성 | Pod Identity 지원 |
| AWS Networking·Storage | 직접 연동 | EKS Add-on·Controller 활용 |

Need U에는 Scheduler 내부 로직, Control Plane 설정, etcd 복구 절차를 직접 수정해야 할 요구가 없다. 플랫폼 팀이 애플리케이션 배포·확장·관측에 집중하도록 EKS를 선택한다.

### Managed Node Group

Managed Node Group은 EC2 Node 생성·등록·업데이트·종료를 관리하며 업데이트와 종료 과정에서 Node Drain을 수행한다. Node Auto Repair도 적용할 수 있다. [EKS Managed Node Groups](https://docs.aws.amazon.com/eks/latest/userguide/managed-node-groups.html)

Self-managed Node는 Kernel, Bootstrap, AMI, 교체 절차를 직접 통제해야 할 때 유리하다. Need U에는 해당 요구가 없으므로 운영 부담이 낮은 Managed Node Group을 사용한다.

### EC2 Node와 Fargate

EKS Fargate는 DaemonSet을 지원하지 않고 EBS Volume을 Pod에 Mount할 수 없다. Observability Agent, EBS CSI Node 구성요소 등 Node 수준 기능을 고려해 EC2 Managed Node Group을 기본 Worker로 선택한다. [EKS Fargate 제약](https://docs.aws.amazon.com/eks/latest/userguide/fargate.html)

### 비용

EKS Cluster 비용은 표준 지원 버전이 시간당 $0.10, Extended Support가 시간당 $0.60이며 EC2·Load Balancer·Storage 비용은 별도다. [Amazon EKS Pricing](https://aws.amazon.com/eks/pricing/)

### 결정

> Kubernetes 운영 플랫폼은 Amazon EKS, Worker는 EC2 Managed Node Group을 사용한다.

---

## 5. Production AZ 구성

### 목표

- 월간 가용성 SLO: 99.9%
- 30일 기준 시간 기반 오류 예산: 43.2분
- 단일 AZ 장애 직후에도 Peak 트래픽 100% 처리
- 신규 Node 생성 완료에 의존하지 않는 Static Stability

AWS는 AZ별 장애 확률을 공개하지 않는다. 따라서 장애 확률이 아니라 **낮은 빈도·큰 영향도의 장애 시나리오**를 기준으로 설계한다.

AWS의 Static Stability 원칙은 AZ 장애 후 새 인스턴스를 만드는 방식에만 의존하지 않고, 장애 전에 필요한 용량을 준비하도록 권고한다. AWS의 3 AZ 사례는 전체 용량을 50% 초과 확보해 각 AZ를 시험된 최대 용량의 약 66% 수준으로 운영한다. [AWS Builders' Library — Static Stability using Availability Zones](https://aws.amazon.com/builders-library/static-stability-using-availability-zones/)

| AZ 수 | AZ 1개 장애 후 남는 AZ | AZ별 필요 용량 | 전체 사전 용량 |
|---:|---:|---:|---:|
| 2 | 1 | Peak의 100% | Peak의 200% |
| **3** | **2** | **Peak의 50%** | **Peak의 150%** |
| 4 | 3 | Peak의 33.3% | Peak의 133.3% |

AWS EKS 고가용성 가이드도 Worker Node를 최소 3개 AZ에 분산하고, AZ 하나가 제외되어도 정상 AZ가 전체 Workload를 처리할 용량을 사전 확보하도록 권고한다. [AWS Prescriptive Guidance — EKS Multi-AZ](https://docs.aws.amazon.com/prescriptive-guidance/latest/ha-resiliency-amazon-eks-apps/pod-eviction.html)

### 결정

> Production은 3 AZ로 구성한다. 2 AZ보다 사전 확보 용량을 200%에서 150%로 낮추면서, AZ 하나가 중단된 뒤에도 두 AZ에 서비스를 분산하기 위한 선택이다. 99.9% SLO 자체가 3 AZ를 의무화하는 것은 아니다.

### 구현 조건

- `topologySpreadConstraints`로 Pod를 AZ와 Node에 분산한다. [Kubernetes Pod Topology Spread](https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/)
- AZ별 기존 Node·Pod가 Peak의 50%를 처리하는지 부하 테스트한다.
- ALB, RDS, Redis, 외부 AI까지 포함해 AZ 장애 중 오류율과 p95를 검증한다.
- `minReplicas: 3`은 분산 시작점일 뿐 처리량 보장이 아니다.

---

## 6. Namespace와 Node Group

### Namespace

| Namespace | 역할 |
|---|---|
| `frontend` | Next.js Frontend |
| `backend` | Spring API, AI Worker, Batch |
| `argocd` | GitOps Controller |
| `monitoring` | Metrics·Logs Collector |
| `keda` | KEDA 구성요소 |
| `kube-system` | Kubernetes·AWS 시스템 구성요소 |

AI 모델은 Vertex AI에서 실행하므로 EKS에 별도 AI Model Serving Namespace를 두지 않는다.

### Node Group

| Node Group | 배치 대상 |
|---|---|
| `system-ng` | Argo CD, AWS Load Balancer Controller, KEDA, 수집기 |
| `application-ng` | Frontend, Backend API, AI Worker |

- 두 Node Group 모두 Managed Node Group과 On-Demand로 시작한다.
- `system-ng`에는 Taint를 적용하고 플랫폼 Pod만 Toleration하도록 한다.
- AI Worker는 초기에는 `application-ng`를 공유한다.
- API 자원 경합이나 Spot 요구가 확인되면 `worker-ng`를 추가한다.

Node Group을 과도하게 나누면 Autoscaler 탐색과 운영 구성이 복잡해지므로 실제 격리 요구가 있는 단위만 분리한다. [EKS Cluster Autoscaler Best Practices](https://docs.aws.amazon.com/eks/latest/best-practices/cas.html)

---

## 7. 외부 트래픽과 라우팅

### 기본 구조

```text
CloudFront + WAF
       ↓
      ALB
 ├─ /*        → frontend ClusterIP Service
 └─ /api/v1/* → backend-api ClusterIP Service
```

- HTTP 80은 HTTPS 443으로 Redirect한다.
- AWS Load Balancer Controller가 Ingress를 기준으로 ALB를 관리한다.
- ALB Target Type은 `ip`를 사용해 Pod IP로 직접 전달한다. AWS도 EKS에서 IP Target Type을 권장하며, NodePort 경유를 제거해 Network Path를 단순화한다고 설명한다. [EKS Load Balancing Best Practices](https://docs.aws.amazon.com/eks/latest/best-practices/load-balancing.html)
- HTTP 경로 기반 L7 Routing이 필요하므로 ALB를 사용한다. TCP·UDP 또는 고정 IP 요구가 없어 NLB는 추가하지 않는다. [EKS ALB Ingress](https://docs.aws.amazon.com/eks/latest/userguide/alb-ingress.html)
- WebSocket/SSE는 초기에는 Backend Service로 전달하고 독립 확장 필요 시 Route와 Deployment를 분리한다.

### Ingress 선택

현재 외부 Route는 Frontend와 Backend 두 개이며 플랫폼 팀이 중앙 관리한다. Gateway API가 제공하는 팀별 Route 위임, Header·가중치 Routing을 아직 요구하지 않으므로 Ingress를 우선 사용한다.

Kubernetes는 Gateway API를 후속 API로 권장하지만 Ingress는 Stable이며 제거 예정이 아니다. [Kubernetes Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/)

현재 AWS Load Balancer Controller 문서는 Gateway API 조합을 Production에 아직 권장하지 않으며 일부 Conformance Gap이 있음을 명시한다. [AWS Load Balancer Controller — Gateway API](https://kubernetes-sigs.github.io/aws-load-balancer-controller/v2.14/guide/gateway/gateway/)

다음 조건이 생기면 Gateway API를 재검토한다.

- 기능 팀이 공통 Gateway를 건드리지 않고 자체 Route를 배포해야 함
- Namespace별 Route 권한 위임 필요
- Header·가중치 기반 Routing을 표준 리소스로 관리해야 함

### CloudFront·WAF

- CloudFront는 `/_next/static/*`와 버전 고정 정적 자산만 캐시한다.
- API, 로그인, 사용자별 SSR, WebSocket/SSE는 캐시하지 않는다.
- WAF는 CloudFront에 연결하고 AI API에 Rate-based Rule을 검토한다. [AWS WAF Rate-based Rules](https://docs.aws.amazon.com/waf/latest/developerguide/waf-rule-statement-type-rate-based.html)
- ALB 직접 접근은 CloudFront Custom Header 검증 또는 CloudFront Managed Prefix List를 이용해 제한한다. [CloudFront — Custom Header로 Origin 접근 제한](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/restrict-access-to-load-balancer.html)

---

## 8. Auto Scaling

### Frontend·Backend

- HPA CPU 60%를 초기 가설로 사용한다.
- 초기 범위는 `minReplicas: 3`, `maxReplicas: 6`이다.
- Memory, RPS, p95와 Backend의 HikariCP Pending을 함께 관측한다.
- WebSocket/SSE 적용 시 동시 연결 수를 추가한다.

HPA의 CPU Utilization은 Container의 CPU Request 대비 사용률이므로 Requests 설정이 선행되어야 한다. [Kubernetes HPA](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/)

60%와 3~6개는 공식 권장값이 아니다. CPU 50·60·70%에서 p95·오류율·확장 지연을 비교하고, Pod당 지속 가능 RPS와 AZ 장애 후 잔여 처리량으로 확정한다.

### AI Worker

- KEDA Redis Streams Scaler의 Consumer Group Lag를 사용한다.
- Pending 수와 가장 오래된 Pending 시간을 별도 Alert로 관측한다.
- 초기값은 최대 5 Pods, Worker당 동시 처리 2건이다.
- Vertex AI 전역 동시 요청 수와 Rate Limit은 별도로 제한한다.

AI Worker는 Vertex AI 응답 대기 중 CPU가 낮아도 Queue가 쌓일 수 있으므로 CPU보다 Lag가 수요를 더 잘 표현한다. KEDA는 Redis Stream Consumer Group의 Lag와 Pending Entries 기반 확장을 지원한다. [KEDA Redis Streams Scaler](https://keda.sh/docs/2.21/scalers/redis-streams/)

### Node

- Managed Node Group과 구조가 단순한 초기 단계에는 Cluster Autoscaler를 사용한다.
- Node 생성 지연, 다양한 Instance Type, Spot 최적화 필요가 확인되면 Karpenter를 검토한다. [EKS Karpenter Best Practices](https://docs.aws.amazon.com/eks/latest/best-practices/karpenter.html)
- VPA는 자동 변경하지 않고 추천값만 Requests·Limits 조정에 활용한다. [Kubernetes VPA](https://github.com/kubernetes/autoscaler/tree/master/vertical-pod-autoscaler)

---

## 9. AI 추론 플랫폼

- 모델은 Vertex AI GPU 환경에서 vLLM Custom Container로 서빙한다.
- 검증된 모델 Artifact는 GCS 저장을 우선 검토한다.
- EKS의 `ai-worker`가 Redis Streams 작업을 가져와 Vertex AI Endpoint를 호출한다.
- AWS와 GCP 인증은 장기 Service Account Key 대신 Workload Identity Federation을 사용한다.

Google은 Hugging Face 또는 Cloud Storage 모델을 vLLM Custom Container로 Vertex AI Endpoint에 배포하고 GPU와 최소·최대 Replica를 설정하는 절차를 제공한다. [Vertex AI — vLLM Custom Container](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/open-models/deploy-custom-vllm)

Google은 EKS OIDC Issuer와 Kubernetes ServiceAccount를 이용한 Workload Identity Federation을 공식 지원한다. [Google Cloud — WIF with Kubernetes/EKS](https://docs.cloud.google.com/iam/docs/workload-identity-federation-with-kubernetes)

최종 확정 전 GCP Region, GPU VRAM·비용, 최소 Replica, Quota, Cold Start, 서울 리전 간 지연시간을 측정한다.

---

## 10. Redis Streams와 Worker 복구

### 저장소 분리

| 용도 | 저장소 |
|---|---|
| Cache·Pub/Sub | ElastiCache for Valkey A |
| AI Stream·Lock | ElastiCache for Valkey B |

Cache Eviction과 메모리 압박이 Queue·Lock까지 전파되지 않도록 장애 범위를 분리한다. 이는 AWS 필수 규칙이 아니라 Need U의 격리 판단이며 비용·부하 테스트로 검증한다.

두 Cluster는 Multi-AZ와 Automatic Failover를 적용한다. AWS는 Valkey·Redis OSS 고가용성 구성에 Multi-AZ를 권장하며 Primary 장애 시 다른 AZ의 Replica를 승격한다. 비동기 복제이므로 Failover 때 소량의 데이터가 유실될 가능성은 남는다. [ElastiCache Multi-AZ와 Automatic Failover](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/AutoFailover.html)

### 처리와 복구

1. API가 Lock 획득과 `XADD`를 같은 Redis의 Lua Script로 원자 처리한다.
2. Worker가 Consumer Group으로 작업을 가져온다.
3. Vertex AI 결과를 RDS에 저장한 후 `XACK`한다.
4. Worker가 중단되면 Pending 작업을 다른 Worker가 `XAUTOCLAIM`한다.
5. `messageId`를 멱등성 Key로 사용해 중복 저장을 방지한다.
6. 반복 실패 작업은 실패 Stream으로 이동하고 Alert한다.
7. Redis 유실 시 RDS의 미응답 메시지를 찾아 재등록한다.

Redis Streams Consumer Group은 Pending Entries List를 제공하며 `XAUTOCLAIM`으로 일정 시간 처리되지 않은 Pending 메시지의 소유권을 이전할 수 있다. [Redis XAUTOCLAIM](https://redis.io/docs/latest/commands/xautoclaim/)

Redis Lua는 Redis 내부 연산만 원자화하며 MySQL 저장까지 하나의 트랜잭션으로 만들지 못한다. 따라서 전달은 At-least-once로 보고 멱등성을 적용한다.

### Backpressure

- Lag 증가 시 KEDA가 Worker를 확장한다.
- Worker 최대 Replica와 Vertex AI 전역 동시 요청 수를 제한한다.
- Queue 길이와 가장 오래된 작업 대기시간을 과부하 기준으로 사용한다.
- 한도를 넘으면 신규 AI 요청을 제한하고 지연 또는 재시도를 안내한다.

구체적인 Queue 한도, 회수시간, 재시도 횟수와 Lock TTL은 AI 응답 SLO·Vertex AI Quota·부하 테스트로 정한다.

---

## 11. Database와 Batch

### Database

영구 데이터는 EKS 밖의 RDS Multi-AZ에 저장한다. RDS는 Primary 장애 시 다른 AZ의 Standby로 자동 Failover하며 일반적인 Failover 시간은 60~120초지만 DB 상태에 따라 길어질 수 있다. [Amazon RDS Multi-AZ Failover](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.Failover.html)

Need U는 MySQL 복제·Backup·Failover를 Kubernetes에서 직접 운영할 별도 요구나 인력이 없으므로 RDS를 유지한다. Spring Connection 재수립과 JVM DNS Cache까지 포함해 Failover 시험을 수행한다.

### Batch

상품 Polling은 API Pod 내부 Scheduler가 아니라 CronJob으로 분리한다.

- 같은 Spring Image에 Batch 전용 실행 옵션을 적용한다.
- `concurrencyPolicy: Forbid`로 동일 CronJob의 동시 실행을 막는다.
- Job은 중복 생성 가능성을 고려해 멱등하게 구현한다.
- 제한된 횟수만 재시도하고 최종 실패 시 Alert한다.

Kubernetes는 CronJob이 일부 상황에서 중복되거나 누락될 수 있으므로 Job을 멱등하게 작성하도록 명시한다. [Kubernetes CronJob](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/)

---

## 12. GitOps와 Terraform

| 도구 | 관리 대상 |
|---|---|
| Terraform | VPC, EKS, Node Group, RDS, Redis, ECR, IAM, CloudFront·WAF, GCP 기반 인프라 |
| Helm | Deployment, Service, Ingress, HPA, KEDA, CronJob Template |
| Argo CD | Git의 Helm 설정을 EKS에 동기화 |
| GitHub Actions | Test, Image Build, ECR Push, Terraform 검증 |

```text
Application Repository
  → GitHub Actions Test·Build
  → Commit SHA Tag로 ECR Push
  → GitOps Repository Values 변경 PR
  → 승인·Merge
  → Argo CD Sync
  → EKS Rolling Update
```

- CI가 Production Cluster에 직접 `kubectl apply`하지 않는다.
- Production은 Values 변경 PR 승인 후 배포한다.
- Rollback은 Git Revert로 이전 Image Tag를 복원한다.
- Terraform은 Cloud Infrastructure와 Argo CD Bootstrap까지만 관리한다.
- Application Kubernetes Resource는 Argo CD만 관리한다.

Argo CD Auto Sync를 사용하면 CI가 Argo CD API나 Cluster API에 직접 접근하지 않고 Git 변경만 수행할 수 있다. [Argo CD Automated Sync](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/)

Helm은 Template과 Values를 분리해 팀별 설정을 같은 Resource 구조로 렌더링할 수 있다. [Helm Chart Template Guide](https://helm.sh/docs/chart_template_guide/)

---

## 13. ConfigMap·Secret·IAM

- 비밀이 아닌 환경별 설정은 ConfigMap으로 관리한다.
- Password, Token, API Key는 Secrets Manager에 저장한다.
- Secret 원문은 Git, Helm Values, Terraform 코드·State에 저장하지 않는다.
- Secrets Store CSI Driver와 ASCP로 필요한 Pod에만 Secret을 Mount한다.
- Deployment와 CronJob마다 ServiceAccount와 IAM Role을 분리하고 EKS Pod Identity를 적용한다.

AWS는 Secrets Manager 값을 EKS Pod에 Mount하고 Pod Identity/IAM Policy로 조회 범위를 제한하는 구성을 지원한다. [EKS — Secrets Manager 연동](https://docs.aws.amazon.com/en_en/eks/latest/userguide/manage-secrets.html)

EKS Pod Identity는 IAM Role을 Namespace의 ServiceAccount와 연결해 해당 ServiceAccount를 사용하는 Pod에 임시 자격 증명을 제공한다. [EKS Pod Identity](https://docs.aws.amazon.com/eks/latest/userguide/pod-identities.html)

---

## 14. Monitoring

EKS 내부에는 수집기만 배치하고 장기 저장소와 Dashboard는 Cluster 밖의 관리형 서비스로 분리한다.

| 영역 | 구성 |
|---|---|
| Metrics 수집 | ADOT Collector 또는 Prometheus Agent |
| Metrics 저장 | Amazon Managed Service for Prometheus |
| Dashboard | Amazon Managed Grafana |
| Logs | CloudWatch Logs |
| Traces | AWS X-Ray 또는 ADOT |
| Alert | Alertmanager·CloudWatch Alarm → SNS·Slack |

AMP는 Multi-AZ로 설계되고 수집 데이터를 동일 Region의 3개 AZ에 복제한다. [Amazon Managed Service for Prometheus](https://docs.aws.amazon.com/prometheus/latest/userguide/what-is-Amazon-Managed-Service-Prometheus.html)

EKS 내부에서 Prometheus와 Grafana를 모두 직접 운영하면 Cluster 장애 때 관측 화면도 함께 영향을 받을 수 있으므로 저장소와 Dashboard를 외부화한다.

필수 지표는 요청 성공률·p95, Pod Restart·Readiness, Node 자원·Pending Pod, HikariCP Pending, Redis Lag·Pending 시간, Worker 실패·재시도, Vertex AI 오류율·지연시간·Replica 수다.

---

## 15. 배포 안정성과 장애 대응

### Probe

- Startup: 느린 Spring Boot 초기 구동 보호
- Readiness: 트래픽 수신 가능 여부
- Liveness: 재시작해야만 복구되는 Process 상태

외부 RDS·Redis·Vertex AI 장애를 Liveness 실패로 직접 연결하지 않는다. Kubernetes는 Liveness를 복구 불가능한 상태에 신중하게 사용하도록 경고하며, Readiness 실패 Pod에는 Service Traffic을 보내지 않는다. [Kubernetes Probes](https://kubernetes.io/docs/concepts/workloads/pods/probes/)

### PDB

PDB는 Node Drain과 같은 자발적 중단을 제한하지만 Node·AZ 장애 같은 비자발적 중단을 막지 못한다. [Kubernetes Disruptions](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/)

Production Drain·Upgrade 시험에서 Frontend나 Backend Pod가 동시에 축출되면 `maxUnavailable: 1`을 적용한다. Worker는 PDB보다 Graceful Shutdown, Pending 회수와 멱등성 검증을 우선한다.

---

## 16. 최종 결정 요약

| 항목 | 결정 |
|---|---|
| 운영 플랫폼 | Amazon EKS |
| Worker Node | EC2 Managed Node Group |
| Production AZ | 3 AZ, AZ당 Peak의 50% 용량 목표 |
| Namespace | `frontend`, `backend`, 플랫폼 구성요소별 Namespace |
| Node Group | `system-ng`, `application-ng` |
| 외부 진입점 | CloudFront·WAF → ALB |
| Kubernetes Routing | Ingress, ALB IP Target |
| Replica Scaling | FE·BE HPA, Worker KEDA |
| Node Scaling | Cluster Autoscaler, 필요 시 Karpenter 재검토 |
| AI | Vertex AI vLLM Custom Container |
| Queue | Redis Streams, Consumer Group, At-least-once·멱등성 |
| Redis | Cache·Pub/Sub와 Stream·Lock Cluster 분리, Multi-AZ |
| Database | RDS Multi-AZ |
| Batch | Kubernetes CronJob |
| GitOps | GitHub Actions + ECR + Helm + Argo CD |
| Infrastructure as Code | Terraform |
| Secret·IAM | Secrets Manager + CSI/ASCP + EKS Pod Identity |
| Monitoring | EKS 내부 수집기 + 외부 AMP·Managed Grafana·CloudWatch |

---

## 17. 구현 전 검증 항목

1. Pod당 지속 가능한 RPS와 AZ 장애 후 잔여 처리량
2. HPA 최소·최대 Replica와 CPU 목표값
3. Worker 동시 처리 수, 최대 Replica, Queue 최대 대기시간
4. Vertex AI GPU·Quota·Cold Start·AWS↔GCP 지연시간
5. Redis Failover 시 작업 유실과 RDS Reconciliation 시간
6. ALB Target 전환, RDS·Redis Failover를 포함한 End-to-End SLO
7. CloudFront Cache Policy와 ALB 직접 접근 제한
8. Node Drain·Rolling Update 결과와 PDB 필요성