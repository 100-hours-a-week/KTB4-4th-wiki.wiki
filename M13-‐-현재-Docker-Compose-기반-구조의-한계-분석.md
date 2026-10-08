# V1 Docker Compose 기반 구조 한계 분석

## 1. V1 구조

V1은 하나의 EC2에서 Frontend, Backend, AI Server, Redis를 Docker Compose로 실행하고, MySQL과 PostgreSQL은 동일 EC2 호스트에 직접 설치하여 운영한다.

```text
                    Internet
                       │
                       ▼
                    Nginx
                  (Host :443)
                       │
          ┌────────────┴────────────┐
          │                         │
          ▼                         ▼
    Frontend Container       Backend Container
       Next.js :3000        Spring Boot :8080
                                  │
                     ┌────────────┼─────────────┐
                     │            │             │
                     ▼            ▼             ▼
                AI Container    Redis         MySQL
               FastAPI :8000  Container       Host
                     │
                     ▼
                 PostgreSQL
                    Host
```

### 1.1 V1 구성요소

| 구성요소 | V1 구성 |
|---|---|
| Compute | EC2 t3.medium |
| Reverse Proxy | Nginx |
| Frontend | Next.js, Docker Container |
| Backend | Spring Boot, Docker Container |
| AI Server | FastAPI, Docker Container |
| Cache | Redis, Docker Container |
| 서비스 DB | MySQL, EC2 Host |
| AI DB | PostgreSQL + pgvector, EC2 Host |
| 배포 | GitHub Actions + ECR + SSM + Docker Compose |
| 모니터링 | CloudWatch, CloudWatch Agent |

이 구조는 초기 서비스에서 **구성이 단순하고 운영 비용이 낮으며 하나의 서버만 관리하면 된다는 장점**이 있다.

하지만 V1 운영 및 부하 테스트 과정에서 서비스 규모 확대와 안정적인 운영을 위해 해결해야 할 구조적 한계가 확인되었다.

---

## 2. 단일 EC2의 장애가 전체 서비스 장애로 이어짐

### 2.1 단일 장애 지점(SPOF)

가장 큰 문제는 **모든 주요 구성요소가 하나의 EC2에 집중되어 있다는 점**이다.

```text
EC2
├── Nginx
├── Frontend
├── Backend
├── AI
├── Redis
├── MySQL
└── PostgreSQL + pgvector
```

따라서 EC2 자체에 장애가 발생하면 특정 서비스만 영향을 받는 것이 아니라 **전체 서비스가 동시에 영향을 받는다.**

```text
EC2 장애
   ↓
Nginx 중단
FE 중단
BE 중단
AI 중단
Redis 중단
MySQL 접근 불가
PostgreSQL 접근 불가
   ↓
Need U 전체 서비스 장애
```

개별 컨테이너 장애가 반드시 전체 서비스 장애로 이어지는 것은 아니지만, EC2 인스턴스 장애를 격리할 수는 없다.

### 2.2 V2 개선 방향

- FE / BE / AI를 각각 독립적인 ECS Service로 분리
- Production 환경에서 서비스별 최소 2개 Task 운영
- ALB Health Check를 통해 정상 Task로 요청 전달
- RDS 및 ElastiCache를 애플리케이션 EC2에서 분리
- 다중 AZ 배치를 통해 단일 AZ 장애에 대한 대응 기반 확보

---

## 3. 서비스별 독립적인 확장이 어려움

Docker Compose에서는 FE / BE / AI를 별도의 컨테이너로 실행하지만, **실제 컴퓨팅 자원은 하나의 EC2를 공유한다.**

예를 들어 Backend에만 부하가 증가해도 다음과 같은 상황이 발생할 수 있다.

```text
Backend 부하 증가
      ↓
EC2 CPU 사용량 증가
      ↓
같은 EC2의
FE / AI / Redis / DB까지 영향
```

### 3.1 V1 부하 테스트 결과

500 RPS를 목표로 수행한 초기 부하 테스트 결과는 다음과 같다.

| 지표 | 측정 결과 |
|---|---|
| 목표 RPS | 500 |
| 실제 RPS | 약 198.82 |
| EC2 CPU | 약 99% |
| Memory | 최대 약 64% |
| HikariCP Active | 최대 10 |
| HikariCP Pending | 최대 186 |
| p95 | 약 3.92초 |
| p99 | 약 5.17초 |

테스트 과정에서 EC2 CPU가 포화 수준에 도달했고, Backend의 DB Connection 대기도 증가하였다.

이는 **단일 EC2에 애플리케이션과 DB가 집중된 구조에서 높은 부하가 발생하면 자원 경쟁이 심화될 수 있음**을 보여준다.

