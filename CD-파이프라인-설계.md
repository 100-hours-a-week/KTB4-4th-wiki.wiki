## 상황과 필요성

Need U는 CI를 통해 Frontend와 Backend 코드가 정상적으로 Build되고, Backend Unit Test와 Docker Image Build까지 검증할 수 있다.

하지만 CI가 성공했다고 해서 해당 버전이 실제 운영 환경에 자동으로 반영되는 것은 아니다.

CI 이후에는 다음 과정이 필요하다.

```text
배포할 버전 선택
→ 운영 서버에 전달
→ 기존 버전 종료
→ 신규 버전 실행
→ 환경 설정 적용
→ Health Check
→ 실패 시 이전 버전 복구
```

이를 사람이 매번 EC2에 직접 접속하여 수행하면 배포 담당자마다 절차가 달라질 수 있고, 잘못된 버전 배포, 환경 설정 누락, Rollback 지연 등의 문제가 발생할 수 있다.

따라서 Need U V1에서는 **CI에서 검증된 Artifact를 동일한 절차로 운영 환경에 반영하고, 배포 실패 시 이전 버전으로 복구할 수 있도록 CD Pipeline을 구성한다.**

---

# 1. CD 적용 범위 및 방식

| 구분 | Continuous Delivery | Continuous Deployment |
| --- | --- | --- |
| 테스트·빌드 | 자동 | 자동 |
| Artifact 생성 | 자동 | 자동 |
| 운영 배포 | 사람의 실행 후 진행 | 자동 |
| 핵심 가치 | 안정성, 통제 | 속도, 자동화 |

## 선택: Continuous Delivery

Need U V1에서는 **Continuous Delivery** 방식을 사용한다.

```text
CI 성공
→ Artifact 생성
→ 배포 가능 상태
→ 배포 담당자가 실행
→ Production CD
```

main에 코드가 Merge되었다고 해서 운영 서버에 즉시 자동 배포하지 않는다.

### 선택 이유

- V1 예상 Peak Traffic은 약 `0.16 RPS`로 낮다.
- 배포 횟수는 주 2회 정도로 예상하며, 사용자 활동이 적은 새벽 시간대를 기본 배포 시간으로 한다.
- Need U는 Recreate 방식의 중단 배포를 사용하므로 `main Merge`와 실제 서비스 중단 시점을 분리할 필요가 있다.
- 배포 빈도가 높지 않기 때문에 완전 자동화보다 담당자가 배포 버전과 시간을 확인한 뒤 실행하는 방식이 적합하다.

따라서:

```text
main Merge ≠ Production Deploy
```

로 구성한다.

---

# 2. CD Trigger 정책

## Trigger

GitHub Actions의 `workflow_dispatch`를 사용한다.

| 항목 | 정책 |
| --- | --- |
| Trigger | `workflow_dispatch` |
| 방식 | 수동 실행 |
| 입력값 | 배포할 Commit SHA |
| 기본 배포 시점 | 주 2회, 새벽 |
| 예외 | Critical Bug 발생 시 긴급 배포 |
| 동시 배포 | 1개만 허용 |

```text
dev → main Merge
        ↓
      Main CI
        ↓
배포 Artifact 생성
        ↓
       종료

----------------------------

배포 담당자가 시점 결정
        ↓
workflow_dispatch 실행
        ↓
운영 CD 시작
```

## main Push를 CD Trigger로 사용하지 않는 이유

Need U는 중단 배포를 사용한다.

main Merge마다 자동 배포하면 Merge 시점마다 Backend가 일시적으로 중단될 수 있다.

따라서 코드 통합 시점과 운영 반영 시점을 분리한다.

## 배포 전 확인 조건

- 해당 Commit의 Main CI 성공
- Backend Docker Image가 ECR에 존재
- Frontend `dist/` Artifact가 정상적으로 생성
- 배포할 Commit SHA 확인
- 계획된 운영 배포 시간인지 확인

---

# 3. 배포 Artifact 관리

Frontend와 Backend는 배포 형태가 다르므로 Artifact 관리 방식도 분리한다.

