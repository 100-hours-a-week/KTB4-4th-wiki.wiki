## 1. 현재 구조와 변경 목적

현재는 GPU 전문 클라우드인 RunPod에서 AI 모델을 실행한다.

```text
AWS Backend → RunPod A40 GPU → vLLM → AI 모델
```

V3는 국민 서비스 규모를 가정하므로 다음 요구가 생긴다.

- 단일 GPU 장애가 전체 AI 기능 장애로 이어지지 않아야 함
- 약 8분이 걸리는 모델 기동시간을 고려해 복수 인스턴스를 미리 준비해야 함
- AI 트래픽에 맞춰 GPU 용량을 계획하고 확장해야 함
- 모델, 이미지, 권한, 배포, 롤백과 모니터링을 표준화해야 함

이에 따라 단순 GPU 대여 중심의 RunPod에서 종합 클라우드의 관리형 AI 플랫폼으로 전환한다.

## 2. GPU 전문 클라우드와 종합 클라우드 비교

| 구분 | GPU 전문 클라우드 | 종합 클라우드 |
|---|---|---|
| 대표 서비스 | RunPod, CoreWeave, Lambda | AWS, GCP, Azure |
| 주요 목적 | GPU 서버 제공 | GPU와 네트워크·IAM·저장소·모니터링 통합 제공 |
| 장점 | 비교적 간단하고 저렴함 | 운영 표준화와 관리형 서비스 이용 가능 |
| 단점 | 서비스별 운영·보안·장애 대응 기능 차이 | 비용과 설정 복잡도가 증가할 수 있음 |

V3에서는 GPU 가격만이 아니라 가용성, 권한, 배포, 모니터링과 기술 지원까지 필요하므로 종합 클라우드를 선택한다.

## 3. AWS·Azure·GCP 비교

| 후보 | 장점 | 단점 및 판단 |
|---|---|---|
| AWS | 기존 EKS·RDS와 가까워 지연과 운영 복잡도가 가장 낮음 | GPU 공급 경로가 AWS 하나로 집중되므로 멀티 클라우드 분리 효과가 없음 |
| Azure | Azure Machine Learning으로 관리형 GPU 추론 가능 | 현재 vLLM 워크로드를 옮길 때 GCP보다 우선 선택할 가격·기능상의 이점이 확인되지 않음 |
| GCP | 별도 GPU 공급 경로 확보, Vertex AI의 공식 vLLM Custom Container 배포 경로 활용 가능 | AWS–GCP 간 지연·전송 비용과 IAM 이중 관리 발생 |

운영 단순성만 보면 AWS GPU가 가장 유리하다. 그러나 V3에서는 일반 서비스와 AI 플랫폼을 분리하고 RunPod 또는 AWS 한 곳에 GPU 공급을 의존하지 않는 것을 설계 목표로 둔다.

Azure와 GCP의 GPU 가격은 리전, GPU 종류, 상시 사용시간, 예약·약정 할인과 기업 계약에 따라 달라진다. 공식 가격 정보만으로 Azure가 항상 더 비싸다고 단정할 수 없으므로 가격은 제외 사유로 사용하지 않는다. 동일 GPU와 운영 조건의 견적을 산출한 뒤 비용을 검증한다.

따라서 다음과 같이 역할을 분리한다.

```text
AWS: EKS, RDS, Redis 및 일반 사용자 서비스
GCP: GPU 기반 AI 추론 플랫폼
```

GCP 선택은 필요한 Region의 GPU Quota와 예약 용량을 확보할 수 있다는 설계 가정이 전제된다.

## 4. GCP 내부에서 AI를 실행하는 방법

GCP는 클라우드 플랫폼이고, Compute Engine·GKE·Vertex AI는 GCP 안에서 사용할 수 있는 개별 서비스다. GCP를 선택한 뒤에는 AI 모델을 어떤 서비스에서 운영할지 다시 결정해야 한다.

```text
GCP
├─ Compute Engine GPU: GPU 가상 서버를 직접 운영
├─ GKE GPU: Kubernetes에서 GPU Pod를 직접 운영
└─ Vertex AI: 관리형 AI Endpoint로 모델 서빙
```

이 세 가지 외에도 GCP에는 다양한 서비스가 있지만, 현재 vLLM 기반 실시간 추론과 직접 관련된 주요 후보는 위 세 가지다.

