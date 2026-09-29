# Need U V1 SLI/SLO 설계

## 목차

1. [설계 목적 및 범위](#1-설계-목적-및-범위)
2. [SLI 선정 및 선정 이유](#2-sli-선정-및-선정-이유)
3. [SLO 및 수치 선정 근거](#3-slo-및-수치-선정-근거)
4. [인프라 및 DB 운영 지표](#4-인프라-및-db-운영-지표)
5. [SLO 측정 및 검증](#5-slo-측정-및-검증)

---

# 1. 설계 목적 및 범위

## 1.1 설계 목적

SLI(Service Level Indicator)는 실제 서비스 수준을 측정하기 위한 지표이고, SLO(Service Level Objective)는 해당 SLI가 만족해야 하는 목표값이다.

Need U에서는 서버나 컨테이너가 실행 중인지 확인하는 것보다 **사용자가 실제로 서비스를 정상적으로 이용할 수 있는지**를 기준으로 서비스 품질을 판단한다.

Google SRE에서는 SLO를 설계할 때 측정하기 쉬운 인프라 지표부터 선택하는 것이 아니라, 사용자가 서비스에서 달성하려는 목표와 Critical User Journey를 먼저 정의하고 이를 기준으로 SLI를 선정하는 방법을 제시한다.

Need U에서도 이를 바탕으로 실제 사용자 흐름에서 발생할 수 있는 **실패와 지연**을 중심으로 SLI를 선정한다.

> **근거**
> - [Google SRE Workbook - Implementing SLOs](https://sre.google/workbook/implementing-slos/)

---

## 1.2 V1 아키텍처

현재 Need U V1은 하나의 `t3.medium` EC2에서 운영된다.

```text
User
 ↓
Nginx
 ├─ Next.js
 │
 └─ Spring Boot
      ├─ MySQL
      │
      └─ FastAPI
           ├─ PostgreSQL (needu_vector)
           ├─ Redis
           └─ External AI
```

단, 모든 AI 요청이 PostgreSQL, Redis, External AI를 모두 사용하는 것은 아니며 API의 역할에 따라 필요한 의존성이 달라진다.

현재 V1의 주요 특징은 다음과 같다.

- Single EC2
- Single AZ
- Load Balancer 없음
- 애플리케이션 이중화 없음
- Nginx는 EC2 Host에서 동작
- Next.js / Spring Boot / FastAPI / Redis는 Docker 기반
- MySQL은 EC2 Host에서 동작하며 Spring Boot의 데이터 저장소로 사용
- PostgreSQL `needu_vector`는 EC2 Host에서 동작하며 AI 측 데이터 경로에서 사용
- AI 기능은 External AI 의존성을 포함

하나의 EC2에 여러 구성 요소가 함께 존재하므로 특정 계층의 자원 사용 증가가 다른 구성 요소의 성능에도 영향을 줄 수 있다.

또한 일반 Backend와 AI 요청은 요청 경로와 의존성이 다르므로 성공률과 응답 지연을 분리하여 관리한다.

---

## 1.3 Need U의 Critical User Journey

Need U의 주요 사용자 흐름은 다음과 같다.

```text
Need U 접속
    ↓
로그인
    ↓
사용자 / 친구 정보 조회
    ↓
AI 대화
    ↓
취향 분석
    ↓
분석 결과 확정
    ↓
개인화 추천 생성 및 저장
    ↓
추천 결과 조회
    ↓
상품 확인
```

Need U에서 중요한 것은 각각의 서버가 단순히 실행 중인 상태가 아니라, 사용자가 위 흐름을 실제로 수행할 수 있는 상태이다.

이를 현재 V1의 처리 경로와 연결하면 다음과 같다.

| 사용자 행동 | 주요 처리 경로 | 사용자에게 발생할 수 있는 문제 |
| --- | --- | --- |
| 서비스 접속 / 화면 이동 | Nginx → Next.js | 서비스 또는 페이지 접근 실패, 페이지 응답 지연 |
| 사용자 / 친구 정보 조회 | Nginx → Spring Boot → MySQL | 조회 실패 또는 응답 지연 |
| AI 대화 | Spring Boot → FastAPI → External AI 등 | 대화 실패 또는 긴 대기시간 |
| 취향 분석 / 분석 확정 | Spring Boot → FastAPI → AI 관련 데이터 경로 | 분석 실패 또는 처리 지연 |
| 추천 결과 저장 / 조회 | Spring Boot → MySQL | 추천 결과 저장·조회 실패 또는 지연 |
| AI 측 상품 / 벡터 데이터 처리 | FastAPI → PostgreSQL | AI 관련 데이터 조회 및 처리 지연 |

따라서 Need U의 SLI는 다음 질문에 답할 수 있도록 설계한다.

```text
서비스 자체에 접근할 수 있는가?
→ 서비스 도달 가능성

각 기능 화면에 정상적으로 진입할 수 있는가?
→ 페이지 성공률

화면에 진입하기까지 과도하게 기다리지 않는가?
→ 페이지 응답 지연

일반 기능이 정상적으로 처리되는가?
→ Backend API 성공률

일반 기능의 처리가 지나치게 느리지 않은가?
→ Backend API 응답 지연

AI 기반 핵심 기능을 정상적으로 이용할 수 있는가?
→ AI API 성공률

AI 대화 과정에서 과도한 대기시간이 발생하지 않는가?
→ AI API 응답 지연
```

---

# 2. SLI 선정 및 선정 이유

## 2.1 서비스 도달 가능성

### SLI

```text
정상적으로 서비스에 접근 가능한 측정 구간
────────────────────────────
전체 측정 구간
```

### 선정 이유

Need U V1은 하나의 EC2에 서비스 구성 요소가 집중되어 있다.

```text
EC2
├─ Nginx
├─ Next.js
├─ Spring Boot
├─ FastAPI
├─ Redis
├─ MySQL
└─ PostgreSQL
```

현재 Load Balancer나 Failover 인스턴스가 존재하지 않기 때문에 EC2 또는 서비스 진입점에 문제가 발생하면 사용자는 로그인, AI 대화, 추천 조회 등 이후 기능에 도달하기 전에 Need U 자체에 접근할 수 없게 된다.

또한 다음 두 상태는 동일하지 않다.

```text
EC2 Instance = Running
        ≠
사용자가 Need U에 접근 가능
```

EC2가 실행 중이어도 Nginx가 요청을 정상적으로 전달하지 못하거나 애플리케이션 프로세스에 문제가 발생하면 사용자는 서비스를 정상적으로 이용할 수 없다.

따라서 AWS EC2 상태 자체가 아니라 **사용자가 실제 서비스 Endpoint에 접근 가능한지**를 별도의 SLI로 측정한다.

```text
EC2 장애
Nginx 장애
서비스 프로세스 장애
네트워크 / 라우팅 문제
        ↓
Need U 진입 불가
        ↓
서비스 도달 가능성 감소
```

즉, 서비스 도달 가능성은 **Need U의 Critical User Journey 자체를 시작할 수 있는 상태인지 확인하기 위한 가장 상위 수준의 SLI**이다.

---

## 2.2 페이지 성공률

### SLI

```text
정상적으로 처리된 유효 Page Request
────────────────────────────
전체 유효 Page Request
```

### 선정 이유

Need U 사용자는 Spring Boot API를 직접 호출해서 서비스를 이용하는 것이 아니라 Next.js가 제공하는 화면을 통해 로그인하고, AI 대화 화면에 진입하고, 추천 결과와 상품 정보를 확인한다.

따라서 다음과 같은 상태가 발생할 수 있다.

```text
Spring Boot = 정상
MySQL       = 정상

하지만

Nginx → Next.js 요청 실패
        ↓
사용자는 화면에 진입하지 못함
        ↓
실질적으로 기능 사용 불가
```

Backend API 성공률만 측정하면 이러한 페이지 계층의 장애를 발견하기 어렵다.

특히 V1에서는 Next.js와 Spring Boot가 동일한 EC2에 존재하지만 서로 다른 애플리케이션 프로세스와 요청 경로를 사용한다.

따라서 Backend API가 정상이라고 해서 페이지 요청도 정상이라고 판단할 수 없다.

페이지 성공률은 **사용자가 Need U의 각 기능 화면까지 정상적으로 진입할 수 있는지를 확인하기 위해 별도로 측정한다.**

---

## 2.3 페이지 응답 지연

### SLI

```text
Page HTTP Response Time
- p75
```

### 선정 이유

Need U의 핵심 기능은 사용자가 여러 화면과 기능을 순차적으로 이용하면서 진행된다.

```text
서비스 진입
    ↓
로그인
    ↓
AI 대화 화면
    ↓
취향 분석
    ↓
추천 결과
    ↓
친구 / 추천 정보 조회
    ↓
상품 확인
```

따라서 사용자는 Backend API 응답시간만 경험하는 것이 아니라 **각 기능을 이용하기 위해 Next.js가 제공하는 화면에 진입하는 시간부터 대기시간을 경험한다.**

또한 현재 V1에서는 Next.js, Spring Boot, FastAPI 등이 동일한 `t3.medium` EC2의 CPU와 Memory를 공유한다.

부하가 증가했을 때 Backend와 Page 계층의 성능이 반드시 동일하게 변화한다고 볼 수 없다.

다음과 같은 상태가 가능하다.

```text
Spring Boot API
SLO 만족

하지만

Next.js 처리 지연 증가
        ↓
Page Latency 증가
        ↓
사용자는 화면 진입이 느리다고 경험
```

Backend API Latency만 측정하면 Next.js 측에서 발생하는 성능 저하를 확인하기 어렵다.

반대 상황도 가능하다.

```text
Page Latency 정상
        ↓
화면 진입은 빠름

Backend API Latency 증가
        ↓
화면 진입 이후
추천 / 친구 정보 등의 표시가 느림
```

따라서 Need U에서는 두 구간을 분리한다.

| 측정 대상 | 확인하려는 사용자 경험 |
| --- | --- |
| Page Latency | 사용자가 각 기능 화면에 진입할 때 발생하는 서버 측 응답 지연 |
| Backend API Latency | 데이터 조회 및 비즈니스 로직 수행 시 발생하는 응답 지연 |

즉, Page Latency를 별도로 측정하는 목적은 단순히 페이지가 빠른지 확인하기 위한 것이 아니다.

**Need U에서 사용자가 경험하는 지연이 Next.js 계층에서 발생하는지, Spring Boot/MySQL 계층에서 발생하는지를 구분하고 어느 구간에서 성능 저하가 시작되는지 확인하기 위해 측정한다.**

단, 여기서 측정하는 Page Latency는 Nginx/Next.js의 HTTP 응답시간이다.

JavaScript 실행, Hydration, 이미지 로딩, LCP 등 브라우저 내부의 실제 렌더링 시간까지 포함하는 지표는 아니므로 Client Rendering Performance와는 구분한다.

---

## 2.4 Backend API 성공률

### SLI

```text
정상적으로 처리된 유효 Backend Request
────────────────────────────────
전체 유효 Backend Request
```

서버 Reliability 관점에서는 다음을 실패로 판단한다.

```text
5xx
Timeout
Connection Failure
```

인증 실패나 잘못된 사용자 입력 등으로 발생한 `4xx`는 Backend 장애와 구분하여 별도로 관측한다.

### 선정 이유

Need U의 사용자 정보, 친구 정보, 추천 결과, 상품 관련 정보 등의 주요 기능은 Spring Boot가 비즈니스 로직을 처리하고 MySQL에서 데이터를 읽거나 저장한다.

일반 Backend의 주요 요청 경로는 다음과 같다.

```text
User
 ↓
Nginx
 ↓
Spring Boot
 ↓
MySQL
```

Spring Boot의 `/actuator/health`가 정상이라고 하더라도 실제 사용자 API가 정상이라는 것을 보장하지 않는다.

```text
Spring Boot 실행 중
        ↓
MySQL Connection 문제
Query 실패
Transaction 실패
비즈니스 로직 예외
        ↓
실제 사용자 API 실패
```

Need U에서 중요한 것은 Spring Boot 프로세스가 살아 있는지가 아니라 **사용자가 친구 정보, 추천 결과, 상품 정보 등의 실제 기능을 정상적으로 사용할 수 있는지**이다.

따라서 Backend API 성공률은 Health Check와 별도로 실제 사용자 API 요청을 대상으로 측정한다.

또한 이후 부하 테스트에서는 RPS가 증가할 때 Backend API 성공률이 SLO 아래로 떨어지는 시점을 확인함으로써 **현재 V1이 정상적인 기능 제공을 유지할 수 있는 트래픽 범위**를 판단한다.

---

## 2.5 Backend API 응답 지연

### SLI

```text
Backend API Response Time
- p95
- p99
```

### 선정 이유

Need U의 일반 Backend 기능은 단순한 정적 응답이 아니라 Spring Boot의 비즈니스 로직과 MySQL 조회/저장을 포함한다.

사용자는 서비스 이용 과정에서 사용자 정보, 친구 정보, 추천 결과, 상품 정보 등을 필요에 따라 연속적으로 조회한다.

따라서 각 API가 모두 성공하더라도 개별 응답시간이 증가하면 사용자가 하나의 기능 흐름을 완료하는 데 필요한 전체 대기시간도 증가한다.

```text
사용자 요청
    ↓
Spring Boot 처리
    ↓
MySQL 조회 / 저장
    ↓
응답

처리시간 증가
    ↓
Backend API Latency 증가
    ↓
사용자 대기시간 증가
```

또한 현재 V1은 하나의 `t3.medium` EC2에서 Spring Boot와 MySQL뿐 아니라 Next.js, FastAPI, PostgreSQL, Redis 등이 자원을 공유한다.

따라서 부하가 증가하면 다음과 같은 흐름으로 성능 저하가 발생할 수 있다.

```text
RPS 증가
    ↓
Spring Boot Thread / JVM 부하 증가

또는

MySQL Connection / Query 부하 증가

또는

EC2 CPU / Memory 자원 경쟁 증가
    ↓
Backend API Latency 증가
    ↓
더 높은 부하에서
Timeout / 5xx 증가
```

즉, 성공률만 측정하면 **요청이 아직 실패하지 않았지만 이미 성능 저하가 시작된 상태**를 놓칠 수 있다.

따라서 Backend API Latency는 다음 두 가지 목적으로 사용한다.

1. 사용자가 추천, 친구, 상품 등의 기능을 사용할 때 경험하는 대기시간을 관리한다.
2. 부하 테스트에서 오류가 본격적으로 발생하기 전에 현재 V1의 성능 저하가 시작되는 지점을 찾는다.

평균값만 사용하면 일부 매우 느린 요청이 가려질 수 있으므로 `p95`와 `p99`를 함께 측정한다.

```text
p95
→ 대부분의 Backend 요청이 만족해야 하는 응답시간

p99
→ 일부 느린 요청에서 발생하는 Tail Latency
```

Google SRE에서도 일반적인 요청뿐 아니라 느린 Tail 요청의 사용자 경험을 확인할 수 있도록 여러 Latency Threshold를 사용하는 방법을 제시한다.

> **근거**
> - [Google SRE Workbook - Implementing SLOs](https://sre.google/workbook/implementing-slos/)

---

## 2.6 AI API 성공률

### SLI

```text
정상적으로 완료된 유효 AI Request
────────────────────────────
전체 유효 AI Request
```

### 선정 이유

AI 대화와 취향 분석은 Need U에서 단순한 부가 기능이 아니라 **사용자의 취향을 파악하고 개인화된 선물 추천으로 연결하기 위한 핵심 사용자 흐름**에 포함된다.

```text
AI 대화
    ↓
취향 분석
    ↓
분석 결과 확정
    ↓
개인화 추천
```

따라서 AI 요청이 실패하면 하나의 API 요청 실패로 끝나는 것이 아니라 추천 결과를 얻기 위한 이후 사용자 흐름 자체가 중단될 수 있다.

또한 AI 요청은 일반 Backend보다 추가적인 의존성을 가진다.

```text
Spring Boot
    ↓
FastAPI
    ├─ PostgreSQL
    ├─ Redis
    └─ External AI
```

단, API 종류에 따라 실제로 사용하는 의존성은 다르다.

따라서 Spring Boot와 MySQL이 정상이어도 FastAPI 또는 External AI 등 AI 경로에 문제가 발생하면 AI 기능은 실패할 수 있다.

일반 Backend와 AI 성공률을 하나로 합치면 다음과 같은 상황에서 AI 기능 장애의 영향이 희석될 수 있다.

```text
일반 Backend 요청 = 정상
        +
AI 요청 = 지속적인 실패
        ↓
전체 API 성공률로만 집계
        ↓
AI 핵심 기능의 장애가 명확하게 드러나지 않음
```

따라서 AI API 성공률은 일반 Backend 성공률과 분리하여 **AI 대화 → 취향 분석 → 추천으로 이어지는 Need U의 핵심 흐름이 실제로 완료 가능한 상태인지** 확인한다.

---

## 2.7 AI API 응답 지연

### SLI

```text
AI API Response Time
```

일반 Backend와 별도의 Latency Distribution으로 관리한다.

### 선정 이유

AI 기능에서는 성공 여부뿐 아니라 **사용자가 AI의 응답을 기다리는 시간 자체가 사용자 흐름의 일부**이다.

Need U의 AI 대화는 한 번의 요청으로 끝나는 것이 아니라 사용자가 여러 차례 대화를 진행한 뒤 취향 분석과 추천 단계로 이어진다.

```text
대화 요청
 ↓
AI 응답
 ↓
추가 대화
 ↓
AI 응답
 ↓
취향 분석
 ↓
추천
```

따라서 AI 요청 하나의 응답시간이 증가하면 여러 번의 대화 과정에서 지연이 누적되어 사용자가 추천 결과까지 도달하는 전체 시간도 증가한다.

또한 AI 요청에는 일반 Backend에는 없는 추가 의존성이 존재한다.

```text
일반 Backend
Spring Boot → MySQL

AI
Spring Boot
    → FastAPI
        → AI 요청에 따른
          PostgreSQL / Redis / External AI
```

따라서 AI 요청이 느려졌을 때 일반 Backend API와 동일한 원인이라고 판단할 수 없다.

```text
Backend Latency 정상
        +
AI Latency 증가
        ↓
FastAPI / External AI /
AI 측 데이터 경로 확인 필요
```

AI Latency를 일반 Backend Latency와 합치면 External AI의 응답시간 변화 때문에 Spring Boot + MySQL 자체의 성능 상태를 잘못 판단할 수도 있다.

따라서 AI 응답 지연을 별도 SLI로 관리하여 **AI 대화 과정의 사용자 대기시간과 일반 Backend의 성능을 분리하여 확인한다.**

---

## 2.8 SLI 선정 결과

| SLI | Need U에서 확인하려는 것 |
| --- | --- |
| 서비스 도달 가능성 | 사용자가 Need U의 Critical User Journey 자체를 시작할 수 있는가 |
| 페이지 성공률 | 사용자가 각 기능 화면까지 정상적으로 진입할 수 있는가 |
| 페이지 응답 지연 | Next.js 계층에서 사용자 진입 지연이 발생하고 있지 않은가 |
| Backend API 성공률 | 사용자·친구·추천·상품 등의 일반 기능이 정상적으로 수행되는가 |
| Backend API 응답 지연 | Spring Boot/MySQL 기반 기능에서 사용자가 과도하게 기다리지 않는가 |
| AI API 성공률 | AI 대화 → 취향 분석 → 추천으로 이어지는 흐름이 중단되지 않는가 |
| AI API 응답 지연 | AI 대화 과정에서 과도한 대기시간이 발생하지 않는가 |

전체 관계는 다음과 같다.

```text
Need U Critical User Journey
        ↓
사용자가 실제로 경험하는 실패 / 지연
        ↓
SLI
        ↓
SLO
        ↓
부하 테스트
        ↓
SLO 위반 시점 확인
        ↓
EC2 / Spring Boot / MySQL /
FastAPI / PostgreSQL / Redis
운영 지표를 통한 원인 분석
```

---

# 3. SLO 및 수치 선정 근거

## 3.1 Need U V1 초기 SLO

| 영역 | SLI | SLO |
| --- | --- | --- |
| 서비스 | 도달 가능성 | **≥ 99.0%** |
| Page | 성공률 | **≥ 99.0%** |
| Page | 응답 지연 | **p75 ≤ 800ms** |
| Backend | 성공률 | **≥ 99.0%** |
| Backend | 응답 지연 | **p95 ≤ 500ms** |
| Backend | Tail Latency | **p99 ≤ 1,000ms** |
| AI | 성공률 | **≥ 99.0%** |
| AI | 응답 지연 | **일반 Backend와 분리 측정** |
| 평가 기간 | Rolling Window | **28일** |

SLO 수치는 외부 Benchmark를 그대로 복사하지 않고 다음 과정을 통해 설정한다.

```text
외부 SRE / 성능 Benchmark
        +
Need U V1 아키텍처
        +
Need U의 Critical User Journey
        ↓
Need U V1 초기 SLO
```

---

## 3.2 평가 기간: 28일 Rolling Window

Need U에서는 SLO 평가 기간으로 **최근 28일 Rolling Window**를 사용한다.

Google SRE Workbook에서는 Rolling Window 방식의 SLO 평가 기간을 설명하며, 정수 주 단위의 기간은 각 평가 구간에 동일한 수의 주말을 포함할 수 있다는 장점이 있다.

Need U에서는 이를 참고하여 다음과 같이 설정한다.

```text
28일 = 4주
```

V1은 아직 서비스 규모가 크지 않기 때문에 너무 짧은 기간을 사용하면 적은 요청이나 일시적인 장애가 SLO 값에 크게 반영될 수 있다.

반대로 너무 긴 기간을 사용하면 최근 배포나 운영 변경에 따른 품질 변화가 늦게 반영될 수 있다.

따라서 4주 단위로 최근 서비스 품질을 지속적으로 평가하기 위해 28일 Rolling Window를 사용한다.

> **근거**
> - [Google SRE Workbook - Implementing SLOs](https://sre.google/workbook/implementing-slos/)

---

## 3.3 성공률: 99.0%

### SLO

```text
서비스 도달 가능성 ≥ 99.0%
Page 성공률        ≥ 99.0%
Backend 성공률     ≥ 99.0%
AI 성공률          ≥ 99.0%
```

Google SRE Workbook의 HTTP Server SLO 예제에서는 **99% Availability**를 실제 SLO 사례로 사용한다.

> **근거**
> - [Google SRE Workbook - SLO Document](https://sre.google/workbook/slo-document/)

단, `99%`가 모든 서비스에 적용되는 절대적인 업계 표준이라는 의미는 아니다.

Need U V1은 현재 다음과 같은 구조이다.

```text
Single EC2
Single AZ
Load Balancer 없음
Failover 없음
```

AWS의 EC2 SLA에서 Single EC2 Instance에 대한 Instance-Level SLA는 **99.5%**이다.

> **근거**
> - [AWS - Compute Service Level Agreement](https://aws.amazon.com/compute/sla/)

AWS의 99.5%는 EC2 인스턴스 자체에 대한 SLA이며 해당 인스턴스 위에서 동작하는 Nginx, Next.js, Spring Boot, FastAPI, DB 등을 포함한 Need U 전체 서비스의 가용성을 보장하는 값은 아니다.

Need U V1은 애플리케이션 및 데이터베이스 계층에서도 Failover 구조가 존재하지 않는다.

따라서 Google SRE의 99% Availability 사례와 현재 V1의 단일 장애점 구조를 참고하여 **99.0%를 초기 Reliability SLO로 설정한다.**

```text
Google SRE
99% Availability SLO 사례
        +
Need U
Single EC2 / Single AZ / No Failover
        ↓
초기 Reliability SLO
99.0%
```

### Error Budget

28일 동안 99%의 시간 기반 SLO를 적용하면 다음과 같다.

```text
28일
= 40,320분

Error Budget
= 40,320 × 0.01
= 403.2분

≈ 6시간 43분
```

따라서 서비스 도달 가능성을 시간 기준으로 평가할 경우 28일 동안 약 **6시간 43분**의 Error Budget을 가진다.

요청 기반 성공률의 경우에는 전체 요청 중 **1%의 실패 요청**이 Error Budget에 해당한다.

시간 기반 Error Budget과 요청 기반 Error Budget은 동일한 개념으로 계산하지 않고 각각의 SLI 기준에 맞게 계산한다.

---

## 3.4 페이지 응답시간: p75 ≤ 800ms

### SLO

```text
75% of Page Requests ≤ 800ms
```

web.dev에서는 TTFB(Time to First Byte)에 대해 대부분의 사이트가 **0.8초 이하**를 목표로 할 것을 rough guide로 제시하며, 사용자 경험 평가는 **75번째 Percentile**을 기준으로 판단한다.

> **근거**
> - [web.dev - Time to First Byte (TTFB)](https://web.dev/articles/ttfb)

Need U에서는 사용자가 로그인, AI 대화, 추천 결과 등의 각 기능 화면에 진입할 때 발생하는 페이지 응답 지연을 관리해야 한다.

따라서 web.dev의 외부 기준을 참고하여 초기 Page Latency SLO를 다음과 같이 설정한다.

```text
p75 ≤ 800ms
```

단, web.dev의 TTFB와 Need U에서 k6 또는 서버 측에서 측정하는 전체 HTTP Request Duration은 측정 범위가 완전히 동일하지 않다.

따라서 `800ms`를 브라우저 TTFB와 서버 HTTP 응답시간이 동일하다는 의미로 사용하지 않고 **페이지 응답 성능을 판단하기 위한 외부 Benchmark**로 활용한다.

---

## 3.5 Backend API 응답시간: p95 ≤ 500ms

### SLO

```text
95% of Backend API Requests ≤ 500ms
```

Google Cloud의 공식 Request-based Latency SLO 예제에서는 다음과 같은 목표를 사용한다.

```text
98% of Requests < 500ms
```

> **근거**
> - [Google Cloud - Using logs-based metrics for SLOs](https://docs.cloud.google.com/stackdriver/docs/solutions/slo-monitoring/sli-metrics/logs-based-metrics)

즉, `500ms`는 실제 Google Cloud의 공식 SLO 예제에서 사용되는 Latency Threshold이다.

단, Google Cloud 예제는 정확히 `98% < 500ms`이며 Google이 일반 Backend API에 `p95 ≤ 500ms`를 표준으로 권장한다는 의미는 아니다.

Need U V1에서는 다음 특성을 함께 고려한다.

```text
Spring Boot 비즈니스 로직
        +
MySQL 조회 / 저장
        +
Single t3.medium에서 다른 구성 요소와 자원 공유
```

따라서 Google Cloud의 `500ms` Threshold를 외부 Benchmark로 참고하되 현재 V1 구조에서 대부분의 일반 Backend 요청이 만족해야 할 초기 목표로 다음을 설정한다.

```text
p95 ≤ 500ms
```

즉,

```text
Google Cloud 공식 사례
98% < 500ms
        +
Need U V1
Single EC2 / Shared Resource
        ↓
Need U 초기 Backend SLO
p95 ≤ 500ms
```

로 설정한다.

---

## 3.6 Backend Tail Latency: p99 ≤ 1,000ms

### SLO

```text
99% of Backend API Requests ≤ 1,000ms
```

Google SRE Workbook의 실제 HTTP Server SLO 예제에서는 두 단계의 Latency 목표를 사용한다.

```text
90% of Requests < 200ms
99% of Requests < 1,000ms
```

> **근거**
> - [Google SRE Workbook - SLO Document](https://sre.google/workbook/slo-document/)

Need U에서는 이 중 `99% < 1,000ms`를 Tail Latency를 관리하기 위한 외부 Benchmark로 참고한다.

Backend API의 응답시간을 다음 두 단계로 관리한다.

```text
p95 ≤ 500ms
→ 대부분의 Backend 요청 성능 관리

p99 ≤ 1,000ms
→ 일부 느린 요청의 Tail Latency 관리
```

현재 V1은 여러 구성 요소가 하나의 EC2 자원을 공유하므로 평균적인 API 응답시간이 유지되더라도 특정 요청에서 CPU Scheduling, JVM GC, DB Query 지연 등의 영향으로 Tail Latency가 먼저 증가할 수 있다.

따라서 p95뿐 아니라 p99를 함께 관리하여 **일부 사용자에게만 발생하는 심한 지연을 놓치지 않도록 한다.**

---

## 3.7 AI 성공률: 99.0%

### SLO

```text
AI API 성공률 ≥ 99.0%
```

AI 기능은 Need U의 취향 분석과 개인화 추천으로 연결되는 핵심 사용자 흐름이므로 일반 Backend와 별도의 성공률을 관리한다.

초기 Reliability 목표는 일반 Backend와 동일하게 `99.0%`로 설정한다.

Google SRE Workbook의 HTTP Server Availability SLO 사례에서 사용하는 99%를 외부 참고값으로 사용한다.

> **근거**
> - [Google SRE Workbook - SLO Document](https://sre.google/workbook/slo-document/)

AI 요청은 일반 Backend보다 추가적인 의존성을 가지므로 일반 Backend의 성공률과 합산하지 않는다.

```text
일반 Backend 성공률 ≥ 99%
AI 성공률          ≥ 99%
```

두 값을 각각 관리함으로써 일반 기능이 정상이어도 AI 핵심 기능에서 장애가 지속되는 상황을 별도로 확인한다.

---

## 3.8 AI 응답시간

일반 Backend에 적용한 다음 SLO를 AI 요청에 그대로 적용하지 않는다.

```text
p95 ≤ 500ms
p99 ≤ 1,000ms
```

AI 요청에는 FastAPI뿐 아니라 요청에 따라 PostgreSQL, Redis, External AI 등의 추가 의존성이 포함되며 특히 External AI의 응답시간은 Need U 내부 Backend와 다른 특성을 가진다.

따라서 일반 Backend와 동일한 Threshold로 평가하면 외부 AI의 Latency가 Need U의 Spring Boot/MySQL 성능 평가에 섞이게 된다.

AI 응답시간은 다음과 같이 별도의 Latency Distribution으로 관리한다.

```text
AI Response Time
- p50
- p95
- p99
```

이를 통해 일반 Backend와 AI 요청의 성능을 분리하여 분석한다.

---

# 4. 인프라 및 DB 운영 지표

CPU, Memory, DB Connection 등의 자원 지표는 사용자가 직접 경험하는 서비스 수준이 아니므로 SLO로 정의하지 않는다.

사용자는 다음을 직접 경험한다.

```text
요청이 성공했는가?
응답이 빨랐는가?
```

사용자는 다음을 직접 경험하지 않는다.

```text
CPU가 70%였는가?
MySQL Connection이 50개였는가?
Heap이 800MB였는가?
```

따라서 CPU, Memory, DB 지표는 **SLI/SLO가 악화됐을 때 원인을 찾기 위한 운영 지표**로 사용한다.

---

## 4.1 현재 V1 Baseline

현재 운영 서버에서 확인한 특정 시점의 상태는 다음과 같다.

| 구분 | 지표 | 측정값 |
| --- | --- | ---: |
| EC2 | CPU 사용률 | **약 9.7%** |
| EC2 | CPU Idle | **90.3%** |
| EC2 | Available Memory | **약 1.0 GiB** |
| EC2 | Swap | **0** |
| Backend | Memory | **약 1.10 GiB** |
| Frontend | Memory | **약 124.5 MiB** |
| AI | Memory | **약 60 MiB** |
| Redis | Memory | **약 3.7 MiB** |
| MySQL | Connections | **11 / 151** |
| MySQL | Running Threads | **2** |
| PostgreSQL | Server Connections | **9 / 100** |
| PostgreSQL | `needu_vector` Backends | **1** |
| PostgreSQL | Lock Wait | **0** |
| PostgreSQL | DB Size | **191 MB** |
| PostgreSQL | Buffer Cache Hit Ratio | **약 99.95%** |

위 값은 특정 시점에서 측정한 Snapshot이므로 장기간 평균 사용률로 해석하지 않는다.

다만 측정 당시에는 CPU, MySQL Connection, PostgreSQL Connection 또는 Lock이 이미 포화된 상태라는 징후는 확인되지 않았다.

---

## 4.2 EC2

다음 지표를 관측한다.

```text
CPU Usage
Load Average
Memory Usage
Available Memory
Disk Usage
```

Need U는 하나의 `t3.medium`에 여러 구성 요소가 함께 존재하므로 특정 애플리케이션의 자원 사용 증가가 다른 구성 요소의 성능에도 영향을 줄 수 있다.

특히 현재 Swap이 없기 때문에 부하 테스트에서 Memory 사용량도 함께 관측한다.

```text
RPS 증가
    ↓
CPU / Memory 사용 증가
    ↓
Next.js / Spring Boot / FastAPI 자원 경쟁
    ↓
Page / Backend / AI Latency 변화
```

---

## 4.3 Spring Boot

Backend SLO가 악화될 경우 다음 지표를 확인한다.

```text
CPU
Memory
JVM Heap
GC
Thread
```

이를 Backend API Latency와 함께 비교한다.

```text
RPS 증가
    ↓
Backend p95 / p99 증가
        +
JVM Heap / GC / CPU 증가
        ↓
Spring Boot 측 병목 가능성 확인
```

---

## 4.4 MySQL

MySQL은 Spring Boot 일반 Backend의 주요 데이터 저장소이므로 Backend SLO 악화 시 다음 지표를 확인한다.

```text
Threads_connected
Threads_running
Connection Usage
Query Latency
Lock
```

현재 측정값은 다음과 같다.

```text
Threads_connected = 11
Threads_running   = 2
max_connections   = 151
```

따라서 측정 당시에는 Connection 고갈 상태가 아니었다.

현재 다음 설정도 확인되었다.

```text
Slow_queries    = 0
slow_query_log  = OFF
long_query_time = 10s
```

`Slow_queries=0`이지만 Slow Query Log가 비활성화되어 있고 Threshold도 10초이므로 이를 수백 ms 수준의 쿼리 성능이 정상이라는 근거로 사용하지 않는다.

부하 테스트에서는 Backend API Latency와 MySQL 지표를 함께 비교하여 다음을 확인한다.

```text
Backend Latency 증가
        +
MySQL Connection / Query 증가
        ↓
DB 병목 가능성
```

---

## 4.5 PostgreSQL

PostgreSQL은 일반 Spring Boot Backend의 저장소가 아니라 **AI 측 데이터 경로에서 사용되는 DB**이다.

따라서 Backend API 전체의 SLO 원인 분석에 무조건 포함하지 않고 AI 관련 요청에서 PostgreSQL을 사용하는 경로의 문제를 분석할 때 사용한다.

관측 대상은 다음과 같다.

```text
Connections
Active Connections
Transaction
Cache Hit Ratio
Lock Wait
Query Latency
```

현재 `needu_vector`에서 확인된 상태는 다음과 같다.

```text
Server Connections    = 9 / 100
needu_vector Backends  = 1
Lock Wait              = 0
Database Size          = 191 MB
Buffer Cache Hit Ratio ≈ 99.95%
```

현재 Snapshot에서는 Connection이나 Lock 포화 상태는 확인되지 않았다.

---

## 4.6 Redis

Redis는 AI 측 기능에서 사용하는 운영 구성 요소이므로 다음을 관측한다.

```text
Memory
Connected Clients
Eviction
Hit / Miss
Command Latency
```

AI Latency 또는 AI Success Rate가 악화됐을 때 FastAPI, PostgreSQL, Redis, External AI 등의 지표를 함께 비교하여 원인을 분석한다.

---

# 5. SLO 측정 및 검증

## 5.1 최종 SLO

| SLI | SLO | 수치 선정 근거 |
| --- | --- | --- |
| 서비스 도달 가능성 | **≥ 99.0%** | Google SRE 99% Availability 사례 + Need U V1 구조 |
| 페이지 성공률 | **≥ 99.0%** | Google SRE Availability 사례 + Need U V1 초기 Reliability 목표 |
| 페이지 응답 지연 | **p75 ≤ 800ms** | web.dev TTFB 0.8초 기준 |
| Backend API 성공률 | **≥ 99.0%** | Google SRE Availability 사례 + Need U V1 초기 Reliability 목표 |
| Backend API 응답 지연 | **p95 ≤ 500ms** | Google Cloud `98% < 500ms` 공식 SLO 사례 참고 |
| Backend Tail Latency | **p99 ≤ 1,000ms** | Google SRE `99% < 1,000ms` HTTP Server 사례 |
| AI API 성공률 | **≥ 99.0%** | Google SRE Availability 사례를 초기 목표로 참고 |
| AI API 응답 지연 | **Backend와 분리 관측** | External AI 등 별도 의존성 존재 |
| 평가 기간 | **28일 Rolling Window** | Google SRE Rolling Window 설계 참고 |

### 근거 자료

- [Google SRE Workbook - Implementing SLOs](https://sre.google/workbook/implementing-slos/)
- [Google SRE Workbook - SLO Document](https://sre.google/workbook/slo-document/)
- [Google Cloud - Using logs-based metrics for SLOs](https://docs.cloud.google.com/stackdriver/docs/solutions/slo-monitoring/sli-metrics/logs-based-metrics)
- [web.dev - Time to First Byte (TTFB)](https://web.dev/articles/ttfb)
- [AWS - Compute Service Level Agreement](https://aws.amazon.com/compute/sla/)

---

## 5.2 부하 테스트의 목적

SLO 수치는 부하 테스트 결과를 보고 임의로 만드는 것이 아니라 **외부 Benchmark와 Need U V1 구조를 기준으로 먼저 설정한다.**

부하 테스트의 목적은 현재 V1 인프라가 설정한 SLO를 **어느 수준의 트래픽까지 만족할 수 있는지 검증하는 것**이다.

```text
SLO 설정
    ↓
부하 증가
    ↓
SLI 측정
    ↓
SLO 위반 시점 확인
    ↓
운영 지표 비교
    ↓
병목 지점 확인
```

---

## 5.3 부하 테스트 측정 항목

k6에서는 다음 사용자 관점 지표를 측정한다.

```text
Traffic
- RPS
- VU

Backend
- Success Rate
- p50
- p95
- p99
```

동시에 서버에서는 다음 운영 지표를 확인한다.

```text
EC2
- CPU
- Memory
- Load Average

Spring Boot
- CPU
- Memory
- JVM Heap
- GC
- Thread

MySQL
- Connections
- Running Threads
- Query
- Lock
```

AI를 별도로 테스트할 경우 다음을 추가한다.

```text
FastAPI
PostgreSQL
Redis
External AI Response
```

---

## 5.4 SLO 위반 기준

일반 Backend 부하 테스트에서는 다음 조건을 기준으로 SLO 위반 여부를 판단한다.

```text
Backend Success Rate < 99%

또는

Backend p95 > 500ms

또는

Backend p99 > 1,000ms
```

부하를 단계적으로 증가시키면서 위 조건이 처음 발생하는 구간을 확인한다.

```text
RPS 증가
    ↓
SLO 만족
    ↓
SLO 만족
    ↓
Latency 증가
    ↓
SLO 최초 위반
    ↓
더 높은 부하
    ↓
Error 증가
```

이를 통해 **현재 V1이 설정한 서비스 품질을 유지하면서 처리할 수 있는 트래픽 범위**를 확인한다.

---

## 5.5 병목 분석

SLO 위반이 발생하면 같은 시점의 운영 지표를 비교한다.

### Spring Boot 병목

```text
Backend p95 / p99 증가
        +
CPU / JVM / GC / Thread 증가
        ↓
Spring Boot 병목 가능성
```

### MySQL 병목

```text
Backend p95 / p99 증가
        +
MySQL Connection 증가
Threads_running 증가
Query Latency 증가
        ↓
MySQL 병목 가능성
```

### EC2 자원 병목

```text
Page / Backend / AI Latency 동시 증가
        +
EC2 CPU / Memory 포화
        ↓
Single EC2 자원 경쟁 가능성
```

### AI 경로 병목

```text
Backend API 정상
        +
AI Latency / Error 증가
        ↓
FastAPI
PostgreSQL
Redis
External AI
확인
```

이와 같이 SLI와 운영 지표를 함께 비교하여 단순히 "서버가 느려졌다"가 아니라 **어느 계층에서 현재 V1의 한계가 발생했는지 확인한다.**

---

## 5.6 최종 정리

Need U V1에서는 사용자 관점의 서비스 품질을 다음과 같이 판단한다.

```text
사용자가 서비스에 접근할 수 있는가?
        ↓
서비스 도달 가능성

각 기능 화면에 정상적으로 진입할 수 있는가?
        ↓
페이지 성공률

화면 진입이 과도하게 느리지 않은가?
        ↓
페이지 응답 지연

일반 기능을 정상적으로 사용할 수 있는가?
        ↓
Backend API 성공률

추천 / 친구 / 상품 등의 처리가 느리지 않은가?
        ↓
Backend API 응답 지연

AI 대화 → 취향 분석 → 추천 흐름을
정상적으로 수행할 수 있는가?
        ↓
AI 성공률 / 응답 지연
```

사용자 관점의 SLI가 악화되면 다음 운영 지표를 이용하여 원인을 분석한다.

```text
SLI / SLO 위반
    ↓
EC2
Spring Boot
MySQL
FastAPI
PostgreSQL
Redis
    ↓
병목 원인 분석
```

따라서 Need U V1에서는 **성공률과 응답 지연을 사용자 관점의 SLI/SLO로 사용하고 CPU, Memory, DB Connection 등의 지표는 SLO 위반 원인을 찾기 위한 운영 지표로 분리한다.**

최종 초기 목표는 다음과 같다.

```text
Service Reachability
≥ 99%

Page
Success Rate ≥ 99%
p75 ≤ 800ms

Backend
Success Rate ≥ 99%
p95 ≤ 500ms
p99 ≤ 1,000ms

AI
Success Rate ≥ 99%
Latency는 Backend와 분리 관측

Evaluation
28-day Rolling Window
```

이후 부하 테스트에서는 이 목표를 기준으로 **현재 V1이 어느 RPS까지 SLO를 만족하는지, 어느 시점부터 성능이 저하되는지, 해당 시점의 병목이 Spring Boot, MySQL 또는 EC2 공유 자원 중 어디에서 발생하는지 확인한다.**