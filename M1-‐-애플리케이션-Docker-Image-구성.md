## 목표

Need U Backend Spring Boot Application을 **동일한 환경에서 Build하고 실행할 수 있는 Docker Image로 구성**한다.

M1의 최종 목표는 단순히 Dockerfile을 작성하는 것이 아니라, 이후 M2 Docker Compose와 M3 CI/CD에서 그대로 사용할 수 있는 **배포 가능한 Backend Image와 실행 규격을 확정하는 것**이다.

```
Spring Boot Source
↓
Docker Build
↓
needu-backend:<tag>
↓
Container 실행
↓
Spring Boot :8080
↓
/actuator/health 정상 응답
```

---

## 1. 개발 환경 및 프로젝트 사전 점검

Backend 개발이 아직 본격적으로 시작되지 않았으므로, Docker Image와 이후 Compose / CI/CD 구성을 진행하기 위해 필요한 실행 규격은 **Cloud에서 V1 공통 기준값을 먼저 정의한다.**

Backend는 개발 과정에서 아래 기준에 맞춰 구성하고, 실제 구현상 변경이 필요한 경우에만 Cloud 설정과 함께 조정한다.

### 1.1 V1 Backend 실행 기준

| 항목 | V1 기준 |
| --- | --- |
| Spring Boot | `4.1.x` |
| Java | `25 LTS` |
| JDK | Eclipse Temurin |
| Backend Port | `8080` |
| 운영 Profile | `prod` |
| Health Check | `/actuator/health` |
| API Base Path | `/api` |
| Database | MySQL |
| MySQL Port | `3306` |
| Redis | 인증 Session 저장소 |
| Redis Port | `6379` |

이 값들은 M1 Dockerfile뿐 아니라 M2 Docker Compose, Nginx, M3 CI/CD에서 동일하게 사용한다.

### 1.2 Java / Gradle 기준

Backend 기술선정 기준은 다음과 같다.

```
Spring Boot 4.1.x
Java 25 LTS
JDK: Eclipse Temurin
```

Docker Build Stage와 Runtime Stage에서도 Java 25 계열의 Eclipse Temurin Image를 사용한다.

Backend Repository가 생성되면 다음 파일을 기준으로 Java / Gradle 설정을 맞춘다.

- `build.gradle`
- Gradle Toolchain 설정
- `gradlew`
- `gradle/`

Docker Build에서는 Project의 Gradle Wrapper를 사용한다.

```bash
chmod +x gradlew
./gradlew bootJar
```

Gradle Wrapper Version은 Backend Project 생성 시 **Java 25와 Spring Boot 4.1을 모두 지원하는 Version으로 설정한다.**

#### V1 기준

- Java = `25 LTS`
- JDK = `Eclipse Temurin`
- Spring Boot = `4.1.x`
- Build = Gradle Wrapper
- JAR 생성 = `./gradlew bootJar`

### 1.3 Spring Boot 실행 Port

Backend 실행 Port는 `8080`으로 통일한다.

```
8080
```

다음 구성요소가 모두 같은 값을 사용한다.

```
Spring Boot
↓
Docker Container
↓
Docker Compose
↓
Nginx
↓
CD Health Check
```

Spring Boot에서도 다른 값으로 Override하지 않고 `8080`을 기준으로 구성한다.

Nginx에서는 Backend 요청을 다음 주소로 전달한다.

```
/api
→ localhost:8080
```

#### V1 기준

- Backend Port = `8080`
- Nginx Backend Target = `localhost:8080`

### 1.4 Spring Boot Actuator / Health Check

Docker Compose와 CD에서 Backend 정상 상태를 판단하기 위한 Health Check Endpoint는 다음과 같이 사용한다.

```
GET /actuator/health
```

목표 응답:

```
HTTP 200
```

```json
{
  "status": "UP"
}
```

Backend에는 Spring Boot Actuator를 포함한다.

```
implementation 'org.springframework.boot:spring-boot-starter-actuator'
```

Spring Security를 사용하는 경우에도 Container와 CD가 Health Check를 수행할 수 있도록 `/actuator/health`는 인증 없이 호출 가능하도록 구성한다.

V1에서는 **Application이 실제로 운영 가능한 상태인지 확인하기 위해 MySQL과 Redis 연결 상태도 Health Check에 포함하는 방향**으로 구성한다.

