<details>
<summary><h2>상황과 필요성</h2></summary>


Need U는 AI 1명, 풀스택 3명, 클라우드 2명이 함께 개발하며 Frontend와 Backend를 병렬적으로 개발한다.

CI가 없다면 다음 문제가 발생할 수 있다.

- Merge 이후 Build 실패
- 검증되지 않은 코드가 기준 Branch에 반영
- 개발자별 로컬 환경 차이
- Docker Image Build 실패
- 잘못된 버전의 Image 생성

따라서 PR과 main 병합 시점에 동일한 CI 환경에서 코드를 자동으로 검증하여 **배포 가능한 상태의 코드만 main에 유지**하도록 한다.

### B2C 서비스 관점

Need U는 실제 사용자가 직접 사용하는 B2C 서비스이므로, main에 잘못된 코드가 반영되어 배포되면 로그인, 친구 조회, AI 대화, 추천 등 사용자 기능에 직접 영향을 준다.

따라서 V1에서도 최소한 다음 원칙은 유지한다.

- CI가 실패한 PR은 기준 Branch에 Merge하지 않는다.
- Backend의 핵심 비즈니스 로직은 Unit Test로 검증한다.
- 실제 배포 버전을 Commit SHA로 추적할 수 있도록 한다.
- main에 병합된 최종 상태를 다시 검증한 뒤 배포 Artifact를 생성한다.

GitHub의 Branch Protection / Ruleset에서는 **Required Status Check가 성공해야 PR을 Merge하도록 강제**할 수 있으므로, CI 결과를 실제 Merge 조건으로 사용한다.

[GitHub Docs - Protected Branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)

---


</details>

<details>
<summary><h2>1. CI 도구 선택</h2></summary>


### 비교

| 항목 | GitHub Actions | Jenkins | GitLab CI/CD | AWS CodeBuild / CodePipeline |
| --- | --- | --- | --- | --- |
| 초기 구축 | **매우 간단** | 별도 서버 필요 | GitLab 사용 시 간단 | AWS 설정 필요 |
| 운영 관리 | **낮음** | 높음 | 낮음 | 낮음 |
| GitHub 연동 | **매우 좋음** | 별도 연동 필요 | 추가 연동 필요 | 추가 설정 필요 |
| Docker Build | 지원 | 지원 | 지원 | 지원 |
| ECR 연동 | 쉬움 | 가능 | 가능 | **매우 좋음** |
| V1 적합성 | **매우 높음** | 낮음 | 중간 | 높음 |

### 선택: GitHub Actions

- Source Code와 PR Workflow가 이미 GitHub 중심이다.
- 별도의 CI Server를 운영할 필요가 없다.
- Frontend / Backend Workflow를 Repository 안에서 관리할 수 있다.
- Docker Image Build와 ECR 연동이 가능하다.
- V1의 **빠른 구축 + 낮은 운영 복잡도** 기준에 가장 적합하다.

#### GitHub Actions 비용 고려

Need U Repository는 내부 소스와 서비스 구현 내용을 포함하므로 Private으로 운영한다.

Public Repository로 전환하여 CI 비용을 줄이기보다는 Private 상태를 유지하고, **예상 CI 실행량이 현재 GitHub Plan의 포함량 안에 들어오는지 확인하는 방식**으로 운영한다.

V1 예상치는 다음과 같다.

| CI | 예상 실행 시간 |
| --- | --- |
| Backend PR 검사 | 약 2~5분 |
| Backend main 검사 | 약 3~7분 |
| Frontend PR 검사 | 약 1~2분 |
| Frontend main + E2E | 약 3~5분 |
| AI CI | 약 1~3분 |

예를 들어:
```
하루 약 8회 CI
× 평균 약 3분
× 20 영업일

≈ 480분 / 월
```
정도로 예상한다.

이는 V1 규모의 내부 추정치이며 실제 사용량은 GitHub Billing에서 확인한다.

CI 실행량이 예상보다 증가하면 불필요한 Workflow 실행 제거, Cache 적용 등을 먼저 검토한다.

---


</details>

<details>
<summary><h2>2. Branch 및 CI Trigger 정책</h2></summary>


Need U는 다음 Branch 구조를 사용한다.


| Repository | Branch 전략 | 이유 |
| --- | --- | --- |
| Frontend | feature → dev → main | 개발 중 상태와 실제 Release 후보 분리 |
| Backend | feature → dev → main | Backend 개발자 2명의 변경사항 통합 |
| AI | feature → main | AI 개발자 1명, 독립 Production 배포 없음 |


