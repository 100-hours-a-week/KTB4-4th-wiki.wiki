# Need U V1 — CI 설계

## 목차

1. [상황과 필요성](#ci-need)
2. [CI 도구 선택](#ci-tool)
3. [Branch 및 CI Trigger 정책](#branch)
4. [Frontend CI](#frontend)
5. [Backend CI](#backend)
6. [AI CI](#ai)
7. [Docker Image 관리](#docker)
8. [CI 보안](#security)
9. [실패 처리 정책](#failure)
10. [최종 CI 흐름](#flow)
11. [V1 최종 기준](#final)

<a id="ci-need"></a>
## 상황과 필요성

Need U는 AI 1명, 풀스택 3명, 클라우드 2명이 함께 개발한다.

CI의 목적은 PR과 `main` 병합 시 동일한 환경에서 코드를 검증해 **배포 가능한 상태의 코드만 기준 Branch에 유지하는 것**이다.

V1에서는 다음 원칙을 적용한다.

- CI가 실패한 PR은 Merge하지 않는다.
- Frontend는 Type / Lint / Build를 검증한다.
- Backend는 Unit Test와 실제 데이터 저장소 연동을 검증한다.
- AI 관련 Logic은 Prompt, Schema, Embedding/Vector Search 계약을 검증한다.
- 배포 Artifact는 `main`의 최종 검증이 성공한 경우에만 생성한다.
- Backend Image는 Git Commit SHA로 추적한다.

GitHub Branch Protection / Ruleset의 Required Status Check를 Merge 조건으로 사용한다.

- [GitHub Docs - Protected Branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)

<a id="ci-tool"></a>
## 1. CI 도구 선택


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
| AI CI | 약 1~3분 (Prompt / Schema / Evaluation 중심) |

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

<a id="branch"></a>
## 2. Branch 및 CI Trigger 정책


Need U는 다음 Branch 구조를 사용한다.


| Repository | Branch 전략 | 이유 |
| --- | --- | --- |
| Frontend | feature → dev → main | 개발 중 상태와 실제 Release 후보 분리 |
| Backend | feature → dev → main | Backend 개발자 2명의 변경사항 통합 |
| AI | feature → main | AI 개발자 1명, 독립 Production 배포 없음 |


### Backend에서 `dev`가 필요한 이유

Backend는 2명의 개발자가 하나의 Spring Boot Application을 동시에 수정한다.

다음 기능들이 하나의 Application에서 동작한다.

```text
로그인
친구
추천
MySQL
Redis
PostgreSQL + pgvector
LLM / Embedding API 연동
```
따라서 각 feature를 바로 main에 넣기보다 먼저 dev에서 통합하여 충돌이나 연동 문제를 확인하고, 실제 Release 후보만 main에 Merge한다.
```
feature/*
   ↓
  dev
   ↓
 main
```
### Frontend에서 `dev`가 필요한 이유

Frontend 개발자는 1명이므로 여러 개발자의 코드를 통합하기 위한 목적은 아니다.

Frontend에서는:

```text
dev
= 개발 중 변경사항 누적

main
= 실제 배포 후보
```
로 역할을 분리한다.

`main`에서는 Production Build와 Playwright E2E를 수행하고, 검증이 끝난 `dist/`를 GitHub Actions Artifact로 저장하므로 실제 배포 가능한 변경이 확정됐을 때만 `main`으로 반영한다.

### Hotfix 정책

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


<a id="frontend"></a>
## 3. Frontend CI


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
dist 생성
↓
Playwright E2E
↓
GitHub Actions Artifact 저장
↓
CD 대기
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

### Frontend Artifact 저장소 선택 이유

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

      - name: Type Check
        run: npm run type-check

      - name: Lint
        run: npm run lint

      - name: Build
        run: npm run build

  release-artifact:
    needs: check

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

      - name: Playwright E2E
        run: |
          npx playwright install --with-deps
          npx playwright test

      - name: Upload Frontend Artifact
        uses: actions/upload-artifact@v4
        with:
          name: needu-frontend-${{ github.sha }}
          path: dist/
          if-no-files-found: error
          retention-days: 14
```

<a id="backend"></a>
## 4. Backend CI

Need U Backend는 Spring Boot 기반이며 Docker Image 단위로 배포한다.

V1에서는 `feature → dev` PR은 빠른 검증을 위해 Unit Test 중심으로 수행하고, `dev/hotfix → main` Release 후보에서는 실제 **MySQL + Redis + PostgreSQL/pgvector** 연동을 검증한다.

### Backend CI 흐름

```text
feature → dev PR
Unit Test
→ Build
→ Format / Static Check
→ Merge

dev / hotfix → main PR
Unit Test
→ Build
→ Integration Test
   ├─ MySQL
   ├─ Redis
   └─ PostgreSQL + pgvector
→ Docker Build Check
→ Merge

main Push
최종 재검증
→ Docker Image Build
→ Git Commit SHA Tag
→ ECR Push
```

### feature → dev

변경된 비즈니스 로직이 정상 동작하는지 빠르게 확인한다.

- Unit Test
- Build
- Format / Static Check

### dev / hotfix → main

실제 배포 후보이므로 데이터 저장소와의 기본 연동까지 확인한다.

- MySQL: 사용자, 친구, 상품 원본, 추천 결과 등 일반 서비스 데이터
- Redis: AI 대화 State, TTL 기반 임시 상태, Cache
- PostgreSQL + pgvector: 상품 Embedding 저장 및 Vector Search

외부 LLM / Embedding API는 CI에서 실제 호출하지 않고 Mock 또는 Stub을 사용한다. API Key, 외부 장애, 호출 비용에 따라 CI 결과가 흔들리지 않도록 하기 위함이다.

### main Push

`main`에 실제로 통합된 최종 상태를 다시 검증한 뒤 Docker Image를 생성한다.

```text
최종 검증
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
          java-version: '25'
          cache: gradle

      - name: Unit Test
        run: ./gradlew test

      - name: Build
        run: ./gradlew build

  integration-check:
    needs: fast-check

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

      postgres:
        image: pgvector/pgvector:pg17
        env:
          POSTGRES_USER: test
          POSTGRES_PASSWORD: test
          POSTGRES_DB: needu_ai_test
        ports:
          - 5432:5432

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '25'
          cache: gradle

      - name: Integration Test
        env:
          SPRING_PROFILES_ACTIVE: test
          DB_NAME: needu_test
          DB_USERNAME: test
          DB_PASSWORD: test
          AI_DB_URL: jdbc:postgresql://localhost:5432/needu_ai_test
          AI_DB_USERNAME: test
          AI_DB_PASSWORD: test
          REDIS_HOST: localhost
          REDIS_PORT: 6379
        run: ./gradlew integrationTest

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

`integrationTest` Task와 환경변수 이름은 실제 Backend 프로젝트 구조가 확정되면 맞춘다.

> Dockerfile의 `bootJar`는 JAR 생성 역할만 담당한다. Unit / Integration Test는 CI에서 먼저 수행하고, 검증을 통과한 `main` Commit만 Production Image로 생성한다.


<a id="ai"></a>
## 5. AI CI

V1에서는 **별도의 AI Server를 운영하지 않는다.**

AI 기능은 Backend가 외부 LLM / Embedding API와 PostgreSQL + pgvector를 연결해 수행한다.

```text
User
↓
Backend
├─ External LLM API
├─ Embedding API
├─ Redis
├─ PostgreSQL + pgvector
└─ MySQL
↓
User
```

AI Repository는 별도 Production Server를 배포하기 위한 Repository가 아니라 다음 자산을 관리하고 검증하는 용도로 사용한다.

- Prompt
- LLM 응답 Schema
- 취향 추출 Logic
- 추천 Logic
- 상품 검색용 Description / Catalog 규칙
- Embedding 관련 전처리 규칙
- Vector Search / Ranking 규칙
- Parsing Rule
- Evaluation Code / Data

### AI PR 검증

```text
feature → main PR
Prompt / Logic Test
→ Schema 검증
→ Catalog / Embedding 규칙 검증
→ Evaluation
→ Merge
```

외부 LLM / Embedding API는 CI에서 매번 실제 호출하지 않고 가능한 범위에서 Mock, Fixture, 고정 Evaluation Data를 사용한다.

Embedding Model 또는 검색 문서 Schema가 변경되는 경우에는 기존 Vector와의 호환 여부와 재임베딩 필요 여부를 함께 확인한다.

AI는 별도 Docker Image나 Production Server를 운영하지 않으므로 **독립적인 Production CD는 구성하지 않는다.**

검증된 AI Logic이 Backend 구현에 반영되면 실제 Production 배포는 Backend CI/CD를 통해 수행한다.


<a id="docker"></a>
## 6. Docker Image 관리


### Docker Registry 사용 이유

롤백의 용이함을 위해 Docker Registry를 사용한다.
Backend Docker Image의 Registry로 **Amazon ECR**을 사용한다.

### ECR을 사용하는 이유

CI에서 생성한 Backend Docker Image를 CD까지 동일한 Artifact로 사용하기 위해 Amazon ECR Private Repository를 사용한다.

- **Build Once, Deploy Many**: 운영 EC2에서 다시 Build하지 않고 CI에서 생성한 Image를 그대로 배포한다.
- **버전 추적**: Git Commit SHA Tag로 운영 버전을 확인하고 Rollback할 수 있다.
- **AWS 인증 통합**: GitHub Actions OIDC와 EC2 IAM Role을 이용해 장기 Registry Credential을 줄인다.
- **Private Repository**: Backend 구현과 서비스 로직을 불필요하게 외부에 공개하지 않는다.

```text
GitHub Actions
↓
Docker Image Build
↓
Amazon ECR Private
↓
CD
↓
EC2
↓
Docker Compose
```

### Docker Image / Artifact 관리

Frontend와 Backend는 배포 단위가 다르므로 Artifact 관리 방식도 분리한다.

| 항목 | Backend | Frontend |
| --- | --- | --- |
| Artifact | Docker Image | Vite `dist/` |
| 저장 위치 | Amazon ECR | GitHub Actions Artifact |
| 버전 기준 | Git Commit SHA Tag | Artifact 이름에 Git Commit SHA 포함 |
| Docker 사용 | O | X |
| ECR 사용 | O | X |
| 생성 시점 | main CI | main CI |

Backend 예시:

```text
needu-backend:a82f3c1
```

Frontend 예시:

```text
needu-frontend-93fbc21
```

Frontend와 Backend는 별도 Repository이므로 서로 다른 Commit SHA를 기준으로 각 Artifact를 추적한다.

### Repository 구성

V1에서는 Docker Image로 배포하는 Application이 Backend 하나뿐이므로 ECR에는 Backend용 Repository만 구성한다. Frontend는 ECR을 사용하지 않는다.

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

<a id="security"></a>
## 7. CI 보안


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

<a id="failure"></a>
## 8. 실패 처리 정책


| 실패 | 처리 |
| --- | --- |
| Frontend Type/Lint/Build | Merge 차단 |
| Backend Unit Test/Build | Merge 차단 |
| Backend Integration Test (MySQL / Redis / PostgreSQL + pgvector) | main Merge 차단 |
| Docker Build Check | main Merge 차단 |
| AI Prompt / Schema / Evaluation 검증 | AI main Merge 차단 |
| Frontend main E2E 실패 | GitHub Actions Artifact 생성 중단 |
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

<a id="flow"></a>
## 9. 최종 CI 흐름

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
→ dist 생성
→ Playwright E2E
→ GitHub Actions Artifact 저장
→ CD 대기
```

### Backend

```text
feature → dev PR
Unit Test
→ Build
→ Merge

dev / hotfix → main PR
Unit Test
→ Build
→ Integration Test
   ├─ MySQL
   ├─ Redis
   └─ PostgreSQL + pgvector
→ Docker Build Check
→ Merge

main Push
최종 재검증
→ Docker Build
→ SHA Tag
→ ECR Push
```

### AI

```text
feature → main PR
Prompt / Logic
→ Schema
→ Catalog / Embedding 규칙
→ Evaluation
→ Merge

Production Server / 독립 CD 없음
→ 검증된 Logic을 Backend에 반영
```


<a id="final"></a>
## V1 최종 기준

Need U V1 CI는 **문제가 있는 변경의 Merge를 차단하고, `main`의 최종 상태에서만 배포 Artifact를 생성하는 것**을 목표로 한다.

- Frontend: Type Check → Lint → Build → main E2E → `dist/` Artifact
- Backend: Unit Test → MySQL/Redis/PostgreSQL+pgvector Integration Test → Docker Build → ECR Push
- AI: Prompt / Schema / Catalog / Embedding / Evaluation 검증
- 외부 LLM / Embedding API는 CI에서 Mock 중심으로 검증
- Backend Docker Image는 Git Commit SHA로 버전 관리
- CI 실패 시 CD를 진행하지 않고 기존 운영 버전을 유지

실제 EC2 배포는 CI와 분리된 CD Pipeline에서 수행한다.