따라서 MySQL 또는 Redis 연결이 실패한 경우 Backend Health 역시 정상 상태로 판단하지 않는다.

#### V1 기준

- Actuator 사용
- Health Endpoint = `/actuator/health`
- 정상 기준 = HTTP `200` + `UP`
- Health Endpoint 인증 없이 호출 가능
- MySQL / Redis 연결 상태 포함

### 1.5 운영 Profile

Production 실행 환경은 `prod` Profile로 통일한다.

```
SPRING_PROFILES_ACTIVE=prod
```

Backend에서는 필요에 따라 다음과 같이 운영 설정을 분리한다.

```
application.yml
application-prod.yml
```

Cloud에서는 Docker Compose 실행 시 `SPRING_PROFILES_ACTIVE=prod`를 주입한다.

#### V1 기준

- Production Profile = `prod`
- Container 실행 시 `SPRING_PROFILES_ACTIVE=prod`

### 1.6 Environment Variable Mapping

Production 설정값과 Secret은 Docker Image 내부에 포함하지 않는다.

EC2의 `.env` 파일을 Docker Compose가 읽어 Backend Container에 전달한다.

```
EC2 .env
↓
Docker Compose
↓
Backend Container
↓
Spring Boot
```

V1에서는 다음 Naming을 공통 기준으로 사용한다.

```
SPRING_PROFILES_ACTIVE=prod

DB_NAME=needu
DB_USERNAME=needu
DB_PASSWORD=

KAKAO_CLIENT_ID=
KAKAO_CLIENT_SECRET=

LLM_API_KEY=
JWT_SECRET=
```

Spring Boot 설정에서는 외부 환경변수를 참조하도록 구성한다.

```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/${DB_NAME}
    username: ${DB_USERNAME}
    password: ${DB_PASSWORD}

  data:
    redis:
      host: localhost
      port: 6379
```

현재 V1에서는 Backend Container가 Host Network를 사용하므로 MySQL과 Redis 모두 `localhost`로 접근한다.

```
MySQL
localhost:3306

Redis
localhost:6379
```

환경별 Secret은 Source Code, Dockerfile, Docker Image에 포함하지 않는다.

추가 Production 환경변수가 필요한 경우 Backend 개발 과정에서 이 Naming 규칙에 맞춰 추가한다.

### 1.7 Cloud 기준과 애플리케이션 구현값 구분

Cloud에서 미리 정할 수 있는 실행 환경 값은 V1 공통 규격으로 먼저 확정한다.

```
Java / JDK
Port
Profile
Health Check
API Base Path
DB / Redis 연결 주소
Environment Variable Naming
```

반면 다음과 같이 기능 구현 과정에서 결정되는 값은 Backend 개발 후 Cloud 설정에 반영한다.

```
세부 API Endpoint
Kakao OAuth Callback Path
AI SSE Endpoint
SSE Timeout
기능별 추가 Environment Variable
```

따라서 Backend 개발이 시작되기 전에는 Cloud 작업에 필요한 공통 실행 규격을 먼저 확정하고, 애플리케이션 세부 구현값은 이후 필요한 시점에 연결한다.

## 2. Dockerfile 작성

<img width="1079" height="384" alt="image" src="https://github.com/user-attachments/assets/6590c57e-b5fa-4c57-b1d1-9526c050d097" />


### 개념 정리

- Dockerfile의 각 명령어는 순차적으로 실행되며, 각 단계가 독립적인 Layer로 쌓인다.
- Docker는 이전 Layer가 변경되지 않았다면 해당 Layer의 Cache를 재사용할 수 있다.
- 특정 Layer가 변경되면 그 이후 Layer는 다시 Build된다.
- 따라서 **변경 빈도가 낮은 파일은 Dockerfile 앞쪽에, 자주 변경되는 Source Code는 뒤쪽에 배치**하여 Cache 재사용률을 높인다.

이미지 Layer 관점에서는 Base Image 위에 Layer가 계속 쌓이며, 자주 변경되는 내용일수록 최종 Image의 위쪽 Layer에 위치하게 된다.

Need U Backend Dockerfile은 다음 두 가지를 중심으로 구성한다.

- Docker Layer Cache를 최대한 재사용한다.
- Build 환경과 Runtime 환경을 분리하는 Multi-stage Build를 적용한다.

