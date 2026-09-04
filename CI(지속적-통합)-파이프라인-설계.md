<h2>CI(지속적 통합) 파이프라인 설계</h2>
<h3>상황과 필요성</h3>
<p>Need U는 AI 1명, 풀스택 3명, 클라우드 2명이 함께 개발하며 Frontend와 Backend를 병렬적으로 개발한다.</p>
<p>CI가 없다면 다음 문제가 발생할 수 있다.</p>
<ul>
<li>Merge 이후 Build 실패</li>
<li>검증되지 않은 코드가 기준 Branch에 반영</li>
<li>개발자별 로컬 환경 차이</li>
<li>Docker Image Build 실패</li>
<li>잘못된 버전의 Image 생성</li>
</ul>
<p>따라서 PR과 main 병합 시점에 동일한 CI 환경에서 코드를 자동으로 검증하여 <strong>배포 가능한 상태의 코드만 main에 유지</strong>하도록 한다.</p>
<h4>B2C 서비스 관점</h4>
<p>Need U는 실제 사용자가 직접 사용하는 B2C 서비스이므로, main에 잘못된 코드가 반영되어 배포되면 로그인, 친구 조회, AI 대화, 추천 등 사용자 기능에 직접 영향을 준다.</p>
<p>따라서 V1에서도 최소한 다음 원칙은 유지한다.</p>
<ul>
<li>CI가 실패한 PR은 기준 Branch에 Merge하지 않는다.</li>
<li>Backend의 핵심 비즈니스 로직은 Unit Test로 검증한다.</li>
<li>실제 배포 버전을 Commit SHA로 추적할 수 있도록 한다.</li>
<li>main에 병합된 최종 상태를 다시 검증한 뒤 배포 Artifact를 생성한다.</li>
</ul>
<p>GitHub의 Branch Protection / Ruleset에서는 <strong>Required Status Check가 성공해야 PR을 Merge하도록 강제</strong>할 수 있으므로, CI 결과를 실제 Merge 조건으로 사용한다. <a href="https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches?ref=g-winney&amp;utm_source=chatgpt.com">GitHub Docs</a></p>
<h3>1. CI 도구 선택</h3>
<ul>
<li>비교</li>
</ul>

항목 | GitHub Actions | Jenkins | GitLab CI/CD | AWS CodeBuild / CodePipeline
-- | -- | -- | -- | --
초기 구축 | 매우 간단 | 별도 서버 필요 | GitLab 사용 시 간단 | AWS 설정 필요
운영 관리 | 낮음 | 높음 | 낮음 | 낮음
GitHub 연동 | 매우 좋음 | 별도 연동 필요 | 추가 연동 필요 | 추가 설정 필요
Docker Build | 지원 | 지원 | 지원 | 지원
ECR 연동 | 쉬움 | 가능 | 가능 | 매우 좋음
V1 적합성 | 매우 높음 | 낮음 | 중간 | 높음

⇒ 선택: `GitHub Actions`

- Source Code와 PR Workflow가 이미 GitHub 중심이다.
- 별도의 CI Server를 운영할 필요가 없다.
- Frontend/Backend Workflow를 Repository 안에서 관리할 수 있다.
- Docker Image Build와 ECR 연동이 가능하다.
- V1의 **빠른 구축 + 낮은 운영 복잡도** 기준에 가장 적합하다.

### 2. Branch 및 CI Trigger 정책

Need U는 다음 Branch 구조를 사용한다.

```
feature/*
   ↓ PR
dev
   ↓ PR
main
```

#### Feature → Dev

개발한 기능을 개발 기준 Branch에 통합하는 단계다.

```
feature → dev PR
      ↓
     CI
      ↓
성공 시 Merge
```

PR이 생성되거나 PR에 새로운 Commit이 Push되면 CI를 다시 실행한다.

목적은 현재 변경사항을 dev에 합쳐도 문제가 없는지 확인하는 것이다.

#### Dev → Main

실제 배포 기준 코드를 만드는 단계다.

```
dev → main PR
      ↓
     CI
      ↓
성공 시 Merge
      ↓
main Push
      ↓
최종 CI
```

main 병합 이후에는 여러 변경사항이 실제로 합쳐진 최종 코드 상태를 다시 확인한다.

Backend의 경우 이 검증까지 성공하면 Docker Image를 생성하여 ECR에 저장한다.

#### Feature Branch의 일반 Commit

Feature Branch의 모든 Commit마다 CI를 실행하지 않는다.

개발 과정에서는 개발자가 필요에 따라 로컬에서 Build/Test를 수행하고, 팀 코드에 통합할 준비가 된 PR 시점부터 자동 CI를 적용한다.

### 3. Frontend CI

