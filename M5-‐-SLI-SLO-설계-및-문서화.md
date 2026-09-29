# Need U V1 SLI/SLO 설계 및 문서화

## 목차

- [1. 목적과 범위](#1-목적과-범위)
- [2. 용어 정의](#2-용어-정의)
- [3. V1 구조가 SLO에 주는 제약](#3-v1-구조가-slo에-주는-제약)
- [4. Critical User Journey](#4-critical-user-journey)
- [5. API 및 사용자 흐름 분류](#5-api-및-사용자-흐름-분류)
- [6. SLI 설계](#6-sli-설계)
- [7. 트래픽 규모가 SLI에 주는 영향](#7-트래픽-규모가-sli에-주는-영향)
- [8. SLO 목표값](#8-slo-목표값)
- [9. Error Budget](#9-error-budget)
- [10. 측정 구현](#10-측정-구현)
- [11. 모니터링 지표](#11-모니터링-지표)
- [12. 운영 프로세스](#12-운영-프로세스)
- [13. V1 SLI/SLO의 한계](#13-v1-slislo의-한계)
- [14. 요약](#14-요약)

---

Need U V1의 신뢰성 목표를 정의한다.

V1은 단일 EC2 `t3.medium`에서 Frontend, Backend, AI Server와 데이터 저장소를 함께 운영하는 시장 검증용 환경이다.

이 문서의 목적은 높은 가용성을 약속하는 것이 아니라 **현재 V1 구조에서 실제로 측정 가능하고 달성 가능한 서비스 신뢰성 수준을 수치로 정의하는 것**이다.

| 항목 | 값 |
| --- | --- |
| 대상 | Need U V1 |
| 인프라 | 단일 EC2 `t3.medium` |
| 측정 주기 | 28일 Rolling Window |
| 서비스 도달 가용성 | **99.0%** |
| 페이지 요청 성공률 | **99.0%** |
| 일반 Backend API 요청 성공률 | **99.0%** |
| 페이지 응답 지연 | **95% ≤ 800ms / 99% ≤ 2,000ms** |
| 일반 Backend API 응답 지연 | **95% ≤ 300ms / 99% ≤ 1,000ms** |
| AI 기능 | **4주 관측 후 목표 확정** |
| SLA | **정의하지 않음** |

---

# 1. 목적과 범위

## 1.1 왜 V1 단계에서 SLI/SLO를 정의하는가

V1의 목적은 대규모 트래픽 처리가 아니라 핵심 사용자 흐름의 시장 검증이다.

이 단계에서 SLI/SLO를 정의하는 이유는 가용성을 최대한 높이기 위해서가 아니라 다음 세 가지이다.

### 첫째, 서비스 상태를 수치로 판단하기 위해서다.

SLI/SLO가 없다면 서비스 상태를 다음과 같은 체감으로 판단하게 된다.

```text
"요즘 서비스가 조금 느린 것 같다."
"가끔 API가 실패하는 것 같다."
```

하지만 V1은 DAU가 약 80~140명으로 크지 않기 때문에 사용자 제보 자체가 적을 수 있다.

따라서 다음과 같은 실제 측정값을 기준으로 서비스 상태를 판단한다.

```text
가용성
성공률
응답 지연
자원 사용량
```

---

### 둘째, 장애 발생 시 원인을 구분하기 위해서다.

사용자가 단순히 "서비스가 안 된다"고 느끼더라도 실제 원인은 여러 계층에 있을 수 있다.

```text
사용자 요청 실패
      ↓
    Nginx
      ↓
 ┌────┴────┐
 ↓         ↓
Next.js  Spring Boot
            ↓
          MySQL

Spring Boot
      ↓
   FastAPI
      ↓
 External AI
```

따라서 사용자 관점의 SLI와 각 구성 요소의 운영 지표를 함께 수집한다.

---

### 셋째, V2 Capacity Planning의 입력값을 만들기 위해서다.

V2의 Task 크기, Scale-out 여부, DB 분리 여부 등은 추측이 아니라 V1에서 측정한 값을 기반으로 결정한다.

```text
V1 SLI/SLO 측정
        ↓
V1 부하 테스트
        ↓
병목 지점 확인
        ↓
V2 Capacity Planning
        ↓
V2 목표 검증
```

---

## 1.2 SLA를 정의하지 않는 이유

SLI, SLO, SLA는 다음과 같이 구분한다.

```text
SLI = 실제 측정값
      "실제로 얼마였는가?"

SLO = 내부 목표
      "어느 수준을 유지할 것인가?"

SLA = 외부 계약
      "목표를 지키지 못했을 때 어떤 책임을 질 것인가?"
```

Need U V1은 무료 B2C 서비스이며 사용자와 가용성에 대한 외부 계약을 맺고 있지 않다.

따라서 V1에서는 SLA를 정의하지 않는다.

---

## 1.3 이 문서가 다루지 않는 것

- 장애 발생 시 복구 절차
- 보안 목표
- 데이터 정합성 목표
- 추천 결과 자체의 품질
- AI 답변의 품질
- V2 아키텍처의 SLI/SLO
- 부하 테스트 실행 방법

부하 테스트는 이 문서에서 정의한 SLO를 기준으로 별도 설계한다.

---

# 2. 용어 정의

| 용어 | 정의 |
| --- | --- |
| **SLI (Service Level Indicator)** | 서비스 품질을 나타내는 실제 측정값 |
| **SLO (Service Level Objective)** | SLI가 만족해야 하는 목표값과 측정 기간 |
| **Error Budget** | `1 - SLO`. 목표를 지키면서 허용되는 실패량 |
| **Burn Rate** | Error Budget을 소모하는 속도 |
| **Window** | SLO를 평가하는 기간 |
| **CUJ (Critical User Journey)** | 사용자가 서비스에서 수행하는 핵심 사용자 흐름 |

SLI는 가능한 경우 다음과 같이 비율로 정의한다.

```text
SLI
=
좋은 이벤트 수
──────────────
전체 유효 이벤트 수
```

예를 들어 API 응답 시간 목표가 `300ms`라면 다음과 같이 정의할 수 있다.

```text
300ms 이내 응답한 API 요청 수
────────────────────────────
전체 유효 API 요청 수
```

이렇게 비율로 정의하면 Error Budget을 계산할 수 있다.

---

# 3. V1 구조가 SLO에 주는 제약

## 3.1 V1 구성

현재 V1은 단일 EC2 `t3.medium`을 사용한다.

Frontend, Backend, AI Server는 Docker Compose를 통해 컨테이너로 실행한다.

MySQL은 EC2 Host에서 실행한다.

현재 Backend에서 사용하는 서비스 DB는 **MySQL 8.4**이다.

Backend에는 PostgreSQL 연결 설정과 드라이버가 없으며 `pgvector`를 사용하는 API도 없다.

```text
                        Internet
                           │
                           ▼
                       Nginx :443
                       EC2 Host
                           │
              ┌────────────┴────────────┐
              │                         │
              ▼                         ▼
           Next.js                  Spring Boot
            :3000                      :8080
                                         │
                              ┌──────────┴──────────┐
                              │                     │
                              ▼                     ▼
                         MySQL 8.4               FastAPI
                         EC2 Host                 :8000
                                                    │
                                          ┌─────────┴─────────┐
                                          ▼                   ▼
                                        Redis            External AI
```

Backend의 영속 데이터는 MySQL에 저장한다.

현재 확인된 주요 테이블은 다음과 같다.

| 테이블 | 용도 |
| --- | --- |
| `users` | 사용자 및 취향 분석 완료 상태 |
| `ai_chat_rooms` | AI 대화방 및 세션 상태 |
| `ai_messages` | 사용자 메시지와 AI 답변 |
| `user_taste_profiles` | 취향 분석 결과 |
| `products` | 상품 원본 정보 |
| `personal_recommendations` | 개인 추천 결과 |
| `gift_recommendations` | 선물 추천 결과 |

---

## 3.2 단일 EC2 구조의 제약

V1은 다음과 같은 구조적 제약을 가진다.

| 구조 | 영향 |
| --- | --- |
| 단일 EC2 | EC2 장애가 전체 서비스 장애로 이어질 수 있음 |
| 단일 AZ | AZ 장애를 서비스 내부에서 우회할 수 없음 |
| Load Balancer 없음 | 비정상 인스턴스를 자동으로 트래픽에서 제외할 수 없음 |
| Recreate 배포 | 배포 중 짧은 서비스 중단 가능 |
| 여러 프로세스가 자원 공유 | CPU와 Memory 경쟁 가능 |
| MySQL이 동일 EC2에 위치 | Application 부하와 DB 부하가 동일 Host 자원을 사용 |
| FastAPI 의존 | AI 기능은 AI Server 장애의 영향을 받음 |
| 외부 AI 의존 | 외부 API 지연 및 실패를 직접 제어할 수 없음 |

따라서 V1에서 `99.99%`와 같은 높은 가용성을 목표로 설정하는 것은 현재 구조와 맞지 않는다.

---

## 3.3 자원 사용량은 SLI가 아니다

다음 항목은 반드시 모니터링하지만 사용자 관점의 SLI로 사용하지 않는다.

```text
EC2 CPU
EC2 Memory
CPU Credit
Spring Boot Heap
GC
HikariCP
MySQL Connection
Disk I/O
Container Restart
```

예를 들어 CPU가 90%라도 모든 요청이 정상적으로 빠르게 처리된다면 사용자 관점에서 서비스가 실패한 것은 아니다.

반대로 CPU가 20%여도 MySQL Lock으로 API가 5초 이상 지연될 수 있다.

따라서 다음과 같이 구분한다.

```text
SLI
→ 사용자가 실제로 경험한 서비스 품질

Resource Metric
→ SLI가 악화된 원인을 찾기 위한 지표
```

---

## 3.4 메모리는 병목 후보이지 확정된 병목이 아니다

단일 `t3.medium`에서 여러 프로세스가 실행되기 때문에 Memory 부족 및 OOM은 V1의 주요 위험 후보이다.

하지만 부하 테스트 이전에

```text
"V1의 병목은 메모리다."
```

라고 확정하지 않는다.

정확한 표현은 다음과 같다.

> Memory는 V1의 주요 병목 후보 중 하나이며, 실제 병목은 운영 지표와 부하 테스트를 통해 검증한다.

---

# 4. Critical User Journey

## 4.1 CUJ를 먼저 정의하는 이유

모든 Endpoint를 동일한 중요도로 관리할 필요는 없다.

사용자가 Need U의 핵심 기능을 정상적으로 사용할 수 있는지를 기준으로 SLI를 선정한다.

---

## 4.2 주요 사용자 흐름

현재 V1의 핵심 사용자 흐름을 다음과 같이 본다.

```text
서비스 진입
    ↓
로그인
    ↓
AI 대화
    ↓
취향 분석
    ↓
추천 결과 생성/저장
    ↓
친구 및 추천 정보 조회
    ↓
상품 확인
```

각 흐름의 주요 의존성은 다음과 같다.

| 사용자 흐름 | 주요 의존성 |
| --- | --- |
| 페이지 진입 | Nginx → Next.js |
| 일반 Backend 기능 | Nginx → Spring Boot → MySQL |
| AI 대화 | Nginx → Spring Boot → MySQL → FastAPI → External AI |
| AI 메시지 목록 조회 | Nginx → Spring Boot → MySQL |
| 분석 확정 | Nginx → Spring Boot → FastAPI → MySQL |
| 추천 결과 조회 | Nginx → Spring Boot → MySQL |

---

# 5. API 및 사용자 흐름 분류

## 5.1 분류 기준

Backend API를 단순히 URL Prefix로 분류하지 않는다.

예를 들어 `/api/v1/ai/*`라고 해서 모든 API가 FastAPI를 호출하는 것은 아니다.

따라서 실제 요청 처리 과정에서 **AI Server를 호출하는지 여부**를 기준으로 구분한다.

---

## 5.2 일반 Backend API

Spring Boot와 MySQL 내부에서 요청 처리가 완료되는 API이다.

```text
Client
  ↓
Nginx
  ↓
Spring Boot
  ↓
MySQL
  ↓
Response
```

이 경로는 팀이 직접 제어할 수 있으므로 일반 Backend API SLO 대상으로 사용한다.

---

## 5.3 AI 의존 API

Spring Boot 처리 과정에서 FastAPI를 호출하는 API이다.

```text
Client
  ↓
Nginx
  ↓
Spring Boot
  ↓
FastAPI
  ↓
External AI
```

외부 AI의 지연, Rate Limit, 장애 등이 포함될 수 있으므로 일반 Backend API와 분리해서 측정한다.

---

## 5.4 현재 확인된 AI 관련 API

| Backend Endpoint | AI Server Endpoint | MySQL 작업 | 분류 |
| --- | --- | --- | --- |
| `POST /api/v1/ai/conversations` | `POST /v1/chat/sessions` | 조회, 조건부 저장·수정 | AI 의존 |
| `GET /api/v1/ai/conversations/{conversationId}/messages` | 호출 없음 | 조회 | **일반 Backend** |
| `POST /api/v1/ai/conversations/{conversationId}/messages` | `POST /v1/chat/sessions/{conversationId}/messages` | 조회, 저장·수정 | AI 의존 |
| `POST /api/v1/ai/conversations/{conversationId}/analysis` | `POST /v1/chat/sessions/{conversationId}/analysis` | 조회 | AI 의존 |
| `PATCH /api/v1/ai/conversations/{conversationId}/analysis` | `PATCH /v1/chat/sessions/{conversationId}/analysis` | 조회 | AI 의존 |
| `POST /api/v1/ai/conversations/{conversationId}/confirm` | `POST /v1/chat/sessions/{conversationId}/close` | 조회, 저장·수정 | AI 의존 |

특히 다음 API는 `/ai/` Prefix를 사용하지만 AI Server를 호출하지 않는다.

```http
GET /api/v1/ai/conversations/{conversationId}/messages
```

처리 과정은 다음과 같다.

```text
Spring Boot
    ↓
ai_chat_rooms 조회
    ↓
ai_messages 조회
    ↓
Response
```

따라서 일반 Backend API SLI에 포함한다.

---

# 6. SLI 설계

## 6.1 SLI 구성

V1에서는 다음 SLI를 사용한다.

| ID | SLI | 측정 대상 |
| --- | --- | --- |
| SLI-1 | 서비스 도달 가용성 | Frontend + Backend |
| SLI-2 | 페이지 요청 성공률 | Next.js |
| SLI-3 | 일반 Backend API 요청 성공률 | Spring Boot + MySQL |
| SLI-4a | 페이지 응답 ≤ 800ms 비율 | Next.js |
| SLI-4b | 페이지 응답 ≤ 2,000ms 비율 | Next.js |
| SLI-5a | 일반 API 응답 ≤ 300ms 비율 | Spring Boot |
| SLI-5b | 일반 API 응답 ≤ 1,000ms 비율 | Spring Boot |
| SLI-6 | AI 기능 성공률 | Spring Boot → FastAPI |
| SLI-7 | AI 기능 응답 지연 | Spring Boot → FastAPI → External AI |

---

## 6.2 공통 성공/실패 판정

HTTP Status만 보고 모든 `4xx`를 실패로 계산하지 않는다.

| 상태 | SLI 판정 | 이유 |
| --- | --- | --- |
| `2xx` | 성공 | 정상 처리 |
| `3xx` | 성공 | 정상 Redirect |
| `400` | 성공 | 서버가 요청을 정상적으로 검증 |
| `401` | 성공 | 인증 실패를 정상 처리 |
| `403` | 성공 | 권한 검증을 정상 처리 |
| `404` | 성공 | 존재하지 않는 Resource를 정상 처리 |
| `409` | 성공 | 상태 충돌을 정상 처리 |
| `408` | 실패 | 요청 처리 Timeout |
| `499` | 제외 | Client가 연결 종료 |
| `5xx` | 실패 | Server 측 처리 실패 |
| 응답 없음 | 실패 | 서비스 도달 실패 |

단, `4xx` 비율은 별도의 운영 지표로 수집한다.

예를 들어 배포 직후 `400`이 갑자기 증가하면 Frontend와 Backend 간 API Contract 문제가 발생했을 수 있다.

---

## 6.3 SLI-1 서비스 도달 가용성

사용자가 서비스에 접근할 수 있는지를 측정한다.

Frontend와 Backend를 외부에서 지속적으로 Probe한다.

```text
Internet
   │
   ├── HTTPS → Frontend Health
   │               ↓
   │            Next.js
   │
   └── HTTPS → Backend Health
                   ↓
              Spring Boot
                   ↓
                 MySQL
```

### 측정 기준

| 항목 | 값 |
| --- | --- |
| 측정 방식 | 외부 Synthetic Probe |
| Frontend | Health Endpoint |
| Backend | Health Endpoint |
| 프로토콜 | HTTPS |
| 측정 간격 | 30초 |
| 실패 판정 | 연속 2회 실패 |
| 데이터 소스 | Route 53 Health Check / CloudWatch |
| 목표 | **99.0%** |

Backend Health Check에는 최소한 Spring Boot가 요청을 받을 수 있는지 확인한다.

DB까지 포함하는 별도의 Readiness 성격 Health Check를 제공할 수 있다면 MySQL 연결 상태도 함께 관찰한다.

---

## 6.4 왜 실제 요청 로그만으로 가용성을 측정하지 않는가

현재 V1 Peak Traffic은 약 `0.16 RPS` 수준이다.

예를 들어 새벽에 서비스가 10분 동안 중단되었지만 실제 사용자 요청이 없었다면 다음과 같은 문제가 생긴다.

```text
실제 장애 발생
    ↓
사용자 요청 없음
    ↓
Nginx 5xx 없음
    ↓
요청 로그만 보면 장애가 없었던 것처럼 보임
```

따라서 저트래픽 서비스에서는 실제 사용자 요청과 별도로 Synthetic Probe가 필요하다.

---

## 6.5 SLI-2 페이지 요청 성공률

Next.js가 처리한 실제 페이지 요청의 성공 비율을 측정한다.

```text
페이지 요청 성공률

=
성공한 페이지 요청
─────────────────
전체 유효 페이지 요청
```

측정 대상:

```text
Nginx upstream :3000
```

실패:

```text
408
5xx
응답 없음
```

제외:

```text
499
Health Check
Static Asset
```

목표는 `99.0%`이다.

---

## 6.6 SLI-3 일반 Backend API 요청 성공률

AI Server를 호출하지 않고 Spring Boot와 MySQL에서 완료되는 요청의 성공 비율을 측정한다.

```text
일반 Backend API 성공률

=
성공한 일반 Backend API 요청
──────────────────────────
전체 유효 일반 Backend API 요청
```

현재 확실하게 포함할 수 있는 AI Prefix API는 다음과 같다.

```http
GET /api/v1/ai/conversations/{conversationId}/messages
```

이 API는 FastAPI를 호출하지 않고 MySQL의 `ai_chat_rooms`, `ai_messages`를 조회한다.

친구 조회, 사용자 조회, 추천 결과 조회 등 다른 일반 Backend API는 실제 Endpoint 목록을 확인한 후 측정 대상 목록에 추가한다.

목표는 `99.0%`이다.

---

## 6.7 SLI-4 페이지 응답 지연

페이지 응답 지연은 두 개의 비율로 관리한다.

### SLI-4a

```text
800ms 이내 페이지 요청
─────────────────────
전체 유효 페이지 요청

목표 = 95%
```

### SLI-4b

```text
2,000ms 이내 페이지 요청
───────────────────────
전체 유효 페이지 요청

목표 = 99%
```

즉 일반적인 percentile 표현으로는 다음과 같다.

```text
p95 ≤ 800ms
p99 ≤ 2,000ms
```

---

## 6.8 SLI-5 일반 Backend API 응답 지연

일반 Backend API 역시 두 구간으로 관리한다.

### SLI-5a

```text
300ms 이내 일반 API 요청
──────────────────────
전체 유효 일반 API 요청

목표 = 95%
```

### SLI-5b

```text
1,000ms 이내 일반 API 요청
────────────────────────
전체 유효 일반 API 요청

목표 = 99%
```

즉

```text
p95 ≤ 300ms
p99 ≤ 1,000ms
```

를 목표로 한다.

---

## 6.9 왜 percentile 대신 비율 형태로 SLO를 정의하는가

다음 두 표현은 같은 목표를 의미한다.

```text
p95 ≤ 300ms
```

```text
300ms 이내 요청 비율 ≥ 95%
```

하지만 Error Budget을 계산하려면 두 번째 표현이 더 적합하다.

예를 들어 10,000건의 API 요청이 있었다면

```text
300ms 이내 목표 = 95%

허용되는 300ms 초과 요청
= 10,000 × 5%
= 500건
```

처럼 예산을 계산할 수 있다.

따라서 문서의 공식 SLO는 **좋은 이벤트 비율**로 표현하고, Dashboard에서는 p95/p99를 함께 표시한다.

---

## 6.10 Nginx에서 어떤 시간을 측정하는가

Nginx에서는 다음 두 값을 구분한다.

| 지표 | 의미 |
| --- | --- |
| `request_time` | Client와 Nginx 사이의 시간을 포함한 전체 요청 시간 |
| `upstream_response_time` | Nginx가 Application에 요청한 뒤 응답을 받을 때까지의 시간 |

SLO 판정에는 `upstream_response_time`을 사용한다.

```text
Nginx
  │
  ├── :3000 → Next.js
  │
  └── :8080 → Spring Boot
```

사용자의 모바일 네트워크 상태까지 서버 SLO에 포함시키지 않기 위해서다.

`request_time`은 실제 사용자 체감을 확인하기 위한 보조 지표로 유지한다.

---

## 6.11 SLI-6 AI 기능 성공률

FastAPI를 호출하는 Backend API는 일반 Backend API와 분리한다.

현재 대상은 다음과 같다.

```http
POST /api/v1/ai/conversations

POST /api/v1/ai/conversations/{conversationId}/messages

POST /api/v1/ai/conversations/{conversationId}/analysis

PATCH /api/v1/ai/conversations/{conversationId}/analysis

POST /api/v1/ai/conversations/{conversationId}/confirm
```

AI 기능 성공률은 최종적으로 사용자에게 반환되는 Backend 응답을 기준으로 측정한다.

```text
AI 기능 성공률

=
성공한 AI 기능 요청
────────────────
전체 유효 AI 기능 요청
```

다만 V1 초기에는 목표값을 바로 정하지 않는다.

AI 요청은 다음 요소의 영향을 함께 받기 때문이다.

```text
Spring Boot
    ↓
FastAPI
    ↓
External AI API
```

따라서 첫 4주 동안 실제 성공률과 실패 원인을 관측한 후 SLO를 확정한다.

---

## 6.12 SLI-7 AI 기능 응답 지연

AI 기능은 일반 CRUD API와 동일한 `300ms / 1,000ms` 목표를 적용하지 않는다.

외부 AI 호출이 포함되기 때문이다.

다음 시간을 분리해서 수집한다.

```text
사용자가 경험한 전체 AI 요청 시간

Spring Boot → FastAPI 호출 시간

FastAPI 내부 처리 시간

FastAPI → External AI 대기 시간
```

이를 통해 AI 기능이 느릴 때

```text
Spring Boot 문제인지
FastAPI 문제인지
External AI 문제인지
```

구분할 수 있다.

AI 응답 지연 SLO 역시 첫 4주 관측 후 실제 p90/p95 분포를 기반으로 확정한다.

---

# 7. 트래픽 규모가 SLI에 주는 영향

## 7.1 현재 V1 트래픽

| 지표 | 값 |
| --- | ---: |
| MAU | 약 1,000명 |
| WAU | 약 400~500명 |
| DAU | 약 80~140명 |
| 세션당 API Request | 약 21회 |
| 일반 Peak Traffic | 약 0.16 RPS |

Peak Traffic은 다음과 같이 계산한다.

```text
DAU = 140명

Peak Hour 집중도 = 20%

140 × 20%
= 28명

28 × 21 Requests
= 588 Requests/hour

588 / 3,600
≈ 0.163 RPS
```

따라서 V1의 일반 Peak Traffic은 약 `0.16 RPS`로 본다.

---

## 7.2 저트래픽에서 발생하는 문제

V1은 요청량이 적다.

따라서 하루 단위 요청 성공률은 몇 건의 실패만으로 크게 변할 수 있다.

또한 요청이 없는 시간에는 실제 장애가 발생해도 요청 기반 SLI에 기록되지 않을 수 있다.

따라서 V1에서는 다음 두 방식을 함께 사용한다.

```text
Synthetic Probe
+
실제 사용자 요청
```

Synthetic Probe는 서비스 자체의 도달 가능성을 측정하고, 실제 요청 로그는 사용자가 경험한 성공률과 지연을 측정한다.

---

## 7.3 측정 Window

V1에서는

```text
28일 Rolling Window
```

를 사용한다.

하루나 일주일처럼 짧은 Window를 사용하면 저트래픽 환경에서는 소수의 실패가 전체 비율을 크게 흔들 수 있다.

28일을 사용하면 약 4주의 데이터를 포함하므로 요일별 트래픽 편차도 완화할 수 있다.

---

# 8. SLO 목표값

## 8.1 최종 SLO

| ID | SLI | 목표 | Window | 데이터 소스 |
| --- | --- | --- | --- | --- |
| **SLO-1** | 서비스 도달 가용성 | **99.0%** | 28일 Rolling | Synthetic Probe |
| **SLO-2** | 페이지 요청 성공률 | **99.0%** | 28일 Rolling | Nginx `:3000` |
| **SLO-3** | 일반 Backend API 요청 성공률 | **99.0%** | 28일 Rolling | Nginx `:8080` |
| **SLO-4a** | 페이지 응답 ≤ 800ms 비율 | **95%** | 28일 Rolling | `upstream_response_time` |
| **SLO-4b** | 페이지 응답 ≤ 2,000ms 비율 | **99%** | 28일 Rolling | `upstream_response_time` |
| **SLO-5a** | 일반 API 응답 ≤ 300ms 비율 | **95%** | 28일 Rolling | `upstream_response_time` |
| **SLO-5b** | 일반 API 응답 ≤ 1,000ms 비율 | **99%** | 28일 Rolling | `upstream_response_time` |
| **SLO-6** | AI 기능 성공률 | **4주 관측 후 확정** | 28일 Rolling | Backend/FastAPI 로그 |
| **SLO-7** | AI 기능 응답 지연 | **4주 관측 후 확정** | 28일 Rolling | Backend/FastAPI 로그 |

---

## 8.2 가용성 99.0%의 의미

28일은 다음과 같다.

```text
28 × 24 × 60
= 40,320분
```

99.0% SLO에서 허용되는 실패 시간은

```text
40,320 × 0.01
= 403.2분
```

즉 약

```text
6시간 43분
```

이다.

---

## 8.3 왜 99.9%가 아닌가

99.9%를 사용하면 28일 동안 허용되는 실패 시간은 다음과 같다.

```text
40,320 × 0.001
= 40.32분
```

하지만 현재 V1은

```text
단일 EC2
단일 AZ
Load Balancer 없음
Recreate 배포
```

구조이다.

따라서 V1 단계에서 99.9%를 목표로 설정하면 배포나 단일 인스턴스 장애 한 번으로 Error Budget 대부분을 소모할 수 있다.

V1은 시장 검증과 운영 데이터 확보 단계이므로 **99.0%를 초기 목표로 설정한다.**

---

# 9. Error Budget

## 9.1 가용성 Error Budget

```text
SLO = 99.0%

Error Budget
= 1 - 0.99
= 1%
```

28일 기준:

```text
40,320분 × 1%
= 403.2분
≈ 6시간 43분
```

---

## 9.2 요청 성공률 Error Budget

예를 들어 28일 동안 일반 Backend API 요청이 80,000건 발생했다고 가정하면

```text
80,000 × 1%
= 800건
```

까지 실패할 수 있다.

즉

```text
79,200건 이상 성공
→ 99.0% SLO 충족
```

이다.

실제 Error Budget은 실제 요청 수를 기준으로 계산한다.

---

## 9.3 지연 Error Budget

일반 API의 `300ms` 목표는 95%이다.

예를 들어 유효 요청이 10,000건이라면

```text
10,000 × 5%
= 500건
```

까지 300ms를 초과할 수 있다.

`1,000ms` 목표는 99%이므로

```text
10,000 × 1%
= 100건
```

까지 1,000ms를 초과할 수 있다.

---

## 9.4 Error Budget 소모 원인

Error Budget이 소모되면 다음과 같이 원인을 분류한다.

| 원인 | 예시 |
| --- | --- |
| Application | 미처리 예외, 배포 오류 |
| MySQL | Slow Query, Lock, Connection 부족 |
| Resource | CPU, Memory, Disk 부족 |
| Deployment | Recreate 과정의 일시 중단 |
| Infrastructure | EC2 장애 |
| AI Server | FastAPI 오류 |
| External Dependency | External AI, Kakao 장애 |
| TLS | 인증서 문제 |

```text
SLO 위반
   ↓
원인 확인
   ↓
V1에서 해결 가능?
   ├── Yes → V1 개선
   └── No  → V2 요구사항으로 기록
```

---

# 10. 측정 구현

## 10.1 전체 측정 구조

```text
Route 53 Health Check
        │
        ▼
CloudWatch Metrics


Nginx Access Log
        │
        ▼
CloudWatch Logs


EC2 System Metrics
        │
        ▼
CloudWatch Agent


Spring Boot / FastAPI
        │
        ▼
Application Log
```

V1에서는 동일 EC2에 무거운 별도 모니터링 Stack을 추가하기보다 CloudWatch 중심으로 운영 데이터를 수집한다.

---

## 10.2 Nginx Access Log

최소 다음 값을 기록한다.

```text
timestamp
request_method
request_uri
status
request_time
upstream_response_time
upstream_addr
```

`upstream_addr`를 통해 요청이 어느 Application으로 전달되었는지 구분한다.

```text
:3000
→ Next.js

:8080
→ Spring Boot
```

---

## 10.3 API 분류

일반 API와 AI 의존 API를 분리해야 한다.

단순히 다음처럼 처리하면 안 된다.

```text
/api/v1/ai/*
→ 전부 AI API
```

왜냐하면

```http
GET /api/v1/ai/conversations/{conversationId}/messages
```

는 FastAPI를 호출하지 않기 때문이다.

따라서 실제 Endpoint 기준으로 분류한다.

```text
GENERAL_API

GET /api/v1/ai/conversations/{conversationId}/messages

+ 일반 사용자 API
+ 친구 관련 API
+ 추천 결과 조회 API
+ 기타 MySQL 내부 완결 API
```

```text
AI_DEPENDENT_API

POST /api/v1/ai/conversations

POST /api/v1/ai/conversations/{conversationId}/messages

POST /api/v1/ai/conversations/{conversationId}/analysis

PATCH /api/v1/ai/conversations/{conversationId}/analysis

POST /api/v1/ai/conversations/{conversationId}/confirm
```

일반 Backend API의 정확한 Endpoint는 Backend Controller 목록을 확인한 후 추가한다.

---

## 10.4 Health Check

Frontend와 Backend를 별도로 확인한다.

예:

```text
Frontend Health
→ Next.js가 HTTP 요청에 정상 응답하는지 확인

Backend Health
→ Spring Boot가 HTTP 요청에 정상 응답하는지 확인
```

Health Endpoint의 정확한 URI는 실제 구현된 Endpoint를 사용한다.

현재 구현에 존재하지 않는 URI를 문서에서 임의로 정의하지 않는다.

---

## 10.5 AI 요청 측정

AI 기능은 최소한 다음 구간을 구분할 수 있어야 한다.

```text
사용자
  ↓
Spring Boot
  ↓
FastAPI
  ↓
External AI
```

예를 들어 사용자에게 `503`이 반환됐을 때

```text
Spring Boot 내부 오류인지

FastAPI가 502/503을 반환한 것인지

External AI 요청이 실패한 것인지
```

를 로그를 통해 구분할 수 있어야 한다.

---

# 11. 모니터링 지표

SLI 외에 장애 원인 분석을 위해 다음 지표를 수집한다.

## 11.1 EC2

```text
CPUUtilization
CPUCreditBalance
Memory Used %
Swap Used %
Disk Used %
Disk I/O
StatusCheckFailed
```

---

## 11.2 Spring Boot

```text
JVM Heap
GC
HTTP Request Duration
HTTP 5xx
Tomcat Active Thread
HikariCP Active
HikariCP Idle
HikariCP Pending
```

---

## 11.3 MySQL

```text
Threads_connected
Threads_running
max_connections
Slow Query
Connection Error
Query Latency
Disk I/O
```

MySQL 병목이 발생하면 다음과 같은 흐름이 나타날 수 있다.

```text
MySQL 처리 지연
      ↓
HikariCP Active 증가
      ↓
HikariCP Pending 증가
      ↓
API 응답 지연 증가
      ↓
SLI-5 악화
```

---

## 11.4 Container

```text
CPU Usage
Memory Usage
Restart Count
OOM
Health Status
```

Container Restart와 OOM은 짧은 시간 발생했다가 자동 복구될 수 있으므로 별도로 기록한다.

---

## 11.5 AI Server 및 외부 AI

```text
FastAPI 성공률
FastAPI 응답 시간
FastAPI 5xx
External AI 요청 성공률
External AI 응답 시간
Timeout
Rate Limit
```

---

# 12. 운영 프로세스

## 12.1 주간 리뷰

주 1회 다음 항목을 확인한다.

```text
1. 28일 서비스 가용성
2. 페이지 성공률
3. 일반 Backend API 성공률
4. 페이지 p95 / p99
5. 일반 API p95 / p99
6. Error Budget 잔량
7. 5xx 상위 Endpoint
8. Container Restart / OOM
9. EC2 CPU / Memory / CPU Credit
10. HikariCP 상태
11. MySQL 상태
12. AI 기능 실패율 및 지연
```

---

## 12.2 SLO 위반 시

```text
SLO 위반
    ↓
어떤 SLI가 위반되었는가?
    ↓
해당 시간대 로그 확인
    ↓
원인 계층 확인
    │
    ├── Nginx
    ├── Next.js
    ├── Spring Boot
    ├── MySQL
    ├── FastAPI
    ├── External AI
    └── EC2
    ↓
V1에서 해결 가능한가?
    │
    ├── Yes → 개선
    └── No  → V2 요구사항
```

---

## 12.3 초기 4주 관측

V1 운영 초기 4주는 현재 목표값의 적절성을 검증하는 기간으로 사용한다.

다음 값을 실제 운영 데이터로 수집한다.

```text
페이지 성공률
페이지 p95 / p99

일반 API 성공률
일반 API p95 / p99

AI 기능 성공률
AI 기능 p90 / p95

FastAPI 오류율
External AI 오류율

EC2 CPU / Memory
MySQL Connection
실제 요청량
배포 중단 시간
```

특히 AI 기능은 외부 의존성의 영향을 많이 받기 때문에 첫 4주 측정 후 별도 SLO를 확정한다.

---

# 13. V1 SLI/SLO의 한계

## 13.1 낮은 트래픽

현재 V1 Peak Traffic은 약 `0.16 RPS` 수준이다.

따라서 실제 요청만 사용하면 짧은 장애를 발견하지 못할 수 있다.

이를 보완하기 위해 Synthetic Probe를 함께 사용한다.

---

## 13.2 단일 EC2

Frontend, Backend, AI Server, MySQL 등이 하나의 EC2 자원을 공유한다.

따라서 하나의 구성 요소에서 발생한 자원 사용량 증가가 다른 구성 요소에 영향을 줄 수 있다.

예를 들어

```text
Spring Boot Memory 증가
        ↓
Host Memory 부족
        ↓
Swap / OOM
        ↓
MySQL 또는 다른 Container 영향
```

과 같은 현상이 가능하다.

---

## 13.3 외부 AI 의존성

AI 기능은 외부 AI 서비스의 영향을 받는다.

따라서 AI 기능의 SLI가 악화되었을 때

```text
Need U Backend 문제

FastAPI 문제

External AI 문제
```

를 구분해야 한다.

---

## 13.4 모든 품질을 SLI로 표현할 수는 없다

예를 들어 다음 문제는 중요하지만 서비스 신뢰성 SLI가 아니다.

```text
"추천 결과가 사용자 취향과 맞지 않는다."
```

이는 추천 품질이라는 제품 지표에 해당한다.

마찬가지로

```text
CPU 90%
Memory 85%
```

와 같은 값도 그 자체로 사용자 경험을 나타내는 SLI가 아니다.

---

## 13.5 현재 API 분류가 아직 완전하지 않다

현재 AI 관련 Backend API의 실제 호출 구조는 확인되어 있다.

하지만 친구, 사용자, 상품, 추천 조회 등 일반 Backend API의 정확한 Endpoint 전체 목록은 이 문서의 현재 자료만으로 확정할 수 없다.

따라서 일반 Backend API SLI를 실제 구현할 때는 Backend Controller를 기준으로 Endpoint 목록을 확정한다.

임의의 Endpoint를 문서에 추가하지 않는다.

---

# 14. 요약

Need U V1에서는 다음 세 가지 사용자 관점 지표를 중심으로 서비스 신뢰성을 관리한다.

```text
             Need U V1

      ┌──────────┼──────────┐
      ▼          ▼          ▼
   가용성      성공률       지연
      │          │          │
      ▼          ▼          ▼
 Synthetic   Page/API    Page/API
   Probe      Request     Request
```

최종 SLO는 다음과 같다.

| 항목 | 목표 |
| --- | --- |
| 서비스 도달 가용성 | **99.0%** |
| 페이지 요청 성공률 | **99.0%** |
| 일반 Backend API 요청 성공률 | **99.0%** |
| 페이지 800ms 이내 비율 | **95%** |
| 페이지 2,000ms 이내 비율 | **99%** |
| 일반 API 300ms 이내 비율 | **95%** |
| 일반 API 1,000ms 이내 비율 | **99%** |
| AI 기능 성공률 | **4주 관측 후 확정** |
| AI 기능 응답 지연 | **4주 관측 후 확정** |
| 측정 기간 | **28일 Rolling Window** |

V1에서 중요한 것은 높은 수치 자체를 목표로 하는 것이 아니라

```text
실제 서비스 품질 측정
        ↓
SLO와 비교
        ↓
Error Budget 확인
        ↓
장애 원인 분석
        ↓
부하 테스트
        ↓
V2 Capacity Planning
```

의 흐름을 만드는 것이다.

이후 부하 테스트에서는 본 문서에서 정의한 일반 Backend API SLO인

```text
요청 성공률 ≥ 99%
300ms 이내 응답 ≥ 95%
1,000ms 이내 응답 ≥ 99%
```

를 기준으로 요청량을 증가시키면서 **어느 부하 수준까지 SLO를 만족하는지와 실제 병목 지점을 검증한다.**