| 구분 | Artifact | 저장 / 관리 방식 |
| --- | --- | --- |
| Frontend | Vite `dist/` | GitHub Actions Artifact |
| Backend | Docker Image | Amazon ECR |
| Redis | 별도 Artifact 없음 | Docker Hub 공식 Redis Image 사용 |
| PostgreSQL | 별도 Artifact 없음 | EC2 Host Process |

Redis와 PostgreSQL은 Need U에서 직접 Build하는 Application Artifact가 아니므로 별도의 배포 Artifact를 생성하지 않는다.

---

## Frontend Artifact

Frontend는 Docker Container로 실행하지 않는다.

```text
React + Vite
→ Production Build
→ dist/
→ Nginx 정적 파일 경로에 배포
```

따라서 Frontend의 배포 Artifact는 Docker Image가 아니라 `dist/` 디렉터리다.

CI에서 생성한 `dist/`를 GitHub Actions Artifact에 저장한다.

```text
Frontend CI
→ Production Build
→ dist 생성
→ Playwright E2E
→ GitHub Actions Artifact 저장
→ CD 대기
```

### GitHub Actions Artifact를 선택한 이유

| GitHub Actions Artifact | ECR |
| --- | --- |
| 파일 / Directory 그대로 저장 가능 | Docker / OCI Image 중심 |
| `dist/` 그대로 저장 | 별도 Image 포장 필요 |
| Frontend Container 필요 없음 | 불필요한 Docker Build 추가 |
| 현재 Nginx 정적 배포 구조와 일치 | 현재 Frontend 구조와 맞지 않음 |

> Frontend는 `dist/`가 배포 단위이므로 GitHub Actions Artifact를 사용하고, Backend는 Docker Image가 배포 단위이므로 ECR을 사용한다.

---

## Backend Artifact

Backend는 Docker Image 단위로 배포한다.

```text
Backend CI
→ Docker Image Build
→ Commit SHA Tag
→ ECR Push
```

예:

```text
needu-backend:a82f3c1
```

CD에서는 운영 EC2에서 다시 Build하지 않고 CI에서 생성된 Image를 그대로 Pull한다.

```text
ECR
→ EC2 Pull
→ Docker Compose
→ Backend 실행
```

즉:

```text
Build Once → Deploy
```

구조를 유지한다.

---

# 4. Backend CD Pipeline

GitHub Actions는 AWS OIDC를 통해 임시 AWS Credential을 발급받고, AWS Systems Manager Run Command를 이용해 EC2의 배포 Script를 실행한다.

```text
GitHub Actions
      ↓
AWS OIDC
      ↓
IAM Role
      ↓
SSM Run Command
      ↓
EC2
      ↓
deploy-backend.sh
```

SSM은 **EC2에 배포 명령을 전달하기 위한 수단**으로 사용한다.

## Backend CD Pipeline Diagram

```mermaid
flowchart LR
    A["수동 CD 실행<br/>workflow_dispatch"] --> B["배포할 Commit SHA 확인"]
    B --> C["ECR Image 존재 확인"]
    C --> D["SSM Run Command로<br/>EC2 배포 Script 실행"]
    D --> E["현재 운영 Image Tag 저장"]
    E --> F["신규 Docker Image Pull"]
    F --> G["기존 Backend 종료"]
    G --> H["신규 Backend 실행"]
    H --> I["Health Check<br/>/actuator/health"]
    I --> J{"Healthy?"}

    J -->|성공| K["신규 Tag 저장"]
    K --> L["Backend 배포 완료"]

    J -->|실패| M["신규 Backend 종료"]
    M --> N["이전 Image 실행"]
    N --> O["Rollback Health Check"]
    O --> P{"Healthy?"}

    P -->|성공| Q["Rollback 완료"]
    P -->|실패| R["담당자 확인 필요"]
```

## Backend 배포 흐름

```text
수동 CD 실행
→ 배포할 SHA 확인
→ ECR Image 확인
→ 이전 Image Tag 저장
→ 신규 Image Pull
→ 기존 Backend 종료
→ 신규 Backend 실행
→ Health Check
```

