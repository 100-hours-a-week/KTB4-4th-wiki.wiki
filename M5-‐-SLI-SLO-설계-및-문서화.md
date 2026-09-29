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

Need U에서는 서버가 실행 중인지 확인하는 것보다 **사용자가 실제로 서비스를 정상적으로 사용할 수 있는지**를 기준으로 서비스 품질을 판단한다.

Google SRE에서는 request-driven service의 대표적인 SLI로 **Availability와 Latency**를 제시한다.

따라서 Need U V1에서는 다음을 핵심 SLI로 사용한다.

- 서비스 도달 가능성
- 페이지 성공률
- 페이지 응답 지연
- Backend API 성공률
- Backend API 응답 지연
- AI API 성공률 및 응답 지연

CPU, Memory, DB Connection 등은 사용자가 직접 경험하는 서비스 수준이 아니므로 SLO가 아니라 **SLI/SLO 악화 원인을 분석하기 위한 운영 지표**로 사용한다.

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

현재 구조의 특징은 다음과 같다.

- Single EC2
- Single AZ
- Load Balancer 없음
- 애플리케이션 이중화 없음
- Next.js / Spring Boot / FastAPI / Redis는 Docker 기반
- MySQL은 일반 Backend의 데이터 저장소
- PostgreSQL `needu_vector`는 AI 측 데이터 경로에서 사용
- AI 기능은 External AI 의존성을 포함

일반 Backend 요청과 AI 요청은 의존성과 응답시간 특성이 다르므로 동일한 SLO로 묶지 않고 분리한다.

---

# 2. SLI 선정 및 선정 이유

## 2.1 서비스 도달 가능성

### SLI

```text
서비스에 정상적으로 접근 가능한 시간
──────────────────────────
전체 관측 시간
```

### 선정 이유

Need U V1은 하나의 EC2에 서비스 구성 요소가 집중되어 있다.

따라서 EC2가 `running` 상태이더라도 Nginx 또는 애플리케이션 프로세스에 장애가 발생하면 실제 사용자는 서비스에 접근할 수 없다.

즉,

```text
EC2 Running ≠ Need U 정상 이용 가능
```

이므로 인프라 상태가 아니라 **사용자가 실제 서비스 Endpoint에 접근할 수 있는지**를 측정한다.

---

## 2.2 페이지 성공률

### SLI

```text
서버 오류 없이 처리된 페이지 요청 수
────────────────────────────
전체 페이지 요청 수
```

### 선정 이유

Next.js는 사용자가 Need U에 진입했을 때 직접 접하는 계층이다.

Spring Boot와 DB가 정상이어도 Next.js 또는 Nginx → Next.js 경로에 장애가 발생하면 사용자는 서비스를 이용할 수 없다.

따라서 Backend API 성공률과 별도로 **페이지 요청 자체의 성공률**을 관리한다.

---

## 2.3 페이지 응답 지연

### SLI

페이지 HTTP 요청의 응답시간을 측정한다.

```text
Page Response Time
- p75
```

### 선정 이유

페이지가 최종적으로 정상 응답하더라도 응답시간이 지나치게 길면 정상적인 사용자 경험이라고 보기 어렵다.

Need U에서는 로그인, AI 대화, 추천 확인 등의 사용자 흐름이 페이지 이동과 함께 진행되므로 페이지 성공 여부뿐 아니라 **페이지 응답속도도 별도로 관리해야 한다.**

단, 여기서 측정하는 HTTP 응답시간은 브라우저 렌더링, JavaScript 실행, Hydration, LCP 등의 실제 화면 렌더링 성능과는 구분한다.

---

## 2.4 Backend API 성공률

### SLI

```text
서버 오류 없이 처리된 일반 Backend 요청 수
────────────────────────────────
전체 일반 Backend 요청 수
```

서버 reliability 관점에서는 다음을 실패 요청으로 판단한다.

```text
5xx
Timeout
Connection Failure
```

`4xx`는 서버 장애율과 분리하여 별도의 client error 지표로 관측한다.

### 선정 이유

Need U의 사용자 정보, 친구 정보, 추천 정보 등 주요 기능은 Spring Boot와 MySQL을 통해 처리된다.

`/actuator/health`가 정상이어도 실제 DB 조회와 비즈니스 로직을 수행하는 API에서는 장애가 발생할 수 있다.

따라서 Health Check가 아니라 **실제 사용자 API 요청의 성공 여부**를 기준으로 Backend 신뢰성을 측정한다.

---

## 2.5 Backend API 응답 지연

### SLI

```text
Backend API Response Time
- p95
- p99
```

### 선정 이유

Need U의 핵심 사용자 흐름에서는 여러 Backend API가 연속적으로 호출된다.

