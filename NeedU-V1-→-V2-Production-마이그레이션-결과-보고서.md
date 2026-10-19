<html><head></head><body><h1><span>NeedU V1 → V2 Production 마이그레이션 결과 보고서</span></h1><p><strong><span>수행 일자:</span></strong><span> 2026-10-19</span><br><strong><span>대상:</span></strong><span> V1 Production → V2 Production</span><br><strong><span>모니터링 분석 구간:</span></strong><span> 15:45~16:10 KST</span><br><strong><span>주요 도구:</span></strong><span> AWS DMS, PostgreSQL pg_dump/pg_restore, GitHub Actions, Grafana, CloudWatch, k6</span></p><div><hr></div><h2><span>목차</span></h2><ol start="1"><li><p><a href="https://chatgpt.com/c/6ad35eb7-bc34-83e8-a294-942ce16400d6#1-%EA%B0%9C%EC%9A%94"><span>개요</span></a></p></li><li><p><a href="https://chatgpt.com/c/6ad35eb7-bc34-83e8-a294-942ce16400d6#2-%EB%A7%88%EC%9D%B4%EA%B7%B8%EB%A0%88%EC%9D%B4%EC%85%98-%EA%B5%AC%EC%84%B1"><span>마이그레이션 구성</span></a></p></li><li><p><a href="https://chatgpt.com/c/6ad35eb7-bc34-83e8-a294-942ce16400d6#3-production-%EB%A7%88%EC%9D%B4%EA%B7%B8%EB%A0%88%EC%9D%B4%EC%85%98-%ED%83%80%EC%9E%84%EB%9D%BC%EC%9D%B8"><span>Production 마이그레이션 타임라인</span></a></p></li><li><p><a href="https://chatgpt.com/c/6ad35eb7-bc34-83e8-a294-942ce16400d6#4-mysql-%EB%A7%88%EC%9D%B4%EA%B7%B8%EB%A0%88%EC%9D%B4%EC%85%98-%EA%B2%80%EC%A6%9D"><span>MySQL 마이그레이션 검증</span></a></p></li><li><p><a href="https://chatgpt.com/c/6ad35eb7-bc34-83e8-a294-942ce16400d6#5-postgresql-%EB%A7%88%EC%9D%B4%EA%B7%B8%EB%A0%88%EC%9D%B4%EC%85%98-%EA%B2%80%EC%A6%9D"><span>PostgreSQL 마이그레이션 검증</span></a></p></li><li><p><a href="https://chatgpt.com/c/6ad35eb7-bc34-83e8-a294-942ce16400d6#6-preflight-%EB%B0%8F-cutover-%EC%9E%90%EB%8F%99%ED%99%94-%EA%B2%80%EC%A6%9D"><span>Preflight 및 Cutover 자동화 검증</span></a></p></li><li><p><a href="https://chatgpt.com/c/6ad35eb7-bc34-83e8-a294-942ce16400d6#7-k6-cutover-%EC%A4%91-%EC%A1%B0%ED%9A%8C-%EB%B6%80%ED%95%98-%ED%85%8C%EC%8A%A4%ED%8A%B8"><span>k6 Cutover 중 조회 부하 테스트</span></a></p></li><li><p><a href="https://chatgpt.com/c/6ad35eb7-bc34-83e8-a294-942ce16400d6#8-production-alb-%ED%8A%B8%EB%9E%98%ED%94%BD-%EB%B0%8F-%EC%98%A4%EB%A5%98-%EB%B6%84%EC%84%9D"><span>Production ALB 트래픽 및 오류 분석</span></a></p></li><li><p><a href="https://chatgpt.com/c/6ad35eb7-bc34-83e8-a294-942ce16400d6#9-ecs-%EB%B0%8F-alb-target-health-%EB%B6%84%EC%84%9D"><span>ECS 및 ALB Target Health 분석</span></a></p></li><li><p><a href="https://chatgpt.com/c/6ad35eb7-bc34-83e8-a294-942ce16400d6#10-dms-cdc-%EB%B0%8F-%EB%8D%B0%EC%9D%B4%ED%84%B0%EB%B2%A0%EC%9D%B4%EC%8A%A4-%EB%AA%A8%EB%8B%88%ED%84%B0%EB%A7%81"><span>DMS CDC 및 데이터베이스 모니터링</span></a></p></li><li><p><a href="https://chatgpt.com/c/6ad35eb7-bc34-83e8-a294-942ce16400d6#11-v1-%EB%B0%8F-v2-%ED%8A%B8%EB%9E%98%ED%94%BD-%EB%B9%84%EA%B5%90"><span>V1 및 V2 트래픽 비교</span></a></p></li><li><p><a href="https://chatgpt.com/c/6ad35eb7-bc34-83e8-a294-942ce16400d6#12-%EB%AA%A8%EB%8B%88%ED%84%B0%EB%A7%81-%EB%B0%8F-%EA%B4%80%EC%B8%A1%EC%84%B1-%EA%B2%80%EC%A6%9D"><span>모니터링 및 관측성 검증</span></a></p></li><li><p><a href="https://chatgpt.com/c/6ad35eb7-bc34-83e8-a294-942ce16400d6#13-%EB%B0%9C%EA%B2%AC%EB%90%9C-%EB%AC%B8%EC%A0%9C-%EB%B0%8F-%EC%9B%90%EC%9D%B8-%EB%B6%84%EC%84%9D"><span>발견된 문제 및 원인 분석</span></a></p></li><li><p><a href="https://chatgpt.com/c/6ad35eb7-bc34-83e8-a294-942ce16400d6#14-%ED%95%9C%EA%B3%84-%EB%B0%8F-%EB%AF%B8%EA%B2%80%EC%A6%9D-%ED%95%AD%EB%AA%A9"><span>한계 및 미검증 항목</span></a></p></li><li><p><a href="https://chatgpt.com/c/6ad35eb7-bc34-83e8-a294-942ce16400d6#15-%ED%96%A5%ED%9B%84-%EA%B0%9C%EC%84%A0-%EC%82%AC%ED%95%AD"><span>향후 개선 사항</span></a></p></li><li><p><a href="https://chatgpt.com/c/6ad35eb7-bc34-83e8-a294-942ce16400d6#16-%EC%B5%9C%EC%A2%85-%EA%B2%B0%EB%A1%A0"><span>최종 결론</span></a></p></li></ol><div><hr></div><h2><span>1. 개요</span></h2><h3><span>1.1 목적</span></h3><p><span>4차 Staging 리허설에서 검증한 GitHub Actions 기반 자동화 절차를 실제 Production 환경에 적용하여 V1에서 V2로 데이터베이스 및 서비스 트래픽을 전환한다.</span></p><p><span>이번 마이그레이션에서는 다음 항목을 중점적으로 검증한다.</span></p><ol start="1"><li><p><span>MySQL DMS Full Load + CDC 기반 데이터 이전</span></p></li><li><p><span>PostgreSQL Dump/Restore 기반 Catalog 데이터 이전</span></p></li><li><p><span>Production Preflight 및 Cutover Workflow 실행</span></p></li><li><p><span>ALB를 통한 V1 → V2 서비스 트래픽 전환</span></p></li><li><p><span>Cutover 전후 ECS 및 ALB Target 가용성 유지</span></p></li><li><p><span>Cutover 중 k6 조회 부하를 통한 서비스 가용성 측정</span></p></li><li><p><span>DMS CDC 지연 및 ALB 오류 발생 여부 확인</span></p></li><li><p><span>실제 운영 전환 과정에서 발생한 문제와 관측성 한계 분석</span></p></li></ol><h3><span>1.2 Production 환경</span></h3>
항목 | 내용
-- | --
수행 일자 | 2026-10-19
대상 | V1 → V2 Production
V1 | EC2 + Nginx + Docker Compose + MySQL + PostgreSQL
V2 | ALB + ECS(FE/BE/AI) + RDS MySQL/PostgreSQL
MySQL 이전 | AWS DMS Full Load + CDC
PostgreSQL 이전 | pg_dump / pg_restore
쓰기 차단 | Production ALB Write Gate
트래픽 전환 | Production ALB Listener Rule
대상 도메인 | needu.gift
자동화 | GitHub Actions Production Migration Preflight / Cutover
부하 테스트 | k6, 목표 4 RPS / 10분
모니터링 | Grafana, CloudWatch
A 담당 | Cindy — DMS, MySQL 및 Production Runtime
B 담당 | Mond — PostgreSQL 이전, k6, Grafana 모니터링