#### Backend에서 `dev`가 필요한 이유

Backend는 2명의 개발자가 하나의 Spring Boot Application을 동시에 수정한다.

다음 기능들이 하나의 Application에서 동작한다.

```text
로그인
친구
추천
MySQL
Redis
LLM 연동
```
따라서 각 feature를 바로 main에 넣기보다 먼저 dev에서 통합하여 충돌이나 연동 문제를 확인하고, 실제 Release 후보만 main에 Merge한다.
```
feature/*
   ↓
  dev
   ↓
 main
```
#### Frontend에서 `dev`가 필요한 이유

Frontend 개발자는 1명이므로 여러 개발자의 코드를 통합하기 위한 목적은 아니다.

Frontend에서는:

```text
dev
= 개발 중 변경사항 누적

main
= 실제 배포 후보
```
로 역할을 분리한다.

`main`에서는 Production Build, Playwright E2E, ECR용 Frontend Artifact Image 생성이 이루어지므로 실제 배포 가능한 변경이 확정됐을 때만 `main`으로 반영한다.

#### Hotfix 정책

정상적인 개발은:

```text
feature → dev → main
```
으로 진행한다.

하지만 운영 중 다음과 같은 핵심 장애가 발생하면 정기 배포까지 기다리기 어렵다.

- 카카오 로그인 전체 실패
- AI 대화 전체 실패
- 친구 조회 지속적인 500
- 추천 기능 사용 불가

이 경우 `main`에서 직접 `hotfix/*`를 분기한다.

```text
main
 ↓
hotfix/kakao-login
 ↓
PR
 ↓
main
```
`dev`가 아닌 `main`에서 분기하는 이유는 `dev`에 아직 배포되지 않은 다른 기능이 들어 있을 수 있기 때문이다.

Hotfix라고 CI를 생략하지 않는다.

```text
hotfix → main PR
→ main PR과 동일한 검증
→ Merge
→ 긴급 배포
```
이후 동일한 수정 내용을 dev에도 반영한다.

```text
hotfix → main
           ↓
      main → dev
```
이를 통해 다음 정기 배포에서 이미 수정한 장애가 다시 발생하는 것을 방지한다.



---


</details>

<details>
<summary><h2>3. Frontend CI</h2></summary>


Need U Frontend는 React + Vite 기반이며, V1에서는 PR 단계에서 Type Check, Lint / Format, Build를 수행하고, main 병합 이후에는 Playwright 기반 E2E Test를 추가로 수행한다.

```mermaid
flowchart LR
    A["PR 생성 / 수정"] --> B["Checkout"]
    B --> C["Dependency 설치"]
    C --> D["Type Check"]
    D --> E["Lint / Format"]
    E --> F["Vite Build"]
    F --> G{"PR CI 성공?"}

    G -->|실패| H["Merge 차단"]
    G -->|성공| I["Merge 가능"]

    I --> J{"main Merge?"}
    J -->|아니오| K["종료"]
    J -->|예| L["Production Build"]

    L --> M["dist 생성"]
    M --> N["Playwright E2E"]
    N --> O{"E2E 성공?"}

    O -->|실패| P["CD 진행 차단"]
    O -->|성공| Q["CD 대기"]
```

### PR 생성 및 수정

```text
Type Check
↓
Lint
↓
Vite Build
↓
Merge 가능
```

- **Type Check**
  - TypeScript 타입 오류를 확인한다.

- **Lint / Format**
  - 코드 스타일과 기본 품질을 확인한다.

- **Vite Build**
  - 실제 운영용 `dist`가 정상적으로 생성되는지 확인한다.

> CI 실패 시 해당 PR은 Merge하지 않는다.

### main 병합 이후

```text
Type Check
↓
Lint
↓
Production Build
↓
Playwright E2E
↓
dist 생성
↓
파일 운반용 Docker Image 생성
↓
Commit SHA Tag
↓
ECR Push
```

- **Playwright E2E**
  - 빌드된 `dist`를 임시로 실행하거나 별도의 테스트 환경을 대상으로 실제 브라우저 기반 테스트를 수행한다.
  - 개별 함수나 컴포넌트가 아니라 사용자가 실제 서비스를 사용하는 핵심 흐름을 확인한다.

