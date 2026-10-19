
# NeedU V1 → V2 Production 마이그레이션 결과 보고서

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

NeedU V1에서 V2 Production 환경으로 데이터베이스와 서비스 트래픽을 이전하고, 실제 운영 전환 과정의 데이터 정합성 및 서비스 가용성을 검증한다.

주요 검증 목표는 다음과 같다.

1. MySQL DMS Full Load + CDC 기반 데이터 이전
2. PostgreSQL Dump/Restore 기반 데이터 이전
3. Production Preflight 및 Cutover 자동화 검증
4. ALB를 통한 V1 → V2 트래픽 전환
5. Cutover 전후 ECS 및 ALB Target Health 유지
6. k6 조회 부하를 통한 서비스 가용성 측정
7. DMS CDC 지연 및 ALB 오류 분석
8. 마이그레이션 과정의 문제점과 개선 사항 도출

### 1.2 Production 환경

| 항목 | 내용 |
| --- | --- |
| 수행 일자 | 2026-10-19 |
| 대상 | V1 → V2 Production |
| V1 | EC2 + Nginx + Docker Compose + MySQL + PostgreSQL |
| V2 | ALB + ECS(FE/BE/AI) + RDS MySQL/PostgreSQL |
| MySQL 이전 | AWS DMS Full Load + CDC |
| PostgreSQL 이전 | pg_dump / pg_restore |
| 쓰기 차단 | Production ALB Write Gate |
| 트래픽 전환 | ALB Listener Rule |
| 대상 도메인 | needu.gift |
| 자동화 | GitHub Actions |
| 부하 테스트 | k6, 목표 4 RPS / 10분 |
| 모니터링 | Grafana, CloudWatch |
| A 담당 | Cindy — DMS, MySQL, Production Runtime |
| B 담당 | Mond — PostgreSQL 이전, k6, Grafana 모니터링 |

### 1.3 최종 검증 결과

| 검증 항목 | 결과 | 판정 |
| --- | --- | --- |
| DMS Full Reload | 15:17 시작 보고 | 상세 확인 필요 |
| DMS CDC | 15:18 시작 보고 | 지연 감소 확인 |
| PostgreSQL Dump/Restore | 대상 4개 복원 | PASS |
| PostgreSQL 행 수 비교 | 총 28,259행 일치 | PASS |
| PostgreSQL PK 및 스키마 | 구조 일치 | PASS |
| PostgreSQL 전체 데이터 해시 | 모두 일치 | PASS |
| PostgreSQL Cutover 이후 정합성 | 28,259행 일치 | PASS |
| PostgreSQL RPO 0 | 쓰기 이력 증빙 필요 | 미확정 |
| Production Cutover | 완료 보고 | 상세 로그 확인 필요 |
| Production ALB RPS | 최대 약 6.1 RPS | 유입 확인 |
| Production ALB 5xx | 약 15:53경 1건 | 오류 관측 |
| Production ALB p95 | 최대 약 270ms | 일시적 상승 |
| ECS FE/BE/AI | 각각 Running 2 | 정상 |
| ALB FE/BE Healthy Host | 각각 2 | 정상 |
| k6 실행 | 2,399 Iterations | 실행 확인 |
| k6 HTTP 성공률/p95 | 데이터 없음 | 미검증 |
| DMS CDC 지연 | 약 4초 → 0초 | 감소 확인 |
| V1 0% / V2 100% | 최종 가중치 증빙 필요 | 미확정 |
| Write Freeze | ON/OFF 시각 미확보 | 미검증 |
| MySQL 최종 정합성 | 추가 증빙 필요 | 미확정 |

**종합 판정: PostgreSQL 데이터 정합성 PASS / ECS 및 ALB Health 정상 / Production ALB 요청 유입 확인 / k6 가용성 및 MySQL 최종 정합성 추가 검증 필요**

---

## 2. 마이그레이션 구성

### 2.1 V1 Production 환경

- 단일 EC2 기반 운영
- Nginx HTTP 라우팅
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
- ALB Write Gate
- GitHub Actions Preflight 및 Cutover

### 2.3 4차 Staging 리허설 대비 변경 사항

| 항목 | 4차 Staging | Production |
| --- | --- | --- |
| 대상 도메인 | staging.needu.gift | needu.gift |
| 대상 환경 | V2 Staging | V2 Production |
| MySQL 이전 | DMS Full Load + CDC | DMS Full Reload + CDC |
| PostgreSQL 이전 | Dump/Restore | Dump/Restore |
| k6 목표 | 10 RPS / 5분 | 4 RPS / 10분 |
| Cutover 중 k6 | 지속 측정 미수행 | 지속 실행 |
| k6 결과 수집 | Summary 확보 | 결과 수집 실패 |
| Write Freeze | 59초 | 측정 결과 미확보 |