추가적으로 운영 환경의 보안을 위해 Runtime Container는 **non-root 사용자**로 실행한다.

### 2.1 Layer 순서 설계

Dockerfile은 명령어가 순서대로 실행되며, 각 단계가 Layer로 쌓인다.

Docker는 앞선 Layer가 변경되지 않았다면 기존 Cache를 재사용할 수 있지만, 특정 Layer가 변경되면 그 이후 Layer는 다시 Build된다.

따라서 다음과 같은 순서로 구성한다.

```
변경 빈도 낮음
↓
Base Image
↓
Gradle Wrapper
↓
Build 설정
↓
Source Code
↓
Application Build
↓
변경 빈도 높음
```

Need U Backend에서는 다음 순서를 사용한다.

```
COPY --chmod=0755 gradlew gradlew
COPY gradle/ gradle/

COPY settings.gradle build.gradle ./

COPY src/ src/
```

`gradlew`, `gradle/`, `build.gradle`, `settings.gradle`은 Source Code보다 상대적으로 변경 빈도가 낮다.

반면 `src/`는 기능 개발 과정에서 지속적으로 변경되므로 뒤쪽에 배치한다.

예를 들어 `UserService.java`만 변경된 경우

```
Java Base Image       → Cache 재사용
Gradle Wrapper        → Cache 재사용
Build 설정            → Cache 재사용
src/                  → 변경
bootJar               → 다시 실행
```

반대로 다음처럼 처음부터 전체 Project를 복사하면

```
COPY . .
RUN ./gradlew bootJar
```

Source Code뿐 아니라 README와 같은 파일 하나만 변경되어도 `COPY` Layer가 변경되면서 이후 Build 과정이 다시 실행될 수 있다.

따라서 Need U에서는 **Build에 필요한 파일을 구분해서 복사하고, 자주 변경되는 Source Code를 뒤쪽에 배치한다.**

### 2.2 Multi-stage Build 적용

- Multi-stage Build
    - 컨테이너 이미지를 만들면서 빌드 등에서 필요하지만, 최종 컨테이너 이미지에는 필요 없는 환경을 제거할 수 있도록 단계를 나누어 기반 이미지를 만드는 방법
    
    
<img width="512" height="273" alt="image" src="https://github.com/user-attachments/assets/547175dd-3961-4540-a350-4619f017d308" />

    
    - 위의 그림처럼 컨테이너 실행 시에는 빌드에 사용한 파일 및 디렉토리와 같은 의존 파일들이 모두 삭제된 상태로 컨테이너가 실행되게 된다.
    - 결론적으로, 좀 더 가벼운 크기의 컨테이너를 사용할 수 있게 된다.

https://docs.docker.com/build/building/multi-stage/

#### Multi-stage Build를 사용하는 이유

Spring Boot Application을 Build할 때와 실제 운영 환경에서 실행할 때 필요한 구성요소가 다르기 때문이다.

Build 단계에는 다음 항목이 필요하다.

```
JDK
Gradle Wrapper
Source Code
Build Cache
```

하지만 Build가 완료된 실제 운영 Container에서는 다음 구성만 필요하다.

```
Java Runtime
Spring Boot 실행 JAR
```

Build와 Runtime을 하나의 Image에서 처리하면 Gradle, Source Code, Build Cache 등 실제 운영에는 필요하지 않은 항목까지 최종 Image에 포함될 수 있다.

Multi-stage Build를 사용하면 Build Stage에서 생성된 JAR만 Runtime Stage로 전달할 수 있다.

```
Build Stage
├─ JDK
├─ Gradle
├─ Source Code
├─ Build Cache
└─ app.jar
        │
        │ app.jar만 복사
        ▼
Runtime Stage
├─ Java Runtime
└─ app.jar
```

이를 통해 다음과 같은 장점을 얻는다.

| 항목 | 효과 |
| --- | --- |
| Build / Runtime 분리 | 각 Stage의 역할을 명확하게 분리 |
| 불필요한 파일 제거 | Source Code와 Build Tool을 Runtime Image에서 제외 |
| Image 단순화 | 실행에 필요한 구성만 최종 Image에 포함 |
| 보안 | 최종 Container에 포함되는 구성요소 감소 |
| 유지보수 | Build 환경과 실행 환경을 독립적으로 관리 가능 |