성공 시:

```text
Health Check 성공
→ 신규 Tag 저장
→ 배포 완료
```

실패 시:

```text
Health Check 실패
→ 신규 Backend 종료
→ 이전 SHA Image 실행
→ Rollback Health Check
```

Backend 배포 시 다른 구성요소는 유지한다.

```text
Backend       → 교체
Redis         → 유지
PostgreSQL    → 유지
Nginx         → 유지
```

Redis를 함께 재시작하지 않아 Cache가 불필요하게 초기화되는 것을 방지하고, PostgreSQL과 Nginx도 Backend 배포 과정과 분리한다.

---

# 5. Application Secret 관리

## 선택: EC2 `.env`

Need U V1에서는 다음과 같은 Secret을 Docker Image나 Git Repository에 포함하지 않는다.

```text
KAKAO_API_KEY
LLM_API_KEY
DB_PASSWORD
JWT_SECRET
```

EC2에 `.env` 파일을 최초 1회 생성하고 Docker Compose에서 불러온다.

```text
/home/ec2-user/needu/.env
```

예:

```env
KAKAO_API_KEY=xxx
LLM_API_KEY=xxx
DB_PASSWORD=xxx
JWT_SECRET=xxx
```

파일 권한은 운영 계정만 읽을 수 있도록 제한한다.

```bash
chmod 600 .env
```

Git에는 포함하지 않는다.

```gitignore
.env
```

Docker Compose에서는 다음과 같이 사용한다.

```yaml
services:
  backend:
    env_file:
      - .env
```

## `.env`를 선택한 이유

V1에서는 Secret 수가 적고 주기적인 Secret Rotation 요구사항도 없다.

Parameter Store를 사용할 경우:

```text
IAM 권한 추가
→ Parameter 조회
→ 복호화
→ 환경변수 전달
```

과정이 추가된다.

반면 `.env`는 최초 설정 이후 Docker Compose가 바로 읽을 수 있어 **V1의 빠른 구축과 낮은 운영 복잡도**에 적합하다.

단점은 Secret 변경 이력과 중앙 관리 기능이 없다는 점이며, 팀 규모가 커지거나 Secret Rotation이 필요해질 경우 Parameter Store 또는 Secrets Manager 도입을 검토한다.

---

# 6. Graceful Shutdown

Need U는 중단 배포를 사용하지만 기존 Backend를 즉시 종료하면 진행 중인 API 요청이나 AI 대화가 중간에 끊길 수 있다.

따라서 Spring Boot의 Graceful Shutdown을 적용한다.

```yaml
server:
  shutdown: graceful

spring:
  lifecycle:
    timeout-per-shutdown-phase: 20s
```

Docker Compose에서도 종료 대기 시간을 둔다.

```yaml
services:
  backend:
    stop_grace_period: 25s
```

```text
종료 요청
→ 신규 요청 수신 중단
→ 진행 중인 요청 처리
→ Backend 종료
→ 신규 Backend 실행
```

이를 통해 Recreate 배포는 유지하면서 진행 중인 요청이 갑자기 끊길 가능성을 줄인다.

`20s`, `25s`는 초기값이며 실제 요청 처리 시간과 종료 시간을 측정한 뒤 조정한다.

---

# 7. Frontend CD Pipeline

Frontend는 CI에서 생성한 `dist/` Artifact를 운영 EC2의 Nginx 정적 파일 경로에 반영한다.

## Frontend CD Pipeline Diagram

```mermaid
flowchart LR
    A["수동 CD 실행<br/>workflow_dispatch"] --> B["배포할 Commit SHA 확인"]
    B --> C["Frontend Artifact 확인"]
    C --> D["GitHub Actions Artifact 다운로드"]
    D --> E["EC2로 dist 전달"]
    E --> F["기존 dist 백업"]
    F --> G["신규 dist 적용"]
    G --> H["Nginx 정적 파일 제공"]
    H --> I{"배포 정상?"}

    I -->|성공| J["Frontend 배포 완료"]
    I -->|실패| K["신규 dist 제거"]
    K --> L["이전 dist 복구"]
    L --> M["Frontend Rollback 완료"]
```

