# 목차

## 1. 초기 서비스 규모 정의
- [예상 사용자](#users)
- [예상 Peak Traffic](#peak-traffic)
- [LLM 동시 대화](#llm-concurrency)
- [서버 구성요소](#components)
- [배포 빈도](#deployment)
- [장애 허용 수준](#failure-tolerance)
- [예상 인프라 비용](#cost)

## 2. V1 인프라 구성

- [출발점](#v1-start)
- [V1 아키텍처 최종](#v1-final-architecture)
- [한 장 요약](#v1-summary)
- [EC2 및 단일 서버 선택](#v1-ec2)
- [Nginx 및 네트워크 진입점](#v1-nginx)
- [AI Server](#v1-ai-server)
- [Redis](#v1-redis)
- [PostgreSQL + pgvector](#v1-pgvector)
- [컨테이너 구성](#v1-containers)
- [보안 그룹](#v1-security-group)
- [데이터 및 Resource 관리](#v1-resource)
- [V1에서 적용하지 않는 구성](#v1-not-used)
- [현재 구조의 한계 및 V2 확장 기준](#v1-limitations)


<a id="service-scale"></a>
# Need U V1 — 초기 서비스 규모 정의

Need U V1은 카테부 교육생, 지인, 디스콰이엇 홍보를 중심으로 초기 사용성을 검증하는 단계이다.

따라서 처음부터 대규모 트래픽을 전제로 하기보다, **낮은 비용과 운영 복잡도로 안정적으로 서비스를 출시할 수 있는 규모**를 기준으로 인프라를 설계한다.

아래 수치는 실제 운영 데이터가 아닌 **V1 인프라 설계를 위한 가정치**이며, 출시 이후 실제 MAU/WAU/DAU와 시간대별 RPS를 기준으로 조정한다.


<a id="users"></a>
## 1. 예상 사용자


| 지표 | V1 예상 규모 |
| --- | --- |
| MAU | 약 1,000명 |
| WAU | 약 400~500명 |
| DAU | 약 80~140명 |
| Peak Traffic | 약 0.16 RPS |

### MAU 1,000명

초기 사용자는 다음 경로를 통해 확보한다고 가정한다.

- 카테부 교육생
- 팀원 및 지인
- 디스콰이엇 홍보
- 기존 사용자의 친구 공유를 통한 2차 유입

카테부 전체 인원을 약 120명으로 보고, 친구 기반 서비스 특성상 기존 사용자의 공유를 통한 추가 가입 가능성까지 고려하여 **V1 목표 MAU를 약 1,000명**으로 설정한다.

이는 실제 가입자를 정확히 예측한 값이 아니라 **초기 인프라 규모를 결정하기 위한 설계 기준값**이다.

### WAU 400~500명

Need U는 매일 사용하는 서비스보다 친구의 생일이나 선물 필요 시 다시 방문하는 서비스에 가깝다.

Robin Dunbar의 사회적 관계 연구에서는 인간의 관계망이 약 `5명 → 15명 → 50명 → 150명` 형태의 계층으로 구성된다고 설명한다.

- 참고: [Dunbar 관련 연구](https://nyaspubs.onlinelibrary.wiley.com/doi/10.1111/nyas.15309)

이 중 실제 선물을 고려할 가능성이 높은 관계를 약 `15~50명`, 중간값을 `30명`으로 가정한다.

생일이 365일에 균등하게 분포한다고 보면 친구 30명 중 최소 한 명이 일주일 안에 생일일 확률은 다음과 같다.

```
P = 1 - (358 / 365)^30
≈ 44%
```

MAU 1,000명에 적용하면 약 440명에게 매주 최소 한 번의 생일 기반 선물 탐색 계기가 생길 수 있다.

따라서 **WAU를 약 400~500명**으로 설정한다.

### DAU 80~140명

친구 30명 중 최소 한 명이 하루 안에 생일일 확률은 다음과 같다.

```
P = 1 - (364 / 365)^30
≈ 7.9%
```

MAU 1,000명에 적용하면 약 79명이다.

```
1,000 × 7.9%
≈ 79명
```

여기에 다음 사용 시나리오를 함께 고려한다.

- 생일 이전 선물 탐색
- 친구 취향 확인
- 기존 추천 결과 조회
- AI 취향 대화

따라서 생일 기반 약 80명을 하한으로 두고, 생활형 AI 서비스의 DAU/MAU 약 14% 수준을 상한 참고값으로 사용하여 **DAU 약 80~140명**으로 설정한다.

실제 출시 이후에는 등록 친구 수, 생일이 존재하는 사용자의 방문률, WAU/MAU 및 DAU/MAU를 기준으로 수정한다.

- 근거
    - 지표 근거
        
        카톡 선물하기
        
        - MAU 2,900만 (업계, 카카오 비공시): https://www.etnews.com/20260106000263
        같은 기사에서 카카오 “선물하기 MAU는 공개하지 않는다”
        - 일 54만 건 (카카오, DAU 아님): https://www.yna.co.kr/view/AKR20251224113400017
        - DAU / Peak: 없음
        
        카카오톡
        
        - 국내 MAU 4,963만 (2Q26 IR): https://www.etnews.com/20260810000256
        - IR 원문: https://t1.kakaocdn.net/kakaocorp/admin/ir/results-announcement/6030.pdf
        - DAU / Peak: 없음
        
        쿠팡
        
        - MAU 3,357만 (2026-06 와이즈앱, 원숫자 3,356만 5,404): https://www.yna.co.kr/view/AKR20260702028400030
        - 7월 3,357만 같은 조사: https://datanews.co.kr/news/article.html?no=146023
        - DAU 약 1,567만 → 1,570만 (2026-01 평균): https://www.igaworksblog.com/post/coupang-data-analysis
        - Peak 17,400: 링크 없음 (위 DAU 환산)
        
        컬리
        
        - MAU 450만 (2026-02 와이즈앱): https://biz.heraldcorp.com/article/10696914
        - DAU 약 83만 → 80만 (2026-01 평균): https://www.igaworksblog.com/post/coupang-data-analysis
        - Peak 890: 링크 없음 (위 DAU 환산)
        
        ```yaml
        Peak RPS = DAU × 0.20 × 20 / 3600
        
        컬리  800000 × 0.20 × 20 / 3600 = 889 → 890
        쿠팡 15700000 × 0.20 × 20 / 3600 = 17,444 → 17,400
        ```
        
        뤼튼, 에이닷, ChatGPT 앱
        
        https://m.news.nate.com/view/20251004n02183
        
        MAU, DAU 
        
    
    | **서비스** | **MAU** | **DAU** | **Peak RPS** | **근거 있는 다른 값** |
    | --- | --- | --- | --- | --- |
    | 카톡 선물하기 | 2,900만 (업계, 카카오 비공시) | **비공개** | **없음** | 일 **54만 건** 
    | 카카오톡 | 4,963만 (IR) | 비공개 | 없음 |  |
    | 쿠팡 | 3,357만 (와이즈앱) | 1758만 | **17,400** (환산) |  |
    | 컬리 | 450만 (와이즈앱) | 80만  | **890** (환산) |  |
    
    | **서비스** | **MAU** | **DAU** | 비율 | 용도 |
    | --- | --- | --- | --- | --- |
    | 뤼튼 앱 | 119만 | 17만 | 약 14.3% | 한국어 생활형 AI 포털 |
    | 에이닷 앱 | 186만 | 27만 | 약 14.5% | 일상 기반 AI 비서 |
    | ChatGPT 앱 | 1,204만 | 316만 | 약 26.2% | 범용 AI 어시스턴트 |
    
   


<a id="peak-traffic"></a>
## 2. 예상 Peak Traffic


V1에는 푸시 알림, 대규모 이벤트, 실시간 피드, 자체 결제처럼 특정 순간에 대규모 요청을 발생시키는 기능이 없다.

따라서 평상시에는 트래픽이 급격히 집중될 가능성이 낮다.

다만 다음 두 상황에서는 상대적인 Peak가 발생할 수 있다.

### 출시 초기 Peak

서비스 공개 직후 다음 유입이 짧은 시간 안에 발생할 수 있다.

- 카카오테크 부트캠프 내부 공유
- 지인 공유
- 디스콰이엇 홍보 글 노출

이 경우 로그인, 온보딩, AI 취향 대화 등의 요청이 평소보다 집중될 수 있다.

### 일상 사용 Peak

Need U에서는 다음 행동이 저녁 시간에 상대적으로 집중될 가능성이 있다.

- 친구 생일 확인
- 친구 정보 및 취향 조회
- AI 취향 대화
- 선물 추천 탐색

국내 모바일 쇼핑 사례에서도 저녁 시간대에 높은 사용 비중이 나타난다.

- [연합뉴스 - 모바일 쇼핑 시간대 관련 자료](https://www.yna.co.kr/view/AKR20130806171000030)
- [연합뉴스 - 모바일 쇼핑 시간대 관련 자료](https://www.yna.co.kr/view/AKR20140811157500030)

한 사례에서는 `22~23시` 한 시간의 결제 비중이 약 `17.3%`로 나타났다.

Need U 역시 저녁 시간에 선물 탐색이 집중될 가능성이 있으므로 이를 올림하여:

> **Peak 1시간 집중률 = 20%**
> 

로 가정한다.

### 사용자당 API 호출 수

기능정의서와 화면설계서를 기준으로 대표적인 정상 사용자 여정을 분석한 결과 다음과 같다.

| 화면/흐름 | 추정 API 목적 | 호출 시점 | 1회 정상 여정 호출 수 | R/W |
| --- | --- | --- | --- | --- |
| NU-01 로그인 | 카카오 OAuth 시작 | 카카오로 시작하기 클릭 | 1 | 외부 |
| NU-01 로그인 | 서비스 로그인/회원 확인 | 카카오 인증 성공 후 | 1 | W 1 |
| NU-01 로그인 | 회원/동의/온보딩 상태 확인 | 로그인 성공 직후 | 1 | R 1 |
| NU-01 로그인, 신규 | 개인정보 수집 동의 저장 | 동의 모달 확인 클릭 | 1 | W 1 |
| NU-03-A 메인, 취향 미수집 | 홈 상태/안내 메시지/취향 상태 조회 | 메인 진입 | 1 | R 1 |
| NU-03-A 메인 | AI 대화 페이지 이동 | CTA 클릭 | 0 | - |
| NU-03-B 메인, 취향 수집 완료 | 홈 추천 상품 조회 | 메인 진입 | 1 | R 1 |
| NU-04 AI 대화 전 | 대화 내역 조회 | AI 화면 진입 | 1 | R 1 |
| NU-04 AI 대화 | 메시지 전송 + AI 답변 요청 | 전송 버튼 클릭 | 1/턴 | W 1 |
| NU-04 AI 대화 | 취향 분석 진행률 조회 | 답변 완료 후/재전송 성공 후 | 1/턴 | R 1 |
| NU-04 분석 중 | 분석 상태 조회 | 분석 지연 후 다시 확인, 재진입 | 0~1 | R 0~1 |
| NU-04 분석 완료 | 분석 결과 저장 | “맞습니다” 선택 | 1 | W 1 |
| NU-05 친구 목록 | 친구 목록 조회 | 친구 탭 진입 | 1 | R 1 |
| NU-05 친구 목록 | 추가 친구 목록 조회 | 스크롤 하단 도달 | 0~1 | R 0~1 |
| NU-06 친구 상세 | 친구 상세/취향 키워드 조회 | 친구 카드 클릭 | 1 | R 1 |
| NU-06 친구 상세 | 선물 추천 페이지 이동 | “선물 하기” 클릭 | 0 | - |
| NU-07 추천 결과 | 추천 대상 친구 정보 조회 | 화면 진입 | 1 | R 1 |
| NU-07 추천 결과 | 추천 상품 목록 조회 | 화면 진입 | 1 | R 1 |
| NU-07 추천 결과 | 상품 이미지 조회 | 카드가 화면 근처에 올 때 | 3 | R 3 |
| NU-07 추천 결과 | 예산 변경 후 추천 재조회 | 예산 조절 완료 후 | 0~1 | R 0~1 |
| NU-07 추천 결과 | 쿠팡에서 보기 | 버튼 클릭 | 1 | 외부 |
| NU-09 에러 | 직전 요청 재시도 | 재시도 버튼 클릭 | 0~1 | R/W 원요청 동일 |
| NU-09 에러 | 피드백 전송 | 피드백 보내기 모달 제출 | 0~1 | W 0~1 |

| 구분 | Read | Write | 외부 |
| --- | --- | --- | --- |
| 로그인 | 1 | 1 | 1 |
| 메인 | 1 | 0 | 0 |
| AI 대화 6턴 + 분석 저장 | 7 | 7 | 0 |
| 친구 목록/상세 | 2 | 0 | 0 |
| 추천 결과 | 5 | 0 | 1 |
| **합계** | **16** | **5** | **2** |

따라서 대표적인 사용자 한 명의 내부 API 호출은:

```
Read 16 + Write 5
= 약 21회
```

로 본다.

DAU 상한 `140명`의 20%가 Peak 1시간에 접속하면:

```
140 × 20%
= 28명
```

Peak RPS는 다음과 같다.

```
Peak RPS
= 28명 × 21회 / 3600초
≈ 0.16 RPS
```

따라서 V1의 일반적인 Peak Traffic은 약 `0.16 RPS`이다.


<a id="llm-concurrency"></a>
## 3. LLM 동시 대화


AI 기능은 모든 화면에서 호출되는 것이 아니라 사용자가 AI 탭에서 취향 대화를 진행할 때만 사용한다.

대표 사용자 한 명이 AI 대화를 약 `6턴` 진행한다고 가정한다.

Peak 시간 사용자는 28명이므로

```
28명 × 6회
= 168 LLM 요청/hour
```

이를 RPS로 변환하면:

```
168 / 3600
≈ 0.047 RPS
```

따라서 LLM 호출 RPS는 약 `0.047`이다.

V1에서 실측한 LLM 평균 응답 시간을 약 `3초`로 두고 Little's Law를 적용한다.

```
L = λ × W

L = 0.047 × 3
≈ 0.14
```

| LLM RPS | 평균 응답 시간 | 평균 동시 처리량 |
| --- | --- | --- |
| 0.047 | 3초 | 약 0.14 |

따라서 평상시 평균적으로 동시에 처리되는 LLM 요청은 `0.14개` 수준이다.

이는 대부분의 순간에는 요청이 없고 간헐적으로 1개 이상의 요청이 발생하는 수준이라는 의미이다.

V1에서는 LLM Scale-out보다 다음 기능을 우선한다.

- Rate Limit
- Timeout
- 중복 요청 방지
- 실패 시 재시도


<a id="components"></a>
## 4. 서버 구성요소

V1은 다음 구조로 시작한다.

```text
사용자
  │ HTTPS
  ▼
Nginx (EC2 Host)
  ├─ /     → React/Vite `dist/`
  └─ /api  → Spring Boot :8080
                 │
                 ├─ Redis :6379
                 ├─ MySQL :3306
                 ├─ PostgreSQL + pgvector :5432
                 ├─ External LLM API
                 └─ Embedding API

EC2 t3.medium 1대
├─ Nginx (Host)
├─ Frontend `dist/` (Host 정적 파일)
├─ Docker Compose
│  ├─ Spring Boot
│  └─ Redis
├─ MySQL (Host Process)
│  └─ 데이터 디렉터리 → EBS
└─ PostgreSQL (Host Process)
   ├─ pgvector Extension
   └─ 데이터 디렉터리 → EBS
```

V1에는 별도 AI Server를 두지 않는다. AI 대화·분석과 추천 흐름은 Spring Boot Backend가 외부 LLM/Embedding API와 Redis, MySQL, PostgreSQL + pgvector를 연결하여 처리한다.

### Backend

Spring Boot 기반 API 서버는 다음 기능을 담당한다.

- 카카오 로그인
- 사용자 및 친구 관리
- 생일 조회
- 취향 데이터 관리
- AI 대화 및 분석 요청
- 외부 LLM / Embedding API 호출
- PostgreSQL + pgvector 기반 상품 유사도 검색
- MySQL 상품 정보 조회
- 선물 추천 및 추천 결과 저장·조회

Frontend는 Backend API를 통해 내부 데이터에 접근한다.

### MySQL

MySQL은 서비스의 일반적인 정형 데이터를 저장한다.

- 사용자
- 친구 관계
- 취향 분석 결과
- 상품 원본 정보
- 가격·재고·상품 URL 등 실제 상품 정보
- 추천 결과

Application Container 재배포 시에도 데이터가 유지되어야 하므로 MySQL은 Application EC2의 Host Process로 실행하고, 데이터 디렉터리는 EBS에 저장한다.

### PostgreSQL + pgvector

AI 상품 검색을 위해 PostgreSQL에 pgvector Extension을 추가한다.

- 상품 ID
- AI 검색용 상품 설명
- Embedding Vector
- Vector Search에 필요한 Metadata

상품 원본 정보는 MySQL에서 관리하고, PostgreSQL + pgvector는 AI 검색용 Embedding 저장 및 유사도 검색 역할을 담당한다.

V1에서는 별도 Vector DB SaaS나 RDS를 사용하지 않고 동일 EC2의 Host Process로 운영한다. 이후 Vector Search가 실제 병목으로 확인되면 분리를 검토한다.

### Redis

Redis는 장기 영속 데이터가 아니라 짧게 유지되는 상태와 Cache를 처리한다.

- AI 대화 진행 상태
- 누적 State
- 취향 분석 중간 상태
- 중복 요청 방지
- TTL 기반 데이터
- 필요 시 Embedding / 추천 결과 Cache

V1에서는 ElastiCache를 사용하지 않고 Docker Compose에서 Redis 공식 이미지를 실행한다. Persistence와 최종 Memory Limit은 AI 데이터의 TTL 및 상태 소실 영향도를 확인한 뒤 확정한다.

### Nginx

Nginx는 외부 요청의 단일 진입점으로 사용한다.

```text
Internet
   ↓
HTTPS 443
   ↓
Nginx
   ↓
Spring Boot
```

Spring Boot, Redis, MySQL, PostgreSQL Port는 인터넷에 직접 노출하지 않는다.

### 왜 AWS를 사용하는가

AWS, GCP, Azure 모두 V1 요구사항을 구현할 수 있지만 Need U V1은 다음 이유로 AWS EC2 기반 구조를 사용한다.

1. 팀이 EC2, Nginx, Security Group, Docker Compose 기반 배포 경험을 활용할 수 있다.
2. 기존 Spring Boot + Redis 구조를 크게 변경하지 않고 배포할 수 있다.
3. V1 규모에서는 RDS, ElastiCache, ECS와 같은 Managed Service 없이 단순하게 시작할 수 있다.
4. V1의 목표는 장기 최적화보다 낮은 비용과 빠른 배포로 실제 사용자를 검증하는 것이다.

<a id="deployment"></a>
## 5. 배포 빈도


V1의 일반 Peak RPS는 약 `0.16 RPS` 수준이다.

따라서 대규모 서비스처럼 빈번한 무중단 배포 환경을 구성할 필요는 없다.

V1에서는 무중단 배포를 위한 추가 Application Server나 ALB를 두지 않기 때문에:

> **배포 = 짧은 계획 중단**
> 

으로 운영한다.

### 왜 저녁이 아닌 새벽인가

모바일 앱 및 모바일 쇼핑 사용이 저녁 시간대에 증가하는 사례가 존재한다.

- [연합뉴스 모바일 쇼핑 시간대 자료](https://www.yna.co.kr/view/AKR20130806171000030)
- [연합뉴스 모바일 쇼핑 시간대 자료](https://www.yna.co.kr/view/AKR20140811157500030)

Need U 역시 `20~23시`에 다음 행동이 집중될 가능성이 있다.

- 친구 생일 확인
- 친구 취향 조회
- AI 대화
- 선물 추천 탐색

따라서 계획된 중단은 해당 시간을 피하고 **새벽 4시에 수행한다.**

### 왜 주 2회인가

배포가 지나치게 잦으면 짧더라도 계획 중단 횟수가 증가한다.

반대로 너무 적으면 초기 사용자 피드백이나 중요한 개선사항 반영이 늦어진다.

따라서 V1에서는 두 조건 사이의 절충안으로 **주 2회 배포**를 기본 정책으로 둔다.

| 항목 | V1 결정 |
| --- | --- |
| 빈도 | 주 2회 |
| 시각 | 새벽 |
| 20~23시 | 배포 지양 |
| 방식 | 계획 중단 |
| 무중단 배포 | 미적용 |
| Rollback | 이전 Docker Image Tag |
| 재검토 | 실제 WAU/DAU/RPS 확보 후 |

다만 Critical Bug가 발생하면 정기 배포 일정과 관계없이 긴급 배포한다.


<a id="failure-tolerance"></a>
## 6. 장애 허용 수준


V1의 트래픽 자체는 낮기 때문에 장애 발생 시 영향을 받는 사용자 수는 많지 않다.

그러나 초기 서비스에서는 한 명의 실패 경험도 이탈이나 재방문 감소로 이어질 수 있기 때문에 **단순 서버 오류율보다 핵심 사용자 흐름의 성공 여부**를 장애 기준으로 사용한다.

Need U의 핵심 흐름은 다음과 같다.

- 로그인
- 친구 정보 조회
- 친구의 취향 및 추천 결과 조회
- AI 대화
- 취향 정보 저장
- 추천 상품 조회
- 외부 상품 페이지 이동

Google SRE에서도 신뢰성 지표는 단순 서버 상태보다는 사용자가 중요하게 생각하는 동작을 중심으로 정의하는 것을 강조한다.

- [Google SRE - Implementing SLOs](https://sre.google/workbook/implementing-slos/)

사용자 경험과 장애의 관계에 대해서도 다음 자료를 참고한다.

- [Dimensional Research / HP 모바일 앱 사용자 조사](https://www.slideshare.net/slideshow/mobile-app-usersurveyfailingmeetuserexpectations/62096923)
- [Google - The Need for Mobile Speed](https://www.googblogs.com/the-need-for-mobile-speed-2/)
- [Amplitude App Experience Research](https://amplitude.com/press/amplitude-French-consumer-app-experience-research)
- [Xurrent - Three outages and customers will look elsewhere](https://www.prnewswire.com/news-releases/new-data-three-outages-and-customers-will-look-elsewhere-302802475.html)

따라서 V1에서는 다음 기준을 적용한다.

| 구분 | 장애 허용 수준 |
| --- | --- |
| 내부 인프라 일시 오류 | 상대적으로 허용 |
| 사용자 비체감 장애 | 허용 가능 |
| 일부 비핵심 기능 장애 | 제한적으로 허용 |
| 핵심 사용자 흐름 장애 | 낮게 허용 |
| 핵심 데이터 손실 | 거의 허용하지 않음 |

예를 들어 Redis Cache 오류가 발생하더라도 DB 조회를 통해 정상 결과가 제공된다면 사용자가 체감하지 않으므로 허용할 수 있다.

반면 로그인, 친구 조회, 취향 저장, 추천 조회가 지속적으로 실패하는 상황은 허용 수준을 낮게 설정한다.

모바일 앱 사용량이 저녁 이후 감소하고 새벽 시간대에 낮아지는 패턴을 참고하여 계획 중단은 새벽에 수행한다.

- [US Mobile App Use, by Time of Day](https://www.marketingcharts.com/industries/media-and-entertainment-51390)

가용성 `99.0%`를 내부 참고 기준으로 보면:

```
168시간 × 1%
= 1.68시간
≈ 100.8분/주
```

이다.

이는 외부에 보장하는 SLA가 아니라 V1 인프라 설계를 위한 참고 기준으로만 사용한다.


<a id="cost"></a>
## 7. 예상 인프라 비용

V1에서는 고가용성보다 **최소한의 AWS 서비스로 실제 사용자를 검증하는 것**을 우선한다.

사용하는 주요 인프라는 다음과 같다.

- EC2 `t3.medium` 1대
- MySQL / PostgreSQL 데이터용 EBS
- Public IPv4(Elastic IP)
- Route 53
- Amazon ECR(Backend Image)

Frontend는 Host Nginx에서 정적 파일을 제공하므로 S3와 CloudFront를 사용하지 않는다. MySQL과 PostgreSQL + pgvector 역시 별도 EC2나 RDS로 분리하지 않는다.

최종 V1 구조에서는 **EC2 1대 + EBS + Public IPv4 + Route 53 + ECR**을 기준으로 비용을 관리한다.

`t3.medium`은 초기값이며, Backend·MySQL·PostgreSQL·Redis를 함께 실행한 뒤 CPU, Memory, Disk I/O, Vector Search Latency를 측정한다. 자원이 부족하면 `t3.large`로 Scale-Up한다.

운영 이후에는 AWS Cost Explorer를 기준으로 실제 사용 비용을 다시 확인한다.

### 예산 사용 전략

V1은 초기 사용자 검증 단계이므로 사용할 수 있는 Credit을 우선 활용하고, 불필요한 Managed Service를 도입하지 않는다.

```text
V1
Credit 우선 사용
↓
단일 EC2 기반 최소 구성
↓
실제 Resource / 비용 측정

V2 이후
실제 Traffic 및 병목 확인
↓
필요한 구성요소부터 분리·확장
```

<a id="infra"></a>
# Need U V1 — 인프라 구성

<a id="v1-start"></a>
## 출발점

Need U가 하는 일은 하나다.

카카오 로그인 → AI 대화로 취향 수집 → 친구 선물 추천 → 카카오 선물하기 아웃링크.

이 네 단계가 끊기지 않고 돌아가면 V1은 성공이고, 하나라도 막히면 V1은 실패다. 인프라 설계 기준은 이 문장이다.

이 네 단계를 가장 적은 관리 포인트로, 가장 적은 비용으로 돌아가게 한다.

V1 예상 Peak는 약 0.16 RPS이다. 이 숫자에서 ALB, 다중 AZ, 관리형 DB, Custom VPC, S3 + CloudFront는 "더 좋은 것"이지 "지금 필요한 것"이 아니다.

필요하지 않은 구성을 선제적으로 추가하지 않고 Default VPC의 Public Subnet에 EC2 한 대를 구성한다.

다만 AI 기능을 위해 별도의 AI Server가 필요하다. V1에서는 AI Server를 별도 EC2로 분리하지 않고 기존 Application EC2에서 Docker Container로 실행한다.

V1의 AI Server는 FastAPI 기반으로 구성하며, AI 모델 자체를 EC2에 배포하지 않는다. 외부 LLM 및 Embedding API를 호출하는 방식으로 동작한다.

또한 AI 상품 임베딩을 저장하고 검색하기 위해 PostgreSQL + pgvector를 추가한다. V1에서는 이 Database 역시 별도 RDS나 별도 EC2로 분리하지 않고 Application EC2에 함께 구성한다.

<a id="v1-final-architecture"></a>
## 아키텍처 최종

```yaml
사용자

↓

Route 53

↓

Elastic IP ── Default VPC / Public Subnet

↓

EC2 t3.medium (Paid Plan)

Security Group: 443 (+ 조건부 80, 22)

├─ Nginx (Host)

│ ├─ / → React/Vite 정적 파일

│ └─ /api → 127.0.0.1:8080

│

├─ Docker Compose

│ ├─ Spring Boot Backend

│ ├─ AI Server (FastAPI)

│ └─ Redis

│

├─ MySQL (Host Process)

│

└─ PostgreSQL (Host Process)

└─ pgvector

  └─ AI 상품 임베딩 저장 및 검색

```

V1에서는 AI Server가 별도 Repository에서 관리된다.

AI Server는 외부 LLM 및 Embedding API를 호출하고, PostgreSQL + pgvector를 이용하여 상품 임베딩을 저장·검색한다.

Backend는 AI Server의 API를 호출하여 AI 기능을 사용한다.

<a id="v1-summary"></a>
## 한 장 요약

| 항목 | V1 결정 |
| --- | --- |
| 클라우드 | AWS Paid Plan |
| 컴퓨팅 | t3.medium × 1 |
| 네트워크 | Default VPC + Public Subnet + Elastic IP |
| DNS | Route 53 |
| 진입점 | Host Nginx :443 |
| Frontend | React/Vite dist를 Nginx에서 제공 |
| Backend | Spring Boot Docker Container |
| AI Server | FastAPI Docker Container |
| Cache | Redis Docker Container |
| 일반 DB | MySQL Host Process |
| AI DB | PostgreSQL Host Process + pgvector |
| AI 모델 | 외부 LLM / Embedding API |
| AI Repository | Backend와 별도 Repository |
| 배포 | Backend / AI 각각 별도 CI/CD |
| Secret | 환경변수 및 GitHub Actions Secrets |
| 재시작 | Compose restart: unless-stopped |
| 공개 포트 | 443, 필요 시 80, 관리자 접속 시 22 |
| 내부 포트 | Backend 8080, AI Server 별도 내부 포트, Redis 6379, MySQL 3306, PostgreSQL 5432 |

<a id="v1-ec2"></a>
## **EC2**

기준은 **적은 비용으로 빠른 배포**다. 가장 먼저 줄이는 것은 EC2 대수다.

| 구조 | 구성 | 비용 | 운영 복잡도 | 장애 영향 범위 | DB 자원 분리 | AI Server 분리 | V1 적합성 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **1안** | FE + Backend + AI Server + Redis + MySQL + PostgreSQL + pgvector를 EC2 1대에 구성 | 가장 낮음 | 가장 낮음 | 가장 큼 | 없음 | 없음 | 높음 |
| **2안** | FE + Backend + AI Server + Redis + MySQL을 EC2 1대, PostgreSQL + pgvector를 별도 EC2에 구성 | 중간 | 중간 | 중간 | PostgreSQL만 분리 | 없음 | 중간 |
| **3안** | Backend + Redis + MySQL + PostgreSQL + pgvector를 EC2 1대, AI Server를 별도 EC2에 구성 | 중간 | 중간 | 중간 | 없음 | AI Server 분리 | 중간 |
| **4안** | FE는 S3 + CloudFront, 나머지는 EC2 1대 | 추가 Resource 발생 | 낮음~중간 | 낮음~중간 | 없음 | 없음 | 높음 |

### 1안 - 채택

```yaml
EC2

├─ Nginx

│ └─ React / Vite 정적 파일

│

├─ Backend

├─ AI Server

├─ Redis

├─ MySQL

└─ PostgreSQL + pgvector
```

- 장점
    - EC2 한 대에 모든 구성요소를 배치하므로 비용과 운영 대상이 최소화된다. Frontend와 Backend를 동일 Origin으로 제공할 수 있어 CORS 및 Cookie 설정도 단순하다.
    - Backend와 AI Server도 동일 EC2에서 운영하므로 별도 서버 간 네트워크 구성을 추가하지 않아도 된다.
    - MySQL과 PostgreSQL + pgvector를 별도 서버로 관리하지 않아도 되므로 V1의 초기 운영 복잡도를 낮출 수 있다.
    - V1의 예상 일반 Peak Traffic이 약 0.16 RPS로 낮기 때문에 여러 서버를 선제적으로 구성하기보다 단일 EC2에서 시작한다.
- 단점
    - EC2 한 대에 모든 구성요소가 함께 존재하므로 EC2 장애가 발생하면 Frontend, Backend, AI Server, Redis, MySQL, PostgreSQL + pgvector가 함께 영향을 받는다.
    - 또한 Spring Boot, FastAPI, Redis, MySQL, PostgreSQL이 CPU·Memory·Disk 등의 호스트 자원을 공유한다.
    - 특히 AI Server의 처리량이 증가하면 Backend와 Database가 사용할 수 있는 Resource가 감소할 수 있다.
- 적합성
    - V1의 목표가 최소 비용과 낮은 운영 복잡도인 만큼, 장애 영향 범위가 크다는 한계를 감수하고 단일 EC2 구성을 채택한다.

### **2안 - DB만 분리**

- 장점
    - DB의 CPU·메모리·디스크 자원을 애플리케이션과 분리할 수 있다.
    - 애플리케이션 EC2의 재배포나 장애가 발생하더라도 DB EC2의 프로세스에는 직접적인 영향을 주지 않는다.
- 단점
    - DB용 EC2와 EBS, Security Group, 모니터링 및 네트워크 설정 등 관리 대상이 증가한다.
    - 또한 V1의 0.16 RPS 규모에서는 애플리케이션과 DB의 자원 공유를 해소하기 위해 반드시 DB를 분리해야 한다는 근거가 부족하다.

### **3안 - Frontend를 S3로 분리**

실서비스에서는 S3에 저장한 정적 파일을 CloudFront를 통해 제공하는 구성을 고려할 수 있다.

- 장점
    - Frontend와 Backend의 배포를 분리할 수 있으며, Frontend 정적 파일을 애플리케이션 EC2 외부에서 관리할 수 있다.
    - EC2 장애가 발생하더라도 Frontend 정적 리소스 자체는 별도로 제공할 수 있으며, 이후 CDN 및 캐시 구성을 확장하기도 쉽다.
- 단점
    - S3 및 CloudFront 등 추가 Resource가 필요할 수 있다. Frontend와 Backend의 Origin이 분리되면 CORS와 Cookie 설정 등 추가 구성이 필요하다.
    - 또한 Need U의 핵심 기능은 Backend API에 의존하므로 Backend 장애가 발생하면 Frontend 정적 파일이 정상적으로 제공되더라도 실제 서비스 기능의 사용에는 제한이 생긴다.

따라서 V1에서는 Frontend를 별도로 분리하기보다 단일 EC2에서 함께 운영하여 구조를 단순하게 유지한다.

## **1안을 고른 이유**

## 용량 - Paid Plan + t3.medium

프리티어 또는 1GB 수준의 인스턴스에 FE·Backend·AI Server·Nginx·Redis·MySQL·PostgreSQL을 함께 구성하면 메모리 여유가 부족할 수 있다.

따라서 V1은 서비스 제한이 없는 Paid Plan을 사용하고, Application EC2 한 대를 t3.medium으로 구성한다.

t3.medium은 2 vCPU, 4 GiB RAM을 제공한다.


| 구성 | 총 vCPU | 총 RAM |
| --- | --- | --- |
| t3.medium 1대 | 2 | 4 GiB |

t3.medium은 V1의 확정된 성능 요구사항을 만족한다고 보장하는 값이 아니라 초기 Resource Budget을 위한 기준이다.

특히 MySQL과 PostgreSQL + pgvector는 모두 Host Process로 실행되므로 Docker Container처럼 단순한 Memory Limit을 각각 지정하지 않는다. 따라서 실제 운영에서는 EC2 전체 Memory, MySQL Memory 사용량, PostgreSQL Memory 사용량, Disk I/O를 함께 확인한다.

4 GiB에서 자원 여유가 부족한 경우에는 먼저 실제 병목이 어느 구성요소에서 발생했는지 확인하고, 필요하면 t3.large 등으로 Scale-Up한다.

### Backend Memory Limit

총 RAM - 약 4096MB

Backend - 최대 1536MB

Redis - 최대 256MB

Container 최대 합계 = 1792MB

나머지 약 2304MB

→ MySQL

→ PostgreSQL + pgvector

→ OS / Docker / Nginx

→ File Cache

1536MB는 공식 권장값이 아니라 Need U V1의 초기 Resource Budget이다.

Backend와 Redis가 전체 Memory의 절반 이하만 사용하도록 제한하고, 나머지 메모리를 MySQL, PostgreSQL, OS 및 File Cache에 남긴다.

다만 MySQL과 PostgreSQL의 실제 Memory 사용량은 설정과 데이터 규모에 따라 달라지므로 운영 이후 실제 사용량을 확인하여 조정한다.

## Frontend를 S3로 빼지 않는 이유

성능 이득이 없다. Peak 0.16 RPS에서 HTML/CSS/JS를 Nginx가 제공하는 부하는 의미 있는 수준이 되기 어렵다.

S3+CloudFront를 붙이면 FE 배포가 분리되는 장점은 있지만, V1에서는 별도의 Resource와 배포 구성을 추가할 필요가 없다.

Need U의 핵심 기능인 친구 조회, AI 대화, 선물 추천, 익명 채팅, 알림, 캘린더는 모두 Backend에 의존한다. FE만 분리해서 EC2 장애 시 정적 화면을 남기는 것이 V1의 핵심 요구사항은 아니다.

따라서 V1에서는 FE와 Backend를 동일 Origin에서 Nginx가 함께 제공한다.

## DB를 별도 EC2로 빼지 않는 이유

```yaml
EC2

├─ Nginx

├─ Frontend

├─ Backend

├─ AI Server

├─ Redis

├─ MySQL

└─ PostgreSQL + pgvector
```

V1 Peak Traffic은 약 0.16 RPS이므로 Database 성능 때문에 서버를 나눠야 할 단계라고 판단하지 않는다.

MySQL과 PostgreSQL + pgvector를 각각 별도 서버로 분리하면 EC2 비용뿐 아니라 Security Group, 네트워크, 모니터링 등 관리 대상이 증가한다.

V1 목표는 고가용성보다 빠른 배포, 낮은 비용, 낮은 운영 복잡도다.

따라서 두 Database를 동일 EC2에 두고 시작한다.

MySQL은 일반 서비스 데이터를 저장한다.

PostgreSQL + pgvector는 AI 상품 임베딩 데이터를 저장하고 검색한다.

두 Database의 부하가 증가하더라도 먼저 실제 CPU, Memory, Disk I/O, Query 성능, Vector Search 성능을 확인한다.

이후 특정 Database가 병목으로 확인되면 해당 Database부터 별도 EC2 또는 RDS로 분리한다.

### DB 데이터 보호

DB 데이터는 별도 EBS에 저장한다.

- Snapshot + 논리 백업
- DB 포트 외부 비공개
- MySQL Memory 및 Disk 모니터링
- PostgreSQL Memory 및 Disk 모니터링
- PostgreSQL + pgvector 검색 성능 모니터링

<a id="v1-redis"></a>
## Redis를 쓰는 이유

Need U에는 짧게만 살아 있으면 되는 상태가 많다.

- AI 대화 진행
- 분석 진행
- 로그인 세션
- 임시 인증
- Rate Limit
- TTL 데이터
- 중복 요청 방지

전부 DB에 넣으면 불필요한 읽기·쓰기와 정리 작업이 늘어난다. Redis는 빠르게 넣고 TTL로 만료시킨다.

볼륨은 두지 않는다. Redis에게 휘발은 정상이다. 재시작되며 캐시가 비면 다시 채운다.

영구 데이터는 Database에 저장한다.

- 사용자
- 친구 관계
- 사용자 취향
- 상품 원본 정보
- AI 상품 임베딩은 PostgreSQL + pgvector

AI 상품 임베딩은 PostgreSQL + pgvector에 저장한다.

<a id="v1-pgvector"></a>
## PostgreSQL + pgvector를 사용하는 이유

AI 기능에서는 상품의 설명이나 추천 대상 정보를 Embedding Vector로 변환하여 저장하고, 사용자의 취향과 유사한 상품을 검색할 필요가 있다.

PostgreSQL은 일반적인 정형 데이터를 저장하는 Database이고, pgvector는 PostgreSQL에서 Vector 데이터를 저장하고 유사도 검색을 수행할 수 있도록 하는 Extension이다.

따라서 별도의 Vector DB 제품을 추가하지 않고 PostgreSQL + pgvector를 사용한다.

V1에서는 상품 데이터 규모와 Traffic이 작기 때문에 PostgreSQL을 별도 RDS나 별도 EC2로 분리하지 않고 Application EC2의 Host Process로 운영한다.

구조는 다음과 같다.

```yaml
AI Server

↓

상품 Embedding 생성

↓

PostgreSQL + pgvector

↓

Vector Similarity Search

↓

상품 ID / 추천 정보

↓

Backend

↓

MySQL의 상품 정보와 결합

↓

사용자에게 추천 상품 제공
```

PostgreSQL + pgvector에는 AI 검색에 필요한 Vector 데이터를 저장하고, 서비스의 일반적인 상품 정보는 MySQL에 저장한다.

이를 통해 AI 검색용 데이터와 서비스의 정형 데이터를 역할에 따라 구분하면서도 V1에서는 서버를 추가하지 않는다.

<a id="v1-ai-server"></a>
## AI Server

### 역할

V1에서도 AI Server는 별도의 애플리케이션으로 운영한다.

AI Server는 FastAPI 기반으로 구성하고 AI Repository에서 별도로 관리한다.

구조는 다음과 같다.

```yaml
Backend 
↓
AI Server (FastAPI)
   ├─ 외부 LLM API
   ├─ 외부 Embedding API
   └─ PostgreSQL + pgvector
```
AI Server는 AI 관련 API를 제공하고 Backend는 해당 API를 호출한다.

V1에서는 AI 모델 자체를 EC2에 배포하지 않는다.

외부 LLM 및 Embedding API를 사용한다.

따라서 GPU 서버나 vLLM 실행 환경은 V1에 포함하지 않는다.

### V1 AI Server 실행 방식

AI Server는 Backend와 마찬가지로 Docker Container로 실행한다.

```yaml
EC2 
Docker Compose 
├─ Backend 
├─ AI Server 
└─ Redis

```

AI Server는 별도 EC2가 아니라 기존 Application EC2에서 실행한다.

AI Server의 Container가 외부 AI API와 PostgreSQL + pgvector에 접근한다.


<a id="v1-nginx"></a>
## Nginx를 쓰는 이유

사용자를 Spring, AI Server, Redis, Database에 직접 보내지 않는다.

외부 요청은 Nginx 하나를 통해 들어온다.

needu.com → React/Vite 정적 파일

/api → Spring Boot

AI Server의 API는 외부에 직접 공개하지 않는다.

Backend가 내부 네트워크를 통해 AI Server를 호출한다.

HTTPS와 인증서를 Nginx에서 처리한다.

8080, AI Server Port, 6379, 3306, 5432를 외부에 공개하지 않는다.

사용자는 Nginx :443까지만 본다.

<a id="v1-security-group"></a>
## 보안 그룹

Security Group은 EC2 ENI를 드나드는 트래픽을 관리한다.

같은 EC2 내부의 Nginx → Backend, Backend → AI Server, Backend → Redis, Backend → MySQL, AI Server → PostgreSQL 등의 통신은 EC2 내부 통신이므로 외부 Inbound Rule로 관리하지 않는다.

### Inbound

| Port | Protocol | Source | 사용 | 이유 |
| --- | --- | --- | --- | --- |
| 443 | TCP | 0.0.0.0/0 | 허용 | HTTPS. FE + /api |
| 80 | TCP | 0.0.0.0/0 | 조건부 | HTTP → HTTPS Redirect |
| 22 | TCP | - | 미사용 | SSM Session Manager 사용 |

8080 /  AI Server Port / 6379 / 3306 / 5432는 외부에 공개하지 않는다.

- 8080: Backend 내부 포트
- AI Server Port: FastAPI 내부 Port
- 6379: Redis
- 3306: MySQL
- 5432: PostgreSQL

사용자는 Nginx :443으로만 접근한다.

## Outbound

V1은 기본 Outbound 허용을 사용한다.

Backend가 다음 외부 서비스에 접근해야 하기 때문이다.

- Kakao OAuth / API
- 외부 LLM API
- 상품 관련 외부 API

PostgreSQL + pgvector와 Redis는 EC2 내부에서 접근한다.

<a id="v1-containers"></a>
## 컨테이너

배포 일관성과 서비스 분리를 위해 플랫폼은 Docker + Compose를 사용한다.

### 무엇을 컨테이너로 하고, 무엇을 Host에 두는가

```yaml
Application EC2 1대

├─ Nginx (Host)

│ └─ FE 정적 파일 + /api 프록시

│

├─ Spring Boot (Docker)

│

├─ AI Server (Docker)

│

├─ Redis (Docker)

│

├─ MySQL (Host Process)

│ └─ Data Directory → EBS

│

└─ PostgreSQL (Host Process)

└─ pgvector

```

FE는 Container 대상이 아니다.

빌드 산출물(dist)을 Nginx root 디렉터리에 배치한다.

Backend와 AI Server와 Redis는 Docker Compose로 관리한다.

Database는 Compose 밖의 Host Process로 관리한다.

MySQL과 PostgreSQL은 영구 데이터를 저장하기 때문에 Database Process와 Application Container의 배포 수명주기를 분리한다.

## Compose가 관리하는 것 / 안 하는 것

| 구성요소 | Compose 관리 | 비고 |
| --- | --- | --- |
| Spring Boot (Backend) | O | network_mode: host, mem_limit: 1536m, restart: unless-stopped |
| AI Server | O | FastAPI Container |
| Redis | O | network_mode: host, mem_limit: 256m, 볼륨 없음 |
| Nginx | X | Host에 직접 설치 |
| MySQL | X | Host Process, 데이터는 EBS |
| PostgreSQL + pgvector | X | Host Process, 데이터는 EBS |
| Frontend | X | dist를 Nginx root에 배치 |

즉 compose.yml의 관리 범위는 재배포 때 교체해도 되는 Backend, AI Server, Redis로 한정한다.

Nginx는 HTTPS 진입점이고 Database는 영구 데이터 저장소이므로 Compose 수명주기와 분리한다.

## Backend Container 환경변수

MySQL은 EC2 Host에서 실행되므로 localhost로 접근한다.

PostgreSQL도 EC2 Host에서 실행되므로 localhost로 접근한다.

Redis 역시 Host Network를 사용하므로 localhost로 접근한다.

예:

```yaml
SPRING_DATASOURCE_URL

→ jdbc:mysql://localhost:3306/${DB_NAME}

AI Database Connection

→ jdbc:postgresql://localhost:5432/${AI_DB_NAME}

Redis

→ localhost:6379
```

Host Network를 사용하기 때문에 Backend에서 세 구성요소를 모두 localhost로 접근할 수 있다.

<a id="resource-budget"></a>
## Backend Resource Budget

총 RAM

≈ 4096MB

Backend

≤ 1536MB

Redis

≤ 256MB

MySQL + PostgreSQL + OS + Nginx + Docker + File Cache

≈ 나머지 자원

1536MB와 256MB는 공식 권장값이 아니라 V1의 초기 Resource Budget이다.

특히 PostgreSQL + pgvector가 추가되면서 Database가 사용하는 Memory와 Disk I/O가 증가할 수 있으므로, V1에서는 EC2 전체 Resource 사용량을 함께 모니터링한다.

운영 중 Memory 부족이나 Disk I/O 병목이 확인되면:

1. 설정 및 Query 최적화
2. EC2 Scale-Up
3. 특정 Database 분리
4. 필요 시 RDS 도입

순으로 검토한다.

## 데이터가 컨테이너 재생성에도 안 사라지게

Backend, AI Server, Redis Container는 새 Image로 언제든 교체한다.

Database는 애초에 Container가 아니라 Host Process이므로 이 수명주기 밖에 있다.

MySQL과 PostgreSQL의 데이터 디렉터리는 EBS에 저장한다.

Backend 또는 AI Server가 재배포되거나 Compose가 재시작되어도 Database Process와 데이터에는 직접적인 영향을 주지 않는다.

Redis는 반대로 영속 Volume을 사용하지 않는다.

Redis에 저장되는 데이터는 Cache와 TTL 기반 임시 상태이므로 Container 재생성에 따른 초기화를 허용한다.

## V1 인프라 선택 배경 및 최종 판단

Need U V1의 인프라는 카카오 로그인부터 AI 대화, 선물 추천, 외부 상품 페이지 이동까지의 핵심 사용자 흐름을 제공하면서 초기 운영 비용과 관리 복잡도를 최소화하는 것을 기준으로 설계한다.

VPC 분리, ALB, S3 + CloudFront, 별도 DB EC2, RDS, ElastiCache와 같은 구성은 가용성이나 확장성 측면에서는 장점이 있다.

그러나 V1은 예상 MAU 약 1,000명, DAU 약 80~140명, 일반 Peak Traffic 약 0.16 RPS 수준으로 가정하고 있다.

AI 기능을 위해 AI Server와 PostgreSQL + pgvector가 추가되지만, AI Server는 외부 AI API를 호출하고 V1에서는 별도 GPU 서버를 운영하지 않는다.

따라서 AI Server는 기존 Application EC2의 Docker Compose에 포함하고, PostgreSQL + pgvector는 Application EC2의 Host Process로 구성한다.

V1에서는 현재 규모에서 필요한 구성만 적용하고 실제 운영 데이터를 확보한 뒤 필요한 부분부터 단계적으로 확장한다.


## V1 최종 구조

```yaml
사용자

│ HTTPS

▼

Route 53

│

▼

Elastic IP

│

▼

EC2 t3.medium

├─ Nginx (Host)

│ ├─ / → React/Vite dist

│ └─ /api → Backend

│

├─ Docker Compose

│ ├─ Spring Boot Backend

│ ├─ AI Server (FastAPI)

│ └─ Redis

│

├─ MySQL (Host Process)

│ └─ Data Directory → EBS

│

└─ PostgreSQL (Host Process)

└─ pgvector
```

Frontend는 Docker Container로 실행하지 않고 React/Vite의 dist를 Host Nginx에서 제공한다.

Backend와 AI Server와 Redis는 Docker Compose로 관리한다.

Backend와 AI Server는 각각 별도 GitHub Repository에서 관리한다.

Backend와 AI Server는 각각 CI를 수행하고 Docker Image를 ECR에 저장한다.

Production 배포는 V1에서는 수동으로 수행한다.

MySQL은 Docker Compose에 포함하지 않고 EC2 Host Process로 실행한다.

PostgreSQL 역시 Docker Compose에 포함하지 않고 EC2 Host Process로 실행한다.

pgvector Extension을 활성화하여 AI 상품 Embedding을 저장하고 Vector Search를 수행한다.

AI Server는 V1에서 외부 LLM 및 Embedding API를 호출한다.

<a id="v1-not-used"></a>
## V1에서 적용하지 않는 구성

| 구성 | V1 미적용 이유 | 향후 검토 시점 |
| --- | --- | --- |
| Custom VPC / Private Subnet | 단일 EC2 구조에서 추가 Network 관리 복잡도 대비 효과가 작음 | Server 또는 DB 분리 시 |
| ALB | Application Server가 1대이므로 Traffic 분산 대상이 없음 | Backend Scale-out 시 |
| S3 + CloudFront | Frontend 규모가 작고 Host Nginx에서 정적 파일 제공 가능 | 정적 Traffic 및 글로벌 배포 요구 증가 시 |
| 별도 DB EC2 | 초기 Traffic 대비 Instance와 운영 대상 증가 | DB Resource 경쟁 또는 가용성 요구 증가 시 |
| RDS | V1에서는 Host PostgreSQL + MySQL로 단순하게 시작 | DB 안정성, Backup, Failover 요구 증가 시 |
| 별도 Vector DB | PostgreSQL + pgvector로 AI Vector Search 요구사항을 처리할 수 있음 | Vector 데이터 규모 또는 검색 부하 증가 시 |
| ElastiCache | Redis 사용량이 작고 단일 Container로 충분 | Redis 부하 및 중요도 증가 시 |
| 별도 AI EC2 | V1에서는 AI Server의 Traffic과 처리량이 낮고 기존 Application EC2에서 실행 가능 | AI 처리량 증가 또는 Resource 경쟁 발생 시 | 
| GPU Server / vLLM | V1에서는 외부 LLM API 사용 | 자체 모델 운영 필요 시 | 
| ECS / Kubernetes | 단일 EC2에서 Container Orchestration의 이점이 작음 | 여러 Host에 Workload를 분산할 때 |
| Blue-Green / Rolling | 낮은 Traffic에서 무중단 배포 복잡도 대비 효과가 작음 | 배포 Downtime 영향 증가 시 |

즉 V1의 목표는 처음부터 장기 확장 구조를 완성하는 것이 아니라, 현재 예상 사용자와 Traffic 및 AI 기능을 안정적으로 처리하면서 실제 운영 데이터를 확보할 수 있는 환경을 만드는 것이다.

출시 이후에는 예상치가 아니라 실제 MAU / WAU / DAU, Peak RPS, CPU·Memory·Disk I/O 사용량, MySQL Query 성능, PostgreSQL + pgvector 검색 성능, 장애 발생 빈도, 배포 빈도를 기준으로 V2 인프라 확장 여부를 결정한다.

<a id="v1-limitations"></a>
## 현재 구조의 한계 및 V2 확장 기준

현재 구조는 V1 규모에서 운영 비용과 복잡도를 낮출 수 있다는 장점이 있지만, 단일 EC2에 주요 구성요소가 집중되어 있다는 한계를 가지고 시작한다.

따라서 단순히 “현재 구조로 충분하다”라고 보는 것이 아니라, 어떤 위험을 감수하고 있는지와 어떤 조건에서 구조를 변경할 것인지를 함께 정의한다.

## 1. 단일 EC2가 전체 서비스의 SPOF이다

현재 Frontend, Backend, Redis, MySQL, PostgreSQL + pgvector, Nginx가 하나의 EC2에서 동작한다.

```yaml
EC2 장애

↓

Nginx 중단

↓

Backend 중단

↓

AI Server 중단

↓

Redis 중단

↓

MySQL 접근 불가

↓

PostgreSQL + pgvector 접근 불가

↓

전체 서비스 장애
```

Container 하나의 장애는 Docker Restart Policy로 일부 대응할 수 있지만, EC2 Instance 또는 해당 Availability Zone 자체에 장애가 발생하면 서비스 전체가 영향을 받는다.

V1에서는 낮은 Traffic과 초기 운영 비용을 고려하여 이 위험을 감수한다.

### V2 재검토 기준

- MAU / DAU 증가로 장애 시 영향을 받는 사용자 수가 커진 경우
- 실제 EC2 장애 또는 장시간 서비스 중단이 발생한 경우
- 서비스 가용성 목표를 별도로 관리해야 하는 경우
- AI Server Resource가 Backend 성능에 영향을 주는 경우

이 시점에는 Application Server 다중화 + ALB + Multi-AZ 구조를 검토한다.

## 2. Docker Compose는 Host 장애까지 복구하지 못한다

Backend와 Redis에는 restart: unless-stopped를 적용한다.

```yaml
Container Process 장애

↓

Docker Restart Policy

↓

Container 재실행
```

따라서 Backend 또는 Redis Process가 비정상 종료되면 자동으로 다시 실행할 수 있다.

하지만 EC2 자체가 중단되면 Docker Compose도 함께 동작하지 않으므로 새로운 Instance를 자동으로 생성하거나 다른 Host로 Workload를 이동하지 못한다.

또한 MySQL과 PostgreSQL + pgvector도 동일한 EC2에 있기 때문에 Host 장애가 발생하면 Database까지 함께 영향을 받는다.

즉 Docker Compose는 Container 수준의 실행 관리 도구이지 여러 Host를 관리하는 Orchestrator가 아니다.

### V2 재검토 기준

- Backend를 여러 EC2에 분산해야 하는 경우
- AI Server를 여러 Host에 분산해야 하는 경우
- Instance 장애 시 자동 재배치가 필요한 경우
- 배포 대상 Container 수가 증가하여 단일 Compose 관리가 복잡해지는 경우
- Database와 Application을 별도 Host로 분리해야 하는 경우

이 시점에는 ECS 등의 Container Orchestration 환경을 검토한다.

## 3. Application과 Database가 동일한 EC2 Resource를 공유한다

MySQL과 PostgreSQL + pgvector는 Docker Compose 밖의 Host Process로 운영하므로 Backend와 AI Server Container 재배포와는 분리되어 있다.

하지만 Application과 Database가 동일한 EC2의 CPU, Memory, Disk I/O, Network Resource를 공유한다.

```yaml
사용자 Request 증가

↓

Spring Boot 처리 증가

↓

AI Server 처리 증가

↓

MySQL Query 증가

↓

PostgreSQL + pgvector 검색 증가

↓

Redis 접근 증가

↓

동일 EC2 Resource 경쟁
```

특히 AI 기능 사용량이 증가하여 PostgreSQL + pgvector의 Vector Search 부하가 증가하면 Backend와 MySQL이 사용할 수 있는 CPU·Memory·Disk I/O가 감소할 수 있다.

또한 AI Server의 외부 API 호출 및 응답 처리량이 증가하면 Backend와 동일한 Host Resource를 사용하게 된다.


### V2 재검토 기준

- CPU 또는 Memory 사용률이 지속적으로 높은 경우
- MySQL Disk I/O가 Application 성능에 영향을 주는 경우
- PostgreSQL + pgvector 검색 시간이 증가하는 경우
- Vector Search 부하가 일반 API 성능에 영향을 주는 경우
- AI Server Resource 사용량이 Backend 성능에 영향을 주는 경우
- DB Connection 수 또는 Query 처리량이 크게 증가하는 경우
- Database 장애가 서비스 전체 장애로 이어지는 위험을 줄여야 하는 경우

이 경우 실제 병목이 발생한 Database부터 Application EC2에서 분리하고, 필요에 따라 별도 EC2 또는 RDS 도입을 검토한다.

## 4. Nginx가 단일 진입점이다

현재 모든 외부 요청은 EC2 Host의 Nginx를 통해 들어온다.

```yaml
User

↓

HTTPS :443

↓

Nginx

├─ / → Frontend

└─ /api → Backend
```

따라서 Nginx Process 또는 EC2 자체에 문제가 발생하면 Frontend 접근과 Backend API 요청이 모두 불가능해진다.

다만 V1에서는 Application Server가 한 대이므로 ALB를 추가하더라도 실제로 Traffic을 분산할 대상이 없다.

### V2 재검토 기준

- Backend를 2대 이상으로 Scale-out하는 경우
- AI Server를 여러 Instance로 확장해야 하는 경우
- 단일 진입점 장애를 허용하기 어려워지는 경우
- Traffic 분산 및 Health Check 기반 Routing이 필요한 경우

이 시점에는 ALB를 외부 진입점으로 두고 여러 Backend Instance로 Traffic을 분산하는 구조를 검토한다.

## 5. Redis는 단일 Container이며 Persistence를 사용하지 않는다

Redis는 다음과 같은 임시 데이터를 처리한다.

- 반복 조회 데이터 Cache
- AI 요청 Rate Limit
- 중복 요청 방지
- AI 분석 진행 상태
- TTL 기반 임시 데이터

Redis에는 영속 Volume을 사용하지 않기 때문에 Container가 재생성되면 Cache와 임시 상태가 초기화될 수 있다.

다만 영구 데이터는 Database에 저장하므로 Redis 장애가 핵심 사용자 데이터의 영구 손실로 이어지지 않도록 한다.

### V2 재검토 기준

- Redis 사용량 또는 Memory 사용량이 크게 증가한 경우
- Redis 장애가 핵심 기능의 장시간 중단으로 이어지는 경우
- 여러 Backend 또는 AI Server Instance가 동일한 Redis를 안정적으로 사용해야 하는 경우

이 시점에는 ElastiCache 등의 Managed Redis 도입을 검토한다.

## 6. 배포 과정에서 짧은 Downtime이 발생한다

V1에서는 Backend Instance를 하나만 실행하고 Recreate 방식으로 배포한다.

### Backend

```yaml
기존 Backend 종료

↓

신규 Backend 실행

↓

Health Check

↓

서비스 재개
```

### AI Server

```yaml
기존 AI Server 종료

↓

신규 AI Server 실행

↓

Health Check

↓

서비스 재개
```

따라서 Container 교체 과정에서 Backend 또는 AI 기능을 일시적으로 사용할 수 없을 수 있다.

현재 일반 Peak Traffic은 약 0.16 RPS이며 사용자 활동이 적은 새벽에 계획 배포를 진행하므로 V1에서는 이 정도의 Downtime을 허용한다.


### V2 재검토 기준

- 배포 시간에도 지속적인 사용자 Traffic이 발생하는 경우
- AI 기능의 배포 Downtime으로 실제 사용자 오류가 반복적으로 발생하는 경우
- 배포 Downtime으로 실제 사용자 오류가 반복적으로 발생하는 경우
- 배포 빈도가 크게 증가하는 경우

이 시점에는 Blue-Green 또는 Rolling Deployment 등의 무중단 배포 전략을 검토한다.

## 7. Server 및 Database 장애에 대한 자동 복구 범위가 제한적이다

현재 자동화는 다음 범위에 집중한다.

```yaml
CI 검증

↓

동일 Artifact 생성

↓

Production 배포

↓

Health Check

↓

실패 시 이전 버전 Rollback
```

Application 배포 실패에는 이전 Backend Image를 이용한 Rollback으로 대응할 수 있다.

그러나 다음 항목은 V1에서 자동화하지 않는다.

- EC2 장애 시 자동 Instance 생성
- Database Failover
- Database Schema 자동 Rollback
- PostgreSQL Failover
- Multi-AZ 전환
- Error Rate 기반 자동 Rollback
- Secret 자동 Rotation
- AI Model 자동 Rollback

V1에서는 작은 팀이 관리 가능한 수준으로 운영 자동화 범위를 제한하고, 반복적으로 문제가 발생하는 운영 작업부터 자동화를 확대한다.

## 8. Monitoring과 장애 판단이 초기 수준이다

V1에서는 다음 지표를 중심으로 상태를 확인한다.

- EC2 CPU
- EC2 Memory
- Disk 사용량
- Backend Health Check
- Application Log
- HTTP Error
- Redis Memory 사용량
- MySQL 상태 및 Disk I/O
- PostgreSQL 상태 및 Disk I/O
- PostgreSQL + pgvector 검색 Latency
- AI Server API Latency
- 외부 AI API 호출 실패율

복잡한 Distributed Tracing, APM, Error Rate 기반 자동 Rollback은 적용하지 않는다.

따라서 장애 발생 시 일부 원인 분석은 담당자의 수동 확인이 필요하다.

### V2 재검토 기준

- 장애 원인을 찾는 시간이 반복적으로 길어지는 경우
- 여러 Server로 구성요소가 분리되는 경우
- API별 Latency, Error Rate 추적이 중요해지는 경우
- AI Vector Search와 일반 API 성능의 상관관계를 확인해야 하는 경우
- AI Server와 GPU Endpoint의 성능을 별도로 추적해야 하는 경우

이 시점에는 APM, Trace, Dashboard, 추가 Alarm 등의 Observability 구성을 검토한다.

## 9. ECR 및 IAM 운영 정책이 초기 수준이다

Backend Docker Image는 Private Amazon ECR에 저장하고 Git Commit SHA로 버전을 관리한다.

Backend Docker Image와 AI Server Docker Image는 Private Amazon ECR에 저장하고 Git Commit SHA로 버전을 관리한다.

V1에서는 Cloud 담당 인원이 적기 때문에 GitHub Actions OIDC와 EC2 Instance Role 등 필요한 IAM Role을 최소 권한으로 구성하는 데 집중한다.

Backend와 AI Repository는 별도로 관리하되 Production 배포에 필요한 AWS 권한은 최소화한다.

AI Server가 외부 AI API를 호출하기 위한 Secret은 Docker Image에 포함하지 않는다.

V2에서 GPU Endpoint가 도입되는 경우에도 GPU 서버 접근에 필요한 Credential과 API Key는 별도로 관리한다.

### V2 재검토 기준

- 개발 및 운영 인원이 증가하는 경우
- 외부 협업자가 AWS Resource에 접근해야 하는 경우
- Production 권한을 더 세밀하게 분리해야 하는 경우
- AI Database를 별도 Infrastructure로 분리하는 경우
- AI Server 또는 GPU Endpoint를 별도 Infrastructure로 분리하는 경우

## V1 최종 판단

V1은 단일 EC2 + Docker Compose를 중심으로 구성한다.

최종 구조는 다음과 같다.

```yaml
EC2 t3.medium 
├─ Nginx (Host) 
│ └─ React/Vite dist + /api Proxy 
├─ Docker Compose 
│    ├─ Spring Boot Backend 
│    ├─ AI Server (FastAPI) 
│    └─ Redis 
├─ MySQL (Host Process) 
│ └─ EBS 
└─ PostgreSQL (Host Process) 
    └─ pgvector
```

AI Server는 Backend와 별도 Repository에서 관리하며 별도의 CI/CD Pipeline을 구성한다.

V1에서는 AI 모델 자체를 운영하지 않고 외부 LLM 및 Embedding API를 사용한다.

PostgreSQL + pgvector는 AI 상품 Embedding을 저장하고 Vector Search를 수행한다.

V1에서는 AI Server와 Database를 별도 EC2로 분리하지 않는다.

이 구조의 핵심적인 한계는 모든 구성요소가 하나의 EC2 Resource와 Host 장애에 종속된다는 것이다.

그러나 V1에서는 약 0.16 RPS의 낮은 Traffic과 초기 운영 비용 및 관리 복잡도를 고려하여 이를 허용한다.

출시 이후에는 예상치가 아니라 실제 MAU / WAU / DAU, Peak RPS, CPU·Memory·Disk I/O 사용량, MySQL Query 성능, PostgreSQL + pgvector 검색 성능, AI Server API Latency, 외부 AI API 오류율, 장애 발생 빈도, 배포 빈도를 기준으로 V2 인프라 확장 여부를 결정한다.

V2에서는 실제 병목이 확인된 구성요소부터 분리한다.

- Backend Traffic 증가 → Application Scale-out + ALB

- AI Server 처리량 증가 → AI Server Scale-out 또는 별도 실행 환경

- PostgreSQL + pgvector 부하 증가 → Database 분리 또는 RDS 검토

- Redis 부하 증가 → Managed Redis 검토

- AI 모델 자체 운영 필요 → GPU Endpoint 및 vLLM 검토

- 여러 Host의 Container 관리 필요 → ECS 등의 Orchestration 환경 검토

따라서 V1은 장기 확장 구조를 미리 완성하는 것이 아니라 실제 운영 데이터를 확보하고 V2의 확장 근거를 만드는 단계로 정의한다.