---

## 3. Production 마이그레이션 타임라인

모든 시각은 2026-10-19 KST 기준이다.

| 시각 | 단계 | 결과 |
| --- | --- | --- |
| 사전 준비 | PostgreSQL | V2 RDS 스냅샷 생성 |
| 사전 준비 | PostgreSQL | 이전 대상 데이터 초기화 |
| 약 14:26 | PostgreSQL | V1 Dump 생성 |
| 사전 준비 | PostgreSQL | S3 업로드 및 Bastion 다운로드 |
| 사전 준비 | PostgreSQL | V2 RDS Restore |
| 사전 준비 | PostgreSQL | V1/V2 행 수 일치 확인 |
| 15:17 | DMS | Production Full Reload 시작 |
| 15:18 | DMS | CDC 시작 |
| 15:19:30 | ECS | Production ECS 시작 |
| 약 15:51 | k6 | 4 RPS / 10분 테스트 시작 |
| 약 15:52~15:53 | Cutover | Production Cutover 진행 구간 |
| 약 15:53 | ALB | 5xx 1건 관측 |
| 약 15:53~15:54 | DMS | CDC Latency 0초 관측 |
| 약 15:55 | ALB | Target p95 약 270ms |
| 약 15:57 | ALB | 최대 약 6.1 RPS |
| 약 16:01 | k6 | 2,399 Iterations 완료 |
| Cutover 이후 | 운영 확인 | 완료 보고 |
| Cutover 이후 | PostgreSQL | 전체 데이터 정합성 PASS |

> Grafana에서 판독한 시각은 근사값이다. 정확한 Cutover 시작·완료 및 Write Gate ON/OFF 시각은 Workflow 로그로 확인해야 한다.

---

## 4. MySQL 마이그레이션 검증

### 4.1 DMS Full Load 및 CDC

V1 EC2 MySQL에서 V2 Production RDS MySQL로 데이터를 이전하기 위해 AWS DMS를 사용했다.

| 항목 | 결과 |
| --- | --- |
| Source | V1 EC2 MySQL |
| Target | V2 Production RDS MySQL |
| 이전 방식 | Full Load + CDC |
| Full Reload 시작 | 15:17 |
| CDC 시작 | 15:18 |
| Full Load 최종 완료율 | 확인 필요 |
| Validation Failure | 확인 필요 |
| 최종 데이터 정합성 | 확인 필요 |

### 4.2 CDC 지연 변화

| 시각 | Source Latency | Target Latency |
| --- | --- | --- |
| 15:45경 | 약 4초 | 약 4초 |
| 15:49경 | 약 2초 | 약 2초 |
| 15:51경 | 약 1초 | 약 1초 |
| 15:53~15:54경 | 0초 | 0초 |

Source와 Target 지연이 모두 감소하여 0초에 도달했다.