예를 들어 다음과 같은 흐름을 검증한다.

```text
카카오 로그인
→ 친구 조회
→ AI 대화
→ 추천 결과 확인
→ 아웃링크 이동
```

개별 PR마다 E2E Test를 수행하지 않고 main 병합 이후에만 실행하는 이유는, 여러 화면과 기능이 실제로 통합된 상태에서 발생할 수 있는 문제를 확인하기 위해서다.

대표적으로 다음과 같은 문제를 확인할 수 있다.

- Frontend Routing 문제
- Backend API 연동 문제
- 인증 흐름 문제
- 화면 간 데이터 전달 문제
- 실제 브라우저 환경에서의 동작 문제

E2E Test가 실패하면 `dist`가 이미 생성되었더라도 **배포 가능한 상태로 판단하지 않고 CD 진행을 차단한다.**

생성된 `dist`는 이후 CD에서 EC2의 Nginx 정적 파일 경로에 배포한다.

- **Frontend Artifact 저장소 선택 이유**

Need U Frontend는 Docker Container로 실행하지 않고 React/Vite Production Build 결과인 `dist/` 정적 파일을 Host Nginx에서 직접 제공한다. 따라서 Frontend의 배포 Artifact는 Docker Image가 아닌 `dist/` 디렉터리이다.

ECR은 Docker/OCI Image를 저장하기 위한 Registry이므로 Frontend Artifact를 ECR에 저장하려면 정적 파일 배포만을 위해 별도의 Frontend Docker Image를 생성해야 한다. 이는 Image Build, Push/Pull, Container 관리가 추가되어 V1의 운영 복잡도를 불필요하게 증가시킨다.

따라서 V1에서는 `dist/`를 GitHub Actions Artifact로 저장하고, CD에서 해당 Artifact를 다운로드하여 EC2의 Nginx 정적 파일 경로에 배포한다.

### Frontend Workflow 예시

```yaml
name: Frontend CI

on:
  pull_request:
    branches: [dev, main]

  push:
    branches: [main]

permissions:
  contents: read
  id-token: write

env:
  AWS_REGION: ap-northeast-2
  ECR_REPOSITORY: needu-frontend-dist

jobs:
  check:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm

      - run: npm ci

      # TypeScript 오류 확인
      - run: npm run type-check

      # 코드 규칙 확인
      - run: npm run lint

      # 실제 dist가 생성 가능한지 확인
      - run: npm run build

  release-artifact:
    needs: check

    # Release Artifact는 main에 반영된 경우에만 생성
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'

    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm

      - run: npm ci
      - run: npm run build

      # 실제 배포 후보에서만 사용자 흐름 E2E 수행
      - name: Playwright E2E
        run: |
          npx playwright install --with-deps
          npx playwright test

      - name: Configure AWS Credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ vars.FRONTEND_CI_ROLE_ARN }}
          aws-region: ${{ env.AWS_REGION }}

      - name: Login ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v2

      # Frontend를 Container로 실행하기 위한 Image가 아니다.
      # dist를 EC2까지 전달하기 위한 파일 운반용 Image다.
      - name: Build and Push Artifact Image
        env:
          REGISTRY: ${{ steps.login-ecr.outputs.registry }}
        run: |
          docker build \
            -f Dockerfile.artifact \
            -t $REGISTRY/$ECR_REPOSITORY:${{ github.sha }} .

          docker push \
            $REGISTRY/$ECR_REPOSITORY:${{ github.sha }}
```

### Dockerfile.artifact

```dockerfile
FROM alpine:latest

COPY dist /dist
```

---


</details>

<details>
<summary><h2>4. Backend CI</h2></summary>


Need U Backend는 Spring Boot 기반이며 Docker Image 단위로 배포한다.

V1에서는 **Unit Test만 수행**하고 Integration Test와 E2E Test는 Backend CI에서 제외한다.

```mermaid
flowchart LR
    A["PR 생성 / 수정"] --> B["Checkout"]
    B --> C["Compile / Build"]
    C --> D["Unit Test"]
    D --> E["Format / Static Check"]
    E --> F["Docker Image Build 확인"]
    F --> G{"CI 성공?"}

    G -->|실패| H["Merge 차단"]
    G -->|성공| I["Merge 가능"]

    I --> J{"main Merge?"}
    J -->|아니오| K["종료"]
    J -->|예| L["Build / Unit Test 재검증"]

    L --> M["Docker Image Build"]
    M --> N["Git Commit SHA Tag"]
    N --> O["ECR Push"]
    O --> P["CD 대기"]
```

