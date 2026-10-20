
# NeedU V1 → V2 마이그레이션 1~6차 비교 및 개선 결과

## 1. 개요

2026년 10월 17~19일 총 6차례의 마이그레이션 리허설 및 Production 전환을 진행하며 V1 EC2 환경에서 V2 ECS·RDS 환경으로 전환하는 절차를 개선했다.

초기에는 DNS 기반 수동 전환과 Nginx Write Freeze를 사용했으나, 이후 ALB Listener Rule 기반 전환, ALB Write Gate 도입, GitHub Actions 자동화를 통해 쓰기 제한 시간과 전환 절차를 개선했다.

최종 6차 Production에서는 다음 결과를 확인했다.

- Production Preflight: **20/20 PASS**
- Production Cutover: **SUCCESS**
- Preflight + Cutover 전체 실행 시간: **4분 41초(281초)**
- Cutover 단계 실행 시간: **2분 37초(157초)**
- Write Gate 지속 시간: **1분 33초(93초)**
- DMS Full Load 및 Validation: **PASS**
- PostgreSQL Catalog 데이터 검증: **PASS**
- 최종 RPO 0: **추가 증빙 필요**

Preflight 및 데이터 정합성 검증은 통과했지만, Cutover 직전 성공한 모든 쓰기가 V2에 반영됐다는 최종 RPO 0까지 확정한 것은 아니다.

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
| 쓰기 제한 시간 | **46분 35초 이상** | **10분 30초** | **5분 27초~5분 49초** | **59초** | **129초** | **93초** |
| Preflight 단계 | 미측정 | 미측정 | 미측정 | 미확정 | 62초 | 77초 |
| Cutover 단계 | 미측정 | 미측정 | 미측정 | 미확정 | 192초 | 157초 |
| Preflight + Cutover 전체 | 해당 없음 | 해당 없음 | 해당 없음 | 미확정 | **261초** | **281초** |
| 주요 결과 | DNS 전환 검증 | ALB 전환 검증 | 수동 절차 개선 | 자동화 성공 | JWT 문제 발견 | 최종 자동 전환 성공 |

※ 1차 Write Freeze는 16:58:25 KST에 시작했고 17:45 KST 최종 보고 시점에도 유지 중이었다. 따라서 46분 35초는 실제 종료 시간이 아니라 확인된 최소 지속 시간이다.

※ 3차 Write Gate ON은 13:19분대, 늦어도 13:19:22 KST 이전으로 확인된다. Gate OFF는 13:24:49 KST이므로 지속 시간은 5분 27초~5분 49초 범위로 산정했다.

※ 1차 Nginx Write Freeze와 2~6차 ALB Write Gate는 구현 방식이 다르다. 비교 대상은 쓰기 제한이 유지된 시간이며 전체 서비스 중단 시간이 아니다.

### 2.2 5차 및 6차 실행 시간 비교

| 항목 | 5차 Production | 6차 Production | 변화 |
|---|---:|---:|---:|
| Preflight | 62초 | 77초 | 15초 증가 |
| Cutover 단계 | 192초 | 157초 | **35초 단축** |
| 단계별 시간 합계 | 254초 | 234초 | 20초 단축 |
| 전체 Workflow | 261초 | 281초 | **20초 증가** |
| 단계 합계 외 시간 | 7초 | 47초 | 40초 증가 |
| Write Gate | 129초 | 93초 | **36초 단축** |
| Preflight 결과 | 20/20 PASS | 20/20 PASS | 동일 |
| Cutover 결과 | SUCCESS | SUCCESS | 동일 |

GitHub Actions 전체 실행 시간은 Preflight와 Cutover를 포함한 값이다.

