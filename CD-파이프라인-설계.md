<details>
<summary><h2>상황과 필요성</h2></summary>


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


</details>

<details>
<summary><h2>1. CD 적용 범위 및 방식</h2></summary>


| 구분 | Continuous Delivery | Continuous Deployment |
| --- | --- | --- |
| 테스트·빌드 | 자동 | 자동 |
| Artifact 생성 | 자동 | 자동 |
| 운영 배포 | 사람의 실행 후 진행 | 자동 |
| 핵심 가치 | 안정성, 통제 | 속도, 자동화 |

### 1.1 선택: Continuous Delivery

Need U V1에서는 **Continuous Delivery** 방식을 사용한다.

```text
CI 성공
↓
Artifact 생성
↓
배포 가능 상태
↓
사람이 배포 결정
↓
workflow_dispatch
↓
Production
```

main에 코드가 Merge되었다고 해서 운영 서버에 즉시 자동 배포하지 않는다.

#### 선택 이유

- V1 예상 Peak Traffic은 약 `0.16 RPS`로 낮다.
- 배포 횟수는 주 2회 정도로 예상하며, 사용자 활동이 적은 새벽 시간대를 기본 배포 시간으로 한다.
- Need U는 Recreate 방식의 중단 배포를 사용하므로 `main Merge`와 실제 서비스 중단 시점을 분리할 필요가 있다.
- 배포 빈도가 높지 않기 때문에 완전 자동화보다 담당자가 배포 버전과 시간을 확인한 뒤 실행하는 방식이 적합하다.
- Merge와 실제 서비스 중단 시점을 분리할 필요가 있다.

따라서:

```text
main Merge ≠ Production Deploy
```

로 구성한다.

---


</details>

<details>
<summary><h2>2. CD Trigger 정책</h2></summary>


### 2.1 Trigger

각 Repository에서:

```yaml
on:
  workflow_dispatch:
```

를 사용한다.

Frontend와 Backend는 별도 Repository이므로 각자 자신의 Commit SHA를 입력한다.

```text
Backend CD
image_tag = Backend Commit SHA

Frontend CD
commit_sha = Frontend Commit SHA
```

두 컴포넌트가 함께 변경됐고 Frontend가 새로운 Backend API에 의존한다면:

```text
Backend 먼저 배포
↓
Health Check 성공
↓
Frontend 배포
```

순서를 사용한다.

### 2.2 main Push를 CD Trigger로 사용하지 않는 이유

Need U는 중단 배포를 사용한다.

main Merge마다 자동 배포하면 Merge 시점마다 Backend가 일시적으로 중단될 수 있다.

따라서 코드 통합 시점과 운영 반영 시점을 분리한다.

### 2.3 배포 전 확인 조건

- 해당 Commit의 Main CI 성공
- Backend Docker Image가 ECR에 존재
- Frontend `dist/` Artifact가 정상적으로 생성
- 배포할 Commit SHA 확인
- 계획된 운영 배포 시간인지 확인

---

### 2.4 Backend CD Trigger 및 실행 예시

```yaml
name: Backend Production CD

on:
  workflow_dispatch:
    inputs:
      image_tag:
        description: "배포할 Backend Commit SHA"
        required: true
        type: string

permissions:
  contents: read
  id-token: write

concurrency:
  group: production-backend-deploy
  cancel-in-progress: false

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production

    steps:
      - name: Configure AWS Credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ vars.BACKEND_CD_ROLE_ARN }}
          aws-region: ap-northeast-2

      # 잘못된 SHA 입력 시 운영 EC2를 건드리기 전에 중단
      - name: Verify Image
        run: |
          aws ecr describe-images \
            --repository-name needu-backend \
            --image-ids imageTag=${{ inputs.image_tag }}

      # SSH 대신 SSM을 이용
      - name: Deploy via SSM
        run: |
          COMMAND_ID=$(aws ssm send-command \
            --instance-ids "${{ vars.EC2_INSTANCE_ID }}" \
            --document-name "AWS-RunShellScript" \
            --parameters "commands=[\"cd /home/ec2-user/needu && ./deploy-backend.sh ${{ inputs.image_tag }}\"]" \
            --query "Command.CommandId" \
            --output text)

          echo "COMMAND_ID=$COMMAND_ID" >> "$GITHUB_ENV"

          aws ssm wait command-executed \
            --command-id "$COMMAND_ID" \
            --instance-id "${{ vars.EC2_INSTANCE_ID }}"

      - name: Check Deployment Result
        run: |
          STATUS=$(aws ssm get-command-invocation \
            --command-id "$COMMAND_ID" \
            --instance-id "${{ vars.EC2_INSTANCE_ID }}" \
            --query "Status" \
            --output text)

          if [ "$STATUS" != "Success" ]; then
            exit 1
          fi
```
#### Backend 배포 및 자동 Rollback

