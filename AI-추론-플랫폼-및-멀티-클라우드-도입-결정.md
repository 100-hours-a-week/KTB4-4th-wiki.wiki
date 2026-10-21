## 1. 현재 V2 AI 운영 구조

V2에서는 AWS에서 일반 애플리케이션과 데이터를 운영하고, AI 모델은 RunPod의 GPU 서버에서 실행한다.

```text
AWS Backend
     │ 실시간 AI 요청
     ▼
RunPod
├─ A40 GPU
├─ vLLM
├─ RunPod Volume
└─ Hugging Face 모델
```

AI 모델은 최초 실행 시 Hugging Face에서 내려받아 RunPod Volume에 저장한다. 이후 서버를 실행할 때 Volume에 저장된 모델을 vLLM이 GPU 메모리에 적재하며, 서비스 준비까지 약 8분이 소요된다.

AI 대화와 상품 추천은 모두 사용자가 결과를 기다리는 실시간 처리 방식이다.

## 2. V3에서 발생하는 문제

V3는 국민 서비스 규모로 성장했다고 가정한다. 이에 따라 AI 대화와 추천 요청도 함께 증가하며 다음 문제가 발생한다.

- 단일 GPU 장애가 전체 AI 기능 장애로 이어질 수 있음
- 약 8분의 모델 기동시간 때문에 장애 후 즉시 복구하기 어려움
- Peak 시간에 여러 GPU로 확장할 필요가 있음
- RunPod의 GPU 확보 및 회수 가능성에 의존함
- 모델 버전, 배포, 롤백과 모니터링을 표준화할 필요가 있음
- 일반 애플리케이션과 GPU 워크로드의 확장 방식이 서로 다름

따라서 V3에서는 일반 애플리케이션과 AI 추론 플랫폼을 분리한다.

## 3. AWS GPU와 GCP GPU 비교

AWS에도 SageMaker와 EKS GPU Node가 있으므로 AI를 반드시 GCP에서 운영해야 하는 것은 아니다.

| 비교 항목 | AWS GPU | GCP GPU |
|---|---|---|
| AWS EKS와의 통신 지연 | 낮음 | 클라우드 간 지연 발생 |
| 데이터 전송 비용 | 상대적으로 유리 | 추가 비용 발생 가능 |
| IAM·네트워크 관리 | 기존 AWS 체계 사용 | GCP 체계 추가 필요 |
| 운영 복잡도 | 상대적으로 낮음 | 멀티 클라우드 운영 필요 |
| GPU 공급 경로 | AWS에 집중 | 별도 공급 경로 확보 |
| 관리형 AI 플랫폼 | SageMaker | Vertex AI |
| 일반 서비스와 AI 플랫폼 분리 | AWS 내부에서 논리적 분리 | 클라우드 수준에서 분리 |

운영 단순성만 보면 AWS GPU가 유리하다. 하지만 국민 서비스 규모에서는 특정 클라우드의 GPU Quota와 공급 상황에만 의존하지 않고, AI 추론 플랫폼을 일반 서비스와 독립적으로 운영할 필요가 있다고 가정한다.

따라서 핵심 애플리케이션은 AWS에 유지하고, GPU 중심의 AI 추론 워크로드는 GCP에서 운영한다.

이는 GCP가 AWS보다 항상 우수하기 때문이 아니라 다음 목적을 위한 선택이다.

- RunPod 단일 공급자 의존 완화
- 별도의 GPU 공급 및 용량 확보 경로 마련
- AI 모델 운영 체계 표준화
- 일반 서비스와 AI 추론의 확장·장애 범위 분리
- AI 트래픽 증가에 대한 독립적인 확장 기반 확보

단, GCP에서도 GPU가 항상 제공되는 것은 아니므로 필요한 Region의 GPU Quota와 예약 용량을 사전에 확보해야 한다.

## 4. GCP 내부 실행 환경 비교

GCP를 선택한 뒤에는 Vertex AI와 GKE GPU 환경을 비교한다.

### Vertex AI

Vertex AI는 모델 서빙에 특화된 관리형 플랫폼이다.

```text
AWS EKS Backend
       ↓
Vertex AI Endpoint
       ↓
vLLM Custom Container
       ↓
GPU
```

Google이 추론 Endpoint와 실행 인프라의 운영 일부를 담당하므로 별도의 Kubernetes 클러스터를 직접 운영하지 않아도 된다.