- [5차 GitHub Actions 실행 기록](https://github.com/100-hours-a-week/KTB4-4th-CLOUD/actions/runs/39189742542)
- [6차 GitHub Actions 실행 기록](https://github.com/100-hours-a-week/KTB4-4th-CLOUD/actions/runs/39212282137/usage)

개별 단계의 실행 시간 합계와 전체 Workflow 실행 시간 사이에는 차이가 존재한다.

해당 차이의 정확한 원인은 Job 및 Step별 로그를 확인해야 한다.

따라서 6차는 Cutover 단계와 Write Gate 지속 시간이 단축됐지만, 전체 Workflow 실행 시간까지 단축된 것은 아니다.

---

## 3. 단계별 개선

### 3.1 1차 → 2차: DNS 기반 Write Freeze에서 ALB Write Gate로 전환

#### 문제

1차에서는 Nginx Write Freeze를 적용한 상태에서 PostgreSQL Dump/Restore, DMS 중지, ECS 기동, Smoke Test 및 DNS 전환을 순차적으로 진행했다.

| 1차 주요 단계 | 시각 (KST) |
|---|---|
| Write Freeze ON | 16:58:25 |
| PostgreSQL 최종 Dump 완료 | 17:03:22 |
| DMS 중지 | 17:06:20 |
| ECS Health Check 완료 | 약 17:16 |
| DNS 전환 완료 | 약 17:22 |
| 전환 후 Smoke Test 완료 | 약 17:24 |
| 리허설 완료 보고 | 17:45 |
| Write Freeze OFF | 미확인 |

- Write Freeze 시작부터 DNS 전환까지 약 **23분 35초** 소요
- 최종 완료 보고 시점까지 최소 **46분 35초 이상** 지속
- DNS 전환은 TTL 및 클라이언트 DNS 캐시의 영향을 받을 수 있음
- V2에서 쓰기가 발생한 이후에는 단순 DNS 롤백만으로 데이터 정합성을 보장하기 어려움

#### 개선

- DNS 대신 ALB Listener Rule 기반 트래픽 전환 도입
- Nginx Write Freeze 대신 ALB Write Gate 도입
- 트래픽 라우팅과 쓰기 제어를 분리
- DMS 중지 및 데이터 검증 절차 개선

#### 결과

2차에서 확인한 주요 시각은 다음과 같다.

| 단계 | 시각 (KST) |
|---|---|
| Write Gate ON | 22:41:30 |
| DMS 중지 | 22:44:30 |
| MySQL 정책 변경 완료 | 22:45:50 |
| Write Gate OFF | 22:52:00 |

- 2차 Write Gate 지속 시간: **10분 30초**
- 1차 최소 관측 시간 대비 **36분 5초 이상 단축**
- 쓰기 제한 시작부터 DMS 중지까지 **7분 55초 → 3분**으로 단축

단, 1차 Write Freeze의 실제 해제 시각이 확인되지 않았으므로 36분 5초는 정확한 전체 지속 시간 차이가 아닌 최소 단축 폭이다.

### 3.2 2차 → 3차: 수동 ALB 전환 절차 개선

#### 문제

- 2차 Write Gate 지속 시간 10분 30초
- k6 총 35,944건 중 1,252건 실패
- 수동 단계 실행 및 확인 과정에서 쓰기 제한 시간 증가

#### 개선

- PostgreSQL 사전 복원
- ECS 사전 기동 및 Target Health 확인
- Cutover 이전 Smoke Test 수행
- DMS 중지 및 ALB 전환 순서 정리
- 단계별 실행 시각 기록

#### 3차 주요 타임라인

| 단계 | 시각 (KST) |
|---|---|
| Write Gate ON | 13:19:00~13:19:22 범위 |
| PostgreSQL 활성 트랜잭션 0 확인 | 13:19:22 |
| DMS 중지 | 13:20:05 |
| MySQL 활성 트랜잭션 0 확인 | 13:20:27 |
| MySQL 정책 변경 완료 | 13:21:22 |
| ALB 전환 | 13:22:30 |
| Write Gate OFF | 13:24:49 |
| HTTP 200 응답 확인 | 13:26:17~13:26:23 |

#### 결과

- Write Gate 지속 시간: **5분 27초~5분 49초**
- 2차 대비 **4분 41초~5분 3초 단축**
- DMS 중지부터 ALB 전환까지 **2분 25초**
- ALB 전환부터 Gate OFF까지 **2분 19초**
- Smoke Test 7/7 PASS
- 여전히 Write Gate 120초 목표 초과

수동 절차를 개선했지만 단계별 확인 및 작업자 간 실행 대기로 인해 자동화가 필요하다는 점을 확인했다.

### 3.3 3차 → 4차: GitHub Actions Cutover 자동화

#### 문제

- DMS 중지, 데이터 정책 변경, ALB 전환, Write Gate 해제를 수동 실행
- 작업자 간 승인 및 실행 대기로 Gate 유지 시간 증가
- 3차 Write Gate가 120초 목표 초과

#### 개선

- GitHub Actions 기반 Preflight/Cutover 자동화
- DMS 중지 및 ALB 전환 자동 실행
- ECS 및 Target Health 검증
- 조건 충족 후 Write Gate 자동 해제

#### 결과

- Write Gate 지속 시간: **59초**
- 120초 목표 달성
- 3차 대비 Write Gate 지속 시간 최소 **4분 28초 단축**
- Cutover 전 k6 3,001건에서 HTTP 실패 0건 관측
- 수동 전환에서 자동 전환으로 개선

다만 k6 Threshold 실패가 별도로 보고됐으므로 HTTP 실패 0건과 전체 테스트 PASS는 구분한다.

4차 전체 Workflow 실행 시간은 현재 확보한 기록만으로 확정하지 않는다.

### 3.4 4차 → 5차: Production 환경 적용

#### 개선

- Staging에서 검증한 자동 Cutover를 Production에 적용
- DMS, ECS, ALB, MySQL 및 PostgreSQL 사전 검증
- Production 환경의 인증 및 애플리케이션 연동 검증
- GitHub Actions 단계별 실행 시간 측정

#### 결과

- Preflight 20/20 PASS
- Cutover SUCCESS
- Preflight 단계 **62초**
- Cutover 단계 **192초**
- Preflight + Cutover 전체 **261초**
- Write Gate 지속 시간 **129초**
- V1/V2 JWT 서명 키 불일치로 HTTP 401 발생 원인 확인

#### Write Gate 기록

| 단계 | 시각 (KST) |
|---|---|
| Gate ON | 11:25:45 |
| Gate OFF | 11:27:54 |

```text
Write Freeze = 11:27:54 - 11:25:45
             = 129초
             = 2분 9초
```

4차 Staging의 Write Gate 59초보다 5차 Production의 129초가 길었다.

다만 환경과 실행 조건이 다르므로 증가 원인을 Production 추가 검증 때문이라고 단정할 수는 없다.

또한 5차에서 JWT 서명 키 불일치로 HTTP 401이 발생했으므로 인프라 Health Check 외에 실제 인증 기능을 검증할 필요성을 확인했다.

### 3.5 5차 → 6차: 최종 Production 전환 개선

#### 실행 시간 비교

| 항목 | 5차 | 6차 | 변화 |
|---|---:|---:|---:|
| Preflight | 62초 | 77초 | +15초 |
| Cutover 단계 | 192초 | 157초 | **35초 단축** |
| Preflight + Cutover 전체 | 261초 | 281초 | **20초 증가** |
| Write Gate 지속 | 129초 | 93초 | **36초 단축** |
| Preflight 결과 | 20/20 PASS | 20/20 PASS | 동일 |
| Cutover 결과 | SUCCESS | SUCCESS | 동일 |

#### 6차 Preflight

- 결과: **PASS**
- 완료: **2026-10-19 15:52:28 KST**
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

[6차 Cutover Summary](https://github.com/100-hours-a-week/KTB4-4th-CLOUD/actions/runs/39212282137#summary-117928668672)

- Result: SUCCESS
- Cutover 단계 실행 시간: **157초**
- Preflight + Cutover 전체 실행 시간: **281초**

#### 6차 Write Gate 기록

| 단계 | 시각 (KST) |
|---|---|
| Gate ON | 15:53:49 |
| Gate OFF | 15:55:22 |

```text
Write Freeze = 15:55:22 - 15:53:49
             = 93초
             = 1분 33초
```

#### 추가 개선

- 실패 또는 취소 시 ALB V1 복원 정책 구체화
- V1 Healthy Target 최소 1개 확인 후 Gate 해제
- V2 사용자 상태 복원 시도
- V2 데이터 정리 범위 명확화
- Cutover 재시도 조건 및 수동 복구 필요 상황 명시

단, 실제 V1 Service Recovery Step은 확인되지 않았으며 자동 복구의 성공 여부는 추가 검증이 필요하다.

---

## 4. Grafana 기반 검증 결과

아래 이미지는 6차 Production 전환 시간대의 모니터링 자료로 정리한 것이다.

다만 Grafana 지표의 관측 사실과 Cutover 성공 또는 데이터 정합성의 직접적인 증거는 구분한다.

### 4.1 ALB 요청률: Production 트래픽 유입

![Production ALB HTTP RPS](https://github.com/user-attachments/assets/fec46d04-8528-45b7-8e94-31e4d2641fe8)

| 시각 (KST) | 요청률 |
|---|---|
| 15:45~15:49 | 약 0 RPS |
| 15:51 | 약 1 RPS |
| 15:52 | 약 4 RPS |
| 15:55 | 약 5 RPS |
| 15:57 | 약 6.1 RPS |
| 16:01 | 약 3 RPS |

- Production ALB에 요청이 유입되는 상태 확인
- 관측 구간 최대 약 6.1 RPS
- 실제 V1/V2 라우팅 비율은 ALB Listener Rule 설정으로 별도 검증 필요

### 4.2 ALB 5xx: 오류 관측

![Production ALB HTTP 5xx](https://github.com/user-attachments/assets/8a360b1b-2214-42db-b529-556314d3ce75)

- 15:53 KST경 ALB 5xx 1건 관측
- 6차 Write Gate ON은 15:53:49 KST
- 오류 발생 시각과 Write Gate 활성화 시각이 근접함
- 정확한 인과관계는 ALB Access Log 및 애플리케이션 로그 대조 필요

해당 오류가 Write Gate 때문에 발생했다고 확정하지 않는다.

### 4.3 ALB 응답 지연: Target Response Time p95

![Production ALB Target Response Time p95](https://github.com/user-attachments/assets/e03e9327-1b6c-442a-9fb6-26fe05e38062)

- 15:55 KST경 약 270ms까지 일시적으로 상승
- Target 응답 지연 상태 관측
- 사용자 전체 응답시간과 ALB Target Response Time은 구분

### 4.4 ECS 및 ALB Target Health

![Production ECS Running Task](https://github.com/user-attachments/assets/11e7d7f5-6071-46c7-a93d-3af4e3f212c4)

![Production ALB Target Health](https://github.com/user-attachments/assets/75d47540-0fef-4935-8ad6-136776d9915b)

- FE/BE/AI Running Task 각각 2개 이상
- FE/BE Healthy Target 각각 2개
- Unhealthy Target 0개
- ECS 및 ALB Target Health 검증 PASS

이는 인프라의 정상 상태를 나타내며 실제 사용자 기능 전체가 정상임을 의미하지는 않는다.

### 4.5 DMS CDC Latency

![DMS CDC Latency](https://github.com/user-attachments/assets/6241aaa0-d063-4498-9e6b-a9c920b60f0b)

![DMS CDC Latency 추가 관측](https://github.com/user-attachments/assets/cd5fd825-96ec-4c7e-aa69-2a71279c49ca)

- CDC 지연 약 4초에서 0초로 감소하는 구간 관측
- DMS Full Load 100% 및 Validation Pending/Failed 없음
- CDC Lag만으로 RPO 0을 확정할 수 없음
- 최종 데이터 정합성은 별도 검증 필요

### 4.6 V1 Nginx 요청률

![V1 Nginx Request Rate](https://github.com/user-attachments/assets/79c6dfa5-099f-4953-adff-e042456e1641)

- V1 Nginx 요청률 약 0.2 RPS 관측
- V1 트래픽 잔존 여부 분석에 활용
- Health Check 및 내부 요청 포함 가능성 고려
- Nginx RPS가 0이 아니라는 이유만으로 ALB 전환 실패를 판단하지 않음

---

## 5. 데이터 정합성 및 복구 검증

### 5.1 MySQL 데이터 검증

6차 Production Preflight에서는 MySQL 전체 테이블 수와 주요 데이터 행 수를 확인했다.

실제 테이블명은 노출하지 않는다.

| 검증 대상 | 6차 검증값 | 결과 |
|---|---:|---|
| 전체 테이블 수 | 22 | PASS |
| 친구 관계 데이터 | 438 | PASS |
| 인증 세션 데이터 | 155 | PASS |
| 취향 분석 데이터 | 0 | PASS |
| 상품 데이터 | 7,969 | PASS |
| AI 대화방 데이터 | 230 | PASS |
| 사용자 데이터 | 73 | PASS |
| 오류 보고 데이터 | 2 | PASS |

DMS는 Running 상태였으며 Full Load 100%, Validation Pending/Failed 없음이 확인됐다.

### 5.2 PostgreSQL 데이터 검증

| 검증 대상 | 6차 검증값 | 결과 |
|---|---:|---|
| 임베딩 모델 메타데이터 | 1 | PASS |
| 상품 문서 데이터 | 20,289 | PASS |
| 상품 Catalog 데이터 | 7,969 | PASS |
| Catalog 동기화 기록 | 0 | PASS |
| 전체 행 수 | 28,259 | PASS |
| 임베딩 타입 | vector(1024) | PASS |
| HNSW Cosine Index | 1 | PASS |

기존 이전 과정에서 V1/V2 행 수, PK, 스키마 및 전체 데이터 해시 비교가 수행됐으며 정합성 일치가 보고됐다.

6차 Preflight에서도 같은 Catalog 데이터 행 수와 임베딩 구조를 확인했다.

단, 6차 Preflight 자체가 전체 데이터 해시 비교를 다시 수행했다고 단정하지 않는다.

### 5.3 RPO 0 검증 범위

Preflight Summary에는 다음 결과가 기록됐다.

```text
Data reconciliation: PASS

All target database checks passed.
```

이는 정의된 대상 데이터베이스 검증 항목이 통과했다는 의미다.

최종 RPO 0을 입증하려면 다음 증빙이 추가로 필요하다.

1. Write Gate ON 이후 활성 쓰기 트랜잭션 종료 확인
2. MySQL CDC 최종 반영 상태 확인
3. DMS 중지 시점 및 Validation 결과
4. PostgreSQL 최종 Dump 이후 성공한 쓰기 요청 존재 여부 확인
5. V1/V2 데이터 최종 정합성 비교
6. 성공 응답을 받은 쓰기 요청의 V2 반영 여부 확인

따라서 최종 RPO 0은 현재 자료만으로 확정하지 않는다.

### 5.4 실패 시 복구 정책

6차 Cutover에는 다음 정책이 적용됐다.

- Gate OFF 확인 전 실패 또는 취소 시 ALB를 V1으로 복원
- V1 Healthy Target 최소 1개 확인
- Write Gate 해제
- V2 사용자 상태 플래그 복원 시도

다만 다음 한계가 존재한다.

- V2 데이터 정리 결과는 자동 복원되지 않음
- 재시도 전 V2 데이터 재적재 또는 초기화 필요
- DMS 중지 이후 자동 재시작하지 않음
- Runner 손실 또는 AWS Control Plane 장애 시 수동 복구 필요
- V1 Service Recovery Step 실제 성공 여부 미확정

따라서 자동 복구 정책의 존재와 실제 장애 상황에서의 복구 성공은 구분해야 한다.

---

## 6. 핵심 개선 성과

### 6.1 쓰기 제한 시간 개선

| 회차 | Write Freeze/Gate 지속 시간 | 비고 |
|---|---|---|
| 1차 | **46분 35초 이상** | Nginx Write Freeze, 종료 미확인 |
| 2차 | **10분 30초** | 수동 ALB Write Gate |
| 3차 | **5분 27초~5분 49초** | 수동 ALB Write Gate |
| 4차 | **59초** | Staging 자동 Cutover |
| 5차 | **129초** | Production 자동 Cutover |
| 6차 | **93초** | 최종 Production 자동 Cutover |

#### 개선 결과

- 1차 대비 6차 쓰기 제한 시간: **최소 45분 2초 단축**
- 2차 대비 6차 Write Gate: **630초 → 93초**
- 2차 대비 6차 감소율: **약 85.2%**
- 5차 대비 6차 Write Gate: **36초 단축(약 27.9%)**

1차는 Nginx Write Freeze, 2~6차는 ALB Write Gate이므로 동일한 구현 방식의 성능 비교는 아니다.

또한 4차 Staging에서 59초를 달성했으므로 모든 회차에서 지속 시간이 순차적으로 감소한 것은 아니다.

### 6.2 Cutover 자동화 개선

| 개선 영역 | 초기 | 최종 |
|---|---|---|
| 트래픽 전환 | DNS 기반 | ALB Listener Rule |
| 실행 방식 | 수동 | GitHub Actions 자동화 |
| 사전 검증 | 수동 확인 | Preflight 20/20 PASS |
| 쓰기 제어 | Nginx Write Freeze | ALB Write Gate |
| 쓰기 제한 시간 | 46분 35초 이상 | 93초 |
| Cutover 단계 시간 | 수동, 미측정 | 157초 |
| 전체 자동화 시간 | 해당 없음 | 281초 |
| 데이터 정합성 | 개별 검증 | DMS 및 PostgreSQL 사전 검증 PASS |
| 장애 복구 | 수동 중심 | V1 복원·Gate 해제 정책 |
| 관측성 | 로그 중심 | Grafana·CloudWatch·k6 |

### 6.3 5차 대비 6차 개선 성과

| 지표 | 5차 | 6차 | 결과 |
|---|---:|---:|---|
| Cutover 단계 | 192초 | 157초 | **18.2% 단축** |
| Write Gate | 129초 | 93초 | **27.9% 단축** |
| 전체 Workflow | 261초 | 281초 | **7.7% 증가** |

Cutover 단계의 시간 단축은 확인됐지만, 전체 Workflow 실행 시간은 증가했다.

향후에는 Preflight, Cutover, 단계 간 대기 및 기타 Workflow 실행 시간을 개별 측정해 전체 자동화 시간을 최적화할 필요가 있다.

### 6.4 개선 과정에서 확인한 한계

- 5차 JWT 서명 키 불일치로 인증 오류 발생
- 6차 최종 RPO 0 증빙 부족
- Cutover 중 전체 HTTP 성공률 및 p95 확보 부족
- Cutover 이후 최종 ALB Listener Rule 가중치 직접 증빙 필요
- V1 자동 복구의 실제 성공 여부 미확정
- V2 데이터 정리 결과 자동 복원 불가
- DMS 중지 이후 자동 재시작 불가

---

## 7. 향후 개선 사항

| 개선 항목 | 적용 방향 |
|---|---|
| Workflow 시간 | Preflight/Cutover/대기 시간 분리 측정 |
| Write Gate | ON/OFF 및 내부 단계별 소요 시간 자동 기록 |
| JWT 인증 | 기존 V1 JWT를 이용한 V2 인증 검증 |
| MySQL | CDC 최종 반영 및 성공한 쓰기 요청 대조 |
| PostgreSQL | Dump 이후 쓰기 이력 및 최종 데이터 비교 |
| ALB | 전환 후 Listener Rule 가중치 자동 저장 |
| ECS | Cutover 이후 Health 지속 관측 |
| k6 | Summary 및 Prometheus Remote Write 구성 |
| V2 데이터 정리 | 백업 및 재적재 절차 마련 |
| V1 복구 | 장애 주입을 통한 자동 복구 검증 |
| DMS 복구 | 중지 이후 수동 재시작 Runbook 마련 |

---

## 8. 결론

2026년 10월 17~19일 총 6차례의 NeedU V1 → V2 마이그레이션을 통해 DNS 기반 수동 전환에서 ALB 기반 자동 Cutover로 전환 절차를 개선했다.

1차에서는 PostgreSQL Dump/Restore, ECS 기동, Smoke Test 및 DNS 전환 과정에서 Nginx Write Freeze가 장시간 유지됐으며, 최종 보고 시점까지 최소 46분 35초 이상 지속됐다.

이후 PostgreSQL 사전 복원, ECS 사전 기동, ALB Listener Rule 기반 전환, Write Gate 제어 및 GitHub Actions 자동화를 도입했다.

최종 6차 Production에서는 다음 결과를 확인했다.

- Preflight: **20/20 PASS**
- Cutover: **SUCCESS**
- Preflight + Cutover 전체 실행 시간: **281초**
- Cutover 단계 실행 시간: **157초**
- Write Gate 지속 시간: **93초**
- DMS Full Load 및 Validation: **PASS**
- PostgreSQL Catalog 데이터 검증: **PASS**

1차 최소 관측치와 비교하면 쓰기 제한 시간을 최소 45분 2초 단축했으며, 2차 ALB Write Gate 630초 대비 6차 93초로 약 85.2% 감소했다.

5차 대비 6차에서는 Cutover 단계가 35초(18.2%), Write Gate가 36초(27.9%) 단축됐다.

반면 Preflight와 Cutover를 포함한 전체 Workflow 실행 시간은 261초에서 281초로 20초 증가했으므로, 전체 자동화 시간이 단축됐다고 평가하지 않는다.

또한 최종 Production에서 데이터베이스 사전 검증은 PASS했으나, Cutover 직전 모든 성공 쓰기의 반영 여부를 입증하는 최종 RPO 0은 추가 증빙이 필요하다.

실패 시 V1 복원 및 Write Gate 해제 정책도 구체화했지만 실제 장애 상황에서의 자동 복구 성공 여부는 별도로 검증해야 한다.

**최종적으로 6차례의 마이그레이션을 통해 전환 절차의 자동화와 반복 가능성을 높이고, 쓰기 제한 시간을 단축했으며, 데이터 정합성 검증 및 장애 복구 정책을 체계화했다.**