## Frontend 배포 흐름

```text
수동 CD 실행
→ 배포할 Commit SHA 확인
→ GitHub Actions Artifact 다운로드
→ EC2로 dist 전달
→ 기존 dist 백업
→ 신규 dist 적용
→ 정상 여부 확인
```

Frontend는 파일 하나씩 덮어쓰기보다 Directory 단위로 교체한다.

예:

```text
/var/www/needu
/var/www/needu.prev
```

신규 Frontend 적용 전에 기존 Directory를 `.prev`로 보관한다.

문제가 발생하면 이전 Directory를 다시 적용한다.

> GitHub Actions Artifact에서 EC2로 `dist/`를 전달하는 구체적인 방식은 구현 단계에서 확정한다.

---

# 8. 배포 전략 결정

## 선택: Recreate 방식의 중단 배포

```text
기존 Backend
     ↓
   종료
     ↓
신규 Backend 실행
     ↓
Health Check
     ↓
정상 서비스
```

## 무중단 배포와 비교

| 항목 | Recreate | Blue-Green 등 무중단 |
| --- | --- | --- |
| Backend 동시 실행 | 1개 | 최소 2개 |
| Downtime | 발생 | 거의 없음 |
| Port 관리 | 단순 | 복수 Port 필요 |
| Nginx Traffic Switching | 불필요 | 필요 |
| Memory 사용량 | 낮음 | 증가 |
| Rollback | 이전 Image 재실행 | Traffic 재전환 |
| 운영 복잡도 | 낮음 | 높음 |
| Need U V1 적합성 | **높음** | 낮음 |

## 선택 이유

### 1. 예상 Traffic이 낮다

Need U V1의 예상 Peak Traffic은 약 `0.16 RPS`다.

초당 1건 이상의 요청이 지속적으로 발생하는 서비스가 아니므로 짧은 계획 Downtime의 영향이 제한적이라고 판단한다.

### 2. 배포 빈도가 낮다

V1에서는 주 2회 정도, 사용자 활동이 적은 새벽 시간대에 계획된 배포를 진행한다.

따라서 몇 초~수십 초 정도의 계획된 중단을 허용한다.

### 3. 단일 EC2 환경이다

Need U V1은 `t3.medium` EC2 한 대에서 다음 구성요소를 함께 운영한다.

```text
EC2
├─ Nginx
├─ Backend
├─ Redis
└─ PostgreSQL
```

무중단 배포를 적용하려면 기존 Backend와 신규 Backend를 동시에 실행해야 한다.

```text
Backend v1
Backend v2
Redis
PostgreSQL
Nginx
```

따라서 추가 Memory와 Port 관리가 필요하다.

### 4. 무중단 배포의 복잡성 대비 이점이 작다

Blue-Green 등의 무중단 배포를 위해서는 다음 구성이 추가된다.

- Backend Container 2개 이상
- Port 분리
- Nginx Traffic Switching
- 신규 Container Health Check 후 전환
- 구버전 Container 정리
- Rollback Traffic Switching
- 두 Backend를 동시에 실행할 Memory

현재 V1에서는 이러한 복잡성을 추가했을 때 얻는 가용성 이점보다 Resource와 운영 복잡도 증가가 더 크다고 판단한다.

따라서 V1에서는 **짧은 계획 Downtime을 허용하고 단순하고 복구 가능한 Recreate 배포를 사용한다.**

향후 Traffic과 가용성 요구사항이 증가하면 Blue-Green 등의 무중단 배포 전략을 재검토한다.

---

# 9. 배포 검증 및 Rollback

## 배포 성공 판단

Container가 단순히 `running` 상태인 것만으로 배포 성공으로 판단하지 않는다.

| 검증 | 적용 |
| --- | --- |
| Backend Container 실행 여부 | O |
| Health Check | O |
| HTTP Status 확인 | O |
| Error Rate 기반 자동 판단 | X |
| CloudWatch 확인 | O |

Backend는 Spring Boot Actuator Health Endpoint를 사용한다.