### GKE GPU

GKE에서는 GPU Node Pool을 만들고 vLLM을 Pod로 직접 실행한다.

```text
AWS EKS Backend
       ↓
GCP Load Balancer
       ↓
GKE Service
       ↓
vLLM Pod
       ↓
GPU Node Pool
```

실행 환경을 세밀하게 제어할 수 있지만 GPU Node, Pod Scheduling, Auto Scaling, Load Balancer와 GKE 클러스터를 직접 운영해야 한다.

| 비교 항목 | Vertex AI | GKE GPU |
|---|---|---|
| 주목적 | 관리형 AI 모델 서빙 | Kubernetes 기반 AI 플랫폼 구축 |
| vLLM 실행 | Custom Container | Kubernetes Pod |
| GPU Node 운영 | Google 관리 영역이 큼 | 직접 관리 |
| 실행 환경 제어 | 상대적으로 제한적 | 높음 |
| Kubernetes 운영 | 추가 클러스터 불필요 | GKE 운영 필요 |
| 운영 난이도 | 상대적으로 낮음 | 높음 |
| 적합한 상황 | 일반적인 실시간 모델 서빙 | 복잡한 GPU Scheduling 및 커스텀 플랫폼 |

## 5. 최종 선택: Vertex AI

Need U는 GCP의 AI 추론 실행 환경으로 Vertex AI를 선택한다.

현재 AI 워크로드는 vLLM 기반의 실시간 추론이 핵심이며 다음과 같은 요구사항은 아직 없다.

- 여러 GPU 종류를 조합하는 복잡한 Scheduling
- Custom Kubernetes Controller
- 복잡한 Sidecar 구성
- Kubernetes 수준의 세밀한 네트워크 제어
- 다수의 AI 모델 Pod를 직접 배치하는 자체 AI 플랫폼

또한 주 애플리케이션 플랫폼으로 이미 AWS EKS를 운영하므로 GKE까지 도입하면 두 Kubernetes 클러스터를 관리해야 한다.

따라서 현재는 추가 Kubernetes 운영 부담이 적고 모델 서빙에 집중할 수 있는 Vertex AI를 선택한다. 향후 복잡한 GPU 배치와 실행 환경 제어가 필요해지는 경우 GKE GPU 환경을 재검토한다.

## 6. V3 목표 구조

```text
사용자
  ↓
AWS
├─ EKS
│  ├─ Spring Backend Pod
│  ├─ WebSocket Pod
│  └─ 일반 Application Pod
├─ RDS Multi-AZ
└─ 관리형 Redis
       │
       │ 실시간 AI 추론 요청
       ▼
GCP
├─ Artifact Registry
│  └─ vLLM Container Image
├─ Cloud Storage
│  └─ 검증된 AI 모델
└─ Vertex AI Endpoint
   ├─ vLLM
   ├─ GPU Instance 1
   └─ GPU Instance 2 이상
```

각 구성요소의 역할은 다음과 같다.

- AWS EKS: 사용자 요청과 일반 애플리케이션 처리
- RDS: 사용자·대화·추천 결과의 최종 데이터 저장
- Artifact Registry: 검증된 vLLM 컨테이너 이미지 관리
- Cloud Storage: Hugging Face에서 가져온 검증된 모델 파일 관리
- Vertex AI: 실시간 AI 추론 Endpoint 제공
- vLLM: AI 모델을 GPU에 적재하고 추론 요청 처리

개인정보와 영구 데이터의 원본은 AWS RDS에 유지한다. GCP에는 AI 추론에 필요한 최소 정보만 전달한다.

## 7. 실시간 추론과 확장 방식

AI 대화와 추천은 모두 실시간 응답이 필요하므로 Queue와 Worker를 거치는 비동기 방식으로 변경하지 않는다.

```text
사용자
  ↓
AWS EKS Backend
  ↓ 동기식 요청
Vertex AI
  ↓ 추론 결과
AWS EKS Backend
  ↓
사용자
```

모델 기동에 약 8분이 걸리므로 요청이 발생한 후 GPU를 생성하는 Scale-to-zero 방식은 적합하지 않다.

운영 환경에서는 복수의 AI 인스턴스를 항상 준비된 상태로 유지한다.

