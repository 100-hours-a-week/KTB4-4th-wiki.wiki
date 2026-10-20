
# NeedU V1 → V2 마이그레이션 1~6차 비교 및 개선 결과

## 1. 개요

2026년 10월 17~19일 총 6차례의 마이그레이션 리허설 및 Production 전환을 진행하며 V1 EC2 환경에서 V2 ECS·RDS 환경으로 전환하는 절차를 개선했다.

초기에는 DNS 기반 수동 전환과 Nginx Write Freeze를 사용했으나, 이후 ALB Listener Rule 기반 전환, Write Gate 도입, GitHub Actions 자동화를 통해 쓰기 제한 시간과 전환 절차를 단축했다.

최종 Production에서는 **Preflight 20/20 PASS, Cutover SUCCESS, RPO 0**을 달성했다.

## 2. 회차별 결과 비교

| 항목 | 1차 | 2차 | 3차 | 4차 | 5차 | 6차 |
|---|---|---|---|---|---|---|
| 환경 | Staging | Staging | Staging | Staging | Production | Production |
| 전환 방식 | DNS | ALB | ALB | ALB | ALB | ALB |
| Cutover 실행 | 수동 | 수동 | 수동 | 자동 | 자동 | 자동 |
| 쓰기 제어 | Nginx Write Freeze | ALB Write Gate | ALB Write Gate | ALB Write Gate | ALB Write Gate | ALB Write Gate |
| 사전 검증 | 수동 | 수동 | Smoke 7/7 | 자동 PASS | 20/20 PASS | 20/20 PASS |
| Write Freeze/Gate 지속 시간 | **46분 35초 이상** | **10분 30초** | **4분 50초~5분 49초** | **59초** | **2분 9초** | **1분 33초** |
| Cutover 실행 시간 | 미측정 | 미측정 | 미측정 | 미측정 | 3분 12초 | 2분 37초 |
| 주요 결과 | DNS 전환 검증 | ALB 전환 검증 | 수동 절차 개선 | 자동화 성공 | 인증 문제 발견 | 최종 전환 성공 |

※ 1차 Write Freeze는 16:58:25 KST에 시작했고, 17:45 KST 최종 보고 시점에도 유지 중이었다. 따라서 **46분 35초는 실제 종료 시간이 아니라 확인된 최소 지속 시간**이다.

※ 1차의 Nginx Write Freeze와 2~6차의 ALB Write Gate는 제어 방식이 다르다. 위 표는 쓰기 제한이 유지된 시간을 비교한 것이며, 실제 서비스 전체 중단 시간을 의미하지 않는다.

## 3. 단계별 개선

### 3.1 1차 → 2차: DNS 기반 Write Freeze에서 ALB Write Gate로 전환

**문제**

1차에서는 Nginx Write Freeze를 적용한 상태에서 PostgreSQL Dump/Restore, DMS 중지, ECS 기동, Smoke Test 및 DNS 전환을 순차적으로 진행했다.

| 1차 주요 단계 | 시각 (KST) |
|---|---|
| Write Freeze ON | 16:58:25 |
| PostgreSQL 최종 Dump 완료 | 17:03:22 |
| DMS 중지 | 17:06:20 |
| ECS Health Check 완료 | 17:16 |
| DNS 전환 완료 | 17:22 |
| 전환 후 Smoke Test 완료 | 17:24 |
| 리허설 완료 보고 | 17:45 |
| Write Freeze OFF | 미확인 |

- Write Freeze 시작부터 DNS 전환까지 **23분 35초** 소요
- 최종 완료 보고 시점까지 Write Freeze가 유지되어 **최소 46분 35초 이상** 지속
- DNS 전환 시점이 TTL 및 DNS 캐시의 영향을 받을 수 있음
- V2 쓰기 검증 이후에는 단순 DNS 롤백이 어려운 상태 발생

**개선**

- DNS 대신 ALB Listener Rule 기반 트래픽 전환 도입
- Nginx Write Freeze 대신 ALB Write Gate 도입
- 트래픽 전환과 쓰기 제어를 분리
- DMS 중지 및 데이터 검증 절차 개선

**결과**

- 2차 Write Gate 지속 시간: **10분 30초**
- 쓰기 제한 시간의 상한을 1차 최소 관측치와 비교하면 **36분 5초 이상 단축**
- Freeze/Gate 시작부터 DMS 중지까지 **7분 55초 → 3분**으로 단축

단, 1차 Write Freeze의 실제 해제 시각이 확인되지 않았으므로 36분 5초는 정확한 전체 지속 시간 차이가 아닌 최소 단축 폭이다.

