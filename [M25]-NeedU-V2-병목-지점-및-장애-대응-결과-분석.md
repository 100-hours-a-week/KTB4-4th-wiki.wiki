
# [M25] NeedU V2 Backend 병목 지점 및 장애 대응 결과 분석

## 목차

1. [개요](#1-개요)
2. [분석 대상 및 환경](#2-분석-대상-및-환경)
3. [부하 테스트 결과 요약](#3-부하-테스트-결과-요약)
4. [200 RPS 초기 성능 저하 분석](#4-200-rps-초기-성능-저하-분석)
5. [500 RPS CPU 포화 및 커넥션 대기 분석](#5-500-rps-cpu-포화-및-커넥션-대기-분석)
6. [고부하 구간 병목 분석](#6-고부하-구간-병목-분석)
7. [Auto Scaling 및 Task 교체 분석](#7-auto-scaling-및-task-교체-분석)
8. [병목 원인 종합](#8-병목-원인-종합)
9. [개선 방안 및 후속 검증](#9-개선-방안-및-후속-검증)
10. [결론](#10-결론)

---

## 1. 개요

2026년 10월 24일부터 25일까지 NeedU V2 Staging 환경에서 Backend 조회 API 4종을 대상으로 부하 테스트를 수행했다.

테스트 결과 500 RPS 재검증에서는 모든 성능 기준을 충족했으나, 일부 테스트에서는 Backend CPU 포화, HikariCP 커넥션 대기, 응답 지연 및 ECS Task 교체가 발생했다.

본 문서에서는 [M18] 다중 인스턴스 환경 부하 테스트 결과를 바탕으로 이러한 현상의 발생 원인과 서비스에 미친 영향을 분석한다.

### 1.1 분석 목적

- Backend Task별 CPU 사용률 및 응답 시간 편차 분석
- JVM 워밍업 상태와 초기 성능 저하의 관계 분석
- HikariCP 커넥션 대기와 응답 지연의 관계 분석
- RDS MySQL의 병목 여부 검토
- Auto Scaling이 고부하 대응에 미친 영향 분석
- ALB Target Unhealthy 및 ECS Task 교체 상황 분석
- 개선 방안과 후속 검증 항목 도출

### 1.2 M18과 M25의 차이

| 구분 | M18 | M25 |
|---|---|---|
| 목적 | 부하 테스트 수행 및 결과 정리 | 병목 원인 및 장애 영향 분석 |
| 주요 내용 | RPS, p95, p99, 실패율 | CPU, JVM, HikariCP, RDS |
| Task 분석 | Task 수 및 Scaling 이벤트 | Task별 성능 차이와 원인 |
| 장애 분석 | 발생 현상 기록 | 영향 및 원인 가설 분석 |
| 결과 | PASS/FAIL 판정 | 개선 방안 및 추가 검증 |

---

## 2. 분석 대상 및 환경

### 2.1 테스트 환경

| 항목 | 구성 |
|---|---|
| 환경 | NeedU V2 Staging |
| Region | ap-northeast-2 |
| ECS Cluster | `needu-staging-cluster` |
| ECS Service | `needu-staging-backend` |
| Backend | Spring Boot |
| 실행 환경 | ECS Fargate |
| 기본 Task 수 | 2개 |
| Task별 사양 | 1 vCPU / 2 GiB |
| Load Balancer | ALB |
| Database | RDS MySQL |
| Connection Pool | HikariCP |
| Cache | Caffeine, ElastiCache Redis |
| 부하 테스트 도구 | k6 |

### 2.2 분석 대상 API

| API | Method | 요청 비율 |
|---|---|---:|
| 친구 목록 조회 | GET | 25% |
| 친구 상세 조회 | GET | 25% |
| 개인 추천 조회 | GET | 25% |
| 선물 추천 조회 | GET | 25% |

하나의 k6 Iteration에서 위 4개 API를 순차적으로 호출했다.

이번 분석은 해당 조회 API 4종으로 범위를 한정한다.

AI 대화 API, 데이터 쓰기 API 및 기타 서비스는 분석 대상에 포함하지 않는다.

### 2.3 분석에 사용한 지표

- k6: 실제 RPS, p95, p99, HTTP 실패, Dropped Iterations
- ALB Access Log: Task별 요청 수, 응답 시간, HTTP 상태 코드
- CloudWatch: ECS 및 RDS 지표
- Container Insights: Task별 CPU 및 Memory
- Micrometer: JVM 및 HikariCP 지표
- ECS Service Events: Task 시작, 종료, 교체
- Application Auto Scaling: Desired Count 변경 및 경보 원인

---

## 3. 부하 테스트 결과 요약

### 3.1 전체 결과

| 목표 RPS | 실제 RPS | p95 | p99 | 실패 | Dropped | 판정 |
|---|---:|---:|---:|---:|---:|---|
| 100 | 약 100 | 48.61ms | 111.20ms | 0 | 0 | PASS |
| 200 1차 | 191.10 | 284.35ms | 1.36s | 0 | 0 | FAIL |
| 200 재검증 | 199.62 | 37.08ms | 54.52ms | 0 | 0 | PASS |
| 300 | 299.29 | 41.99ms | 80.24ms | 0 | 0 | PASS |
| 400 | 399.00 | 36.85ms | 67.29ms | 0 | 0 | PASS |
| 500 1차 | 419.40 | 3.47s | 5.09s | 21 | 5,845 | FAIL |
| 500 재검증 | 498.56 | 80.93ms | 174.54ms | 0 | 0 | PASS |
| 700 | 697.14 | 108.30ms | 282.78ms | 7 | 89 | FAIL |
| 600 | 544.15 | 4.82s | 6.81s | 154 | 3,990 | FAIL |
| 548 | 483.99 | 5.84s | 약 7.90s | 346 | 4,613 | FAIL |
| 524 | 390.58 | 7.73s | 약 10s | 2,815 | 8,672 | FAIL |

### 3.2 주요 분석 대상

| 현상 | 발생 테스트 | 주요 관측 지표 |
|---|---|---|
| 초기 CPU 급증 | 200 RPS 1차 | CPU 93.9%, p99 1.36s |
| Task별 성능 편차 | 500 RPS 1차 | Task별 p95 4,088ms / 38ms |
| CPU 포화 | 500·524 RPS | CPU 약 100% |
| HikariCP 커넥션 대기 | 500·700·524 RPS | Pending 증가 |
| Auto Scaling 지연 | 700 RPS | 테스트 종료 후 신규 Target 등록 |
| Target Unhealthy | 524 RPS | ECS Task 교체 발생 |

---

## 4. 200 RPS 초기 성능 저하 분석

### 4.1 발생 현상

최초 200 RPS 테스트에서는 HTTP 실패와 Dropped Iterations가 발생하지 않았지만 p99가 1.36초로 증가하여 성능 기준을 충족하지 못했다.

Backend Task별 CPU 사용률은 최대 93.9%, 81.6%까지 상승했다.

반면 재검증에서는 p99 54.52ms, CPU 최대 약 30% 수준으로 안정되었다.

### 4.2 실행 조건 비교

| 항목 | 최초 테스트 | 재검증 |
|---|---|---|
| Backend 상태 | 재배포 직후 | 사전 부하 수행 |
| 본 테스트 전 요청 수 | 2건 | 약 30,000건 |
| CPU 최대 | 93.9% | 약 29.8% |
| p99 | 1.36s | 54.52ms |
| 판정 | FAIL | PASS |

### 4.3 원인 분석

Backend는 Spring Boot 기반 Java 애플리케이션으로 신규 Task 실행 후 실제 요청을 처리하면서 클래스 로딩, JIT 컴파일 및 주요 실행 경로 초기화가 진행될 수 있다.

최초 테스트에서는 신규 Task가 충분한 사전 요청을 처리하지 않은 상태에서 200 RPS가 적용되었다.

반면 재검증에서는 약 30,000건의 사전 요청을 처리한 이후 본 테스트를 진행했다.

또한 Caffeine 캐시는 Task 내부 메모리에 존재하므로 신규 Task로 교체되면 초기화된다.

따라서 JVM 워밍업과 애플리케이션 내부 캐시 준비 상태의 차이가 성능에 영향을 주었을 가능성이 높다.

### 4.4 원인 판단

**가장 유력한 원인은 신규 Backend Task의 워밍업 부족이다.**

다만 두 테스트의 Backend 이미지가 달랐으므로 코드 변경의 영향까지 완전히 배제할 수는 없다.

또한 JVM JIT, 클래스 로딩 및 Caffeine 캐시가 각각 얼마나 영향을 주었는지는 측정하지 못했다.

### 4.5 개선 방향

- Backend 배포 이후 사전 워밍업 절차 적용
- ALB Healthy 상태와 실제 애플리케이션 워밍업 완료 여부 구분
- 동일 이미지와 Task 수를 유지한 반복 테스트
- 초기 CPU 및 p95·p99 시계열 비교

---

## 5. 500 RPS CPU 포화 및 커넥션 대기 분석

### 5.1 최초 테스트 결과

2026년 10월 24일 500 RPS 최초 테스트에서 실제 처리량은 419.40 RPS에 그쳤다.

p95는 3.47초, p99는 5.09초였으며 HTTP 실패 21건과 Dropped Iterations 5,845건이 발생했다.

### 5.2 Task별 성능 편차

ALB Access Log를 분석한 결과 두 Backend Task는 각각 63,316건의 요청을 처리했다.

| 항목 | Task A | Task B |
|---|---:|---:|
| Task ID | `f755e476...` | `fad942f1...` |
| 요청 수 | 63,316 | 63,316 |
| p95 | 4,088ms | 38ms |
| CPU | 약 100% | 상대적으로 낮음 |

두 Task가 동일한 요청 수를 처리했음에도 p95 응답 시간은 약 108배 차이가 발생했다.

이는 ALB의 요청 수 분산 자체보다는 특정 Task의 요청 처리 지연이 주요 문제였음을 보여준다.

### 5.3 CPU 포화

특정 Backend Task의 CPU 사용률이 약 100%까지 상승했다.

CPU 포화 구간에서 요청 처리 지연과 타임아웃이 함께 발생했다.

CPU 사용률이 높아지면 요청 처리 스레드가 충분한 실행 시간을 확보하지 못하고, 요청 처리 시간이 증가할 수 있다.

따라서 CPU 포화는 최초 500 RPS 실패에서 확인된 주요 성능 저하 요인이다.

### 5.4 HikariCP 커넥션 대기

최초 테스트에서는 HikariCP Pending Connections가 크게 증가한 기록이 있다.

기존 분석에서는 최대 약 185까지 증가한 것으로 기록되었으나 해당 값의 Task별 집계 기준은 추가 확인이 필요하다.

HikariCP Pending 증가는 DB 커넥션을 확보하지 못한 요청이 대기하고 있음을 의미한다.

이러한 대기는 응답 시간을 증가시키며, 응답 지연은 동시 요청 누적으로 이어질 수 있다.

다만 CPU 포화와 커넥션 대기 중 무엇이 먼저 발생했는지는 확정하지 못했다.

### 5.5 RDS MySQL 병목 여부

최초 500 RPS 테스트 시간대의 RDS 지표는 다음과 같다.

| 시각(KST) | CPU | Connections |
|---|---:|---:|
| 22:06 | 5.17% | 30 |
| 22:07 | 4.27% | 20 |
| 22:08 | 7.27% | 20 |
| 22:09 | 20.21% | 20 |
| 22:10 | 24.91% | 20 |
| 22:11 | 31.81% | 20 |
| 22:12 | 30.69% | 20 |
| 22:13 | 22.75% | 20 |

RDS CPU는 최대 31.81% 수준이었다.

따라서 RDS 전체 CPU가 지속적으로 포화되었다는 증거는 확인되지 않았다.

하지만 SQL 실행시간, Lock 및 커넥션 점유 시간을 별도로 분석하지 않았으므로 DB 관련 병목을 완전히 배제할 수는 없다.

### 5.6 k6 VU 부족과 처리량 감소

최초 테스트에서는 최대 500 VU에 도달했다.

응답 시간이 증가하면서 VU가 기존 요청에 오래 점유되었고 예정된 Iteration을 시작하지 못했다.

이로 인해 Dropped Iterations 5,845건이 발생했다.

따라서 k6 VU 부족은 단독 원인이라기보다 서버 측 응답 지연과 함께 나타난 현상으로 해석할 수 있다.

### 5.7 재검증 결과

2026년 10월 25일 500 RPS 재검증에서는 다음 결과를 기록했다.

| 항목 | 결과 |
|---|---:|
| 실제 RPS | 498.56 |
| p95 | 80.93ms |
| p99 | 174.54ms |
| HTTP 실패 | 0 |
| Dropped Iterations | 0 |
| 판정 | PASS |

재검증은 Backend Task 2개로 진행되었다.

테스트 종료 후 09:59:25.027 KST에 CPU High Alarm으로 Desired Count가 2개에서 3개로 증가했다.

따라서 세 번째 Task 증설은 500 RPS 재검증 성공에 기여하지 않았다.

### 5.8 최종 판단

**최초 500 RPS 실패 당시 특정 Task의 CPU 포화와 HikariCP 커넥션 대기가 함께 발생했으며, 이것이 응답 지연을 심화시켰을 가능성이 높다.**

다만 재검증에서는 동일한 목표 부하를 Task 2개로 정상 처리했으므로 500 RPS가 Task 2개의 절대 처리 한계라고 볼 수 없다.

정확한 최초 병목과 재검증 성공 원인을 확정하려면 두 테스트의 JVM·CPU·HikariCP 시계열을 동일 기준으로 비교해야 한다.

---

## 6. 고부하 구간 병목 분석

### 6.1 700 RPS

700 RPS 테스트에서는 실제 697.14 RPS를 처리했다.

p95는 108.30ms, p99는 282.78ms였지만 HTTP 실패 7건과 Dropped Iterations 89건이 발생했다.

Backend CPU는 최대 약 78~82%였고 HikariCP Pending은 최대 74로 관측되었다.

이는 일부 요청에서 DB 커넥션 대기가 발생했음을 의미한다.

그러나 SQL 실행시간과 커넥션 점유 시간에 대한 분석이 부족하므로 커넥션 대기의 직접 원인은 확정하지 않았다.

### 6.2 600 RPS

600 RPS 테스트에서는 실제 544.15 RPS를 처리했다.

p95는 4.82초, p99는 6.81초로 증가했다.

HTTP 실패 154건과 Dropped Iterations 3,990건이 발생했다.

Backend CPU 사용률이 높은 수준으로 상승하고 HikariCP Pending도 증가했다.

### 6.3 548 RPS

548 RPS 테스트에서는 실제 483.99 RPS를 처리했다.

p95는 5.84초였으며 HTTP 실패 346건과 Dropped Iterations 4,613건이 발생했다.

테스트 종료 이후 CPU High Alarm으로 Auto Scaling이 발생했다.

### 6.4 524 RPS

524 RPS 테스트에서는 실제 390.58 RPS를 처리했다.

p95는 7.73초였으며 HTTP 실패 2,815건과 Dropped Iterations 8,672건이 발생했다.

#### CPU 사용률

| 시각(KST) | Backend CPU Maximum |
|---|---:|
| 12:58 | 99.83% |
| 12:59 | 100.02% |
| 13:00 | 100.15% |
| 13:01 | 104.66% |
| 13:02 | 100.11% |
| 13:03 | 100.02% |

CPU가 테스트 구간 내내 약 100% 수준으로 포화되었다.

HikariCP Pending Connections는 Task별 최대 189와 77로 관측되었다.

#### ALB 응답 코드

| HTTP 상태 코드 | 건수 |
|---|---:|
| 200 | 119,741 |
| 460 | 2,785 |
| 5xx | 0 |

HTTP 460은 클라이언트가 ALB 응답을 기다리다가 연결을 먼저 종료한 경우다.

이번 테스트에서는 응답 지연과 클라이언트 측 타임아웃이 관련되었을 가능성이 있다.

### 6.5 고부하 결과 해석

500 RPS 재검증에서는 성능 기준을 충족했지만 524·548·600 RPS에서는 응답 지연과 목표 처리량 미달이 발생했다.

다만 테스트별 Task 상태와 Scaling 이벤트가 다르므로 최대 안정 처리량이 정확히 500 RPS라고 확정할 수는 없다.

동일한 실행 조건에서 반복 검증이 필요하다.

---

## 7. Auto Scaling 및 Task 교체 분석

### 7.1 Auto Scaling 동작 확인

Application Auto Scaling에서 다음 Scale-out 이력을 확인했다.

| 날짜 | 시각(KST) | Desired Count |
|---|---|---|
| 10/24 | 21:48:25 | 2 → 3 |
| 10/25 | 09:59:25.027 | 2 → 3 |
| 10/25 | 11:44:25.032 | 2 → 3 |
| 10/25 | 12:10:25.029 | 2 → 3 |

모두 CPU High Alarm에 의한 Scale-out으로 기록되었다.

### 7.2 700 RPS Scale-out 지연

| 시각(KST) | 이벤트 |
|---|---|
| 21:47:49 | 700 RPS 테스트 종료 |
| 21:48:25 | Desired Count 2 → 3 |
| 21:48:29 | 신규 Task 시작 |
| 21:49:26 | ALB Target 등록 |
| 21:50:33 | ECS Steady State |

Scale-out이 발생했지만 신규 Task가 ALB에 등록된 시점은 테스트 종료 이후였다.

따라서 해당 700 RPS 테스트의 처리 성능에는 세 번째 Task가 기여하지 않았다.

### 7.3 500 RPS 재검증 이후 Scale-out

| 시각(KST) | 이벤트 |
|---|---|
| 약 09:53~09:58 | 500 RPS 재검증 |
| 09:59:25.027 | Desired Count 2 → 3 |
| 10:15:08.130 | Desired Count 3 → 2 |

500 RPS 재검증은 Task 2개로 PASS했다.

그러나 테스트 종료 후 CPU High Alarm으로 Scale-out이 발생했다.

이는 응답 시간 기준을 충족하더라도 CPU 기반 Auto Scaling 조건은 충족할 수 있음을 보여준다.

### 7.4 524 RPS Task 교체

524 RPS 테스트에서는 ALB Unhealthy Target이 발생하고 ECS가 Backend Task를 교체했다.

| 시각(KST) | 이벤트 |
|---|---|
| 12:59 | ALB Unhealthy Target 1개 |
| 13:00:34.897 | Task 교체 시작 |
| 13:01:14.121 | 신규 Target 등록 |
| 13:02:20.573 | 기존 Task 중지 이벤트 |
| 13:02:29.983 | Target Draining |
| 13:02:30.060 | ECS Steady State |
| 13:03:26 | k6 테스트 종료 |
| 13:03:35.037 | Graceful Shutdown 시작 |

기존 Task는 Graceful Shutdown을 수행했다.

애플리케이션 크래시를 입증하는 로그는 확인되지 않았다.

다만 ALB Health Check 실패의 직접적인 원인은 확인되지 않았다.

### 7.5 장애 영향 분석

고부하 상황에서 Task의 CPU 포화와 응답 지연이 발생했고, 524 RPS 테스트에서는 Target Unhealthy 및 Task 교체까지 관측되었다.

이 과정에서 HTTP 460이 다수 발생했지만 Task 교체 자체가 HTTP 460의 직접 원인이라고 확정할 수는 없다.

따라서 Task 교체 전후의 요청 지연과 Health Check 로그를 함께 분석할 필요가 있다.

---

## 8. 병목 원인 종합

### 8.1 확인된 현상과 원인 가설

| 구분 | 확인된 현상 | 유력 원인 또는 분석 방향 | 확정 여부 |
|---|---|---|---|
| 200 RPS | 초기 CPU 급증, p99 증가 | 신규 Task 워밍업 부족 | 유력 |
| 500 RPS | 특정 Task CPU 포화 | Task별 실행 상태 및 CPU 병목 | 부분 확인 |
| 500 RPS | HikariCP Pending 증가 | DB 커넥션 대기 | 현상 확인 |
| 700 RPS | 일부 Timeout, Pending 증가 | 커넥션 대기 및 고부하 영향 | 추가 분석 필요 |
| 524 RPS | CPU 포화, HTTP 460 | 응답 지연 및 클라이언트 연결 종료 | 부분 확인 |
| 524 RPS | Target Unhealthy | Health Check 실패 | 직접 원인 미확정 |
| Auto Scaling | 테스트 종료 후 Scale-out | 경보 평가 및 Task 준비 지연 | 동작 확인 |

### 8.2 핵심 분석 결과

#### 첫째, Task별 처리 성능은 동일하지 않았다.

ALB가 요청을 균등하게 분산하더라도 개별 Task의 CPU 상태와 응답 시간은 크게 다를 수 있다.

#### 둘째, 초기 워밍업 상태가 성능에 영향을 주었을 가능성이 높다.

200 RPS 최초 테스트와 재검증에서는 사전 요청 수와 CPU 사용률에 뚜렷한 차이가 있었다.

#### 셋째, CPU 포화와 DB 커넥션 대기가 함께 관측되었다.

500 RPS 최초 테스트와 524 RPS 테스트에서는 CPU 포화와 HikariCP 대기가 발생했다.

다만 둘 사이의 선후관계는 추가 분석이 필요하다.

#### 넷째, Auto Scaling은 즉각적인 부하 대응을 보장하지 않았다.

700 RPS에서는 Scale-out이 발생했지만 신규 Task가 테스트 종료 이후에 준비되었다.

#### 다섯째, 고부하 상황에서 Task Health가 영향을 받았다.

524 RPS에서는 Target Unhealthy 및 Task 교체가 발생했다.

---

## 9. 개선 방안 및 후속 검증

### 9.1 개선 방안

| 개선 항목 | 근거 | 우선순위 |
|---|---|---|
| Backend 워밍업 표준화 | 200 RPS 초기 지연 | 높음 |
| CPU Hotspot 분석 | 500·524 RPS CPU 포화 | 높음 |
| HikariCP 대기 원인 분석 | Pending 증가 | 높음 |
| Auto Scaling 정책 검토 | 테스트 종료 후 Scale-out | 높음 |
| Health Check 설정 검토 | 524 RPS Task 교체 | 높음 |
| Task별 모니터링 강화 | Task별 p95 및 CPU 편차 | 중간 |

### 9.2 워밍업 개선

Backend 배포 완료 후 바로 고부하를 적용하지 않고 사전 워밍업을 수행한다.

- ALB Target Healthy 확인
- 동일 이미지 SHA와 Task 수 확인
- 100 RPS로 5분간 사전 요청 처리
- 워밍업 후 본 테스트 시작
- CPU·p95·p99 변화 비교

### 9.3 CPU 및 JVM 분석

CPU 포화의 직접적인 원인을 확인하기 위해 다음 항목을 추가 분석한다.

- JFR CPU Profile
- JVM GC 시간
- Thread 상태
- API별 처리 시간
- Task별 CPU 사용률 시계열

### 9.4 HikariCP 분석

- Active Connections
- Pending Connections
- Connection 획득 대기 시간
- Connection 사용 시간
- SQL 실행시간
- DB Lock 및 Slow Query

### 9.5 Auto Scaling 검증

- CPU High Alarm 발생 시각
- Desired Count 변경 시각
- 신규 Task 시작 시각
- ALB Target Healthy 전환 시각
- ECS Steady State 도달 시각
- Scale-in 중 요청 처리 영향

### 9.6 재검증 계획

개선 효과를 확인하기 위해 동일한 이미지 SHA, Task 수, 테스트 API 및 워밍업 조건에서 반복 테스트를 수행한다.

특히 500 RPS 최초 실패 당시의 Task별 CPU 포화가 동일 조건에서 재현되는지 확인하고, 설정 변경 전후의 p95·p99 및 HikariCP 지표를 비교한다.

---

## 10. 결론

2026년 10월 24일부터 25일까지 진행한 Backend 조회 API 4종 부하 테스트에서 여러 성능 저하 현상을 확인했다.

200 RPS 최초 실패에서는 신규 Task의 워밍업 부족이 가장 유력한 원인으로 분석되었다.

500 RPS 최초 실패에서는 특정 Task의 CPU 포화, 응답 시간 편차 및 HikariCP 커넥션 대기가 관측되었다.

반면 재검증에서는 Task 2개로 498.56 RPS를 정상 처리했으며, 세 번째 Task 증설은 테스트 종료 이후 발생했다.

700 RPS에서는 Auto Scaling이 동작했지만 신규 Task가 테스트 종료 이후에 ALB에 등록되었다.

524 RPS에서는 CPU 포화와 함께 Target Unhealthy 및 ECS Task 교체가 발생했다.

이를 통해 **다중 Task 환경에서는 Task 수뿐 아니라 개별 Task의 실행 상태, JVM 워밍업, CPU 포화, DB 커넥션 대기 및 Auto Scaling 동작 시점이 성능에 영향을 미칠 수 있음을 확인했다.**

다만 현재까지의 관측 결과만으로 모든 병목의 직접적인 원인을 확정하지는 못했다.

향후 JVM·HikariCP·SQL 실행시간 분석과 동일 조건의 반복 테스트를 통해 원인 가설을 검증하고, 개선 사항 적용 전후의 성능을 비교할 예정이다.