### 2.3 Need U Dockerfile

V1 Backend 실행 기준은 다음과 같다.

| 항목 | 기준 |
| --- | --- |
| Spring Boot | `4.1.x` |
| Java | `25 LTS` |
| JDK | Eclipse Temurin |
| Application Port | `8080` |
| Build Tool | Gradle |
| Build 방식 | Gradle Wrapper (`./gradlew`) |
| Build Artifact | Spring Boot JAR |
| Runtime User | non-root `app` |

Backend의 Spring Boot 실행 JAR 이름은 `app.jar`로 통일한다.

Backend Project 생성 후 `build.gradle`에는 다음 설정을 적용한다.

```
bootJar {
    archiveFileName = 'app.jar'
}
```

JAR 이름을 고정하는 이유는 `build/libs/*.jar`와 같이 여러 JAR를 포괄적으로 지정했을 때 의도하지 않은 JAR가 선택되는 문제를 방지하기 위해서다.

Dockerfile은 다음과 같이 작성한다.

```docker
# syntax=docker/dockerfile:1

# =========================================================
# 1. Build Stage
# =========================================================

FROM eclipse-temurin:25-jdk AS builder

WORKDIR /app

# Gradle Wrapper 복사 및 실행 권한 설정
COPY --chmod=0755 gradlew gradlew
COPY gradle/ gradle/

# 상대적으로 변경 빈도가 낮은 Build 설정 먼저 복사
COPY settings.gradle build.gradle ./

# 자주 변경되는 Source Code는 뒤쪽에 복사
COPY src/ src/

# Gradle Cache를 재사용하며 Spring Boot JAR 생성
RUN --mount=type=cache,target=/root/.gradle \
    ./gradlew bootJar --no-daemon

# =========================================================
# 2. Runtime Stage
# =========================================================

FROM eclipse-temurin:25 AS runtime

WORKDIR /app

# Application 전용 non-root 사용자 생성
RUN groupadd --system app \
    && useradd --system --gid app app

# Build Stage에서 생성된 JAR만 복사
COPY --from=builder --chown=app:app \
    /app/build/libs/app.jar app.jar

# Application을 non-root 사용자로 실행
USER app

# Spring Boot Application Port
EXPOSE 8080

# Application 실행
ENTRYPOINT ["java", "-jar", "app.jar"]
```

### 2.4 Build Stage

Build Stage에서는 Java 25 JDK Image를 사용한다.

```
FROM eclipse-temurin:25-jdk AS builder
```

Spring Boot Application을 Build하기 위해서는 Java Compiler가 필요하므로 JDK Image를 사용한다.

작업 Directory는 `/app`으로 통일한다.

```
WORKDIR /app
```

Gradle Wrapper를 먼저 복사한다.

```
COPY --chmod=0755 gradlew gradlew
COPY gradle/ gradle/
```

`COPY --chmod=0755`를 사용하면 파일을 복사하면서 동시에 실행 권한을 설정할 수 있다.

그 다음 상대적으로 변경 빈도가 낮은 Build 설정 파일을 복사한다.

```
COPY settings.gradle build.gradle ./
```

이후 자주 변경되는 Source Code를 복사한다.

```
COPY src/ src/
```

마지막으로 Spring Boot 실행 JAR를 생성한다.

```
RUN --mount=type=cache,target=/root/.gradle \
    ./gradlew bootJar --no-daemon
```

- `-mount=type=cache`를 사용하여 `/root/.gradle`의 Gradle Cache를 Docker Build 사이에서 재사용한다.

이를 통해 Docker Image를 반복 Build할 때 Gradle Dependency를 매번 처음부터 다운로드하는 비용을 줄일 수 있다.

Build 결과는 다음 위치에 생성된다.

```
/app/build/libs/app.jar
```

### 2.5 Runtime Stage

Runtime Stage에서는 Build Stage에서 만들어진 Application JAR만 사용한다.

```
FROM eclipse-temurin:25 AS runtime
```

작업 Directory는 동일하게 `/app`을 사용한다.

```
WORKDIR /app
```

#### non-root 사용자 생성

기본 Container Process를 root 사용자로 실행하지 않도록 Application 전용 사용자를 생성한다.

```
RUN groupadd --system app \
    && useradd --system --gid app app
```