다만 CPU 포화가 DB Connection 대기의 유일한 원인이라고 단정할 수는 없다.

### 3.2 단계별 부하 테스트 결과

이후 100~300 RPS 구간에서 단계별 부하 테스트를 수행하였다.

| 목표 RPS | 실제 RPS | p95 | p99 | SLO |
|---|---|---|---|---|
| 100 | 99.94 | 22.21ms | 47.02ms | PASS |
| 200 | 199.97 | 70.23ms | 238.30ms | PASS |
| 250 | 249.72 | 279.81ms | 808.24ms | PASS |
| 300 | 279.64 | 1.96s | 2.87s | FAIL |

**Backend API 지연시간 SLO**

- p95 ≤ 300ms
- p99 ≤ 1,000ms

250 RPS까지 SLO를 충족했지만, 약 280 RPS 수준에서는 응답시간이 급격히 증가하며 SLO를 초과하였다.

따라서 **측정된 최대 SLO 충족 처리량은 약 250 RPS이며, 250~280 RPS 구간에서 급격한 성능 저하가 관측되었다.**

단, 250 RPS에서도 p95가 약 280ms로 SLO에 근접하므로 충분한 운영 여유가 확보되었다고 판단하기는 어렵다.

또한 250 RPS 테스트에서는 CPU 약 78%, HikariCP Pending 0으로 명확한 자원 포화가 확인되지 않아 추가 분석이 필요하다.

### 3.3 V2 개선 방향

V2에서는 FE / BE / AI를 각각 ECS Service로 구성한다.

```text
Frontend ECS Service
    └── Task N개

Backend ECS Service
    └── Task N개

AI ECS Service
    └── Task N개
```

서비스별 CPU / Memory를 독립적으로 설정하고, 필요한 서비스만 Task 수를 늘릴 수 있도록 구성한다.

---

## 4. 서비스별 리소스 격리가 부족함

현재 FE, BE, AI, Redis, DB가 동일 EC2의 CPU와 Memory를 공유한다.

특히 AI나 Backend처럼 상대적으로 많은 CPU를 사용하는 프로세스가 자원을 점유하면 다른 서비스의 처리 성능에도 영향을 줄 수 있다.

```text
              EC2 CPU / Memory
                     │
       ┌─────────────┼──────────────┐
       ▼             ▼              ▼
      FE            BE             AI
                     │
                  Redis / DB
```

결국 한 서비스의 부하가 **다른 서비스의 성능 저하로 전파되는 Noisy Neighbor 문제**가 발생할 수 있다.

Docker Compose에서도 CPU / Memory 제한을 설정할 수 있지만, 단일 EC2의 물리적 자원 한계를 제거할 수는 없다.

### 4.1 V2 개선 방향

- ECS Task 단위로 CPU / Memory 지정
- 서비스별 독립적인 Task 실행
- 서비스별 Auto Scaling 정책 적용
- RDS 및 ElastiCache를 별도 관리형 서비스로 분리

이를 통해 서비스 간 자원 경쟁을 완화하고 서비스별 확장 기반을 마련한다.

---

## 5. 배포 시 서비스 중단이 발생함

### 5.1 V1 배포 구조

V1 CD는 다음과 같은 방식으로 동작한다.

```text
GitHub Actions
      ↓
ECR Image Push
      ↓
SSM SendCommand
      ↓
EC2
      ↓
Docker Compose
      ↓
기존 Container 종료
      ↓
새 Container 실행
      ↓
Health Check
```

기존 컨테이너를 교체하는 동안 해당 서비스의 정상 인스턴스가 별도로 존재하지 않기 때문에 **배포 과정에서 일시적인 서비스 중단이 발생할 수 있다.**

### 5.2 예상 배포 중단 시간

| 서비스 | 예상 중단 시간 |
|---|---|
| Frontend | 약 40초 |
| Backend | 약 90초 |
| AI Server | 약 30초 |

위 값은 V1 배포 구조를 기반으로 추정한 시간이다.

특히 Backend를 교체하면 다음과 같은 상황이 발생할 수 있다.

```text
Nginx
  ↓
Backend
  X   ← 새 컨테이너 시작 중
```

해당 시간 동안 요청을 처리할 다른 Backend 인스턴스가 없다.

### 5.3 V2 개선 방향

V2에서는 ECS Service와 ALB를 활용한 Rolling Deployment를 적용한다.

```text
기존 Task v1 ────── 정상 요청 처리

              신규 Task v2 시작
                     ↓
                Health Check
                     ↓
                  Healthy
                     ↓

신규 Task v2 ────── 요청 처리
기존 Task v1 ────── Drain 후 종료
```