### feature → dev
빠른 검증 위주로 수행한다.

```text
Build
↓
Unit Test
↓
Format / Static Check
```

### dev/hotfix → main
Release 후보이므로 실제 MySQL과 Redis를 이용한 Integration Test와 Docker Image Build까지 확인한다.

```
위 검사
↓
Integration Test
↓
Docker Image Build Check
```
Integration Test를 `main` 관련 PR에만 추가하는 이유는 Need U Backend가 MySQL과 Redis를 핵심 기능에서 사용하기 때문이다.

Unit Test는 Mock 기반으로 검증하지만 Release 후보에서는 실제 DB/Redis와의 기본 연동도 한 번 더 검증한다.

### main Push

```text
재검증
↓
Docker Build
↓
Commit SHA Tag
↓
ECR Push
```

### Backend Workflow 예시

```yaml
name: Backend CI

on:
  pull_request:
    branches: [dev, main]

  push:
    branches: [main]

permissions:
  contents: read
  id-token: write

env:
  AWS_REGION: ap-northeast-2
  ECR_REPOSITORY: needu-backend

jobs:
  fast-check:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '21'
          cache: gradle

      - run: chmod +x gradlew

      - name: Unit Test
        run: ./gradlew test

      - name: Build
        run: ./gradlew build

  integration-check:
    needs: fast-check

    # main으로 들어가는 Release 후보 또는 main 최종 상태에서만 수행
    if: github.base_ref == 'main' || github.ref == 'refs/heads/main'

    runs-on: ubuntu-latest

    services:
      mysql:
        image: mysql:8.4
        env:
          MYSQL_ROOT_PASSWORD: root
          MYSQL_USER: test
          MYSQL_PASSWORD: test
          MYSQL_DATABASE: needu_test
        ports:
          - 3306:3306

      redis:
        image: redis:7-alpine
        ports:
          - 6379:6379

    steps:
      - uses: actions/checkout@v4

      # 실제 프로젝트에 integrationTest Task가 구성된 경우 사용
      - name: Integration Test
        run: ./gradlew integrationTest

      # Dockerfile 자체가 정상적으로 Build되는지도 확인
      - name: Docker Build Check
        run: docker build -t needu-backend:ci-check .

  ecr-push:
    needs: integration-check

    if: github.event_name == 'push' && github.ref == 'refs/heads/main'

    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Configure AWS Credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ vars.BACKEND_CI_ROLE_ARN }}
          aws-region: ${{ env.AWS_REGION }}

      - name: Login ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v2

      - name: Build and Push Image
        env:
          REGISTRY: ${{ steps.login-ecr.outputs.registry }}
        run: |
          docker build \
            -t $REGISTRY/$ECR_REPOSITORY:${{ github.sha }} .

          docker push \
            $REGISTRY/$ECR_REPOSITORY:${{ github.sha }}
```

integrationTest Task는 실제 Backend 프로젝트에 해당 Task가 구성되어 있다는 전제이며, 없으면 Testcontainers 또는 별도의 Integration Test Task 구성 후 적용한다.


---

### Backend Unit Test 실행 시점별 역할

#### PR 생성 및 수정 시

> **이 변경을 합쳐도 되는가?**

다음을 확인한다.

- 수정한 비즈니스 로직이 정상적으로 동작하는지 확인
- 기존 기능이 변경으로 인해 깨지지 않았는지 확인
- 문제가 있는 코드가 `dev` 또는 `main`에 들어가는 것을 방지

#### main Merge 이후

> **실제로 여러 변경이 합쳐진 최종 코드도 정상인가?**

다음을 확인한다.

- 다른 PR과 통합된 최종 상태 재검증
- 실제 배포 후보인 main 상태 확인
- Docker Image를 생성하기 전 마지막 Backend 로직 검증

---


</details>

<details>
<summary><h2>5. AI CI</h2></summary>


V1에서는 별도의 AI Server를 운영하지 않는다.

```text
User
↓
Backend
↓
External LLM API
↓
Backend
↓
User
```

하지만 AI Repository 자체는 사용한다.

AI Repository에서는 다음과 같은 자산을 관리한다.
- Prompt
- LLM 응답 Schema
- 추천/취향 분석 Logic
- Parsing Rule
- Evaluation Code
- Evaluation Data