Runtime Stage에는 Build Stage에서 생성된 `app.jar`만 복사한다.

```
COPY --from=builder --chown=app:app \
    /app/build/libs/app.jar app.jar
```

- `-chown=app:app`을 사용하여 JAR 파일의 소유자를 Application 사용자로 설정한다.

이후:

```
USER app
```

을 적용하여 Spring Boot Process가 root가 아닌 `app` 사용자 권한으로 실행되도록 한다.

이를 통해 Application에 문제가 발생했을 때 Container 내부에서 가질 수 있는 권한의 범위를 줄이고 최소 권한 원칙을 적용한다.

Runtime Stage의 최종 구성은 다음과 같다.

```
Java Runtime
+
app.jar
+
non-root app User
```

### 2.6 Application Port 및 실행

Backend Application은 `8080` Port를 사용한다.

```
EXPOSE 8080
```

`EXPOSE`는 실제 Host Port를 개방하는 설정이 아니다.

해당 Container에서 Application이 어떤 Port를 사용하는지 명시하는 역할을 한다.

실제 Need U V1에서는 Docker Compose에서 Host Network를 사용할 예정이므로 Spring Boot는 EC2의 `8080` Port에서 실행된다.

```
Nginx
↓
localhost:8080
↓
Spring Boot
```

Container 실행 시에는 다음 명령을 실행한다.

```
ENTRYPOINT ["java", "-jar", "app.jar"]
```

실제로는 다음 명령과 동일하다.

```
java -jar app.jar
```

### 2.7 Health Check 관리 위치

Backend의 정상 상태는 다음 Endpoint를 기준으로 확인한다.

```
GET /actuator/health
```

다만 Dockerfile에는 `HEALTHCHECK`를 직접 작성하지 않는다.

Need U에서는 Health Check 주기, Timeout, Retry 횟수와 같은 값이 **Image 자체의 속성보다는 V1 운영 환경의 정책**에 가깝다고 판단한다.

따라서 Health Check는 M2 Docker Compose에서 관리한다.

```
Dockerfile
→ Application 실행 규격

Docker Compose
→ Health Check 주기 / Timeout / Retry 관리
```

이를 통해 Health Check 설정이 Dockerfile과 Compose 두 곳에 중복되는 것을 방지한다.

### 2.8 JVM Resource 설정

JVM Heap 크기와 Container CPU / Memory Limit 역시 Dockerfile에서 고정하지 않는다.

예를 들어 다음과 같은 값:

```
-Xms
-Xmx
Memory Limit
CPU Limit
```

은 EC2 크기와 실제 Backend 부하에 따라 달라질 수 있다.

따라서 다음과 같이 역할을 구분한다.

```
Dockerfile
→ Application을 어떻게 실행할지 정의

Docker Compose
→ CPU / Memory / JVM Resource 설정
```

필요한 경우 Compose에서 `JAVA_TOOL_OPTIONS`를 통해 JVM 옵션을 전달한다.

### 2.9 `.dockerignore`

Dockerfile Layer Cache와 함께 Docker Build Context도 관리한다.

Project Root에 `.dockerignore`를 생성한다.

```
.git
.github

.gradle
build

.idea
.vscode

*.log

.env
.env.*

README.md
```

특히 다음 파일은 Build Context에 포함하지 않는다.

```
.env
.env.*
```

Production Secret이 Docker Build Context나 Image Layer에 포함되는 것을 방지하기 위해서다.

`.dockerignore`를 통해 다음 문제를 줄일 수 있다.

- 불필요한 파일의 Docker Build Context 포함
- Build Context 크기 증가
- Local Build 결과 포함
- IDE 설정 포함
- Secret 포함 위험

### 2.10 최종 구조

```
변경 빈도 낮음
        ↓
Java 25 Base Image
        ↓
WORKDIR
        ↓
Gradle Wrapper
        ↓
Build 설정
        ↓
src/
        ↓
Gradle Cache 활용
        ↓
bootJar
        ↓
변경 빈도 높음

            Build Stage
                 ↓
               app.jar
                 ↓
        JAR만 Runtime으로 복사
                 ↓
            Runtime Stage
                 ↓
      Java Runtime + app.jar
                 ↓
         non-root app User
                 ↓
               :8080
```