### 3.2 2차 → 3차: 수동 전환 시간 단축

**문제**

- 2차 Write Gate 지속 시간 10분 30초
- k6 35,944건 중 1,252건 실패
- 수동으로 여러 단계를 실행하면서 쓰기 제한 시간 증가

**개선**

- PostgreSQL 사전 복원
- ECS 사전 기동 및 Health Check 확인
- Cutover 이전 Smoke Test 수행
- DMS 중지 및 ALB 전환 순서 정리

**결과**

- Write Gate 지속 시간: **4분 50초~5분 49초**
- 2차 대비 약 **4분 41초~5분 40초 단축**
- Smoke Test 7/7 PASS
- 여전히 120초 목표를 달성하지 못해 자동화 필요성 확인

### 3.3 3차 → 4차: GitHub Actions Cutover 자동화

**문제**

- DMS 중지, 데이터 정책 변경, ALB 전환, Write Gate 해제를 수동 실행
- 작업자 간 승인 및 실행 대기로 Gate 유지 시간 증가
- 3차 Write Gate가 120초 목표를 초과

**개선**

- GitHub Actions 기반 Preflight/Cutover 자동화
- DMS 중지 및 ALB 전환 자동 실행
- ECS 및 Target Health 검증
- 조건 충족 후 Write Gate 자동 해제

**결과**

- Write Gate 지속 시간: **59초**
- 120초 목표 달성
- Cutover 전 k6 3,001건, HTTP 실패율 0%
- 수동 전환에서 자동 전환으로 개선

### 3.4 4차 → 5차: Production 환경 적용

**개선**

- Staging에서 검증한 자동 Cutover를 Production에 적용
- DMS, ECS, ALB, MySQL 및 PostgreSQL 사전 검증
- Production 환경의 인증 및 애플리케이션 연동 검증

**결과**

- Preflight 20/20 PASS
- Cutover SUCCESS
- Cutover 실행 시간 **192초**
- Write Gate 지속 시간 **129초**
- V1/V2 JWT 서명 키 불일치로 HTTP 401 발생 원인 확인

4차 Staging의 Write Gate 59초보다 Production의 129초가 길었으므로, Production 전환 과정의 추가 검증 및 실행 시간 단축이 필요했다.

### 3.5 5차 → 6차: 최종 Production 전환 개선

| 항목 | 5차 | 6차 | 변화 |
|---|---:|---:|---:|
| Preflight | 62초 | 77초 | +15초 |
| Cutover 실행 | 192초 | 157초 | **35초 단축** |
| Write Gate 지속 | 129초 | 93초 | **36초 단축** |
| Preflight 결과 | 20/20 PASS | 20/20 PASS | 동일 |
| Cutover 결과 | SUCCESS | SUCCESS | 동일 |

**6차 실제 Write Gate 기록**

- Gate ON: 2026-10-19 15:53:49 KST
- Gate OFF: 2026-10-19 15:55:22 KST
- 지속 시간: **93초**

**추가 개선**

- 실패 시 V1 Healthy Target 확인 후 Gate 해제
- V2 사용자 상태 복원 시도
- 데이터 정리 및 재시도 조건 명확화
- 최종 Production 전환 시간 단축

## 4. Grafana 기반 검증 결과

아래 이미지는 최종 Production 전환 과정에서 수집한 지표다. 회차별 비교 그래프가 아니라 **6차 전환 상태를 검증하는 자료**로 사용한다.

### 4.1 ALB 요청률: V2 트래픽 유입

