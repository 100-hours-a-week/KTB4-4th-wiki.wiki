
# NeedU V1 → V2 5차 Production 마이그레이션 결과 보고서

## 목차

1. [개요](#1-개요)
2. [마이그레이션 구성](#2-마이그레이션-구성)
3. [Production 마이그레이션 타임라인](#3-production-마이그레이션-타임라인)
4. [MySQL 마이그레이션 검증](#4-mysql-마이그레이션-검증)
5. [PostgreSQL 마이그레이션 검증](#5-postgresql-마이그레이션-검증)
6. [Preflight 및 Cutover 자동화 검증](#6-preflight-및-cutover-자동화-검증)
7. [k6 Cutover 중 조회 부하 테스트](#7-k6-cutover-중-조회-부하-테스트)
8. [Production ALB 트래픽 및 오류 분석](#8-production-alb-트래픽-및-오류-분석)
9. [ECS 및 ALB Target Health 분석](#9-ecs-및-alb-target-health-분석)
10. [DMS CDC 및 데이터베이스 모니터링](#10-dms-cdc-및-데이터베이스-모니터링)
11. [V1 및 V2 트래픽 전환 검증](#11-v1-및-v2-트래픽-전환-검증)
12. [모니터링 및 관측성 검증](#12-모니터링-및-관측성-검증)
13. [발견된 문제 및 원인 분석](#13-발견된-문제-및-원인-분석)
14. [한계 및 미검증 항목](#14-한계-및-미검증-항목)
15. [향후 개선 사항](#15-향후-개선-사항)
16. [최종 결론](#16-최종-결론)

---

## 1. 개요

### 1.1 목적

NeedU V1에서 V2 Production 환경으로 데이터베이스와 서비스 트래픽을 이전하는 마이그레이션 절차를 검증한다.

이번 5차 마이그레이션에서는 다음 항목을 중점적으로 확인한다.

1. MySQL DMS Full Load + CDC 정상 수행
2. Production ECS 기동 및 ALB Target Health 검증
3. DNS Pre-switch 및 Production Preflight 실행
4. Production Cutover 자동화 및 Write Gate 동작 검증
5. Cutover 전후 HTTP 요청 처리 상태 확인
6. k6 조회 부하 테스트를 통한 서비스 가용성 확인
7. Production ALB 4xx/5xx 및 응답시간 분석
8. V1/V2 JWT 인증 호환성 검증
9. 발생한 장애의 원인 분석 및 개선 사항 도출

### 1.2 Production 환경

| 항목 | 내용 |
|---|---|
| 수행 일자 | 2026-10-19 |
| 대상 | V1 → V2 Production |
| V1 | EC2 + Nginx + Docker Compose + MySQL + PostgreSQL |
| V2 | ALB + ECS(FE/BE/AI) + RDS MySQL/PostgreSQL |
| MySQL 이전 | AWS DMS Full Load + CDC |
| PostgreSQL 이전 방식 | pg_dump / pg_restore |
| 대상 도메인 | needu.gift |
| 트래픽 전환 | ALB Listener Rule |
| 쓰기 차단 | Production ALB Write Gate |
| 자동화 | GitHub Actions |
| 부하 테스트 | k6 조회 API |
| 모니터링 | Grafana, CloudWatch |
| A 담당 | Cindy — DMS, MySQL, Production Runtime |
| B 담당 | Mond — CI/CD, k6, Grafana 및 전환 검증 |

### 1.3 최종 검증 결과

| 검증 항목 | 결과 | 판정 |
|---|---|---|
| Production Grafana | 10:10 구성 완료 | PASS |
| DMS Full Load | 10:17:10~10:18:30 KST | PASS |
| DMS Validation | 정상 보고 | PASS |
| DMS CDC | 지연 0~4초 관측 | 최종 정합성 확인 필요 |
| ECS Runtime Control | 10:19:30~10:21:30 KST | PASS |
| ECS FE/BE/AI | Running Task 각각 2 | PASS |
| ALB FE/BE Healthy Host | 각각 2 | PASS |
| DNS Pre-switch | 10:23:20~10:24:10 KST | 완료 |
| Production Preflight | 1분 2초 | 실행 시간 확인 |
| Production Cutover | 3분 12초 | SUCCESS |
| Write Gate ON | 11:25:45 KST | 확인 |
| Write Gate OFF | 11:27:54 KST | 확인 |
| Write Freeze | 2분 9초(129초) | 확인 |
| Production ALB RPS | 최대 약 1.8 RPS | 유입 확인 |
| Production ALB 4xx | 일부 발생 | 오류 관측 |
| Production ALB 5xx | 일부 발생 | 원인 확인 필요 |
| ALB Target p95 | 최대 약 53ms | 일시적 상승 |
| k6 HTTP Success Rate | 100% 표시 시계열 존재 | 전체 성공률 미확정 |
| k6 HTTP Failure Rate | 실패 시계열 존재 | 추가 분석 필요 |
| JWT 인증 | V1/V2 서명 키 불일치 | 원인 확인 |
| HTTP 401 | 인증 실패 발생 | 장애 확인 |
| MySQL 최종 RPO 0 | 증빙 미확보 | 미확정 |
| PostgreSQL 최종 정합성 | 오전 회차 증빙 미확보 | 확인 필요 |

**종합 판정: Production Cutover SUCCESS / Write Freeze 129초 확인 / DMS Full Load 및 ECS 기동 PASS / JWT 서명 키 불일치로 HTTP 401 발생 / 전체 서비스 가용성 및 최종 데이터 정합성 추가 검증 필요**

---

## 2. 마이그레이션 구성

### 2.1 V1 Production 환경

- 단일 EC2 기반 서비스 운영
- Nginx를 통한 HTTP 라우팅
- Frontend, Backend, AI Server를 Docker Compose로 실행
- MySQL 및 PostgreSQL을 EC2에 직접 설치
- MySQL을 DMS CDC Source로 사용
- 기존 JWT 서명 키를 이용한 사용자 인증

### 2.2 V2 Production 환경

- Production ALB 기반 트래픽 수신
- ECS Frontend / Backend / AI Server 분리
- RDS MySQL 및 PostgreSQL 사용
- DMS Full Load + CDC 기반 MySQL 이전
- Production ALB Write Gate
- GitHub Actions 기반 Preflight 및 Cutover 자동화
- V2 Backend에서 JWT 서명 검증 수행

### 2.3 마이그레이션 실행 절차

1. Production MySQL 스키마 및 PostgreSQL 데이터 확인
2. Production Grafana 대시보드 구성
3. Backend Production CD
4. DMS Full Load + CDC
5. DMS 100% 및 Validation 확인
6. Prod Runtime Control `start-ecs/all`
7. ECS Running 2/2 및 Target Health 확인
8. Prod DNS Pre-switch to ALB
9. Prod Migration Preflight
10. 모니터링 및 k6 시작
11. Prod Migration Cutover
12. Write Gate ON 및 최종 데이터 동기화
13. ALB 트래픽 전환
14. Write Gate OFF
15. Smoke Test
16. CloudWatch 및 애플리케이션 로그 확인

---

## 3. Production 마이그레이션 타임라인

모든 시각은 **2026-10-19 KST 기준**이다.

### 3.1 실행 기록

| 시각 | 단계 | 작업 및 결과 |
|---|---|---|
| 09:56 | 사전 준비 | Production 마이그레이션 절차 공유 |
| 09:57 | 모니터링 | Production Grafana 미구성 확인 |
| 10:10 | Grafana | Production 대시보드 구성 완료 |
| 10:11 | CI/CD | Backend Production CD 실행 안내 |
| 10:17:10 | DMS | Full Load + CDC 시작 |
| 10:18:30 | DMS | Full Load 100%, Validation 정상 |
| 10:19:30 | ECS | Prod Runtime Control 시작 |
| 10:21:30 | ECS | Runtime Control 성공 |
| 10:21:30 이후 | ECS/ALB | Running 2/2 및 Target Health 정상 확인 |
| 10:23:20 | DNS | Prod DNS Pre-switch 시작 |
| 10:24:10 | DNS | Prod DNS Pre-switch 완료 |
| 10:24:10 이후 | Preflight | Production Preflight 실행 안내 |
| 약 10:44 | ALB/k6 | ALB 요청률 증가 및 k6 지표 관측 |
| 약 10:46 | ALB | HTTP RPS 약 1.8 기록 |
| 약 10:52 | ALB | Target 4xx 시계열 관측 |
| 약 10:58 | ALB | ALB 4xx 시계열 관측 |
| 11:25:45 | Write Gate | Production Write Gate ON |
| 11:27:54 | Write Gate | Production Write Gate OFF |
| 완료 시각 미확인 | Cutover | Workflow SUCCESS |
| 정확한 시각 미확인 | 인증 | V1/V2 JWT 서명 키 불일치로 HTTP 401 발생 |

Grafana에서 판독한 시각은 근사값이며, Write Gate ON/OFF 시각은 GitHub Actions 결과의 UTC 타임스탬프를 KST로 변환한 값이다.

### 3.2 단계별 소요 시간

| 단계 | 시작 | 완료 | 소요 |
|---|---|---|---|
| DMS Full Load | 10:17:10 | 10:18:30 | 1분 20초 |
| ECS Runtime Control | 10:19:30 | 10:21:30 | 2분 |
| DNS Pre-switch | 10:23:20 | 10:24:10 | 50초 |
| Production Preflight | 정확한 시각 미확보 | 정확한 시각 미확보 | 1분 2초 |
| Production Cutover | 정확한 시각 미확보 | 정확한 시각 미확보 | 3분 12초 |
| Write Freeze | 11:25:45 | 11:27:54 | 2분 9초 |

### 3.3 Write Freeze 계산

GitHub Actions Production Cutover 결과:

```text
Prod Migration Cutover

Result: success
Gate ON: 2026-10-19T02:25:45Z
Gate OFF: 2026-10-19T02:27:54Z
```

UTC를 KST로 변환하면 다음과 같다.

- Gate ON: 2026-10-19 11:25:45 KST
- Gate OFF: 2026-10-19 11:27:54 KST

계산:

```text
11:27:54 - 11:25:45 = 129초

Write Freeze = 2분 9초
```

**5차 Production Write Freeze는 129초로 확인됐다.**

Write Freeze는 Production ALB Write Gate가 활성화된 구간을 의미한다.

이는 쓰기 요청이 차단된 시간이므로 전체 서비스 중단 시간과 동일하게 해석해서는 안 된다.

---

## 4. MySQL 마이그레이션 검증

### 4.1 DMS Full Load 및 CDC

V1 EC2 MySQL에서 V2 Production RDS MySQL로 데이터를 이전하기 위해 AWS DMS를 사용했다.

| 항목 | 결과 |
|---|---|
| Source | V1 EC2 MySQL |
| Target | V2 Production RDS MySQL |
| DMS Task | needu-v1-to-v2-prod |
| 이전 방식 | Full Load + CDC |
| 시작 | 10:17:10 KST |
| Full Load 완료 | 10:18:30 KST |
| 소요 시간 | 1분 20초 |
| Full Load 완료율 | 100% |
| Validation | 정상 보고 |
| 최종 CDC 동기화 | 상세 결과 확인 필요 |
| 최종 데이터 정합성 | 별도 비교 결과 필요 |

### 4.2 DMS CDC 지연

Grafana에서 DMS CDC Source 및 Target Latency를 확인했다.

| 지표 | 관측 범위 |
|---|---|
| CDC Source Latency | 약 0~4초 |
| CDC Target Latency | 약 0~4초 |

Source와 Target 모두 반복적으로 0초까지 감소하는 패턴이 관측됐다.

이는 지속적인 복제 지연 증가가 나타나지 않았다는 근거지만, 모든 데이터가 정확하게 반영됐다는 증거는 아니다.

### 4.3 Cutover와 DMS 동작

Production Cutover 자동화에는 DMS 중지 이후 자동 재시작하지 않는 정책이 적용돼 있다.

```text
DMS is never restarted automatically after it has been stopped.
```

이는 Cutover 중 DMS가 중지된 이후 오류가 발생하더라도 자동 복구 절차가 DMS를 다시 시작하지 않는다는 의미다.

따라서 ALB 라우팅을 V1으로 복원하는 것과 데이터베이스 복제를 재개하는 것은 별도의 작업으로 구분해야 한다.

DMS 중지 이후 실제 재시작 여부는 별도 운영 기록을 통해 확인해야 한다.

### 4.4 검증 판정

**DMS Full Load: PASS**

**DMS Validation: 정상 보고**

**Cutover Workflow: SUCCESS**

**최종 CDC 동기화 및 RPO 0: 추가 검증 필요**

---

## 5. PostgreSQL 마이그레이션 검증

### 5.1 이전 방식

PostgreSQL Catalog 데이터는 MySQL과 달리 DMS CDC가 아닌 `pg_dump` / `pg_restore` 방식으로 이전하도록 설계됐다.

주요 검증 대상은 다음과 같다.

- 임베딩 모델 메타데이터
- Catalog 동기화 실행 기록
- 상품 Catalog 데이터
- 상품 문서 및 임베딩 데이터

실제 데이터베이스 테이블명은 보고서에 노출하지 않는다.

### 5.2 5차 검증 결과

이번 5차 마이그레이션에서는 Production PostgreSQL 데이터 확인이 사전 절차에 포함됐다.

그러나 5차 오전 회차의 Dump/Restore 실행 기록, 대상별 행 수, PK 및 전체 데이터 해시 비교 결과는 현재 자료에서 확인되지 않았다.

따라서 별도로 수행한 Production PostgreSQL 검증 결과를 이번 5차 결과로 사용하지 않는다.

### 5.3 검증 판정

**PostgreSQL 사전 확인: 절차 포함**

**5차 최종 데이터 정합성: 미확정**

**PostgreSQL RPO 0: 미확정**

---

## 6. Preflight 및 Cutover 자동화 검증

### 6.1 Production Preflight

Production Preflight는 DNS Pre-switch 이후 Cutover 사전 조건을 확인하기 위해 실행했다.

주요 검증 대상은 다음과 같다.

1. DMS Task 상태
2. MySQL 데이터 이전 상태
3. ECS Service 및 Running Task
4. ALB Target Health
5. Production DNS 및 Listener Rule
6. Cutover 사전 조건

| 항목 | 결과 |
|---|---|
| Workflow | Prod Migration Preflight |
| 실행 시간 | 1분 2초 |
| 실행 여부 | 확인 |
| 최종 개별 검증 결과 | 상세 로그 확인 필요 |

**Preflight 실행 소요 시간은 1분 2초로 확인됐다.**

다만 각 검증 단계의 상세 PASS 출력은 별도 Workflow 로그를 통해 확인해야 한다.

### 6.2 Production Cutover

GitHub Actions 기반 Production Cutover를 실행했다.

| 항목 | 결과 |
|---|---|
| Workflow | Prod Migration Cutover |
| Result | success |
| 실행 시간 | 3분 12초 |
| Write Gate ON | 11:25:45 KST |
| Write Gate OFF | 11:27:54 KST |
| Write Freeze | 129초 |
| 자동 복구 정책 | Gate 해제 전 실패 시 ALB V1 복원 및 Gate 제거 |
| DMS 자동 재시작 | 중지 이후 자동 재시작하지 않음 |

**Production Cutover Workflow는 SUCCESS로 완료됐다.**

### 6.3 Write Gate 및 Write Freeze

Write Gate는 Production ALB에서 쓰기 요청을 차단하거나 허용하도록 제어하는 장치다.

Write Freeze는 Write Gate가 ON 상태로 유지된 구간을 의미한다.

이번 5차에서는 다음과 같이 측정됐다.

| 항목 | KST |
|---|---|
| Write Gate ON | 2026-10-19 11:25:45 |
| Write Gate OFF | 2026-10-19 11:27:54 |
| 지속 시간 | 129초 |

Write Freeze 129초는 전체 Cutover Workflow 실행 시간 192초와 구분된다.

```text
Cutover Workflow = 192초
Write Freeze = 129초
차이 = 63초
```

즉, 전체 Cutover 실행 시간 중 129초 동안 Write Gate가 활성화됐다.

이는 Workflow 전체 실행 시간의 약 67.2%에 해당한다.

### 6.4 자동 복구 정책

Production Cutover에는 다음 복구 정책이 적용돼 있다.

```text
Failure before Gate release automatically restores ALB V1 and removes the Gate.

DMS is never restarted automatically after it has been stopped.
```

#### 6.4.1 Write Gate 해제 전 실패

Write Gate 해제 전에 Cutover 실패가 발생하면 다음 동작을 수행하도록 설계됐다.

1. ALB 라우팅을 V1으로 복원
2. Write Gate 제거
3. V1으로 트래픽을 다시 전달하도록 복구

#### 6.4.2 DMS 중지 이후 실패

DMS가 중지된 이후에는 자동으로 재시작하지 않는다.

따라서 ALB가 V1으로 복원되더라도 DMS CDC가 자동으로 재개되는 것은 아니다.

DMS 복제 재개가 필요한 경우 별도 확인 및 수동 복구 절차가 필요하다.

#### 6.4.3 복구 정책의 한계

자동 복구 정책이 존재한다는 사실과 실제 실패 상황에서 복구가 정상 수행됐다는 사실은 구분해야 한다.

이번 5차는 Cutover Result가 success이므로 실패 시 자동 복구 경로의 실제 동작은 별도 장애 주입 테스트가 필요하다.

### 6.5 검증 판정

**Production Preflight 실행 시간: 1분 2초**

**Production Cutover: SUCCESS**

**Production Cutover 실행 시간: 3분 12초**

**Write Freeze: 129초**

**자동 복구 정책: 확인**

**실제 실패 시 복구 동작: 미검증**

---

## 7. k6 Cutover 중 조회 부하 테스트

### 7.1 테스트 목적

V1에서 V2로 트래픽을 전환하는 과정에서 조회 API의 가용성을 확인하기 위해 k6를 사용했다.

검증 항목은 다음과 같다.

- HTTP 요청 성공률
- HTTP 실패율
- 인증 오류 발생 여부
- API별 응답시간
- Cutover 전후 요청 처리 연속성

### 7.2 Grafana 수집 결과

약 10:44 KST 이후 k6 관련 시계열이 관측됐다.

| 지표 | 결과 |
|---|---|
| HTTP Success Rate | 100% 표시 시계열 존재 |
| HTTP Failure Rate | 일부 100% 표시 시계열 존재 |
| HTTP p95 Latency | 시계열 관측 |
| Request Rate | 낮은 요청률 표시 |
| Success/Failure Checks | 100% 표시 시계열 존재 |
| 인증 관련 Label | `error_code="1401"` 관측 |

### 7.3 성공률 및 실패율 분석

Success Rate 패널에서는 100%가 표시됐지만 Failure Rate 패널에서도 일부 100% 시계열이 나타났다.

이는 패널별 집계 기준과 Label 필터가 다르기 때문일 가능성이 있다.

Failure Rate 범례에서는 다음 Label이 확인됐다.

- `expected_response="false"`
- `error_code="1401"`

해당 시계열은 인증 실패 응답과 관련됐을 가능성이 있다.

그러나 `error_code=1401`만으로 HTTP 401을 확정할 수 없으므로 k6 원시 응답과 Backend 로그를 대조해야 한다.

특정 실패 시계열의 실패율 100%는 전체 요청 실패율 100%를 의미하지 않는다.

### 7.4 HTTP p95

k6 HTTP p95 Latency 시계열은 관측됐지만 패널 표시 단위와 실제 Metric 단위가 일치하는지 확인이 필요하다.

따라서 현재 그래프에 표시된 값을 실제 HTTP p95로 확정하지 않는다.

### 7.5 검증 판정

**k6 지표 수집: 확인**

**인증 실패 관련 시계열: 관측**

**전체 HTTP 성공률 및 Cutover 중 가용성: 추가 검증 필요**

---

## 8. Production ALB 트래픽 및 오류 분석

### 8.1 HTTP Request Rate

| 시각 | 요청률 |
|---|---|
| 10:10~10:42 | 대부분 약 0 RPS |
| 10:43경 | 요청률 증가 시작 |
| 10:44경 | 약 1 RPS |
| 10:46경 | 약 1.8 RPS |
| 10:47~11:00 | 대체로 약 1 RPS |

10:44경부터 Production ALB 요청률이 증가했고 이후에도 요청이 지속적으로 관측됐다.

이는 Production ALB를 통한 HTTP 요청 유입을 확인한 결과다.

단, 해당 관측 구간은 11:25:45~11:27:54 KST의 Write Freeze 구간과 다르다.

따라서 이 그래프만으로 실제 Cutover 순간의 트래픽 상태를 확정할 수 없다.

### 8.2 HTTP 4xx

| 시각 | 지표 | 그래프상 값 |
|---|---|---|
| 10:52경 | Target 4xx | 약 1 |
| 10:58경 | ALB 4xx | 약 2 |
| 11:00경 | ALB 4xx | 약 1 |

이번 마이그레이션에서는 V1/V2 JWT 서명 키 불일치로 HTTP 401 Unauthorized 오류가 발생했다.

Backend가 반환한 401은 일반적으로 Target 4xx에 포함된다.

그러나 Grafana의 4xx 지표에는 여러 HTTP 상태 코드가 함께 집계되므로 위 값이 모두 JWT 오류라고 확정할 수 없다.

### 8.3 HTTP 5xx

| 항목 | 관측 결과 |
|---|---|
| ALB 5xx | 10:14~10:18경 일부 관측 |
| ALB 5xx | 10:50경 이후 일부 관측 |
| Target 5xx | 별도 시계열이 나타나지 않음 |

일부 ALB 5xx는 DMS 및 ECS Runtime 시작 이전에 관측됐다.

따라서 V2 JWT 인증 실패와 직접적인 인과관계를 확인할 수 없다.

### 8.4 Target Response Time p95

| 시각 | p95 |
|---|---|
| 10:23~10:42 | 대체로 약 2~6ms |
| 10:43경 | 약 53ms |
| 10:46경 | 약 45ms |
| 10:47~11:00 | 대체로 약 10~20ms |

10:43경 Target Response Time p95가 일시적으로 약 53ms까지 상승했다.

이후 대체로 10~20ms 수준으로 관측됐다.

ALB Target Response Time은 클라이언트 전체 응답시간과 다르므로 k6 HTTP p95를 대체하지 않는다.

### 8.5 검증 판정

**Production ALB 요청 유입: 확인**

**HTTP 4xx/5xx: 일부 관측**

**JWT 인증 실패 원인: 확인**

**Write Freeze 구간의 정확한 오류 및 지연: 추가 확인 필요**

---

## 9. ECS 및 ALB Target Health 분석

### 9.1 ECS Running Task

| 서비스 | Running |
|---|---:|
| Frontend | 2 |
| Backend | 2 |
| AI | 2 |

관측 구간에서 FE, BE, AI 서비스의 Running Task 수는 각각 2개로 유지됐다.

### 9.2 ALB Target Health

| 서비스 | Healthy Host |
|---|---:|
| Frontend | 2 |
| Backend | 2 |

Frontend 및 Backend Target Group은 Healthy Host 2개를 유지했다.

### 9.3 인증 오류와 인프라 Health의 관계

ECS Running Task 및 ALB Target Health가 정상이라고 해서 실제 사용자 인증 기능까지 정상이라는 의미는 아니다.

이번 마이그레이션에서는 인프라 Health가 정상인 상태에서도 JWT 서명 키 불일치로 HTTP 401 오류가 발생했다.

따라서 인프라 Health Check와 별도로 인증 기능 검증이 필요하다.

### 9.4 검증 판정

**ECS Running Task: PASS**

**ALB Target Health: PASS**

**JWT 인증 기능: 오류 발생**

---

## 10. DMS CDC 및 데이터베이스 모니터링

### 10.1 CDC Source Latency

Production DMS CDC Source Latency는 약 0~4초 사이에서 반복적으로 변동했다.

### 10.2 CDC Target Latency

Production DMS CDC Target Latency 역시 약 0~4초 범위에서 변동했다.

### 10.3 분석

Source 및 Target Latency가 반복적으로 0초까지 감소하는 패턴이 관측됐다.

그러나 CDC Latency 0초만으로 RPO 0이나 전체 데이터 정합성을 확정할 수는 없다.

### 10.4 검증 판정

**DMS CDC 지연: 관측**

**최종 MySQL 데이터 정합성: 미확정**

---

## 11. V1 및 V2 트래픽 전환 검증

### 11.1 DNS Pre-switch

10:23:20 KST에 Prod DNS Pre-switch를 시작해 10:24:10 KST에 완료했다.

### 11.2 V2 ALB 트래픽

10:44경부터 Production ALB의 요청률 증가가 관측됐다.

이는 ALB로 HTTP 요청이 유입됐음을 보여준다.

### 11.3 Production Cutover

GitHub Actions의 Production Cutover 실행 결과는 success였다.

Write Gate는 11:25:45 KST에 활성화됐고 11:27:54 KST에 해제됐다.

Cutover Workflow는 총 3분 12초가 소요됐다.

### 11.4 최종 라우팅 비율

V1 0% / V2 100% 전환을 검증하려면 ALB Listener Rule의 Target Group 가중치를 확인해야 한다.

현재 제공된 그래프는 ALB 전체 요청률이므로 V1과 V2의 요청 처리 비율을 직접 계산할 수 없다.

### 11.5 검증 판정

**DNS Pre-switch: 완료 보고**

**Production Cutover Workflow: SUCCESS**

**Production ALB 요청 유입: 확인**

**최종 V1 0% / V2 100%: Listener Rule 증빙 필요**

---

## 12. 모니터링 및 관측성 검증

### 12.1 Production Grafana 구성

5차 마이그레이션 시작 전 Production Grafana 대시보드가 구성되지 않았음을 확인했다.

09:57 KST에 구성을 결정하고 10:10 KST에 완료했다.

대시보드 명칭은 다음과 같다.

**NeedU V1 → V2 — PROD Migration Cutover**

### 12.2 주요 지표

| 항목 | 관측 결과 | 판정 |
|---|---|---|
| Production ALB RPS | 최대 약 1.8 RPS | 유입 확인 |
| Production ALB 4xx | 일부 관측 | 오류 확인 |
| Production ALB 5xx | 일부 관측 | 원인 확인 필요 |
| ALB Target p95 | 최대 약 53ms | 일시적 상승 |
| ECS Running Task | FE/BE/AI 각각 2 | 정상 |
| ALB Healthy Host | FE/BE 각각 2 | 정상 |
| k6 Success Rate | 100% 표시 시계열 존재 | 전체 성공률 미확정 |
| k6 Failure Rate | 실패 시계열 존재 | 추가 분석 필요 |
| DMS CDC Latency | 0~4초 | 관측 |
| Write Gate ON/OFF | 정확한 UTC 로그 확보 | 확인 |
| Write Freeze | 129초 | 확인 |

### 12.3 모니터링 분석

Production ALB 요청 유입과 ECS 및 Target Health 정상 상태를 확인했다.

GitHub Actions Cutover 결과를 통해 Write Gate ON/OFF 시각과 Write Freeze 지속 시간을 정확하게 계산할 수 있었다.

그러나 JWT 서명 키 불일치로 인증 실패가 발생했으므로 인프라 지표만으로 서비스 전체가 정상이라고 판정할 수 없다.

또한 기존 Grafana 관측 구간은 실제 Cutover 시각과 차이가 있으므로 11:25~11:28 KST 구간의 추가 분석이 필요하다.

---

## 13. 발견된 문제 및 원인 분석

### 13.1 V1/V2 JWT 서명 키 불일치

#### 13.1.1 현상

5차 Production 마이그레이션 과정에서 HTTP 401 Unauthorized 오류가 발생했다.

V1에서 발급한 JWT를 V2 Backend에서 검증하는 과정에서 인증에 실패했다.

#### 13.1.2 원인

V1과 V2 Production 환경에 설정된 JWT 서명 키가 서로 달랐다.

JWT 서명 키가 다르면 V1에서 발급한 토큰을 V2 Backend에서 정상적으로 검증할 수 없다.

이로 인해 JWT 서명 검증 실패가 발생하고 HTTP 401 Unauthorized 응답이 반환됐다.

#### 13.1.3 영향

- 기존 V1 인증 토큰을 사용하는 요청의 인증 실패
- k6 조회 API 테스트 결과에 영향 가능
- Production Cutover 이후 사용자 인증 연속성 저하 가능
- 인프라 Health Check로 감지하기 어려운 기능적 오류 발생

정확한 401 발생 건수와 장애 지속 시간은 추가 확인이 필요하다.

#### 13.1.4 조치 및 복구 검증

V1/V2 JWT 서명 키 불일치가 원인으로 확인됐다.

다만 현재 자료에는 설정 수정 시각, Backend 재배포 여부 및 수정 후 인증 성공 결과가 포함되지 않았다.

따라서 복구 완료 여부는 별도 검증 결과가 필요하다.

#### 13.1.5 개선 방향

1. Cutover 이전 V1/V2 JWT 서명 키 호환성 확인
2. JWT Secret 원문을 노출하지 않는 방식으로 설정 검증
3. 기존 V1 토큰을 이용한 V2 인증 테스트 추가
4. Production Preflight에 인증 호환성 검증 포함
5. Cutover 이후 로그인 및 인증 API Smoke Test 자동화
6. 세션 초기화가 필요한 경우 토큰 무효화 정책 명시

**원인 판정: V1/V2 JWT 서명 키 불일치**

**복구 판정: 재검증 결과 확인 필요**

### 13.2 Production ALB 4xx 발생

#### 13.2.1 현상

10:52경 Target 4xx 및 10:58경 ALB 4xx 시계열이 관측됐다.

#### 13.2.2 분석

JWT 서명 검증 실패는 일반적으로 Backend에서 HTTP 401을 반환하므로 Target 4xx에 포함될 수 있다.

그러나 Grafana의 4xx 지표에는 여러 상태 코드가 함께 집계된다.

따라서 Backend 인증 로그와 ALB Access Log를 대조해야 한다.

#### 13.2.3 개선 방향

- Backend 401 로그와 Grafana 시각 대조
- ALB Access Log에서 HTTP 상태 코드 확인
- JWT 서명 오류와 만료 오류 구분
- 인증 실패 사유별 모니터링 추가

### 13.3 Production ALB 5xx 발생

#### 13.3.1 현상

10:14~10:18경 및 10:50경 이후 ALB 5xx가 관측됐다.

#### 13.3.2 분석

일부 오류는 DMS 및 ECS Runtime 시작 이전에 관측됐다.

따라서 JWT 인증 실패와 직접 연결할 근거가 없다.

#### 13.3.3 개선 방향

- ALB Access Log 분석
- Target Group 및 Backend 로그 대조
- ALB 자체 5xx와 Target 5xx 분리
- Cutover 이벤트와 오류 시각 비교

### 13.4 k6 성공률 및 실패율 집계 기준 불일치 가능성

#### 13.4.1 현상

k6 Success Rate 패널에서는 100%가 표시됐지만 Failure Rate 패널에서도 일부 100% 시계열이 관측됐다.

#### 13.4.2 분석

패널별 `expected_response` 및 API Label 필터가 다르게 적용됐을 가능성이 있다.

특정 실패 시계열의 실패율 100%는 전체 요청 실패율 100%를 의미하지 않는다.

#### 13.4.3 개선 방향

- 전체 요청 기준 성공률 계산
- HTTP 상태 코드별 실패 건수 집계
- API별 성공률 및 실패율 분리
- JWT 인증 오류와 일반 API 오류 구분
- Grafana Metric 단위 및 Label 필터 검증

### 13.5 Write Freeze 및 자동 복구 검증

#### 13.5.1 확인 결과

이번 5차에서는 Production Write Gate ON/OFF 시각을 확보했다.

- Write Gate ON: 11:25:45 KST
- Write Gate OFF: 11:27:54 KST
- Write Freeze: 129초

#### 13.5.2 자동 복구 정책

Gate 해제 전 실패 시 ALB를 V1으로 복원하고 Gate를 제거하도록 설계됐다.

다만 DMS는 중지 이후 자동으로 재시작하지 않는다.

#### 13.5.3 개선 방향

- Cutover 실패 단계별 복구 시나리오 검증
- DMS 중지 전후 실패 시나리오 구분
- ALB V1 복원 이후 데이터 정합성 확인
- DMS 재시작 여부 및 수동 복구 절차 문서화
- Write Freeze 단축을 위한 단계별 소요 시간 분석

---

## 14. 한계 및 미검증 항목

### 14.1 JWT 오류 복구 시각

JWT 서명 키 불일치가 원인이라는 사실은 확인됐다.

그러나 최초 401 발생 시각, 설정 수정 시각 및 복구 완료 시각은 확보되지 않았다.

따라서 인증 장애 지속 시간을 계산할 수 없다.

### 14.2 Cutover 중 조회 서비스 가용성

k6 지표는 수집됐지만 전체 요청 기준 성공률과 실패율이 명확하게 산출되지 않았다.

따라서 Cutover 중 조회 서비스의 연속 가용성을 정량적으로 확정할 수 없다.

### 14.3 Write Freeze 지속 시간

Write Freeze는 129초로 확인됐다.

다만 129초 동안 발생한 쓰기 요청 수, 차단된 요청 수, 사용자 재시도 결과는 확보되지 않았다.

따라서 Write Freeze 지속 시간은 확정할 수 있지만 사용자 관점의 쓰기 기능 영향은 추가 검증이 필요하다.

### 14.4 최종 ALB 라우팅

Production Cutover Workflow는 SUCCESS로 완료됐다.

그러나 Listener Rule의 최종 V1/V2 가중치 증빙은 별도로 확보되지 않았다.

### 14.5 데이터베이스 최종 정합성

MySQL은 DMS Full Load 100% 및 Validation 정상 보고를 확인했다.

그러나 Cutover 직전 CDC 최종 동기화 및 V1/V2 데이터 비교 결과가 필요하다.

PostgreSQL 역시 5차 회차의 최종 데이터 비교 결과가 확보되지 않았다.

### 14.6 서비스 전체 기능 검증

ECS Running Task와 ALB Target Health는 정상적으로 유지됐다.

그러나 JWT 인증 오류가 발생했으므로 로그인, 온보딩, 조회 및 쓰기 API의 정상 동작 여부를 별도로 검증해야 한다.

### 14.7 자동 복구 검증

Production Cutover에는 Gate 해제 전 실패 시 ALB V1 복원 및 Gate 제거 정책이 적용됐다.

그러나 실제 실패를 주입하여 해당 복구 경로가 정상 동작하는지 검증한 기록은 없다.

또한 DMS 중지 이후 자동 재시작하지 않는 정책에 대한 수동 복구 절차도 별도 검증이 필요하다.

---

## 15. 향후 개선 사항

### 15.1 개선 항목

| 개선 항목 | 적용 방향 | 검증 기준 |
|---|---|---|
| JWT 호환성 | V1/V2 서명 키 및 검증 정책 확인 | 기존 토큰 인증 성공 |
| Production Preflight | 인증 검증 단계 추가 | 인증 API PASS |
| Smoke Test | 로그인·온보딩·조회 검증 | 주요 기능 정상 |
| JWT 설정 관리 | Parameter Store 설정 검증 | 의도된 설정 일치 |
| ALB 4xx | 상태 코드별 분석 | 401 원인 식별 |
| ALB 5xx | Access Log 분석 | 오류 원인 식별 |
| k6 성공률 | 전체 요청 기준 집계 | 정확한 성공률 산출 |
| k6 실패율 | API·상태 코드별 집계 | 실패 유형 구분 |
| k6 응답시간 | Metric 단위 검증 | p95 정상 표시 |
| Write Freeze | Gate ON/OFF 자동 기록 및 구간 분석 | 차단 시간 단축 |
| DMS | CDC 및 Validation 결과 저장 | 정합성 검증 |
| PostgreSQL | 5차 증빙 확보 | 데이터 비교 PASS |
| ALB 전환 | Listener Rule 가중치 저장 | V1 0% / V2 100% |
| 자동 복구 | 실패 단계별 장애 주입 | ALB 및 Gate 복구 확인 |
| DMS 복구 | 중지 이후 수동 재시작 절차 마련 | 복제 재개 검증 |
| 모니터링 | Production 대시보드 사전 구성 | 실행 전 지표 확인 |

### 15.2 인증 호환성 검증 강화

이번 마이그레이션에서는 인프라 Health가 정상인 상태에서도 인증 오류가 발생했다.

따라서 향후 Preflight에서 다음 항목을 검증한다.

1. V1/V2 JWT 서명 키 호환성
2. 기존 V1 토큰의 V2 Backend 검증
3. Cookie Domain, Path, Secure 및 SameSite 설정
4. 인증 관련 Parameter Store 설정
5. Backend 인증 API 정상 응답
6. 사용자 세션 초기화 및 토큰 무효화 정책

JWT Secret 원문은 로그나 보고서에 기록하지 않는다.

### 15.3 Cutover 자동화 개선

5차 Production Cutover에서 측정한 결과는 다음과 같다.

- Preflight: 62초
- Cutover: 192초
- Write Freeze: 129초

Write Freeze를 줄이기 위해 다음 작업을 검토한다.

1. Write Gate ON 이후 단계별 실행 시간 측정
2. DMS CDC 최종 동기화 대기 시간 분석
3. ALB Listener Rule 변경 소요 시간 측정
4. Target Health 확인 단계의 소요 시간 분석
5. Gate 해제 전 필수 검증과 사후 검증 구분
6. Cutover 단계별 UTC/KST 타임스탬프 자동 저장

단, Write Freeze 단축을 위해 데이터 정합성이나 서비스 안전성 검증을 생략하지 않는다.

### 15.4 관측성 개선

1. HTTP 상태 코드별 요청 수 수집
2. JWT 인증 실패 원인별 로그 구분
3. k6 전체 성공률 및 실패율 실시간 수집
4. k6 HTTP p95/p99 단위 검증
5. GitHub Actions 단계별 KST 타임스탬프 저장
6. ALB Listener Rule 전환 전후 가중치 저장
7. Write Gate ON/OFF 이벤트 자동 기록
8. DMS 최종 CDC 및 데이터 정합성 검증 결과 저장
9. Cutover 실제 수행 구간과 Grafana 관측 구간 일치

---

## 16. 최종 결론

2026년 10월 19일 진행한 NeedU V1 → V2 5차 Production 마이그레이션에서는 Production Grafana 대시보드를 구성하고 MySQL DMS Full Load, ECS Runtime 기동, DNS Pre-switch 및 Production Cutover를 수행했다.

DMS는 10:17:10 KST에 시작해 10:18:30 KST에 Full Load 100% 및 Validation 정상 결과가 보고됐다.

Prod Runtime Control은 10:19:30 KST에 시작해 10:21:30 KST에 성공했고 ECS FE/BE/AI는 각각 Running Task 2개를 유지했다.

ALB Frontend와 Backend Target Group 역시 Healthy Host 2개를 유지했다.

Prod DNS Pre-switch는 10:23:20~10:24:10 KST에 수행됐다.

Production Preflight는 1분 2초가 소요됐으며, Production Cutover는 3분 12초 만에 SUCCESS로 완료됐다.

Write Gate는 11:25:45 KST에 활성화되고 11:27:54 KST에 해제됐다.

따라서 **5차 Production Write Freeze는 총 129초(2분 9초)**로 확인됐다.

또한 Production Cutover에는 Gate 해제 전 실패 시 ALB를 V1으로 복원하고 Gate를 제거하는 자동 복구 정책이 적용돼 있다.

단, DMS는 중지 이후 자동으로 재시작하지 않으므로 데이터베이스 복제 재개는 별도의 복구 절차가 필요하다.

Grafana에서는 Production ALB 요청 유입과 ECS 및 Target Health 정상 상태가 확인됐다.

그러나 이번 마이그레이션에서 V1과 V2의 JWT 서명 키 불일치로 HTTP 401 Unauthorized 오류가 발생했다.

이는 인프라 Health Check가 정상이어도 기존 사용자 인증 정보가 V2 환경에서 정상적으로 검증되지 않을 수 있음을 보여준다.

따라서 향후 Production 마이그레이션에서는 ECS 및 ALB Health 검증뿐 아니라 기존 JWT를 이용한 인증 호환성 테스트를 Preflight 단계에 포함해야 한다.

또한 k6 전체 성공률, JWT 복구 완료 시각, 최종 ALB 라우팅 및 데이터베이스 정합성은 추가 증빙이 필요하다.

**최종 판정: Production Cutover SUCCESS / Preflight 62초 / Cutover 192초 / Write Freeze 129초 / DMS Full Load PASS / ECS 및 ALB Target Health PASS / JWT 서명 키 불일치로 HTTP 401 발생 / 전체 서비스 가용성 및 최종 데이터 정합성 미확정**

이번 5차 Production 마이그레이션을 통해 데이터 이전 및 인프라 기동 절차를 검증하고, 실제 Cutover 소요 시간과 Write Freeze 지속 시간을 측정했다.

또한 V1/V2 간 JWT 인증 호환성과 DMS 중지 이후 복구 정책이 안전한 서비스 전환을 위한 중요한 검증 항목임을 확인했다.