<div><hr></div><h2><span>13. 발견된 문제 및 원인 분석</span></h2><h3><span>13.1 Production Preflight 1차 실패</span></h3><h4><span>13.1.1 현상</span></h4><p><span>Production Preflight 실행 결과 19개 항목이 PASS했지만 2개 항목이 FAIL했다.</span></p><h4><span>13.1.2 원인</span></h4><p><span>JWT_SECRET 관련 문제가 보고됐다.</span></p><p><span>다만 제공된 증빙만으로 두 FAIL 항목의 정확한 원인과 최종 수정 결과를 모두 확인할 수는 없다.</span></p><h4><span>13.1.3 개선 방향</span></h4><ul><li><p><span>Preflight 실패 항목과 수정 이력 기록</span></p></li><li><p><span>수정 후 재실행 결과 확보</span></p></li><li><p><span>최종 PASS 여부를 Cutover 승인 조건과 연결</span></p></li><li><p><span>GitHub Actions Job Summary 보존</span></p></li></ul><h3><span>13.2 Cutover 중 ALB 5xx 발생</span></h3><h4><span>13.2.1 현상</span></h4><p><span>15:53경 Production ALB에서 5xx 1건이 관측됐다.</span></p><h4><span>13.2.2 영향</span></h4><p><span>지속적인 오류 증가나 Target Health 악화는 관측되지 않았다.</span></p><p><span>그러나 해당 오류가 실제 사용자 요청에 영향을 주었는지는 확인되지 않았다.</span></p><h4><span>13.2.3 원인 분석</span></h4><p><span>현재 확보한 Grafana 지표만으로 오류의 직접적인 원인을 확정할 수 없다.</span></p><p><span>ALB Access Log 및 Cutover Workflow 로그를 비교해야 한다.</span></p><h4><span>13.2.4 개선 방향</span></h4><ul><li><p><span>ALB 5xx 발생 시각과 Cutover Step 비교</span></p></li><li><p><span>ALB Access Log의 요청 경로 및 상태 코드 확인</span></p></li><li><p><span>Write Gate 차단 응답과 실제 서비스 오류 구분</span></p></li><li><p><span>오류 발생 시 요청 단위 분석이 가능하도록 로그 보존</span></p></li></ul><h3><span>13.3 k6 지표 수집 누락</span></h3><h4><span>13.3.1 현상</span></h4><p><span>k6 테스트는 실행됐지만 Grafana에서 Success Rate, Failure Rate, p95 및 RPS가 모두 </span><code><span>No data</span></code><span>로 표시됐다.</span></p><h4><span>13.3.2 원인</span></h4><p><code><span>run-prod.sh</span></code><span> 대신 </span><code><span>k6 run</span></code><span>을 직접 실행하여 Prometheus Remote Write와 원시 지표 출력 설정이 누락됐다.</span></p><p><span>Summary 출력 경로도 존재하지 않아 결과 파일 생성에 실패했다.</span></p><h4><span>13.3.3 영향</span></h4><ul><li><p><span>Cutover 중 HTTP 성공률 확인 불가</span></p></li><li><p><span>HTTP 실패율 확인 불가</span></p></li><li><p><span>p95/p99 측정 불가</span></p></li><li><p><span>요청별 오류 발생 시각 확인 불가</span></p></li><li><p><span>Cutover 중 읽기 서비스 가용성 정량 검증 불가</span></p></li></ul><h4><span>13.3.4 개선 방향</span></h4><ul><li><p><span>k6 실행 스크립트 단일화</span></p></li><li><p><span>Prometheus Remote Write 설정 자동 적용</span></p></li><li><p><span>Summary 저장 경로 사전 생성</span></p></li><li><p><span>실행 전 데이터 수집 상태 확인</span></p></li><li><p><span>테스트 종료 후 Summary 및 원시 지표 보존</span></p></li></ul><h3><span>13.4 Staging/Production 지표 혼재</span></h3><h4><span>13.4.1 현상</span></h4><p><span>Grafana 대시보드에 V2 Staging과 Production 지표가 함께 표시됐다.</span></p><h4><span>13.4.2 영향</span></h4><p><span>Staging RDS CPU, Memory 및 Read/Write Latency를 Production 결과로 잘못 해석할 가능성이 있다.</span></p><h4><span>13.4.3 개선 방향</span></h4><ul><li><p><span>Production 전용 대시보드 분리</span></p></li><li><p><span>환경별 변수 및 패널 제목 표준화</span></p></li><li><p><span>CloudWatch Dimension의 Clu</span></p></li></ul></body></html># NeedU V1 → V2 Production 마이그레이션 결과 보고서