Need U Frontend는 React + Vite 기반이며, V1에서는 CI에 Unit Test 단계를 아직 포함하지 않는다 — Type Check와 Lint, Production Build 통과로 최소 방어선을 유지하고, Vitest 기반 자동 테스트는 이후 단계에서 추가한다. 대신 E2E 테스트(Playwright, 기존 스택 선정)를 main 병합 이후에 추가한다 — 화면이 개별적으로 빌드되는 것과, 사용자가 실제로 로그인부터 아웃링크까지 흐름을 완주할 수 있는 것은 다른 검증이기 때문이다.
```mermaid
flowchart LR
    A[PR 생성 / 수정] --> B[Checkout]
    B --> C[Dependency 설치]
    C --> D[Type Check]
    D --> E[Lint / Format]
    E --> F[Vite Build]
    F --> G{성공?}

    G -->|실패| H[Merge 차단]
    G -->|성공| I[Merge 가능]

    I --> J{main Merge?}
    J -->|아니오| K[종료]
    J -->|예| L[Production Build]
    L --> M[dist 생성]
    M --> N[CD 대기]
```

#### PR 생성 및 수정

```
Dependency 설치
→ Type Check
→ Lint / Format
→ Vite Build
```

- Type Check
    - TypeScript 타입 오류를 확인한다.
- Lint / Format
    - 코드 스타일과 기본 품질을 확인한다.
- Vite Build
    - 실제 운영용 `dist`가 정상적으로 생성되는지 확인한다.

*CI 실패 시 해당 PR은 Merge하지 않는다.

#### main 병합 이후

```
main
→ Type Check
→ Lint
→ Production Build
→ dist 생성
→ Playwright E2E
```
- **Playwright E2E**
    - 빌드된 `dist`를 임시로 띄우고(또는 스테이징 환경 대상), 카카오 로그인 → 친구 조회 → AI 대화 → 추천 결과 → 아웃링크 이동까지 핵심 플로우를 실제 브라우저로 재현해 확인한다.
    - 개별 PR마다 돌리지 않고 main 병합 이후에만 실행하는 이유는, 여러 화면이 실제로 연결됐을 때만 드러나는 문제(라우팅, API 연동, 인증 흐름)를 잡기 위한 것이지 매 변경마다 필요한 검사가 아니기 때문이다.
- E2E가 실패하면 `dist`는 만들어지되 **CD(배포) 워크플로가 이 결과를 배포 승인 조건으로 참조**한다.
    - CD 문서의 "배포 직전 스모크 테스트"가 사람이 손으로 하는 최종 확인이라면, 이 자동화된 Playwright E2E는 그 앞단에서 동일한 흐름을 미리 자동으로 걸러주는 역할이다.
생성된 `dist`는 이후 CD에서 EC2의 Nginx 정적 파일 경로에 배포한다.

### 4. Backend CI

Need U Backend는 Spring Boot 기반이며 Docker Image 단위로 배포한다.

V1에서는 **Unit Test만 수행**하고 Integration Test와 E2E Test는 CI에서 제외한다.

```mermaid
flowchart LR
    A[PR 생성 / 수정] --> B[Checkout]
    B --> C[Compile / Build]
    C --> D[Unit Test]
    D --> E[Format / Static Check]
    E --> F[Docker Image Build 확인]
    F --> G{성공?}

    G -->|실패| H[Merge 차단]
    G -->|성공| I[Merge 가능]

    I --> J{main Merge?}
    J -->|아니오| K[종료]
    J -->|예| L[Build / Unit Test 재검증]
    L --> M[Docker Image Build]
    M --> N[Git Commit SHA Tag]
    N --> O[ECR Push]
    O --> P[CD 대기]
```

#### PR 생성 및 수정

```
Compile / Build
→ Unit Test
→ Format / Static Check
→ Docker Image Build 확인
```

- Compile / Build
    - Spring Boot 전체 코드가 정상적으로 빌드되는지 확인한다.
- Unit Test
    - 친구, 취향, 추천, 인증 등 핵심 비즈니스 로직을 검증한다.
- Format / Static Check
    - 코드 스타일과 기본 품질을 확인한다.
- Docker Image Build
    - 실제 배포 단위인 Docker Image가 정상적으로 만들어지는지 확인한다.

PR에서는 Image Build 가능 여부까지만 확인하며 ECR에는 Push하지 않는다.

#### main 병합 이후

```
main Push
→ Build
→ Unit Test
→ Docker Image Build
→ Git Commit SHA Tag
→ ECR Push
```

main은 실제 배포 기준 Branch이므로 최종 검증에 성공한 Backend Image를 ECR에 저장한다.

Image Tag는 `latest` 대신 Commit SHA를 사용한다.

```
needu-backend:a82f3c1
```

이를 통해 실제 배포된 코드와 Docker Image를 연결해서 추적할 수 있다.

### Backend Unit Test 실행 시점별 역할

#### PR 생성 및 수정 시

> **이 변경을 합쳐도 되는가?**
> 
- 수정한 비즈니스 로직 확인
- 기존 기능이 깨지지 않았는지 확인
- 문제가 있는 코드의 Merge 방지