따라서 개별 API의 지연이 증가하면 전체 사용자 흐름의 완료시간도 증가한다.

또한 평균 응답시간만 사용하면 일부 매우 느린 요청이 평균값에 가려질 수 있다.

Google SRE에서는 일반적인 요청의 성능뿐 아니라 **Long-tail Latency를 함께 관리하기 위해 여러 Latency Threshold를 사용하는 방법**을 설명한다.

따라서 Need U에서는 다음 두 구간을 함께 관리한다.

```text
p95
→ 대부분의 Backend 요청 성능

p99
→ 느린 일부 요청의 Tail Latency
```

> **근거**
> - [Google SRE Workbook - Implementing SLOs](https://sre.google/workbook/implementing-slos/)

---

## 2.6 AI API 성공률 및 응답 지연

AI 요청은 일반 Backend API와 별도로 관리한다.

```text
Spring Boot
 ↓
FastAPI
 ├─ PostgreSQL
 ├─ Redis
 └─ External AI
```

### 선정 이유

AI 기능은 일반 Backend보다 의존성이 많으며 External AI의 응답시간과 장애는 Need U 내부 인프라가 직접 통제하기 어렵다.

AI Latency를 일반 Backend Latency와 합치면 Spring Boot + MySQL 자체의 성능과 외부 AI 때문에 발생한 지연을 구분하기 어렵다.

따라서 AI API의 성공률과 응답 지연은 일반 Backend와 분리하여 관측한다.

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

---

## 3.2 평가 기간: 28일 Rolling Window

Need U에서는 SLO 평가 기간으로 **최근 28일 Rolling Window**를 사용한다.

Google SRE Workbook에서는 Rolling Window 방식의 SLO 평가 기간을 설명하며, 정수 주 단위의 기간을 사용하면 각 평가 구간에 동일한 수의 주말이 포함된다는 장점이 있다고 설명한다.

Need U에서는 이를 참고하여 다음과 같이 설정한다.

```text
28일 = 4주
```

이를 통해 최근 서비스 상태가 지속적으로 SLO 계산에 반영되도록 한다.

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

단, 99%가 모든 서비스에 적용되는 절대적인 업계 표준이라는 의미는 아니다.

Need U V1은 현재 다음 구조로 운영된다.

```text
Single EC2
Single AZ
Load Balancer 없음
Failover 없음
```

AWS의 EC2 SLA에서 Single EC2 Instance에 대한 Instance-Level SLA는 **99.5%**이다.

> **근거**
> - [AWS - Compute Service Level Agreement](https://aws.amazon.com/compute/sla/)

AWS의 99.5%는 EC2 인스턴스 자체에 대한 SLA이며, 해당 인스턴스에서 실행되는 Need U 전체 서비스의 가용성을 보장하는 값은 아니다.

따라서 Need U에서는 다음 두 가지를 함께 고려한다.

```text
Google SRE의 99% Availability SLO 사례
+
Need U V1의 Single EC2 / Single AZ 구조
↓
초기 Reliability SLO = 99.0%
```

### Error Budget

28일 동안 99%의 시간 기반 SLO를 적용하면 다음과 같다.

```text
28일 = 40,320분

Error Budget
= 40,320 × 0.01
= 403.2분
≈ 6시간 43분
```

요청 기반 성공률에서는 전체 요청 중 **1%가 Error Budget**이 된다.

---

## 3.4 페이지 응답시간: p75 ≤ 800ms

### SLO

```text
75% of Page Requests ≤ 800ms
```

web.dev에서는 TTFB(Time to First Byte)에 대해 대부분의 사이트가 **0.8초 이하**를 목표로 할 것을 rough guide로 제시하며, 사용자 경험 평가는 **75번째 Percentile**을 기준으로 판단한다.

따라서 Need U 페이지의 초기 응답시간 목표를 다음과 같이 설정한다.

```text
p75 ≤ 800ms
```

> **근거**
> - [web.dev - Time to First Byte (TTFB)](https://web.dev/articles/ttfb)

단, web.dev의 TTFB와 Need U에서 Nginx 또는 k6로 측정하는 전체 HTTP Request Duration은 측정 범위가 완전히 동일하지 않다.

따라서 `800ms`는 **페이지 응답 성능의 외부 Benchmark**로 활용하되 두 지표가 동일하다고 해석하지 않는다.

또한 다음과 같이 실측되지 않은 시간을 임의로 분배하여 목표값을 도출하지 않는다.

```text
Network = 200ms
Nginx = 10ms
Next.js = 150ms
```

---

## 3.5 Backend API 응답시간: p95 ≤ 500ms

### SLO

```text
95% of Backend API Requests ≤ 500ms
```

Google Cloud의 공식 Request-based Latency SLO 예제에서는 다음 목표를 사용한다.

```text
98% of Requests < 500ms
```

즉, `500ms`는 실제 Google Cloud 공식 SLO 예제에서 사용되는 Latency Threshold이다.

> **근거**
> - [Google Cloud - Using logs-based metrics for SLOs](https://docs.cloud.google.com/stackdriver/docs/solutions/slo-monitoring/sli-metrics/logs-based-metrics)

단, Google Cloud 예제는 정확히 `98% < 500ms`이며 **Google이 일반 Backend API에 `p95 ≤ 500ms`를 표준으로 권장한다는 의미는 아니다.**

Need U V1은 하나의 `t3.medium`에서 Frontend, Backend, AI 및 DB가 함께 동작한다.

따라서 외부 공식 사례의 `500ms` Threshold와 현재 V1 인프라 구조를 함께 고려하여 다음을 초기 Backend API SLO로 설정한다.

```text
p95 ≤ 500ms
```

선정 과정은 다음과 같다.

```text
Google Cloud 공식 SLO 사례
98% < 500ms
        +
Need U V1
Single EC2 / t3.medium
        ↓
Need U 초기 Backend SLO
p95 ≤ 500ms
```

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

따라서 Backend API의 Latency를 다음 두 단계로 관리한다.

```text
p95 ≤ 500ms
→ 대부분의 Backend 요청 성능 관리

p99 ≤ 1,000ms
→ 느린 Tail 요청 관리
```

이를 통해 평균값만으로는 확인하기 어려운 일부 느린 요청까지 관리한다.

---

## 3.7 AI SLO

### 성공률

AI API의 초기 성공률 SLO는 다음과 같이 설정한다.

```text
AI API 성공률 ≥ 99.0%
```

Google SRE Workbook의 HTTP Server Availability SLO 사례에서 사용하는 `99%`를 외부 참고값으로 사용하고, 일반 Backend와 동일한 초기 Reliability 목표를 적용한다.

> **근거**
> - [Google SRE Workbook - SLO Document](https://sre.google/workbook/slo-document/)

### 응답 지연

AI 요청에는 다음 구성 요소가 포함된다.

```text
FastAPI
PostgreSQL
Redis
External AI
```

따라서 일반적인 Spring Boot + MySQL API에 설정한 다음 기준을 AI API에 그대로 적용하지 않는다.

```text
p95 ≤ 500ms
p99 ≤ 1,000ms
```

AI 응답시간은 일반 Backend와 별도의 Latency Distribution으로 측정한다.

---

# 4. 인프라 및 DB 운영 지표

CPU, Memory, DB Connection 등은 사용자가 직접 경험하는 서비스 수준이 아니므로 **SLO로 정의하지 않는다.**

대신 SLO 위반이 발생했을 때 원인을 분석하기 위한 운영 지표로 사용한다.

---

## 4.1 현재 V1 Baseline

현재 운영 서버에서 확인한 특정 시점의 값은 다음과 같다.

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

Need U는 하나의 `t3.medium`에 여러 구성 요소가 함께 존재하므로 하나의 프로세스에서 발생한 자원 사용 증가가 다른 프로세스에도 영향을 줄 수 있다.

특히 현재 Swap이 없으므로 부하 테스트에서는 Memory 사용량을 함께 관측한다.

---

## 4.3 Spring Boot / MySQL

Backend API의 성공률 또는 Latency SLO가 악화될 경우 다음을 확인한다.

```text
Spring Boot
- CPU
- Memory
- JVM Heap
- GC
- Thread

MySQL
- Threads_connected
- Threads_running
- Connection Usage
- Query Latency
- Lock
```

현재 MySQL은 다음과 같이 측정되었다.

```text
Threads_connected = 11
Threads_running   = 2
max_connections   = 151
```

따라서 측정 당시 Connection 고갈 상태는 아니었다.

현재 다음 설정도 확인되었다.

```text
Slow_queries    = 0
slow_query_log  = OFF
long_query_time = 10s
```

`Slow_queries=0`이지만 Slow Query Log가 비활성화되어 있고 기준값도 10초이므로 이를 **수백 ms 단위의 쿼리 성능이 정상이라는 근거로 사용하지 않는다.**

---

## 4.4 PostgreSQL / Redis

PostgreSQL은 Spring Boot의 일반 Backend 저장소가 아니라 **AI 측 데이터 경로의 운영 상태를 확인하기 위한 지표**로 사용한다.

PostgreSQL에서는 다음을 관측한다.

```text
Connections
Active Connections
Transaction
Cache Hit Ratio
Lock Wait
Query Latency
```

현재 `needu_vector`에서는 다음 상태가 확인되었다.

```text
Server Connections        = 9 / 100
needu_vector Backends      = 1
Lock Wait                  = 0
Database Size              = 191 MB
Buffer Cache Hit Ratio     ≈ 99.95%
```

Redis에서는 다음을 관측한다.

```text
Memory
Connected Clients
Eviction
Hit / Miss
Command Latency
```

AI SLI가 악화될 경우 이를 통해 FastAPI, PostgreSQL, Redis 또는 External AI 중 어느 계층에서 문제가 발생했는지 분석한다.

---

# 5. SLO 측정 및 검증

## 5.1 최종 SLO

| SLI | SLO | 수치 선정 근거 |
| --- | --- | --- |
| 서비스 도달 가능성 | **≥ 99.0%** | Google SRE 99% Availability 사례 + V1 구조 |
| 페이지 성공률 | **≥ 99.0%** | Google SRE Availability 사례 + V1 내부 목표 |
| 페이지 응답시간 | **p75 ≤ 800ms** | web.dev TTFB 0.8초 기준 |
| Backend 성공률 | **≥ 99.0%** | Google SRE Availability 사례 + V1 내부 목표 |
| Backend 응답시간 | **p95 ≤ 500ms** | Google Cloud `98% < 500ms` SLO 사례 참고 |
| Backend Tail Latency | **p99 ≤ 1,000ms** | Google SRE `99% < 1,000ms` 사례 |
| AI 성공률 | **≥ 99.0%** | Google SRE Availability 사례를 초기 목표로 참고 |
| 평가 기간 | **28일 Rolling** | Google SRE Rolling Window 설계 참고 |

### 근거 자료

- [Google SRE Workbook - Implementing SLOs](https://sre.google/workbook/implementing-slos/)
- [Google SRE Workbook - SLO Document](https://sre.google/workbook/slo-document/)
- [Google Cloud - Using logs-based metrics for SLOs](https://docs.cloud.google.com/stackdriver/docs/solutions/slo-monitoring/sli-metrics/logs-based-metrics)
- [web.dev - Time to First Byte (TTFB)](https://web.dev/articles/ttfb)
- [AWS - Compute Service Level Agreement](https://aws.amazon.com/compute/sla/)

---

## 5.2 부하 테스트를 통한 검증

SLO 수치는 부하 테스트 결과를 보고 임의로 만드는 것이 아니라 **외부 Benchmark와 Need U V1 구조를 기준으로 먼저 설정한다.**

부하 테스트에서는 현재 V1 인프라가 설정한 SLO를 어느 수준의 트래픽까지 만족할 수 있는지를 검증한다.

k6에서는 다음을 측정한다.

```text
Traffic
- RPS
- VU

Backend
- Success Rate
- p50
- p95
- p99

Infrastructure
- EC2 CPU / Memory
- Spring Boot CPU / Memory
- MySQL Connection / Query
```

부하를 단계적으로 증가시키면서 다음 조건이 발생하는 시점을 확인한다.

```text
Backend Success Rate < 99%

또는

Backend p95 > 500ms

또는

Backend p99 > 1,000ms
```

해당 시점부터 현재 V1 인프라가 설정한 Backend SLO를 만족하지 못한다고 판단한다.

동시에 CPU, Memory, JVM 및 MySQL 상태를 비교하여 **SLO 위반을 발생시킨 병목 지점**을 확인한다.

---

## 5.3 정리

Need U V1에서는 사용자 관점의 서비스 품질을 다음과 같이 판단한다.

```text
사용자가 정상적으로 서비스를 사용할 수 있는가?
        ↓
Availability / Success Rate

사용자가 과도하게 기다리지 않는가?
        ↓
Latency

SLO를 만족하지 못한 원인은 무엇인가?
        ↓
EC2 CPU / Memory
Spring Boot
MySQL
FastAPI
PostgreSQL
Redis
```

따라서 **성공률과 응답 지연을 SLI/SLO로 관리하고 CPU, Memory, DB 상태는 SLO 위반 원인을 분석하기 위한 운영 지표로 분리한다.**

Need U V1의 초기 목표는 다음과 같다.

```text
Service / Page / Backend / AI
Success Rate ≥ 99%

Page
p75 ≤ 800ms

Backend
p95 ≤ 500ms
p99 ≤ 1,000ms

Evaluation Window
28-day Rolling Window
```

이후 k6 부하 테스트를 통해 **Need U V1이 위 SLO를 실제로 만족하는지, 어느 RPS부터 SLO를 위반하는지, 그때 어떤 자원이 병목이 되는지**를 검증한다.