```text
GET /actuator/health
```

배포 후 일정 시간 동안 Health 상태를 확인한다.

```text
신규 Backend 실행
→ Health Check
→ HTTP 200
→ 배포 성공
```

정확한 Health Check 횟수와 시간은 실제 Backend Startup Time을 측정한 뒤 조정한다.

---

## Backend Rollback

신규 Backend의 Health Check가 실패하면 이전 Git SHA Image로 되돌린다.

```text
신규 Image 실행
      ↓
Health Check 실패
      ↓
신규 Backend 종료
      ↓
이전 SHA Image 실행
      ↓
Rollback Health Check
```

ECR에 이전 Image를 유지하므로 Source Code를 다시 Build하지 않아도 된다.

---

## Frontend Rollback

신규 `dist/` 적용 전에 기존 Directory를 보관한다.

```text
현재 dist
→ needu.prev

신규 dist
→ Nginx Root
```

문제가 발생하면 이전 Directory로 복구한다.

---

## DB Rollback 한계

Backend Docker Image Rollback이 PostgreSQL Schema까지 자동으로 복구하는 것은 아니다.

신규 Backend가 DB Migration을 수행한 뒤 이전 Backend로 돌아가면 Schema 호환 문제가 발생할 수 있다.

따라서 V1에서는 배포와 동시에 다음과 같은 파괴적인 Migration을 최대한 피한다.

- 기존 Column 삭제
- Column Rename
- 호환되지 않는 Type 변경

Schema 변경 시 이전 Backend와 신규 Backend가 모두 동작 가능한 방향으로 변경하는 것을 우선한다.

---

# 10. Monitoring

배포 직후 CloudWatch를 통해 다음을 확인한다.

- EC2 CPU
- Memory
- Disk 사용량
- Backend Application Log
- Health Check 실패
- HTTP Error 증가

V1에서는 별도의 Canary 분석이나 복잡한 Error Rate 기반 자동 Rollback 구조는 구성하지 않는다.

```text
Health Check
+
Application Log
+
CloudWatch
```

를 기준으로 배포 직후 상태를 확인한다.

---

# 11. 배포 보안

```text
GitHub Actions
      ↓
AWS OIDC
      ↓
IAM Role
      ↓
SSM Run Command
      ↓
EC2
      ↓
.env
```

| 항목 | 정책 |
| --- | --- |
| SSH | 사용하지 않음 |
| EC2 배포 명령 | SSM Run Command |
| GitHub → AWS | OIDC |
| 장기 AWS Access Key | 사용하지 않음 |
| Backend Image Pull | EC2 IAM Role |
| Application Secret | EC2 `.env` |
| `.env` Git 관리 | 금지 |

## GitHub Actions → AWS

장기 AWS Access Key를 Repository에 저장하지 않고 GitHub Actions OIDC를 통해 임시 AWS Credential을 발급받는다.

GitHub Actions IAM Role에는 CD에 필요한 최소 권한만 부여한다.

```text
GitHub Actions Role
→ 대상 EC2에 SSM Command 실행
```

EC2 Instance Role은 Backend Image를 Pull할 수 있는 권한을 가진다.

```text
EC2 Instance Role
→ ECR Backend Image Pull
```

운영 Secret은 별도 `.env`에서 관리한다.

```text
Docker Image = Application Code
.env         = Production Secret
```

---

# 12. 동시 배포 방지

EC2가 한 대이므로 두 Deployment가 동시에 실행되면 Container 상태가 충돌할 수 있다.

GitHub Actions의 `concurrency`를 사용하여 Production 배포를 하나씩 실행한다.

```yaml
concurrency:
  group: production-deploy
  cancel-in-progress: false
```

```text
Production CD 실행 중
        ↓
다른 Production CD 요청
        ↓
동시 실행하지 않음
```

기존 배포를 강제로 취소하지 않고 완료된 이후 다음 배포를 진행한다.

---

# 13. 전체 CD Pipeline

Frontend와 Backend를 함께 배포하는 경우 Backend를 먼저 배포하고 Health Check가 성공한 이후 Frontend를 반영한다.

