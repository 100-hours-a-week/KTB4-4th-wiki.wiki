<details>
<summary><h1>Need U V1 — 초기 서비스 규모 정의</h1></summary>

Need U V1은 카테부 교육생, 지인, 디스콰이엇 홍보를 중심으로 초기 사용성을 검증하는 단계이다.

따라서 처음부터 대규모 트래픽을 전제로 하기보다, **낮은 비용과 운영 복잡도로 안정적으로 서비스를 출시할 수 있는 규모**를 기준으로 인프라를 설계한다.

아래 수치는 실제 운영 데이터가 아닌 **V1 인프라 설계를 위한 가정치**이며, 출시 이후 실제 MAU/WAU/DAU와 시간대별 RPS를 기준으로 조정한다.

<details>
<summary><h2>1. 예상 사용자</h2></summary>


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
    
   

</details>

<details>
<summary><h2>2. 예상 Peak Traffic</h2></summary>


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


</details>

<details>
<summary><h2>3. LLM 동시 대화</h2></summary>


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


</details>

<details>
<summary><h2>4. 서버 구성요소</h2></summary>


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
                  └─ External LLM API

EC2 t3.medium 1대
├─ Nginx (Host)
├─ Frontend `dist/` (Host 정적 파일)
├─ Docker Compose
│  ├─ Spring Boot
│  └─ Redis
└─ MySQL (Host Process)
   └─ 데이터 디렉터리 → EBS
```

### Backend

Spring Boot 기반 API 서버는 다음 기능을 담당한다.

- 카카오 로그인
- 사용자 및 친구 관리
- 생일 조회
- 취향 데이터 관리
- AI 요청
- 선물 추천 및 추천 결과 조회

Frontend는 Backend API를 통해 내부 데이터에 접근한다.

### Database

Need U에서 다음 데이터는 핵심 사용자 데이터이다.

- 친구 관계
- AI 대화 결과
- 취향 분석 결과
- 취향 태그
- 추천 결과

Application Container 재배포 시에도 데이터가 유지되어야 하므로 MySQL은 **Application EC2의 Host Process**로 실행하고, 데이터 디렉터리는 **별도 EBS에 마운트**한다. Backend·Redis의 Compose 재시작이나 이미지 교체와 DB 수명주기를 분리한다.

V1에서는 RDS를 사용하지 않고 단일 EC2의 Host MySQL을 사용하므로 자동 Failover 등의 기능은 없다. 초기 사용자 규모와 비용을 고려하여 해당 한계를 감수한다.

서비스 규모가 커지면 Managed DB 도입을 검토한다.

### Redis

대표 사용자 여정은 Read 약 16회, Write 약 5회로 조회 요청이 더 많다.

또한 동일한 친구 정보와 추천 결과가 짧은 시간에 반복 조회될 가능성이 있다.

따라서 Redis를 다음 용도로 사용한다.

- 반복 조회 데이터 캐싱
- AI 요청 Rate Limit
- 중복 요청 방지
- AI 분석 진행 상태 저장

단순 캐시만 필요했다면 Memcached도 가능하지만, Need U는 Rate Limit과 임시 상태 관리까지 필요하기 때문에 Redis를 선택한다.

V1에서는 ElastiCache를 사용하지 않고 Application EC2의 Docker Compose에서 Redis 공식 이미지를 실행한다.

### Nginx

Nginx는 외부 API 요청의 진입점으로 사용한다.

```
Internet
   ↓
HTTPS 443
   ↓
Nginx
   ↓
Spring Boot
```

Spring Boot Port를 직접 인터넷에 노출하지 않는다.

또한:

- 외부 요청: `443`
- Redis `6379`: 외부 차단
- DB Port: Application EC2에서만 접근

하도록 Security Group을 구성한다.

V1에는 Application Server가 한 대뿐이므로 ALB는 사용하지 않고, Application Server가 여러 대로 증가하는 시점에 다시 검토한다.

### 왜 AWS를 사용하는가

온프레미스는 자체 서버와 네트워크 장비를 직접 구매·운영해야 한다.

Need U V1에서는:

- 초기 하드웨어 구축 비용을 감당하기 어렵고
- 하드웨어 장애에 대응할 별도 인력이 없으며
- 서버 증설 시 장비 구매 및 설치 시간이 필요하고
- 폐쇄망 수준의 보안 요구사항도 없다.

따라서 온프레미스보다 Cloud가 적합하다고 판단한다.

AWS, GCP, Azure 모두 V1 요구사항을 구현할 수 있다.

Need U가 요구하는 주요 인프라는 다음과 같다.

- 한국 리전
- Linux VM
- Docker Compose
- Spring Boot + Redis
- HTTPS 443
- 고정 Endpoint
- 영속적인 DB Storage
- 카카오 OAuth Callback

GCP는 서울 리전 `asia-northeast3`, Azure는 `Korea Central`, AWS는 `ap-northeast-2`를 사용할 수 있다.

GCP의 경우 신규 사용자에게 `$300 / 90일` 크레딧이 제공되지만 Always Free `e2-micro`는 서울 리전에 적용되지 않는다.

- [Google Cloud Free Program](https://cloud.google.com/free)

Azure 일반 체험은 `$200 / 30일` 수준으로 V1 개발 기간과 거의 겹친다.

- [Azure Free](https://azure.microsoft.com/free)

AWS는 팀이 이미 사용해 본 경험이 있고 국내에서 다음 조합의 자료를 찾기 쉽다는 장점이 있다.

- EC2
- Nginx
- HTTPS
- Security Group
- 카카오 OAuth
- Docker Compose

또한 현재 Spring Boot + Redis 기반 Docker Compose 구조를 크게 변경하지 않고 배포할 수 있다.

Need U처럼 이벤트 기반으로 트래픽이 발생하는 서비스는 원칙적으로 GCP Cloud Run과 같은 Scale-to-zero Serverless 구조도 고려할 수 있다.

하지만 V1의 목표는 **최적의 장기 인프라가 아니라 1개월 안에 안정적으로 서비스를 배포하는 것**이다.

Serverless 구조로 변경할 경우 Redis와 DB 분리 등 추가적인 리팩터링이 필요하므로 V1 범위에서는 오히려 복잡도가 증가한다.

따라서 V1에서는:

> **AWS EC2 기반 단순 구조를 사용한다.**
> 

주요 이유는 다음과 같다.

1. 카카오 OAuth 및 EC2/Nginx 관련 국내 트러블슈팅 자료가 많다.
2. 현재 Docker Compose 구조를 거의 그대로 배포할 수 있다.
3. V1 규모에서는 복잡한 Managed Service 없이 구성할 수 있다.


</details>

<details>
<summary><h2>5. 배포 빈도</h2></summary>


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


</details>

<details>
<summary><h2>6. 장애 허용 수준</h2></summary>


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


</details>

<details>
<summary><h2>7. 예상 인프라 비용</h2></summary>


V1에서는 고가용성보다 **최소한의 AWS 서비스로 실제 사용자를 검증하는 것**을 우선한다.

사용하는 주요 인프라는 다음과 같다.

- EC2 `t3.medium` 1대
- MySQL 데이터용 EBS
- Public IPv4(Elastic IP)
- Route 53
- Amazon ECR(Backend Image)

Frontend는 Host Nginx에서 정적 파일을 제공하므로 S3와 CloudFront를 사용하지 않는다. MySQL도 별도 EC2로 분리하지 않는다.

기존의 `Application EC2 + DB EC2 + S3 + CloudFront` 기준 비용 산정은 최종 V1 구조와 맞지 않으므로 사용하지 않는다. 최종 구조에서는 **EC2 1대 + EBS + Public IPv4 + Route 53 + ECR**을 기준으로 실제 비용을 산정한다.

운영 이후에는 AWS Cost Explorer를 기준으로 실제 사용 비용을 다시 확인한다.

### 예산 사용 전략

V1은 초기 사용자 검증 단계이므로 프로젝트 예산을 바로 소진하기보다 **AWS에서 사용할 수 있는 Free Tier 및 Credit을 우선 활용**한다.

```
V1
Free Tier / Credit 우선
        ↓