따라서:

```text
AI Server 없음
≠
AI CI 필요 없음
```
Branch 구조는:

```text
feature/*
   ↓
 main
```
PR에서는 가능한 범위에서:

```text
Prompt / Logic Test
↓
응답 Schema 검증
↓
Evaluation
```
을 수행한다.

AI는 별도 Docker Image나 Production Server가 없으므로 **독립적인 Production CD는 구성하지 않는다.**

검증된 AI Logic은 Backend에 반영되고 실제 배포는 Backend CI/CD를 통해 수행된다.


---


</details>

<details>
<summary><h2>6. Docker Image 관리</h2></summary>


### Docker Registry 사용 이유

롤백의 용이함을 위해 Docker Registry를 사용한다.
Backend Docker Image의 Registry로 **Amazon ECR**을 사용한다.

### ECR을 사용하는 이유

CI와 CD를 분리하기 때문에 CI에서 생성하고 검증한 Docker Image를 실제 배포 시점까지 보관할 위치가 필요하다.

```text
GitHub Actions
      ↓
Docker Image Build
      ↓
Amazon ECR
      ↓
CD
      ↓
EC2
      ↓
Docker Compose
```



운영 EC2에서 Source Code를 다시 받아 Build하지 않고, CI에서 검증한 동일한 Docker Image를 CD에서 그대로 배포한다(Build Once, Deploy Many). 이를 통해 CI에서 검증한 결과물과 실제 운영에 배포한 결과물이 달라지는 문제를 줄인다.

**저장 위치로 "ECR"을, 그중에서도 "Private"을 선택한 이유는 배포 보안이 아니라 서비스 측면의 판단이다.**

배포를 누가 실행할 수 있는가는 이미 SSM/IAM 서명 검증으로 완전히 통제되고 있어서, Registry를 Public으로 바꿔도 "배포가 뚫리는" 문제는 생기지 않는다. ECR·Private을 선택한 실제 이유는 다음과 같다.

- **타 서비스로부터 서비스 로직 노출 방지**: Backend 이미지 안에는 컴파일된 Spring Boot 코드가 그대로 들어 있다. 카카오 로그인 처리 흐름, 친구·취향 기반 선물 추천 로직, LLM에 전달하는 프롬프트 구성 방식은 Need U가 다른 선물 추천 서비스와 차별화하는 핵심 자산이다. 이미지가 공개되면 역디컴파일로 이 구현 방식이 그대로 드러나, 유사 서비스가 우리 추천 로직이나 AI 대화 설계를 그대로 참고·복제할 수 있게 된다. 선물 추천이라는 시장에서 이 로직 자체가 경쟁력이므로 외부에 노출할 이유가 없다.
- **배포 파이프라인의 안정성 확보**: Need U는 새벽 시간대에 정해진 배포 창 안에서 배포를 마쳐야 한다. Public Registry는 우리 팀 외 누구나 pull할 수 있는 대상이라 저장소 성격에 따라 pull 요청 횟수 제한이 걸릴 수 있는데, 하필 배포 창 안에서 이 제한에 걸려 CD가 실패하면 그날 배포 자체가 무산된다. 우리 계정 안에서만 통용되는 저장소를 쓰면 이런 외부 요인으로 배포 시점이 흔들릴 위험이 없다.
- **AWS 중심 인프라와의 운영 일치**: Need U는 EC2, SSM, IAM 등 AWS 서비스를 중심으로 인프라를 구성했다. ECR은 EC2 Instance Profile(IAM)로 자동 인증되므로, Docker Hub처럼 별도 계정·토큰을 새로 발급·관리할 필요가 없다. 클라우드 담당이 2명뿐인 팀 구성을 감안하면, 이미 쓰고 있는 인증 체계 하나로 통일하는 편이 실제 운영 부담을 줄인다.
- **비용 대비 실익**: 이 규모(이미지 1개, 용량 몇 GB)에서 ECR 비용은 월 $0.5 안팎이다. Private 저장소를 유지하는 데 드는 비용이 사실상 없으므로, 위 이유들로 얻는 이득(로직 보호, 배포 안정성, 운영 단순화)을 포기할 이유가 없다.

즉, ECR을 쓰는 1차 이유는 "CI와 CD 사이에 이미지를 보관할 장소가 필요하다"는 구조적 이유이고, 그중 Public이 아닌 Private을 쓰는 이유는 "배포가 안전한가"가 아니라 "선물 추천이라는 우리 서비스의 핵심 로직을 타 서비스에 노출하지 않기 위함"이라는 서비스 측면의 판단이다.


