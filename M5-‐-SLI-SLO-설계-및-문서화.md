# Need U V1 SLI/SLO 설계

## 목차

1. [설계 목적 및 범위](#1-설계-목적-및-범위)
2. [SLI 선정](#2-sli-선정)
3. [SLO 및 수치 선정 근거](#3-slo-및-수치-선정-근거)
4. [운영 지표](#4-운영-지표)
5. [측정 및 검증](#5-측정-및-검증)

---

# 1. 설계 목적 및 범위

## 1.1 목적

Need U V1의 서비스 품질을 사용자 관점에서 측정하고, 이후 부하 테스트에서 **현재 인프라가 SLO를 만족할 수 있는 트래픽 범위와 병목 지점**을 확인하기 위해 SLI/SLO를 정의한다.

Google SRE에서는 SLO를 설계할 때 인프라 지표보다 사용자가 실제로 중요하게 생각하는 Critical User Journey를 기준으로 SLI를 선정할 것을 권장한다.

> **근거**
> - [Google SRE Workbook - Implementing SLOs](https://sre.google/workbook/implementing-slos/)

---

## 1.2 V1 아키텍처

```text
User
 ↓
Nginx
 ├─ Next.js
 │
 └─ Spring Boot
      ├─ MySQL
      └─ FastAPI
           ├─ PostgreSQL
           ├─ Redis
           └─ External AI
```

현재 V1의 주요 특징은 다음과 같다.

- `t3.medium` Single EC2 / Single AZ
- Load Balancer 및 Failover 없음
- Next.js / Spring Boot / FastAPI / Redis는 Docker 기반
- MySQL은 Spring Boot의 데이터 저장소
- PostgreSQL은 AI 측 데이터 경로에서 사용
- AI 기능은 External AI 의존성을 포함

모든 구성 요소가 하나의 EC2 자원을 공유하므로 부하 증가 시 애플리케이션 간 자원 경쟁이 발생할 수 있다.

---

## 1.3 Critical User Journey

Need U의 주요 사용자 흐름은 다음과 같다.

```text
서비스 접속
→ 로그인
→ 사용자 / 친구 정보 조회
→ AI 대화
→ 취향 분석
→ 개인화 추천
→ 추천 결과 / 상품 확인
```

이 흐름에서 사용자가 경험할 수 있는 **실패와 지연**을 기준으로 SLI를 선정한다.

---

# 2. SLI 선정

## 2.1 서비스 도달 가능성

### SLI

```text
정상적으로 서비스에 접근 가능한 측정 구간
────────────────────────────
전체 측정 구간
```

### 선정 이유

Need U는 Single EC2 구조이며 별도의 Failover가 없다.

EC2가 실행 중이어도 Nginx 또는 애플리케이션에 문제가 발생하면 사용자는 서비스에 접근할 수 있으므로, 인스턴스 상태가 아닌 **실제 서비스 Endpoint에 접근 가능한지**를 측정한다.

---

## 2.2 페이지 성공률

### SLI

```text
정상적으로 처리된 유효 Page Request
────────────────────────────
전체 유효 Page Request
```

### 선정 이유

사용자는 Next.js 화면을 통해 로그인, AI 대화, 추천 결과 등의 기능에 진입한다.

따라서 Spring Boot가 정상이어도 `Nginx → Next.js` 요청이 실패하면 서비스를 정상적으로 사용할 수 없다.

Backend 장애와 Page 계층 장애를 구분하기 위해 페이지 성공률을 별도로 측정한다.

---

## 2.3 페이지 응답 지연

### SLI

```text
Page Response Time
- p75
```

### 선정 이유

Need U 사용자는 각 기능을 이용하기 전에 Next.js가 제공하는 화면에 진입하므로 Page 지연 역시 사용자 대기시간에 포함된다.

또한 Next.js와 Spring Boot가 동일한 EC2의 자원을 공유하기 때문에 부하 증가 시 한쪽에서만 성능 저하가 발생할 수 있다.

따라서 **Next.js 계층의 지연과 Backend 계층의 지연을 구분하기 위해** Page Latency를 별도로 측정한다.

단, 여기서 측정하는 값은 HTTP 응답시간이며 브라우저 렌더링, Hydration, LCP 등은 포함하지 않는다.

---

## 2.4 Backend API 성공률

### SLI

```text
정상적으로 처리된 유효 Backend Request
────────────────────────────────
전체 유효 Backend Request
```

다음은 실패로 판단한다.

```text
5xx
Timeout
Connection Failure
```

`4xx`는 서버 장애와 구분하여 별도로 관측한다.

### 선정 이유

사용자, 친구, 추천, 상품 등의 주요 기능은 `Spring Boot → MySQL` 경로를 사용한다.

`/actuator/health`가 정상이어도 DB Connection, Query 또는 비즈니스 로직에서 실제 사용자 요청은 실패할 수 있다.

따라서 프로세스의 생존 여부가 아니라 **실제 사용자 기능이 정상적으로 수행되는지**를 측정한다.

---

## 2.5 Backend API 응답 지연

### SLI

```text
Backend Response Time
- p95
- p99
```

### 선정 이유

Need U의 일반 기능은 Spring Boot의 비즈니스 로직과 MySQL 조회/저장을 포함한다.

부하가 증가하면 요청이 실패하기 전에 Spring Boot, MySQL 또는 EC2 자원 경쟁으로 응답시간이 먼저 증가할 수 있다.

따라서 Backend Latency는:

- 사용자가 일반 기능에서 경험하는 대기시간
- V1의 성능 저하가 시작되는 시점

을 확인하기 위해 측정한다.

평균값은 일부 느린 요청을 가릴 수 있으므로 `p95`, `p99`를 사용한다.

> **근거**
> - [Google SRE Workbook - Implementing SLOs](https://sre.google/workbook/implementing-slos/)

---

## 2.6 AI API 성공률 및 응답 지연

### SLI

```text
AI Success Rate
AI Response Time
```

### 선정 이유

AI 대화와 취향 분석은 개인화 추천으로 이어지는 Need U의 핵심 흐름이다.

AI 요청은 일반 Backend와 달리 FastAPI와 External AI 등 추가 의존성을 가지므로 일반 Backend와 성공률 및 Latency를 합치면 장애 원인을 구분하기 어렵다.

따라서 AI 기능은 일반 Backend와 별도의 SLI로 관리한다.

---

## 2.7 SLI 선정 결과

| SLI | 확인하려는 항목 |
| --- | --- |
| 서비스 도달 가능성 | 사용자가 Need U에 접근 가능한가 |
| 페이지 성공률 | 기능 화면에 정상적으로 진입 가능한가 |
| 페이지 응답 지연 | Next.js 계층에서 지연이 발생하는가 |
| Backend 성공률 | 일반 사용자 기능이 정상적으로 처리되는가 |
| Backend 응답 지연 | Spring Boot/MySQL 경로에서 지연이 발생하는가 |
| AI 성공률 | AI 기반 핵심 기능을 정상적으로 사용할 수 있는가 |
| AI 응답 지연 | AI 기능에서 과도한 대기시간이 발생하는가 |

---

# 3. SLO 및 수치 선정 근거

## 3.1 초기 SLO

| 영역 | SLI | SLO |
| --- | --- | --- |
| 서비스 | 도달 가능성 | **≥ 99.0%** |
| Page | 성공률 | **≥ 99.0%** |
| Page | 응답 지연 | **p75 ≤ 800ms** |
| Backend | 성공률 | **≥ 99.0%** |
| Backend | 응답 지연 | **p95 ≤ 500ms** |
| Backend | Tail Latency | **p99 ≤ 1,000ms** |
| AI | 성공률 | **≥ 99.0%** |
| AI | 응답 지연 | **Backend와 분리 측정** |
| 평가 기간 | Rolling Window | **28일** |

---

## 3.2 성공률: 99.0%

Google SRE Workbook의 HTTP Server SLO 예제에서는 `99% Availability`를 사용한다.

Need U는 Single EC2 / Single AZ이며 Load Balancer와 Failover가 없는 구조이므로 이를 외부 사례로 참고하여 **99.0%를 V1의 초기 Reliability 목표**로 설정한다.

> **근거**
> - [Google SRE Workbook - SLO Document](https://sre.google/workbook/slo-document/)
> - [AWS - Compute Service Level Agreement](https://aws.amazon.com/compute/sla/)

AWS의 Single EC2 Instance-Level SLA는 `99.5%`이지만 이는 EC2 자체에 대한 SLA이며 Need U 전체 서비스의 가용성을 의미하지 않는다.

### Error Budget

28일 기준 시간 기반 SLO의 Error Budget은 다음과 같다.

```text
28일 = 40,320분

40,320 × 1%
= 403.2분
≈ 6시간 43분
```

요청 기반 성공률은 전체 요청의 `1%`를 Error Budget으로 본다.

---

## 3.3 페이지 응답 지연: p75 ≤ 800ms

web.dev에서는 TTFB의 좋은 기준으로 `0.8초 이하`를 제시하며, 75번째 Percentile을 기준으로 평가한다.

이를 외부 Benchmark로 참고하여 Need U Page의 초기 목표를 다음과 같이 설정한다.

```text
p75 ≤ 800ms
```

> **근거**
> - [web.dev - Time to First Byte (TTFB)](https://web.dev/articles/ttfb)

단, 브라우저 TTFB와 k6 또는 서버에서 측정하는 HTTP Request Duration의 측정 범위는 동일하지 않으므로 `800ms`는 외부 참고 기준으로 사용한다.

---

## 3.4 Backend 응답 지연: p95 ≤ 500ms

Google Cloud의 Request-based Latency SLO 예제에서는 다음 기준을 사용한다.

```text
98% of Requests < 500ms
```

> **근거**
> - [Google Cloud - Using logs-based metrics for SLOs](https://docs.cloud.google.com/stackdriver/docs/solutions/slo-monitoring/sli-metrics/logs-based-metrics)

Need U에서는 `500ms` Threshold를 외부 Benchmark로 참고하고, Single EC2에서 여러 구성 요소가 자원을 공유하는 V1 구조를 고려하여 다음을 초기 목표로 설정한다.

```text
p95 ≤ 500ms
```

Google Cloud의 예제는 `98% < 500ms`이므로 `p95 ≤ 500ms` 자체가 Google의 권장 표준이라는 의미는 아니다.

---

## 3.5 Backend Tail Latency: p99 ≤ 1,000ms

Google SRE Workbook의 HTTP Server SLO 예제에서는 다음 기준을 사용한다.

```text
90% of Requests < 200ms
99% of Requests < 1,000ms
```

Need U에서는 이 중 `99% < 1,000ms`를 Tail Latency 기준으로 참고한다.

```text
p95 ≤ 500ms
→ 대부분의 Backend 요청 관리

p99 ≤ 1,000ms
→ 느린 Tail 요청 관리
```

> **근거**
> - [Google SRE Workbook - SLO Document](https://sre.google/workbook/slo-document/)

---

## 3.6 평가 기간: 28일 Rolling Window

SLO 평가 기간은 최근 **28일(4주) Rolling Window**로 설정한다.

Google SRE에서는 Rolling Window 사용 시 정수 주 단위를 사용하면 각 평가 구간에 동일한 수의 주말이 포함되는 장점이 있다고 설명한다.

Need U에서도 최근 서비스 상태를 지속적으로 반영하면서 요일 구성을 일정하게 유지하기 위해 28일을 사용한다.

> **근거**
> - [Google SRE Workbook - Implementing SLOs](https://sre.google/workbook/implementing-slos/)

---

## 3.7 AI SLO

AI 성공률은 일반 Backend와 동일하게 초기 목표를 `99.0%`로 설정한다.

```text
AI Success Rate ≥ 99%
```

다만 AI 응답시간은 일반 Backend의 `500ms / 1,000ms` 기준을 적용하지 않는다.

AI 요청은 FastAPI와 External AI 등 추가 의존성을 포함하여 일반 Backend와 Latency 특성이 다르기 때문이다.

따라서 AI Latency는 일반 Backend와 분리하여 측정한다.

---

# 4. 운영 지표

CPU, Memory, DB Connection 등은 사용자가 직접 경험하는 서비스 수준이 아니므로 SLO가 아니라 **SLO 위반 원인을 분석하기 위한 운영 지표**로 사용한다.

## 4.1 현재 V1 Baseline

| 구분 | 지표 | 측정값 |
| --- | --- | ---: |
| EC2 | CPU 사용률 | **약 9.7%** |
| EC2 | Available Memory | **약 1.0 GiB** |
| EC2 | Swap | **0** |
| Backend | Memory | **약 1.10 GiB** |
| Frontend | Memory | **약 124.5 MiB** |
| AI | Memory | **약 60 MiB** |
| Redis | Memory | **약 3.7 MiB** |
| MySQL | Connections | **11 / 151** |
| MySQL | Running Threads | **2** |
| PostgreSQL | Server Connections | **9 / 100** |
| PostgreSQL | Lock Wait | **0** |
| PostgreSQL | Buffer Cache Hit Ratio | **약 99.95%** |

위 값은 특정 시점의 Snapshot이며 장기간 평균값을 의미하지 않는다.

---

## 4.2 관측 지표

### EC2

```text
CPU
Load Average
Memory
Available Memory
Disk
```

### Spring Boot

```text
CPU
Memory
JVM Heap
GC
Thread
```

### MySQL

```text
Threads_connected
Threads_running
Connection Usage
Query Latency
Lock
```

MySQL은 Spring Boot 일반 Backend의 데이터 저장소이므로 Backend SLO와 함께 확인한다.

### PostgreSQL / Redis

```text
PostgreSQL
- Connections
- Query Latency
- Cache Hit Ratio
- Lock Wait

Redis
- Memory
- Connected Clients
- Eviction
- Command Latency
```

PostgreSQL과 Redis는 AI 측 데이터 경로에서 사용되므로 AI SLI 악화 시 원인 분석 지표로 사용한다.

---

# 5. 측정 및 검증

## 5.1 최종 SLO

| SLI | SLO | 근거 |
| --- | --- | --- |
| 서비스 도달 가능성 | **≥ 99.0%** | Google SRE Availability 사례 + V1 구조 |
| 페이지 성공률 | **≥ 99.0%** | 초기 Reliability 목표 |
| 페이지 응답 지연 | **p75 ≤ 800ms** | web.dev TTFB 기준 |
| Backend 성공률 | **≥ 99.0%** | 초기 Reliability 목표 |
| Backend 응답 지연 | **p95 ≤ 500ms** | Google Cloud 500ms SLO 사례 참고 |
| Backend Tail Latency | **p99 ≤ 1,000ms** | Google SRE HTTP Server 사례 |
| AI 성공률 | **≥ 99.0%** | 초기 Reliability 목표 |
| AI 응답 지연 | **Backend와 분리 측정** | AI 추가 의존성 |
| 평가 기간 | **28일 Rolling** | Google SRE Rolling Window 참고 |

---

## 5.2 부하 테스트 검증

부하 테스트에서는 SLO를 새로 정하는 것이 아니라 **현재 V1이 설정한 SLO를 어느 수준의 트래픽까지 만족하는지** 확인한다.

k6에서 다음을 측정한다.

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

동시에 다음 운영 지표를 확인한다.

```text
EC2
- CPU
- Memory

Spring Boot
- CPU
- Memory
- JVM / GC

MySQL
- Connection
- Query
- Lock
```

Backend에서는 다음 중 하나가 발생하면 SLO 위반으로 판단한다.

```text
Success Rate < 99%

또는

p95 > 500ms

또는

p99 > 1,000ms
```

부하를 단계적으로 증가시키면서 **SLO가 처음 위반되는 RPS와 같은 시점의 EC2, Spring Boot, MySQL 지표를 비교하여 병목을 확인한다.**

```text
RPS 증가
    ↓
SLO 위반
    ↓
운영 지표 비교
    ↓
EC2 / Spring Boot / MySQL
병목 원인 분석
```

이를 통해 최종적으로 다음을 확인한다.

- V1이 SLO를 만족할 수 있는 트래픽 범위
- SLO가 처음 깨지는 지점
- 해당 시점의 주요 병목
- 이후 V2 확장 설계에 사용할 Capacity 근거

---

## 참고 자료

- [Google SRE Workbook - Implementing SLOs](https://sre.google/workbook/implementing-slos/)
- [Google SRE Workbook - SLO Document](https://sre.google/workbook/slo-document/)
- [Google Cloud - Using logs-based metrics for SLOs](https://docs.cloud.google.com/stackdriver/docs/solutions/slo-monitoring/sli-metrics/logs-based-metrics)
- [web.dev - Time to First Byte (TTFB)](https://web.dev/articles/ttfb)
- [AWS - Compute Service Level Agreement](https://aws.amazon.com/compute/sla/)