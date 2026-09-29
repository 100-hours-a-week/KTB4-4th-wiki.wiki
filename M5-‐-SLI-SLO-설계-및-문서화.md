# Need U V1 SLI/SLO 설계 및 문서화

<details>
<summary><strong>요약본</strong></summary>

<br>

## V1 SLI/SLO 요약

Need U V1에서는 사용자가 실제로 경험하는 **가용성, 요청 성공률, 응답 지연**을 주요 SLI로 정의한다.

### SLI

| ID | SLI | 측정 대상 |
| --- | --- | --- |
| SLI-1 | 서비스 도달 가용성 | Frontend + Backend |
| SLI-2 | 페이지 요청 성공률 | Next.js |
| SLI-3 | 일반 Backend API 요청 성공률 | Spring Boot + MySQL |
| SLI-4 | 페이지 응답 지연 | Next.js |
| SLI-5 | 일반 Backend API 응답 지연 | Spring Boot + MySQL |
| SLI-6 | AI 기능 성공률 | Spring Boot → FastAPI |
| SLI-7 | AI 기능 응답 지연 | Spring Boot → FastAPI → External AI |

### SLO

모든 SLO는 **28일 Rolling Window**를 기준으로 평가한다.

| SLO | 목표 |
| --- | --- |
| 서비스 도달 가용성 | **99.0%** |
| 페이지 요청 성공률 | **99.0%** |
| 일반 Backend API 요청 성공률 | **99.0%** |
| 페이지 응답 지연 | **초기 목표: p95 ≤ 800ms / p99 ≤ 2,000ms** |
| 일반 Backend API 응답 지연 | **초기 목표: p95 ≤ 300ms / p99 ≤ 1,000ms** |
| AI 기능 성공률 | **초기 4주 관측 후 확정** |
| AI 기능 응답 지연 | **초기 4주 관측 후 확정** |

### 측정 범위

일반 Backend API는 **Spring Boot와 MySQL 내부에서 처리가 완료되는 요청**을 대상으로 한다.

FastAPI 또는 External AI를 호출하는 API는 외부 의존성의 영향을 받으므로 일반 Backend API SLO에서 분리하여 AI 기능 SLI로 관리한다.

단, `/api/v1/ai/*`라는 URL만으로 AI API를 구분하지 않고 **실제 FastAPI 호출 여부를 기준으로 분류**한다.

예를 들어 `GET /api/v1/ai/conversations/{conversationId}/messages`는 Spring Boot와 MySQL만 사용하므로 일반 Backend API SLI에 포함한다.

### 응답 지연 목표에 대한 주의

`800ms / 2,000ms`, `300ms / 1,000ms`는 현재 V1의 실측 결과에서 도출된 확정값이 아니라 **초기 SLO 후보값**이다.

특히 Nginx `10ms`, Next.js `150ms`와 같이 근거가 확인되지 않은 구성 요소별 처리 시간을 사용하여 역산하지 않는다.

따라서 V1의 실제 응답 시간과 부하 테스트 결과를 통해 p50/p95/p99를 측정한 후, 해당 지연 목표의 적절성을 검증하고 최종 SLO를 확정한다.

</details>

## 목차