```mermaid
flowchart LR
    A["Main CI 성공"] --> B["Backend Image<br/>ECR 저장"]
    A --> C["Frontend dist<br/>GitHub Actions Artifact 저장"]

    B --> D["배포 대기"]
    C --> D

    D --> E["담당자 수동 CD 실행"]

    E --> F["Backend 이전 Tag 저장"]
    F --> G["신규 Backend Image Pull"]
    G --> H["기존 Backend 종료"]
    H --> I["신규 Backend 실행"]
    I --> J["Backend Health Check"]

    J --> K{"정상?"}

    K -->|실패| L["이전 Backend Image로 Rollback"]
    K -->|성공| M["Frontend Artifact 다운로드"]

    M --> N["기존 dist 백업"]
    N --> O["신규 dist 적용"]
    O --> P{"Frontend 정상?"}

    P -->|성공| Q["전체 배포 완료"]
    P -->|실패| R["이전 dist 복구"]
```

Backend를 먼저 배포하는 이유는 **신규 Frontend가 신규 Backend API를 사용하는 경우 Backend 준비 전에 Frontend가 먼저 사용자에게 노출되는 것을 방지하기 위해서다.**

---

# 14. 현재 CD 구조의 한계

| 한계 | 내용 |
| --- | --- |
| 배포 중 Downtime | Backend 교체 동안 API 요청 불가 |
| EC2 단일 장애점 | EC2 장애 시 전체 서비스 영향 |
| Traffic Switching 없음 | Blue-Green / Canary 미적용 |
| DB Rollback 제한 | Backend Image Rollback과 DB Schema Rollback은 별개 |
| 수동 배포 | 담당자가 직접 CD 실행 필요 |
| Staging 없음 | V1에서는 별도 환경 미구성 |
| Secret 관리 | `.env` 생성 및 변경이 수동 |
| Frontend Artifact 전달 | GitHub Actions Artifact에서 EC2로 전달하는 구체적인 방식 확정 필요 |
| 자동 Error Rate 판단 없음 | Health Check와 CloudWatch를 중심으로 확인 |

현재 예상 Traffic과 V1 목표를 고려하면 이 복잡성을 추가하는 것보다 **단순하고 복구 가능한 배포 절차를 만드는 것이 우선**이라고 판단한다.

---

# 15. CI / CD 경계

| 구분 | CI | CD |
| --- | --- | --- |
| Trigger | PR, `main` Push | `workflow_dispatch` |
| Frontend | `dist/` → GitHub Actions Artifact | EC2 Nginx 경로에 반영 |
| Backend | Docker Image → ECR | ECR Image를 EC2에 배포 |
| Redis | 공식 Image 사용 | Backend 배포 시 유지 |
| PostgreSQL | 배포 Artifact 없음 | Backend 배포 시 유지 |
| 실패 시 | Merge 또는 Artifact 생성 차단 | 이전 버전으로 Rollback |
| EC2 접근 | 없음 | SSM Run Command |
| Secret | 운영 Secret 사용 안 함 | EC2 `.env` 사용 |

---

# 최종 흐름

## Frontend

```text
main CI
→ Type Check
→ Lint / Format
→ Production Build
→ dist 생성
→ Playwright E2E
→ GitHub Actions Artifact 저장
→ CD 대기

[담당자 수동 실행]

→ Artifact 다운로드
→ EC2 전달
→ 기존 dist 백업
→ 신규 dist 적용

성공
→ Frontend 배포 완료

실패
→ 이전 dist 복구
```

## Backend

```text
main CI
→ Build
→ Unit Test
→ Docker Image Build
→ SHA Tag
→ ECR Push
→ CD 대기

[담당자 수동 실행]

→ 배포 SHA 확인
→ 이전 Image Tag 저장
→ 신규 Image Pull
→ 기존 Backend 종료
→ 신규 Backend 실행
→ Health Check

성공
→ Backend 배포 완료

실패
→ 신규 Backend 종료
→ 이전 SHA Image 실행
→ Rollback Health Check
```