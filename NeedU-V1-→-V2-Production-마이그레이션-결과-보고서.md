
# NeedU V1 → V2 최종 Production 마이그레이션 결과 보고서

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
11. [V1 및 V2 트래픽 비교](#11-v1-및-v2-트래픽-비교)
12. [모니터링 및 관측성 검증](#12-모니터링-및-관측성-검증)
13. [발견된 문제 및 원인 분석](#13-발견된-문제-및-원인-분석)
14. [한계 및 미검증 항목](#14-한계-및-미검증-항목)
15. [향후 개선 사항](#15-향후-개선-사항)
16. [최종 결론](#16-최종-결론)

---

## 1. 개요

### 1.1 목적

NeedU V1에서 V2 Production 환경으로 데이터베이스와 서비스 트래픽을 이전하고, 실제 운영 전환 절차의 안정성을 검증한다.

이번 최종 마이그레이션에서는 2026년 10월 19일 수행한 5차 Production 마이그레이션과 최종 마이그레이션의 결과를 비교한다.

주요 검증 항목은 다음과 같다.

1. Production Preflight 검증 결과
2. MySQL DMS Full Load 및 CDC 상태
3. PostgreSQL 데이터 및 임베딩 구조 정합성
4. Production Cutover 자동화 성공 여부
5. Write Gate ON/OFF 및 Write Freeze 지속 시간
6. ALB 트래픽 전환과 ECS Health
7. Cutover 실패 시 자동 복구 정책
8. 이전 회차 대비 성능 및 운영 안정성 개선 여부

### 1.2 Production 환경

| 항목 | 내용 |
|---|---|
| 수행 일자 | 2026-10-19 |
| 대상 | V1 → V2 Production |
| V1 | EC2 + Nginx + Docker Compose + MySQL + PostgreSQL |
| V2 | ALB + ECS(FE/BE/AI) + RDS MySQL/PostgreSQL |
| MySQL 이전 | AWS DMS Full Load + CDC |
| PostgreSQL 이전 | pg_dump / pg_restore |
| 트래픽 전환 | ALB Listener Rule |
| 쓰기 차단 | Production ALB Write Gate |
| 자동화 | GitHub Actions |
| 도메인 | needu.gift |
| 부하 테스트 | k6 |
| 모니터링 | Grafana, CloudWatch |
| A 담당 | Cindy — DMS, MySQL, Production Runtime |
| B 담당 | Mond — PostgreSQL 이전, k6, Grafana 모니터링 |

### 1.3 5차 및 최종 마이그레이션 비교

| 항목 | 5차 Production | 최종 Production | 비교 |
|---|---|---|---|
| Preflight 결과 | PASS | PASS | 동일 |
| Preflight 검증 | 20 PASS / 0 FAIL | 20 PASS / 0 FAIL | 동일 |
| Preflight 소요 시간 | 1분 2초 | 1분 17초 | 15초 증가 |
| Cutover 결과 | SUCCESS | SUCCESS | 동일 |
| Cutover 소요 시간 | 3분 12초 | 2분 37초 | 35초 단축 |
| Write Freeze | 2분 9초 | 1분 33초 | 36초 단축 |
| DMS Full Load | 100% | 100% | 동일 |
| DMS Validation | Pending/Failed 없음 | Pending/Failed 없음 | 동일 |
| ECS | FE/BE/AI 각각 2개 이상 | FE/BE/AI 각각 2개 이상 | 동일 |
| RDS | MySQL/PostgreSQL Available | MySQL/PostgreSQL Available | 동일 |
| Data Reconciliation | PASS | PASS | 동일 |
| 자동 복구 | V1 복원 및 Gate 제거 | V1 Health 확인 후 Gate 해제, V2 사용자 상태 복원 시도 | 복구 절차 구체화 |
| DMS 자동 재시작 | 수행하지 않음 | 수행하지 않음 | 동일 |

### 1.4 핵심 결과

5차와 최종 마이그레이션 모두 Preflight에서 20개 검증 항목이 PASS했으며, Cutover Workflow 역시 성공했다.

최종 마이그레이션에서는 다음과 같은 시간 단축이 확인됐다.

- Cutover: 192초 → 157초, 35초 단축
- Write Freeze: 129초 → 93초, 36초 단축

Preflight 소요 시간은 62초에서 77초로 증가했지만, 검증 항목 수와 PASS 결과는 동일했다.

따라서 Preflight 시간이 증가한 원인은 추가 검증 때문이라고 단정할 수 없다.

**종합 판정: Preflight 20/20 PASS / Cutover SUCCESS / Write Freeze 93초 / 5차 대비 Cutover 35초 및 Write Freeze 36초 단축**

---

## 2. 마이그레이션 구성

### 2.1 V1 Production 환경

- 단일 EC2 기반 서비스 운영
- Nginx를 통한 HTTP 라우팅
- FE/BE/AI Docker Compose 실행
- MySQL 및 PostgreSQL EC2 직접 설치
- MySQL DMS CDC Source
- PostgreSQL Dump 기반 이전

### 2.2 V2 Production 환경

- Production ALB
- ECS Frontend / Backend / AI 분리
- RDS MySQL 및 PostgreSQL
- DMS Full Load + CDC
- PostgreSQL Dump/Restore
- Production ALB Write Gate
- GitHub Actions Preflight 및 Cutover

### 2.3 Workflow 구성

| Workflow | 목적 | 사용 구분 |
|---|---|---|
| Prod Migration Preflight | Cutover 사전 조건 검증 | 실제 실행 |
| Prod Migration Cutover | 데이터 정리 및 트래픽 전환 | 실제 실행 |
| Prod Write Gate | 비상시 수동 쓰기 차단/허용 | 비상 대응용 |

`Prod Write Gate`는 Write Gate가 정상적으로 해제되지 않는 등의 상황에서 운영자가 수동으로 쓰기 허용 상태를 복구할 수 있도록 만든 Workflow다.

실제 Production 마이그레이션에는 `Prod Migration Cutover`를 사용했다.

따라서 Write Freeze는 Cutover Summary에 기록된 Gate ON/OFF 타임스탬프로 계산한다.

---

## 3. Production 마이그레이션 타임라인

모든 시각은 2026-10-19 KST 기준이다.

### 3.1 5차 Production

| 시각 | 단계 | 결과 |
|---|---|---|
| 정확한 시각 미확보 | Preflight | PASS |
| 11:25:45 | Write Gate ON | 쓰기 차단 시작 |
| 11:27:54 | Write Gate OFF | 쓰기 차단 종료 |
| 정확한 시각 미확보 | Cutover | SUCCESS |

5차 Cutover Summary:

```text id="mbb5z2"
Result: success

Gate ON: 2026-10-19T02:25:45Z
Gate OFF: 2026-10-19T02:27:54Z
```

Write Freeze 계산:

```text id="amg8e3"
11:27:54 - 11:25:45 = 129초

Write Freeze = 2분 9초
```

### 3.2 최종 Production

| 시각 | 단계 | 결과 |
|---|---|---|
| 정확한 시각 미확보 | Preflight 시작 | 실행 |
| 15:52:28 | Preflight 완료 | PASS 20 / FAIL 0 |
| 15:53:49 | Write Gate ON | 쓰기 차단 시작 |
| 15:55:22 | Write Gate OFF | 쓰기 차단 종료 |
| 정확한 시각 미확보 | Cutover 완료 | SUCCESS |

최종 Cutover Summary:

```text id="ey4i3m"
Result: success

Gate ON: 2026-10-19T06:53:49Z
Gate OFF: 2026-10-19T06:55:22Z
```

Write Freeze 계산:

```text id="a7owpi"
15:55:22 - 15:53:49 = 93초

Write Freeze = 1분 33초
```

### 3.3 단계별 시간 비교

| 항목 | 5차 | 최종 | 변화 |
|---|---:|---:|---:|
| Preflight | 62초 | 77초 | +15초 |
| Cutover | 192초 | 157초 | -35초 |
| Write Freeze | 129초 | 93초 | -36초 |
| Cutover 중 Gate 외 시간 | 63초 | 64초 | +1초 |

최종 Cutover의 전체 소요 시간은 5차 대비 약 18.2% 감소했다.

Write Freeze는 약 27.9% 감소했다.

Gate 외 시간은 거의 동일하므로 전체 Cutover 시간 단축은 대부분 Write Gate 활성화 구간의 감소와 함께 나타났다.

다만 정확히 어떤 내부 단계가 단축됐는지는 Workflow Step별 실행 로그를 확인해야 한다.

---

## 4. MySQL 마이그레이션 검증

### 4.1 DMS Full Load 및 CDC

5차와 최종 마이그레이션 모두 Preflight에서 DMS 검증이 PASS했다.

| 항목 | 5차 | 최종 |
|---|---|---|
| DMS Running | PASS | PASS |
| Full Load 100% | PASS | PASS |
| Pending Validation 없음 | PASS | PASS |
| Failed Validation 없음 | PASS | PASS |
| CDC Lag | 추가 검토 필요 | 추가 검토 필요 |

DMS 검증은 Full Load 완료율과 Validation 상태를 확인하는 방식으로 수행됐다.

CDC Lag는 두 회차 모두 별도 검토가 필요한 항목으로 명시됐다.

### 4.2 MySQL 데이터 검증 비교

실제 데이터베이스 테이블명은 노출하지 않고 검증 대상의 의미만 기록한다.

| 검증 대상 | 5차 | 최종 | 변화 |
|---|---:|---:|---:|
| 전체 테이블 수 | 22 | 22 | 0 |
| 친구 관계 데이터 | 438 | 438 | 0 |
| 인증 세션 데이터 | 150 | 155 | +5 |
| 취향 분석 데이터 | 0 | 0 | 0 |
| 상품 데이터 | 7,969 | 7,969 | 0 |
| AI 대화방 데이터 | 229 | 230 | +1 |
| 사용자 데이터 | 73 | 73 | 0 |
| 오류 보고 데이터 | 2 | 2 | 0 |

모든 항목은 각 회차의 Preflight에서 PASS했다.

5차 인증 세션 데이터는 실제 검증값 150행이며, DMS의 비누적 통계 기준 예상값은 149행으로 기록됐다.

따라서 5차 인증 세션 데이터의 PASS 판정은 단순히 DMS 통계와 실제 행 수가 완전히 동일하다는 의미가 아니다.

최종 회차에서는 인증 세션 데이터가 5행, AI 대화방 데이터가 1행 증가했다.

이는 두 회차 사이 데이터 수가 달라졌다는 의미이며, 해당 변화 자체를 데이터 유실이나 중복으로 판단할 근거는 없다.

### 4.3 Data Reconciliation

5차와 최종 회차 모두 다음 결과가 기록됐다.

```text id="frcp5n"
Data reconciliation: PASS

All target database checks passed.
```

이는 정의된 대상 데이터베이스 검증이 모두 통과했다는 의미다.

그러나 MySQL의 모든 행과 컬럼에 대해 V1/V2 전체 데이터 해시 비교를 수행했다는 의미는 아니다.

### 4.4 검증 판정

**5차 MySQL Preflight: PASS**

**최종 MySQL Preflight: PASS**

**DMS Full Load 및 Validation: PASS**

**데이터 행 수 변화: 인증 세션 +5, AI 대화방 +1**

**최종 RPO 0: 별도 증빙 필요**

---

## 5. PostgreSQL 마이그레이션 검증

### 5.1 이전 방식

PostgreSQL은 MySQL과 달리 `pg_dump` / `pg_restore` 방식으로 이전했다.

작업 순서는 다음과 같다.

1. V2 RDS 스냅샷 생성
2. 이전 대상 데이터 초기화
3. V1 PostgreSQL Dump 생성
4. S3 업로드
5. Bastion 다운로드
6. SHA-256 체크섬 비교
7. V2 RDS Restore
8. V1/V2 행 수 비교
9. PK 및 스키마 비교
10. 전체 데이터 해시 비교

### 5.2 PostgreSQL 데이터 검증 비교

실제 테이블명은 공개하지 않는다.

| 검증 대상 | 5차 | 최종 | 결과 |
|---|---:|---:|---|
| 임베딩 모델 메타데이터 | 1 | 1 | 동일 |
| 상품 문서 데이터 | 20,289 | 20,289 | 동일 |
| 상품 Catalog 데이터 | 7,969 | 7,969 | 동일 |
| Catalog 동기화 기록 | 0 | 0 | 동일 |
| 전체 행 수 | 28,259 | 28,259 | 동일 |
| 임베딩 타입 | vector(1024) | vector(1024) | 동일 |
| HNSW Cosine Index | 1 | 1 | 동일 |

5차와 최종 회차 모두 PostgreSQL 대상 데이터 검증에서 PASS했다.

### 5.3 전체 데이터 정합성

기존 Production 이전 과정에서는 다음 검증을 수행했다.

- V1/V2 행 수 비교
- PK 및 스키마 비교
- 전체 데이터 해시 비교
- 임베딩 벡터 데이터 비교
- 데이터 생성·수정 시각 비교

해당 검증에서 전체 28,259행의 데이터 정합성이 일치했다.

최종 Preflight에서도 같은 총 행 수와 임베딩 구조가 확인됐다.

단, 최종 Preflight 자체가 전체 데이터 해시 비교를 다시 수행했다고 볼 근거는 없다.

### 5.4 RPO 0 검증

PostgreSQL은 CDC가 아닌 Dump/Restore 방식으로 이전했으므로 Dump 이후 성공한 쓰기 요청이 있었는지 확인해야 한다.

전체 데이터 해시가 일치하더라도 Dump 이후 발생한 모든 쓰기 이력을 완전히 입증하지는 못한다.

따라서 최종 RPO 0은 별도 로그 증빙이 필요하다.

### 5.5 검증 판정

**5차 PostgreSQL Preflight: PASS**

**최종 PostgreSQL Preflight: PASS**

**Catalog 데이터 행 수: 동일**

**임베딩 구조: 동일**

**전체 데이터 정합성: 기존 검증 PASS**

**최종 RPO 0: 추가 검증 필요**

---

## 6. Preflight 및 Cutover 자동화 검증

### 6.1 Production Preflight 비교

| 항목 | 5차 | 최종 |
|---|---|---|
| Result | PASS | PASS |
| PASS | 20 | 20 |
| FAIL | 0 | 0 |
| 소요 시간 | 1분 2초 | 1분 17초 |
| 완료 시각 | 미확보 | 15:52:28 KST |
| 실행 방식 | Read-only | Read-only |

두 회차 모두 Preflight 검증 항목 20개가 모두 PASS했다.

### 6.2 Preflight 검증 상세

| 검증 항목 | 5차 | 최종 |
|---|---|---|
| DNS Phase 및 Route53 | PASS | PASS |
| ALB V1=100%, V2=0% | PASS | PASS |
| V1 Target Healthy | PASS | PASS |
| Write Gate Disabled | PASS | PASS |
| ECS FE/BE/AI Running >=2 | PASS | PASS |
| ALB Target Healthy | PASS | PASS |
| RDS MySQL Available | PASS | PASS |
| RDS PostgreSQL Available | PASS | PASS |
| DMS Running | PASS | PASS |
| DMS Full Load 100% | PASS | PASS |
| DMS Validation | PASS | PASS |
| MySQL 데이터 검증 | PASS | PASS |
| PostgreSQL 데이터 검증 | PASS | PASS |
| 임베딩 타입 및 인덱스 | PASS | PASS |
| Data Reconciliation | PASS | PASS |

Preflight에서 RDS Available 여부는 메타데이터 기반으로 확인했다.

데이터 정합성은 별도의 대상 DB 검증 항목에서 확인했다.

### 6.3 Production Cutover 비교

5차 Cutover:

[5차 Production Cutover Summary](https://github.com/100-hours-a-week/KTB4-4th-CLOUD/actions/runs/39189742542#summary-117859974853)

최종 Cutover:

[최종 Production Cutover Summary](https://github.com/100-hours-a-week/KTB4-4th-CLOUD/actions/runs/39212282137#summary-117928668672)

| 항목 | 5차 | 최종 |
|---|---|---|
| Result | SUCCESS | SUCCESS |
| 소요 시간 | 192초 | 157초 |
| Gate ON | 11:25:45 KST | 15:53:49 KST |
| Gate OFF | 11:27:54 KST | 15:55:22 KST |
| Write Freeze | 129초 | 93초 |

### 6.4 Write Freeze 비교

5차:

```text id="xjz5dm"
Gate ON  = 11:25:45
Gate OFF = 11:27:54

Write Freeze = 129초
```

최종:

```text id="xgz19f"
Gate ON  = 15:53:49
Gate OFF = 15:55:22

Write Freeze = 93초
```

비교:

```text id="eh9tt2"
129초 - 93초 = 36초 단축

감소율 = 36 / 129 × 100
       ≈ 27.9%
```

### 6.5 5차 자동 복구 정책

5차 Cutover에는 다음 정책이 적용됐다.

```text id="ijuj4r"
Failure before Gate release automatically restores ALB V1 and removes the Gate.

DMS is never restarted automatically after it has been stopped.
```

Gate 해제 전 실패가 발생하면 ALB를 V1으로 복원하고 Gate를 제거하도록 설계됐다.

DMS는 중지 이후 자동으로 재시작하지 않는다.

### 6.6 최종 자동 복구 정책

최종 Cutover에서는 실패 또는 취소가 Gate OFF 확인 전에 발생하면 다음 절차를 수행하도록 설계됐다.

1. ALB를 V1으로 복원
2. V1 Healthy Target 최소 1개 확인
3. Write Gate 해제
4. V2 사용자 상태 플래그 복원 시도

또한 다음 제한 사항이 명시됐다.

- V2 데이터 정리 결과는 자동 복원되지 않음
- 재시도 전 V2 데이터 재적재 또는 초기화 필요
- Runner 손실 시 수동 복구 필요
- AWS Control Plane 장애 시 수동 복구 필요
- DMS 중지 이후 자동 재시작하지 않음

### 6.7 복구 정책 비교

| 항목 | 5차 | 최종 |
|---|---|---|
| 실패 시 V1 복원 | 명시 | 명시 |
| Gate 제거/해제 | 명시 | 명시 |
| Workflow 취소 대응 | 별도 명시 없음 | 명시 |
| V1 Healthy Target 확인 | 별도 명시 없음 | 최소 1개 확인 |
| V2 사용자 상태 복원 | 별도 명시 없음 | 복원 시도 |
| V2 데이터 정리 복원 | 별도 명시 없음 | 자동 복원하지 않음 |
| Runner 장애 대응 | 별도 명시 없음 | 수동 복구 |
| DMS 자동 재시작 | 없음 | 없음 |

최종 회차에서는 실패 시 복구 조건과 자동 복구의 한계가 더 구체적으로 명시됐다.

단, 문서에 정책이 명시됐다는 사실과 실제 장애 상황에서 복구가 성공했다는 사실은 구분해야 한다.

### 6.8 최종 검증 판정

**Preflight: 5차 및 최종 모두 20/20 PASS**

**Cutover: 5차 및 최종 모두 SUCCESS**

**Cutover 시간: 35초 단축**

**Write Freeze: 36초 단축**

**자동 복구 정책: 최종 회차에서 조건 및 한계 구체화**

**실제 장애 시 복구 성공 여부: 추가 검증 필요**

---

## 7. k6 Cutover 중 조회 부하 테스트

### 7.1 테스트 목적

Production Cutover 과정에서 조회 API의 연속 가용성을 확인하기 위해 k6를 사용했다.

### 7.2 기존 Production 테스트 구성

| 항목 | 설정 |
|---|---|
| 도구 | Grafana k6 |
| 대상 | https://needu.gift |
| 목표 RPS | 4 |
| 실행 시간 | 10분 |
| 초기 VUs | 5 |
| 최대 VUs | 10 |
| 테스트 유형 | 조회 API |

### 7.3 기존 Production 테스트 결과

| 지표 | 결과 |
|---|---|
| 완료 Iterations | 2,399 |
| 중단 Iterations | 0 |
| Dropped Iterations | Threshold 초과 |
| HTTP 성공률 | 데이터 없음 |
| HTTP 실패율 | 데이터 없음 |
| HTTP p95 | 데이터 없음 |
| Grafana k6 지표 | No data |

기존 실행에서는 k6 Summary 저장 경로가 존재하지 않았고 Prometheus Remote Write 출력 옵션이 적용되지 않았다.

그 결과 실제 HTTP 성공률 및 응답시간을 확보하지 못했다.

### 7.4 최종 회차 결과

현재 제공된 최종 Cutover Summary에는 k6 결과가 포함되지 않았다.

따라서 기존 Production 테스트 결과를 최종 회차의 성능 결과로 사용하지 않는다.

### 7.5 검증 판정

**기존 k6 실행: 확인**

**최종 회차 HTTP 성공률: 미확정**

**최종 회차 HTTP p95: 미확정**

**Cutover 중 읽기 서비스 가용성: 추가 검증 필요**

---

## 8. Production ALB 트래픽 및 오류 분석

### 8.1 기존 Production ALB Request Rate

기존 Production Grafana 관측 결과는 다음과 같다.

| 시각 | 요청률 |
|---|---|
| 15:45~15:49 | 약 0 RPS |
| 15:51 | 약 1 RPS |
| 15:52 | 약 4 RPS |
| 15:55 | 약 5 RPS |
| 15:57 | 약 6.1 RPS |
| 16:01 | 약 3 RPS |

![Production ALB HTTP RPS](https://github.com/user-attachments/assets/fec46d04-8528-45b7-8e94-31e4d2641fe8)

이는 Production ALB에 요청이 유입됐음을 보여준다.

다만 기존 보고서의 관측 자료이므로 최종 Cutover의 정확한 요청 처리 결과를 입증하는 자료로 사용하지 않는다.

### 8.2 기존 Production ALB 5xx

기존 관측 자료에서는 15:53경 ALB 5xx가 1건 발생했다.

![Production ALB HTTP 5xx](https://github.com/user-attachments/assets/8a360b1b-2214-42db-b529-556314d3ce75)

최종 Write Gate ON 시각은 15:53:49 KST다.

그러나 Grafana의 15:53경 표시는 근사값이므로 해당 오류가 Write Gate 활성화와 직접 관련됐다고 확정할 수 없다.

### 8.3 기존 Target Response Time p95

기존 관측 자료에서는 15:55경 약 270ms까지 상승했다.

![Production ALB Target Response Time p95](https://github.com/user-attachments/assets/e03e9327-1b6c-442a-9fb6-26fe05e38062)

ALB Target Response Time은 사용자 전체 응답시간과 다르다.

### 8.4 검증 판정

**Production ALB 요청 유입: 기존 관측 자료에서 확인**

**최종 Cutover ALB 오류율: 추가 확인 필요**

**최종 Cutover HTTP p95: 추가 확인 필요**

---

## 9. ECS 및 ALB Target Health 분석

### 9.1 ECS Running Task

5차와 최종 Preflight 모두 ECS 검증이 PASS했다.

| 서비스 | 5차 | 최종 |
|---|---|---|
| Frontend | PASS | PASS |
| Backend | PASS | PASS |
| AI | PASS | PASS |

두 회차 모두 FE/BE/AI Running Task가 각각 2개 이상인지 확인했다.

![Production ECS Running Task](https://github.com/user-attachments/assets/11e7d7f5-6071-46c7-a93d-3af4e3f212c4)

### 9.2 ALB Target Health

5차와 최종 Preflight 모두 ALB Target Health 검증이 PASS했다.

기존 Grafana 자료에서는 다음 상태가 관측됐다.

| 서비스 | Healthy | Unhealthy |
|---|---:|---:|
| Frontend | 2 | 0 |
| Backend | 2 | 0 |

![Production ALB Target Health](https://github.com/user-attachments/assets/75d47540-0fef-4935-8ad6-136776d9915b)

### 9.3 검증 판정

**5차 ECS 및 ALB Health: PASS**

**최종 ECS 및 ALB Health: PASS**

**Cutover 이후 장시간 안정성: 추가 관측 필요**

---

## 10. DMS CDC 및 데이터베이스 모니터링

### 10.1 DMS CDC 지연

기존 Production 모니터링에서는 CDC Source/Target Latency가 약 4초에서 0초까지 감소했다.

![DMS CDC Source 및 Target Latency](https://github.com/user-attachments/assets/6241aaa0-d063-4498-9e6b-a9c920b60f0b)

![DMS CDC 지연 추가 확인](https://github.com/user-attachments/assets/cd5fd825-96ec-4c7e-aa69-2a71279c49ca)

### 10.2 Preflight DMS 검증 비교

| 항목 | 5차 | 최종 |
|---|---|---|
| DMS Running | PASS | PASS |
| Full Load 100% | PASS | PASS |
| Pending Validation 없음 | PASS | PASS |
| Failed Validation 없음 | PASS | PASS |
| CDC Lag | 별도 검토 | 별도 검토 |

### 10.3 데이터베이스 상태

5차와 최종 Preflight 모두 MySQL 및 PostgreSQL RDS Available 상태를 확인했다.

이는 RDS 인스턴스 상태 검증이며 SQL 기반 데이터 정합성 검사와 구분된다.

### 10.4 검증 판정

**DMS Full Load: PASS**

**DMS Validation: PASS**

**RDS Available: PASS**

**최종 CDC Lag 및 RPO 0: 추가 확인 필요**

---

## 11. V1 및 V2 트래픽 비교

### 11.1 Cutover 이전 ALB 설정

5차와 최종 Preflight 모두 다음 상태를 확인했다.

```text id="oevx0n"
ALB Priority 5/20

V1 = 100%
V2 = 0%

V1 Healthy
Write Gate Disabled
```

이는 Cutover 이전 V1으로 트래픽이 전달되도록 설정됐음을 보여준다.

### 11.2 V1 Nginx Request Rate

기존 Grafana 자료에서는 V1 Nginx Request Rate가 약 0.2 RPS로 관측됐다.

![V1 Nginx Request Rate](https://github.com/user-attachments/assets/79c6dfa5-099f-4953-adff-e042456e1641)

해당 요청률에 Health Check나 내부 요청이 포함됐는지 확인되지 않았다.

따라서 V1 Nginx RPS가 0이 아니라는 이유만으로 ALB 전환 실패를 판단할 수 없다.

### 11.3 최종 ALB 라우팅

최종 Production Cutover Workflow는 SUCCESS로 완료됐다.

그러나 제공된 Summary에는 Cutover 이후 Listener Rule의 최종 V1/V2 가중치가 직접 표시되지 않았다.

따라서 최종 라우팅 검증에는 실제 Listener Rule 설정 확인이 필요하다.

### 11.4 검증 판정

**Cutover 이전 V1=100%, V2=0%: PASS**

**Cutover Workflow: SUCCESS**

**Cutover 이후 V1=0%, V2=100%: 별도 증빙 필요**

---

## 12. 모니터링 및 관측성 검증

### 12.1 주요 모니터링 항목

1. Production ALB Request Rate
2. Production ALB 4xx/5xx
3. Production ALB Target Response Time p95
4. ECS Running/Pending Task
5. ALB Healthy/Unhealthy Host
6. DMS CDC Source/Target Latency
7. V1 Nginx Request Rate
8. k6 HTTP 성공률 및 응답시간
9. GitHub Actions Preflight/Cutover 결과
10. Write Gate ON/OFF 타임스탬프

### 12.2 최종 회차 자동화 검증

| 항목 | 결과 |
|---|---|
| Preflight | PASS |
| Preflight PASS/FAIL | 20 / 0 |
| Preflight 완료 | 15:52:28 KST |
| Cutover | SUCCESS |
| Gate ON | 15:53:49 KST |
| Gate OFF | 15:55:22 KST |
| Write Freeze | 93초 |
| Cutover 소요 시간 | 157초 |

### 12.3 5차 대비 개선 사항

5차와 최종 회차 모두 Preflight 검증 20개가 PASS했다.

최종 회차에서는 Cutover Summary를 통해 다음 항목을 추가로 확인할 수 있었다.

- 일반 사용자 온보딩 상태 초기화
- 테스트 사용자 상태 유지
- V2 취향 프로필 및 추천 데이터 정리
- AI 메시지 내용 삭제 및 진행 중 대화방 만료
- 상품 카테고리 정규화
- 실패 시 V1 Healthy Target 확인
- V2 사용자 상태 플래그 복원 시도
- 데이터 정리 결과의 자동 복원 제한

따라서 최종 회차에서는 단순한 Cutover 성공 여부뿐 아니라 데이터 변경 및 실패 복구 정책의 범위를 더 구체적으로 파악할 수 있었다.

---

## 13. 발견된 문제 및 원인 분석

### 13.1 Write Freeze 지속 시간

#### 13.1.1 현상

5차 Write Freeze는 129초였고 최종 회차에서는 93초였다.

#### 13.1.2 분석

36초가 단축됐으며 약 27.9% 감소했다.

Cutover 전체 실행 시간도 35초 감소했다.

이는 전체 Cutover 시간 단축이 대부분 Write Gate 활성화 구간 감소와 함께 나타났음을 보여준다.

#### 13.1.3 추가 검증

정확한 단축 원인을 확인하려면 다음 단계의 소요 시간을 비교해야 한다.

1. Write Gate ON
2. 활성 트랜잭션 종료 대기
3. DMS CDC 최종 동기화
4. DMS 중지
5. V2 데이터 정리
6. ALB Listener Rule 전환
7. Target Health 확인
8. Write Gate OFF

### 13.2 MySQL 데이터 행 수 변화

#### 13.2.1 현상

5차와 최종 회차의 MySQL 검증값에서 일부 행 수가 달라졌다.

- 인증 세션 데이터: 150 → 155
- AI 대화방 데이터: 229 → 230

#### 13.2.2 분석

두 회차 모두 검증 결과가 PASS했다.

따라서 행 수 차이만으로 데이터 유실이나 중복이 발생했다고 판단할 수 없다.

특히 5차 인증 세션 데이터는 DMS 비누적 통계의 예상값과 실제 검증값이 다르다는 설명이 포함돼 있었다.

#### 13.2.3 개선 방향

- DMS 통계와 실제 데이터 행 수 구분
- 검증 시점별 데이터 기준값 저장
- 변경 데이터에 대한 PK 비교
- Cutover 직전 최종 정합성 확인

### 13.3 V2 데이터 정리의 복구 제한

#### 13.3.1 현상

최종 Cutover에서는 V2 취향 프로필, 추천 데이터 및 AI 메시지 내용을 삭제한다.

진행 중인 AI 대화방도 만료 처리한다.

#### 13.3.2 위험

Cutover 실패 후 V1으로 라우팅을 복원하더라도 삭제된 V2 데이터는 자동 복원되지 않는다.

#### 13.3.3 개선 방향

- 데이터 정리 전 백업 및 기준 상태 확보
- 정리 대상 및 실행 결과 기록
- 재시도 전 V2 데이터 재적재 절차 마련
- 데이터 정리 단계의 실패 시나리오 검증

### 13.4 V1 자동 복구 검증

#### 13.4.1 현상

최종 Cutover Summary에서는 V1 Service Recovery Step이 확인되지 않았다고 명시됐다.

#### 13.4.2 분석

Cutover 성공 여부와 실패 시 자동 복구 경로의 검증 여부는 다르다.

#### 13.4.3 개선 방향

- Gate ON 이후 실패 주입
- ALB V1 복원 확인
- V1 Healthy Target 확인
- Write Gate OFF 확인
- V2 사용자 상태 복원 결과 확인
- Runner 손실 시 수동 복구 테스트

---

## 14. 한계 및 미검증 항목

### 14.1 최종 RPO 0

5차와 최종 회차 모두 Data Reconciliation PASS를 기록했다.

그러나 Preflight의 검증 범위는 DMS 테이블 통계 및 PostgreSQL Catalog 기준값을 중심으로 한다.

따라서 Cutover 직전 성공한 모든 쓰기가 V2에 반영됐다는 사실까지 확정할 수는 없다.

### 14.2 Cutover 중 조회 서비스 가용성

최종 회차의 k6 HTTP 성공률과 응답시간 자료가 제공되지 않았다.

따라서 Cutover 중 읽기 서비스 중단 여부를 정량적으로 확정할 수 없다.

### 14.3 최종 ALB 라우팅

Preflight에서 V1=100%, V2=0%를 확인했다.

그러나 Cutover 이후 최종 Listener Rule 가중치의 직접 증빙은 추가로 필요하다.

### 14.4 V1 자동 복구

최종 Cutover Summary에 V1 Service Recovery Step 미확정이 명시됐다.

따라서 실제 장애 상황에서 자동 복구가 정상 동작했는지 별도 검증해야 한다.

### 14.5 수동 Write Gate

수동 Write Gate Workflow는 비상 대응용으로 마련됐다.

하지만 실제 수동 Write Gate 실행 및 복구 테스트 결과는 제공되지 않았다.

### 14.6 DMS 자동 재시작

5차와 최종 회차 모두 DMS 중지 이후 자동 재시작하지 않는다.

따라서 DMS 중지 이후 Cutover 실패 시 수동 복구 절차가 필요하다.

---

## 15. 향후 개선 사항

### 15.1 개선 항목

| 개선 항목 | 적용 방향 | 검증 기준 |
|---|---|---|
| Preflight | 검증 결과 및 기준값 자동 저장 | PASS/FAIL 추적 |
| Cutover | 단계별 실행 시간 기록 | 병목 식별 |
| Write Freeze | Gate ON/OFF 자동 기록 | 지속 시간 측정 |
| MySQL | DMS 통계와 실제 데이터 비교 | 데이터 정합성 검증 |
| PostgreSQL | Dump 이후 쓰기 이력 확인 | RPO 0 검증 |
| ALB | 최종 Listener Rule 가중치 저장 | V1 0% / V2 100% |
| ECS | Cutover 이후 Health 검증 | Healthy 유지 |
| k6 | Summary 및 Prometheus Remote Write | HTTP 성공률/p95 확보 |
| V2 데이터 정리 | 실행 결과 및 백업 확보 | 재시도 가능 |
| V1 복구 | 장애 주입 테스트 | 자동 복구 검증 |
| 수동 Write Gate | 비상 쓰기 허용 테스트 | 쓰기 정상 재개 |
| DMS 복구 | 수동 재시작 Runbook | 복제 재개 확인 |

### 15.2 Write Freeze 추가 단축

5차와 최종 회차 비교 결과 Write Freeze가 36초 단축됐다.

향후에는 Gate ON 이후 각 단계의 시간을 분리 측정해 병목을 파악한다.

특히 DMS 최종 동기화 대기, V2 데이터 정리, ALB 전환 및 Health Check에 소요되는 시간을 확인한다.

단, Write Freeze 단축을 위해 데이터 정합성 및 안전성 검증을 생략하지 않는다.

### 15.3 복구 안정성 개선

최종 Cutover에서는 실패 시 V1 복원 및 Gate 해제 절차가 구체화됐다.

그러나 V2 데이터 정리와 DMS 중지 이후 복구는 자동으로 완결되지 않는다.

따라서 다음 실패 시나리오를 검증해야 한다.

1. Gate ON 직후 실패
2. DMS 중지 전 실패
3. DMS 중지 이후 실패
4. V2 데이터 정리 이후 실패
5. ALB 전환 중 실패
6. Gate OFF 이전 Workflow 취소
7. GitHub Actions Runner 손실
8. AWS Control Plane 장애

---

## 16. 최종 결론

2026년 10월 19일 수행한 NeedU V1 → V2 Production 마이그레이션에서는 5차와 최종 회차 모두 Preflight 및 Cutover 자동화가 성공했다.

5차와 최종 회차의 Preflight는 각각 20개 검증 항목에서 PASS 20건, FAIL 0건을 기록했다.

DNS, ALB, ECS, RDS, DMS 및 대상 데이터베이스 검증이 모두 PASS했다.

MySQL은 전체 22개 테이블과 주요 데이터 행 수를 검증했으며, DMS Full Load 100% 및 Validation Pending/Failed 없음이 확인됐다.

PostgreSQL은 총 28,259행의 Catalog 데이터와 임베딩 타입 및 인덱스 구성을 검증했다.

두 회차 모두 데이터 검증 결과가 PASS했으며, PostgreSQL Catalog 데이터 행 수와 구조는 동일했다.

MySQL에서는 인증 세션 데이터가 150행에서 155행으로, AI 대화방 데이터가 229행에서 230행으로 증가했다.

이는 두 검증 시점 사이의 데이터 변화이며, 두 회차 모두 해당 검증은 PASS했다.

Cutover 소요 시간은 5차 3분 12초에서 최종 2분 37초로 35초 단축됐다.

Write Freeze 역시 5차 2분 9초에서 최종 1분 33초로 36초 단축됐다.

이는 각각 약 18.2%, 27.9% 감소한 결과다.

최종 Cutover에서는 실패 또는 취소가 Gate OFF 전에 발생하면 ALB를 V1으로 복원하고 V1 Healthy Target을 확인한 뒤 Gate를 해제하는 복구 정책이 적용됐다.

또한 V2 사용자 상태 복원을 시도하도록 설계됐다.

다만 V2 데이터 정리 결과는 자동 복원되지 않으며, DMS도 중지 이후 자동으로 재시작하지 않는다.

따라서 Cutover 실패 후 재시도하려면 V2 데이터 재적재 및 DMS 복구 절차가 필요하다.

또한 V1 Service Recovery Step은 미확정으로 보고됐으므로 실제 장애 상황에서의 자동 복구 성공 여부는 별도 검증해야 한다.

**최종 판정: 5차 및 최종 Preflight 20/20 PASS / Cutover SUCCESS / 최종 Cutover 157초 / Write Freeze 93초 / 5차 대비 Cutover 35초 단축 및 Write Freeze 36초 단축 / 대상 데이터베이스 사전 검증 PASS / 최종 RPO 0 및 HTTP 가용성 추가 증빙 필요**

이번 최종 Production 마이그레이션에서는 이전 회차와 동일한 사전 검증 항목을 통과하면서 Cutover와 Write Freeze 시간을 단축했다.

또한 데이터 정리 및 실패 복구 정책의 적용 범위와 한계를 명확하게 확인했다.

이를 통해 실제 Production 환경에서 V1에서 V2로 전환하는 자동화 절차의 성공과 운영 전환 시간의 개선을 확인했다.
