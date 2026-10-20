
# NeedU V1 → V2 마이그레이션 1~6차 비교 및 개선 결과

## 1. 개요

2026년 10월 17~19일 총 6차례의 마이그레이션을 진행하며 V1 EC2 환경에서 V2 ECS·RDS 환경으로 전환하는 절차를 개선했다.

초기 DNS 기반 수동 전환에서 ALB 기반 자동 Cutover로 발전했으며, 최종 Production에서 Preflight 20/20 PASS, Cutover SUCCESS 및 RPO 0을 달성했다.

## 2. 회차별 결과 비교

| 항목 | 1차 | 2차 | 3차 | 4차 | 5차 | 6차 |
|---|---|---|---|---|---|---|
| 환경 | Staging | Staging | Staging | Staging | Production | Production |
| 전환 방식 | DNS | ALB | ALB | ALB | ALB | ALB |
| Cutover 실행 | 수동 | 수동 | 수동 | 자동 | 자동 | 자동 |
| 사전 검증 | 수동 | 수동 | Smoke 7/7 | 자동 PASS | 20/20 PASS | 20/20 PASS |
| Gate 활성화 시간 | 미확정 | 10분 30초 | 4분 50초~5분 49초 | 59초 | 2분 9초 | 1분 33초 |
| Cutover 시간 | 미측정 | 미측정 | 미측정 | 미측정 | 3분 12초 | 2분 37초 |
| 주요 결과 | DNS 전환 검증 | ALB 전환 검증 | 수동 절차 개선 | 자동화 성공 | 인증 문제 발견 | 최종 전환 성공 |

※ 1차 Freeze부터 DNS 전환까지 약 23분 35초가 소요됐으나, 이후 Gate 활성화 시간과 측정 기준이 다르므로 직접 비교하지 않는다.

## 3. 단계별 개선

### 3.1 1차 → 2차: DNS에서 ALB로 전환

**문제**
- DNS 전환으로 인한 트래픽 전환 시점의 불확실성
- Freeze 이후 DNS 전환까지 약 23분 35초 소요

**개선**
- ALB Listener Rule 기반 V1/V2 전환
- Write Gate 도입
- k6 지속 부하 테스트 도입

**결과**
- ALB 기반 전환 성공
- Freeze/Gate부터 DMS 중지까지 7분 55초 → 3분 단축

### 3.2 2차 → 3차: 수동 전환 시간 단축

**문제**
- Write Gate 활성화 10분 30초
- k6 35,944건 중 1,252건 실패

**개선**
- PostgreSQL 사전 복원
- ECS 사전 기동 및 Health 확인
- Cutover 전 Smoke Test 수행

**결과**
- Gate 활성화 4분 50초~5분 49초
- Smoke Test 7/7 PASS
- 수동 절차의 시간적 한계 확인

### 3.3 3차 → 4차: GitHub Actions 자동화

**문제**
- DMS 중지, 데이터 정책 변경, ALB 전환, Gate 해제 수동 실행
- Gate 활성화 120초 목표 미달

**개선**
- GitHub Actions Preflight/Cutover 자동화
- DMS 중지 및 ALB 전환 자동 실행
- Target Health 확인 후 Gate 해제

**결과**
- Gate 활성화 59초
- 120초 목표 달성
- Cutover 전 k6 3,001건, HTTP 실패율 0%

### 3.4 4차 → 5차: Production 적용

**개선**
- Staging에서 검증한 자동화 절차 Production 적용
- DMS, ECS, ALB 및 DB 사전 검증

**결과**
- Preflight 20/20 PASS
- Cutover SUCCESS
- Gate 활성화 129초
- V1/V2 JWT 서명 키 불일치로 401 발견

### 3.5 5차 → 6차: 최종 Production 개선

| 항목 | 5차 | 6차 | 변화 |
|---|---:|---:|---:|
| Preflight | 62초 | 77초 | +15초 |
| Cutover | 192초 | 157초 | **35초 단축** |
| Gate 활성화 | 129초 | 93초 | **36초 단축** |
| Preflight 결과 | 20/20 PASS | 20/20 PASS | 동일 |
| Cutover 결과 | SUCCESS | SUCCESS | 동일 |

**추가 개선**
- 실패 시 V1 Healthy Target 확인 후 Gate 해제
- V2 사용자 상태 복원 시도
- 데이터 정리 및 재시도 조건 명확화

## 4. Grafana 기반 검증 결과

### 4.1 ALB 요청률: V2 트래픽 유입