Need U Backend Dockerfile은 변경 빈도가 낮은 Build 관련 설정을 먼저 배치하고, 자주 변경되는 Source Code를 뒤쪽에 배치하여 Docker Layer Cache를 최대한 재사용한다.

또한 Multi-stage Build를 적용하여 Build 환경과 Runtime 환경을 분리하고, 최종 Image에는 실제 Application 실행에 필요한 Java Runtime과 `app.jar`만 포함한다.

추가적으로 Runtime Container는 non-root 사용자로 실행하여 최소 권한 원칙을 적용하고, Gradle Build Cache를 재사용하여 반복적인 Docker Image Build 시간을 줄인다.

Health Check와 JVM Resource Limit은 Docker Image 자체가 아닌 운영 환경에 따라 변경될 수 있는 값이므로 M2 Docker Compose에서 관리한다.

## 3. Runtime 환경변수 외부화

Docker Image에는 환경에 따라 달라지는 값이나 Secret을 포함하지 않는다.

예를 들어 Dockerfile에 다음과 같이 직접 작성하지 않는다.

```
ENV DB_PASSWORD=...
ENV KAKAO_CLIENT_SECRET=...
ENV LLM_API_KEY=...
ENV JWT_SECRET=...
```

Need U V1에서는 Production 환경변수를 EC2의 `.env` 파일에서 관리하고, Docker Compose가 이를 Backend Container에 전달한다.

```
EC2 .env
↓
Docker Compose
↓
Backend Container
↓
Spring Boot
```

V1 기본 환경변수는 다음과 같이 관리한다.

```
SPRING_PROFILES_ACTIVE=prod

DB_NAME=needu
DB_USERNAME=needu
DB_PASSWORD=

KAKAO_CLIENT_ID=
KAKAO_CLIENT_SECRET=

LLM_API_KEY=
JWT_SECRET=
```

따라서 Docker Image에는 다음 항목만 포함한다.

```
Java Runtime
+
Spring Boot Application JAR
```

반면 다음 값은 Image 외부에서 관리한다.

```
Production Secret
Environment-specific Configuration
JVM Resource Option
```

이를 통해 동일한 Docker Image를 Local, Test, Production 환경에서 재사용할 수 있다.

## 4. Local Docker Build 검증

Dockerfile 작성 후 Local 환경에서 Image가 정상적으로 Build되는지 확인한다.

### Build

```
docker build -t needu-backend:local .
```

Image 생성 여부를 확인한다.

```
docker images needu-backend
```

### Build 과정에서 함께 확인할 것

현재 Dockerfile에는 다음 요소가 포함되어 있으므로 Build 과정에서 정상 동작하는지 확인한다.

```
Java 25 Build Stage
↓
Gradle Wrapper 실행
↓
Gradle Cache Mount 사용
↓
bootJar 실행
↓
app.jar 생성
↓
Runtime Stage로 app.jar 복사
```

### 확인 항목

- Docker Build 성공
- `needu-backend:local` Image 생성
- `./gradlew bootJar` 정상 수행
- `/app/build/libs/app.jar` 생성
- Multi-stage Build 정상 수행
- Secret이 Build Context 또는 Image에 포함되지 않음

## 5. Local Container 실행 검증

Build된 Image를 직접 실행하여 Spring Boot Application이 정상적으로 시작되는지 확인한다.

예:

```
docker run --rm \
  -p 8080:8080 \
  --env-file .env.local \
  needu-backend:local
```

Local 검증에서는 Production `.env`를 사용하지 않고 별도의 `.env.local`을 사용한다.

```
.env.local
→ Local Test용 환경변수
```

실제 Backend가 Application 시작 과정에서 MySQL과 Redis 연결을 요구한다면 Local 테스트용 MySQL과 Redis도 함께 준비해야 한다.

실행 흐름은 다음과 같다.

```
Container 실행
↓
java -jar app.jar
↓
Spring Boot Startup
↓
8080 Port Listen
↓
/actuator/health 확인
```

Health Check:

```
curl http://localhost:8080/actuator/health
```

정상 응답 기준:

```
{
  "status": "UP"
}
```

### 확인 항목

- Container 정상 실행
- Spring Boot Startup 성공
- Port `8080` 정상
- `/actuator/health` HTTP `200`
- 환경변수 정상 주입
- MySQL 연결 정상
- Redis 연결 정상

