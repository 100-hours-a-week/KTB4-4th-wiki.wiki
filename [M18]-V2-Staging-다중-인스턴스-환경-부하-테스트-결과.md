# [M18] V2 Staging 다중 인스턴스 환경 부하 테스트 결과

## 목차

1. [개요](#1-개요)
2. [테스트 환경 및 구성](#2-테스트-환경-및-구성)
3. [테스트 시나리오 및 평가 기준](#3-테스트-시나리오-및-평가-기준)
4. [단계별 부하 테스트 결과](#4-단계별-부하-테스트-결과)
5. [주요 테스트 결과 분석](#5-주요-테스트-결과-분석)
6. [다중 인스턴스 환경 검증](#6-다중-인스턴스-환경-검증)
7. [테스트 한계 및 후속 검증](#7-테스트-한계-및-후속-검증)
8. [결론](#8-결론)

---

## 1. 개요

2026년 10월 24일부터 25일까지 NeedU V2 Staging 환경에서 ECS Fargate 기반 Backend 다중 Task의 부하 처리 성능을 검증했다.

V1에서는 Frontend, Backend, AI Server가 단일 EC2에서 실행되었으나, V2에서는 각 서비스를 ECS로 분리하고 ALB를 통해 요청을 분산하도록 구성했다.

이번 테스트에서는 Backend Task 2개를 기준으로 HTTP 요청량을 단계적으로 증가시키며 처리량, 응답 시간, 오류율 및 다중 Task 환경의 안정성을 측정했다.

### 1.1 테스트 목적

- ECS Backend Task 2개의 요청 처리 성능 검증
- ALB 기반 다중 Task 요청 분산 확인
- 부하 증가에 따른 p95·p99 응답 시간 측정
- HTTP 실패율 및 Dropped Iterations 확인
- Backend CPU, HikariCP, RDS 지표 관측
- Auto Scaling 및 ECS Task 상태 변화 확인
- 성능 기준을 충족하는 부하 범위 확인

### 1.2 주요 결과

| 항목 | 결과 |
|---|---|
| 테스트 기간 | 2026-10-24 ~ 2026-10-25 |
| 환경 | V2 Staging |
| 도구 | k6 |
| 실행 방식 | Constant Arrival Rate |
| 테스트 대상 | Backend 조회 API 4종 |
| 초기 Backend Task | 2개 |
| Task별 사양 | 1 vCPU / 2 GiB |
| 최고 정상 처리 목표 | 500 RPS |
| 500 RPS 재검증 실제 처리량 | 498.56 RPS |
| 500 RPS p95 | 80.93ms |
| 500 RPS HTTP 실패 | 0건 |
| 500 RPS Dropped Iterations | 0건 |
| 524·548·600 RPS | 성능 기준 미충족 |

**최종 결과:** 500 RPS 재검증에서 모든 성능 기준을 충족했으나, 더 높은 목표 부하에서는 응답 지연과 요청 생성 실패가 발생했다.

---

## 2. 테스트 환경 및 구성

### 2.1 인프라 구성

| 구성 요소 | 환경 |
|---|---|
| AWS Region | ap-northeast-2 |
| ECS Cluster | `needu-staging-cluster` |
| ECS Service | `needu-staging-backend` |
| Backend | Spring Boot |
| 실행 환경 | ECS Fargate |
| Backend Task | 초기 2개 |
| Task CPU | 1 vCPU |
| Task Memory | 2 GiB |
| Load Balancer | AWS ALB |
| Backend Port | 8080 |
| 데이터베이스 | RDS MySQL |
| 커넥션 풀 | HikariCP |
| Auto Scaling | ECS Service Auto Scaling |

### 2.2 요청 처리 구조

    k6 Load Generator
            |
            | HTTPS
            v
    Application Load Balancer
            |
            | Target Group
            |
            +----------------------+
            |                      |
            v                      v
    Backend Task A           Backend Task B
    Spring Boot              Spring Boot
    1 vCPU / 2 GiB           1 vCPU / 2 GiB
            |                      |
            +----------+-----------+
                       |
                       v
                   RDS MySQL

ALB가 Backend Task 2개에 요청을 분산하고, 각 Task가 RDS MySQL에 접근하는 구조다.

### 2.3 모니터링 구성

| 도구 | 확인 항목 |
|---|---|
| k6 | RPS, 실패율, p95, p99, Dropped Iterations |
| CloudWatch | ECS CPU·Memory, RDS 및 ALB 지표 |
| Container Insights | Task·컨테이너별 CPU·Memory |
| Grafana | 인프라 및 애플리케이션 지표 |
| ALB Access Log | Target별 요청 수, 응답 코드, 처리 시간 |
| Micrometer | JVM CPU·GC·Thread, HikariCP |
| ECS Service Events | Task 시작·종료·교체·Scaling |

---

## 3. 테스트 시나리오 및 평가 기준

### 3.1 테스트 도구

부하 테스트 도구로 k6를 사용했다.

Constant Arrival Rate 방식으로 초당 일정한 Iteration 시작률을 설정하고, 목표 HTTP RPS를 단계적으로 증가시키는 방식으로 테스트를 수행했다.

### 3.2 테스트 대상 API

| API | HTTP Method |
|---|---|
| 친구 목록 조회 | GET |
| 친구 상세 조회 | GET |
| 개인 추천 조회 | GET |
| 선물 추천 조회 | GET |

하나의 Iteration에서 4개 API를 순차적으로 호출했다.

### 3.3 목표 RPS 설정

    목표 HTTP RPS = Iterations/s × 4개 API

| 목표 HTTP RPS | Iterations/s |
|---|---:|
| 100 | 25 |
| 200 | 50 |
| 300 | 75 |
| 400 | 100 |
| 500 | 125 |
| 524 | 131 |
| 548 | 137 |
| 600 | 150 |

### 3.4 성능 평가 기준

| 지표 | 기준 |
|---|---|
| HTTP 실패율 | 1% 이하 |
| p95 응답 시간 | 300ms 이하 |
| p99 응답 시간 | 1,000ms 이하 |
| Dropped Iterations | 0건 |
| 처리량 | 목표 RPS 수준 유지 |

HTTP 실패와 Dropped Iterations는 별도로 평가했다.

HTTP 실패는 실행된 요청이 정상적으로 처리되지 않은 경우이며, Dropped Iterations는 k6가 예정된 Iteration을 시작하지 못한 경우다.

---

## 4. 단계별 부하 테스트 결과

### 4.1 전체 결과 비교

| 목표 RPS | 일자 | 실제 RPS | p95 | p99 | 실패 | Dropped | 판정 |
|---|---|---:|---:|---:|---:|---:|---|
| 100 | 10/24 | 약 100 | 48.61ms | 111.20ms | 0 | 0 | PASS |
| 200 1차 | 10/24 | 약 191.10 | 284.35ms | 1.36s | 0 | 0 | FAIL |
| 200 재검증 | 10/24 | 199.62 | 37.08ms | 54.52ms | 0 | 0 | PASS |
| 300 | 10/24 | 299.29 | 41.99ms | 80.24ms | 0 | 0 | PASS |
| 400 | 10/24 | 399.00 | 36.85ms | 67.29ms | 0 | 0 | PASS |
| 500 1차 | 10/24 | 약 419.4 | 3.47s | 5.09s | 21 | 5,845 | FAIL |
| **500 재검증** | **10/25** | **498.56** | **80.93ms** | **174.54ms** | **0** | **0** | **PASS** |
| 524 | 10/25 | 390.58 | 7.73s | 약 10s | 2,815 | 8,672 | FAIL |
| 548 | 10/25 | 483.99 | 5.84s | 약 7.90s | 346 | 4,613 | FAIL |
| 600 | 10/25 | 544.15 | 4.82s | 약 6.81s | 154 | 3,990 | FAIL |

테스트별 배포 상태와 ECS Task 상태가 완전히 동일하지 않았으므로, 각 결과를 단일 조건에서 측정한 연속적인 성능 곡선으로 해석하지 않는다.

### 4.2 정상 처리 구간 비교

| 목표 RPS | 실제 RPS | p95 | p99 | 실패율 | 판정 |
|---|---:|---:|---:|---:|---|
| 200 | 199.62 | 37.08ms | 54.52ms | 0% | PASS |
| 300 | 299.29 | 41.99ms | 80.24ms | 0% | PASS |
| 400 | 399.00 | 36.85ms | 67.29ms | 0% | PASS |
| 500 | 498.56 | 80.93ms | 174.54ms | 0% | PASS |

200~500 RPS 재검증에서는 HTTP 실패와 Dropped Iterations 없이 목표 수준의 요청을 처리했다.

500 RPS에서는 p95가 80.93ms까지 증가했지만, 설정한 300ms 기준을 충족했다.

---

## 5. 주요 테스트 결과 분석

### 5.1 100 RPS – 기본 처리 성능

**테스트 시간:** 2026-10-24 15:33~15:38 KST

| 지표 | 결과 |
|---|---:|
| HTTP 요청 | 30,024건 |
| 실패율 | 0% |
| Dropped Iterations | 0 |
| p95 | 48.61ms |
| p99 | 111.20ms |

100 RPS에서 모든 성능 기준을 충족했다.

**판정: PASS**

### 5.2 200 RPS – 최초 지연 및 재검증

**최초 테스트:** 2026-10-24 17:37~17:42 KST

**재검증:** 2026-10-24 약 20:32~20:38 KST (추정)

| 지표 | 최초 | 재검증 |
|---|---:|---:|
| HTTP 요청 | 60,024건 | 60,020건 |
| 실패 | 0건 | 0건 |
| Dropped Iterations | 0 | 0 |
| p95 | 284.35ms | 37.08ms |
| p99 | 1.36s | 54.52ms |
| 판정 | FAIL | PASS |

최초 테스트에서는 p99 기준을 초과했다.

ALB Access Log 분석 결과, 17:37~17:38 KST에 1초 이상 지연된 요청이 집중되었다.

이후 JVM 관측 지표를 보완하고 Backend를 재배포한 뒤 재검증한 결과 모든 성능 기준을 충족했다.

다만 테스트 사이에 다른 Backend 변경 사항도 있었으므로, 성능 개선의 직접적인 원인은 확정하지 않았다.

### 5.3 300 RPS – 처리량 증가 검증

**테스트 일자:** 2026-10-24

| 지표 | 결과 |
|---|---:|
| 실제 RPS | 299.29 |
| HTTP 요청 | 90,024건 |
| 실패 | 0건 |
| Dropped Iterations | 0 |
| p95 | 41.99ms |
| p99 | 80.24ms |

300 RPS에서도 HTTP 실패 및 Dropped Iterations 없이 요청을 처리했다.

**판정: PASS**

### 5.4 400 RPS – 다중 Task 처리 성능

**테스트 일자:** 2026-10-24

| 지표 | 결과 |
|---|---:|
| 실제 RPS | 399.00 |
| HTTP 요청 | 120,024건 |
| 실패 | 0건 |
| Dropped Iterations | 0 |
| p95 | 36.85ms |
| p99 | 67.29ms |

400 RPS에서도 모든 성능 기준을 충족했다.

**판정: PASS**

### 5.5 500 RPS – 재검증 결과

**테스트 일자:** 2026-10-25

| 지표 | 1차 | 재검증 |
|---|---:|---:|
| 실제 RPS | 약 419.4 | **498.56** |
| HTTP 요청 | 126,640건 | **150,024건** |
| HTTP 실패 | 21건 | **0건** |
| Dropped Iterations | 5,845 | **0건** |
| p95 | 3.47s | **80.93ms** |
| p99 | 5.09s | **174.54ms** |
| 판정 | FAIL | **PASS** |

1차 테스트에서는 응답 지연과 Dropped Iterations가 발생했다.

반면 재검증에서는 실제 498.56 RPS를 기록했고, HTTP 실패와 Dropped Iterations 없이 모든 기준을 충족했다.

**판정: PASS**

### 5.6 600 RPS – 고부하 처리 성능

**테스트 일자:** 2026-10-25

| 지표 | 결과 |
|---|---:|
| 목표 RPS | 600 |
| 실제 RPS | 544.15 |
| HTTP 요청 | 164,060건 |
| HTTP 실패 | 154건 |
| Dropped Iterations | 3,990 |
| p95 | 4.82s |
| p99 | 약 6.81s |

600 RPS에서 목표 처리량을 유지하지 못했으며, 응답 시간이 수 초 단위로 증가했다.

Backend CPU 포화 및 HikariCP Pending 증가가 관측되었고, 테스트 이후 ECS Task Scale-out 이벤트가 확인되었다.

**판정: FAIL**

### 5.7 548 RPS – 처리 한계 구간 재검증

**테스트 일자:** 2026-10-25

| 지표 | 결과 |
|---|---:|
| 목표 RPS | 548 |
| 실제 RPS | 483.99 |
| HTTP 실패 | 346건 |
| 실패율 | 0.237% |
| Dropped Iterations | 4,613 |
| p95 | 5.84s |
| p99 | 약 7.90s |

600 RPS 실패 이후 목표 부하를 낮춰 재검증했지만, 응답 지연과 Dropped Iterations가 발생했다.

**판정: FAIL**

### 5.8 524 RPS – 추가 검증 및 Task 교체

**테스트 일자:** 2026-10-25

**테스트 종료:** 13:03:26 KST

| 지표 | 결과 |
|---|---:|
| 목표 RPS | 524 |
| 실제 RPS | 390.58 |
| HTTP 요청 | 122,532건 |
| HTTP 실패 | 2,815건 |
| 실패율 | 2.29% |
| Dropped Iterations | 8,672 |
| p95 | 7.73s |
| p99 | 약 10s |

테스트 중 Backend CPU 포화, HikariCP 커넥션 대기, ALB Unhealthy Target 및 ECS Task 교체가 관측되었다.

| 시각 (KST) | 이벤트 |
|---|---|
| 12:59 | ALB Unhealthy Target 1개 관측 |
| 13:00:34.897 | ECS Task 교체 시작 |
| 13:01:14.121 | 신규 Target 등록 |
| 13:02:20.573 | 기존 Task 중지 이벤트 |
| 13:02:29.983 | Target Draining 시작 |
| 13:02:30.060 | ECS Steady State 이벤트 |
| 13:03:26 | k6 테스트 종료 |
| 13:03:35.037 | 기존 Task Graceful Shutdown 시작 |

테스트 도중 Task 교체가 발생했으므로, 이번 결과만으로 Backend Task 2개의 정확한 최대 처리량을 확정할 수 없다.

**판정: FAIL**

---

## 6. 다중 인스턴스 환경 검증

### 6.1 ALB 요청 분산 확인

최초 200 RPS 테스트에서 ALB Access Log를 분석한 결과, Backend Task 2개가 각각 30,012건의 요청을 처리했다.

| 지표 | Task A | Task B |
|---|---:|---:|
| 요청 수 | 30,012건 | 30,012건 |
| 평균 Target 처리 시간 | 83.78ms | 32.52ms |
| 최대 Target 처리 시간 | 3.254s | 1.806s |
| 1초 이상 지연 | 934건 | 157건 |

전체 요청은 50:50으로 분산되었으나, Task별 응답 시간에는 차이가 있었다.

따라서 다중 Task 환경에서는 요청 분산뿐 아니라 개별 Task의 처리 성능도 확인해야 한다는 점을 검증했다.

### 6.2 Task별 CPU 사용률 확인

최초 200 RPS 테스트에서 17:38 KST의 Spring Boot 컨테이너 CPU 사용률은 다음과 같았다.

| 지표 | Task A | Task B |
|---|---:|---:|
| Backend CPU | 93.9% | 81.6% |
| Service Connect CPU | 약 1% | 약 1% |

두 Task는 동일한 사양이지만 CPU 사용률과 응답 지연에 차이가 발생했다.

Container Insights를 통해 Task별·컨테이너별 지표를 확인하여 다중 인스턴스의 상태를 구분했다.

### 6.3 Auto Scaling 및 Task 교체

고부하 테스트 이후 ECS Backend Task 수가 증가하는 Scale-out 이벤트가 관측되었다.

524 RPS 테스트에서는 ALB Unhealthy Target이 발생했고 ECS가 기존 Backend Task를 교체했다.

이는 다중 인스턴스 환경에서 부하와 상태 변화에 따라 Task 구성이 변경될 수 있음을 보여준다.

다만 이번 테스트는 Auto Scaling 응답 시간이나 장애 복구 시간을 정량적으로 측정하도록 설계된 별도 실험은 아니므로, 해당 성능을 검증 완료한 것으로 판단하지 않는다.

---

## 7. 테스트 한계 및 후속 검증

### 7.1 확인된 처리 성능

| 부하 구간 | 결과 |
|---|---|
| 100 RPS | PASS |
| 200 RPS | 최초 FAIL / 재검증 PASS |
| 300 RPS | PASS |
| 400 RPS | PASS |
| 500 RPS | 최초 FAIL / 재검증 PASS |
| 524 RPS | FAIL |
| 548 RPS | FAIL |
| 600 RPS | FAIL |

**현재까지 확인된 최고 정상 처리 목표는 500 RPS다.**

그러나 524 RPS 이상에서 Task 상태 변화가 발생했고, 테스트별 실행 조건이 완전히 동일하지 않았으므로 안정적인 최대 처리량을 500 RPS로 확정하지 않는다.

### 7.2 테스트 한계

- 테스트 사이에 Backend 배포 및 Task 교체가 발생했다.
- 일부 테스트에서는 Backend 코드·설정 변경 여부가 완전히 확인되지 않았다.
- 고부하 상황에서 Auto Scaling이 개입하여 Task 수가 변경되었다.
- 최대 VU 도달 및 Dropped Iterations로 목표 요청 생성 속도를 유지하지 못한 구간이 있었다.
- 테스트 대상은 조회 API 4종으로, 전체 서비스의 모든 기능을 대표하지 않는다.
- 각 테스트는 약 5분이므로 장시간 부하 안정성은 검증하지 않았다.

### 7.3 후속 검증 계획

1. Backend Task 수 및 배포 버전을 고정한 동일 조건의 반복 테스트
2. 500 RPS 성공 조건과 524 RPS 실패 조건 비교
3. Task별 CPU·HikariCP·ALB 응답 시간 교차 분석
4. Auto Scaling 이전·진행 중·완료 후 성능 비교
5. MySQL Write API 및 AI API 부하 테스트
6. 장시간 Soak Test
7. 랜덤 부하 및 Fault Injection 별도 검증

---

## 8. 결론

NeedU V2 Staging 환경에서 ECS Fargate Backend Task 2개를 대상으로 단계별 HTTP 부하 테스트를 수행했다.

주요 결과는 다음과 같다.

- 100 RPS에서 HTTP 실패 0건, p95 48.61ms로 정상 처리
- 200 RPS 최초 테스트에서 p99 지연 발생, 재검증에서는 모든 기준 충족
- 300 RPS에서 실제 299.29 RPS, p95 41.99ms로 정상 처리
- 400 RPS에서 실제 399.00 RPS, p95 36.85ms로 정상 처리
- **500 RPS 재검증에서 실제 498.56 RPS, p95 80.93ms, HTTP 실패 0건, Dropped Iterations 0건으로 모든 기준 충족**
- 524·548·600 RPS에서 처리량 및 응답 시간 기준 미충족
- ALB Access Log를 통해 Backend Task별 요청 분산 확인
- Container Insights를 통해 Task별 CPU 사용률과 응답 성능 차이 확인
- 고부하 상황에서 Auto Scaling 및 ECS Task 교체 이벤트 관측

**이번 M18 테스트를 통해 V2 ECS 다중 Task 환경에서 목표 500 RPS를 정상 처리한 사례를 확인했으며, 더 높은 부하에서 성능 저하가 발생하는 구간을 식별했다.**

다만 테스트별 배포 상태와 Task 교체 여부가 달랐으므로 안정적인 최대 처리량은 추가 반복 검증이 필요하다.

CPU 포화, HikariCP 커넥션 대기, ALB HTTP 460 및 ECS Task 교체에 대한 상세 원인 분석과 개선 방안은 **[M25] 병목 지점 및 장애 대응 결과 분석**에서 별도로 정리한다.