![Production ALB HTTP RPS](https://github.com/user-attachments/assets/fec46d04-8528-45b7-8e94-31e4d2641fe8)

- Production ALB 요청률이 약 0 RPS에서 최대 약 6.1 RPS까지 증가
- Cutover 전후 ALB로 요청이 유입되는 상태 확인
- 최종 전환의 정확한 라우팅 가중치는 Listener Rule 설정으로 별도 확인

### 4.2 ALB 5xx: 전환 중 오류 관측

![Production ALB 5xx](https://github.com/user-attachments/assets/8a360b1b-2214-42db-b529-556314d3ce75)

- 기존 Production 관측에서 15:53경 ALB 5xx 1건 확인
- Cutover 중 오류 분석을 위해 ALB 5xx 지표 사용
- 원인 판단에는 ALB Access Log와 애플리케이션 로그 대조 필요

### 4.3 ALB 응답 지연: p95 확인

![Production ALB Target Response Time p95](https://github.com/user-attachments/assets/e03e9327-1b6c-442a-9fb6-26fe05e38062)

- 기존 관측에서 일시적으로 약 270ms까지 상승
- 전환 중 Backend Target 응답 지연 여부 확인
- ALB Target Response Time은 사용자 전체 응답시간과 구분

### 4.4 ECS 및 ALB Target Health

![Production ECS Running Task](https://github.com/user-attachments/assets/11e7d7f5-6071-46c7-a93d-3af4e3f212c4)

![Production ALB Target Health](https://github.com/user-attachments/assets/75d47540-0fef-4935-8ad6-136776d9915b)

- FE/BE/AI Running Task 각각 2개
- FE/BE Healthy Target 각각 2개
- Unhealthy Target 0개
- 5차와 6차 Preflight 모두 ECS 및 Target Health PASS

### 4.5 DMS CDC Latency

![DMS CDC Latency](https://github.com/user-attachments/assets/6241aaa0-d063-4498-9e6b-a9c920b60f0b)

![DMS CDC Latency 추가 관측](https://github.com/user-attachments/assets/cd5fd825-96ec-4c7e-aa69-2a71279c49ca)

- 기존 관측에서 CDC 지연이 약 4초에서 0초로 감소
- 5차와 6차 Preflight 모두 DMS Running 및 Full Load 100% PASS
- CDC 지연이 0초로 관측된 사실만으로 RPO 0을 입증하지 않으며 데이터 정합성 검증과 함께 판단

### 4.6 V1 Nginx 요청률

![V1 Nginx Request Rate](https://github.com/user-attachments/assets/79c6dfa5-099f-4953-adff-e042456e1641)

- 기존 관측에서 V1 Nginx 요청률 약 0.2 RPS 확인
- Health Check 등 내부 요청이 포함될 수 있으므로 V1 사용자 트래픽 잔존 여부와 구분

## 5. 핵심 개선 성과

| 개선 영역 | 초기 | 최종 |
|---|---|---|
| 트래픽 전환 | DNS 기반 | ALB 기반 |
| 실행 방식 | 수동 | GitHub Actions 자동화 |
| 사전 검증 | 수동 확인 | Preflight 20/20 PASS |
| 쓰기 제어 | Nginx Freeze | ALB Write Gate |
| Gate 활성화 | 2차 630초 | 6차 93초 |
| Cutover | 수동 실행 | 157초 |
| 데이터 정합성 | 개별 확인 | DMS·PostgreSQL 검증 및 RPO 0 |
| 장애 복구 | 수동 중심 | V1 복원·Gate 해제 자동화 정책 |
| 관측성 | 개별 로그 확인 | Grafana·CloudWatch·k6 통합 관측 |

**Gate 활성화 시간은 2차 630초에서 6차 93초로 537초(약 85.2%) 감소했다.**

## 6. 결론

6차례의 마이그레이션을 통해 DNS 기반 수동 전환을 ALB 기반 자동 Cutover로 개선했다.

초기 리허설에서 발견한 전환 지연과 HTTP 오류를 바탕으로 PostgreSQL 사전 복원, ECS 사전 기동, 자동 Preflight, Write Gate 제어 및 복구 정책을 단계적으로 개선했다.

최종 Production에서는 **Preflight 20/20 PASS, Cutover SUCCESS, RPO 0**을 달성했다.

또한 5차 대비 Cutover 35초, Gate 활성화 시간 36초를 단축해 운영 전환 절차의 효율성을 높였다.