```mermaid
flowchart LR
    A[수동 CD] --> B[ECR Image 확인]
    B --> C[SSM]
    C --> D[기존 정상 Tag 기록]
    D --> E[신규 Image Pull]
    E --> F[Backend Recreate]
    F --> G[Health Check]
    G --> H{Healthy?}
    H -->|성공| I[신규 Tag 기록]
    I --> J[배포 완료]
    H -->|실패| K[이전 Image Pull]
    K --> L[이전 Backend 실행]
    L --> M[Rollback Health Check]
```
EC2의 deploy-backend.sh:

```bash
#!/bin/bash

set -Eeuo pipefail

NEW_TAG="$1"

PREV_TAG=$(cat .last_deployed_tag 2>/dev/null || true)

export IMAGE_TAG="$NEW_TAG"

# 신규 버전 확보
docker compose pull backend

# Redis / DB / Nginx는 건드리지 않고 Backend만 교체
docker compose up -d --no-deps backend

HEALTHY=false

for i in $(seq 1 12); do

  STATUS=$(docker inspect \
    -f '{{.State.Health.Status}}' \
    needu-backend 2>/dev/null || true)

  if [ "$STATUS" = "healthy" ]; then
    HEALTHY=true
    break
  fi

  sleep 5
done

if [ "$HEALTHY" = true ]; then
  echo "$NEW_TAG" > .last_deployed_tag
  exit 0
fi

echo "Deployment failed"

# 최초 배포라면 Rollback 대상이 없음
if [ -z "$PREV_TAG" ]; then
  exit 1
fi

# ECR에 보관된 이전 Image를 다시 확보
export IMAGE_TAG="$PREV_TAG"

docker compose pull backend

docker compose up -d --no-deps backend

for i in $(seq 1 12); do

  STATUS=$(docker inspect \
    -f '{{.State.Health.Status}}' \
    needu-backend 2>/dev/null || true)

  if [ "$STATUS" = "healthy" ]; then
    echo "Rollback success"
    exit 1
  fi

  sleep 5
done

echo "Rollback failed - manual intervention required"

exit 1
```
#### Graceful Shutdown

Need U에는 AI 요청처럼 응답이 오래 걸릴 수 있는 요청이 존재한다.

Backend를 즉시 종료하면 진행 중인 요청이 끊길 수 있으므로 Spring Boot Graceful Shutdown을 사용한다.
```yaml
server:
  shutdown: graceful

spring:
  lifecycle:
    timeout-per-shutdown-phase: 20s
```
Docker Compose:

```yaml
stop_grace_period: 25s
```

```text
종료 요청
↓
신규 요청 차단
↓
진행 중 요청 처리
↓
Backend 종료
↓
신규 Backend 실행
```
20s, 25s는 V1 초기값이며 실제 AI 요청시간 및 Shutdown 시간을 측정한 후 조정한다.

### 2.5 Frontend CD Trigger 및 실행 예시

Frontend는 Docker Image나 ECR을 사용하지 않는다.

```text
Frontend main CI
→ Production Build
→ dist 생성
→ Playwright E2E
→ GitHub Actions Artifact 저장
→ CD 대기
```

CD에서는 배포할 Frontend Commit SHA를 입력받고, 해당 SHA에 대응하는 GitHub Actions Artifact를 다운로드한 뒤 EC2의 Nginx 정적 파일 경로에 반영한다.

#### Frontend workflow_dispatch