새로운 Task가 정상적으로 준비된 후 기존 Task를 종료하도록 구성하여 배포 중 서비스 중단을 최소화한다.

단, 무중단 배포를 위해서는 충분한 Task 수, Deployment Configuration, Health Check 및 Graceful Shutdown 설정이 함께 필요하다.

---

## 6. 컨테이너 장애 복구 기능이 제한적임

Docker Compose에도 `restart` 정책이나 `healthcheck`를 적용할 수 있기 때문에 장애 복구가 전혀 불가능한 것은 아니다.

하지만 ECS Service처럼 **Desired State 기반으로 Task 수를 유지하고 ALB Health Check와 연동하여 정상 Task로 트래픽을 전달하는 기능**은 기본적으로 제공되지 않는다.

### 6.1 V1의 한계

- 컨테이너 재시작 중 대체 인스턴스 부족
- 단일 EC2 장애 시 복구할 다른 실행 노드 부재
- 컨테이너 복구 및 배포 상태 관리가 운영 스크립트에 의존
- Health Check 결과에 따른 트래픽 전환 기능 부족

### 6.2 V2 개선 방향

```text
ECS Service
desired_count = 2
       ↓
현재 Task 1개 장애
       ↓
Desired State와 실제 상태 불일치
       ↓
새 Task 자동 생성
       ↓
ALB Health Check
       ↓
정상 Task만 Traffic 수신
```

ECS Service는 원하는 Task 수를 유지하도록 동작하고, ALB는 정상 Target에 요청을 전달한다.

---

## 7. DB까지 애플리케이션 서버와 장애 영역을 공유함

이 문제는 Docker Compose 자체의 한계라기보다 **V1 인프라 배치 구조의 한계**이다.

MySQL과 PostgreSQL은 컨테이너가 아닌 EC2 호스트에 설치되어 있지만, 애플리케이션과 동일한 자원을 공유한다.

```text
EC2
├── Application
│   ├── FE
│   ├── BE
│   └── AI
│
└── Database
    ├── MySQL
    └── PostgreSQL
```

### 7.1 문제점

- 애플리케이션과 DB가 CPU / Memory / Disk I/O 공유
- EC2 장애 시 애플리케이션과 DB 동시 접근 불가
- DB 백업, 패치, 장애 대응, 모니터링 직접 관리
- DB만 독립적으로 리소스를 확장하기 어려움

### 7.2 V2 개선 방향

```text
ECS Fargate
├── Frontend
├── Backend
└── AI
       │
       ▼
RDS
├── MySQL
└── PostgreSQL + pgvector

ElastiCache
└── Redis
```

V2에서는 애플리케이션과 데이터베이스를 별도 서비스로 분리한다.

이를 통해 컴퓨팅 자원 경쟁을 줄이고, 백업 및 DB 운영 관리 일부를 AWS 관리형 서비스에 위임할 수 있다.

단, RDS를 Single-AZ로 구성한다면 DB 자체의 고가용성은 별도로 고려해야 한다.

---

## 8. 서비스별 배포와 인프라 관리가 EC2 내부 상태에 의존함

V1에서는 배포와 운영을 위해 EC2 내부에 다음 요소가 필요하다.

```text
EC2
├── Docker
├── Docker Compose
├── deploy-frontend.sh
├── deploy-backend.sh
├── deploy-ai.sh
├── Nginx 설정
├── MySQL 설정
├── PostgreSQL 설정
└── CloudWatch Agent
```

따라서 실제 서버 상태와 GitHub에 정의된 코드 사이에 차이가 발생할 가능성이 있다.

예를 들어 누군가 EC2에서 직접 다음과 같이 변경할 수 있다.

```bash
sudo vi /etc/nginx/nginx.conf
docker compose up -d
sudo systemctl restart mysql
```

이러한 변경사항이 코드에 반영되지 않으면 서버 재구축이나 장애 복구 시 동일 환경을 재현하기 어려워진다.

### 8.1 V2 개선 방향

Terraform 기반 IaC를 도입하여 주요 인프라 리소스를 코드로 관리한다.

- Subnet 및 Route Table
- Security Group
- ALB 및 Target Group
- ECS Cluster / Service / Task Definition
- RDS 및 ElastiCache
- IAM Role 및 Policy
- Parameter Store
- CloudWatch Log Group 및 Alarm

**Terraform은 인프라 구성을 관리하고, GitHub Actions CD는 애플리케이션 이미지 버전과 배포를 관리하도록 역할을 분리한다.**

---

## 9. 서비스 증가에 따라 운영 복잡도가 증가함

V1 초기에는 FE / BE / AI 중심으로 서비스를 관리하였다.

하지만 이후 Redis, Batch, AI Catalog Sync, AI Catalog Import 등의 실행 단위가 증가하면 하나의 EC2에서 관리해야 할 요소도 늘어난다.