**수행 일자:** 2026-10-19  
**대상:** V1 Production → V2 Production  
**모니터링 분석 구간:** 15:45~16:10 KST  
**주요 도구:** AWS DMS, PostgreSQL pg_dump/pg_restore, GitHub Actions, Grafana, CloudWatch, k6

---

## 목차

1. [[개요](https://chatgpt.com/c/6ad35eb7-bc34-83e8-a294-942ce16400d6#1-%EA%B0%9C%EC%9A%94)](#1-개요)
2. [[마이그레이션 구성](https://chatgpt.com/c/6ad35eb7-bc34-83e8-a294-942ce16400d6#2-%EB%A7%88%EC%9D%B4%EA%B7%B8%EB%A0%88%EC%9D%B4%EC%85%98-%EA%B5%AC%EC%84%B1)](#2-마이그레이션-구성)
3. [[Production 마이그레이션 타임라인](https://chatgpt.com/c/6ad35eb7-bc34-83e8-a294-942ce16400d6#3-production-%EB%A7%88%EC%9D%B4%EA%B7%B8%EB%A0%88%EC%9D%B4%EC%85%98-%ED%83%80%EC%9E%84%EB%9D%BC%EC%9D%B8)](#3-production-마이그레이션-타임라인)
4. [[MySQL 마이그레이션 검증](https://chatgpt.com/c/6ad35eb7-bc34-83e8-a294-942ce16400d6#4-mysql-%EB%A7%88%EC%9D%B4%EA%B7%B8%EB%A0%88%EC%9D%B4%EC%85%98-%EA%B2%80%EC%A6%9D)](#4-mysql-마이그레이션-검증)
5. [[PostgreSQL 마이그레이션 검증](https://chatgpt.com/c/6ad35eb7-bc34-83e8-a294-942ce16400d6#5-postgresql-%EB%A7%88%EC%9D%B4%EA%B7%B8%EB%A0%88%EC%9D%B4%EC%85%98-%EA%B2%80%EC%A6%9D)](#5-postgresql-마이그레이션-검증)
6. [[Preflight 및 Cutover 자동화 검증](https://chatgpt.com/c/6ad35eb7-bc34-83e8-a294-942ce16400d6#6-preflight-%EB%B0%8F-cutover-%EC%9E%90%EB%8F%99%ED%99%94-%EA%B2%80%EC%A6%9D)](#6-preflight-및-cutover-자동화-검증)
7. [[k6 Cutover 중 조회 부하 테스트](https://chatgpt.com/c/6ad35eb7-bc34-83e8-a294-942ce16400d6#7-k6-cutover-%EC%A4%91-%EC%A1%B0%ED%9A%8C-%EB%B6%80%ED%95%98-%ED%85%8C%EC%8A%A4%ED%8A%B8)](#7-k6-cutover-중-조회-부하-테스트)
8. [[Production ALB 트래픽 및 오류 분석](https://chatgpt.com/c/6ad35eb7-bc34-83e8-a294-942ce16400d6#8-production-alb-%ED%8A%B8%EB%9E%98%ED%94%BD-%EB%B0%8F-%EC%98%A4%EB%A5%98-%EB%B6%84%EC%84%9D)](#8-production-alb-트래픽-및-오류-분석)
9. [[ECS 및 ALB Target Health 분석](https://chatgpt.com/c/6ad35eb7-bc34-83e8-a294-942ce16400d6#9-ecs-%EB%B0%8F-alb-target-health-%EB%B6%84%EC%84%9D)](#9-ecs-및-alb-target-health-분석)
10. [[DMS CDC 및 데이터베이스 모니터링](https://chatgpt.com/c/6ad35eb7-bc34-83e8-a294-942ce16400d6#10-dms-cdc-%EB%B0%8F-%EB%8D%B0%EC%9D%B4%ED%84%B0%EB%B2%A0%EC%9D%B4%EC%8A%A4-%EB%AA%A8%EB%8B%88%ED%84%B0%EB%A7%81)](#10-dms-cdc-및-데이터베이스-모니터링)
11. [[V1 및 V2 트래픽 비교](https://chatgpt.com/c/6ad35eb7-bc34-83e8-a294-942ce16400d6#11-v1-%EB%B0%8F-v2-%ED%8A%B8%EB%9E%98%ED%94%BD-%EB%B9%84%EA%B5%90)](#11-v1-및-v2-트래픽-비교)
12. [[모니터링 및 관측성 검증](https://chatgpt.com/c/6ad35eb7-bc34-83e8-a294-942ce16400d6#12-%EB%AA%A8%EB%8B%88%ED%84%B0%EB%A7%81-%EB%B0%8F-%EA%B4%80%EC%B8%A1%EC%84%B1-%EA%B2%80%EC%A6%9D)](#12-모니터링-및-관측성-검증)
13. [[발견된 문제 및 원인 분석](https://chatgpt.com/c/6ad35eb7-bc34-83e8-a294-942ce16400d6#13-%EB%B0%9C%EA%B2%AC%EB%90%9C-%EB%AC%B8%EC%A0%9C-%EB%B0%8F-%EC%9B%90%EC%9D%B8-%EB%B6%84%EC%84%9D)](#13-발견된-문제-및-원인-분석)
14. [[한계 및 미검증 항목](https://chatgpt.com/c/6ad35eb7-bc34-83e8-a294-942ce16400d6#14-%ED%95%9C%EA%B3%84-%EB%B0%8F-%EB%AF%B8%EA%B2%80%EC%A6%9D-%ED%95%AD%EB%AA%A9)](#14-한계-및-미검증-항목)
15. [[향후 개선 사항](https://chatgpt.com/c/6ad35eb7-bc34-83e8-a294-942ce16400d6#15-%ED%96%A5%ED%9B%84-%EA%B0%9C%EC%84%A0-%EC%82%AC%ED%95%AD)](#15-향후-개선-사항)
16. [[최종 결론](https://chatgpt.com/c/6ad35eb7-bc34-83e8-a294-942ce16400d6#16-%EC%B5%9C%EC%A2%85-%EA%B2%B0%EB%A1%A0)](#16-최종-결론)

---

## 1. 개요

### 1.1 목적

4차 Staging 리허설에서 검증한 GitHub Actions 기반 자동화 절차를 실제 Production 환경에 적용하여 V1에서 V2로 데이터베이스 및 서비스 트래픽을 전환한다.

이번 마이그레이션에서는 다음 항목을 중점적으로 검증한다.

1. MySQL DMS Full Load + CDC 기반 데이터 이전
2. PostgreSQL Dump/Restore 기반 Catalog 데이터 이전
3. Production Preflight 및 Cutover Workflow 실행
4. ALB를 통한 V1 → V2 서비스 트래픽 전환
5. Cutover 전후 ECS 및 ALB Target 가용성 유지
6. Cutover 중 k6 조회 부하를 통한 서비스 가용성 측정
7. DMS CDC 지연 및 ALB 오류 발생 여부 확인
8. 실제 운영 전환 과정에서 발생한 문제와 관측성 한계 분석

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
| 트래픽 전환 | Production ALB Listener Rule |
| 대상 도메인 | needu.gift |
| 자동화 | GitHub Actions Production Migration Preflight / Cutover |
| 부하 테스트 | k6, 목표 4 RPS / 10분 |
| 모니터링 | Grafana, CloudWatch |
| A 담당 | Cindy — DMS, MySQL 및 Production Runtime |
| B 담당 | Mond — PostgreSQL 이전, k6, Grafana 모니터링 |

### 1.3 최종 검증 결과

| 검증 항목 | 결과 | 판정 |
| --- | --- | --- |
| DMS Full Reload | 15:17 시작 보고 | 완료 상세 확인 필요 |
| DMS CDC | 15:18 시작 보고 | 지연 감소 확인 |
| PostgreSQL Dump/Restore | 4개 테이블 복원 완료 | PASS |
| PostgreSQL 행 수 비교 | V1/V2 동일, 총 28,259행 | PASS |
| Production Preflight | 1차 19 PASS / 2 FAIL | 최종 결과 확인 필요 |
| Production Cutover | 실행 및 완료 보고 | 단계별 결과 확인 필요 |
| Production ALB 트래픽 | 최대 약 6.1 RPS | 유입 확인 |
| Production ALB 5xx | 약 15:53경 1건 | 오류 관측 |
| Production ALB Target p95 | 최대 약 270ms | 일시적 상승 후 회복 |
| ECS FE/BE/AI | 각각 Running 2 | 정상 |
| ECS Pending Task | 0 | 정상 |
| ALB FE/BE Healthy Host | 각각 2 | 정상 |
| ALB FE/BE Unhealthy Host | 각각 0 | 정상 |
| k6 실행 | 2,399회 완료 | 실행 확인 |
| k6 HTTP 성공률/p95 | 데이터 없음 | 미검증 |
| DMS CDC 지연 | 약 4초 → 0초 | 부분 확인 |
| V1 0% / V2 100% | Listener Rule 결과 미확보 | 확인 필요 |
| Write Freeze | Gate ON/OFF 시각 미확보 | 미검증 |
| 최종 데이터 정합성 | PostgreSQL 행 수 외 상세 결과 미확보 | 확인 필요 |

**종합 판정: Production Cutover 완료 보고 및 인프라 안정성 확인 / ALB 5xx 1건 관측 / k6 및 최종 데이터 정합성 검증 일부 미완료**

---

## 2. 마이그레이션 구성

### 2.1 V1 Production

- 단일 EC2 기반 서비스 운영
- Nginx를 통한 HTTP 요청 라우팅
- Frontend, Backend, AI Server를 Docker Compose로 실행
- MySQL 및 PostgreSQL을 EC2에 직접 설치
- MySQL을 DMS CDC Source로 사용
- PostgreSQL Catalog 데이터를 Dump 방식으로 이전

### 2.2 V2 Production

- Production ALB 기반 트래픽 수신
- ECS Frontend / Backend / AI Server 분리
- RDS MySQL 및 PostgreSQL 사용
- DMS Full Load + CDC 기반 MySQL 데이터 이전
- PostgreSQL Dump/Restore 기반 데이터 이전
- Production ALB Write Gate 적용
- GitHub Actions 기반 Preflight 및 Cutover 자동화

### 2.3 4차 Staging 리허설 대비 변경 사항

| 항목 | 4차 Staging | Production |
| --- | --- | --- |
| 대상 도메인 | staging.needu.gift | needu.gift |
| 대상 인프라 | V2 Staging | V2 Production |
| MySQL 이전 | DMS Full Load + CDC | DMS Full Reload + CDC |
| PostgreSQL 이전 | Dump/Restore | Dump/Restore |
| Preflight | PASS | 1차 FAIL, 최종 결과 확인 필요 |
| k6 부하 | 10 RPS / 5분 | 4 RPS / 10분 |
| Cutover 중 k6 | 지속 측정 미수행 | 지속 실행 |
| k6 지표 수집 | Summary 확보 | 원시 지표 수집 누락 |
| Cutover | GitHub Actions | GitHub Actions |
| Write Freeze | 59초 | 측정 결과 미확보 |

---

## 3. Production 마이그레이션 타임라인

모든 시각은 KST 기준이다.

| 시각 | 단계 | 작업 및 결과 |
| --- | --- | --- |
| 사전 준비 | PostgreSQL | V2 RDS 스냅샷 생성 및 확인 |
| 사전 준비 | PostgreSQL | V2 대상 4개 테이블 TRUNCATE |
| 사전 준비 | PostgreSQL | V1 데이터 Dump 생성 |
| 사전 준비 | PostgreSQL | S3 및 Bastion을 통한 Dump 전달 |
| 사전 준비 | PostgreSQL | V2 RDS Restore 완료 |
| 사전 준비 | PostgreSQL | V1/V2 테이블별 행 수 일치 확인 |
| 15:17 | DMS | Production Full Reload 시작 |
| 15:18 | DMS | CDC 시작 |
| 15:19:30 | ECS | Production ECS 시작 |
| 15:23:40 | Preflight | 1차 19 PASS / 2 FAIL |
| 15:51경 | k6 | 4 RPS / 10분 조회 테스트 시작 |
| 15:52:30경 | Cutover | Production Cutover 실행 시작 |
| 15:53경 | ALB | ALB 5xx 1건 관측 |
| 15:53~15:54 | DMS | CDC Source/Target Latency 0초 관측 |
| 15:55경 | ALB | Target Response Time p95 약 270ms |
| 15:57경 | ALB | Production 요청률 최대 약 6.1 RPS |
| 16:01경 | k6 | 2,399회 완료 |
| Cutover 이후 | 운영 확인 | Cutover 완료 보고 |

> Grafana 시각은 그래프에서 판독한 근사값이다. Cutover Workflow의 정확한 완료 시각, Write Gate ON/OFF 시각 및 내부 단계별 소요 시간은 별도 Job Summary가 필요하다.

---

## 4. MySQL 마이그레이션 검증

### 4.1 DMS Full Load 및 CDC

V1 MySQL에서 V2 Production RDS MySQL로 데이터를 이전하기 위해 AWS DMS를 사용했다.

Production 마이그레이션에서는 DMS Task `needu-v1-to-v2-prod`에 대해 Full Reload를 시작한 뒤 CDC 복제를 진행했다.

| 항목 | 결과 |
| --- | --- |
| Source | V1 EC2 MySQL |
| Target | V2 Production RDS MySQL |
| 이전 방식 | DMS Full Load + CDC |
| DMS Task | needu-v1-to-v2-prod |
| Full Reload 시작 | 15:17 |
| CDC 시작 | 15:18 |
| Full Load 최종 완료율 | 별도 확인 필요 |
| Table Statistics | 별도 확인 필요 |
| Validation Failure | 별도 확인 필요 |

### 4.2 CDC 지연 변화

Production Grafana에서 CDC Source 및 Target Latency를 확인했다.

| 시각 | Source Latency | Target Latency |
| --- | --- | --- |
| 15:45경 | 약 4초 | 약 4초 |
| 15:49경 | 약 2초 | 약 2초 |
| 15:51경 | 약 1초 | 약 1초 |
| 15:53~15:54경 | 0초 | 0초 |

Source와 Target 지연이 모두 감소하여 Cutover 시작 직후 0초에 도달했다.

이는 DMS 복제 지연이 해소되는 방향으로 진행됐음을 보여준다.

다만 15:54 이후 지표가 표시되지 않으므로 DMS Task의 최종 중지 상태와 Validation 결과는 별도 확인이 필요하다.

**판정: CDC 지연 감소 및 0초 관측 / 최종 데이터 정합성 확인 필요**

---

## 5. PostgreSQL 마이그레이션 검증

### 5.1 Dump 및 Restore

V1 EC2 PostgreSQL의 Catalog 데이터를 V2 Production RDS PostgreSQL로 이전했다.

V1과 V2 사이의 직접 연결이 어려워 S3와 Bastion을 경유하는 방식으로 데이터를 전달했다.

이전 절차는 다음과 같다.

1. V2 RDS PostgreSQL 스냅샷 생성
2. V2 대상 4개 테이블 TRUNCATE 및 COMMIT
3. V1 PostgreSQL `pg_dump` 생성
4. V1 EC2에서 S3로 Dump 업로드
5. Bastion에서 S3 Dump 다운로드
6. SHA-256 체크섬 비교
7. Bastion에서 Production RDS 대상으로 `pg_restore` 실행
8. V1/V2 테이블별 행 수 비교

### 5.2 이전 환경

| 항목 | 내용 |
| --- | --- |
| Source | V1 EC2 PostgreSQL |
| Target | V2 Production RDS PostgreSQL |
| Database | needu_vector |
| PostgreSQL 버전 | 18.6 |
| 이전 방식 | pg_dump / pg_restore |
| Dump 형식 | Custom |
| Dump 크기 | 약 85MB |
| 데이터 범위 | public 스키마의 테이블 데이터 |
| 복원 옵션 | data-only, single-transaction, exit-on-error |
| 데이터 전달 | EC2 → S3 → Bastion → RDS |
| Restore | 정상 완료 |

### 5.3 데이터 행 수 비교

| 테이블 | V1 | V2 | 결과 |
| --- | ---: | ---: | --- |
| catalog_embedding_models | 1 | 1 | 일치 |
| catalog_sync_runs | 0 | 0 | 일치 |
| catalog_products | 7,969 | 7,969 | 일치 |
| catalog_product_documents | 20,289 | 20,289 | 일치 |
| **합계** | **28,259** | **28,259** | **일치** |

V2 Production PostgreSQL의 대상 테이블을 초기화한 뒤 V1 데이터를 복원했으며, 복원 후 4개 테이블의 행 수가 모두 일치했다.

단, 해당 비교는 Dump 생성 시점의 행 수를 기준으로 한다.

Dump 생성 이후 V1에서 추가 또는 변경된 데이터가 있다면 V2에 반영되지 않았을 수 있다.

또한 행 수 비교만으로 PK 및 주요 컬럼의 값 단위 정합성을 입증할 수는 없다.

### 5.4 검증 판정

**PostgreSQL Dump/Restore 및 행 수 비교: PASS**

**Cutover 이후 최종 데이터 정합성 및 RPO 0: 미검증**

---

## 6. Preflight 및 Cutover 자동화 검증

### 6.1 Preflight

Production Preflight는 데이터베이스, DMS, ECS, ALB 및 Cutover 사전 조건을 확인하기 위해 실행했다.

확인된 1차 실행 결과는 다음과 같다.

| 항목 | 결과 |
| --- | --- |
| 실행 시각 | 15:23:40 |
| PASS | 19 |
| FAIL | 2 |
| 최종 판정 | FAIL |
| 수정 후 재실행 결과 | 별도 확인 필요 |

1차 Preflight에서는 JWT_SECRET 관련 문제가 보고됐다.

그러나 수정 이후 Preflight가 최종 PASS했는지는 제공된 증빙만으로 확정할 수 없다.

### 6.2 Production Cutover

Production Cutover는 GitHub Actions Workflow를 통해 실행했다.

확인된 실행 시작 시각은 15:52:30경이며, 이후 담당자의 완료 보고가 있었다.

| 항목 | 결과 |
| --- | --- |
| Cutover 실행 | 확인 |
| Cutover 시작 | 약 15:52:30 |
| 완료 보고 | 확인 |
| Write Gate ON | 정확한 시각 미확보 |
| Write Gate OFF | 정확한 시각 미확보 |
| Write Freeze | 계산 불가 |
| DMS 최종 중지 | 상세 로그 필요 |
| ALB 최종 가중치 | 상세 로그 필요 |
| Workflow Step별 성공 여부 | 상세 로그 필요 |

### 6.3 Write Freeze

4차 Staging 리허설에서는 Write Freeze가 59초로 측정됐지만, 이번 Production에서는 Gate ON/OFF의 정확한 시각이 확보되지 않았다.

따라서 Production Write Freeze가 120초 이내였는지는 판정할 수 없다.

**판정: Cutover 실행 및 완료 보고 확인 / 자동화 단계별 증빙 보완 필요**

---

## 7. k6 Cutover 중 조회 부하 테스트

### 7.1 테스트 구성

4차 Staging 리허설에서 확인하지 못했던 Cutover 중 읽기 API 가용성을 측정하기 위해 k6 테스트를 실행했다.

| 항목 | 설정 |
| --- | --- |
| 도구 | Grafana k6 |
| 대상 | https://needu.gift/ |
| 테스트 시점 | Cutover 전후 |
| 목표 RPS | 4 |
| 실행 시간 | 10분 |
| 테스트 유형 | 인증된 조회 API |
| API 수 | 4종 |
| 실행 시작 | 약 15:51 |
| 실행 종료 | 약 16:01 |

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

따라서 기존 리허설보다 실제 전환 시간대에 부하를 발생시켰다는 점에서 테스트 범위가 개선됐다.

하지만 k6 HTTP 성공률, 실패율 및 응답시간 데이터가 확보되지 않아 Cutover 중 조회 API의 연속 가용성을 정량적으로 평가할 수 없었다.

또한 Dropped Iterations 관련 Threshold가 실패했으므로 부하 목표를 안정적으로 달성했다고 판정할 수 없다.

### 7.4 지표 수집 누락 원인

기존 리허설에서는 `run-prod.sh`를 통해 JSONL 및 Prometheus Remote Write 출력을 활성화했다.

반면 Production Cutover에서는 `k6 run`을 직접 실행하여 원시 지표와 Prometheus 전송이 누락됐다.

또한 Summary 저장 경로가 존재하지 않아 결과 파일 생성에 실패했다.

그 결과 Grafana의 Production k6 패널에서 `No data`가 표시됐다.

**판정: Cutover 전후 k6 실행 확인 / HTTP 성공률 및 지연시간 검증 불가**

---

## 8. Production ALB 트래픽 및 오류 분석

### 8.1 HTTP Request Rate

Production ALB의 요청률 변화를 확인했다.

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

Cutover 시작 전후 Production ALB 요청량이 증가했다.

15:57경 최대 약 6.1 RPS를 기록했으며, 이후에도 요청이 관측됐다.

이는 Production ALB가 실제 HTTP 트래픽을 처리했음을 보여준다.

다만 k6가 Cutover 이전부터 실행됐으므로 요청량 증가 자체만으로 ALB Listener Rule이 V1 0% / V2 100%로 변경됐다고 단정할 수는 없다.

**판정: Production ALB 요청 유입 확인**

### 8.2 HTTP 5xx 오류

| 항목 | 결과 |
| --- | --- |
| ALB 5xx | 15:53경 1건 |
| Target 5xx | 그래프상 관측되지 않음 |
| 지속적인 5xx 증가 | 관측되지 않음 |

15:53경 ALB 자체 5xx 오류가 1건 발생했다.

이는 Cutover 시작 시각과 가까운 시간대에 해당한다.

다만 정확한 요청 로그가 없으므로 오류가 Cutover 과정에서 직접 발생했는지, Write Gate에 의한 의도적인 차단인지, ALB 자체 처리 문제인지 구분할 수 없다.

오류 발생 이후 지속적인 5xx 증가 패턴은 관측되지 않았다.

**판정: 지속적인 5xx 장애 미관측 / ALB 5xx 1건 발생**

### 8.3 Target Response Time p95

| 시각 | p95 |
| --- | --- |
| 15:45~15:54 | 대부분 약 10ms 이하 |
| 15:55 | 약 270ms |
| 15:56 | 약 110ms |
| 15:57~16:09 | 대체로 약 20~85ms |
| 16:10경 | 약 190ms |

15:55경 Target 응답시간 p95가 약 270ms까지 증가했다.

이후 약 110ms로 감소했으며, 대부분의 구간에서 100ms 이하 수준으로 관측됐다.

이는 일시적인 응답시간 증가 후 회복된 패턴이다.

다만 ALB Target Response Time은 클라이언트가 경험하는 전체 요청시간과 다르므로 k6 HTTP p95를 대체할 수 없다.

**판정: 일시적인 지연 상승 관측 / 지속적인 성능 저하 미관측**

---

## 9. ECS 및 ALB Target Health 분석

### 9.1 ECS Running Task

Production 모니터링 화면에서 FE, BE, AI 서비스의 Running Task 수를 확인했다.

| 서비스 | Desired | Running | 결과 |
| --- | ---: | ---: | --- |
| Frontend | 2 | 2 | 정상 |
| Backend | 2 | 2 | 정상 |
| AI | 2 | 2 | 정상 |

모든 서비스가 Desired Task 수와 Running Task 수를 동일하게 유지했다.

### 9.2 Pending Task

| 서비스 | Pending |
| --- | ---: |
| Frontend | 0 |
| Backend | 0 |
| AI | 0 |

관측 구간에서 Pending Task는 발생하지 않았다.

### 9.3 ALB Target Health

| 서비스 | Healthy | Unhealthy |
| --- | ---: | ---: |
| Frontend | 2 | 0 |
| Backend | 2 | 0 |

Frontend와 Backend 모두 Healthy Target 2개를 유지했다.

Unhealthy Target은 관측되지 않았다.

단, AI 서비스는 해당 ALB Target Health 패널에 포함되지 않으므로 ECS Running Task 수만으로 AI API의 기능적 정상 상태를 보장할 수는 없다.

### 9.4 검증 판정

**ECS Task 유지: PASS**

**ALB FE/BE Target Health: PASS**

관측된 시간대에서 Task 수 감소나 비정상 Target 증가가 나타나지 않았다.

---

## 10. DMS CDC 및 데이터베이스 모니터링

### 10.1 Production DMS CDC

Production DMS Source/Target Latency는 15:45경 약 4초에서 15:53~15:54경 0초로 감소했다.

이는 Cutover 직전 복제 지연이 감소했다는 긍정적인 지표다.

하지만 CDC 지연이 0초에 도달했다는 사실만으로 모든 변경 데이터가 정상 반영됐다고 확정할 수는 없다.

최종 데이터 정합성은 DMS Validation과 실제 DB 비교를 통해 확인해야 한다.

### 10.2 RDS CPU Utilization

제공된 RDS CPU 그래프는 V2 Staging 환경을 대상으로 한다.

| DB | 관측 범위 |
| --- | --- |
| Staging MySQL | 약 3.3~5.3% |
| Staging PostgreSQL | 약 3.6~5.2% |

해당 지표는 Staging 환경의 참고 자료로만 활용한다.

Production RDS의 CPU 사용률을 나타내는 값으로 해석하지 않는다.

### 10.3 RDS Read/Write Latency

| 지표 | Staging 관측 결과 |
| --- | --- |
| MySQL Write Latency | 대부분 약 0~1.5ms |
| PostgreSQL Write Latency | 최대 약 10.5ms |
| MySQL Read Latency | 약 0~1ms |
| PostgreSQL Read Latency | 최대 약 6.5ms |

Staging 환경에서 일시적인 지연 증가가 있었지만 지속적인 지연 상승은 관측되지 않았다.

Production 데이터베이스의 읽기·쓰기 지연은 별도 Production RDS 지표를 통해 확인해야 한다.

### 10.4 PostgreSQL Database Connections

제공된 V1/V2 PostgreSQL 연결 수 그래프에서는 V1 약 9개, V2 약 0개로 표시됐다.

다만 해당 패널이 Production DB를 대상으로 하는지 확인되지 않았다.

따라서 이 값만으로 Production V2 PostgreSQL의 연결 장애 또는 AI 서비스 미연결을 판단하지 않는다.

---

## 11. V1 및 V2 트래픽 비교

### 11.1 V1 Nginx Request Rate

V1 Nginx Request Rate는 관측 구간에서 약 0.2 RPS 수준을 유지했다.

| 항목 | 결과 |
| --- | --- |
| V1 Nginx RPS | 약 0.2 |
| 주요 변동 | 거의 없음 |
| V1 Nginx 4xx | 초기 구간 1건 관측 |
| V1 Nginx 5xx | 제공된 화면에서 확인 불가 |

V1 Nginx 요청률이 유지됐다는 사실만으로 V1에 실제 사용자 트래픽이 남아 있다고 판단할 수는 없다.

헬스체크, 내부 요청 또는 기타 시스템 요청이 포함됐을 가능성이 있기 때문이다.

### 11.2 V2 Production ALB

Production ALB에서는 Cutover 전후 약 4~6 RPS의 요청이 관측됐다.

이는 V2 Production 경로에서 트래픽이 처리됐다는 근거로 활용할 수 있다.

그러나 V1 Nginx RPS와 V2 ALB RPS는 측정 위치와 포함 요청 범위가 다르다.

따라서 두 값을 직접 비교해 트래픽 전환 비율을 계산하지 않는다.

### 11.3 최종 라우팅 검증

V1 0% / V2 100% 전환을 확정하려면 다음 정보가 필요하다.

- Production ALB Listener Rule 최종 가중치
- Backend 및 Frontend Target Group 설정
- Cutover Workflow ALB 전환 Step 결과
- 필요 시 V1/V2 Access Log 비교

**판정: Production ALB 요청 유입 확인 / 최종 라우팅 비율 미확인**

---

## 12. 모니터링 및 관측성 검증

### 12.1 모니터링 목적

Production Cutover 전후 서비스의 가용성, 응답시간, 오류율 및 데이터 복제 상태를 관측하기 위해 Grafana와 CloudWatch를 사용했다.

주요 확인 대상은 다음과 같다.

1. Production ALB Request Rate
2. Production ALB/Target 5xx
3. Production ALB Target Response Time p95
4. ECS Desired/Running/Pending Task
5. ALB Healthy/Unhealthy Host
6. DMS CDC Source/Target Latency
7. V1 Nginx Request Rate
8. k6 HTTP Success/Failure Rate 및 p95

### 12.2 Production ALB Request Rate

**[Grafana 캡처 ① — Production ALB HTTP RPS]**

[Grafana 캡처 추가]

- 조회 구간: 2026-10-19 15:45~16:10 KST
- 지표: RequestCount 기반 HTTP RPS
- 최대 관측값: 약 6.1 RPS
- 목적: Cutover 전후 Production ALB 요청량 변화 확인

**판정: 요청 유입 확인**

### 12.3 Production ALB 5xx

**[Grafana 캡처 ② — Production ALB/Target HTTP 5xx]**

[Grafana 캡처 추가]

- 조회 구간: 2026-10-19 15:45~16:10 KST
- 지표: HTTPCode_ELB_5XX_Count, HTTPCode_Target_5XX_Count
- ALB 5xx: 1건
- Target 5xx: 관측되지 않음
- 목적: Cutover 전후 오류 발생 여부 확인

**판정: ALB 5xx 1건 관측**

### 12.4 Production ALB Target Response Time p95

**[Grafana 캡처 ③ — Production ALB Target p95]**

[Grafana 캡처 추가]

- 최대 관측값: 약 270ms
- 발생 시각: 15:55경
- 이후 대부분 100ms 이하 수준으로 회복

**판정: 일시적인 지연 상승 후 회복**

### 12.5 ECS Running/Pending Task

**[Grafana 캡처 ④ — ECS Running/Pending Task]**

[Grafana 캡처 추가]

| 항목 | 결과 |
| --- | --- |
| FE Running | 2 |
| BE Running | 2 |
| AI Running | 2 |
| Pending | 0 |

**판정: 정상**

### 12.6 ALB Target Health

**[Grafana 캡처 ⑤ — ALB Healthy/Unhealthy Host]**

[Grafana 캡처 추가]

| 항목 | 결과 |
| --- | --- |
| FE Healthy | 2 |
| BE Healthy | 2 |
| FE Unhealthy | 0 |
| BE Unhealthy | 0 |

**판정: 정상**

### 12.7 DMS CDC Latency

**[Grafana 캡처 ⑥ — Production DMS CDC Source/Target Latency]**

[Grafana 캡처 추가]

- Source Latency: 약 4초 → 0초
- Target Latency: 약 4초 → 0초
- 0초 관측 시각: 15:53~15:54경

**판정: CDC 지연 감소 확인**

### 12.8 k6 HTTP 지표

**[Grafana 캡처 ⑦ — Production k6 HTTP Success/Failure Rate 및 p95]**

[Grafana 캡처 추가]

| 항목 | 결과 |
| --- | --- |
| HTTP Success Rate | No data |
| HTTP Failure Rate | No data |
| HTTP p95 | No data |
| Request Rate | No data |

**판정: 수집 실패**

### 12.9 관측성 검증 요약

| 항목 | 결과 | 상태 |
| --- | --- | --- |
| Production ALB RPS | 최대 약 6.1 | 확인 |
| Production ALB 5xx | 1건 | 확인 |
| Production ALB p95 | 최대 약 270ms | 확인 |
| ECS Running | FE/BE/AI 각각 2 | 확인 |
| ECS Pending | 0 | 확인 |
| ALB Healthy | FE/BE 각각 2 | 확인 |
| ALB Unhealthy | 0 | 확인 |
| DMS CDC Latency | 4초 → 0초 | 부분 확인 |
| V1 Nginx RPS | 약 0.2 | 확인 |
| k6 성공률 및 p95 | No data | 미확인 |
| Production RDS 리소스 | 지표 미확보 | 미확인 |

---

## 13. 발견된 문제 및 원인 분석

### 13.1 Production Preflight 1차 실패

#### 13.1.1 현상

Production Preflight 실행 결과 19개 항목이 PASS했지만 2개 항목이 FAIL했다.

#### 13.1.2 원인

JWT_SECRET 관련 문제가 보고됐다.

다만 제공된 증빙만으로 두 FAIL 항목의 정확한 원인과 최종 수정 결과를 모두 확인할 수는 없다.

#### 13.1.3 개선 방향

- Preflight 실패 항목과 수정 이력 기록
- 수정 후 재실행 결과 확보
- 최종 PASS 여부를 Cutover 승인 조건과 연결
- GitHub Actions Job Summary 보존

### 13.2 Cutover 중 ALB 5xx 발생

#### 13.2.1 현상

15:53경 Production ALB에서 5xx 1건이 관측됐다.

#### 13.2.2 영향

지속적인 오류 증가나 Target Health 악화는 관측되지 않았다.

그러나 해당 오류가 실제 사용자 요청에 영향을 주었는지는 확인되지 않았다.

#### 13.2.3 원인 분석

현재 확보한 Grafana 지표만으로 오류의 직접적인 원인을 확정할 수 없다.

ALB Access Log 및 Cutover Workflow 로그를 비교해야 한다.

#### 13.2.4 개선 방향

- ALB 5xx 발생 시각과 Cutover Step 비교
- ALB Access Log의 요청 경로 및 상태 코드 확인
- Write Gate 차단 응답과 실제 서비스 오류 구분
- 오류 발생 시 요청 단위 분석이 가능하도록 로그 보존

### 13.3 k6 지표 수집 누락

#### 13.3.1 현상

k6 테스트는 실행됐지만 Grafana에서 Success Rate, Failure Rate, p95 및 RPS가 모두 `No data`로 표시됐다.

#### 13.3.2 원인

`run-prod.sh` 대신 `k6 run`을 직접 실행하여 Prometheus Remote Write와 원시 지표 출력 설정이 누락됐다.

Summary 출력 경로도 존재하지 않아 결과 파일 생성에 실패했다.

#### 13.3.3 영향

- Cutover 중 HTTP 성공률 확인 불가
- HTTP 실패율 확인 불가
- p95/p99 측정 불가
- 요청별 오류 발생 시각 확인 불가
- Cutover 중 읽기 서비스 가용성 정량 검증 불가

#### 13.3.4 개선 방향

- k6 실행 스크립트 단일화
- Prometheus Remote Write 설정 자동 적용
- Summary 저장 경로 사전 생성
- 실행 전 데이터 수집 상태 확인
- 테스트 종료 후 Summary 및 원시 지표 보존

### 13.4 Staging/Production 지표 혼재

#### 13.4.1 현상

Grafana 대시보드에 V2 Staging과 Production 지표가 함께 표시됐다.

#### 13.4.2 영향

Staging RDS CPU, Memory 및 Read/Write Latency를 Production 결과로 잘못 해석할 가능성이 있다.

#### 13.4.3 개선 방향

- Production 전용 대시보드 분리
- 환경별 변수 및 패널 제목 표준화
- CloudWatch Dimension의 Cluster/DB Identifier 확인
- 모든 패널에 환경 및 리소스 명시