```yaml
name: Frontend Production CD

on:
  workflow_dispatch:
    inputs:
      commit_sha:
        description: "배포할 Frontend Commit SHA"
        required: true
        type: string

permissions:
  contents: read
  actions: read
  id-token: write

concurrency:
  group: production-frontend-deploy
  cancel-in-progress: false

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production

    steps:
      - name: Download Frontend Artifact
        run: |
          # 해당 Commit SHA의 main CI가 생성한
          # needu-frontend-<Commit SHA> Artifact를 다운로드한다.
          # 구체적인 다운로드 명령은 구현 단계에서 확정한다.
          echo "Download needu-frontend-${{ inputs.commit_sha }}"

      - name: Validate Artifact
        run: |
          # Artifact 다운로드 후 dist/index.html 존재 여부를 확인한다.
          test -f dist/index.html

      - name: Configure AWS Credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ vars.FRONTEND_CD_ROLE_ARN }}
          aws-region: ap-northeast-2

      - name: Deploy via SSM
        run: |
          # 구현 단계에서는 dist 전달 방식을 확정한 뒤
          # EC2의 /var/www/needu.new에 Artifact를 전달한다.
          # 이후 SSM으로 deploy-frontend.sh를 실행한다.
          aws ssm send-command \
            --instance-ids "${{ vars.EC2_INSTANCE_ID }}" \
            --document-name "AWS-RunShellScript" \
            --parameters "commands=[\"cd /home/ec2-user/needu && ./deploy-frontend.sh ${{ inputs.commit_sha }}\"]"
```

> GitHub Actions Artifact의 `dist/`를 EC2로 전달하는 구체적인 전송 방식은 구현 단계에서 확정한다. 중요한 기준은 **Frontend에 Docker/ECR을 도입하지 않고 `dist/` 자체를 배포한다는 것**이다.

#### Frontend 배포 및 Rollback

```mermaid
flowchart LR
    A[Frontend CD] --> B[GitHub Actions Artifact 다운로드]
    B --> C[index.html 확인]
    C --> D[EC2로 dist 전달]
    D --> E[기존 dist 백업]
    E --> F[신규 dist 적용]
    F --> G[nginx -t]
    G --> H{정상?}
    H -->|성공| I[배포 완료]
    H -->|실패| J[이전 dist 복구]
```

EC2의 `deploy-frontend.sh`는 전달이 완료된 `/var/www/needu.new`를 기준으로 Directory를 교체한다.

```bash
#!/bin/bash

set -Eeuo pipefail

NEW_SHA="$1"

NGINX_ROOT="/var/www/needu"
PREV_ROOT="/var/www/needu.prev"
NEW_ROOT="/var/www/needu.new"

# 전달된 Artifact 자체가 잘못된 경우 운영 파일을 건드리지 않는다.
if [ ! -f "$NEW_ROOT/index.html" ]; then
  exit 1
fi

rm -rf "$PREV_ROOT"

if [ -d "$NGINX_ROOT" ]; then
  mv "$NGINX_ROOT" "$PREV_ROOT"
fi

mv "$NEW_ROOT" "$NGINX_ROOT"

# Nginx 설정 확인
if ! nginx -t; then
  rm -rf "$NGINX_ROOT"

  if [ -d "$PREV_ROOT" ]; then
    mv "$PREV_ROOT" "$NGINX_ROOT"
  fi

  exit 1
fi

echo "$NEW_SHA" > .last_deployed_frontend_sha

exit 0
```

---


</details>

<details>
<summary><h2>3. 배포 Artifact 관리</h2></summary>


Frontend와 Backend는 배포 형태가 다르므로 Artifact 관리 방식도 분리한다.

| 구분 | Artifact | 저장 / 관리 방식 |
| --- | --- | --- |
| Frontend | Vite `dist/` | GitHub Actions Artifact |
| Backend | Docker Image | Amazon ECR |
| Redis | 별도 Artifact 없음 | Docker Hub 공식 Redis Image 사용 |
| MySQL | 별도 Artifact 없음 | EC2 Host Process |

Redis와 MySQL은 Need U에서 직접 Build하는 Application Artifact가 아니므로 별도의 배포 Artifact를 생성하지 않는다.


---