```text
상시 실행 서비스
├── Frontend
├── Backend
└── AI

일회성 작업
├── AI Catalog Sync
└── AI Catalog Import
```

Docker Compose에서도 일회성 작업을 실행할 수 있지만, 상시 서비스와 Batch가 동일 EC2 자원을 공유하면서 실행 관리와 자원 할당이 복잡해질 수 있다.

### 9.1 V2 개선 방향

| 실행 유형 | AWS 구성 |
|---|---|
| Frontend | ECS Service |
| Backend | ECS Service |
| AI Server | ECS Service |
| AI Catalog Sync | ECS RunTask |
| AI Catalog Import | ECS RunTask |

상시 실행 서비스는 ECS Service로 유지하고, Catalog 작업은 필요할 때 ECS Task를 실행하도록 구성한다.

이를 통해 서비스와 Batch의 실행 생명주기를 분리한다.

---

## 10. Auto Scaling이 어려움

V1에서는 트래픽 증가에 대응하기 위해 기본적으로 EC2 인스턴스 사양을 높이는 Vertical Scaling에 의존하기 쉽다.

```text
Traffic 증가
      ↓
EC2 CPU 증가
      ↓
EC2 Instance Spec 증가
```

하지만 서비스별 부하는 서로 다를 수 있다.

```text
FE  → 낮음
BE  → 높음
AI  → 매우 높음
```

전체 EC2를 키우면 부하가 높지 않은 서비스까지 같은 인스턴스의 확장된 자원을 공유하게 된다.

### 10.1 V2 개선 방향

```text
Backend CPU 증가
       ↓
Backend ECS Auto Scaling
       ↓
Backend Task 증가

AI Task 유지
FE Task 유지
```

V2에서는 ECS Service Auto Scaling을 통해 CPU, Memory 등의 지표를 기준으로 서비스별 Task 수를 조절할 수 있도록 설계한다.

이를 통해 부하가 증가한 서비스만 선택적으로 확장할 수 있다.

---

## 11. V1 한계와 V2 개선 방향 비교

| V1 구조적 한계 | V2 개선 방향 | 기대 효과 |
|---|---|---|
| 단일 EC2 장애 지점 | ECS Fargate + ALB | 장애 격리 기반 확보 |
| 서비스별 확장 제약 | ECS Service 분리 | 독립적인 Scale-out |
| CPU / Memory 자원 공유 | Task별 리소스 설정 | 자원 경쟁 완화 |
| 배포 중 일시적 중단 | ECS Rolling Deployment | 배포 가용성 개선 |
| 단일 컨테이너 복구 의존 | ECS Desired State 관리 | 자동 Task 교체 |
| DB와 애플리케이션 자원 공유 | RDS 분리 | DB 자원 격리 |
| Redis 자체 운영 | ElastiCache | Cache 운영 부담 완화 |
| EC2 수동 설정 의존 | Terraform IaC | 인프라 재현성 확보 |
| Batch와 상시 서비스 혼재 | ECS Service / RunTask 분리 | 실행 생명주기 분리 |
| EC2 중심 확장 | ECS Auto Scaling | 서비스별 탄력적 확장 |

---

## 12. 결론

V1의 Docker Compose 기반 단일 EC2 구조는 초기 서비스 운영에 적합했지만, 서비스 규모 확대와 안정적인 운영을 위해 다음과 같은 개선이 필요하다.

1. **가용성:** 단일 EC2 장애가 전체 서비스에 영향을 주는 구조 개선
2. **확장성:** FE / BE / AI의 독립적인 확장 기반 확보
3. **자원 격리:** 애플리케이션과 DB의 CPU / Memory 경쟁 완화
4. **배포 안정성:** 컨테이너 교체 과정의 서비스 중단 최소화
5. **운영 자동화:** 수동 서버 설정을 Terraform 기반 IaC로 전환
6. **실행 구조 분리:** 상시 실행 서비스와 일회성 Batch 작업 분리

특히 V1 부하 테스트에서는 **약 250 RPS까지 지연시간 SLO를 충족했으나, 약 280 RPS에서는 p95가 1.96초까지 증가**하는 성능 저하 구간이 확인되었다.

다만 이 결과만으로 Docker Compose 자체가 성능 저하의 직접적인 원인이라고 단정할 수는 없다.

따라서 V2 전환의 목적은 단순히 Docker Compose를 ECS로 교체하는 것이 아니라, **단일 EC2에 집중된 컴퓨팅 자원과 장애 영역을 분리하고, 서비스별 배포·확장·운영을 독립적으로 관리할 수 있는 구조를 마련하는 것**이다.