### non-root 적용 시 추가 확인

Runtime Container를 `app` 사용자로 실행하는 경우 다음도 확인한다.

```
docker run --rm \
  --entrypoint id \
  needu-backend:local
```

Container가 root가 아닌 `app` 사용자 권한으로 실행되는지 확인한다.

## 6. Image 구성 확인

Multi-stage Build가 의도한 대로 적용되어 Runtime Image에 불필요한 Build 파일이 포함되지 않았는지 확인한다.

Image Layer:

```
docker history needu-backend:local
```

필요한 경우 Container 내부도 확인한다.

```
docker run --rm \
  --entrypoint sh \
  needu-backend:local
```

Runtime Image의 목표 구성은 다음과 같다.

```
Java Runtime
+
app.jar
+
Application 실행 사용자
```

확인 대상:

- Source Code가 Runtime Image에 포함되지 않았는지
- Gradle Wrapper가 Runtime Image에 포함되지 않았는지
- Gradle Cache가 Runtime Image에 포함되지 않았는지
- Build Tool이 Runtime Image에 포함되지 않았는지
- `.env` 등 Secret 파일이 포함되지 않았는지
- `app.jar`만 정상적으로 전달되었는지

단순히 Image 크기를 최소화하는 것이 목표가 아니라, **실제 Application 실행에 필요한 구성만 포함한 재현 가능한 Runtime Image를 만드는 것**을 기준으로 한다.

## 7. Git Commit SHA Tag 규칙

Production Backend Image에는 `latest` Tag를 사용하지 않는다.

Backend Image Tag는 Git Commit SHA를 사용한다.

```
Git Commit SHA
```

예:

```
needu-backend:a82f3c1
```

Local에서 Tag 규칙을 확인할 수 있다.

```
GIT_SHA=$(git rev-parse --short HEAD)

docker tag \
  needu-backend:local \
  needu-backend:$GIT_SHA
```

확인:

```
docker images needu-backend
```

Git Commit과 Docker Image를 동일한 SHA로 연결한다.

```
Git Commit
a82f3c1
↓
Docker Build
↓
needu-backend:a82f3c1
↓
ECR
↓
Production Deployment
```

이를 통해 현재 운영 중인 Backend가 어떤 Source Code로 Build된 Image인지 추적할 수 있다.

또한 Rollback 시 이전 Commit SHA Image를 그대로 다시 실행할 수 있다.

## 8. Backend Image Contract

M1에서는 Dockerfile뿐만 아니라 Docker Compose가 해당 Image를 정상적으로 실행할 수 있도록 실행 규격을 전달한다.

### Backend Image Contract

| 항목 | V1 기준 |
| --- | --- |
| Image Name | `needu-backend` |
| Java | `25 LTS` |
| JDK Distribution | Eclipse Temurin |
| Application JAR | `app.jar` |
| Application Port | `8080` |
| Profile | `prod` |
| Health Endpoint | `/actuator/health` |
| Health 성공 기준 | HTTP `200` / `UP` |
| Database | MySQL |
| DB 접근 | `localhost:3306` |
| Redis 접근 | `localhost:6379` |
| Runtime Secret | Image 외부에서 주입 |
| Production Tag | Git Commit SHA |
| Health Check 정책 | Docker Compose에서 관리 |
| JVM Resource | Docker Compose에서 관리 |
| Runtime User | non-root 적용 여부 최종 결정 후 반영 |

### M2에서 추가하는 영역

Dockerfile에서는 다음 항목을 고정하지 않는다.

```
Health Check Interval
Health Check Timeout
Health Check Retry
CPU Limit
Memory Limit
JVM Heap
Production Environment Variable 실제 값
```

이 값은 운영 환경에 따라 변경될 수 있으므로 Docker Compose에서 관리한다.

즉 역할은 다음과 같이 나눈다.

```
M1 Dockerfile
→ 어떤 Application Image를 만들 것인가

M2 Docker Compose
→ 해당 Image를 운영 환경에서 어떻게 실행할 것인가
```

## 9. CI/CD 인계사항

M1은 **동일한 Dockerfile로 재현 가능한 Backend Image를 Build하고 실행할 수 있는 상태까지 구성**한다.

Amazon ECR Repository 생성과 자동 Push Pipeline은 M3 CI/CD 또는 M4 IaC에서 구성한다.