### 3.1 Frontend Artifact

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

#### GitHub Actions Artifact를 선택한 이유

| GitHub Actions Artifact | ECR |
| --- | --- |
| 파일 / Directory 그대로 저장 가능 | Docker / OCI Image 중심 |
| `dist/` 그대로 저장 | 별도 Image 포장 필요 |
| Frontend Container 필요 없음 | 불필요한 Docker Build 추가 |
| 현재 Nginx 정적 배포 구조와 일치 | 현재 Frontend 구조와 맞지 않음 |

> Frontend는 `dist/`가 배포 단위이므로 GitHub Actions Artifact를 사용하고, Backend는 Docker Image가 배포 단위이므로 ECR을 사용한다.

---

### 3.2 Backend Artifact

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


</details>

<details>
<summary><h2>4. Backend CD Pipeline</h2></summary>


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

### 4.1 Backend CD Pipeline Diagram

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

### 4.2 Backend 배포 흐름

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
MySQL         → 유지
Nginx         → 유지
```

Redis를 함께 재시작하지 않아 Cache가 불필요하게 초기화되는 것을 방지하고, MySQL과 Nginx도 Backend 배포 과정과 분리한다.

---


</details>

<details>
<summary><h2>5. Application Secret 관리</h2></summary>


### 5.1 선택: EC2 `.env`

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

### 5.2 `.env`를 선택한 이유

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


</details>

<details>
<summary><h2>6. Frontend CD Pipeline</h2></summary>


Frontend는 CI에서 생성한 `dist/` Artifact를 운영 EC2의 Nginx 정적 파일 경로에 반영한다.

### 6.1 Frontend CD Pipeline Diagram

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

### 6.2 Frontend 배포 흐름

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


</details>

<details>
<summary><h2>7. 배포 전략 결정</h2></summary>


### 7.1 선택: Recreate 방식의 중단 배포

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

### 7.2 무중단 배포와 비교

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

### 7.3 선택 이유

#### 1. 예상 Traffic이 낮다

Need U V1의 예상 Peak Traffic은 약 `0.16 RPS`다.

초당 1건 이상의 요청이 지속적으로 발생하는 서비스가 아니므로 짧은 계획 Downtime의 영향이 제한적이라고 판단한다.

#### 2. 배포 빈도가 낮다

V1에서는 주 2회 정도, 사용자 활동이 적은 새벽 시간대에 계획된 배포를 진행한다.

따라서 몇 초~수십 초 정도의 계획된 중단을 허용한다.

#### 3. 단일 EC2 환경이다

Need U V1은 `t3.medium` EC2 한 대에서 다음 구성요소를 함께 운영한다.

```text
EC2
├─ Nginx
├─ Backend
├─ Redis
└─ MySQL
```

무중단 배포를 적용하려면 기존 Backend와 신규 Backend를 동시에 실행해야 한다.

```text
Backend v1
Backend v2
Redis
MySQL
Nginx
```

따라서 추가 Memory와 Port 관리가 필요하다.

#### 4. 무중단 배포의 복잡성 대비 이점이 작다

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


</details>

<details>
<summary><h2>8. 배포 검증 및 Rollback</h2></summary>


### 8.1 배포 성공 판단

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

### 8.2 Backend Rollback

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

### 8.3 Frontend Rollback

신규 `dist/` 적용 전에 기존 Directory를 보관한다.

```text
현재 dist
→ needu.prev

