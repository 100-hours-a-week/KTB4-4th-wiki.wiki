## 목차

- [목적](#목적)
- [1. 목적](#1-목적)
- [2. 결정 사항](#2-결정-사항)
- [3. 구현 내용](#3-구현-내용)
  - [주요 구성](#주요-구성)
  - [요청 흐름](#요청-흐름)
  - [Compose Service 구성](#compose-service-구성)
  - [Environment Variable](#environment-variable)
  - [Backend Health Check](#backend-health-check)
  - [Redis Health Check](#redis-health-check)
  - [Service Dependency](#service-dependency)
  - [Logging](#logging)
- [4. 협업 및 확인 사항](#4-협업-및-확인-사항)
- [5. 검증 결과](#5-검증-결과)
  - [주요 검증 명령어](#주요-검증-명령어)
  - [Backend 단독 교체](#backend-단독-교체)
  - [AI Server 단독 교체](#ai-server-단독-교체)
  - [Rollback](#rollback)
- [6. 문제 및 해결](#6-문제-및-해결)
  - [문제 1. Backend Health Check 명령이 Runtime Image에서 실행 가능한지 확인 필요](#문제-1-backend-health-check-명령이-runtime-image에서-실행-가능한지-확인-필요)
  - [문제 2. AI Server Health Check 명령이 Runtime Image에서 실행 가능한지 확인 필요](#문제-2-ai-server-health-check-명령이-runtime-image에서-실행-가능한지-확인-필요)
  - [문제 3. Backend가 Redis가 준비되기 전에 실행될 가능성](#문제-3-backend가-redis가-준비되기-전에-실행될-가능성)
  - [문제 4. Container Log가 EC2 Disk를 계속 사용할 가능성](#문제-4-container-log가-ec2-disk를-계속-사용할-가능성)
- [7. 현재 한계 및 다음 단계](#7-현재-한계-및-다음-단계)
  - [현재 한계](#현재-한계)
  - [다음 단계](#다음-단계)
- [8. 완료 기준](#8-완료-기준)
  - [최종 결과](#최종-결과)
- [관련 자료](#관련-자료)


## 1. 목적

M1에서 확정한 Backend Image Contract와 AI Server Image Contract를 실제 V1 EC2 실행 환경에 연결한다.

V1에서는 **Backend, FastAPI AI Server, Redis를 Docker Container로 실행**하고, **Nginx와 MySQL, PostgreSQL + pgvector는 EC2 Host에서 관리**한다. 각 Container를 개별적으로 실행하면 Environment Variable, Network, Health Check, Restart Policy 등의 실행 설정을 명령마다 반복해서 관리해야 한다.

- 현재 문제
  - M1에서 생성한 Backend와 AI Server Image를 EC2에서 동일한 실행 설정으로 실행할 필요가 있다.
  - Backend, AI Server, Redis의 Container 실행 설정을 개별적으로 관리해야 한다.
  - Container 재시작 및 Image 교체 시 동일한 실행 설정을 반복해서 적용해야 한다.
- 목표
  - Docker Compose로 Backend, AI Server, Redis의 실행 환경을 관리한다.
  - M1에서 정의한 Backend와 AI Server Image Contract를 Compose 실행 환경에 연결한다.
  - Environment Variable, Health Check, Restart Policy, Logging을 Compose에서 관리한다.
  - Backend 또는 AI Server Image를 변경할 때 해당 Service만 교체할 수 있도록 구성한다.
  - Nginx와 Database는 Container 수명주기와 분리하여 Host에서 관리한다.

---

## 2. 결정 사항

Docker Compose 파일을 작성하기 전에 **Compose 파일 형식, Service 구성, Network, Environment Variable, Health Check, Restart Policy, Service Dependency, Volume, Logging**을 검토하고 V1 실행 환경에 맞는 구성을 결정한다.

| 항목 | 결정 내용 | 이유 |
| --- | --- | --- |
| Compose 실행 방식 | Docker Compose V2 `docker compose` | 현재 Docker Compose CLI를 사용하고 `docker-compose` 명령과 구분하기 위해 |
| Compose 파일 형식 | Compose Specification | 현재 권장되는 Compose 파일 형식이므로 |
| `version` 필드 | 사용하지 않음 | 최상위 `version` 필드는 obsolete이며 Compose는 최신 Specification으로 파일을 해석하므로 |
| Service 구성 | `backend`, `ai-server`, `redis` | V1에서 Container로 실행하는 구성요소를 Compose에서 관리 |
| Backend Image | ECR `needu-backend:<Commit SHA>` | M1에서 정의한 Backend Image Contract를 그대로 사용하고 배포 버전을 식별하기 위해 |
| AI Server Image | ECR `needu-ai-server:<Commit SHA>` | M1에서 정의한 AI Server Image Contract를 그대로 사용하고 배포 버전을 식별하기 위해 |
| Redis Image | `redis:7-alpine` | V1에서 정의한 Redis 실행 환경을 사용하기 위해 |
| Network | `host` | V1의 Backend, AI Server, Redis, MySQL, PostgreSQL이 하나의 EC2에서 실행되므로 localhost 기반 통신으로 단순화 |
| `ports` | 사용하지 않음 | Host Network에서는 Container가 Host Network를 직접 사용하므로 별도 Port Mapping이 필요하지 않음 |
| Environment Variable | Compose `.env` → `environment` → Container | 환경별 설정과 Secret을 Docker Image와 분리하기 위해 |
| Backend → Redis | `localhost:6379` | Host Network를 사용하므로 Redis에 localhost로 접근 |
| Backend → AI Server | `localhost:8000` | AI Server를 외부에 공개하지 않고 동일 EC2 내부에서 통신 |
| AI Server → Redis | `localhost:6379` | AI Server에서 필요한 상태 및 Cache를 동일 EC2의 Redis로 접근 |
| AI Server → PostgreSQL | `localhost:5432` | V1 PostgreSQL + pgvector를 Host Process로 관리하므로 localhost로 접근 |
| Service Dependency | Backend, AI Server → Redis `service_healthy` | Application이 Redis의 실제 요청 처리 가능 상태를 확인한 후 시작하도록 하기 위해 |
| Backend Health Check | `/actuator/health` | M1에서 정의한 Backend Health Endpoint를 실행 환경에서 확인하기 위해 |
| AI Server Health Check | `/health` | AI Server Application이 실제로 요청을 처리할 수 있는 상태인지 확인하기 위해 |
| Redis Health Check | `redis-cli ping` | Redis가 실제 요청을 처리할 수 있는 상태인지 확인하기 위해 |
| Health Check 정책 | Compose에서 `interval`, `timeout`, `retries`, `start_period` 설정 | Container 실행 환경에 따른 운영 정책을 Image와 분리하기 위해 |
| Restart Policy | `unless-stopped` | 예상하지 못한 Container 종료 시 자동 복구하고 운영자가 의도적으로 중지한 경우에는 재시작하지 않기 위해 |
| Redis Volume | 사용하지 않음 | V1 Redis는 Cache, Session, Rate Limit 등 임시 상태 저장 용도로 사용하며 영구 데이터는 Database에서 관리 |
| Backend Volume | 사용하지 않음 | Backend Container 자체에는 영구 데이터를 저장하지 않고 Image 교체 방식으로 배포 |
| AI Server Volume | 사용하지 않음 | V1 AI Server는 모델 파일을 Container 내부에 영구 저장하지 않고 외부 LLM/Embedding API를 사용 |
| Logging | `json-file` + Rotation | Container Log가 EC2 Disk를 계속 점유하는 것을 방지하기 위해 |

### 선택하지 않은 대안

```text
docker run
→ Backend, AI Server, Redis의 Image, Environment, Network,
  Health Check, Restart Policy를 개별 명령에서 반복해서 관리해야 하므로 Compose 사용

Compose에서 모든 서비스를 관리
→ V1에서 Container로 실행하는 Backend, AI Server, Redis만 Compose에 포함하고,
  Nginx와 MySQL, PostgreSQL + pgvector는 Host에서 독립적으로 관리

Bridge Network
→ Container 간 서비스 이름 기반 통신에는 적합하지만,
  V1에서는 MySQL과 PostgreSQL + pgvector가 Host Process이고
  모든 구성요소가 하나의 EC2에 고정되어 있다.
  Backend와 AI Server가 Redis 및 Host Database에 localhost로 접근할 수 있도록
  Host Network를 사용하여 구성을 단순화

Redis Volume
→ V1 Redis는 영구 데이터 저장소가 아니므로 사용하지 않음

AI Server Volume
→ V1에서는 자체 모델 파일을 Container에 영구 저장하지 않고
  외부 LLM/Embedding API를 사용하므로 사용하지 않음

Compose 파일의 version: "3.x"
→ 현재 Compose Specification을 사용하며 최상위 version 필드는 obsolete이므로 사용하지 않음
```

Compose의 `version` 필드는 현재 호환성을 위한 정보성 필드일 뿐이며, 사용하면 obsolete 경고가 발생한다.

---

## 3. 구현 내용

### 주요 구성

```text
EC2
├─ Nginx
│  ├─ Frontend dist/
│  └─ /api → localhost:8080
│
├─ Docker Compose
│  ├─ Backend Container
│  │  └─ localhost:8080
│  │
│  ├─ AI Server Container
│  │  └─ localhost:8000
│  │
│  └─ Redis Container
│     └─ localhost:6379
│
├─ MySQL
│  └─ /data/mysql → EBS
│
└─ PostgreSQL + pgvector
   └─ /data/postgresql → EBS
```

Frontend는 별도 Container로 실행하지 않고 Build 결과물인 dist/를 Nginx Root Directory에 배포한다.

Nginx는 HTTPS 진입점이므로 Backend 및 AI Server Container의 재시작과 Compose 재배포의 영향을 직접 받지 않도록 Host에서 독립적으로 관리한다.

MySQL과 PostgreSQL + pgvector는 영구 데이터를 저장하므로 Container로 관리하지 않고 Host Process로 실행하며 데이터 디렉터리는 EBS에 둔다.

AI Server는 V1에서 별도의 FastAPI Application으로 실행하며, 외부에서 직접 접근하지 않고 Backend의 내부 API 요청을 처리한다.

### 요청 흐름

```text
Client
↓
Nginx :443
↓
localhost:8080
↓
Backend
├─ localhost:6379 → Redis
├─ localhost:3306 → MySQL
└─ localhost:8000 → AI Server
                   ├─ localhost:6379 → Redis
                   └─ localhost:5432 → PostgreSQL + pgvector
```

V1에서는 Host Network를 사용하므로 Backend와 AI Server가 Redis 및 Host Process로 실행되는 Database에 localhost로 접근한다.

AI Server의 8000 포트는 외부에 공개하지 않고 EC2 내부에서 Backend와 통신한다.

## Compose Service 구성

```yaml
services:
  backend:
    image: ${BACKEND_IMAGE}

    network_mode: host

    environment:
      SPRING_PROFILES_ACTIVE: ${SPRING_PROFILES_ACTIVE}

      SPRING_DATASOURCE_URL: jdbc:mysql://localhost:3306/${DB_NAME}
      SPRING_DATASOURCE_USERNAME: ${DB_USERNAME}
      SPRING_DATASOURCE_PASSWORD: ${DB_PASSWORD}

      SPRING_DATA_REDIS_HOST: localhost
      SPRING_DATA_REDIS_PORT: 6379

      AI_SERVER_URL: http://localhost:8000

      KAKAO_CLIENT_ID: ${KAKAO_CLIENT_ID}
      KAKAO_CLIENT_SECRET: ${KAKAO_CLIENT_SECRET}
      JWT_SECRET: ${JWT_SECRET}

    depends_on:
      redis:
        condition: service_healthy

    restart: unless-stopped

    healthcheck:
      test:
        [
          "CMD-SHELL",
          "curl -f http://localhost:8080/actuator/health || exit 1"
        ]
      interval: 10s
      timeout: 3s
      retries: 5
      start_period: 30s

    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"

  ai-server:
    image: ${AI_SERVER_IMAGE}

    network_mode: host

    environment:
      REDIS_HOST: localhost
      REDIS_PORT: 6379

      POSTGRES_HOST: localhost
      POSTGRES_PORT: 5432
      POSTGRES_DB: ${VECTOR_DB_NAME}
      POSTGRES_USER: ${VECTOR_DB_USERNAME}
      POSTGRES_PASSWORD: ${VECTOR_DB_PASSWORD}

      LLM_API_KEY: ${LLM_API_KEY}
      EMBEDDING_API_KEY: ${EMBEDDING_API_KEY}

    depends_on:
      redis:
        condition: service_healthy

    restart: unless-stopped

    healthcheck:
      test:
        [
          "CMD",
          "python",
          "-c",
          "import urllib.request; urllib.request.urlopen('http://localhost:8000/health')"
        ]
      interval: 10s
      timeout: 3s
      retries: 3
      start_period: 30s

    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"

  redis:
    image: redis:7-alpine

    network_mode: host

    command:
      [
        "redis-server",
        "--bind",
        "127.0.0.1",
        "--protected-mode",
        "yes",
        "--save",
        "",
        "--appendonly",
        "no"
      ]

    restart: unless-stopped

    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 5

    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"
```

### Environment Variable

```text
EC2 .env
↓
Docker Compose 변수 치환
↓
environment
↓
Backend Container
↓
Spring Boot
```

M1에서 정의한 Environment Variable Naming을 그대로 사용한다.

```env
BACKEND_IMAGE=
AI_SERVER_IMAGE=

SPRING_PROFILES_ACTIVE=prod

DB_NAME=
DB_USERNAME=
DB_PASSWORD=

VECTOR_DB_NAME=
VECTOR_DB_USERNAME=
VECTOR_DB_PASSWORD=

KAKAO_CLIENT_ID=
KAKAO_CLIENT_SECRET=

LLM_API_KEY=
EMBEDDING_API_KEY=
JWT_SECRET=
```

BACKEND_IMAGE는 Compose가 ECR의 Backend 배포 대상 Image를 지정하는 데 사용한다.

AI_SERVER_IMAGE는 Compose가 ECR의 AI Server 배포 대상 Image를 지정하는 데 사용한다.

그 외 변수는 각 Application에서 사용하는 환경변수를 Container에 주입한다.

Secret 값은 Git Repository에 포함하지 않고 EC2 배포 환경에서 관리한다.

---

## Backend Health Check

Backend Health Check는 단순히 Container Process가 실행 중인지 확인하는 것이 아니라, **Spring Boot Application의 Health Endpoint가 실제로 응답 가능한지 확인하는 방식**으로 구성한다.

```yaml
healthcheck:
  test:
    [
      "CMD-SHELL",
      "curl -f http://localhost:8080/actuator/health || exit 1"
    ]
  interval: 10s
  timeout: 3s
  retries: 5
  start_period: 30s
```

### interval: 10s

`interval`은 Health Check 사이의 간격이다.

Need U V1은 Peak Traffic이 약 0.16 RPS로 낮기 때문에 Health Check 자체가 처리량의 주요 부담이 되지 않는다. 반면 단일 EC2에서 Backend가 장애가 발생하면 별도의 Backend Instance가 이를 대신 처리하지 않으므로 장애 상태를 너무 늦게 발견하는 것도 적절하지 않다.

따라서 수 초 단위로 지속적인 상태 확인이 가능하면서도 불필요한 Check 요청을 과도하게 발생시키지 않는 10초 주기를 사용한다.

10초는 공식 권장값이 아니라 V1의 낮은 트래픽과 단일 인스턴스 운영 특성을 고려하여 선정한 초기 운영값이다.

---

### timeout: 3s

`timeout`은 한 번의 Health Check가 완료되어야 하는 최대 시간이다.

Health Check 대상은 외부 네트워크 요청이 아니라 동일 EC2의 `localhost:8080/actuator/health`이다. 따라서 정상 상태에서 수 초 이상 응답을 기다릴 이유가 없다.

Backend와 Redis 모두 동일 EC2의 `localhost`를 대상으로 Health Check를 수행하므로, Backend만 Redis보다 긴 timeout을 둘 명확한 근거가 없다.

따라서 V1에서는 3초를 초기 운영값으로 설정한다.

---

### retries: 5

단일 Health Check 실패만으로 Backend를 장애 상태로 판단하면 일시적인 JVM GC나 순간적인 응답 지연에도 unhealthy 상태가 발생할 수 있다.

반대로 `retries`를 지나치게 크게 설정하면 지속적인 장애를 감지하는 데 시간이 오래 걸릴 수 있다.

V1은 단일 EC2에서 Backend를 운영하므로 일시적인 실패는 허용하면서 지속적인 장애는 감지할 수 있는 수준의 연속 실패 기준이 필요하다.

이에 따라 Health Check가 연속 5회 실패한 경우 Backend를 `unhealthy` 상태로 판단하도록 설정한다.

5회는 Docker Compose 공식 예시를 참고한 V1 초기 운영 기준이며, 실제 운영 이후 Backend의 응답 지연 및 장애 패턴을 측정하여 조정한다.

---

### start_period: 30s

`start_period`는 Container가 시작된 직후 Application이 초기화되는 동안 발생한 Health Check 실패를 `retries`에 포함하지 않도록 하는 초기 유예시간이다.

Backend Container가 시작되면 JVM 실행 이후 Spring Application Context 초기화, Bean 생성 및 Database/Redis 연결 등의 과정이 수행되므로, Container가 실행된 직후부터 Health Check 실패를 장애로 판단하는 것은 적절하지 않다.

Docker Compose 공식 startup-order 예시에는 Database Service의 Health Check에 `start_period: 30s`를 사용하고 있다.

따라서 V1에서는 30초를 초기 운영값으로 설정한다.

실제 Backend의 초기 기동 시간이 30초를 초과하는 경우에는 배포 환경의 startup time을 측정하여 해당 값을 조정한다.

---

## Redis Health Check

Redis는 Backend보다 Health Check 대상이 단순하다.

```yaml
healthcheck:
  test: ["CMD", "redis-cli", "ping"]
  interval: 5s
  timeout: 3s
  retries: 5
```

`redis-cli ping`은 Redis가 명령을 처리할 수 있는지 직접 확인하며, 정상 상태에서는 `PONG`을 반환한다. Docker의 공식 Compose Quickstart에서도 Redis의 readiness를 `redis-cli ping`으로 확인하도록 구성한다.

### `interval: 5s`

Redis는 동일 EC2의 localhost에서 동작하고 `PING`이라는 매우 가벼운 명령을 수행하므로 Backend Health Check보다 짧은 주기로 상태를 확인할 수 있다.

Docker 공식 Redis Compose 예시에서는 5초 주기를 사용하며, 해당 설정에서 Redis 상태를 5초마다 확인한다.

따라서 V1에서는 **Redis 장애를 Backend보다 빠르게 감지할 필요가 있다는 운영 특성**과 Redis PING의 낮은 처리 비용을 고려하여 5초로 설정한다.

### `timeout: 3s`

Redis Health Check는 로컬 Redis에 `PING` 명령 하나를 전달하는 방식이다.

따라서 정상적인 Redis 응답을 수 초 이상 기다릴 이유가 없으며, Docker 공식 Redis Compose 예시에서 사용하는 **3초**를 기준값으로 채택한다.

### `retries: 5`

Redis는 단일 PING 실패만으로 장애로 판단하지 않고 일시적인 지연을 허용한다.

따라서 **Health Check가 연속 5회 실패한 경우 Redis를 `unhealthy` 상태로 판단**하도록 설정한다.

`5회`는 Docker Compose 공식 Redis 예시의 설정을 참고한 V1 초기 운영 기준이며, 실제 운영 이후 Redis의 응답 지연 및 장애 패턴을 측정하여 조정한다.

---

## Service Dependency

```yaml
depends_on:
  redis:
    condition: service_healthy
```

Backend는 Redis에 Session, Cache 등의 데이터를 요청하므로 **Redis Container가 단순히 `running` 상태가 되는 것만으로는 충분하지 않다.**

Redis Process가 실행 중이어도 실제로 명령을 처리할 준비가 되지 않은 상태에서 Backend가 먼저 시작하면 초기 Redis 연결에 실패할 수 있다.

따라서 Redis의 `healthcheck`가 성공한 후 Backend를 시작하도록 구성한다.

Docker Compose는 `condition: service_healthy`를 사용하면 dependency의 Health Check가 통과한 이후 dependent service를 시작하도록 지원한다.

---

## Logging

```yaml
logging:
  driver: json-file
  options:
    max-size: "10m"
    max-file: "3"
```

Docker의 `json-file` logging driver는 Container의 stdout/stderr를 Host의 파일로 저장한다. **Log Rotation을 설정하지 않으면 로그 파일이 계속 증가하여 디스크 공간을 소진할 수 있다.** Docker 역시 이 문제를 명시적으로 경고하고 있다.

따라서 V1에서는 EC2의 로컬 디스크를 보호하기 위해 Log Rotation을 적용한다.

### `max-size: 10m`

하나의 Log File이 **10MB에 도달하면 rotation**하도록 설정한다.

Docker 공식 문서에서도 `json-file`의 Log Rotation 설정 예시로 `max-size: 10m`을 제시한다.

따라서 V1에서는 개별 Log File이 무제한으로 커지는 것을 방지하기 위한 기준값으로 **10MB**를 사용한다.

### `max-file: 3`

Rotation된 Log File을 최대 **3개**까지 유지한다. `max-file`은 `max-size`와 함께 사용할 때 적용되며, 초과한 오래된 파일은 제거된다.

따라서 Container 하나당 보관되는 최근 로그의 최대 크기는 단순 계산상:

```text
10MB × 3 = 약 30MB
```

수준으로 제한된다.

V1에서는 장기 로그 보관을 EC2 로컬 파일에 맡기지 않고, **최근 장애 확인에 필요한 로그만 로컬에 유지하는 방향**으로 구성한다.

### 주요 파일

```text
compose.yml
.env
```

---

## 4. 협업 및 확인 사항

| 파트 | 확인 내용 | 결과 |
|---|---|---|
| M1 Backend | Backend Image URI | `needu-backend:<Commit SHA>` |
| M1 AI Server | AI Server Image URI | `needu-ai-server:<Commit SHA>` |
| Backend | Application Port | `8080` |
| AI Server | Application Port | `8000` |
| Backend | 운영 Profile | `prod` |
| Backend | Health Endpoint | `/actuator/health` |
| AI Server | Health Endpoint | `/health` |
| Backend | Database 접근 | `localhost:3306` |
| Backend | Redis 접근 | `localhost:6379` |
| Backend | AI Server 접근 | `localhost:8000` |
| AI Server | Redis 접근 | `localhost:6379` |
| AI Server | PostgreSQL + pgvector 접근 | `localhost:5432` |
| Backend | Environment Variable | `.env` 기반 주입 |
| AI Server | Environment Variable | `.env` 기반 주입 |
| Backend | Runtime Image | `curl` 존재 여부 확인 필요 |
| AI Server | Runtime Image | Python 기반 Health Check 실행 여부 확인 필요 |
| Frontend | Production Build 결과물 | `dist/` |
| Frontend | API Base Path | `/api` |
| Nginx | Backend Proxy | `localhost:8080` |
| Infra | Compose 관리 범위 | Backend + AI Server + Redis |
| Infra | Network | Host |
| Infra | MySQL 실행 방식 | Host Process |
| Infra | PostgreSQL + pgvector 실행 방식 | Host Process |
| Infra | MySQL Data | EBS |
| Infra | PostgreSQL Data | EBS |
| Infra | Redis Persistence | 사용하지 않음 |

M1에서 정의한 Backend와 AI Server Image Contract의 Port, Health Endpoint, Environment Variable 및 외부 의존성 접근 방식을 M2 Compose에서 그대로 사용한다.

Backend 또는 AI Server 개발 과정에서 Environment Variable이 추가되는 경우 Compose의 `environment`와 `.env`를 함께 갱신한다.

---

## 5. 검증 결과

| 확인 항목 | 결과 | 비고 |
|---|---|---|
| Compose 버전 확인 | 성공 / 실패 | `docker compose version` |
| Compose Specification 확인 | 성공 / 실패 | `docker compose config` |
| Compose 설정 검증 | 성공 / 실패 | `docker compose config` |
| Backend Container 실행 | 성공 / 실패 | `docker compose up -d` |
| AI Server Container 실행 | 성공 / 실패 | `docker compose up -d` |
| Redis Container 실행 | 성공 / 실패 | `docker compose up -d` |
| Backend Health Check | 성공 / 실패 | `/actuator/health` |
| AI Server Health Check | 성공 / 실패 | `/health` |
| Redis Health Check | 성공 / 실패 | `redis-cli ping` |
| Backend → Redis 연결 | 성공 / 실패 | Application 확인 |
| Backend → MySQL 연결 | 성공 / 실패 | Application 확인 |
| Backend → AI Server 연결 | 성공 / 실패 | AI API 호출 확인 |
| AI Server → Redis 연결 | 성공 / 실패 | Application 확인 |
| AI Server → PostgreSQL + pgvector 연결 | 성공 / 실패 | Vector 검색 확인 |
| Environment Variable 주입 | 성공 / 실패 | Container 실행 환경 확인 |
| Container Restart | 성공 / 실패 | Restart Policy 확인 |
| Log Rotation | 성공 / 실패 | Docker 설정 확인 |
| Backend 단독 교체 | 성공 / 실패 | Backend Service만 교체 |
| AI Server 단독 교체 | 성공 / 실패 | AI Server Service만 교체 |
| Rollback | 성공 / 실패 | 이전 Commit SHA 사용 |
| Nginx → Backend 요청 | 성공 / 실패 | `/api` 요청 확인 |
| Backend → AI Server 요청 | 성공 / 실패 | AI 기능 호출 확인 |

---

### 주요 검증 명령어

```bash
# Compose CLI 확인
docker compose version

# 최종 Compose 설정 확인
docker compose config

# Container 실행
docker compose up -d

# Container 상태 확인
docker compose ps

# Backend Log 확인
docker compose logs backend

# AI Server Log 확인
docker compose logs ai-server

# Redis Log 확인
docker compose logs redis

# Backend Health 확인
curl http://localhost:8080/actuator/health

# AI Server Health 확인
curl http://localhost:8000/health

# Redis Health 확인
docker exec needu-redis redis-cli ping
```

### Backend 단독 교체

Backend Image Tag만 변경한 후 Backend Service만 교체한다.

```bash
docker compose pull backend
docker compose up -d --no-deps backend
```

이를 통해 Redis, AI Server, Nginx, MySQL, PostgreSQL을 재시작하지 않고 Backend Image만 변경할 수 있다.

### AI Server 단독 교체

AI Server Image Tag만 변경한 후 AI Server Service만 교체한다.

```
docker compose pull ai-server
docker compose up -d --no-deps ai-server
```
이를 통해 Backend, Redis, Nginx, MySQL, PostgreSQL을 재시작하지 않고 AI Server Image만 변경할 수 있다.

### Rollback

문제가 발생한 경우 이전 Commit SHA를 가진 Backend Image를 다시 지정한다.

```text
v1.1 Image
    ↓
문제 발생
    ↓
이전 v1.0 Image 지정
    ↓
Backend Container 재생성
```

---

## 6. 문제 및 해결

### 문제 1. Backend Health Check 명령이 Runtime Image에서 실행 가능한지 확인 필요

#### 원인

M1에서는 Backend Image와 Application Health Endpoint를 정의했지만, 실제 Health Check 명령은 M2 Compose의 실행 환경에서 결정한다.

따라서 Compose에서 사용하는 curl이 Backend Runtime Image 내부에 존재해야 한다.

#### 해결

M2 구현 단계에서 실제 M1 Runtime Image 내부에 curl이 존재하는지 확인한다.

```bash
docker run --rm <BACKEND_IMAGE> which curl
```

`curl`이 존재하지 않는 경우 Runtime Image에 불필요한 패키지를 추가하기보다 M1 Runtime Image에서 실제 사용할 수 있는 Health Check 방식으로 변경한다.

---

### 문제 2. AI Server Health Check 명령이 Runtime Image에서 실행 가능한지 확인 필요

#### 원인

AI Server는 FastAPI Application의 /health Endpoint를 사용하지만, Container 내부에서 해당 Endpoint를 호출하기 위한 Python 실행 환경이 필요하다.

#### 해결

M1 AI Server Runtime Image에서 Python을 사용할 수 있는지 확인한다.

docker run --rm <AI_SERVER_IMAGE> python --version

Python 기반 Health Check가 실행되지 않는 Runtime Image라면 실제 Runtime Image에서 사용 가능한 방식으로 Health Check를 변경한다.


---

### 문제 3. Backend가 Redis가 준비되기 전에 실행될 가능성

#### 원인

Container가 `running` 상태인 것과 애플리케이션이 실제 요청을 처리할 준비가 된 것은 다르다.

#### 해결

Redis에 Health Check를 설정하고 Backend의 `depends_on`에서 `service_healthy`를 사용한다.

```yaml
depends_on:
  redis:
    condition: service_healthy
```

Compose는 `service_healthy` dependency의 Health Check가 통과한 뒤 dependent service를 시작할 수 있다.

---

### 문제 4. Container Log가 EC2 Disk를 계속 사용할 가능성

#### 원인

Docker의 `json-file` Logging Driver는 Container stdout/stderr를 파일로 저장한다. Log Rotation을 설정하지 않으면 Log 파일이 계속 증가할 수 있다.

#### 해결

Backend와 Redis에 다음 Log Rotation 정책을 적용한다.

```yaml
logging:
  driver: json-file
  options:
    max-size: "10m"
    max-file: "3"
```

---

## 7. 현재 한계 및 다음 단계

### 현재 한계

- V1은 하나의 EC2에서 Backend와 Redis를 실행하므로 EC2 장애 시 전체 서비스가 영향을 받을 수 있다.
- Backend를 여러 Container로 실행하는 Scale-Out 구조가 아니다.
- Docker Compose 기반이므로 Backend 배포 과정은 아직 수동이다.
- Production Secret을 EC2 `.env`에서 관리한다.
- Redis Persistence를 사용하지 않으므로 Redis Container 재생성 시 Redis에 저장된 임시 상태가 유지되지 않는다.
- MySQL은 Host Process로 실행하므로 DB 자체의 고가용성 구조는 구성하지 않는다.
- AI Server는 V1에서 외부 LLM 및 Embedding API에 의존하므로 외부 AI API 장애의 영향을 받을 수 있다.
- AI Server와 PostgreSQL + pgvector가 동일 EC2 자원을 사용하므로 AI 요청량이 증가할 경우 Backend 및 Database와 CPU/Memory 자원을 공유하게 된다.

### 다음 단계

- M3에서 GitHub Actions를 통해 Backend Docker Image Build와 ECR Push를 자동화한다.
- M3에서 Commit SHA를 기준으로 Backend Image를 EC2에 배포하는 과정을 자동화한다.
- M4에서 V1 AWS Infrastructure를 IaC로 구성한다.
- 이후 V2에서 증가한 Traffic과 Event성 Peak Traffic에 대응하기 위해 Backend Scale-Out 구조를 검토한다.
- AI Server의 요청량과 모델 운영 요구사항이 증가하면 별도 AI 실행 환경 및 GPU 기반 Model Serving 구조를 검토한다.
---

## 8. 완료 기준

- [ ] `compose.yml` 작성 완료
- [ ] M1 Backend Image 실행 완료
- [ ] Redis Container 실행 완료
- [ ] Backend → Redis 연결 확인
- [ ] Backend → MySQL 연결 확인
- [ ] Health Check 정상 동작 확인
- [ ] `curl` Runtime Image 지원 여부 확인
- [ ] Environment Variable 정상 주입 확인
- [ ] Restart Policy 확인
- [ ] Log Rotation 확인
- [ ] Backend 단독 교체 확인
- [ ] 이전 Image로 Rollback 확인
- [ ] Nginx → Backend 요청 확인
- [ ] AI Server → Redis 연결 확인
- [ ] AI Server → PostgreSQL + pgvector 연결 확인
- [ ] 관련 문서 업데이트

### 최종 결과

- **완료 / 부분 완료 / 보류**

---

## 관련 자료

- GitHub PR:
- Commit:
- 설계 문서:
  - Need U V1 — 클라우드 공통 결정사항
  - M1 Backend Docker Image
  - M2 Docker Compose
- 참고 자료:
  - [Docker Compose Specification](https://docs.docker.com/reference/compose-file/?utm_source=chatgpt.com)
  - [Docker Compose Version and Name](https://docs.docker.com/reference/compose-file/version-and-name/?utm_source=chatgpt.com)
  - [Docker Compose Services](https://docs.docker.com/reference/compose-file/services/?utm_source=chatgpt.com)
  - [Docker Compose Startup Order](https://docs.docker.com/compose/how-tos/startup-order/?utm_source=chatgpt.com)
  - [Docker Compose Quickstart](https://docs.docker.com/compose/gettingstarted/?utm_source=chatgpt.com)
  - [Docker JSON File Logging Driver](https://docs.docker.com/engine/logging/drivers/json-file/?utm_source=chatgpt.com)
  - [Docker Compose Startup Order](https://docs.docker.com/compose/how-tos/startup-order/)