M1에서 준비하는 흐름:

```
Dockerfile 완성
↓
Local Docker Build
↓
Local Container 실행
↓
Health Endpoint 확인
↓
Runtime Image 구성 확인
↓
Git Commit SHA Tag 규칙 검증
↓
M2 / M3에 Image Contract 전달
```

M3에서는 해당 Dockerfile을 그대로 사용한다.

```
main Merge
↓
GitHub Actions
↓
Docker Build
↓
Git Commit SHA Tag
↓
Amazon ECR Push
↓
CD
↓
EC2 Docker Compose
```

### Build 원칙

Local에서 사용한 Dockerfile과 CI에서 사용하는 Dockerfile을 분리하지 않는다.

```
Local
CI
Production
```

모두 동일한 Dockerfile을 사용하여 환경 차이로 인한 Build 문제를 줄인다.

### ECR 사전 검증

ECR Repository가 미리 생성되어 있다면 M1 과정에서 수동 Push / Pull을 한 번 검증할 수 있다.

다만 다음 작업은 M1의 필수 범위가 아니다.

```
ECR 생성
IAM Role 구성
GitHub Actions OIDC
자동 ECR Push
Production CD
```

해당 작업은 M3 / M4에서 진행한다.

## 10. M1 최종 완료 조건

M1은 다음 조건을 충족하면 완료한다.

### Backend 실행 규격

- Java `25 LTS`
- Eclipse Temurin 사용
- Spring Boot Port `8080`
- 운영 Profile `prod`
- 실행 JAR 이름 `app.jar`
- `/actuator/health` 사용
- Production Environment Variable 규칙 정의

### Dockerfile

- Multi-stage Build 적용
- Gradle Wrapper 사용
- 변경 빈도를 고려한 Layer 순서 적용
- Gradle Build Cache 적용
- Build Stage와 Runtime Stage 분리
- Runtime Image에 `app.jar`만 전달
- `.dockerignore` 작성
- Secret Image 포함 금지
- non-root 사용 여부 결정 및 반영

### Verification

- `docker build` 성공
- `needu-backend:local` 생성
- Container 실행 성공
- Spring Boot Startup 성공
- Port `8080` 정상
- `/actuator/health` 정상
- Environment Variable 주입 정상
- MySQL 연결 정상
- Redis 연결 정상
- Runtime Image에 불필요한 Build 파일이 없는지 확인

### Version

- `latest` 사용하지 않음
- Git Commit SHA Tag 규칙 적용

### Integration

- M2에 Backend Image Contract 전달
- M3에 Image Name / Tag 규칙 전달
- Health Check와 Resource Limit은 M2에서 관리하도록 역할 분리

## 11. M1 최종 산출물

M1 완료 후 Backend Repository에는 최소 다음 파일이 존재한다.

```
Backend Repository
├─ Dockerfile
├─ .dockerignore
├─ build.gradle
├─ settings.gradle
├─ gradlew
├─ gradle/
└─ src/
```

`build.gradle`에는 Spring Boot 실행 JAR 이름을 명확하게 하기 위해 다음 설정을 적용한다.

```
bootJar {
    archiveFileName = 'app.jar'
}
```

### Backend Image Contract

```
Image
needu-backend

Java
25 LTS

JDK
Eclipse Temurin

Artifact
app.jar

Port
8080

Profile
prod

Health
/actuator/health

Database
localhost:3306

Redis
localhost:6379

Runtime Secret
EC2 .env → Docker Compose → Backend

Tag
Git Commit SHA
```

### M1과 이후 단계 관계

```
M1
Docker Image 규격 완성
↓
M2
Docker Compose 실행 환경 구성
↓
M3
CI/CD를 통해 Image Build / ECR / Deploy 자동화
↓
M4
AWS Infrastructure 구성
```

최종적으로 M1은 단순히 Spring Boot Application을 Docker로 한 번 실행해보는 단계가 아니다.

M2 Docker Compose와 M3 CI/CD에서 동일하게 사용할 수 있도록:

```
Build 방식
Runtime 구성
실행 Port
Application JAR
Environment Variable 방식
Image Tag
Health Endpoint
```

를 포함한 Backend Docker Image의 공통 실행 규격을 완성하는 단계로 정의한다.