신규 dist
→ Nginx Root
```

문제가 발생하면 이전 Directory로 복구한다.

---

### 8.4 DB Rollback 한계

#### Backend 자동 Rollback

Health Check 실패:

```text
신규 Image 실패
↓
이전 SHA Image ECR Pull
↓
Backend Recreate
↓
Health Check
```

#### Frontend 자동 Rollback

배포 과정에서 Artifact 또는 Nginx 검증 실패:

```text
신규 dist 제거
↓
needu.prev 복구
```

#### 수동 Rollback

Health Check는 통과했지만 Smoke Test에서 문제가 발견되면 **직전 정상 SHA로 동일한 `workflow_dispatch`를 다시 실행**한다.

별도의 Rollback Workflow를 만들지 않는다.

이유:

> 배포와 Rollback 모두 동일한 검증 절차를 거치도록 하기 위해서다.

#### DB Rollback의 한계

Backend Docker Image Rollback과 Database Schema Rollback은 별개의 문제다.

예를 들어 신규 Backend에서 Column을 삭제한 후 이전 Backend Image로 돌아가면 이전 코드가 해당 Column을 기대하면서 장애가 발생할 수 있다.

따라서 V1에서는:

- 기존 Column 즉시 삭제
- Rename
- 비호환 Type 변경

등의 파괴적인 Migration을 Backend 배포와 동시에 수행하지 않는다.

가능하면 기존 Backend와 신규 Backend가 모두 동작할 수 있는 호환 가능한 Schema 변경을 사용한다.


---


</details>

<details>
<summary><h2>9. Monitoring</h2></summary>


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


</details>

<details>
<summary><h2>10. 배포 보안</h2></summary>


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

### 10.1 GitHub Actions → AWS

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


</details>

<details>
<summary><h2>11. 동시 배포 방지</h2></summary>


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


</details>

<details>
<summary><h2>12. 전체 CD Pipeline</h2></summary>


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


</details>

<details>
<summary><h2>13. CI / CD 경계</h2></summary>


### 13.1 CI

| 한계 | 내용 |
| --- | --- |
| 실제 외부 연동 검증 한계 | Kakao, LLM 실환경 문제까지 CI가 모두 보장하지 못함 |
| AI 평가 기준 초기 단계 | Prompt/추천 품질을 완전히 자동 판단하기 어려움 |
| Integration Test 비용 | 모든 PR에 적용하지 않고 main 배포 후보에만 수행 |
| GitHub Actions 의존 | GitHub Actions 장애 시 CI 중단 |
| Private Repo 비용 | 개발 규모 증가 시 Actions 사용량 증가 가능 |

### 13.2 CD

| 한계 | 내용 |
| --- | --- |
| Recreate Downtime | Backend 교체 중 API 처리 불가 |
| 단일 EC2 | EC2 장애 시 전체 서비스 장애 |
| Smoke Test 수동 | 담당자가 직접 확인해야 함 |
| DB Rollback 자동화 없음 | Image Rollback과 Schema Rollback 분리 |
| Secret 수동 관리 | .env 변경 및 Rotation 자동화 없음 |

### 13.3 CI/CD 공통 한계

| 한계 | 내용 |
| --- | --- |
| main과 Production 시차 | main에 여러 변경사항이 쌓인 뒤 한 번에 배포될 수 있음 |
| 문제 원인 범위 증가 | 여러 Commit이 한 배포에 포함되면 장애 원인을 좁힐 범위가 커질 수 있음 |
| 외부 서비스 의존 | GitHub Actions 또는 SSM 장애 시 배포 Pipeline 진행이 제한되며, Backend 배포는 ECR에도 의존 |
| 수동 Production 결정 | 담당자 부재 시 긴급 배포가 지연될 수 있음 |

### 13.4 최종 CI/CD 경계

| 구분 | CI | CD |
| --- | --- | --- |
| 목적 | 배포 가능한 Artifact 검증/생성 | Artifact를 실제 운영에 반영 |
| Trigger | PR / main Push | workflow_dispatch |
| Backend 결과 | ECR Docker Image | EC2 Backend 실행 |
| Frontend 결과 | GitHub Actions Artifact (`dist/`) | Nginx 정적 파일 반영 |
| AI | Logic 검증 | 별도 CD 없음 |
| 실패 | Merge 차단 또는 Artifact 생성 중단 | 자동 Rollback + 필요 시 사람 개입 |
| EC2 접근 | 없음 | SSM |


최종적으로 Need U V1의 CI/CD는 **최대한 복잡한 자동화를 만드는 것이 아니라, 작은 팀에서도 동일한 코드 검증 → 동일 Artifact 생성 → 동일 배포 → 실패 시 복구가 반복될 수 있도록 만드는 것**을 목표로 한다.

---


</details>

<details>
<summary><h2>14. 최종 흐름</h2></summary>


### 14.1 Frontend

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

### 14.2 Backend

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

</details>