```text
평상시
→ 최소 2개 이상의 추론 인스턴스 유지

예측 가능한 트래픽 증가
→ 트래픽 발생 전에 사전 확장

예상하지 못한 트래픽 증가
→ 준비된 여유 용량으로 우선 처리
→ 추가 인스턴스 준비
```

정확한 최소 인스턴스 수와 GPU 종류는 다음 측정값을 기준으로 결정한다.

- 모델의 실제 VRAM 사용량
- 첫 토큰 응답시간
- 전체 추론 응답시간
- GPU 한 대당 동시 요청 처리량
- Peak AI 요청량
- GPU 사용률
- 모델 기동시간
- 인스턴스 장애 후 복구시간

## 8. 서비스 도입 효과

### AI 기능의 독립적인 확장

일반 백엔드는 CPU와 메모리를 기준으로 확장하고, AI 플랫폼은 GPU 사용량과 동시 추론 요청을 기준으로 독립적으로 확장할 수 있다.

### 단일 GPU 장애 완화

복수의 준비된 AI 인스턴스를 운영하면 한 GPU 또는 추론 인스턴스의 장애가 전체 AI 기능 장애로 바로 이어지는 것을 줄일 수 있다.

### 모델 운영 표준화

모델 파일, 컨테이너 이미지, 배포 버전과 롤백 절차를 GCP 서비스로 표준화할 수 있다.

### 장애 범위 분리

AI 추론 장애가 발생해도 로그인, 친구 목록, 캘린더와 같은 일반 기능은 AWS에서 계속 제공할 수 있다.

### GPU 공급 경로 확보

RunPod에만 의존하지 않고 GCP의 GPU Quota와 예약 용량을 이용해 계획된 AI 추론 자원을 확보한다.

## 9. 도입으로 증가하는 비용과 복잡성

GCP 도입은 다음 부담을 새롭게 발생시킨다.

- AWS와 GCP 사이의 네트워크 지연
- 클라우드 간 데이터 전송 비용
- AWS IAM과 GCP IAM의 이중 관리
- Terraform Provider와 배포 설정 분리
- AWS와 GCP 모니터링 통합
- GCP 장애가 AI 대화와 추천에 미치는 영향
- 상시 준비된 GPU 인스턴스 비용
- 개인정보의 클라우드 간 이동에 대한 보안 검토

따라서 GCP 도입으로 전체 시스템이 자동으로 더 높은 가용성을 가지는 것은 아니다.

```text
AWS 장애
→ 전체 사용자 서비스 영향

GCP 장애
→ AI 대화·추천 기능 영향
→ 일반 서비스는 계속 제공
```

이번 멀티 클라우드는 전체 서비스를 두 클라우드에 이중화하는 Active-Active 구성이 아니라 AI 워크로드를 전문 플랫폼으로 분리하는 선택적 멀티 클라우드 구성이다.

## 10. 최종 결정

Need U V3는 국민 서비스 규모에서 AI 대화와 추천 요청이 크게 증가하고, AI 기능이 대표 사용자 여정의 핵심 기능이 된다고 가정한다.

기존 RunPod 기반 AI 서빙은 GPU 자원 확보, 약 8분의 모델 기동시간, 단일 GPU 장애와 대규모 트래픽 확장 측면에서 한계가 있다고 판단한다.

이에 따라 다음과 같이 결정한다.

1. 핵심 애플리케이션과 데이터는 AWS EKS 및 RDS에 유지한다.
2. GPU 중심의 AI 추론 워크로드는 GCP로 분리한다.
3. GCP에서는 vLLM 서빙 방식을 유지한다.
4. 컨테이너 이미지는 Artifact Registry에서 관리한다.
5. 검증된 모델 파일은 Cloud Storage에서 관리한다.
6. AI 실행 환경은 GKE보다 운영 부담이 낮은 Vertex AI를 선택한다.
7. 모델 기동시간을 고려해 복수의 추론 인스턴스를 상시 준비한다.
8. 개인정보의 원본은 AWS에 유지하고 추론에 필요한 최소 정보만 GCP로 전달한다.
9. 향후 복잡한 GPU Scheduling과 자체 AI 플랫폼 요구가 생기면 GKE GPU 환경을 재검토한다.

이 설계에서 GCP를 선택한 핵심 이유는 국민 서비스 규모의 AI 추론을 일반 애플리케이션과 독립적으로 확장하고 GPU 공급 경로 및 AI 운영 체계를 전문화하기 위해서다.