### Docker Image / Artifact 관리

| 항목 | Backend | Frontend |
| --- | --- | --- |
| Artifact | Docker Image | dist를 담은 운반용 Image |
| Registry | ECR | ECR |
| Tag | Git Commit SHA | Git Commit SHA |
| latest | 사용 안 함 | 사용 안 함 |
| Push | main CI | main CI |


Commit SHA를 사용하는 이유는 실제 운영 Artifact가 어떤 코드에서 만들어졌는지 추적할 수 있기 때문이다.
```
needu-backend:a82f3c1

needu-frontend-dist:93fbc21
```
Frontend와 Backend는 별도 Repository이므로 서로 다른 SHA를 가진다.

### Repository 구성

V1에서는 Docker Image로 배포하는 Application이 Backend 하나이므로 ECR에 Backend용 Repository 하나를 구성한다.

예:

```text
Amazon ECR
└── needu-backend
```

각 Image는 동일한 Repository 안에서 Git Commit SHA Tag로 구분한다.

예:

```text
needu-backend
├── a82f3c1
├── b91dd20
└── c3e4a10
```

### ECR Push 시점

모든 PR에서 Docker Image를 ECR에 저장하지 않는다.

```text
feature → dev
→ Docker Image Build 확인만 수행
→ ECR Push X

dev → main
→ Docker Image Build 확인
→ Merge

main
→ Docker Image Build
→ Git Commit SHA Tag
→ ECR Push
```

실제로 배포 후보가 되는 main의 Backend Image만 저장하여 불필요한 Image 생성을 줄인다.


> **Build Once → Deploy**

### Tag 정책

Image Tag는 `latest`를 사용하지 않고 Git Commit SHA를 사용한다.

예:

```text
needu-backend:a82f3c1
```

`latest`를 사용하면 어떤 Commit으로 생성된 Image인지 명확하게 확인하기 어렵다.

Commit SHA를 사용하면 다음과 같이 연결할 수 있다.

```text
Git Commit
a82f3c1

      ↓

Docker Image
needu-backend:a82f3c1

      ↓

Production Deployment
```

이를 통해 현재 운영 중인 Backend가 어떤 Commit에서 생성되었는지 추적할 수 있다.

### Semantic Version

V1에서는 별도의 Semantic Version 기반 Release Process를 운영하지 않는다.

따라서 다음과 같은 Version Tag는 사용하지 않는다.

```text
v1.0.0
v1.0.1
v1.1.0
```

V1에서는 Git Commit SHA만으로 배포 버전을 관리한다.

### 오래된 Image 관리

Need U V1에서는 `dev → main` 병합 이후에만 Backend Image를 ECR에 저장한다.

PR마다 Image가 저장되는 구조가 아니고 초기 배포 빈도도 높지 않기 때문에 ECR에 Image가 빠르게 증가할 가능성이 낮다고 판단한다.

따라서 V1 초기에는 별도의 자동 삭제 정책을 적용하지 않고 Image를 유지한다.

특히 이전 Image는 신규 배포 실패 시 Rollback에 사용할 수 있다.

예:

```text
현재 운영 Image
needu-backend:a82f3c1

      ↓ 신규 배포

needu-backend:b91dd20

      ↓ Health Check 실패

needu-backend:a82f3c1 재배포
```

이후 다음과 같은 상황이 발생하면 ECR Lifecycle Policy를 적용한다.

- 배포 횟수가 증가한 경우
- ECR Image가 많이 누적된 경우
- 저장 비용 관리가 필요한 경우
- 더 이상 Rollback에 사용할 가능성이 없는 오래된 Image가 많아진 경우

---


</details>

<details>
<summary><h2>7. CI 보안</h2></summary>


Backend CI가 ECR에 Docker Image를 Push하려면 GitHub Actions가 AWS Resource에 접근할 권한이 필요하다.

V1에서는 장기 AWS Access Key를 GitHub Repository에 저장하는 방식을 최소화하고, **GitHub Actions OIDC를 이용해 AWS IAM Role의 임시 자격증명을 사용하는 방식**을 우선한다.

```text
GitHub Actions
      ↓
OIDC 인증
      ↓
AWS IAM Role
      ↓
Amazon ECR
```

