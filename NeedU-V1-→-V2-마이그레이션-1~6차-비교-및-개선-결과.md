
# NeedU V1 → V2 마이그레이션 리허설 및 Production Cutover 결과 분석

# 목차

1. [개요](#1-개요)
2. [회차별 결과 비교](#2-회차별-결과-비교)
3. [단계별 개선 과정](#3-단계별-개선-과정)
4. [6차 Production 트래픽 전환 무중단 검증](#4-6차-production-트래픽-전환-무중단-검증)
5. [Grafana 기반 모니터링 결과](#5-grafana-기반-모니터링-결과)
6. [데이터 정합성 및 RPO 검증](#6-데이터-정합성-및-rpo-검증)
7. [장애 복구 정책 및 한계](#7-장애-복구-정책-및-한계)
8. [핵심 개선 성과](#8-핵심-개선-성과)
9. [검증의 한계](#9-검증의-한계)
10. [향후 개선 사항](#10-향후-개선-사항)
11. [검증에 사용한 주요 AWS Metric](#11-검증에-사용한-주요-aws-metric)
12. [결론](#12-결론)

---


## 1. 개요

2026년 10월 17~19일 총 6차례의 마이그레이션 리허설 및 Production 전환을 진행하며 V1 EC2 환경에서 V2 ECS·RDS 환경으로 전환하는 절차를 개선했다.

초기에는 DNS 기반 수동 전환과 Nginx Write Freeze를 사용했으나, 이후 ALB Listener Rule 기반 트래픽 전환, ALB Write Gate 도입, GitHub Actions 자동화를 통해 전환 절차를 개선했다.

최종 6차 Production에서는 CloudTrail, CloudWatch, ECS Container Insights, GitHub Actions 및 애플리케이션 로그를 교차 검증하여 실제 트래픽 전환 시각과 전환 전후 서비스 상태를 분석했다.

### 1.1 최종 6차 Production 결과

| 항목 | 결과 |
|---|---|
| Production Preflight | 20/20 PASS |
| Production Cutover | SUCCESS |
| Preflight + Cutover 전체 Workflow | 281초(4분 41초) |
| Cutover 단계 실행 시간 | 157초(2분 37초) |
| Workflow 기준 Write Gate 시간 | 93초(1분 33초) |
| 실제 일반 쓰기 Gate Rule 유지 시간 | 102초 |
| 실제 인증 Callback Gate Rule 유지 시간 | 103초 |
| Backend ALB 전환 기록 | 15:55:04 KST |
| Frontend ALB 전환 기록 | 15:55:06 KST |
| DMS Full Load 및 Validation | PASS |
| PostgreSQL Catalog 검증 | PASS |
| 읽기 트래픽 중단 | AWS 관측 지표상 미관측 |
| 최종 RPO 0 | 추가 증빙 필요 |

Preflight 및 데이터베이스 검증은 통과했지만, Cutover 직전 성공한 모든 쓰기 요청이 V2에 반영됐다는 최종 RPO 0까지 확정한 것은 아니다.

또한 읽기 트래픽 전환 과정에서 분 단위 요청 공백이나 Target 장애는 관측되지 않았지만, ALB Access Log 및 k6 원시 결과가 보존되지 않아 모든 개별 요청의 성공까지 입증한 것은 아니다.

### 1.2 주요 용어

| 용어 | 의미 | 측정 기준 |
|---|---|---|
| Cutover | V1에서 V2로 서비스를 전환하는 전체 절차 | DMS 중지, 데이터 정책 변경, ALB 전환, Gate 해제 등 |
| Cutover 실행 시간 | Cutover 작업 단계의 전체 소요 시간 | GitHub Actions Cutover Job 시작~종료 |
| 트래픽 전환 시각 | 실제 V1에서 V2로 라우팅 설정을 변경한 시각 | CloudTrail ModifyRule |
| 트래픽 전환 소요 시간 | ALB 라우팅 변경 시작부터 완료까지의 시간 | 개별 변경 작업 시작·완료 기록 |
| Write Freeze | 데이터 정합성을 위해 쓰기 요청을 제한한 상태 | Write Gate ON~OFF |
| Workflow 전체 실행 시간 | Preflight 및 Cutover를 포함한 실행 시간 | GitHub Actions Run |

Cutover 실행 시간과 트래픽 전환 소요 시간은 다르다.

6차 Cutover 단계는 157초였지만, 이는 ALB 트래픽 전환 자체가 157초 걸렸다는 의미가 아니다.

CloudTrail에서 Backend와 Frontend Rule의 변경 기록은 각각 15:55:04, 15:55:06 KST로 확인됐다. 두 기록 사이의 간격은 2초지만, 각 Rule 변경 작업의 시작부터 실제 모든 요청에 적용되기까지의 시간을 의미하지는 않는다.

---

## 2. 회차별 결과 비교

### 2.1 전체 비교

| 항목 | 1차 | 2차 | 3차 | 4차 | 5차 | 6차 |
|---|---|---|---|---|---|---|
| 일자 | 10/17 | 10/17 | 10/18 | 10/18 | 10/19 | 10/19 |
| 환경 | Staging | Staging | Staging | Staging | Production | Production |
| 트래픽 전환 | DNS | ALB | ALB | ALB | ALB | ALB |
| Cutover 실행 | 수동 | 수동 | 수동 | 자동 | 자동 | 자동 |
| 쓰기 제어 | Nginx Freeze | ALB Gate | ALB Gate | ALB Gate | ALB Gate | ALB Gate |
| 사전 검증 | 수동 | 수동 | Smoke 7/7 | 자동 검증 | 20/20 PASS | 20/20 PASS |
| 기존 기준 쓰기 제한 시간 | 46분 35초 이상 | 630초 | 327~349초 | 59초 | 129초 | 93초 |
| Preflight 단계 | 미측정 | 미측정 | 미측정 | 미확정 | 62초 | 77초 |
| Cutover 단계 | 미측정 | 미측정 | 미측정 | 미확정 | 192초 | 157초 |
| 전체 Workflow | 해당 없음 | 해당 없음 | 해당 없음 | 미확정 | 261초 | 281초 |
| 주요 결과 | DNS 전환 검증 | ALB 전환 검증 | 수동 절차 개선 | 자동화 성공 | JWT 문제 발견 | Production 자동 전환 성공 |

**측정 기준 주의**

- 1차 Write Freeze는 종료 시각이 확인되지 않아 최소 지속 시간만 기록했다.
- 3차 Gate ON 시각은 범위로 확인돼 지속 시간도 범위로 산정했다.
- 4~6차의 기존 Write Gate 시간은 Workflow 또는 당시 운영 기록 기준이다.
- 6차는 추가 CloudTrail 분석으로 실제 ALB Rule 유지 시간이 102~103초였음을 확인했다.
- 다른 회차의 실제 Rule 유지 시간은 동일한 기준으로 재검증하지 않았으므로, 회차별 비교와 AWS Rule 수명 비교를 구분한다.

### 2.2 1~4차 트래픽 전환 시각

| 회차 | 전환 방식 | 확인된 전환 시각 | 실제 전환 소요 시간 |
|---|---|---|---|
| 1차 | DNS | 약 17:22 KST 완료 | 미측정 |
| 2차 | ALB | 미확인 | 미측정 |
| 3차 | ALB | 13:22:30 KST 완료 | 미측정 |
| 4차 | ALB | 미확인 | 미측정 |

1차는 팀원 회고상 트래픽 전환 자체가 1분 이내였을 가능성이 있으나, 정확한 시작·종료 기록은 확인되지 않았다.

2차에서는 Write Gate 해제 시점에 V1=0, V2=100 상태가 확인됐으나, 실제 ALB 변경 시각과 소요 시간은 측정되지 않았다.

3차에서는 MySQL 정책 변경이 13:21:22 KST에 완료됐고, ALB 전환 완료가 13:22:30 KST에 보고됐다. 두 시각 사이의 68초는 정책 변경 완료부터 ALB 전환 완료까지의 간격이지, ALB 변경 작업 자체의 소요 시간이 아니다.

4차는 자동화 성공 및 Write Gate 지속 시간은 확인됐지만 실제 ALB 변경 시각은 확보되지 않았다.

### 2.3 5차 및 6차 실행 시간 비교

| 항목 | 5차 Production | 6차 Production | 변화 |
|---|---:|---:|---:|
| Preflight | 62초 | 77초 | 15초 증가 |
| Cutover 단계 | 192초 | 157초 | 35초 단축 |
| 단계별 시간 합계 | 254초 | 234초 | 20초 단축 |
| 전체 Workflow | 261초 | 281초 | 20초 증가 |
| 단계 합계 외 시간 | 7초 | 47초 | 40초 증가 |
| Workflow 기준 Write Gate | 129초 | 93초 | 36초 단축 |
| Preflight 결과 | 20/20 PASS | 20/20 PASS | 동일 |
| Cutover 결과 | SUCCESS | SUCCESS | 동일 |

- [5차 GitHub Actions 실행 기록](https://github.com/100-hours-a-week/KTB4-4th-CLOUD/actions/runs/39189742542)
- [6차 GitHub Actions 실행 기록](https://github.com/100-hours-a-week/KTB4-4th-CLOUD/actions/runs/39212282137/usage)

6차에서는 Cutover 단계가 35초 단축됐지만 전체 Workflow 실행 시간은 20초 증가했다.

단계별 시간 합계와 전체 Workflow 시간 사이의 차이는 Job 준비, 대기 또는 기타 실행 구간일 수 있으나, 정확한 원인은 추가 로그 분석이 필요하다.

---

## 3. 단계별 개선 과정

### 3.1 1차 → 2차: DNS 기반 수동 전환에서 ALB 전환으로 개선

#### 문제

1차에서는 Nginx Write Freeze를 적용한 상태에서 PostgreSQL Dump/Restore, DMS 중지, ECS 기동, Smoke Test 및 DNS 전환을 순차적으로 진행했다.

| 주요 단계 | 시각(KST) |
|---|---|
| Write Freeze ON | 16:58:25 |
| PostgreSQL 최종 Dump 완료 | 17:03:22 |
| DMS 중지 | 17:06:20 |
| ECS Health Check 완료 | 약 17:16 |
| DNS 전환 완료 | 약 17:22 |
| 전환 후 Smoke Test 완료 | 약 17:24 |
| 리허설 완료 보고 | 17:45 |
| Write Freeze OFF | 미확인 |

- Write Freeze 시작부터 DNS 전환 완료까지 약 23분 35초
- 최종 완료 보고 시점까지 Write Freeze 최소 46분 35초 이상
- DNS 전환은 TTL 및 클라이언트 DNS 캐시의 영향을 받을 수 있음
- V2에서 쓰기가 발생한 이후 단순 DNS 롤백만으로 데이터 정합성을 보장하기 어려움

#### 개선

- DNS 대신 ALB Listener Rule 기반 트래픽 전환 도입
- Nginx Write Freeze 대신 ALB Write Gate 도입
- 트래픽 라우팅과 쓰기 제어 분리
- DMS 중지 및 데이터 검증 순서 개선

#### 2차 결과

| 단계 | 시각(KST) |
|---|---|
| Write Gate ON | 22:41:30 |
| DMS 중지 | 22:44:30 |
| MySQL 정책 변경 완료 | 22:45:50 |
| Write Gate OFF | 22:52:00 |

- Write Gate 지속 시간: 10분 30초
- 1차 최소 관측 시간 대비 36분 5초 이상 단축
- 쓰기 제한 시작부터 DMS 중지까지 7분 55초에서 3분으로 단축

2차 Gate 해제 시점에 다음 상태도 확인됐다.

- ALB: V1 0 / V2 100
- Backend Target Group: 2/2 Healthy
- FE·BE·AI ECS: 각각 2/2 Running
- V2 Backend RequestCount 증가
- 최근 재검증 구간 429: 0건
- V2 Target 5xx: 0건
- Write Gate 503 제외 HTTP 실패 및 타임아웃: 0건

Gate 해제 후에도 k6 테스트를 유지하며 오류를 확인하도록 요청한 기록이 있다. 다만 k6가 전체 Gate 구간을 연속적으로 포함했는지는 별도 실행 기록이 필요하다.

### 3.2 2차 → 3차: 수동 전환 절차 개선

#### 문제

- 2차 Write Gate 지속 시간 10분 30초
- k6 총 35,944건 중 1,252건 실패
- 수동 단계 실행과 확인 과정에서 쓰기 제한 시간 증가

k6 실패 건수에는 의도된 Write Gate 응답이 포함됐을 수 있으므로, 이를 모두 비정상 서비스 장애로 분류하지 않는다.

#### 개선

- PostgreSQL 사전 복원
- ECS 사전 기동 및 Target Health 확인
- Cutover 이전 Smoke Test 수행
- DMS 중지 및 ALB 전환 순서 정리
- 단계별 실행 시각 기록

#### 3차 타임라인

| 단계 | 시각(KST) |
|---|---|
| Write Gate ON | 13:19:00~13:19:22 범위 |
| PostgreSQL 활성 트랜잭션 0 확인 | 13:19:22 |
| DMS 중지 | 13:20:05 |
| MySQL 활성 트랜잭션 0 확인 | 13:20:27 |
| MySQL 정책 변경 완료 | 13:21:22 |
| ALB 전환 완료 | 13:22:30 |
| Write Gate OFF | 13:24:49 |
| HTTP 200 확인 | 13:26:17~13:26:23 |

#### 결과

- Write Gate 지속 시간: 5분 27초~5분 49초
- 2차 대비 4분 41초~5분 3초 단축
- DMS 중지부터 ALB 전환 완료까지 2분 25초
- ALB 전환 완료부터 Gate OFF까지 2분 19초
- Smoke Test 7/7 PASS
- Write Gate 120초 목표 초과

수동 절차를 개선했지만 단계별 확인과 작업자 간 실행 대기로 인해 자동화가 필요하다는 점을 확인했다.

### 3.3 3차 → 4차: GitHub Actions Cutover 자동화

#### 문제

- DMS 중지, 데이터 정책 변경, ALB 전환, Gate 해제를 수동 실행
- 작업자 간 승인 및 실행 대기 발생
- 3차 Write Gate가 120초 목표 초과

#### 개선

- GitHub Actions 기반 Preflight/Cutover 자동화
- DMS 중지 및 ALB 전환 자동 실행
- ECS 및 Target Health 검증
- 검증 완료 후 Write Gate 자동 해제

#### 결과

- Write Gate 지속 시간: 59초
- 120초 목표 달성
- 3차 대비 최소 4분 28초 단축
- Cutover 전 k6 3,001회 반복에서 HTTP 실패 0건 관측
- 별도 Cutover 후 읽기 검증 8/8 확인
- 수동 전환에서 자동 전환으로 개선

단, k6 Threshold 실패가 별도로 보고됐으므로 HTTP 실패 0건과 전체 테스트 PASS는 구분한다.

또한 Cutover 전후 개별 테스트 결과만으로 전환 순간에 모든 요청이 연속적으로 성공했다고 판단하지 않는다.

4차 전체 Workflow 실행 시간은 확보한 기록만으로 확정하지 않는다.

### 3.4 4차 → 5차: Production 환경 적용

#### 개선

- Staging 자동 Cutover를 Production에 적용
- DMS, ECS, ALB, MySQL 및 PostgreSQL 사전 검증
- Production 인증 및 애플리케이션 연동 검증
- GitHub Actions 단계별 실행 시간 측정

#### 결과

- Preflight 20/20 PASS
- Cutover SUCCESS
- Preflight 62초
- Cutover 단계 192초
- 전체 Workflow 261초
- Workflow 기준 Write Gate 129초
- V1/V2 JWT 서명 키 불일치로 HTTP 401 발생

#### Write Gate 기록

| 단계 | 시각(KST) |
|---|---|
| Gate ON | 11:25:45 |
| Gate OFF | 11:27:54 |

Write Gate 지속 시간은 129초(2분 9초)다.

5차에서 인증 오류가 발생했으므로 인프라 Health Check 성공만으로 실제 사용자 기능이 정상이라고 판단할 수 없음을 확인했다.

### 3.5 5차 → 6차: 최종 Production Cutover 개선

#### 6차 Preflight

- 결과: PASS
- 완료: 2026-10-19 15:52:28 KST
- PASS: 20
- FAIL: 0

주요 검증 항목:

- DNS 및 Route53 레코드
- ALB V1=100%, V2=0%
- V1 Healthy Target
- Write Gate Disabled
- ECS FE/BE/AI Running 2개 이상
- ALB Target Health
- RDS MySQL/PostgreSQL Available
- DMS Running 및 Full Load 100%
- DMS Validation Pending/Failed 없음
- MySQL 주요 데이터 검증
- PostgreSQL Catalog 데이터 및 임베딩 구조 검증

#### 6차 Cutover

- [6차 Cutover Summary](https://github.com/100-hours-a-week/KTB4-4th-CLOUD/actions/runs/39212282137#summary-117928668672)
- Result: SUCCESS
- Cutover 단계 실행 시간: 157초
- 전체 Workflow 실행 시간: 281초
- Workflow 기준 Gate: 93초
- 실제 AWS Rule 유지 시간: 최대 103초

#### 추가 개선

- 실패 또는 취소 시 ALB V1 복원 정책 구체화
- V1 Healthy Target 최소 1개 확인 후 Gate 해제
- V2 사용자 상태 복원 시도
- V2 데이터 정리 범위 명확화
- Cutover 재시도 조건 및 수동 복구 필요 상황 명시

자동 복구 정책은 정의됐지만 실제 장애 상황에서 V1 복구가 성공했는지는 별도 검증이 필요하다.

---

## 4. 6차 Production 트래픽 전환 무중단 검증

### 4.1 검증 목적

2026년 10월 19일 Production Cutover에서 V1 EC2가 처리하던 트래픽을 V2 ECS로 전환하는 과정에 읽기 서비스 중단이 발생했는지 검증한다.

검증 기준은 다음과 같다.

1. ALB 전환 전후 요청 유입이 계속 관측되는가?
2. 실제 요청 처리 대상이 V1에서 V2로 이동했는가?
3. 전환 구간에 Healthy Target이 유지됐는가?
4. Target 5xx 및 연결 오류가 발생했는가?
5. V2 ECS 실행 용량이 유지됐는가?
6. 전환 시점에 요청 지연이나 연결 활동 변화가 있었는가?

다음 항목은 별도로 구분한다.

- Write Gate에 의한 의도적 HTTP 503
- 데이터 정합성 및 RPO 0
- 모든 개별 요청의 성공 여부
- 로그인·온보딩·AI 등 전체 사용자 기능 정상 여부

### 4.2 검증 대상

| 항목 | 값 |
|---|---|
| Region | ap-northeast-2 |
| ALB | needu-prod-alb |
| V1 Target Group | needu-prod-v1 |
| V2 Frontend Target Group | needu-prod-fe |
| V2 Backend Target Group | needu-prod-be |
| V2 ECS Cluster | needu-prod-cluster |
| GitHub Actions Run | 39212282137 |
| 주요 관측 구간 | 2026-10-19 15:48~16:01 KST |

GitHub Actions:

https://github.com/100-hours-a-week/KTB4-4th-CLOUD/actions/runs/39212282137

### 4.3 초 단위 Cutover 타임라인

| 시각(KST) | 이벤트 | 근거 |
|---|---|---|
| 15:53:37 | 일반 쓰기 Write Gate Rule 생성 | CloudTrail CreateRule |
| 15:53:38 | 인증 Callback Gate Rule 생성 | CloudTrail CreateRule |
| 15:53:49 | Workflow Gate 503 검증 완료 | GitHub Actions |
| 15:54:12~15:54:34 | DMS 중지 및 stopped 확인 | GitHub Actions |
| 15:54:34~15:54:46 | DMS 중지 후 DB 재검증 | GitHub Actions |
| 15:54:46~15:54:51 | V2 데이터 변환 | GitHub Actions |
| 15:55:04 | Backend API Rule V1=0, V2=100 변경 기록 | CloudTrail ModifyRule |
| 15:55:06 | Frontend Rule V1=0, V2=100 변경 기록 | CloudTrail ModifyRule |
| 15:55:08~15:55:12 | V2 FE·BE Target Health 재검증 | GitHub Actions |
| 15:55:19 | 일반 쓰기 Gate Rule 삭제 | CloudTrail DeleteRule |
| 15:55:21 | 인증 Callback Gate Rule 삭제 | CloudTrail DeleteRule |
| 15:55:22 | Workflow Gate OFF 확인 완료 | GitHub Actions |

#### Write Gate 지속 시간 비교

| 측정 기준 | 시작 | 종료 | 시간 |
|---|---|---|---|
| 일반 쓰기 Rule 수명 | 15:53:37 | 15:55:19 | 102초 |
| 인증 Callback Rule 수명 | 15:53:38 | 15:55:21 | 103초 |
| Workflow 검증 완료 기준 | 15:53:49 | 15:55:22 | 93초 |

기존 6차 Summary에 기록된 93초는 Gate의 HTTP 503 검증이 완료된 시각부터 Gate OFF 확인까지의 시간이다.

실제 AWS Rule 생성·삭제 이벤트 간격은 일반 쓰기 102초, 인증 Callback 103초다.

따라서 6차의 쓰기 제한 시간은 측정 기준을 명시해 구분해야 한다.

또한 CloudTrail 이벤트 시각은 Control Plane의 변경 기록이므로 모든 클라이언트 요청에 동일한 순간부터 적용됐다는 밀리초 단위 증명으로 해석하지 않는다.

### 4.4 근거 1: ALB Listener Rule 변경

CloudTrail에서 실제 Rule 변경 기록을 확인했다.

| 대상 | 시각(KST) | 변경 결과 |
|---|---|---|
| Backend API | 15:55:04 | V1=0, V2 Backend=100 |
| Frontend | 15:55:06 | V1=0, V2 Frontend=100 |

CloudTrail Event ID:

- Backend API: `e71f1f9d-1d65-43e6-af69-b5d7829cc88a`
- Frontend: `4499ad53-e7cc-40b5-a3c3-ff5e54b3653e`

두 ModifyRule 이벤트의 `responseElements`에도 변경 후 Weight가 V1=0, V2=100으로 기록됐다.

이는 ALB Control Plane에서 V2 전환 설정이 적용된 결과를 반환했다는 근거다.

다만 Control Plane의 설정 변경 성공과 모든 개별 요청의 전환 완료는 구분한다.

### 4.5 근거 2: ALB 요청 유입 연속성

CloudWatch `AWS/ApplicationELB RequestCount`를 Period 60초, Statistic Sum으로 조회했다.

| 시각(KST) | 요청 수 |
|---|---:|
| 15:48 | 2 |
| 15:49 | 2 |
| 15:50 | 17 |
| 15:51 | 65 |
| 15:52 | 242 |
| 15:53 | 247 |
| 15:54 | 242 |
| 15:55 | 265 |
| 15:56 | 301 |
| 15:57 | 368 |
| 15:58 | 252 |
| 15:59 | 302 |
| 16:00 | 243 |
| 16:01 | 179 |

관측 결과:

- 전체 요청: 2,727건
- 요청 수가 0인 1분 구간: 없음
- ALB Rule 변경이 발생한 15:55의 요청 수: 265건
- 전환 전후 요청 유입 지속

이는 전환 전후 ALB로 요청이 계속 유입됐음을 보여준다.

다만 60초 집계 지표이므로 해당 분 안의 짧은 요청 공백이나 모든 요청의 성공 여부까지 입증하지는 않는다.

### 4.6 근거 3: V1 → V2 요청 처리 대상 이동

CloudWatch `RequestCountPerTarget`을 Target Group별로 확인했다.

| 시각(KST) | V1 | V2 Frontend | V2 Backend |
|---|---:|---:|---:|
| 15:54 | 242 | 0 | 0 |
| 15:55 | 67 | 12 | 87 |
| 15:56 | 0 | 20.5 | 130 |
| 15:57 | 0 | 37 | 147 |

`RequestCountPerTarget`은 Target Group의 요청 수를 Target 수로 나눈 지표이므로 Target Group별 값을 단순 합산하지 않는다.

관측 결과:

1. 15:54에는 V1 Target에서 요청이 관측됐다.
2. 15:55에는 V1과 V2 Target 양쪽에서 요청이 관측됐다.
3. 15:56부터 V1 지표는 0이고 V2 FE·BE에서 요청이 관측됐다.

이는 실제 요청 처리 대상이 V1에서 V2로 이동했다는 근거다.

단, 요청 처리 대상 이동은 개별 HTTP 요청의 정상 응답을 직접 입증하지 않는다.

### 4.7 근거 4: ALB Target Health 유지

CloudWatch `HealthyHostCount Minimum`, `UnHealthyHostCount Maximum`을 확인했다.

| Target Group | Healthy 최솟값 | Unhealthy 최댓값 |
|---|---:|---:|
| V1 | 1 | 0 |
| V2 Frontend | 2 | 0 |
| V2 Backend | 2 | 0 |

관측 결과:

- V1 요청 처리 중 Healthy Target 유지
- 전환 이전부터 V2 FE·BE Target 각각 2개 Healthy
- 전환 이후에도 V2 Target Health 유지
- 관측 구간에서 Healthy Target 0 미관측
- Unhealthy Target 미관측

따라서 전환 전후 인프라의 요청 처리 대상이 유지됐음을 확인했다.

Health Check 성공이 모든 사용자 기능의 정상 동작을 의미하는 것은 아니다.

### 4.8 근거 5: ECS 실행 용량 유지

ECS Container Insights `RunningTaskCount Minimum`을 확인했다.

| ECS 서비스 | 최소 Running Task |
|---|---:|
| Frontend | 2 |
| Backend | 2 |
| AI | 2 |

같은 구간의 CloudTrail 조회 결과:

- UpdateService: 0건
- StopTask: 0건

관측 구간에서 FE·BE·AI의 최소 Running Task 수가 각각 2개 유지됐다.

또한 조회된 CloudTrail 기록에서 UpdateService 및 StopTask 이벤트가 관측되지 않았다.

따라서 Cutover 중 ECS 실행 용량 감소나 해당 API를 통한 서비스 업데이트·강제 중지의 증거는 발견되지 않았다.

단, 이 두 API 이벤트의 부재만으로 가능한 모든 Task 교체 경로를 배제하지는 않는다.

### 4.9 근거 6: Target 오류 및 연결 오류

15:48~16:01 KST 구간의 CloudWatch 결과:

| 지표 | 결과 |
|---|---|
| V1 HTTPCode_Target_5XX_Count | 오류 Datapoint 미관측 |
| V2 FE HTTPCode_Target_5XX_Count | 오류 Datapoint 미관측 |
| V2 BE HTTPCode_Target_5XX_Count | 오류 Datapoint 미관측 |
| V1 TargetConnectionErrorCount | 오류 Datapoint 미관측 |
| V2 FE TargetConnectionErrorCount | 오류 Datapoint 미관측 |
| V2 BE TargetConnectionErrorCount | 오류 Datapoint 미관측 |
| ALB RejectedConnectionCount | 오류 Datapoint 미관측 |

동일 구간에 RequestCount는 존재했으나 위 오류 Metric의 Datapoint는 생성되지 않았다.

따라서 AWS 관측 지표에서는 Target 5xx, ALB-to-Target 연결 실패 및 ALB 연결 거부가 관측되지 않았다.

`No Datapoint`를 실제 수치 0으로 반환된 결과와 구분한다.

### 4.10 근거 7: ALB 연결 활동 유지

| 시각(KST) | ActiveConnectionCount | NewConnectionCount |
|---|---:|---:|
| 15:52 | 11 | 246 |
| 15:53 | 20 | 256 |
| 15:54 | 10 | 245 |
| 15:55 | 36 | 268 |
| 15:56 | 30 | 271 |
| 15:57 | 45 | 285 |

15:55 KST ALB Rule 변경 구간에도 활성 연결과 신규 연결이 관측됐다.

이는 전환 시점에 ALB 연결 활동이 유지됐다는 보조 근거다.

다만 연결 수가 유지됐다는 사실만으로 기존 클라이언트 연결이 모두 유지됐거나 모든 HTTP 요청이 성공했다고 판단하지 않는다.

### 4.11 근거 8: Target 응답 지연 p95

CloudWatch `TargetResponseTime`의 Extended Statistic p95를 Target Group별로 확인했다.

| 시각(KST) | V1 p95 | V2 FE p95 | V2 BE p95 |
|---|---:|---:|---:|
| 15:52 | 9.5ms | - | - |
| 15:53 | 10.0ms | - | - |
| 15:54 | 8.1ms | - | - |
| 15:55 | 19.4ms | 416.1ms | 50.4ms |
| 15:56 | - | 383.7ms | 39.1ms |
| 15:57 | - | 71.4ms | 25.4ms |

V2 Frontend는 전환 직후 p95가 약 416ms까지 상승했다.

그러나 같은 구간에서 Target 5xx, Target 연결 오류 및 ALB 연결 거부 지표는 관측되지 않았으며 V2 요청 처리는 지속됐다.

따라서 일시적인 응답 지연 증가는 확인됐지만 AWS 관측 지표상 서비스 중단으로 이어졌다는 증거는 발견되지 않았다.

`TargetResponseTime`은 ALB가 Target 응답을 기다린 시간에 관한 지표이며 클라이언트의 전체 체감 응답시간과는 구분한다.

### 4.12 근거 9: GitHub Actions 실행 결과

GitHub Actions API 결과:

| 항목 | 결과 |
|---|---|
| Workflow | Prod Migration Cutover |
| Run ID | 39212282137 |
| 전체 결과 | success |
| Preflight Job | success |
| Cutover Job | success |
| Switch API and frontend to V2 | success |
| Verify V2 target health before releasing gate | success |
| Disable Write Gate | success |
| Recover V1 and release Write Gate | skipped |
| Restore V2 onboarding flags after service recovery | skipped |

전환, Target Health 검증 및 Gate 해제 단계가 성공했고 자동 복구 단계는 실행되지 않았다.

따라서 Workflow상 V1 롤백이 실행된 상태를 V2 전환 성공으로 오인한 것은 아니다.

단, Workflow 성공은 실제 사용자 기능 전체의 정상 동작을 직접 보장하지 않는다.

### 4.13 근거 10: DNS 전환이 아닌 ALB 전환

15:48~16:01 KST 구간 CloudTrail 조회에서 `ChangeResourceRecordSets` 이벤트는 0건이었다.

이번 최종 Production 전환은 DNS 레코드 변경이 아니라 기존 Production ALB Listener Rule의 Target Weight 변경 방식이었다.

따라서 이번 전환은 DNS TTL 또는 클라이언트 DNS 캐시의 전파 완료를 기다리는 방식이 아니었다.

다만 DNS 변경이 없다는 사실 자체가 개별 요청의 무중단을 입증하는 것은 아니다.

### 4.14 근거 11: V2 애플리케이션 로그

15:52~15:58 KST 구간 다음 Log Group을 CloudWatch Logs Insights로 조회했다.

- `/needu/prod/v2/frontend`
- `/needu/prod/v2/backend`
- `/needu/prod/v2/ai`

검색 패턴:

- error
- exception
- timeout
- failed
- connection refused
- outofmemory

결과:

- 검색 레코드: 27건
- 오류 패턴 일치: 0건

해당 패턴에 일치하는 오류 로그는 관측되지 않았다.

다만 로그량이 적고 검색 패턴에 포함되지 않는 오류가 있을 수 있으므로 독립적인 무중단 증거가 아닌 보조 증거로 사용한다.

### 4.15 예외 및 반대 지표

#### 4.15.1 ALB 5xx 1건

15:53 KST에 다음 지표가 각각 1건 관측됐다.

- HTTPCode_ELB_5XX_Count: 1
- HTTP_Fixed_Response_Count: 1

CloudTrail 기준 Write Gate Rule은 15:53:37~38에 생성됐고 Workflow에서 Gate 활성화 직후 의도적인 HTTP 503 검증을 수행했다.

따라서 해당 ALB 5xx는 Write Gate 검증 요청일 가능성이 있다.

그러나 ALB Access Log가 비활성화되어 있었기 때문에 두 지표가 동일한 개별 요청인지 직접 대조할 수 없다.

따라서 해당 오류의 정확한 원인을 확정하지 않는다.

#### 4.15.2 Client TLS Negotiation Error 6건

| 시각(KST) | 건수 |
|---|---:|
| 15:53 | 5 |
| 15:54 | 1 |
| 합계 | 6 |

이는 클라이언트와 ALB 사이의 TLS 협상 실패 지표다.

실제 ALB ModifyRule 기록인 15:55:04~06 이전에 발생했으며 Target 5xx 및 TargetConnectionError와는 다른 오류 유형이다.

따라서 직접적인 ALB Target 전환 장애로 분류할 근거는 부족하다.

다만 발생 클라이언트와 정확한 원인은 확인되지 않았으므로 정상 요청이 모두 성공했다고 판단하지 않는다.

### 4.16 무중단 검증 판정

| 검증 항목 | 판정 | 근거 |
|---|---|---|
| ALB Rule 전환 | 확인 | CloudTrail ModifyRule |
| V1 → V2 요청 처리 대상 이동 | 확인 | RequestCountPerTarget |
| 1분 단위 요청 유입 공백 | 미관측 | RequestCount |
| Healthy Target 유지 | 확인 | HealthyHostCount |
| ECS 실행 용량 유지 | 확인 | RunningTaskCount |
| Target 5xx | 미관측 | CloudWatch 오류 지표 |
| Target 연결 오류 | 미관측 | TargetConnectionErrorCount |
| ALB 연결 거부 | 미관측 | RejectedConnectionCount |
| ALB 연결 활동 | 유지 관측 | Active/NewConnectionCount |
| 모든 읽기 요청 성공 | 미입증 | k6 원시 결과 없음 |
| 밀리초 단위 완전 무중단 | 미입증 | 60초 집계 한계 |
| 전체 사용자 기능 정상 | 미입증 | 기능별 E2E 검증 부족 |
| 쓰기 기능 무중단 | 해당 없음 | Write Gate 적용 |

#### 최종 판정

2026년 10월 19일 6차 Production Cutover에서 AWS CloudTrail 및 CloudWatch 지표를 교차 분석하여 V1 EC2에서 V2 ECS로의 트래픽 전환 상태를 검증했다.

CloudTrail 기준 15:55:04 KST에 Backend API, 15:55:06 KST에 Frontend ALB Listener Rule이 V1 0% / V2 100%로 변경된 기록을 확인했다.

전환 전후 ALB RequestCount에서 1분 단위 요청 공백이 관측되지 않았으며, Target Group별 요청 지표를 통해 V1에서 V2로 요청 처리 대상이 이동한 사실을 확인했다.

또한 전환 구간에 V1·V2 Healthy Target과 ECS Running Task가 유지됐으며 Target 5xx 및 Target 연결 오류 지표에서도 오류가 관측되지 않았다.

다만 15:53 KST에 ALB 5xx 1건과 TLS 협상 오류가 관측됐으며, 해당 오류와 트래픽 전환의 인과관계는 확정되지 않았다.

**따라서 확보된 AWS 관측 지표 범위에서는 V1 → V2 읽기 트래픽 전환 과정에서 서비스 중단이 관측되지 않았다고 판단한다.**

단, ALB Access Log가 비활성화되어 있었고 k6 Summary 및 원시 결과가 보존되지 않아 모든 개별 HTTP 요청의 성공 여부와 1분 미만의 짧은 중단 가능성까지 배제할 수는 없다.

이번 마이그레이션은 **읽기 트래픽 중단 미관측, 쓰기·인증 일시 제한 방식의 Production Cutover**로 평가한다.

---

## 5. Grafana 기반 모니터링 결과

Grafana 지표는 CloudTrail 및 CloudWatch 검증을 보완하는 관측 자료로 사용한다.

### 5.1 Production ALB 요청률

![Production ALB HTTP RPS](https://github.com/user-attachments/assets/fec46d04-8528-45b7-8e94-31e4d2641fe8)

| 시각(KST) | 요청률 |
|---|---|
| 15:45~15:49 | 약 0 RPS |
| 15:51 | 약 1 RPS |
| 15:52 | 약 4 RPS |
| 15:55 | 약 5 RPS |
| 15:57 | 약 6.1 RPS |
| 16:01 | 약 3 RPS |

- Production ALB에 요청 유입 확인
- 관측 구간 최대 약 6.1 RPS
- 전환 시점 전후 요청률 유지
- 실제 V1/V2 라우팅 이동은 Target Group별 지표로 별도 확인

### 5.2 ALB HTTP 5xx

![Production ALB HTTP 5xx](https://github.com/user-attachments/assets/8a360b1b-2214-42db-b529-556314d3ce75)

- 15:53 KST경 ALB 5xx 1건
- CloudTrail Write Gate Rule 생성: 15:53:37~38
- 실제 ALB 전환 기록: 15:55:04~06
- 오류 원인은 미확정
- Write Gate 검증 요청일 가능성은 있으나 단정하지 않음

### 5.3 ALB Target Response Time p95

![Production ALB Target Response Time p95](https://github.com/user-attachments/assets/e03e9327-1b6c-442a-9fb6-26fe05e38062)

- Grafana에서 15:55 KST경 약 270ms 상승 관측
- CloudWatch Target Group별 p95에서는 V2 FE 약 416ms 확인
- 두 값은 집계 대상 및 조건이 다를 수 있어 직접 비교하지 않음
- 사용자 전체 응답시간과 TargetResponseTime은 구분

### 5.4 ECS 및 ALB Target Health

![Production ECS Running Task](https://github.com/user-attachments/assets/11e7d7f5-6071-46c7-a93d-3af4e3f212c4)

![Production ALB Target Health](https://github.com/user-attachments/assets/75d47540-0fef-4935-8ad6-136776d9915b)

- FE·BE·AI Running Task 각각 최소 2개
- FE·BE Healthy Target 각각 2개
- Unhealthy Target 0개
- Cutover 전후 실행 용량 유지

### 5.5 DMS CDC Latency

![DMS CDC Latency](https://github.com/user-attachments/assets/6241aaa0-d063-4498-9e6b-a9c920b60f0b)

![DMS CDC Latency 추가 관측](https://github.com/user-attachments/assets/cd5fd825-96ec-4c7e-aa69-2a71279c49ca)

- CDC 지연 약 4초에서 0초로 감소하는 구간 관측
- DMS Full Load 100%
- Validation Pending/Failed 없음
- CDC Lag만으로 RPO 0을 확정할 수 없음

### 5.6 V1 Nginx 요청률

![V1 Nginx Request Rate](https://github.com/user-attachments/assets/79c6dfa5-099f-4953-adff-e042456e1641)

- V1 Nginx 요청률 약 0.2 RPS 관측
- V1 트래픽 잔존 여부 분석에 활용
- Health Check 및 내부 요청 포함 가능성 고려
- Nginx RPS가 0이 아니라는 이유만으로 ALB 전환 실패를 판단하지 않음

---

## 6. 데이터 정합성 및 RPO 검증

### 6.1 MySQL 데이터 검증

6차 Production Preflight에서는 MySQL 전체 테이블 수와 주요 데이터 행 수를 확인했다.

실제 테이블명은 공개하지 않고 검증 대상의 의미만 기록한다.

| 검증 대상 | 검증값 | 결과 |
|---|---:|---|
| 전체 테이블 수 | 22 | PASS |
| 친구 관계 데이터 | 438 | PASS |
| 인증 세션 데이터 | 155 | PASS |
| 취향 분석 데이터 | 0 | PASS |
| 상품 데이터 | 7,969 | PASS |
| AI 대화방 데이터 | 230 | PASS |
| 사용자 데이터 | 73 | PASS |
| 오류 보고 데이터 | 2 | PASS |

- DMS Running 확인
- Full Load 100%
- Validation Pending/Failed 없음
- 정의된 Preflight 검증 항목 PASS

### 6.2 PostgreSQL 데이터 검증

| 검증 대상 | 검증값 | 결과 |
|---|---:|---|
| 임베딩 모델 메타데이터 | 1 | PASS |
| 상품 문서 데이터 | 20,289 | PASS |
| 상품 Catalog 데이터 | 7,969 | PASS |
| Catalog 동기화 기록 | 0 | PASS |
| 전체 행 수 | 28,259 | PASS |
| 임베딩 타입 | vector(1024) | PASS |
| HNSW Cosine Index | 1 | PASS |

이전 마이그레이션 과정에서 V1/V2 행 수, PK, 스키마 및 데이터 해시 비교가 수행됐으며 정합성 일치가 보고됐다.

6차 Preflight에서는 Catalog 행 수 및 임베딩 구조가 확인됐다.

다만 6차 Preflight에서 전체 데이터 해시 비교를 다시 수행했다고 단정하지 않는다.

### 6.3 MySQL과 PostgreSQL의 마이그레이션 방식 구분

#### MySQL

- V1 EC2 MySQL → V2 RDS MySQL
- AWS DMS Full Load 및 CDC 기반 동기화
- Cutover 전 쓰기 제한
- 활성 트랜잭션 종료 확인
- DMS 중지 및 최종 반영 검증
- V2 데이터 정책 변경

#### PostgreSQL

- V1 EC2 PostgreSQL → V2 RDS PostgreSQL
- Dump/Restore 및 Catalog 사전 검증
- 상품 Catalog 및 임베딩 데이터 확인
- 최종 Dump 이후 발생한 쓰기 여부 검토
- 필요 시 최종 데이터 비교

MySQL은 DMS CDC의 최종 반영 상태가 중요하며 PostgreSQL은 Dump 시점 이후 변경분이 누락되지 않았는지가 중요하다.

따라서 두 DB의 RPO 0 검증 방법을 동일하게 적용하지 않는다.

### 6.4 최종 RPO 0 검증 범위

Preflight Summary:

- Data reconciliation: PASS
- All target database checks passed.

이는 정의된 대상 데이터베이스 검증 항목이 통과했다는 의미다.

최종 RPO 0을 입증하려면 다음 자료가 추가로 필요하다.

1. Write Gate 활성화 이후 기존 쓰기 트랜잭션 종료 확인
2. MySQL CDC 최종 반영 상태 확인
3. DMS 중지 시각과 Validation 결과 확인
4. PostgreSQL 최종 Dump 이후 성공한 쓰기 요청 존재 여부 확인
5. V1/V2 최종 데이터 정합성 비교
6. 성공 응답을 받은 쓰기 요청과 V2 저장 결과 대조

정상적으로 Write Gate에서 거절된 요청은 성공한 쓰기 요청의 데이터 유실과 구분한다.

반대로 성공 응답을 받았지만 V2에 반영되지 않은 쓰기 요청이 있다면 데이터 유실 가능성을 조사해야 한다.

**최종 RPO 0은 현재 확보된 자료만으로 확정하지 않는다.**

---

## 7. 장애 복구 정책 및 한계

### 7.1 Cutover 실패 시 복구 정책

6차 Cutover에는 다음 복구 정책이 정의됐다.

1. Gate OFF 확인 전 실패 또는 취소 발생
2. ALB Listener Rule을 V1으로 복원
3. V1 Healthy Target 최소 1개 확인
4. Write Gate 해제
5. V2 사용자 상태 플래그 복원 시도

### 7.2 복구 정책의 한계

- V2 데이터 정리 결과는 자동 복원되지 않음
- 재시도 전 V2 데이터 재적재 또는 초기화 필요 가능
- DMS 중지 이후 자동 재시작하지 않음
- Runner 손실 또는 AWS Control Plane 장애 시 수동 복구 필요
- V1 Service Recovery Step의 실제 성공 여부 미확정

GitHub Actions에서 복구 Step이 정의됐다는 사실과 실제 장애 상황에서 복구가 성공했다는 사실은 구분해야 한다.

따라서 자동 복구 정책의 존재는 확인됐지만 RTO 및 실제 복구 성공률은 추가 장애 주입 테스트가 필요하다.

---

## 8. 핵심 개선 성과

### 8.1 쓰기 제한 시간 개선

| 회차 | 기존 측정 기준 시간 | 비고 |
|---|---|---|
| 1차 | 46분 35초 이상 | Nginx Write Freeze, 종료 미확인 |
| 2차 | 630초 | 수동 ALB Gate |
| 3차 | 327~349초 | 수동 ALB Gate |
| 4차 | 59초 | Staging 자동 Cutover |
| 5차 | 129초 | Production Workflow 기준 |
| 6차 | 93초 | Production Workflow 기준 |

6차 AWS CloudTrail 기준 실제 Rule 유지 시간:

- 일반 쓰기: 102초
- 인증 Callback: 103초

#### 기존 측정 기준 비교

- 1차 대비 6차: 최소 45분 2초 단축
- 2차 대비 6차: 630초 → 93초
- 2차 대비 감소율: 약 85.2%
- 5차 대비 6차: 129초 → 93초
- 5차 대비 36초 단축(약 27.9%)

위 비교는 각 회차에 기록된 기존 운영 기준 수치를 사용한 결과다.

6차 실제 Rule 유지 시간 103초를 기준으로 비교하려면 다른 회차도 CloudTrail Rule 생성·삭제 시각으로 재측정해야 한다.

따라서 Workflow 기준 단축 성과와 실제 AWS Rule 수명은 구분해 제시한다.

### 8.2 Cutover 자동화 개선

| 개선 영역 | 초기 | 최종 |
|---|---|---|
| 트래픽 전환 | DNS 기반 | ALB Listener Rule |
| 실행 방식 | 수동 | GitHub Actions 자동화 |
| 사전 검증 | 수동 확인 | Preflight 20/20 PASS |
| 쓰기 제어 | Nginx Freeze | ALB Write Gate |
| 기존 기준 쓰기 제한 시간 | 최소 46분 35초 | 93초 |
| Cutover 단계 실행 시간 | 미측정 | 157초 |
| 전체 Workflow | 해당 없음 | 281초 |
| 데이터 검증 | 개별 확인 | DMS·PostgreSQL 검증 PASS |
| 장애 복구 | 수동 중심 | V1 복원·Gate 해제 정책 |
| 관측성 | 로그 중심 | Grafana·CloudWatch·CloudTrail·k6 |

### 8.3 5차 대비 6차 개선 성과

| 지표 | 5차 | 6차 | 결과 |
|---|---:|---:|---|
| Cutover 단계 | 192초 | 157초 | 18.2% 단축 |
| Workflow 기준 Gate | 129초 | 93초 | 27.9% 단축 |
| 전체 Workflow | 261초 | 281초 | 7.7% 증가 |

Cutover 단계의 시간 단축은 확인됐지만 전체 Workflow 실행 시간은 증가했다.

향후 Preflight, Cutover, Job 준비 및 단계 간 대기 시간을 구분해 전체 자동화 시간을 최적화할 필요가 있다.

### 8.4 무중단 검증 성과

최종 6차에서는 이전 리허설과 달리 실제 ALB 전환 시각과 요청 처리 대상 이동을 AWS 기록으로 교차 검증했다.

- CloudTrail에서 ALB 전환 시각 확보
- RequestCount로 1분 단위 요청 유입 확인
- RequestCountPerTarget으로 V1 → V2 처리 대상 이동 확인
- HealthyHostCount로 Target 가용성 확인
- RunningTaskCount로 ECS 실행 용량 유지 확인
- Target 오류 및 연결 오류 지표 확인
- 예외 지표와 증빙 한계 명시

이를 통해 **AWS 관측 지표 범위에서 읽기 트래픽 중단이 관측되지 않았다는 근거**를 확보했다.

단, 모든 개별 요청의 성공까지 증명한 것은 아니다.

---

## 9. 검증의 한계

### 9.1 무중단 검증 한계

- ALB Access Log 비활성화
- 6차 k6 Summary 미보존
- k6 원시 요청 결과 미확보
- k6 테스트와 실제 ALB 전환 구간의 정확한 중첩 여부 미확인
- CloudWatch 주요 지표가 60초 집계
- 모든 읽기 요청의 HTTP 성공률 미확인
- 밀리초 단위 요청 공백 여부 미확인
- ALB 5xx 1건의 정확한 원인 미확정
- TLS 협상 오류 6건의 발생 원인 미확정

### 9.2 데이터 정합성 한계

- 최종 RPO 0 증빙 부족
- MySQL CDC 최종 성공 쓰기 대조 필요
- PostgreSQL 최종 Dump 이후 변경 여부 확인 필요
- 최종 데이터 해시 비교 및 성공 응답 요청 대조 필요

### 9.3 기능 및 복구 검증 한계

- 5차 JWT 서명 키 불일치로 인증 오류 발생
- 인프라 Health Check만으로 사용자 기능 전체 정상 여부 판단 불가
- V1 자동 복구 실제 성공 여부 미확정
- V2 데이터 정리 결과 자동 복원 불가
- DMS 중지 이후 자동 재시작 불가

---

## 10. 향후 개선 사항

### 10.1 무중단 검증 강화

1. ALB Access Log 활성화 및 S3 보관
2. 외부 네트워크에서 k6 또는 Synthetic Canary 실행
3. ALB 전환 전 2분부터 전환 후 2분까지 읽기 요청 지속
4. 1초 이하 주기로 요청 결과 및 지연 기록
5. HTTP 상태 코드, 요청 시각, 요청 ID, 응답시간 저장
6. k6 JSON Summary와 원시 결과를 GitHub Artifact 및 S3에 보관
7. ALB Rule 변경 전후 JSON 저장
8. CloudWatch Metric Data 조회 결과 JSON 저장
9. CloudTrail 이벤트와 요청 로그의 시각 동기화
10. ALB 오류 및 TLS 협상 실패 원인 분석

### 10.2 Workflow 측정 개선

- Preflight Job 시작·종료 시각 기록
- Cutover Job 시작·종료 시각 기록
- Write Gate CreateRule/DeleteRule 시각 기록
- Gate 검증 완료 시각 별도 기록
- DMS 중지 및 데이터 정책 변경 시간 기록
- ALB ModifyRule 시작·완료 시간 기록
- Gate 해제 및 Health 검증 시간 기록
- Job 준비 및 단계 간 대기 시간 분석

### 10.3 데이터 정합성 강화

- MySQL CDC 최종 반영 확인
- PostgreSQL Dump 이후 변경 이력 검증
- V1/V2 최종 데이터 비교
- 성공한 쓰기 요청과 V2 저장 결과 대조
- RPO 0 판정 기준 문서화

### 10.4 장애 복구 검증

- ALB 전환 실패 상황 주입
- DMS 중지 실패 상황 주입
- V2 Target Unhealthy 상황 주입
- GitHub Actions 중단 및 취소 상황 검증
- V1 복원 및 Gate 해제 동작 검증
- 수동 복구 Runbook 작성
- 실제 RTO 측정

---

## 11. 검증에 사용한 주요 AWS Metric

| Namespace | Metric | Statistic |
|---|---|---|
| AWS/ApplicationELB | RequestCount | Sum |
| AWS/ApplicationELB | RequestCountPerTarget | Sum |
| AWS/ApplicationELB | HealthyHostCount | Minimum |
| AWS/ApplicationELB | UnHealthyHostCount | Maximum |
| AWS/ApplicationELB | HTTPCode_Target_5XX_Count | Sum |
| AWS/ApplicationELB | HTTPCode_ELB_5XX_Count | Sum |
| AWS/ApplicationELB | HTTP_Fixed_Response_Count | Sum |
| AWS/ApplicationELB | TargetConnectionErrorCount | Sum |
| AWS/ApplicationELB | RejectedConnectionCount | Sum |
| AWS/ApplicationELB | ActiveConnectionCount | Sum |
| AWS/ApplicationELB | NewConnectionCount | Sum |
| AWS/ApplicationELB | ClientTLSNegotiationErrorCount | Sum |
| AWS/ApplicationELB | TargetResponseTime | p95 |
| ECS/ContainerInsights | RunningTaskCount | Minimum |

- Region: ap-northeast-2
- 주요 Period: 60초
- 주요 관측 구간: 2026-10-19 15:48~16:01 KST
- Control Plane 근거: AWS CloudTrail
- 자동화 실행 근거: GitHub Actions
- 애플리케이션 보조 근거: CloudWatch Logs Insights

---

## 12. 결론

2026년 10월 17~19일 총 6차례의 NeedU V1 → V2 마이그레이션을 통해 DNS 기반 수동 전환에서 ALB 기반 자동 Cutover로 전환 절차를 개선했다.

1차에서는 PostgreSQL Dump/Restore, ECS 기동, Smoke Test 및 DNS 전환 과정에서 Nginx Write Freeze가 장시간 유지됐으며, 최종 보고 시점까지 최소 46분 35초 이상 지속됐다.

이후 PostgreSQL 사전 복원, ECS 사전 기동, ALB Listener Rule 기반 트래픽 전환, ALB Write Gate 제어 및 GitHub Actions 자동화를 도입했다.

최종 6차 Production에서는 다음 결과를 확인했다.

- Preflight: 20/20 PASS
- Cutover: SUCCESS
- 전체 Workflow: 281초
- Cutover 단계: 157초
- Workflow 기준 Write Gate: 93초
- 실제 AWS Gate Rule 유지 시간: 최대 103초
- Backend ALB 전환 기록: 15:55:04 KST
- Frontend ALB 전환 기록: 15:55:06 KST
- DMS Full Load 및 Validation: PASS
- PostgreSQL Catalog 검증: PASS
- 읽기 트래픽 중단: AWS 관측 지표상 미관측

기존 운영 기록 기준으로 1차 대비 6차 쓰기 제한 시간을 최소 45분 2초 단축했고, 2차 대비 약 85.2% 감소했다.

5차 대비 6차에서는 Cutover 단계가 35초(18.2%), Workflow 기준 Write Gate가 36초(27.9%) 단축됐다.

반면 전체 Workflow 실행 시간은 261초에서 281초로 20초 증가했으므로 전체 자동화 시간이 단축됐다고 평가하지 않는다.

또한 CloudTrail과 CloudWatch를 교차 검증하여 ALB 전환 시점에 V1에서 V2로 요청 처리 대상이 이동했으며, 1분 단위 요청 공백이나 Target 장애가 관측되지 않았음을 확인했다.

그러나 ALB Access Log 및 k6 원시 결과가 없어 모든 개별 HTTP 요청의 성공을 입증할 수는 없고, 최종 RPO 0 및 자동 복구 성공 여부도 추가 검증이 필요하다.

**최종적으로 NeedU 마이그레이션은 6차례의 반복 검증을 통해 수동 전환에서 자동화된 Production Cutover로 개선됐으며, 쓰기 제한 시간을 단축하고, AWS 관측 지표를 기반으로 읽기 트래픽 중단 여부를 검증할 수 있는 근거를 확보했다.**