![DMS CDC Source 및 Target Latency](https://github.com/user-attachments/assets/6241aaa0-d063-4498-9e6b-a9c920b60f0b)

![DMS CDC 지연 추가 확인](https://github.com/user-attachments/assets/cd5fd825-96ec-4c7e-aa69-2a71279c49ca)

이는 복제 지연이 감소했다는 근거지만, 최종 RPO 0을 단독으로 입증하지는 않는다.

### 4.3 검증 판정

- CDC 지연 감소: 확인
- 최종 Validation: 상세 증빙 필요
- MySQL 데이터 정합성: 추가 검증 필요
- RPO 0: 미확정

---

## 5. PostgreSQL 마이그레이션 검증

### 5.1 Dump 및 Restore

V1 EC2 PostgreSQL 데이터를 V2 Production RDS PostgreSQL로 이전했다.

V1과 V2 간 직접 연결이 어려워 S3 및 Bastion을 경유했다.

작업 순서는 다음과 같다.

1. V2 RDS 스냅샷 생성
2. V2 이전 대상 데이터 초기화 및 COMMIT
3. V1 PostgreSQL pg_dump 생성
4. V1 EC2에서 S3로 Dump 업로드
5. Bastion에서 Dump 다운로드
6. SHA-256 체크섬 비교
7. V2 RDS 대상 pg_restore
8. V1/V2 행 수 비교
9. PK 및 스키마 비교
10. 전체 데이터 해시 비교
11. 데이터 생성·수정 시각 비교

### 5.2 이전 환경

| 항목 | 내용 |
| --- | --- |
| Source | V1 EC2 PostgreSQL |
| Target | V2 Production RDS PostgreSQL |
| PostgreSQL 버전 | 18.6 |
| 이전 방식 | pg_dump / pg_restore |
| Dump 형식 | Custom |
| Dump 크기 | 약 85MB |
| 복원 옵션 | data-only, single-transaction, exit-on-error |
| 데이터 전달 | EC2 → S3 → Bastion → RDS |
| Restore | 정상 완료 |

### 5.3 데이터 행 수 비교

실제 테이블명은 공개하지 않고 검증 대상 수와 전체 결과만 기록한다.

| 검증 항목 | V1 | V2 | 결과 |
| --- | ---: | ---: | --- |
| 검증 대상 수 | 4개 | 4개 | PASS |
| 전체 행 수 | 28,259 | 28,259 | PASS |
| 대상별 행 수 | 일치 | 일치 | PASS |

### 5.4 PK 및 스키마 검증

| 검증 항목 | 결과 |
| --- | --- |
| 컬럼 구성 비교 | PASS |
| Primary Key 구조 비교 | PASS |
| 고유 PK 개수 검증 | PASS |
| 데이터 행 수와 고유 PK 개수 비교 | PASS |

실제 테이블명과 PK 컬럼명은 보고서에서 제외한다.

### 5.5 전체 데이터 해시 검증

단순 행 수 비교만으로는 데이터 값의 일치 여부를 확인할 수 없으므로 PK 기준 정렬 후 전체 데이터 해시를 계산했다.

| 검증 항목 | 결과 |
| --- | --- |
| 검증 대상 | 4개 |
| V1/V2 전체 데이터 해시 | 일치 |
| 임베딩 벡터 데이터 포함 비교 | 완료 |
| 최종 정합성 | PASS |

**전체 28,259행의 데이터 정합성이 일치했다.**

### 5.6 데이터 생성 및 수정 시각 검증

| 검증 항목 | 결과 |
| --- | --- |
| 마지막 생성 시각 | V1/V2 동일 |
| 마지막 수정 시각 | V1/V2 동일 |
| 문서 최초 생성 시각 | V1/V2 동일 |
| 문서 마지막 생성 시각 | V1/V2 동일 |
| 문서 생성 시각 NULL | 0건 |
| Dump 이후 생성 시각을 가진 문서 | 0건 |

기록된 마지막 생성·수정 시각은 2026-10-11 19:48:58 KST 이전이었다.

Dump 생성은 2026-10-19 약 14:26 KST에 진행됐다.

### 5.7 PostgreSQL RPO 0 검증

PostgreSQL은 CDC가 아닌 Dump/Restore 방식으로 이전했다.

따라서 Dump 이후 V1에서 발생한 변경은 자동으로 V2에 반영되지 않는다.

현재 확인된 결과는 다음과 같다.

1. 전체 4개 대상 행 수 일치
2. 전체 데이터 해시 일치
3. PK 및 스키마 일치
4. 마지막 생성·수정 시각 일치
5. Dump 이후 생성 시각을 가진 문서 0건

이는 최종 데이터 정합성이 일치한다는 강한 근거다.

그러나 타임스탬프를 변경하지 않은 UPDATE나 삭제 등의 이력을 완전히 확인할 수는 없다.

RPO 0 확정을 위해서는 Dump 이후 V1 PostgreSQL에 성공한 쓰기가 없었다는 로그 또는 감사 기록이 필요하다.

### 5.8 최종 검증 판정

| 항목 | 판정 |
| --- | --- |
| Dump/Restore | PASS |
| 행 수 비교 | PASS |
| PK 및 스키마 | PASS |
| 전체 데이터 해시 | PASS |
| 임베딩 데이터 정합성 | PASS |
| 생성·수정 시각 비교 | PASS |
| Cutover 이후 데이터 정합성 | PASS |
| RPO 0 | 미확정 |

**최종 판정: PostgreSQL 데이터 정합성 PASS / RPO 0 추가 증빙 필요**

---

## 6. Preflight 및 Cutover 자동화 검증

### 6.1 Preflight

Production Preflight는 다음 항목을 검증하기 위해 실행하도록 설계했다.

1. DMS Task 상태
2. MySQL 데이터 이전 상태
3. ECS Running Task
4. ALB Target Health
5. DNS 및 Listener Rule
6. Cutover 사전 조건

최종 PASS 출력은 별도 증빙이 필요하다.

### 6.2 Production Cutover

GitHub Actions 기반 Production Cutover를 진행했다.

| 항목 | 결과 |
| --- | --- |
| Cutover 실행 | 확인 |
| 완료 보고 | 확인 |
| Write Gate ON | 시각 미확보 |
| Write Gate OFF | 시각 미확보 |
| DMS 최종 중지 | 상세 로그 필요 |
| ALB 최종 가중치 | 상세 로그 필요 |
| Workflow Step별 성공 | 상세 로그 필요 |

### 6.3 Write Freeze

Write Freeze는 Write Gate ON부터 OFF까지의 시간으로 측정해야 한다.

이번 Production Cutover의 Gate ON/OFF 시각이 확보되지 않아 정확한 지속 시간을 계산할 수 없다.

**판정: Cutover 완료 보고 확인 / 단계별 실행 증빙 보완 필요**

---

## 7. k6 Cutover 중 조회 부하 테스트

### 7.1 테스트 구성

4차 Staging 리허설에서 충분히 확인하지 못했던 Cutover 중 조회 API 가용성을 측정하기 위해 k6를 실행했다.

| 항목 | 설정 |
| --- | --- |
| 도구 | Grafana k6 |
| 대상 | https://needu.gift |
| 목표 RPS | 4 |
| 실행 시간 | 10분 |
| 초기 VUs | 5 |
| 최대 VUs | 10 |
| 테스트 유형 | 조회 API |
| 시작 | 약 15:51 |
| 종료 | 약 16:01 |

### 7.2 실행 결과

| 지표 | 결과 |
| --- | --- |
| 완료 Iterations | 2,399 |
| 중단 Iterations | 0 |
| Dropped Iterations | Threshold 초과 |
| HTTP 성공률 | 데이터 없음 |
| HTTP 실패율 | 데이터 없음 |
| HTTP p95 | 데이터 없음 |
| HTTP p99 | 데이터 없음 |
| Grafana k6 RPS | No data |
| Grafana k6 Success Rate | No data |
| Grafana k6 Failure Rate | No data |
| Grafana k6 p95 | No data |

### 7.3 결과 분석

k6는 Cutover 전부터 시작하여 Cutover 이후까지 실행됐다.

기존 리허설과 달리 트래픽 전환 중에도 조회 요청을 지속적으로 발생시켰다는 점에서 테스트 범위가 개선됐다.

그러나 HTTP 성공률과 응답시간 데이터를 확보하지 못했다.

따라서 실제 조회 API의 연속 가용성은 정량적으로 검증하지 못했다.

또한 Dropped Iterations Threshold가 실패했으므로 목표 부하를 완전히 충족했다고 판정할 수 없다.

### 7.4 지표 수집 누락 원인

기존 공통 실행 스크립트는 JSONL 및 Prometheus Remote Write 출력을 활성화했다.

하지만 이번 Production Cutover에서는 `k6 run`을 직접 실행해 해당 출력 옵션이 적용되지 않았다.

또한 Summary 저장 디렉터리가 없어 결과 파일 생성에 실패했다.

그 결과 Grafana Production k6 패널에서 `No data`가 표시됐다.

**판정: k6 실행 확인 / HTTP 가용성 지표 수집 실패**

---

## 8. Production ALB 트래픽 및 오류 분석

### 8.1 HTTP Request Rate

| 시각 | 요청률 |
| --- | --- |
| 15:45~15:49 | 약 0 RPS |
| 15:51 | 약 1 RPS |
| 15:52 | 약 4 RPS |
| 15:55 | 약 5 RPS |
| 15:57 | 약 6.1 RPS |
| 16:01 | 약 3 RPS |
| 16:02~16:03 | 약 0 RPS |
| 16:05 이후 | 요청 재관측 |

![Production ALB HTTP RPS](https://github.com/user-attachments/assets/fec46d04-8528-45b7-8e94-31e4d2641fe8)

Production ALB의 요청률은 Cutover 전후 증가했다.

15:57경 최대 약 6.1 RPS를 기록했으며 이후에도 요청이 관측됐다.

이는 Production ALB가 HTTP 트래픽을 수신하고 있었음을 보여준다.

단, ALB 전체 RequestCount만으로 V1/V2 Target Group별 처리 비율을 확정할 수는 없다.

### 8.2 HTTP 5xx 오류

| 항목 | 결과 |
| --- | --- |
| ALB 5xx | 15:53경 1건 |
| Target 5xx | 그래프상 관측되지 않음 |
| 지속적인 5xx 증가 | 관측되지 않음 |

![Production ALB HTTP 5xx](https://github.com/user-attachments/assets/8a360b1b-2214-42db-b529-556314d3ce75)

15:53경 ALB 5xx가 1건 발생했다.

Cutover 진행 구간과 가까운 시점이지만, Access Log가 없어 정확한 원인을 확정할 수 없다.

이후 지속적인 5xx 증가 패턴은 관측되지 않았다.

### 8.3 Target Response Time p95

| 시각 | p95 |
| --- | --- |
| 15:45~15:54 | 대부분 약 10ms 이하 |
| 15:55 | 약 270ms |
| 15:56 | 약 110ms |
| 15:57~16:09 | 대체로 약 20~85ms |
| 16:10경 | 약 190ms |

![Production ALB Target Response Time p95](https://github.com/user-attachments/assets/e03e9327-1b6c-442a-9fb6-26fe05e38062)

15:55경 Target Response Time p95가 약 270ms까지 상승했다.

이후 감소했으며 대부분의 구간에서 약 100ms 이하 수준으로 관측됐다.

이는 일시적인 응답시간 증가 후 회복된 패턴이다.

단, ALB Target Response Time은 클라이언트 전체 응답시간과 다르므로 k6 HTTP p95를 대체할 수 없다.

### 8.4 검증 판정

- Production ALB 요청 유입: 확인
- ALB 5xx: 1건 관측
- 지속적인 5xx 증가: 관측되지 않음
- Target p95: 일시적 상승 후 감소

---

## 9. ECS 및 ALB Target Health 분석

### 9.1 ECS Running Task

| 서비스 | Desired | Running | 결과 |
| --- | ---: | ---: | --- |
| Frontend | 2 | 2 | 정상 |
| Backend | 2 | 2 | 정상 |
| AI | 2 | 2 | 정상 |

![Production ECS Running Task](https://github.com/user-attachments/assets/11e7d7f5-6071-46c7-a93d-3af4e3f212c4)

모든 서비스에서 Desired와 Running Task가 동일하게 유지됐다.

### 9.2 Pending Task

| 서비스 | Pending |
| --- | ---: |
| Frontend | 0 |
| Backend | 0 |
| AI | 0 |

![Production ECS Pending Task](https://github.com/user-attachments/assets/a88f041b-0cc1-425f-b9c1-8a84d7c48e1d)

관측 구간에서 Pending Task는 발생하지 않았다.

### 9.3 ALB Target Health

| 서비스 | Healthy | Unhealthy |
| --- | ---: | ---: |
| Frontend | 2 | 0 |
| Backend | 2 | 0 |

![Production ALB Target Health](https://github.com/user-attachments/assets/75d47540-0fef-4935-8ad6-136776d9915b)

Frontend와 Backend 모두 Healthy Host 2개를 유지했다.

Unhealthy Host는 관측되지 않았다.

단, AI 서비스는 해당 ALB Target Health 패널에 포함되지 않으므로 ECS Running Task만으로 AI 기능 전체의 정상 동작을 보장할 수 없다.

### 9.4 검증 판정

**ECS Running Task: PASS**

**ECS Pending Task: 정상**

**ALB FE/BE Target Health: PASS**

---

## 10. DMS CDC 및 데이터베이스 모니터링

### 10.1 Production DMS CDC

Production DMS CDC Source 및 Target Latency는 약 4초에서 0초까지 감소했다.

이는 Cutover 전후 복제 지연이 감소했다는 근거다.

다만 최종 정합성은 DMS Validation 및 실제 데이터 비교를 통해 검증해야 한다.

### 10.2 RDS CPU Utilization

제공된 RDS CPU 그래프는 V2 Staging 환경의 지표다.

| DB | 관측 범위 |
| --- | --- |
| Staging MySQL | 약 3.3~5.3% |
| Staging PostgreSQL | 약 3.6~5.2% |

해당 지표는 Staging 참고 자료로만 활용한다.

Production RDS의 CPU 사용률로 해석하지 않는다.

### 10.3 RDS Read/Write Latency

| 지표 | Staging 관측 결과 |
| --- | --- |
| MySQL Write Latency | 대부분 약 0~1.5ms |
| PostgreSQL Write Latency | 최대 약 10.5ms |
| MySQL Read Latency | 약 0~1ms |
| PostgreSQL Read Latency | 최대 약 6.5ms |

Staging 환경에서 일시적인 지연 증가가 있었지만 지속적인 상승은 관측되지 않았다.

### 10.4 Production DB 지표의 한계

Production RDS의 CPU, Freeable Memory, Read/Write Latency 및 Connections를 직접 확인할 수 있는 증빙은 확보되지 않았다.

따라서 Production RDS 리소스 안정성은 최종 판정하지 않는다.

---

## 11. V1 및 V2 트래픽 비교

### 11.1 V1 Nginx Request Rate

V1 Nginx Request Rate는 관측 구간에서 약 0.2 RPS 수준을 유지했다.

| 항목 | 결과 |
| --- | --- |
| V1 Nginx RPS | 약 0.2 |
| 일시적 증가 | 약 0.216 RPS |
| Cutover 이후 | 약 0.2 RPS 유지 |

V1 Nginx 요청률이 Cutover 이후에도 약 0.2 RPS로 표시됐다.

이는 V1에서 요청 또는 헬스체크가 계속 발생했을 가능성을 보여준다.

그러나 해당 패널이 실제 사용자 요청만 집계하는지 확인되지 않았다.

따라서 V1 RPS가 0이 아니라는 이유만으로 ALB 전환 실패를 판단할 수 없다.

### 11.2 V2 Production ALB Request Rate

V2 Production ALB는 Cutover 전후 최대 약 6.1 RPS를 기록했다.

이는 Production ALB로 요청이 유입됐음을 보여준다.

### 11.3 트래픽 전환 검증의 한계

V1 Nginx와 V2 ALB의 RPS는 서로 다른 계층에서 측정한 값이므로 단순 비교만으로 트래픽 전환 비율을 계산할 수 없다.

정확한 검증에는 다음 자료가 필요하다.

1. Production ALB Listener Rule 가중치
2. V1/V2 Target Group별 RequestCount
3. V1 Nginx Access Log
4. V2 ALB Access Log
5. Cutover 전후 요청 처리 대상

![V1 Nginx Request Rate](https://github.com/user-attachments/assets/79c6dfa5-099f-4953-adff-e042456e1641)

**판정: V2 ALB 요청 유입 확인 / V1 트래픽 완전 종료 여부 미검증**

---

## 12. 모니터링 및 관측성 검증

### 12.1 모니터링 목적

Production Cutover 전후의 서비스 상태를 분석하기 위해 Grafana 및 CloudWatch 지표를 확인했다.

주요 항목은 다음과 같다.

1. Production ALB Request Rate
2. Production ALB 5xx
3. Production ALB Target Response Time p95
4. ECS Desired/Running/Pending Task
5. ALB Healthy/Unhealthy Host
6. DMS CDC Source/Target Latency
7. V1 Nginx Request Rate
8. k6 HTTP 성공률 및 응답시간

### 12.2 관측 결과 요약

| 모니터링 항목 | 관측 결과 | 판정 |
| --- | --- | --- |
| Production ALB RPS | 최대 약 6.1 RPS | 유입 확인 |
| Production ALB 5xx | 1건 | 오류 관측 |
| Target 5xx | 관측되지 않음 | 양호 |
| Production ALB p95 | 최대 약 270ms | 일시적 상승 |
| ECS Running Task | FE/BE/AI 각각 2 | 정상 |
| ECS Pending Task | 0 | 정상 |
| ALB Healthy Host | FE/BE 각각 2 | 정상 |
| ALB Unhealthy Host | FE/BE 각각 0 | 정상 |
| DMS CDC Latency | 약 4초 → 0초 | 지연 감소 |
| V1 Nginx RPS | 약 0.2 | 요청 지속 관측 |
| k6 HTTP 성공률 | No data | 미검증 |
| k6 HTTP p95 | No data | 미검증 |
| Production RDS 리소스 | 직접 증빙 없음 | 미검증 |

### 12.3 모니터링 분석

Production ALB 및 ECS는 관측 구간에서 전반적으로 안정적인 상태를 유지했다.

ALB 5xx 1건과 일시적인 응답시간 상승이 있었지만 지속적인 오류 증가나 Target Health 악화는 나타나지 않았다.

DMS CDC 지연도 0초까지 감소했다.

반면 k6 HTTP 성공률 및 응답시간이 수집되지 않아 실제 사용자 관점의 가용성을 정량적으로 입증하지 못했다.

---

## 13. 발견된 문제 및 원인 분석

### 13.1 k6 결과 파일 생성 실패

#### 13.1.1 현상

k6 실행 종료 시 Summary 저장에 실패했다.

    Could not save some summary information:
    could not open 'results/summary.json':
    open results/summary.json: no such file or directory

#### 13.1.2 원인

Summary 출력 경로에 해당하는 디렉터리가 존재하지 않았다.

#### 13.1.3 영향

- 최신 Summary JSON 생성 실패
- HTTP 성공률 및 p95 결과 확보 실패
- Cutover 중 조회 API 가용성 검증 불가

#### 13.1.4 개선 방향

1. 실행 전 결과 디렉터리 생성
2. Summary 출력 경로를 절대 경로로 통일
3. 실행별 고유 결과 디렉터리 사용
4. 종료 후 결과 파일 생성 여부 검증

### 13.2 Grafana k6 지표 No data

#### 13.2.1 현상

Production k6 관련 Grafana 패널에서 다음 지표가 `No data`로 표시됐다.

- HTTP Success Rate
- HTTP Failure Rate
- HTTP p95 Latency
- Request Rate

#### 13.2.2 원인

기존 공통 실행 스크립트는 JSONL 및 Prometheus Remote Write 출력을 활성화했다.

하지만 이번 실행에서는 `k6 run`을 직접 실행해 출력 옵션이 적용되지 않았다.

#### 13.2.3 영향

Cutover 중 부하가 발생한 사실은 확인할 수 있지만, 실제 HTTP 성공률과 응답시간을 정량적으로 분석할 수 없다.

#### 13.2.4 개선 방향

1. k6 실행을 공통 스크립트로 통일
2. Prometheus Remote Write 필수 적용
3. 테스트 시작 직후 Grafana 수집 확인
4. Summary JSON과 JSONL 동시 저장
5. 종료 후 결과 파일 및 Grafana 지표 대조

### 13.3 k6 Dropped Iterations Threshold 실패

#### 13.3.1 현상

k6 실행 결과 다음 오류가 출력됐다.

    thresholds on metrics 'dropped_iterations' have been crossed

#### 13.3.2 분석

10분 동안 2,399 Iterations가 완료됐다.

4 Iterations/s를 600초 동안 유지했다면 약 2,400 Iterations가 실행돼야 한다.

그러나 Threshold 실패가 발생했으므로 완료 Iterations가 목표에 가깝다는 이유만으로 PASS 처리할 수 없다.

정확한 Dropped Iterations 수와 발생 시각은 확보되지 않았다.

#### 13.3.3 개선 방향

- Dropped Iterations 원시 지표 저장
- 목표 부하 대비 실제 처리량 비교
- VU 부족 및 응답 지연 여부 분석
- Threshold 실패 원인 확인

### 13.4 Cutover 중 ALB 5xx 발생

#### 13.4.1 현상

15:53경 Production ALB 5xx가 1건 발생했다.

#### 13.4.2 분석

오류 시각이 Cutover 진행 구간과 가까웠다.

그러나 ALB Access Log 및 Write Gate 이벤트 시각이 없어 원인을 확정할 수 없다.

#### 13.4.3 개선 방향

- ALB Access Log와 Cutover 시각 대조
- HTTP 상태 코드 및 요청 경로 확인
- 의도적 Write Gate 차단과 실제 장애 구분
- ALB 5xx와 Target 5xx 분리 분석

---

## 14. 한계 및 미검증 항목

### 14.1 RPO 0 미확정

PostgreSQL은 Cutover 이후 V1/V2 전체 28,259행의 데이터 해시 일치를 확인했다.

기록된 마지막 생성·수정 시각 역시 Dump 생성보다 약 8일 이전이었다.

그러나 Dump 이후 V1에 성공한 쓰기가 없었다는 로그 증빙은 확보되지 않았다.

MySQL 역시 DMS 최종 동기화 및 데이터 정합성 검증 결과가 확보되지 않았다.

따라서 전체 마이그레이션의 RPO 0은 확정할 수 없다.

### 14.2 Cutover 중 읽기 서비스 가용성

k6를 Cutover 전후로 지속 실행했지만 HTTP 성공률과 응답시간이 저장되지 않았다.

따라서 실제 읽기 서비스 중단 여부 및 지속 시간을 계산할 수 없다.

### 14.3 Write Freeze 지속 시간

Production Write Gate ON/OFF 시각이 확보되지 않아 정확한 Write Freeze를 계산할 수 없다.

### 14.4 최종 ALB 라우팅

Production ALB 요청 유입은 확인했지만 Listener Rule의 최종 V1/V2 가중치 증빙이 없다.

### 14.5 데이터베이스 최종 정합성

PostgreSQL 전체 데이터 정합성 검증은 완료했다.

그러나 MySQL 최종 DMS Validation 및 실제 데이터 비교 결과는 확보되지 않았다.

### 14.6 서비스 전체 기능 검증

ECS Running Task 및 ALB Target Health는 정상적으로 유지됐다.

그러나 로그인, 온보딩, AI 대화, 추천 조회 및 신규 데이터 쓰기 기능에 대한 전체 검증 결과는 별도 확인이 필요하다.

---

## 15. 향후 개선 사항

### 15.1 개선 항목

| 개선 항목 | 적용 방향 | 검증 기준 |
| --- | --- | --- |
| k6 실행 | 공통 실행 스크립트 사용 | JSONL/Summary 생성 |
| k6 모니터링 | Prometheus Remote Write 적용 | Grafana 실시간 수집 |
| k6 Threshold | Dropped Iterations 분석 | Threshold PASS |
| ALB 5xx | Access Log 분석 | 오류 원인 식별 |
| Write Freeze | Gate ON/OFF 자동 기록 | 지속 시간 측정 |
| Production RDS | 전용 지표 수집 | CPU/Memory/Latency 확인 |
| DMS | Validation 결과 저장 | 정합성 확인 |
| PostgreSQL | Dump 이후 성공 쓰기 이력 확인 | RPO 0 검증 |
| ALB 전환 | Listener Rule 결과 저장 | V1 0% / V2 100% |
| 기능 검증 | 로그인/조회/쓰기 Smoke Test | 주요 기능 정상 |
| 모니터링 | Production/Staging 대시보드 분리 | 환경별 지표 구분 |

### 15.2 관측성 개선

향후 Production Cutover에서는 다음 항목을 우선 개선한다.

1. k6 HTTP Success/Failure Rate 실시간 수집
2. k6 HTTP p95/p99 및 Dropped Iterations 저장
3. ALB 5xx 발생 시각과 Access Log 연계
4. Production RDS 전용 지표 구성
5. GitHub Actions 단계별 KST 타임스탬프 저장
6. V1/V2 트래픽 전환 전후 로그 비교
7. PostgreSQL Dump 이후 쓰기 발생 여부 검증 자동화

---

## 16. 최종 결론

2026년 10월 19일 NeedU V1 → V2 Production 마이그레이션에서는 MySQL DMS Full Reload 및 CDC를 시작하고, PostgreSQL Dump/Restore를 통해 데이터를 이전했다.

PostgreSQL은 V1 EC2와 V2 Production RDS 간 4개 대상, 총 28,259행에 대해 다음 검증을 완료했다.

- 대상별 행 수 일치
- PK 및 스키마 구조 일치
- PK 정렬 기반 전체 데이터 해시 일치
- 임베딩 벡터 데이터 포함 정합성 확인
- 데이터 생성·수정 시각 일치
- Dump 이후 생성 시각을 가진 문서 0건

이를 통해 PostgreSQL의 Cutover 이후 데이터 정합성은 PASS로 판정했다.

다만 Dump 이후 V1에 성공한 쓰기가 없었다는 증빙은 확보되지 않아 RPO 0은 추가 검증이 필요하다.

Production Cutover 전후 Grafana 분석에서는 Production ALB로 최대 약 6.1 RPS의 요청이 유입됐으며, ECS FE/BE/AI는 각각 Running Task 2개를 유지했다.

ALB Frontend와 Backend는 Healthy Host 2개, Unhealthy Host 0개를 유지했다.

DMS CDC Source/Target Latency는 약 4초에서 0초로 감소했다.

다만 15:53경 ALB 5xx 1건이 관측됐고, 15:55경 Target Response Time p95가 약 270ms까지 일시적으로 상승했다.

이후 지속적인 5xx 증가나 Target Health 악화는 관측되지 않았다.

k6는 10분 동안 2,399 Iterations를 완료했지만 Summary 파일 생성과 Prometheus 지표 전송에 실패했다.

따라서 Cutover 중 실제 HTTP 성공률, 실패율, p95 및 서비스 중단 시간을 정량적으로 검증하지 못했다.

또한 Production Write Freeze, 최종 ALB 라우팅 가중치, MySQL 최종 데이터 정합성 및 RPO 0은 추가 증빙이 필요하다.

**최종 판정: Production Cutover 완료 보고 / PostgreSQL 데이터 정합성 PASS / ECS 및 ALB Target Health 정상 / DMS CDC 지연 감소 / k6 가용성 및 MySQL 최종 정합성·RPO 0 미확정**

이번 Production 마이그레이션을 통해 실제 운영 환경에서의 전환 절차와 인프라 상태를 관측했으며, 향후에는 Cutover 단계별 실행 기록과 k6 지표 수집을 자동화해 데이터 정합성과 서비스 가용성을 정량적으로 검증할 필요가 있다.