프로젝트 예산 사용 최소화

V2 이후
남은 Credit 우선 사용
        ↓
Credit 소진 후 프로젝트 예산 사용
```

따라서 V1에서는 최소 구성으로 운영하면서 실제 비용을 확인하고, V2부터 실제 트래픽과 남은 Credit을 기준으로 프로젝트에 배정된 약 90~96만 원의 예산 사용을 시작한다.

운영 이후에는 AWS Cost Explorer를 기준으로 실제 비용을 다시 산정한다.

---


</details>


</details>

<details>
<summary><h1>Need U V1 — 인프라 구성</h1></summary>


---

<details>
<summary><h2>출발점</h2></summary>


Need U가 하는 일은 하나다.

**카카오 로그인 → AI 대화로 취향 수집 → 친구 선물 추천 → 카카오 선물하기 아웃링크.**

이 네 단계가 끊기지 않고 돌아가면 V1은 성공이고, 하나라도 막히면 V1은 실패다. 인프라 설계 기준은 이 문장이다.

> 이 네 단계를 **가장 적은 관리 포인트**로, **가장 적은 돈**으로 돌아가게 한다.

V1 예상 Peak는 약 **0.16 RPS**(규모 정의 문서). 이 숫자에서 ALB, 다중 AZ, 관리형 DB, Custom VPC, S3+CloudFront는 “더 좋은 것”이지 “지금 필요한 것”이 아니다. 필요 없는 것을 걷어내면 **Default VPC Public Subnet의 EC2 한 대**가 남는다.

---


</details>

<details>
<summary><h2>아키텍처 최종</h2></summary>


<img width="800" height="800" alt="v1-as-is (1)" src="https://github.com/user-attachments/assets/cc35c567-ff11-4020-99af-0175b7cacefd" />



```
사용자
  │  HTTPS  (needu.com)
  ▼
Route 53
  │
  ▼
Elastic IP  ── Default VPC / Public Subnet
  │
  ▼
EC2  t3.medium  (Paid Plan)     Security Group: 443 (+ 조건부 80, 22)
  │
  ├─ Nginx (Host)
  │    ├─ /      → React/Vite 정적 파일
  │    └─ /api   → 127.0.0.1:8080
  │
  ├─ Docker Compose
  │    ├─ Spring Boot     (ECR 이미지, 외부 LLM API 직접 호출)
  │    └─ Redis           (공식 이미지, 볼륨 없음)
  │
  └─ MySQL (Host Process)
       └─ 데이터 디렉터리 → EBS
```

V1에는 별도 AI 서버 프로세스가 없다. AI 대화는 Backend가 외부 LLM API를 호출한다.

---


</details>

<details>
<summary><h2>한 장 요약</h2></summary>


| 항목 | V1 결정 |
| --- | --- |
| 클라우드 | AWS **Paid Plan** (크레딧 $200까지는 Free와 동일, 서비스 제한 없음) |
| 컴퓨팅 | **t3.medium × 1** (2 vCPU, 4 GiB). t3.small 2대와 시간당 비용 동일, 관리 대상은 1대 |
| 네트워크 | **Default VPC + Public Subnet + Elastic IP**. Custom VPC / Private / NAT / ALB 없음 |
| DNS | **Route 53** (가비아 등에서 사도 DNS는 AWS에서 통합 관리) |
| 진입점 | Host **Nginx :443**. FE 정적 파일 + `/api` 리버스 프록시. 동일 Origin |
| 앱 | Spring Boot **Docker** (ECR, 태그 = Git SHA. `latest` 금지) |
| 캐시 | Redis **Docker**, 볼륨 없음 (휘발 = 정상) |
| DB | **MySQL Host Process**. 데이터 디렉터리 **EBS 마운트** |
| 시크릿 | 이미지에 굽지 않음. `.env` / GitHub Actions Secrets → 컨테이너 env |
| 재시작 | Compose `restart: unless-stopped` (OOM·크래시 복구. 의도적 stop은 재기동하지 않음) |
| 배포 | 주 2회, 새벽 04:00, 계획 중단. 롤백 = 이전 이미지 태그 |
| IAM | Root는 긴급 전용. Cloud Admin / AI Developer 최소 권한 분리 |
| 공개 포트 | **443** (필요 시 80 redirect, 관리자 IP의 22). **8080 / 6379 / 3306 비공개** |

---


</details>

<details>
<summary><h2>VPC</h2></summary>


### 결론

**Default VPC의 Public Subnet에 EC2 한 대를 두고, 외부에 필요한 Port만 Security Group으로 제한한다.**

V1은 Frontend, Backend, Redis, DB를 한 EC2에 통합하므로 별도 DB EC2나 Private Subnet이 필요 없다. 사용자 요청을 받아야 하므로 Public IPv4(Elastic IP)를 부여한다. Public Subnet에 있다고 해서 EC2 안의 모든 서비스가 인터넷에 공개되는 것은 아니다. 외부는 Nginx **443**만 허용하고, Backend 8080 · Redis 6379 · DB 3306는 열지 않는다. Nginx→Backend, Backend→Redis, Backend→MySQL 통신은 Host Network 기준 `localhost`를 사용한다.

### 비교

**1안. Default VPC + Public Subnet — 채택**

- VPC를 직접 그리지 않아 배포가 빠르다.
- 외부 공개는 Security Group으로 포트만 제한하면 된다.

**2안. Custom VPC + Public & Private Subnet — V1에서 기각**

Application EC2를 Private에 두면 사용자 요청을 받기 위해 ALB 같은 별도 진입점이 생길 수 있다. 게다가 Outbound가 필요하다.

- `apt update`, 패키지 설치, Docker Image Pull
- Kakao API, 외부 LLM API

Private에서 이를 처리하려면 NAT Gateway가 필요하고, 비용과 네트워크 복잡도가 올라간다. V1 기준(빠른 배포 + 낮은 비용 + 낮은 운영 복잡도)에는 과도하다.

---


</details>

<details>
<summary><h2>IAM</h2></summary>


Root 계정은 쓰지 않는다. 리소스·결제·IAM까지 닿는 가장 강한 권한이라 일상 작업용 관리자 역할을 따로 둔다.

Need U는 Cloud 팀원뿐 아니라 AI 팀원도 리소스를 쓴다. V1은 최소 권한으로 역할을 나눈다.

```
AWS Account
│
├─ Root
│   └─ 긴급 / 계정 관리 전용
│
├─ Cloud Admin
│   ├─ EC2
│   ├─ VPC
│   ├─ Security Group
│   └─ CloudWatch
│
└─ AI Developer
    ├─ 지정 EC2
    └─ CloudWatch Logs