- [1. 목적과 범위](#1-목적과-범위)
- [2. 용어 정의](#2-용어-정의)
- [3. V1 구조가 SLO에 주는 제약](#3-v1-구조가-slo에-주는-제약)
- [4. Critical User Journey](#4-critical-user-journey)
- [5. API 및 사용자 흐름 분류](#5-api-및-사용자-흐름-분류)
- [6. SLI 설계](#6-sli-설계)
- [7. 트래픽 규모가 SLI에 주는 영향](#7-트래픽-규모가-sli에-주는-영향)
- [8. SLO 목표값 및 근거](#8-slo-목표값-및-근거)
- [9. Error Budget](#9-error-budget)
- [10. 측정 구현](#10-측정-구현)
- [11. 모니터링 지표](#11-모니터링-지표)
- [12. 운영 프로세스](#12-운영-프로세스)
- [13. V1 SLI/SLO의 한계](#13-v1-slislo의-한계)
- [14. 요약](#14-요약)

---

Need U V1의 신뢰성 목표를 정의한다.

V1은 단일 EC2 `t3.medium`에서 Frontend, Backend, AI Server, MySQL 등의 구성 요소를 함께 운영하는 시장 검증용 환경이다.

이 문서의 목적은 높은 가용성을 약속하는 것이 아니라 **현재 V1 구조에서 측정 가능하고 달성 가능한 서비스 신뢰성 수준을 정의하고, 이후 운영 및 부하 테스트에서 검증할 기준을 만드는 것**이다.

| 항목 | V1 초기 목표 |
| --- | --- |
| 대상 | Need U V1 |
| 인프라 | 단일 EC2 `t3.medium` |
| 측정 기간 | 28일 Rolling Window |
| 서비스 도달 가용성 | **99.0%** |
| 페이지 요청 성공률 | **99.0%** |
| 일반 Backend API 요청 성공률 | **99.0%** |
| 페이지 응답 지연 | **95% ≤ 800ms / 99% ≤ 2,000ms** |
| 일반 Backend API 응답 지연 | **95% ≤ 300ms / 99% ≤ 1,000ms** |
| AI 기능 성공률/지연 | **초기 4주 관측 후 확정** |
| SLA | **정의하지 않음** |

> 위 응답 지연 목표는 V1 운영 이전의 실측값이 아니라 초기 운영 기준을 만들기 위한 설계 목표이다.  
> 실제 운영 데이터와 부하 테스트 결과를 수집한 뒤 목표값의 적절성을 다시 검증한다.

---

# 1. 목적과 범위

## 1.1 왜 V1 단계에서 SLI/SLO를 정의하는가

V1의 목적은 대규모 트래픽 처리가 아니라 핵심 사용자 흐름의 시장 검증이다.

이 단계에서 SLI/SLO를 정의하는 목적은 크게 세 가지이다.

### 1. 서비스 상태를 수치로 판단한다.

SLI/SLO가 없다면 다음과 같이 체감에 의존하게 된다.

```text
"요즘 서비스가 조금 느린 것 같다."
"가끔 API가 실패하는 것 같다."
```

하지만 V1은 DAU가 약 80~140명으로 크지 않기 때문에 사용자 제보 자체가 적을 수 있다.

따라서 다음 값을 실제로 측정한다.

```text
가용성
요청 성공률
응답 지연
```

그리고 CPU, Memory, DB Connection 등의 시스템 지표를 함께 관찰하여 원인을 분석한다.

---

### 2. 장애 발생 시 원인을 구분한다.

사용자가 "서비스가 안 된다"고 느끼더라도 실제 원인은 여러 계층에 있을 수 있다.

```text
사용자 요청 실패
      ↓
    Nginx
      ↓
 ┌────┴────┐
 ↓         ↓
Next.js  Spring Boot
            │
      ┌─────┴─────┐
      ↓           ↓
    MySQL       FastAPI
                  ↓
             External AI
```

따라서 사용자 관점의 SLI와 각 구성 요소의 운영 지표를 함께 수집한다.

---

### 3. V2 Capacity Planning의 입력값을 만든다.

V2의 Backend Scale-out, DB 분리, Task 크기 등의 결정은 추측이 아니라 V1에서 측정한 값을 근거로 해야 한다.

```text
V1 SLI/SLO 정의
      ↓
실제 운영 데이터
      ↓
V1 부하 테스트
      ↓
병목 지점 확인
      ↓
V2 Capacity Planning
```

---

## 1.2 SLA를 정의하지 않는 이유

SLI, SLO, SLA는 다음과 같이 구분한다.

```text
SLI
= 실제 측정값
= "실제로 서비스 품질이 얼마였는가?"

SLO
= 내부 목표
= "어느 수준을 유지할 것인가?"

SLA
= 외부 계약
= "목표를 지키지 못했을 때 어떤 책임을 질 것인가?"
```

Need U V1은 무료 B2C 서비스이며 사용자와 가용성에 대한 외부 계약을 맺고 있지 않다.

따라서 V1에서는 SLA를 정의하지 않는다.

---

## 1.3 이 문서에서 다루지 않는 범위

다음 항목은 별도 문서에서 다룬다.

- 장애 복구 Runbook
- 보안 목표
- 데이터 정합성 목표
- 추천 결과의 품질
- AI 답변 품질
- V2 SLI/SLO
- 부하 테스트 실행 방법

부하 테스트는 본 문서에서 정의한 SLO를 검증하기 위한 별도 단계로 진행한다.

---

# 2. 용어 정의

| 용어 | 의미 |
| --- | --- |
| **SLI (Service Level Indicator)** | 서비스 품질을 나타내는 실제 측정값 |
| **SLO (Service Level Objective)** | SLI가 만족해야 하는 목표 |
| **Error Budget** | SLO를 유지하면서 허용되는 실패량 |
| **Burn Rate** | Error Budget이 소모되는 속도 |
| **Window** | SLO를 평가하는 기간 |
| **CUJ (Critical User Journey)** | 사용자가 서비스에서 수행하는 핵심 흐름 |

SLI는 가능한 경우 다음과 같은 비율로 정의한다.

```text
SLI
=
좋은 이벤트 수
────────────
전체 유효 이벤트 수
```

예를 들어 API 성공률은 다음과 같다.

```text
성공한 API 요청 수
────────────────
전체 유효 API 요청 수
```

응답 지연 역시 다음과 같이 좋은 이벤트의 비율로 표현할 수 있다.

```text
300ms 이내 API 요청 수
────────────────────
전체 유효 API 요청 수
```

---

# 3. V1 구조가 SLO에 주는 제약

## 3.1 V1 인프라 구성

현재 V1은 단일 EC2 `t3.medium`을 사용한다.

Frontend, Backend, AI Server는 Docker Compose를 통해 컨테이너로 실행한다.

Backend의 서비스 데이터베이스는 **MySQL 8.4**이다.

현재 Backend에는 PostgreSQL 연결 설정 및 드라이버가 없으며 `pgvector` 기반 검색을 수행하는 API도 없다.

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

Backend에서 사용하는 주요 MySQL 테이블은 다음과 같다.

| 테이블 | 용도 |
| --- | --- |
| `users` | 사용자 정보 및 취향 분석 완료 상태 |
| `ai_chat_rooms` | AI 대화방 및 세션 상태 |
| `ai_messages` | 사용자 메시지와 AI 답변 |
| `user_taste_profiles` | 취향 분석 결과 |
| `products` | 상품 원본 정보 |
| `personal_recommendations` | 개인 추천 결과 |
| `gift_recommendations` | 선물 추천 결과 |

---

## 3.2 구조적 제약

| 구조 | SLO에 미치는 영향 |
| --- | --- |
| 단일 EC2 | EC2 장애가 전체 서비스 장애로 이어질 수 있음 |
| 단일 AZ | AZ 장애를 서비스 내부에서 우회할 수 없음 |
| Load Balancer 없음 | 장애 인스턴스를 자동 제외할 수 없음 |
| Recreate 배포 | 배포 중 짧은 서비스 중단 가능 |
| 여러 프로세스의 자원 공유 | CPU/Memory 경쟁 가능 |
| MySQL이 동일 EC2에 위치 | Application과 DB가 동일 Host 자원을 경쟁 |
| FastAPI 의존 | AI 기능이 AI Server 상태의 영향을 받음 |
| External AI 의존 | 외부 API 장애·지연·Rate Limit을 직접 통제할 수 없음 |

---

## 3.3 Resource Metric은 SLI와 구분한다.

다음 값은 중요하지만 사용자 경험 자체를 나타내는 SLI로 사용하지 않는다.

```text
EC2 CPU
EC2 Memory
CPU Credit
Spring Boot Heap
GC
HikariCP Connection
MySQL Connection
Disk I/O
Container Restart
```

예를 들어 CPU 사용률이 90%여도 모든 요청이 정상적으로 빠르게 처리된다면 사용자 관점의 서비스 품질이 실패한 것은 아니다.

반대로 CPU 사용률이 낮아도 MySQL Query나 Connection 문제가 발생하면 API 응답 시간이 크게 증가할 수 있다.

따라서 다음과 같이 구분한다.

```text
SLI
→ 사용자가 실제로 경험한 서비스 품질

Resource Metric
→ SLI가 악화된 원인을 찾기 위한 지표
```

---

## 3.4 병목을 사전에 확정하지 않는다.

단일 `t3.medium`에서 여러 프로세스가 실행되기 때문에 Memory 부족 및 OOM은 주요 위험 후보이다.

하지만 부하 테스트 이전에 다음과 같이 결론 내리지 않는다.

```text
V1의 병목은 Memory이다.
```

대신 다음과 같이 정의한다.

> Memory는 V1의 주요 병목 후보 중 하나이며, 실제 병목은 운영 지표와 부하 테스트를 통해 검증한다.

---

# 4. Critical User Journey

## 4.1 CUJ를 정의하는 이유

모든 Endpoint를 동일한 중요도로 관리할 필요는 없다.

Need U의 핵심 기능을 사용자가 정상적으로 수행할 수 있는지를 중심으로 SLI를 선정한다.

---

## 4.2 주요 사용자 흐름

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

주요 의존 관계는 다음과 같다.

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

Backend API를 URL Prefix만으로 분류하지 않는다.

예를 들어 `/api/v1/ai/*`라고 해서 모든 요청이 FastAPI를 호출하는 것은 아니다.

따라서 **실제 요청 처리 과정에서 AI Server를 호출하는지**를 기준으로 분류한다.

---

## 5.2 일반 Backend API

Spring Boot와 MySQL 내부에서 처리가 완료되는 요청이다.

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

이 요청은 Need U가 직접 통제할 수 있는 범위이므로 일반 Backend API SLO의 대상으로 사용한다.

---

## 5.3 AI 의존 API

Spring Boot가 요청을 처리하는 과정에서 FastAPI를 호출하는 요청이다.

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

이 경로에는 FastAPI뿐 아니라 외부 AI 서비스의 지연과 실패도 포함될 수 있다.

따라서 일반 Backend API SLO와 분리한다.

---

## 5.4 현재 확인된 AI 관련 API

| Backend Endpoint | AI Server Endpoint | MySQL 작업 | 분류 |
| --- | --- | --- | --- |
| `POST /api/v1/ai/conversations` | `POST /v1/chat/sessions` | 조회, 조건부 저장·수정 | AI 의존 |
| `GET /api/v1/ai/conversations/{conversationId}/messages` | 호출 없음 | 조회 | **일반 Backend** |
| `POST /api/v1/ai/conversations/{conversationId}/messages` | `POST /v1/chat/sessions/{conversationId}/messages` | 조회, 저장·수정 | AI 의존 |
| `POST /api/v1/ai/conversations/{conversationId}/analysis` | `POST /v1/chat/sessions/{conversationId}/analysis` | 조회, 조건부 수정 | AI 의존 |
| `PATCH /api/v1/ai/conversations/{conversationId}/analysis` | `PATCH /v1/chat/sessions/{conversationId}/analysis` | 조회, 조건부 수정 | AI 의존 |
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
| **SLI-1** | 서비스 도달 가용성 | Frontend + Backend |
| **SLI-2** | 페이지 요청 성공률 | Next.js |
| **SLI-3** | 일반 Backend API 요청 성공률 | Spring Boot + MySQL |
| **SLI-4a** | 페이지 응답 ≤ 800ms 비율 | Next.js |
| **SLI-4b** | 페이지 응답 ≤ 2,000ms 비율 | Next.js |
| **SLI-5a** | 일반 API 응답 ≤ 300ms 비율 | Spring Boot |
| **SLI-5b** | 일반 API 응답 ≤ 1,000ms 비율 | Spring Boot |
| **SLI-6** | AI 기능 성공률 | Spring Boot → FastAPI |
| **SLI-7** | AI 기능 응답 지연 | Spring Boot → FastAPI → External AI |

`800ms`, `2,000ms`, `300ms`, `1,000ms`의 설정 근거는 [8. SLO 목표값 및 근거](#8-slo-목표값-및-근거)에서 별도로 설명한다.

---

## 6.2 공통 성공/실패 판정

HTTP Status만 보고 모든 `4xx`를 서버 실패로 계산하지 않는다.

| 상태 | SLI 판정 | 이유 |
| --- | --- | --- |
| `2xx` | 성공 | 정상 처리 |
| `3xx` | 성공 | 정상 Redirect |
| `400` | 성공 | 요청 검증 결과 |
| `401` | 성공 | 인증 실패를 정상적으로 처리 |
| `403` | 성공 | 권한 검증 결과 |
| `404` | 성공 | 존재하지 않는 Resource를 정상적으로 처리 |
| `409` | 성공 | 상태 충돌을 정상적으로 처리 |
| `408` | 실패 | 요청 처리 Timeout |
| `499` | 제외 | Client가 연결을 먼저 종료 |
| `5xx` | 실패 | Server 측 처리 실패 |
| 응답 없음 | 실패 | 서비스 도달 실패 |

단, `4xx`는 SLO 실패에서 제외하더라도 별도의 운영 지표로 수집한다.

예를 들어 배포 직후 `400`이 급증하면 Frontend와 Backend 사이의 API Contract 문제가 발생했을 가능성이 있다.

---

## 6.3 SLI-1 서비스 도달 가용성

실제 사용자 요청 유무와 관계없이 서비스가 요청을 받을 수 있는 상태인지를 측정한다.

```text
External Probe
      │
      ├── Frontend Health
      │        ↓
      │     Next.js
      │
      └── Backend Health
               ↓
          Spring Boot
```

### 측정 기준

| 항목 | 값 |
| --- | --- |
| 방식 | 외부 Synthetic Probe |
| 프로토콜 | HTTPS |
| 측정 간격 | 30초 |
| 장애 판정 | 연속 2회 실패 |
| 데이터 소스 | Route 53 Health Check / CloudWatch |
| 목표 | 99.0% |

Health Endpoint의 정확한 URI는 실제 구현된 Endpoint를 사용한다.

문서에서 존재하지 않는 Health Endpoint를 임의로 정의하지 않는다.

---

## 6.4 왜 실제 요청 로그만으로 가용성을 측정하지 않는가

V1은 트래픽이 적다.

예를 들어 새벽에 서비스가 10분 동안 중단되었지만 사용자 요청이 한 건도 없었다면 다음과 같이 된다.

```text
서비스 장애
   ↓
사용자 요청 없음
   ↓
5xx 기록 없음
   ↓
요청 로그만 보면 장애가 없는 것처럼 보임
```

따라서 저트래픽 환경에서는 Synthetic Probe가 필요하다.

---

## 6.5 SLI-2 페이지 요청 성공률

Next.js가 처리하는 실제 페이지 요청의 성공 비율을 측정한다.

```text
페이지 요청 성공률

=
성공한 페이지 요청
────────────────
전체 유효 페이지 요청
```

측정 대상:

```text
Nginx → Next.js :3000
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

---

## 6.6 SLI-3 일반 Backend API 요청 성공률

FastAPI를 호출하지 않고 Spring Boot와 MySQL 내부에서 완료되는 요청의 성공 비율을 측정한다.

```text
일반 Backend API 성공률

=
성공한 일반 Backend API 요청
─────────────────────────
전체 유효 일반 Backend API 요청
```

현재 확인된 포함 대상 중 하나는 다음과 같다.

```http
GET /api/v1/ai/conversations/{conversationId}/messages
```

이 요청은 FastAPI를 호출하지 않고 MySQL의 `ai_chat_rooms`, `ai_messages`를 조회한다.

친구, 사용자, 상품, 추천 결과 조회 등 다른 일반 Backend API는 실제 Controller의 Endpoint를 확인한 후 측정 대상 목록에 추가한다.

---

## 6.7 SLI-4 페이지 응답 지연

페이지 응답 지연은 두 개의 Threshold로 관리한다.

### SLI-4a

```text
800ms 이내 페이지 요청
────────────────────
전체 유효 페이지 요청

목표 = 95%
```

즉,

```text
p95 ≤ 800ms
```

를 의미한다.

### SLI-4b

```text
2,000ms 이내 페이지 요청
──────────────────────
전체 유효 페이지 요청

목표 = 99%
```

즉,

```text
p99 ≤ 2,000ms
```

를 의미한다.

---

## 6.8 SLI-5 일반 Backend API 응답 지연

일반 Backend API 역시 두 개의 Threshold로 관리한다.

### SLI-5a

```text
300ms 이내 일반 API 요청
──────────────────────
전체 유효 일반 API 요청

목표 = 95%
```

즉,

```text
p95 ≤ 300ms
```

를 의미한다.

### SLI-5b

```text
1,000ms 이내 일반 API 요청
────────────────────────
전체 유효 일반 API 요청

목표 = 99%
```

즉,

```text
p99 ≤ 1,000ms
```

를 의미한다.

---

## 6.9 왜 Percentile이 아니라 비율 형태로 정의하는가

다음 두 표현은 같은 목표를 나타낸다.

```text
p95 ≤ 300ms
```

```text
300ms 이내 요청 비율 ≥ 95%
```

Dashboard에서는 p95/p99 표현이 직관적이다.

반면 SLO와 Error Budget을 계산할 때는 좋은 이벤트 비율로 표현하는 것이 편리하다.

예를 들어 10,000건의 API 요청이 발생했다면 다음과 같다.

```text
300ms 이내 요청 ≥ 95%

→ 300ms 초과 허용량
= 10,000 × 5%
= 500건
```

따라서 문서에서는 좋은 이벤트의 비율로 정의하고 Dashboard에서는 p95/p99를 함께 표시한다.

---

## 6.10 어떤 응답 시간을 측정하는가

Nginx에서는 `request_time`과 `upstream_response_time`을 구분한다.

| 지표 | 범위 |
| --- | --- |
| `request_time` | Client ↔ Nginx를 포함한 전체 요청 시간 |
| `upstream_response_time` | Nginx ↔ Application 사이의 처리 시간 |

서버 SLO 판정에는 다음 값을 사용한다.

```text
$upstream_response_time
```

이를 통해 사용자 네트워크 상태와 서버 처리 시간을 분리한다.

`request_time`은 사용자 체감을 확인하기 위한 보조 지표로 함께 보관한다.

---

## 6.11 SLI-6 AI 기능 성공률

FastAPI를 실제로 호출하는 Backend API는 일반 Backend API와 분리한다.

현재 확인된 대상은 다음과 같다.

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

다만 V1 초기에는 목표값을 바로 확정하지 않는다.

AI 요청에는 다음 요소가 함께 영향을 미치기 때문이다.

```text
Spring Boot
    ↓
FastAPI
    ↓
External AI
```

따라서 첫 4주 동안 실제 성공률과 실패 원인을 관측한 뒤 목표를 확정한다.

---

## 6.12 SLI-7 AI 기능 응답 지연

AI 기능에는 일반 Backend API의 `300ms / 1,000ms` 목표를 적용하지 않는다.

외부 AI 호출이 포함되어 있기 때문이다.

가능하면 다음 구간을 분리하여 측정한다.

```text
사용자가 경험한 전체 AI 요청 시간

Spring Boot → FastAPI 요청 시간

FastAPI 내부 처리 시간

FastAPI → External AI 요청 시간
```

이를 통해 AI 기능이 느릴 때 원인을 구분한다.

```text
AI 기능 지연
    │
    ├── Spring Boot?
    ├── FastAPI?
    └── External AI?
```

AI 기능의 지연 목표는 초기 4주 동안 실제 분포를 관측한 뒤 확정한다.

---

# 7. 트래픽 규모가 SLI에 주는 영향

## 7.1 현재 V1 예상 트래픽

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

28명 × 21 Requests
= 588 Requests/hour

588 / 3,600
≈ 0.163 RPS
```

따라서 현재 예상 Peak Traffic은 약 `0.16 RPS`로 본다.

---

## 7.2 0.16 RPS의 의미

`0.16 RPS`는 서버의 처리 한계가 아니다.

```text
0.16 RPS
= 현재 V1에서 예상하는 일반적인 Peak Traffic
```

따라서 이후 부하 테스트에서는 이 값을 시작 기준으로 사용하되, 더 높은 RPS까지 증가시켜 실제 처리 한계를 확인한다.

---

## 7.3 저트래픽 환경의 문제

V1은 요청량이 적기 때문에 하루 단위 성공률은 몇 건의 실패만으로 크게 변할 수 있다.

또한 사용자가 없는 시간에 장애가 발생하면 요청 기반 SLI에서 장애를 놓칠 수 있다.

따라서 다음 두 데이터를 함께 사용한다.

```text
Synthetic Probe
+
실제 사용자 요청
```

Synthetic Probe는 서비스 도달 가능성을 측정하고, 실제 요청은 사용자가 경험한 성공률과 지연을 측정한다.

---

## 7.4 측정 Window

V1에서는 다음 Window를 사용한다.

```text
28일 Rolling Window
```

저트래픽 환경에서는 하루 또는 일주일 단위의 데이터가 소수 요청에 크게 영향을 받을 수 있다.

28일 Window를 사용하면 약 4주의 데이터를 포함하므로 요일별 트래픽 차이도 완화할 수 있다.

---

# 8. SLO 목표값 및 근거

## 8.1 최종 SLO

| ID | SLI | 초기 목표 | Window | 데이터 소스 |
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

## 8.2 왜 99.0%인가

28일은 다음과 같다.

```text
28 × 24 × 60
= 40,320분
```

99.0% SLO에서 허용되는 실패 시간은 다음과 같다.

```text
40,320 × 0.01
= 403.2분
≈ 6시간 43분
```

반면 99.9%를 사용하면 다음과 같다.

```text
40,320 × 0.001
= 40.32분
```

현재 V1은

```text
단일 EC2
단일 AZ
Load Balancer 없음
Recreate 배포
```

구조이다.

따라서 V1 단계에서 99.9%를 목표로 설정하면 짧은 인스턴스 장애나 배포 중단만으로도 Error Budget 대부분을 소모할 수 있다.

V1은 시장 검증과 실제 운영 데이터 확보가 목적이므로 **99.0%를 초기 SLO로 설정한다.**

---

## 8.3 응답 지연 목표값의 성격

`300ms`, `800ms`, `1,000ms`, `2,000ms`는 V1에서 이미 실측된 성능값이 아니다.

이 값들은 운영과 부하 테스트를 시작하기 위해 설정한 **초기 설계 목표**이다.

따라서 다음 과정을 거쳐 검증한다.

```text
초기 Latency 목표 설정
        ↓
실제 V1 운영
        ↓
p50 / p95 / p99 수집
        ↓
부하 테스트
        ↓
목표값 적절성 검증
        ↓
필요한 경우 SLO 조정
```

즉 목표를 먼저 정하고 시스템이 그 목표를 만족하는지 검증하는 방식이다.

---

## 8.4 일반 Backend API p95 300ms의 근거

V1에서는 화면 응답을 구성하는 전체 시간을 하나의 Latency Budget으로 보고, 그중 Backend API가 사용할 수 있는 시간을 배분하는 방식으로 초기 목표를 설정한다.

초기 설계에서는 다음 값을 가정한다.

```text
화면 전환 목표                 1,000ms
- Client/Network 여유            200ms
────────────────────────────────
Server 측 Budget                 800ms
```

Server 측 Budget에서 Nginx와 Next.js 처리 시간을 고려한다.

```text
Server 측 Budget                 800ms
- Nginx 처리 여유                  10ms
- Next.js 처리                    150ms
────────────────────────────────
Backend API 호출 Budget           640ms
```

한 화면에서 Backend API가 최대 2회 직렬 호출된다고 가정하면 다음과 같다.

```text
640ms / 2
= 320ms
```

따라서 초기 Backend API p95 목표를 다음과 같이 설정한다.

```text
p95 ≤ 300ms
```

### 주의

위 계산에서

```text
Client/Network 200ms
Nginx 10ms
Next.js 150ms
직렬 API 호출 2회
```

는 현재 V1에서 측정 완료된 값이 아니라 **초기 Latency Budget을 설정하기 위한 설계 가정**이다.

따라서 운영 데이터가 쌓이면 실제 값과 비교해야 한다.

특히 실제 화면의 직렬 API 호출 횟수가 달라지면 API당 Budget도 달라진다.

| 직렬 API 호출 수 | API당 Budget | 초기 목표 예시 |
| ---: | ---: | ---: |
| 1회 | 약 640ms | 약 600ms |
| **2회** | **약 320ms** | **300ms** |
| 3회 | 약 213ms | 약 200ms |
| 4회 | 약 160ms | 약 150ms |

따라서 실제 Frontend 호출 구조를 확인하여 `2회` 가정을 검증해야 한다.

---

## 8.5 페이지 p95 800ms의 근거

같은 Latency Budget을 사용하면 다음과 같이 볼 수 있다.

```text
Next.js 처리                  150ms
Backend API 2회 × 300ms       600ms
──────────────────────────────────
합계                           750ms
```

이를 기준으로 일정한 여유를 두어 페이지 p95 초기 목표를 다음과 같이 설정한다.

```text
p95 ≤ 800ms
```

이 역시 실측 결과가 아니라 초기 설계 목표이다.

실제 Next.js 처리 시간과 API 호출 구조를 측정한 뒤 적절성을 검증한다.

---

## 8.6 p99 목표를 추가하는 이유

p95만 사용하면 가장 느린 요청의 상태를 충분히 알 수 없다.

예를 들어 두 서비스가 모두 다음과 같다고 가정한다.

```text
p95 = 300ms
```

하지만 나머지 5%가 각각

```text
Service A
→ 400~700ms

Service B
→ 3~10초
```

라면 사용자 경험은 크게 다르다.

따라서 Tail Latency를 제한하기 위한 별도의 p99 목표를 둔다.

```text
일반 Backend API
p99 ≤ 1,000ms

페이지
p99 ≤ 2,000ms
```

`1,000ms`와 `2,000ms`는 `300ms`처럼 API 호출 횟수로 직접 계산된 값이라기보다 **극단적으로 느린 요청을 제한하기 위한 초기 운영 상한**으로 사용한다.

따라서 이 값 역시 실제 운영 분포를 확인한 후 검증한다.

---

## 8.7 왜 95%와 99%인가

다음 표현은 같은 의미이다.

```text
p95 ≤ 300ms
```

```text
300ms 이내 요청 비율 ≥ 95%
```

그리고

```text
p99 ≤ 1,000ms
```

는

```text
1,000ms 이내 요청 비율 ≥ 99%
```

를 의미한다.

SLO 문서에서는 Error Budget 계산이 가능하도록 좋은 이벤트 비율로 표현한다.

예를 들어 유효 API 요청이 10,000건이라면 다음과 같다.

```text
300ms 이내 비율 ≥ 95%

→ 300ms 초과 허용 요청
= 10,000 × 5%
= 500건
```

```text
1,000ms 이내 비율 ≥ 99%

→ 1,000ms 초과 허용 요청
= 10,000 × 1%
= 100건
```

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

즉 28일 동안 약 6시간 43분의 비가용 시간을 허용한다.

---

## 9.2 요청 성공률 Error Budget

예를 들어 28일 동안 일반 Backend API 요청이 80,000건 발생했다고 가정한다.

```text
80,000 × 1%
= 800건
```

따라서 99.0% 성공률 SLO에서는 최대 800건의 실패 요청을 허용한다.

실제 Error Budget은 실제 요청량을 기준으로 계산한다.

---

## 9.3 지연 Error Budget

유효 API 요청이 10,000건이라고 가정한다.

### 300ms 목표

```text
목표 = 95%

10,000 × 5%
= 500건
```

따라서 최대 500건이 300ms를 초과할 수 있다.

### 1,000ms 목표

```text
목표 = 99%

10,000 × 1%
= 100건
```

따라서 최대 100건이 1,000ms를 초과할 수 있다.

---

## 9.4 Error Budget 소모 원인

| 원인 | 예시 |
| --- | --- |
| Application | 미처리 예외, 배포 오류 |
| MySQL | Slow Query, Lock, Connection 부족 |
| Resource | CPU, Memory, Disk 부족 |
| Deployment | Recreate 과정의 서비스 중단 |
| Infrastructure | EC2 장애 |
| AI Server | FastAPI 오류 |
| External Dependency | External AI, Kakao 장애 |
| TLS | 인증서 문제 |

Error Budget이 소모되면 단순히 SLO 위반으로 끝내지 않고 원인을 분류한다.

```text
SLO 위반
   ↓
원인 분석
   ↓
V1에서 해결 가능한가?
   │
   ├── Yes → V1 개선
   │
   └── No  → V2 요구사항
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

V1에서는 동일 EC2에 별도의 무거운 관측 Stack을 추가하기보다 CloudWatch를 중심으로 데이터를 수집한다.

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

`upstream_addr`를 통해 요청 경로를 구분한다.

```text
:3000
→ Next.js

:8080
→ Spring Boot
```

---

## 10.3 일반 API와 AI 의존 API 분류

다음처럼 Prefix만으로 분류하지 않는다.

```text
/api/v1/ai/*
→ 전부 AI 의존
```

실제 Endpoint별 호출 구조를 기준으로 분류한다.

예:

```text
GENERAL_API

GET /api/v1/ai/conversations/{conversationId}/messages

+ 일반 사용자 API
+ 친구 API
+ 상품/추천 결과 조회 API
+ 기타 Spring Boot + MySQL 내부 완결 API
```

```text
AI_DEPENDENT_API

POST /api/v1/ai/conversations

POST /api/v1/ai/conversations/{conversationId}/messages

POST /api/v1/ai/conversations/{conversationId}/analysis

PATCH /api/v1/ai/conversations/{conversationId}/analysis

POST /api/v1/ai/conversations/{conversationId}/confirm
```

일반 Backend API의 정확한 Endpoint는 Backend Controller 목록을 기준으로 확정한다.

---

## 10.4 Health Check

Frontend와 Backend를 별도로 확인한다.

```text
Frontend Health
→ Next.js가 요청을 정상 처리할 수 있는지 확인

Backend Health
→ Spring Boot가 요청을 정상 처리할 수 있는지 확인
```

Health Endpoint URI는 실제 구현된 URI를 사용한다.

존재하지 않는 URI를 문서에서 임의로 정의하지 않는다.

---

## 10.5 AI 요청 측정

AI 기능은 최소 다음 구간을 구분할 수 있어야 한다.

```text
사용자
  ↓
Spring Boot
  ↓
FastAPI
  ↓
External AI
```

예를 들어 사용자에게 `503`이 반환된 경우 다음을 구분해야 한다.

```text
Spring Boot 내부 오류?

FastAPI 오류?

External AI 오류 또는 Timeout?
```

이를 위해 Backend와 FastAPI 로그에 요청 결과와 소요 시간을 기록한다.

---

# 11. 모니터링 지표

SLI 외에 장애 원인을 분석하기 위해 다음 지표를 수집한다.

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

예를 들어 MySQL이 병목이 되면 다음과 같은 흐름이 나타날 수 있다.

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

Container Restart나 OOM은 짧은 시간 발생한 후 자동 복구될 수 있으므로 별도로 기록한다.

---

## 11.5 FastAPI 및 External AI

```text
FastAPI 요청 성공률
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
1. 28일 서비스 도달 가용성

2. 페이지 요청 성공률

3. 일반 Backend API 요청 성공률

4. 페이지 p95 / p99

5. 일반 Backend API p95 / p99

6. Error Budget 잔량

7. 5xx 상위 Endpoint

8. Container Restart / OOM

9. EC2 CPU / Memory / CPU Credit

10. HikariCP 상태

11. MySQL 상태

12. AI 기능 성공률 및 지연

13. External AI 오류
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
    ├── Yes → V1 개선
    └── No  → V2 요구사항
```

---

## 12.3 초기 4주 관측

V1 운영 초기 4주는 현재 설정한 SLO의 적절성을 검증하는 기간으로 사용한다.

다음 값을 실제 운영 데이터로 수집한다.

```text
페이지 성공률
페이지 p50 / p95 / p99

일반 API 성공률
일반 API p50 / p95 / p99

AI 기능 성공률
AI 기능 p50 / p90 / p95 / p99

FastAPI 오류율
External AI 오류율 및 응답 시간

EC2 CPU / Memory
CPU Credit

Spring Boot Heap / GC
HikariCP

MySQL Connection
Query Latency

실제 요청량
실제 배포 중단 시간
```

특히 다음 설계 가정을 실제 값으로 교체한다.

```text
Next.js 처리 시간
화면당 직렬 Backend API 호출 수
일반 API 실제 p95 / p99
페이지 실제 p95 / p99
AI 실제 응답시간 분포
```

---

## 12.4 SLO 재검토 기준

실측 결과가 초기 가정과 다르다고 해서 단순히 SLO를 완화하지 않는다.

예를 들어

```text
API p95 실제값 = 450ms
초기 목표 = 300ms
```

라고 해서 바로

```text
SLO = 500ms
```

로 바꾸는 것이 아니다.

먼저 다음을 확인한다.

```text
Query가 느린가?
N+1이 발생하는가?
Connection Pool 대기가 있는가?
API 호출이 불필요하게 직렬인가?
Next.js 처리 시간이 예상보다 긴가?
```

구조적으로 개선 가능한 문제를 먼저 확인한 후 SLO 변경 여부를 결정한다.

---

# 13. V1 SLI/SLO의 한계

## 13.1 낮은 트래픽

V1의 일반 Peak Traffic은 약 `0.16 RPS` 수준이다.

따라서 실제 요청만 사용하면 짧은 장애를 발견하지 못할 수 있다.

이를 보완하기 위해 Synthetic Probe를 함께 사용한다.

---

## 13.2 단일 EC2

Frontend, Backend, AI Server, MySQL 등이 하나의 EC2 자원을 공유한다.

따라서 하나의 구성 요소에서 발생한 자원 사용량 증가가 다른 구성 요소에 영향을 줄 수 있다.

```text
Spring Boot Memory 증가
        ↓
Host Memory 부족
        ↓
Swap / OOM
        ↓
다른 Container 또는 MySQL 영향
        ↓
사용자 요청 지연/실패
```

---

## 13.3 외부 AI 의존성

AI 기능은 외부 AI 서비스의 영향을 받는다.

따라서 AI 기능 SLI가 악화되었을 때 다음 원인을 구분해야 한다.

```text
Spring Boot 문제

FastAPI 문제

External AI 문제
```

---

## 13.4 초기 Latency 목표는 실측값이 아니다.

다음 목표는 초기 설계 기준이다.

```text
페이지 p95 ≤ 800ms
페이지 p99 ≤ 2,000ms

일반 API p95 ≤ 300ms
일반 API p99 ≤ 1,000ms
```

특히 `300ms / 800ms` 계산에 사용한

```text
Client/Network 200ms
Nginx 10ms
Next.js 150ms
직렬 Backend API 2회
```

는 실측을 통해 검증해야 하는 설계 가정이다.

따라서 운영 데이터와 부하 테스트 결과에 따라 목표의 적절성을 재검토한다.

---

## 13.5 모든 품질을 SLI로 표현할 수는 없다.

예를 들어

```text
추천 결과가 사용자의 취향과 맞지 않는다.
```

는 중요한 문제이지만 서비스 신뢰성 SLI가 아니라 추천 품질에 해당한다.

마찬가지로

```text
CPU 90%
Memory 85%
```

도 사용자 경험 자체를 나타내는 SLI가 아니다.

---

## 13.6 일반 Backend API 목록은 추가 확정이 필요하다.

현재 AI 관련 API의 실제 호출 구조는 확인되어 있다.

하지만 친구, 사용자, 상품, 추천 조회 등의 일반 Backend API 전체 Endpoint는 아직 이 문서에 확정되어 있지 않다.

따라서 실제 SLI 측정 구현 전에 Backend Controller를 기준으로 다음을 확정한다.

```text
Endpoint
HTTP Method
MySQL 사용 여부
FastAPI 호출 여부
SLI 포함/제외 여부
```

임의의 Endpoint를 문서에 추가하지 않는다.

---

# 14. 요약

Need U V1에서는 사용자 관점의 세 가지 요소를 중심으로 서비스 신뢰성을 측정한다.

```text
                Need U V1
                    │
       ┌────────────┼────────────┐
       ▼            ▼            ▼
     가용성        성공률         지연
       │            │            │
       ▼            ▼            ▼
 Synthetic      Page/API      Page/API
   Probe         Request       Request
```

최종 초기 SLO는 다음과 같다.

| 항목 | 초기 목표 |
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
| 평가 기간 | **28일 Rolling Window** |

V1에서 중요한 것은 목표 숫자를 정하는 것 자체가 아니다.

```text
SLI/SLO 정의
      ↓
실제 운영 데이터 측정
      ↓
초기 가정 검증
      ↓
Error Budget 확인
      ↓
문제 발생 시 원인 분석
      ↓
부하 테스트
      ↓
처리 한계 및 병목 확인
      ↓
V2 Capacity Planning
```

의 흐름을 만드는 것이 목적이다.

따라서 이후 부하 테스트에서는 일반 Backend API를 대상으로 다음 SLO를 기준으로 사용한다.

```text
요청 성공률 ≥ 99%

300ms 이내 응답 ≥ 95%

1,000ms 이내 응답 ≥ 99%
```

RPS를 단계적으로 증가시키면서 어느 부하 수준까지 위 SLO를 만족하는지 확인하고, 동시에 Spring Boot, MySQL, EC2 지표를 관찰하여 실제 병목 지점을 식별한다.