#### Merge 이후

> **실제로 여러 변경이 합쳐진 최종 코드도 정상인가?**
> 
- 다른 PR과 통합된 최종 상태 재검증
- 실제 배포 후보인 main 상태 확인
- 정상적인 Image를 생성하기 전 마지막 코드 검증

### 5. AI CI

V1에서는 별도의 AI Server를 운영하지 않는다.

```
Backend
   ↓
External LLM API
```

따라서 독립적인 AI 배포 단위가 없으므로 별도의 AI CI Pipeline은 구성하지 않는다.

프롬프트 생성, LLM 응답 처리 등 Backend에 포함된 AI 관련 로직은 Backend Unit Test 범위에서 검증한다.

### 6. Docker Image 관리

#### ECR Push 시점

모든 PR에서 Docker Image를 ECR에 저장하지 않는다.

```
feature → dev
→ Image Build 확인만

dev → main
→ Image Build 확인
→ Merge

main
→ 실제 Image 생성
→ SHA Tag
→ ECR Push
```

실제로 배포 후보가 되는 main의 Backend Image만 저장하여 불필요한 Image 생성을 줄인다.

#### ECR을 사용하는 이유

CI와 CD를 분리하기 때문에 **CI에서 만든 Docker Image를 실제 배포 시점까지 보관할 장소가 필요하다.**

```
GitHub Actions
      ↓
Docker Image Build
      ↓
     ECR
      ↓
     CD
      ↓
     EC2
```

운영 EC2에서 다시 Source Code를 Build하지 않고, **CI에서 검증하여 만든 동일한 Image를 CD에서 그대로 배포**한다.

즉:

> **Build Once → Deploy**
> 

구조를 유지한다.

#### 오래된 Image 관리

Need U V1에서는 `dev → main` 병합 시에만 Backend Image를 ECR에 저장한다.

PR마다 Image가 생성되는 구조가 아니므로 초기에는 Image가 빠르게 많이 쌓이지 않을 것으로 보고 **별도의 자동 삭제 정책을 적용하지 않는다.**

이후:

- 배포 횟수가 증가하거나
- ECR Image가 많이 누적되거나
- 저장 비용 관리가 필요해지면

ECR Lifecycle Policy를 적용하여 오래된 Image를 자동으로 정리한다.

<h3>7. CI 보안</h3>
<p>Backend CI가 ECR에 Image를 Push하려면 GitHub Actions가 AWS 권한을 사용해야 한다.</p>
<p>V1에서는 AWS Access Key를 장기간 GitHub Secret에 저장하기보다 <strong>GitHub Actions OIDC를 이용해 AWS IAM Role의 임시 자격증명을 사용하는 방식</strong>을 우선한다.</p>
<p>GitHub 공식 문서에서도 OIDC를 사용하면 장기 AWS Credential을 GitHub Secret으로 저장하지 않고 AWS Resource에 접근할 수 있다고 안내한다. <a href="https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws?utm_source=chatgpt.com">GitHub Docs</a></p>
<p>또한 해당 IAM Role에는</p>
<pre><code>필요한 ECR Repository Push 권한
</code></pre>
<p>등 CI에 필요한 최소 권한만 부여한다.</p>
<h3>8. 실패 처리 정책</h3>
<p>CI의 어느 단계에서든 실패하면 <strong>이후 단계로 진행하지 않는다.</strong></p>
<pre><code>CI 실패
   ↓
GitHub Actions ❌
   ↓
PR Merge 차단
   ↓
실패 Step / Log 확인
   ↓
수정 후 Push
   ↓
CI 재실행
</code></pre>
<p>GitHub Branch Protection의 Required Status Check를 적용하여 필요한 CI가 성공하지 않으면 <code>dev</code> 또는 <code>main</code>에 Merge할 수 없도록 설정한다. <a href="https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches?ref=g-winney&amp;utm_source=chatgpt.com">GitHub Docs</a></p>


실패 상황 | 처리
-- | --
Frontend Type/Lint/Build 실패 | Merge 차단
Frontend E2E 실패 (main 병합 이후) | Merge 자체는 이미 됐으므로 되돌리지 않되, CD 배포 승인을 보류하고 담당자에게 알림
Backend Build 실패 | Merge 차단
Backend Unit Test 실패 | Merge 차단
Docker Image Build 실패 | ECR Push하지 않음
main CI 실패 | 기존 운영 Image 유지, CD 진행하지 않음




### 9. 최종 CI 흐름

#### Frontend

```
feature → dev PR : Type Check → Lint → Build → Merge
dev → main PR    : 동일 검증 → Merge
main             : Production Build → dist 생성 → Playwright E2E → CD 대기
```

#### Backend

```
feature → dev PR : Build → Unit Test → Docker Image Build 확인 → Merge
dev → main PR    : 동일 검증 → Merge
main             : Build → Unit Test → Docker Image Build → Commit SHA Tag → ECR Push → CD
```