```

---


</details>

<details>
<summary><h2>Route 53</h2></summary>


서비스를 사용자에게 열려면 도메인이 필요하다. DNS를 반드시 Route 53에서 해야 하는 것은 아니다. 가비아 등 구매처에서도 관리할 수 있다.

Need U는 **AWS 리소스 중심**이라 DNS까지 Route 53에 두면 콘솔이 한곳이다. 크레딧을 쓰는 한, V1에서 DNS를 여기에 둬도 추가 고정비가 거의 없다.

---


</details>

<details>
<summary><h2>EC2</h2></summary>


기준은 **적은 비용으로 빠른 배포**다. 가장 먼저 줄이는 것은 EC2 대수다.

### 세 안 비교

| | 구조 | 비용 | 배포 속도 | 운영 복잡도 | 장애 영향 범위 | DB 안정성 | Frontend 분리 | V1 적합성 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **1안** | FE + Backend + Redis + DB를 **EC2 1대** | **가장 낮음** | **가장 빠름** | **가장 낮음** | **가장 큼** | 중간 | 없음 | **매우 높음** |
| **2안** | FE + Backend + Redis는 EC2 1대, **DB만 별도 EC2** | 중간 | 빠름 | 중간 | 중간 | **높음** | 없음 | 높음 |
| **3안** | **FE는 S3**(실서비스면 CloudFront), 나머지는 EC2 1대 | 낮음 | 빠름 | 낮음~중간 | 큼 | 중간 | **높음** | 높음 |

### 1안 — 채택

```
EC2
├─ Nginx
│  └─ React / Vite 정적 파일
├─ Backend
├─ Redis
└─ DB
```

장점: 대가 하나라 비용·배포·SG·모니터링 대상이 최소. FE와 API를 동일 Origin으로 둘 수 있어 CORS·쿠키가 단순하다. 0.16 RPS에서는 구조적으로 충분하다.

단점: 한 대 장애가 FE부터 DB까지 한 번에 간다. Spring·Redis·DB가 CPU·메모리를 공유한다. FE/BE 배포가 완전히 분리되지 않는다.

적합성: V1 목표가 최소 비용·빠른 배포이므로 가장 맞다.

### 2안 — DB만 분리

장점: DB의 CPU·메모리·디스크를 앱과 분리. 앱 EC2 재배포·장애가 DB 프로세스 자체는 안 죽인다. 

단점: DB용 EBS·SG·모니터링·네트워크 규칙이 늘어난다. **0.16 RPS에서 성능 때문에 반드시 분리해야 할 근거가 없다.**

### 3안 — FE를 S3로

HTTPS면 CloudFront를 같이 두는 구성을 보통 생각한다.

장점: FE/BE 배포 분리. 정적 파일이 앱 EC2 밖에 있다. EC2가 내려가도 HTML 껍데기는 남을 수 있다. 이후 CDN·캐시가 쉽다.

단점: S3와 CloudFront 등의 추가 Resource가 필요할 수 있다, Frontend와 Backend Domain이 분리되면 CORS와 Cookie 설정이 추가된다, Need U는 대부분의 핵심 화면이 Backend API에 의존하므로 Backend 장애 시 Frontend만 살아 있어도 실제 사용 가능한 기능은 매우 제한적이다.

---


</details>

<details>
<summary><h2>1안을 고른 이유</h2></summary>


### 용량 — Paid Plan + t3.medium

프리티어(또는 1GB 박스)에 FE·Backend·Nginx·Redis·DB를 넣으면 메모리가 부족할 수 있다. 크레딧은 Free/Paid 모두 가입 $100 + 활동 최대 $100, 합 **최대 $200**이다.

| 구분 | Free Plan | Paid Plan |
| --- | --- | --- |
| 가입 시 $100 크레딧 | ✅ | ✅ |
| 활동으로 추가 최대 $100 | ✅ | ✅ |
| 최대 $200 크레딧 | ✅ | ✅ |
| 모든 AWS 서비스 | 일부 제한 | ✅ |
| 크레딧 초과 | 과금 없이 제한/종료 | **이후 종량제** |
| 카드 청구 | 기본적으로 없음 | 있음 |

V1은 서비스 제한이 없는 **Paid Plan**을 고르고, 박스 한 대를 **t3.medium (4 GiB)** 로 둔다.

| 구성 | 총 vCPU | 총 RAM | 시간당 | 월 약 |
| --- | --- | --- | --- | --- |
| `t3.medium` 1대 | 2 | 4 GiB | USD 0.0416 | 약 30.3달러 |
| `t3.small` 2대 | 4 | 4 GiB | USD 0.0416 | 약 30.3달러 |

비용은 같다. 관리 대상은 1대가 이득이다. 

(근거: https://aws.amazon.com/ko/ec2/pricing/on-demand/,
https://aws.amazon.com/ko/ec2/instance-types/t3/,

<img width="900" alt="image" src="https://github.com/user-attachments/assets/f300c503-db5b-4b9d-afd1-fbcc8bb7f856" />)

### Frontend를 S3로 빼지 않는 이유

**성능 이득이 없다.** Peak 0.16 RPS에서 HTML/CSS/JS를 Nginx가 주는 부하는 의미 있는 수준이 되기 어렵다. S3+CloudFront를 붙여도 지금 규모에서 빨라지는 체감이 작다.

**Nginx가 FE와 API의 단일 진입점이 된다.**

```
https://needu.com
        │
      Nginx
      /    \
     ▼      ▼
Frontend   /api → Backend
```

호스팅을 쪼개면 도메인·CORS·쿠키를 따로 관리해야 한다. 인증 서비스에서는 동일 Origin이 세션을 단순하게 만든다.

**FE 장애 분리가 V1의 핵심 요구가 아니다.** S3+CloudFront면 EC2가 내려가도 정적 화면은 남을 수 있다. 다만 친구 조회, AI 대화, 선물 추천, 익명 채팅, 알림, 캘린더는 전부 Backend가 살아 있어야 의미가 있다. FE만 남는 것이 V1 UX를 크게 살리지 않는다. 그 분리를 위해 호스팅을 하나 더 두지 않는다.

### DB를 별도 EC2로 빼지 않는 이유

```
EC2
├─ Nginx
├─ Frontend
├─ Backend
├─ Redis
└─ DB
```

- 0.16 RPS라 DB 성능 때문에 서버를 나눌 단계가 아니다.
- 분리하면 EC2 비용뿐 아니라 SG·모니터링·네트워크가 같이 늘어난다.
- V1 목표는 고가용성보다 **빠른 배포, 낮은 비용, 낮은 운영 복잡도**다.
- 같은 박스면 서버 간 네트워크를 안 짜도 된다.
- 나중에 CPU·메모리·디스크·커넥션 병목이 보이면 그때 별도 EC2 또는 RDS로 옮긴다.

같은 EC2의 단점은 앱과 DB가 CPU·메모리·디스크·호스트 장애를 공유한다는 것이다. V1은 이 위험을 받되 아래를 한다.

- DB 데이터는 **별도 EBS**
- Snapshot + 논리 백업
- DB 포트 외부 비공개
- 메모리·디스크 모니터링

### Redis를 쓰는 이유

Need U에는 짧게만 살아 있으면 되는 상태가 많다. AI 대화 진행, 분석 진행률, 로그인 세션, 임시 인증, Rate Limit, TTL 데이터.

전부 DB에 넣으면 불필요한 읽기·쓰기와 정리 작업이 는다. Redis는 빠르게 넣고 TTL로 만료시킨다. 대화 중 이탈·새로고침용 임시 세션, 사용자별 AI 호출 제한에도 맞다.

**볼륨은 두지 않는다.** Redis에게 휘발은 정상이다. 재시작되며 캐시가 비면 다시 채운다. 영구 데이터(사용자·친구·취향)는 MySQL에만 둔다.

### Nginx를 쓰는 이유

사용자를 Spring·Redis·DB에 직접 보내지 않는다. 외부 요청은 Nginx 하나다.

- `needu.com` → React/Vite 정적 파일
- `/api` → Spring Boot
- HTTPS·인증서를 한곳에서 처리
- 8080 / 6379 / 3306를 외부에 안 연다
- FE와 API의 외부 창구를 하나로 통일

사용자는 `Nginx :443`까지만 본다.

---


</details>

<details>
<summary><h2>보안 그룹</h2></summary>


Security Group은 EC2 ENI를 드나드는 트래픽만 본다. **같은 EC2 안**(localhost, Docker Network)의 Nginx→Backend, Backend→Redis, Backend→DB는 ENI를 안 지나가므로 SG 대상이 아니다.

사용자가 직접 만져야 하는 것은 Backend가 아니라 Nginx다. FE와 API가 같은 443에서 경로만 나뉘므로, SG 관점에서 포트가 하나 더 늘지 않는다.

### Inbound

| Port | Protocol | Source | 사용 | 이유 |
| --- | --- | --- | --- | --- |
| 443 | TCP | `0.0.0.0/0` | 허용 | HTTPS. FE 화면 + `/api` 전부 |
| 80 | TCP | `0.0.0.0/0` | 조건부 | HTTP → HTTPS Redirect를 쓸 때만 |
| 22 | TCP | - | **미사용** | SSH 자체를 안 씀. 접속은 SSM Session Manager로만 — IAM 권한 기반이라 인바운드 포트가 필요 없음(퍼블릭 서브넷+IGW라 SSM 아웃바운드 통신은 이미 됨) |

**8080 / 6379 / 3306는 표에 넣지 않는다. 넣지 않는 것이 곧 외부 차단이다.**

- **443** — `https://needu.com/`과 `https://needu.com/api/`가 모두 여기로 들어온다. Need U 사용자 누구나 와야 하므로 Source는 인터넷 전체.
- **80** — `http://` 실수 접속을 301/308로 돌릴 때만. HTTPS만 받을 거면 안 연다.
- **22 없음** — SSH 키 관리(분실·유출·회수 누락) 부담과 감사 불가 문제를 구조적으로 없애기 위해 SSM으로 통일. EC2에 `AmazonSSMManagedInstanceCore` 역할만 붙이면 되고, SG에 별도 규칙이 필요 없다. 콘솔·CLI에서 `aws ssm start-session`으로 접속하고, 모든 세션은 CloudTrail에 자동 기록된다.
- **FE 전용 포트 없음** — 정적 파일이라 앱 프로세스가 없다. Nginx `root`가 `/`를 직접 응답한다.
- **8080 비공개** — TLS·리다이렉트·프록시·진입점 통일은 Nginx 몫. 내부는 `127.0.0.1:8080`.
- **6379 비공개** — 세션·Rate Limit·캐시·AI 임시 상태. 사용자에게 Redis를 열 이유 없음. 노출 시 인증 실수·취약점이 내부 데이터로 직행한다.
- **3306 비공개** — Backend만 보면 된다.