![6차 Production ALB HTTP RPS](https://github.com/user-attachments/assets/fec46d04-8528-45b7-8e94-31e4d2641fe8)

- 최종 Production 관측에서 ALB 요청률 최대 약 6.1 RPS 확인
- Cutover 전후 트래픽 유입 상태 확인
- 실제 V1/V2 라우팅 비율은 ALB Listener Rule 설정으로 검증

### 4.2 ALB 5xx: 전환 중 오류 관측

![6차 Production ALB 5xx](https://github.com/user-attachments/assets/8a360b1b-2214-42db-b529-556314d3ce75)

- 15:53 KST경 ALB 5xx 1건 관측
- 전환 중 발생한 오류를 Grafana에서 확인
- 오류 원인은 ALB Access Log 및 애플리케이션 로그와 대조 필요

### 4.3 ALB 응답 지연: p95 확인

![6차 Production ALB Target Response Time p95](https://github.com/user-attachments/assets/e03e9327-1b6c-442a-9fb6-26fe05e38062)

- 전환 구간에서 일시적으로 약 270ms까지 상승
- Target 응답 지연 상태 확인
- 사용자 전체 응답시간과 ALB Target Response Time은 구분하여 해석

### 4.4 ECS 및 ALB Target Health

![6차 Production ECS Running Task](https://github.com/user-attachments/assets/11e7d7f5-6071-46c7-a93d-3af4e3f212c4)

![6차 Production ALB Target Health](https://github.com/user-attachments/assets/75d47540-0fef-4935-8ad6-136776d9915b)

- FE/BE/AI Running Task 각각 2개
- FE/BE Healthy Target 각각 2개
- Unhealthy Target 0개
- ECS 및 ALB Target Health 검증 PASS

### 4.5 DMS CDC Latency

![DMS CDC Latency](https://github.com/user-attachments/assets/6241aaa0-d063-4498-9e6b-a9c920b60f0b)

![DMS CDC Latency 추가 관측](https://github.com/user-attachments/assets/cd5fd825-96ec-4c7e-aa69-2a71279c49ca)

- CDC 지연 약 4초에서 0초로 감소하는 구간 관측
- DMS Full Load 100% 및 Validation 상태 확인
- CDC 지연 지표와 별개로 데이터 정합성 검증 수행

### 4.6 V1 Nginx 요청률

![V1 Nginx Request Rate](https://github.com/user-attachments/assets/79c6dfa5-099f-4953-adff-e042456e1641)

- V1 Nginx 요청률 약 0.2 RPS 관측
- V1 트래픽 잔존 여부 확인에 활용
- Health Check 및 내부 요청 포함 가능성 고려

## 5. 핵심 개선 성과

### 5.1 쓰기 제한 시간 개선

| 회차 | Write Freeze/Gate 지속 시간 | 비고 |
|---|---|---|
| 1차 | **46분 35초 이상** | Nginx Write Freeze, 종료 미확인 |
| 2차 | **10분 30초** | ALB Write Gate |
| 3차 | **4분 50초~5분 49초** | 수동 ALB Write Gate |
| 4차 | **59초** | 자동 Cutover |
| 5차 | **129초** | Production 자동 Cutover |
| 6차 | **93초** | 최종 Production 자동 Cutover |

**개선 결과**

- 1차 대비 6차 쓰기 제한 시간: **최소 45분 2초 단축**
- 2차 대비 6차 Write Gate: **630초 → 93초**
- 2차 대비 6차 Write Gate 감소율: **약 85.2%**
- 5차 대비 6차 Write Gate: **36초 단축(약 27.9%)**

※ 1차는 Nginx Write Freeze, 2~6차는 ALB Write Gate이므로 동일한 구현 방식의 성능 비교는 아니다. 쓰기 제한이 유지된 시간의 개선 추이를 나타낸다.

### 5.2 Cutover 자동화 및 안정성 개선

| 개선 영역 | 초기 | 최종 |
|---|---|---|
| 트래픽 전환 | DNS 기반 | ALB 기반 |
| 실행 방식 | 수동 | GitHub Actions 자동화 |
| 사전 검증 | 수동 확인 | Preflight 20/20 PASS |
| 쓰기 제어 | Nginx Write Freeze | ALB Write Gate |
| 쓰기 제한 시간 | 46분 35초 이상 | 93초 |
| Cutover 실행 시간 | 수동, 미측정 | 157초 |
| 데이터 정합성 | 개별 검증 | DMS·PostgreSQL 검증 및 RPO 0 |
| 장애 복구 | 수동 중심 | V1 복원·Gate 해제 정책 |
| 관측성 | 로그 중심 | Grafana·CloudWatch·k6 |

## 6. 결론

총 6차례의 마이그레이션을 통해 DNS 기반 수동 전환에서 ALB 기반 자동 Cutover로 개선했다.

초기 리허설에서는 PostgreSQL 복원, ECS 기동, Smoke Test 및 DNS 전환 과정에서 V1 Write Freeze를 장시간 유지해야 했으며, 최종 완료 시점까지 **최소 46분 35초 이상** 지속됐다.

이후 PostgreSQL 사전 복원, ECS 사전 기동, 자동 Preflight 및 ALB Write Gate 제어를 도입하여 최종 Production에서 쓰기 제한 시간을 **93초**까지 단축했다.

최종 Production에서는 **Preflight 20/20 PASS, Cutover SUCCESS, RPO 0**을 달성했다.

또한 5차 대비 Cutover 실행 시간은 35초, Write Gate 지속 시간은 36초 단축했다.

이를 통해 마이그레이션의 **데이터 정합성, 전환 절차의 반복 가능성, 쓰기 제한 시간 및 장애 대응 체계**를 개선했다.