| 비교 항목 | Compute Engine GPU | GKE GPU | Vertex AI |
|---|---|---|---|
| 성격 | GPU 가상 서버 | GPU Node를 사용하는 Kubernetes | 관리형 AI 모델 서빙 플랫폼 |
| vLLM 실행 | VM에 직접 설치 | Pod | Custom Container |
| GPU 운영 | 팀이 직접 관리 | 팀이 Node와 Pod 관리 | Google 관리 영역이 큼 |
| 확장·장애 복구 | 직접 구성 | Kubernetes로 구성 | 관리형 기능 활용 |
| 실행 환경 제어 | 높음 | 가장 높음 | 상대적으로 제한적 |
| 적합한 경우 | RunPod와 비슷한 VM 운영 | 복잡한 GPU Scheduling과 자체 AI 플랫폼 | 일반적인 실시간 모델 서빙 |

### Compute Engine을 선택하지 않은 이유

Compute Engine은 현재 RunPod처럼 GPU 서버에 vLLM을 직접 설치하는 방식이다. 서버 장애 복구, 확장과 배포를 직접 구성해야 하므로 관리형 AI 운영 체계로 전환하려는 목적에 맞지 않는다.

### GKE를 선택하지 않은 이유

GKE는 GPU Pod의 배치와 실행 환경을 세밀하게 제어할 수 있다. 그러나 Need U에는 복잡한 GPU Scheduling이나 Custom Controller 요구가 없고, AWS에서 이미 EKS를 운영하므로 GKE를 추가하면 Kubernetes 클러스터 두 개를 관리해야 한다.

### Vertex AI를 선택한 이유

Vertex AI는 vLLM을 Custom Container로 실행하면서 별도 Kubernetes 클러스터를 직접 운영하지 않아도 된다. 따라서 현재 vLLM 방식을 유지하면서 모델 Endpoint, 배포와 확장 운영을 관리형 서비스로 전환하려는 요구에 가장 적합하다.

따라서 GCP 내부 실행 환경으로 **Vertex AI를 선택**한다.

## 5. 최종 구조

```text
사용자
  ↓
AWS EKS Backend
  │ 실시간 AI 요청
  ▼
GCP Vertex AI Endpoint
  └─ GPU
     └─ vLLM
        └─ AI 모델
```

- AWS EKS: 사용자 요청과 일반 애플리케이션 처리
- AWS RDS: 사용자와 서비스 데이터의 최종 저장소
- GCP Artifact Registry: vLLM 컨테이너 이미지 저장
- GCP Cloud Storage: 검증된 모델 파일 저장
- Vertex AI: GPU 인스턴스와 실시간 추론 Endpoint 운영
- vLLM: 모델을 GPU에 적재하고 추론 요청 처리

AI 대화와 추천은 실시간 기능이므로 Queue 기반 비동기 처리로 변경하지 않는다. 모델 기동에 약 8분이 걸리므로 Scale-to-zero를 사용하지 않고, 실측한 Peak 요청량에 따라 복수의 추론 인스턴스를 항상 준비한다.

## 6. 최종 결정

> Need U V3는 국민 서비스 규모의 AI 요청을 안정적으로 처리하기 위해 GPU 전문 클라우드인 RunPod에서 종합 클라우드의 관리형 AI 플랫폼으로 전환한다. 기존 AWS를 그대로 사용하는 것이 운영상 가장 단순하지만, GPU 공급 경로와 AI 운영 환경을 일반 서비스에서 분리하기 위해 GCP를 선택한다. GCP에서는 별도의 Kubernetes 운영이 필요한 GKE보다 관리형 모델 서빙에 적합한 Vertex AI를 사용하고, Vertex AI의 GPU 인스턴스에서 기존 vLLM 모델을 실행한다.

## 7. 선택 조건

다음 조건을 충족하지 못하면 GCP 대신 AWS GPU 사용을 다시 검토한다.

- 필요한 GCP GPU Quota와 용량을 확보할 수 있음
- AWS–GCP 간 추가 지연이 실시간 응답 목표를 충족함
- 상시 GPU 인스턴스 비용을 감당할 수 있음
- RunPod보다 배포·복구·모니터링 운영이 개선됨

## 참고 자료

- [Vertex AI에서 Custom vLLM Container 배포](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/open-models/deploy-custom-vllm)
- [GCP GPU 종류 및 가격](https://cloud.google.com/products/compute/gpus-pricing)
- [Azure Machine Learning 관리형 온라인 Endpoint](https://learn.microsoft.com/azure/machine-learning/concept-endpoints-online)
- [Azure Machine Learning 가격](https://azure.microsoft.com/pricing/details/machine-learning)