### 왜 SSH 대신 SSM인가

Need U는 EC2 한 대에 App·Redis·DB가 전부 있다. 이 서버 하나의 접속 권한이 곧 사용자·친구관계·취향 데이터 전체의 접속 권한과 같다. RPS가 낮다는 사실은 이 접근 경로의 위험도를 낮추지 않는다 — 트래픽이 적어도 SSH 브루트포스 스캐너는 공인 IP를 트래픽량과 무관하게 훑는다.

SSH를 "관리자 IP만 허용"으로 열어도 남는 문제:
- IP가 아니라 **키 파일 자체가 유출**되면(노트북 분실, 실수로 커밋 등) 그대로 뚫린다.
- 접속 기록이 서버 로그에만 남아 팀 밖(AWS 콘솔)에서 추적이 안 된다.
- 팀원 이탈·기기 교체 시 키를 무효화해야 하는데, 누락되면 예전 키로 계속 접속 가능한 상태가 남는다.

SSM은 이 셋을 구조적으로 없앤다:
- 인증 수단이 파일(키)이 아니라 **IAM 자격증명**이라, 이미 구성하는 팀 3명 IAM 계정 권한을 껐다 켜는 것으로 접근을 즉시 제어한다.
- 모든 세션이 **CloudTrail에 자동 기록**된다.
- IAM 콘솔 로그인에 **MFA**를 걸 수 있다 — SSH 키는 구조적으로 MFA 개념이 없다.

전환 비용은 EC2에 `AmazonSSMManagedInstanceCore` 역할을 붙이고 배포 스크립트를 SSH 기반에서 `aws ssm send-command` 기반으로 바꾸는 일회성 작업뿐이다. 지금 EC2가 퍼블릭 서브넷+기본 VPC라 SSM 아웃바운드가 이미 열려 있어 VPC Endpoint 같은 추가 인프라도 필요 없다. 반대로 SSH를 유지했을 때의 부담(키 관리, 감사 부재)은 팀원 변경·기기 교체마다 반복되는 지속적 비용이라, V1의 "배포 우선" 원칙과 크게 부딪히지 않는다고 판단했다.

### Outbound

V1은 **기본 Outbound 허용**을 쓴다. Backend가 Kakao OAuth/API, 외부 LLM, 상품 관련 외부 API에 나가야 하기 때문이다.

---


</details>

<details>
<summary><h2>컨테이너</h2></summary>


배포 일관성과 서비스 분리를 위해 쓴다. 플랫폼은 **Docker + Compose**. containerd 직접 사용, LXC/LXD는 V1에 과하다.

### 무엇을 컨테이너로 하고, 무엇을 Host에 두는가

```
Application EC2 1대
├─ Nginx (Host)     FE 정적 파일 + /api 프록시. 별도 실행 앱이 아님
├─ Spring Boot      Docker. 외부 LLM 호출. 별도 AI 런타임 없음
├─ Redis            Docker
└─ DB               데이터 디렉토리 EBS 마운트
```

FE는 컨테이너 대상이 아니다. 정적이기에 빌드 산출물(`dist`)을 Nginx `root` 디렉터리에 갈아끼운다. Backend·Redis 재시작과 무관하다.
DB 또한 사용자의 개인정보, 사용자의 취향 등 없어지면 안되는 정보이기에 컨테이너화하지 않는다.

### 왜 Docker인가

컨테이너를 안 쓰면 한 EC2에서 Java와 Redis의 실행 환경이 섞인다. 로컬에서 되던 것이 EC2 Java 버전 차이로 깨질 수 있다. 이미지 기준으로 맞추면 Local → 같은 이미지 → EC2가 된다.

Need U V1은 새벽에 계획 배포하고, 문제 시 이전 버전으로 돌린다. Host에 파일을 깔면 롤백이 파일 복구·의존성·프로세스 재시작이다. Docker면 태그 단위다. `v1.1` 오류 → `v1.0` 재실행.

**DB 데이터는 컨테이너 수명과 같이 죽으면 안 된다.** 이미지는 언제든 갈아끼우고, 데이터 디렉터리는 EBS에 둔다. (아래 “데이터가 안 사라지게”)

### 왜 Compose인가

한 EC2에서 Backend·Redis를 각각 `docker run`으로 올리면 Network Mode, env, restart 정책 등을 명령마다 관리해야 한다. `compose.yml` 하나에 Backend·Redis의 `network_mode: host`, 환경변수, Health Check, Resource Limit, `restart` 정책을 선언해 서버 재시작·배포 때 같은 구성으로 다시 실행한다. MySQL의 EBS 마운트는 Compose가 아니라 Host에서 관리한다.

DB는 Compose 밖의 Host 프로세스라 Compose가 관리하지 않는다. 데이터 디렉토리를 EBS에 마운트해서 컨테이너 재생성은 물론 Backend·Redis Compose 자체의 재시작과도 수명주기를 완전히 분리한다.

V1은 EC2가 한 대라 Kubernetes/ECS를 안 넣는다.

### Docker Network: Host vs Bridge

|  | Bridge (기본값) | Host |
| --- | --- | --- |
| 컨테이너 간 접근 | 서비스 이름으로 DNS 조회 (`redis:6379`) | `localhost`로 접근 |
| 격리 | 컨테이너마다 별도 네트워크 네임스페이스 | 호스트와 네트워크 네임스페이스 공유 |
| 포트 게시 | `ports: ["8080:8080"]`로 명시적으로 열어야 함 | 게시 개념 없음, 컨테이너 포트가 곧 호스트 포트 |
| 여러 EC2로 분산 시 | 서비스 디스커버리로 자연스럽게 확장 | 안 됨 (애초에 EC2 1대 전제라 해당 없음) |