해당 IAM Role에는 CI에 필요한 최소 권한만 부여한다.

예:

```text
특정 ECR Repository 조회
Docker Image Push
Docker Image 관련 최소 관리 권한
```

즉 CI가 AWS 전체 Resource를 제어할 수 있도록 하지 않고, **Backend Image를 ECR에 Push하는 데 필요한 범위로 권한을 제한한다.**

GitHub 공식 문서에서도 OIDC를 이용하면 장기 AWS Credential을 GitHub Secret으로 저장하지 않고 AWS Resource에 접근할 수 있다고 안내한다.

[GitHub Docs - OIDC in AWS](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws)

---


</details>

<details>
<summary><h2>8. 실패 처리 정책</h2></summary>



| 실패 | 처리 |
| --- | --- |
| Frontend Type/Lint/Build | Merge 차단 |
| Backend Unit Test/Build | Merge 차단 |
| Backend Integration Test | main Merge 차단 |
| Docker Build Check | main Merge 차단 |
| AI 검증 | main Merge 차단 |
| Frontend main E2E 실패 | Frontend Artifact Image 생성 중단 |
| Backend main CI 실패 | ECR Push 중단 |



`main` Push 이후 발생하는 실패는 이미 Merge가 완료된 상태이므로 Merge 자체를 되돌리는 것이 아니라 **배포 Artifact 생성 자체를 중단**한다.

따라서 실패한 `main` Commit은 Production CD 대상이 될 수 없다.

### 실패 상황별 처리

| 실패 상황 | 처리 |
| --- | --- |
| Frontend Type Check 실패 | PR Merge 차단 |
| Frontend Lint / Format 실패 | PR Merge 차단 |
| Frontend Vite Build 실패 | PR Merge 차단 |
| Frontend E2E 실패 | main Merge는 이미 완료되었으므로 CD 진행 차단 |
| Backend Compile / Build 실패 | PR Merge 차단 |
| Backend Unit Test 실패 | PR Merge 차단 |
| Backend Format / Static Check 실패 | PR Merge 차단 |
| Docker Image Build 실패 | PR Merge 차단 또는 main 단계에서는 ECR Push 중단 |
| main CI 실패 | 기존 운영 버전을 유지하고 CD 진행하지 않음 |

### 실패 확인 방법

CI 실패 결과는 다음을 통해 확인한다.

- GitHub Actions Workflow 실행 결과
- PR Status Check
- 실패한 Step의 실행 Log

담당 개발자는 실패 원인을 확인한 후 코드를 수정하고 다시 Push하여 CI를 재실행한다.

---


</details>

<details>
<summary><h2>9. 최종 CI 흐름</h2></summary>


### Frontend

```text
feature → dev PR
Type Check
→ Lint
→ Build
→ Merge

dev / hotfix → main PR
Type Check
→ Lint
→ Build
→ Merge

main Push
Production Build
→ Playwright E2E
→ dist
→ 운반용 Image
→ SHA Tag
→ ECR Push
```

### Backend

```text
feature → dev PR
Build
→ Unit Test
→ Merge

dev / hotfix → main PR
Build
→ Unit Test
→ Integration Test
→ Docker Build Check
→ Merge

main Push
재검증
→ Docker Build
→ SHA Tag
→ ECR Push
```

### AI

```text
feature → main PR
Prompt / Logic / Schema / Evaluation

main
→ 검증된 AI Logic 상태

Production CD 없음
```

---


</details>

<details>
<summary><h2>V1 최종 기준</h2></summary>


Need U V1에서는 PR 단계에서 문제가 있는 코드가 기준 Branch에 병합되는 것을 차단하고, main에 실제로 통합된 최종 상태를 다시 검증한다.

Frontend는 PR 단계에서 Type Check, Lint / Format, Vite Build를 수행하고, main 병합 이후에는 Production Build로 `dist`를 생성한 뒤 Playwright E2E Test를 수행한다.

Backend는 PR 단계에서 Compile / Build, Unit Test, Format / Static Check, Docker Image Build를 수행하고, main 병합 이후에는 최종 검증된 Docker Image에 Git Commit SHA Tag를 부여하여 Amazon ECR에 저장한다.

Frontend E2E Test 또는 Backend main CI가 실패한 경우 실제 운영 CD를 진행하지 않는다.

실제 EC2 운영 배포는 CI와 분리된 CD Pipeline에서 수행한다.

</details>