V1은 EC2 한 대에 전부 몰려 있어서 Bridge가 주는 이점(네트워크 격리, 여러 노드 간 서비스 디스커버리)이 애초에 쓰일 데가 없다. 대신 Host를 선택한 구체적인 이유:

- **DB(Host 프로세스)와의 통신 방식을 통일할 수 있다.** DB는 컨테이너가 아니라 Host에 떠 있어서, Backend가 DB에 접근하려면 결국 Host IP나 `localhost`로 붙어야 한다. Backend·Redis도 같은 방식(`localhost`)으로 통일하면 컨테이너마다 접근 방식이 갈리지 않는다. Bridge로 가면 Backend→Redis는 `redis:6379`, Backend→DB는 `host.docker.internal`(EC2 Linux 미지원이라 별도 `extra_hosts` 설정 필요)로 방식이 섞여서 설정이 더 복잡해진다.
- **포트 게시 설정이 없어 구성이 짧다.** Bridge는 컨테이너마다 `ports`를 일일이 적어야 하는데, Host는 컨테이너 안에서 리슨하는 포트가 곧 호스트 포트라 이 설정 자체가 없다.
- **Bridge가 주는 유일한 이점(서비스 이름 DNS)은 "여러 컨테이너·여러 노드 사이 위치가 바뀔 수 있을 때" 값어치가 있는데, V1은 어차피 전부 한 EC2 안에 고정돼 있어서 이 이점이 발휘될 상황 자체가 없다.**

트레이드오프도 있다: Host 모드는 컨테이너 간 네트워크 격리가 없어서, 만약 Backend가 악의적 코드에 의해 손상되면 같은 호스트의 다른 포트(Redis, DB)에 더 쉽게 닿을 수 있다는 이론적 약점이 있다. 다만 이건 이미 로컬호스트 안에서 SG로 외부 노출을 막아둔 것과 별개의 위협 모델(컨테이너 자체가 손상되는 경우)이라, V1 규모에서는 Bridge 격리보다 운영 단순성을 우선한다.

### Compose가 관리하는 것 / 안 하는 것

| 구성요소 | Compose 관리 | 비고 |
| --- | --- | --- |
| Spring Boot (Backend) | O | `network_mode: host`, `mem_limit: 1536m`, `restart: unless-stopped`, `.env` 주입 |
| Redis | O | `network_mode: host`, `mem_limit: 256m`, 볼륨 없음, `restart: unless-stopped` |
| Nginx | X | Host에 직접 설치. 443 진입점은 Backend 배포/Compose 재시작과 무관하게 항상 떠 있어야 함 |
| DB (MySQL) | X | Host 프로세스. 데이터가 컨테이너·Compose 수명주기에 묶이면 안 됨(EBS 마운트로 완전 분리) |
| Frontend | X | 컨테이너도 Compose도 아님. 빌드 산출물(`dist`)을 Nginx `root`에 갈아끼움 |

**즉 `compose.yml` 하나의 관리 범위는 "재배포마다 갈아끼워도 되는 두 개(Backend, Redis)"로 한정된다.** Nginx·DB·Frontend가 Compose 밖에 있는 이유는 전부 같다 — Backend 재시작·재배포가 이 셋(HTTPS 진입점, 영구 데이터, 정적 파일)에 영향을 주면 안 되기 때문이다. `docker compose up -d --no-deps backend`로 Backend만 교체할 때, 이 표의 X 항목은 전부 그 명령의 영향 범위 밖에 있다는 뜻이기도 하다.


```
services:
  backend:
    # CI에서 빌드 후 ECR에 Push한 Backend Image를 사용한다.
    # BACKEND_IMAGE에는 Git Commit SHA Tag가 포함된 전체 ECR Image URI를 전달한다.
    # ex.
    # 123456789012.dkr.ecr.ap-northeast-2.amazonaws.com/needu-backend:a82f3c1
    image: ${BACKEND_IMAGE}

    container_name: needu-backend

    # V1에서는 Host Network를 사용한다.
    # Backend의 8080 포트가 EC2 Host의 8080 포트와 직접 연결된다.
    network_mode: host

    # 운영 환경변수는 Image에 포함하지 않고 외부 .env 파일에서 주입한다.
    env_file:
      - .env

    environment:
      # Spring Boot 운영 Profile
      SPRING_PROFILES_ACTIVE: prod

      # MySQL은 EC2 Host에서 실행되므로 localhost로 접근한다.
      SPRING_DATASOURCE_URL: jdbc:mysql://localhost:3306/${DB_NAME}
      SPRING_DATASOURCE_USERNAME: ${DB_USERNAME}
      SPRING_DATASOURCE_PASSWORD: ${DB_PASSWORD}

      # Redis도 Host Network를 사용하므로 localhost로 접근한다.
      SPRING_DATA_REDIS_HOST: localhost
      SPRING_DATA_REDIS_PORT: 6379

      # 외부 서비스 Secret
      KAKAO_CLIENT_ID: ${KAKAO_CLIENT_ID}
      KAKAO_CLIENT_SECRET: ${KAKAO_CLIENT_SECRET}
      LLM_API_KEY: ${LLM_API_KEY}

    # Backend가 사용할 수 있는 최대 Memory를 제한한다.
    mem_limit: 1536m

    # OOM 또는 예상하지 못한 종료 시 자동 재시작한다.
    # 관리자가 명시적으로 중지한 경우에는 다시 시작하지 않는다.
    restart: unless-stopped

    # Container 실행 여부가 아니라 Spring Boot가 실제 응답 가능한지 확인한다.
    healthcheck:
      test:
        [
          "CMD-SHELL",
          "wget -q --spider http://localhost:8080/actuator/health || exit 1"
        ]
      interval: 10s
      timeout: 5s
      retries: 6
      start_period: 30s

    depends_on:
      redis:
        condition: service_healthy

    # Docker Log가 EC2 Disk를 계속 차지하지 않도록 제한한다.
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"


  redis:
    # Need U가 직접 만든 Image가 아니므로 공식 Redis Image를 사용한다.
    image: redis:7-alpine

    container_name: needu-redis

    # Backend와 동일하게 Host Network를 사용한다.
    # EC2 Host의 localhost:6379에서 접근할 수 있다.
    network_mode: host

    # Redis는 캐시, Rate Limit, 임시 상태만 저장하므로
    # Container 종료 시 다시 시작할 수 있도록 영속 Volume을 두지 않는다.
    command:
      [
        "redis-server",
        "--save",
        "",
        "--appendonly",
        "no"
      ]

    # Redis가 사용할 수 있는 최대 Memory를 제한한다.
    mem_limit: 256m

    restart: unless-stopped

    # Backend를 실행하기 전에 Redis가 실제 응답 가능한지 확인한다.
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 5

    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"
```

### Backend

#### Memory Limit — `1536m`

Need U는 `t3.medium(4GiB)` 한 대에서 Backend, Redis, MySQL, Nginx, OS를 함께 운영한다.

Docker Container는 Memory Limit이 없으면 Host Memory를 과도하게 사용할 수 있으므로 Backend에 상한을 둔다.
[Docker Resource Constraints](https://docs.docker.com/engine/containers/resource_constraints/)

```
총 RAM - 약 4096MB

Backend - 최대 1536MB
Redis - 최대 256MB
---
Container 최대 합계 = 1792MB

나머지 약 2304MB
→ MySQL
→ OS / Docker / Nginx
→ File Cache
```

`1536MB`는 공식 권장값이 아니라 **Need U V1의 초기 Resource Budget**이다.

Backend와 Redis가 전체 Memory의 절반 이하만 사용하도록 제한하고, MySQL과 OS가 사용할 Headroom을 남긴다.

MySQL은 `InnoDB Buffer Pool`, Connection Buffer 및 OS Cache를 함께 사용하므로 Host Memory 여유가 필요하다.

[MySQL InnoDB Buffer Pool](https://dev.mysql.com/doc/refman/8.4/en/innodb-buffer-pool.html)

운영 이후 실제 Memory 사용량을 확인해 조정한다.

### Health Check
```
start_period : 30s
interval     : 10s
timeout      : 5s
retries      : 6
```

- **start_period: 30s**
    - Spring Boot 초기화 시간을 장애로 판단하지 않기 위한 유예시간
    - 실제 Startup Time 측정 후 조정
- **interval: 10s**
    - Need U는 Peak 약 `0.16 RPS`로 초 단위 장애 감지가 필요하지 않으므로 10초 간격으로 확인
- **timeout: 5s**
    - Local Health API가 5초 이상 응답하지 않으면 해당 Check를 실패로 판단
- **retries: 6**
    - 일시적인 GC나 DB 연결 지연을 바로 장애로 판단하지 않도록 연속 실패를 허용
    - 약 1분 수준의 지속 실패를 확인한 뒤 `unhealthy`로 판단

[Docker Compose Health Check](https://docs.docker.com/reference/compose-file/services/)

### Redis

#### Memory Limit — `256m`

Redis는 영구 데이터를 저장하지 않고 다음 용도로만 사용한다.

- Cache
- Rate Limit
- AI 진행 상태
- 중복 요청 방지
- TTL 임시 데이터

Need U의 규모가 MAU 약 1,000명, DAU 약 80~140명이고 Redis에 저장되는 데이터도 단기 데이터이므로 `256MB`를 V1 초기 상한으로 설정한다.

실제 운영 이후 `INFO MEMORY`를 기준으로 조정한다.

[Redis Memory Optimization](https://redis.io/docs/latest/operate/oss_and_stack/management/optimization/memory-optimization/)

### Health Check
```
start_period : 10s
interval     : 5s
timeout      : 3s
retries      : 5
```
Docker Compose 공식 Redis 예제의 값을 초기값으로 사용한다.

Redis는 Persistence가 없고 단순 Cache/임시 상태 저장 용도이므로 Spring Boot보다 기동 과정이 짧아 더 짧은 주기로 확인한다.

[Docker Compose Quickstart](https://docs.docker.com/compose/gettingstarted/)

### depends_on
```
depends_on:
  redis:
    condition: service_healthy
```
Redis Container가 단순히 실행된 상태가 아니라 **실제로 요청 가능한 상태가 된 뒤 Backend를 실행**하기 위해 사용한다.

이를 통해 Backend 시작 시 Redis Connection Error가 발생할 가능성을 줄인다.

[Docker Compose Services](https://docs.docker.com/reference/compose-file/services/)

### Logging
```
logging:
  driver: json-file
  options:
    max-size: "10m"
    max-file: "3"
```
Docker 기본 `json-file` Log는 크기 제한이 없으면 계속 증가할 수 있으므로 Log Rotation을 설정한다.

Docker 공식 문서의 `10m × 3` 예제를 V1 초기값으로 사용한다.

```
Backend Local Log ≈ 최대 30MB
Redis Local Log   ≈ 최대 30MB
```

장기 Log는 CloudWatch에서 관리하고, Local Log는 최근 장애 확인 용도로만 유지한다.

[Docker json-file Logging Driver](https://docs.docker.com/engine/logging/drivers/json-file/)

### Container 간 통신

```
Internet :443
→ Nginx (Host)
→ localhost:8080 Spring (host 모드라 컨테이너가 곧 호스트 포트)
├─ localhost:6379 Redis 세션·OAuth
└─ localhost:3306 Host MySQL
```

- 전부 `localhost`인 이유: host 모드에서는 컨테이너가 호스트와 네트워크를 공유한다. `redis:6379` 같은 서비스명 DNS나 `host.docker.internal`(Docker Desktop 전용, EC2 Linux 기본 미지원) 둘 다 필요 없고, 셋 다 `localhost`로 붙는다.
- Nginx는 Host라 `api` 이름을 모른다. Compose에 넣으면 443이 앱과 같이 내려간다.
- 재배포(SHA 태그 교체)마다 컨테이너가 다시 뜨더라도 `localhost` 주소 자체는 안 바뀌므로, bridge 모드에서 걱정했던 "컨테이너 IP가 배포마다 깨지는" 문제가 발생하지 않는다.
- 보안그룹에서 6379·3306·8080은 인바운드 차단(443만 허용). host 모드는 포트 게시(`ports:`) 개념이 없고 이미 호스트에 열려 있는 상태라, 외부 노출 차단은 SG가 유일한 방어선이다.

### 데이터가 컨테이너 재생성에도 안 사라지게

Backend·Redis 컨테이너는 새 이미지로 언제든 갈아끼운다. DB는 애초에 컨테이너가 아니라 Host 프로세스라 이 수명주기 밖에 있지만, 그래도 EC2 자체 재구성(볼륨 미마운트 상태의 실수 등)에 대비해 **데이터 디렉터리를 EBS에 마운트**한다. Backend·Redis가 재배포되거나 Compose가 재시작돼도 DB 프로세스와 데이터는 전혀 영향받지 않는다.

Redis는 반대로 볼륨을 두지 않는다.

### 설정값과 비밀값

카카오 OAuth 키, LLM API 키, DB 비밀번호는 이미지에 굽지 않는다. `.env` 또는 GitHub Actions Secrets에 두고 배포 때 컨테이너 env로 넣는다. 이미지는 Git·ECR 어디에 있든 안전하고, 키가 바뀌어도 이미지를 다시 안 만든다.

### Container Restart 정책

무중단 배포 인프라는 안 둔다 (“배포 = 계획 중단”). 그래도 **의도치 않은 죽음**(OOM kill, 일시 크래시)까지 방치할 이유는 없다. Compose에 `restart: unless-stopped`를 건다. `always`가 아닌 이유: 배포 중 의도적으로 내린 컨테이너가 다시 살아 새 배포와 충돌하는 것을 막기 위해서다.

---


</details>

<details>
<summary><h2>이미지는 어디에 둘 것인가</h2></summary>


빌드된 **Need U 자체 이미지(Backend)** 는 **ECR**에 올린다. AWS를 이미 쓰므로 레지스트리를 따로 계약하지 않는다.

“비용만 보면 Docker Hub 아닌가?”는 공개 저장소가 무료일 때의 이야기다. Backend 이미지는 비즈니스 로직이 들어가 **비공개**여야 한다. 그 순간 계산이 바뀐다.

| | Docker Hub | ECR |
| --- | --- | --- |
| 무료로 되는 것 | Private repo **1개**, 저장·pull 제한 | 저장한 만큼(GB당). 계정 안 pull 제한 없음 |
| Need U | 자체 Backend 이미지 1개 | Backend Image 저장에 사용 |
| 실제 비용 | 무료 1개로 부족하면 **Pro 구독** (고정비, 가격은 시점 확인) | 이미지 몇 GB면 **월 $0.5 안팎** |
| CI | 6시간당 pull 한도에 걸리면 파이프라인 중단 — 흔한 장애 | 계정 안 pull 무제한 |
| 계정 | Docker Hub 토큰 별도 | 이미 쓰는 **IAM** |

비공개가 필요하면 **ECR이 더 싸다.** Docker Hub가 싸 보이는 조건은 “공개 무료”뿐이다.

**Redis 공식 이미지는 ECR에 복사하지 않는다.** Redis는 Docker Hub의 공식 이미지를 사용한다. MySQL은 Docker Image가 아니라 EC2 Host Process로 설치·운영한다. **Need U가 직접 Build하는 Backend Image만 ECR에 저장한다.**

태그에 `latest`를 쓰지 않는다. `latest`만 쓰면 지금 서버에 무엇이 있는지, 롤백 대상이 무엇인지 모른다. **Git 커밋 해시(또는 배포 순번)** 를 태그로 쓴다. “이전 이미지 태그로 되돌림”이 실제로 재현되려면 이 전제가 필요하다.

---


</details>

<details>
<summary><h2>V1 인프라 선택 배경 및 최종 판단</h2></summary>

Need U V1의 인프라는 **카카오 로그인부터 AI 대화, 선물 추천, 외부 상품 페이지 이동까지의 핵심 사용자 흐름을 안정적으로 제공하면서 초기 운영 비용과 관리 복잡도를 최소화하는 것**을 기준으로 설계한다.

VPC 분리, ALB, S3 + CloudFront, 별도 DB EC2, RDS, ElastiCache와 같은 구성은 가용성이나 확장성 측면에서는 장점이 있다. 그러나 V1은 예상 MAU 약 1,000명, DAU 약 80~140명, 일반 Peak Traffic 약 `0.16 RPS` 수준으로 가정하고 있다.

이 규모에서 처음부터 모든 Managed Service와 이중화 구성을 도입하면 실제 Traffic에 비해 관리 대상과 비용이 불필요하게 증가한다. 따라서 V1에서는 **현재 규모에서 필요한 구성만 적용하고, 실제 운영 데이터를 확보한 뒤 필요한 부분부터 단계적으로 확장하는 방식**을 선택한다.

### V1 최종 구조

```text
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
│  ├─ /      → React/Vite dist
│  └─ /api   → localhost:8080
│
├─ Docker Compose
│  ├─ Spring Boot
│  └─ Redis
│
└─ MySQL (Host Process)
   └─ Data Directory → EBS
```

Frontend는 Docker Container로 실행하지 않고 React/Vite의 `dist/`를 Host Nginx에서 제공한다.

Backend와 Redis는 Docker Compose로 관리한다. Backend Image는 CI에서 Build한 뒤 Amazon ECR에 Git Commit SHA Tag로 저장하고, Redis는 Docker Hub의 공식 Image를 사용한다.

MySQL은 Docker Compose에 포함하지 않고 EC2 Host Process로 실행한다. 데이터 디렉터리는 EBS에 마운트하여 Backend와 Redis의 Container 재배포 주기와 Database의 수명주기를 분리한다.

### V1에서 적용하지 않는 구성

| 구성 | V1 미적용 이유 | 향후 검토 시점 |
| --- | --- | --- |
| Custom VPC / Private Subnet | 단일 EC2 구조에서 추가 Network 관리 복잡도 대비 효과가 작음 | Server 또는 DB 분리 시 |
| ALB | Application Server가 1대이므로 Traffic 분산 대상이 없음 | Backend Scale-out 시 |
| S3 + CloudFront | Frontend 규모가 작고 Host Nginx에서 정적 파일 제공 가능 | 정적 Traffic 및 글로벌 배포 요구 증가 시 |
| 별도 DB EC2 | 초기 Traffic 대비 Instance와 운영 대상 증가 | DB Resource 경쟁 또는 가용성 요구 증가 시 |
| RDS | Managed DB의 비용보다 초기 단순 구조를 우선 | DB 안정성, Backup, Failover 요구 증가 시 |
| ElastiCache | Redis 사용량이 작고 단일 Container로 충분 | Redis 부하 및 중요도 증가 시 |
| ECS / Kubernetes | 단일 EC2에서 Container Orchestration의 이점이 작음 | 여러 Host에 Workload를 분산할 때 |
| Blue-Green / Rolling | 낮은 Traffic에서 무중단 배포 복잡도 대비 효과가 작음 | 배포 Downtime 영향 증가 시 |

즉 V1의 목표는 처음부터 장기 확장 구조를 완성하는 것이 아니라, **현재 예상 사용자와 Traffic을 안정적으로 처리하면서 실제 운영 데이터를 확보할 수 있는 환경을 만드는 것**이다.

출시 이후에는 예상치가 아니라 실제 `MAU / WAU / DAU`, Peak RPS, CPU·Memory·Disk I/O 사용량, 장애 발생 빈도, 배포 빈도를 기준으로 V2 인프라 확장 여부를 결정한다.

</details>

<details>
<summary><h2>현재 구조의 한계 및 V2 확장 기준</h2></summary>

현재 구조는 V1 규모에서 운영 비용과 복잡도를 낮출 수 있다는 장점이 있지만, **단일 EC2에 주요 구성요소가 집중되어 있다는 한계**를 가지고 시작한다.

따라서 단순히 “현재 구조로 충분하다”라고 보는 것이 아니라, 어떤 위험을 감수하고 있는지와 어떤 조건에서 구조를 변경할 것인지를 함께 정의한다.

### 1. 단일 EC2가 전체 서비스의 SPOF이다

현재 Frontend, Backend, Redis, MySQL, Nginx가 하나의 EC2에서 동작한다.

```text
EC2 장애
↓
Nginx 중단
Backend 중단
Redis 중단
MySQL 접근 불가
↓
전체 서비스 장애
```

Container 하나의 장애는 Docker Restart Policy로 일부 대응할 수 있지만, EC2 Instance 또는 해당 Availability Zone 자체에 장애가 발생하면 서비스 전체가 영향을 받는다.

V1에서는 낮은 Traffic과 초기 운영 비용을 고려하여 이 위험을 감수한다.

**V2 재검토 기준**

- MAU / DAU 증가로 장애 시 영향을 받는 사용자 수가 커진 경우
- 실제 EC2 장애 또는 장시간 서비스 중단이 발생한 경우
- 서비스 가용성 목표를 별도로 관리해야 하는 경우

이 시점에는 **Application Server 다중화 + ALB + Multi-AZ 구조**를 검토한다.

---

### 2. Docker Compose는 Host 장애까지 복구하지 못한다

Backend와 Redis에는 `restart: unless-stopped`를 적용한다.

```text
Container Process 장애
↓
Docker Restart Policy
↓
Container 재실행
```

따라서 Backend 또는 Redis Process가 비정상 종료되면 자동으로 다시 실행할 수 있다.

하지만 EC2 자체가 중단되면 Docker Compose도 함께 동작하지 않으므로 새로운 Instance를 자동으로 생성하거나 다른 Host로 Workload를 이동하지 못한다.

즉 Docker Compose는 **Container 수준의 실행 관리 도구이지 여러 Host를 관리하는 Orchestrator가 아니다.**

**V2 재검토 기준**

- Backend를 여러 EC2에 분산해야 하는 경우
- Instance 장애 시 자동 재배치가 필요한 경우
- 배포 대상 Container 수가 증가하여 단일 Compose 관리가 복잡해지는 경우

이 시점에는 ECS 등의 Container Orchestration 환경을 검토한다.

---

### 3. Application과 Database가 동일한 EC2 Resource를 공유한다

MySQL은 Docker Compose 밖의 Host Process로 운영하므로 Backend Container 재배포와는 분리되어 있다.

```text
Backend 재배포
↓
Backend Container 교체

MySQL Process
→ 유지

EBS Data
→ 유지
```

따라서 Backend Image를 교체하거나 Compose를 재시작해도 MySQL Process와 데이터는 직접적인 영향을 받지 않는다.

하지만 Application과 Database가 동일한 EC2의 CPU, Memory, Disk I/O, Network Resource를 공유한다.

```text
사용자 Request 증가
↓
Spring Boot 처리 증가
+
MySQL Query 증가
+
Redis 접근 증가
↓
동일 EC2 Resource 경쟁
```

예를 들어 Backend Memory 사용량이 증가하거나 MySQL Disk I/O가 증가하면 동일한 Host에서 실행 중인 다른 구성요소의 성능에도 영향을 줄 수 있다.

또한 EC2 자체에 장애가 발생하면 Backend와 MySQL이 동시에 영향을 받는다.

**V2 재검토 기준**

- CPU 또는 Memory 사용률이 지속적으로 높아지는 경우
- MySQL Disk I/O가 Application 성능에 영향을 주는 경우
- DB Connection 수 또는 Query 처리량이 크게 증가하는 경우
- Database 장애가 서비스 전체 장애로 이어지는 위험을 줄여야 하는 경우

이 경우 **MySQL을 Application EC2에서 우선 분리**하고, 필요에 따라 RDS 도입을 검토한다.

---

### 4. Nginx가 단일 진입점이다

현재 모든 외부 요청은 EC2 Host의 Nginx를 통해 들어온다.

```text
User
↓
HTTPS :443
↓
Nginx
├─ /      → Frontend
└─ /api   → Backend
```

따라서 Nginx Process 또는 EC2 자체에 문제가 발생하면 Frontend 접근과 Backend API 요청이 모두 불가능해진다.

다만 V1에서는 Application Server가 한 대이므로 ALB를 추가하더라도 실제로 Traffic을 분산할 대상이 없다.

**V2 재검토 기준**

- Backend를 2대 이상으로 Scale-out하는 경우
- 단일 진입점 장애를 허용하기 어려워지는 경우
- Traffic 분산 및 Health Check 기반 Routing이 필요한 경우

이 시점에는 **ALB를 외부 진입점으로 두고 여러 Backend Instance로 Traffic을 분산하는 구조**를 검토한다.

---

### 5. Redis는 단일 Container이며 Persistence를 사용하지 않는다

Redis는 다음과 같은 임시 데이터를 처리한다.

- 반복 조회 데이터 Cache
- AI 요청 Rate Limit
- 중복 요청 방지
- AI 분석 진행 상태
- TTL 기반 임시 데이터

Redis에는 영속 Volume을 사용하지 않기 때문에 Container가 재생성되면 Cache와 임시 상태가 초기화될 수 있다.

다만 친구 관계, 사용자 취향, 추천 결과와 같은 영구 데이터는 MySQL에 저장하므로 Redis 장애가 핵심 사용자 데이터의 영구 손실로 이어지지 않도록 한다.

**V2 재검토 기준**

- Redis 사용량 또는 Memory 사용량이 크게 증가한 경우
- Redis 장애가 핵심 기능의 장시간 중단으로 이어지는 경우
- 여러 Backend Instance가 동일한 Redis를 안정적으로 사용해야 하는 경우

이 시점에는 ElastiCache 등의 Managed Redis 도입을 검토한다.

---

### 6. 배포 과정에서 짧은 Downtime이 발생한다

V1에서는 Backend Instance를 하나만 실행하고 Recreate 방식으로 배포한다.

```text
기존 Backend 종료
↓
신규 Backend 실행
↓
Health Check
↓
서비스 재개
```

따라서 Backend 교체 과정에서 짧은 시간 동안 API 요청을 처리하지 못할 수 있다.

현재 일반 Peak Traffic은 약 `0.16 RPS`이며 사용자 활동이 적은 새벽에 계획 배포를 진행하므로, V1에서는 이 정도의 Downtime을 허용한다.

**V2 재검토 기준**

- 배포 시간에도 지속적인 사용자 Traffic이 발생하는 경우
- 배포 Downtime으로 실제 사용자 오류가 반복적으로 발생하는 경우
- 배포 빈도가 크게 증가하는 경우

이 시점에는 **Blue-Green 또는 Rolling Deployment 등의 무중단 배포 전략**을 검토한다.

---

### 7. Server 장애에 대한 자동 복구 범위가 제한적이다

현재 자동화는 다음 범위에 집중한다.

```text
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
- Multi-AZ 전환
- Error Rate 기반 자동 Rollback
- Secret 자동 Rotation

V1에서는 작은 팀이 관리 가능한 수준으로 운영 자동화 범위를 제한하고, 반복적으로 문제가 발생하는 운영 작업부터 자동화를 확대한다.

---

### 8. Monitoring과 장애 판단이 초기 수준이다

V1에서는 다음 지표를 중심으로 상태를 확인한다.

- EC2 CPU
- Memory
- Disk 사용량
- Backend Health Check
- Application Log
- HTTP Error
- Redis Memory 사용량

복잡한 Distributed Tracing, APM, Error Rate 기반 자동 Rollback은 적용하지 않는다.

따라서 장애 발생 시 일부 원인 분석은 담당자의 수동 확인이 필요하다.

**V2 재검토 기준**

- 장애 원인을 찾는 시간이 반복적으로 길어지는 경우
- 여러 Server로 구성요소가 분리되는 경우
- API별 Latency, Error Rate 추적이 중요해지는 경우

이 시점에는 APM, Trace, Dashboard, 추가 Alarm 등의 Observability 구성을 검토한다.

---

### 9. ECR 및 IAM 운영 정책이 초기 수준이다

Backend Docker Image는 Private Amazon ECR에 저장하고 Git Commit SHA로 버전을 관리한다.

V1에서는 Cloud 담당 인원이 적기 때문에 GitHub Actions OIDC와 EC2 Instance Role 등 필요한 IAM Role을 최소 권한으로 구성하는 데 집중한다.

하지만 개발 인원이나 외부 협업자가 증가하면 다음과 같은 관리가 추가로 필요할 수 있다.

- 역할별 IAM 권한 세분화
- ECR Image Scan 강화
- Container Image Signing
- Production Deployment 승인 정책 강화
- Audit Log 관리

**V2 재검토 기준**

- 개발 및 운영 인원이 증가하는 경우
- 외부 협업자가 AWS Resource에 접근해야 하는 경우
- Production 권한을 더 세밀하게 분리해야 하는 경우

---

### V1 한계와 향후 확장 방향 요약

| 현재 한계 | V1 대응 | V2 검토 방향 |
| --- | --- | --- |
| 단일 EC2 장애 시 전체 서비스 영향 | 단일 EC2 + Monitoring | ALB + 다중 EC2 + Multi-AZ |
| Host 장애 자동 복구 없음 | Docker Restart Policy | ECS 등 Orchestration |
| Application / DB Resource 공유 | Resource Limit + Monitoring | DB 분리 / RDS |
| DB 가용성 낮음 | Host MySQL + EBS | RDS / Multi-AZ |
| Nginx 단일 진입점 | Host Nginx | ALB |
| Redis 단일 Container | 영구 데이터는 MySQL에 저장 | ElastiCache |
| 배포 Downtime | 새벽 계획 배포 | Blue-Green / Rolling |
| Server 장애 자동화 제한 | Health Check + Rollback | Auto Scaling / 복구 자동화 |
| Monitoring 범위 제한 | CloudWatch + Log + Health Check | APM / Trace / Dashboard |
| IAM / ECR 정책 초기 수준 | OIDC + 최소 권한 | 권한 세분화 + Image 보안 |

### 확장 판단 원칙

V2에서는 특정 AWS Service를 미리 추가하는 것을 목표로 하지 않는다.

먼저 V1 운영 데이터를 통해 실제 병목을 확인한다.

```text
사용자 증가
+
Traffic 증가
+
Resource 사용량 증가
+
장애 및 운영 데이터 축적
↓
병목 지점 확인
↓
필요한 구성요소부터 분리 또는 확장
```

예를 들어 MySQL이 먼저 병목이 된다면 Database를 우선 분리하고, Backend CPU가 먼저 한계에 도달한다면 Application Scale-out을 먼저 검토한다.

즉 V2 인프라는 **예상만으로 복잡도를 추가하는 것이 아니라 V1 운영에서 실제로 확인된 병목과 장애 지점을 기준으로 확장한다.**

</details>

</details>

