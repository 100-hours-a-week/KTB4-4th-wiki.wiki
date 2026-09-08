# 모델 API 설계

니쥬는 AI와 대화하면 취향이 분석되고, 그 조건으로 두 종류의 상품 리스트가 만들어지는 서비스다. 리스트를 둘로 나누는 것이 이 API의 전제다.

| 리스트 | 보는 사람 | 화면 |
|---|---|---|
| `self` — 내게 필요한 것 | 본인 | 메인 (NU-03) |
| `gift` — 받고 싶어할 것 | 친구 | 친구 상세·선물 추천 (NU-06·07) |


## 기능별 처리 흐름 프리뷰

<details>
<summary><strong>1. AI 서버 상태 확인 — 시퀀스 다이어그램과 설계 이유</strong></summary>

### AI 서버 상태 확인

Spring Backend, 컨테이너 플랫폼 또는 모니터링 시스템이 AI 서버의 기본 실행 상태를 확인한다. 헬스체크에서는 비용과 지연이 발생하는 LLM 및 임베딩 API를 호출하지 않는다.

```mermaid
sequenceDiagram
    participant C as Spring 또는 모니터링 시스템
    participant A as AI Server
    participant P as FastAPI Application
    participant D as 카탈로그 DB

    C->>A: GET /health
    A->>P: 애플리케이션 실행 상태 확인
    P->>D: 커넥션 확인
    D-->>P: 응답

    alt 요청 처리 가능
        P-->>A: 정상 상태
        A-->>C: 200 OK
    else 필수 초기화 미완료
        P-->>A: 비정상 상태
        A-->>C: 503 SERVICE_UNAVAILABLE
    end
```

### 설계 이유

- AI 서버가 HTTP 요청을 받을 수 있는지 빠르게 확인한다.
- 반복되는 헬스체크에서 외부 유료 API를 호출하지 않는다.
- LLM 제공자의 일시적인 장애를 AI 서버 프로세스 장애와 구분한다.
- 카탈로그 DB는 모든 추천 경로의 필수 의존성이므로 커넥션만 확인한다. 벡터 검색은 실행하지 않는다.
- 컨테이너 재시작과 배포 상태 판단에 사용할 수 있도록 응답을 단순하게 유지한다.
- 외부 모델 의존성 점검이 필요해지면 `/health`에 포함하지 않고 별도의 readiness 엔드포인트를 검토한다.

</details>

<details>
<summary><strong>2. 취향 대화 — 시퀀스 다이어그램과 설계 이유</strong></summary>

### 니쥬와 대화

사용자의 취향을 폼이 아니라 대화로 수집한다. AI 서버는 세션을 만들어 첫 발화를 반환하고, 이후 턴마다 응답을 스트리밍하면서 이번 턴에 알게 된 취향 항목을 세션 상태에 누적한다.

한 턴은 **모델 호출 두 번**으로 처리된다. 사용자에게 보일 답변을 쓰는 응답 모델과, 그 턴에서 알게 된 것을 JSON으로 뽑는 추출 모델이다. 둘은 서로 다른 시스템 프롬프트와 온도를 쓰고, 사용자가 기다리는 것은 앞의 하나뿐이다.

무엇을 물을지는 모델이 정하지 않는다. 서버가 세션 상태의 개수를 세어 이번 턴의 목표를 정하고 지시문만 내려보낸다.

```mermaid
sequenceDiagram
    participant U as 사용자
    participant F as 프론트엔드
    participant S as Spring Backend
    participant A as AI Server
    participant R as Redis 세션 상태
    participant P as 목표 판정 (서버 로직)
    participant L as 응답 모델
    participant X as 추출 모델

    U->>F: 대화 시작 (NU-04)
    F->>S: 세션 생성 요청
    S->>A: POST /v1/chat/sessions
    A->>P: 첫 턴 목표 판정 (OPENING)
    A->>L: 첫 발화 생성
    A->>R: 세션 생성 (이력·상태 저장)
    A-->>S: 201 sessionId, greeting
    S-->>F: 첫 발화 표시

    loop 최대 20턴
        U->>F: 발화 입력
        F->>S: 턴 전송
        S->>A: POST /v1/chat/sessions/{id}/messages
        A->>R: 세션 상태 로드
        A->>P: 이번 턴 목표 판정 (LLM 미사용)
        P-->>A: 목표 + 지시문

        A->>L: 시스템(불변) + 누적 이력 + 지시문 + 이번 발화
        L-->>A: 응답 스트림
        A-->>S: event: token
        S-->>F: SSE 릴레이
        A->>A: 지시문 누출 절단 · 질문 1개 강제

        A->>X: [STATE] + 직전 AI 발화 + 이번 발화 (구조화 출력)
        X-->>A: 델타 JSON (items·axes·drop)
        A->>A: 병합 · 정정 · 상한 초과분 방출
        A->>R: 세션 상태 저장
        A-->>S: event: done (turn, canClose)
    end
```

### 내부 처리 순서

```text
Redis에서 세션 상태 로드
→ 서버가 이번 턴 목표를 정한다 (개수 기반 규칙, LLM 미사용)
→ 응답 모델 호출: [시스템(불변)] + [누적 이력] + [지시문 + 이번 발화]
→ 토큰을 SSE로 흘려보낸다
→ 응답 후처리: 지시문 누출 절단, 물음표 2개 이상이면 첫 질문까지만
→ 추출 모델 호출: [STATE] 블록 + 직전 AI 발화 + 이번 발화 → 델타 JSON
→ 병합·정정·방출 후 Redis 저장
→ done 이벤트로 턴 수와 종료 가능 여부 전달
```

응답과 추출은 **분리된 두 호출**이다. 하나의 응답을 구분자로 잘라 쓰지 않는다.

### 설계 이유

- 취향을 폼으로 물으면 사용자가 성실하게 채우지 않는다. 대화를 통해 사용자를 유도한다
- 대화와 JSON 정리를 한 모델에 같이 시키지 않는다. 양식 설명이 응답 프롬프트를 키워 TTFT를 늦추고, 성격이 다른 두 일이라 호출을 나누어 각각에 다른 모델과 온도(응답 0.7 · 추출 0.1)를 줄 수 있고, 구조화 출력과 예시 턴을 추출 쪽에만 붙일 수 있다.
- 추출은 비동기로 처리가능하며 사용자의 병목이 생기지 않는다. 응답 스트림이 끝난 뒤에 돌기 때문에 프롬프트가 길어도 되고, 실패해도 그 턴만 빈 델타로 넘어간다.
- 델타 형식은 `response_format: json_schema`(strict)로 강제한다. 구분자 뒤에 JSON을 붙이게 하면 형식이 흔들리고, 그 실패가 사용자에게 보이는 스트림 안에서 터진다.
- 취향 항목은 대화가 끝난 뒤 한 번에 뽑지 않고 턴마다 즉시 누적한다. `[STATE]` 블록이 추출 모델의 유일한 기억이므로 갱신이 늦으면 이미 들은 것을 다시 낸다.
- **대화 원문은 자르지 않고 20턴까지 그대로 쌓는다.** 슬라이딩 윈도우는 토큰을 아끼지만, 창이 한 턴 밀리는 순간 프롬프트 접두사가 바뀌어 KV 캐시가 통째로 깨진다. 턴 상한이 20이라 누적해도 크지 않고, 캐시된 접두사에 신규 토큰만 얹는 쪽이 매 턴 전량 재프리필보다 싸다.
- 프롬프트는 `[시스템(불변)] → [누적 이력] → [이번 턴 지시 + 발화]` 순서를 지킨다. 매 턴 바뀌는 것을 앞에 두면 뒤의 이력까지 캐시가 무효화된다. 지시문을 시스템 프롬프트에 넣지 않는 이유가 이것이다.
- 응답 모델에는 `[STATE]` 블록 전체를 주지 않는다. 앞 이야기를 이어갈 수 있도록 최근 항목 몇 개만 짧게 넘긴다. 전체 상태는 추출 모델의 입력이다.
- 지시문은 사용자 발화 안에 넣지 않고 별도 system 메시지로 꼬리에 붙인다. 발화에 섞으면 모델이 그것을 사용자 말로 보고 그대로 읽어준다.
- 응답이 길어 전체 생성을 기다리면 사용자가 화면이 멈췄다고 느끼므로 토큰 단위로 흘려보낸다.
- 대화 종료 판정은 서버가 한다. 모델이 종료를 선언하면 취향이 충분히 모이기 전에 대화를 끝내기 때문이다.

### 이번 턴에 무엇을 물을지는 서버가 정한다

모델에게 사용자 맥락을 알아서 파악하는 대신 세션 상태의 개수를 세는 determinstic한 규칙으로 설계한다.

| 목표 | 나오는 조건 |
|---|---|
| `OPENING` | 첫 턴 |
| `INTEREST` | 검색용(`query` 역할) 항목 3개 미만 |
| `INTEREST_VIA_ROUTINE` | 직접 질문이 두 번 무성과 → 일과 이야기에서 캔다 |
| `DISLIKE` | 필터 항목(기피·제약) 0개이고 3턴 경과 |
| `GEAR` | 검색용 1개 이상인데 보유·선호가 2개 미만 |
| `DEEPEN` | 확신 0.6 이상 항목 2개 미만 |
| `WRAP` | 턴 상한 도달 · 종료 조건 충족(8턴 이후) · 이탈 신호 |

- 같은 목표가 반복되면 **지시문을 시도 횟수마다 바꾼다.** 같은 것을 다른 각도로 묻기 위해서다.
- 세 번 물었는데 하나도 못 건진 목표는 접고 다음으로 넘어간다. 이 장치가 없으면 대화가 같은 질문에 갇힌다.
- 선물·상품 질문은 목표에 두지 않는다. 선물 받으려는 대화로 느끼는 순간 답이 꾸며진다. `wants`·`unaffordable`은 대화 중 저절로 나오면 줍기만 한다.
- 이탈은 발화 길이로 본다. 최근 3턴이 계속 짧아지고 마지막이 12자 미만이면 더 묻지 않고 마무리로 넘어간다.

### 모델이 내지 않는 것은 서버가 채운다

`linkRole`(검색·배제·가중), `visibility`(공개 범위), `intentType` 기본값은 `field`에서 결정적으로 파생된다. 매 턴 모델에게 분류시키면 토큰이 늘고 판단이 흔들리므로 서버가 규칙으로 채운다.

항목 수도 서버가 관리한다. 세션당 `items` 12개·`axes` 3개가 상한이고, 넘으면 확신도·최초 언급 시점·갱신 경과로 점수를 매겨 낮은 것부터 버린다. 다만 `dislikes`·`constraints`와 보류 신호(`deferralReason`)가 붙은 항목은 방출하지 않는다. 개수가 적고 하나 빠지면 오답이 나오는 칸이기 때문이다.

응답 규칙도 프롬프트에만 맡기지 않는다. 지시문이 답변에 섞여 나오면 그 지점부터 잘라내고, 물음표가 둘 이상이면 첫 질문까지만 남긴다. "한 턴에 질문 하나"는 프롬프트와 코드 양쪽에서 강제한다.

</details>

<details>
<summary><strong>3. 취향 추출과 리스트 생성 — 시퀀스 다이어그램과 설계 이유</strong></summary>

### 취향 추출과 리스트 생성

대화가 끝나면 세션 상태를 취향 프로필로 확정하고, 요약문과 `self`·`gift` 두 리스트를 한 번에 만든다. NU-04의 "분석 중" 화면이 기다리는 구간이 여기다.

```mermaid
sequenceDiagram
    participant F as 프론트엔드
    participant S as Spring Backend
    participant A as AI Server
    participant J as 추출 작업 큐
    participant L as LLM 및 임베딩
    participant D as 카탈로그 DB

    F->>S: 대화 종료
    S->>A: POST /v1/chat/sessions/{id}/close
    A->>J: 작업 등록, 세션 원문 삭제
    A-->>S: 202 jobId, pollAfterMs

    J->>L: 취향 프로필 확정 및 요약 생성
    J->>L: query 역할 항목 임베딩
    J->>D: 벡터 검색 및 하드필터
    J->>J: self·gift 스코어, 다양성 선별
    J->>L: 모드별 추천 이유 생성

    loop 완료까지 폴링
        S->>A: GET /v1/extractions/{jobId}
        alt 처리 중
            A-->>S: 200 running, progress
        else 완료
            A-->>S: 200 succeeded, profile + lists
        end
    end

    S->>S: 프로필과 두 리스트 저장
    S-->>F: 분석 완료
```

### 내부 처리 순서

```text
세션 상태를 프로필로 확정
→ query 역할 항목을 상품 검색 문장으로 재작성
→ lifestyle 항목에서 파생 쿼리 생성 (self 전용)
→ 요약문 생성 (친구 공개 항목만)
→ 검색 문장 임베딩
→ 벡터 검색 및 속성 사전 필터
→ 후보 합집합 및 근거 누적
→ 시간 감쇠 적용
→ self·gift 스코어 계산 (분기 1)
→ 최소 점수 컷
→ 다양성 선별
→ 모드별 추천 이유 생성 (분기 2)
→ 프로필 + 두 리스트(need와 want) 반환
```

### 설계 이유

- 추출·요약·리스트 생성이 이어서 돌기 때문에 지연이 길고 편차가 크다. 동기로 두면 타임아웃 값을 정할 수 없으므로 작업 등록 후 폴링으로 나눈다.
- 두 상품 리스트를 이 시점에 함께 만든다. 리스트는 유니크하기 때문에 누가 언제 보든 결과가 같고, 화면 진입마다 다시 계산할 이유가 없다.
- 검색과 하드필터는 두 모드가 공유하고 스코어 함수와 이유 생성 프롬프트만 분기한다. 모드별로 엔드포인트를 나누지 않는다.
- 추천 이유는 상품 단위가 아니라 **검색 쿼리 단위**로 만든다. 같은 취향 문장에서 같은 유사도 대역으로 걸린 상품들은 사실상 같은 이유로 뽑힌 것이라, 상품마다 문장을 새로 생성하면 같은 말을 다르게 쓰는 데 호출을 쓰게 된다. 쿼리마다 한 번 생성해 그 쿼리에 걸린 상품이 공유한다.
- 세션 원문은 `close` 시점에 즉시 지운다. AI 서버는 대화 원문을 보관하지 않는다.(추천 시스템 고도화에 사용할수 있기 때문에 개인정보 처리 방침에 대한 내용을 공지하고 원문을 저장할지 고민중인 부분)
- 작업 결과는 완료 후 10분간만 보관한다. 백엔드가 받아 저장하면 AI 서버에 남길 이유가 없다.
- 취향 항목을 그대로 임베딩하지 않는다. 사용자는 "짐 많아지는 게 싫어요"라고 말하고 상품 설명에는 "초경량 220g 접이식"이라고 적혀 있어 겹치는 어휘가 없다. 검색 전에 상품 설명과 같은 결의 문장으로 바꾼다.
- 생활 맥락(`lifestyle`)은 그대로 검색하면 엉뚱한 것이 걸린다("1인 가구" → "1인용 밥솥"). 그 생활에서 반복되는 상황을 뽑고 그 상황에 필요한 물건으로 파생시킨다. 파생 쿼리는 `self` 리스트에만 쓴다. 수면, 스트레스 같은 개인적인 감정을 친구에게 노출시키지 않는다
- 검색 문장이 어느 리스트로 가는지도 `field`에서 파생된다. `unaffordable`은 `gift`, `consumables`는 `self`, 나머지는 양쪽이다.
- 요약문에는 `lifestyle`을 넣지 않는다. 친구가 읽는 글이므로 `visibility`가 `friends`인 관심사·선호·기피만 재료로 쓴다. 요약은 스키마를 채우는 일이 아니라 글을 쓰는 일이라 추출 모델이 아닌 응답 모델에 맡긴다.
- 부분 실패를 전체 실패로 만들지 않는다. 추천 이유 생성이 실패해도 신호 나열 기본 문구로 대체하고 추천 자체는 반환한다.

### 사용자 대기가 발생하는 구간

| 화면 | AI 서버 호출 |
|---|---|
| NU-04 대화 | `messages` (SSE 릴레이) |
| NU-04 분석 중 | `close` → `extractions` 폴링 |
| NU-03 메인 | 없음. 저장된 `self` 리스트 조회 |
| NU-06 친구 상세 | 없음. 저장된 요약·칩·리스트 조회 |
| NU-07 선물 추천 | 없음. 예산 조절바는 클라이언트 필터 |

대화와 분석을 빼면 사용자가 AI 서버를 기다리는 화면이 없다.

</details>

<details>
<summary><strong>4. 추천 리스트 재생성 — 시퀀스 다이어그램과 설계 이유</strong></summary>

### 추천 리스트 재생성

이미 저장된 프로필로 리스트를 다시 만든다. 화면 진입 시 호출하는 엔드포인트가 아니며, 프로필·카탈로그·피드백이 바뀌었을 때 백엔드가 부른다.

```mermaid
sequenceDiagram
    participant T as 재생성 트리거
    participant S as Spring Backend
    participant A as AI Server
    participant L as LLM 및 임베딩
    participant D as 카탈로그 DB

    T->>S: 프로필 변경 · 주간 배치 · 피드백 누적 · TTL 만료
    S->>A: POST /v1/recommendations (mode, profile, feedbackSummary)
    A->>L: query 역할 항목 임베딩
    A->>D: 벡터 검색 및 하드필터
    D-->>A: 후보 300~500

    alt 최소 점수를 넘는 후보 있음
        A->>A: 모드별 스코어 및 다양성 선별
        A->>L: 추천 이유 생성
        A-->>S: 200 items, funnel
    else 전량 미달
        A-->>S: 200 items 빈 배열, emptyReason
    end

    S->>S: 리스트 교체 저장
```

### 내부 처리 순서

```text
프로필 수신 및 검증
→ query 역할 항목 임베딩
→ 벡터 검색 및 속성 사전 필터
→ 제외 조건과 constraints 하드필터
→ 시간 감쇠 및 모드별 스코어
→ 최소 점수 컷
→ 다양성 선별 (가격대 → 신호 → 카테고리)
→ 추천 이유 생성
→ 응답 검증 및 정제
```

### 설계 이유

- 리스트를 미리 만들어 백엔드가 저장하므로, 친구 목록을 훑는 동안 한 명을 누를 때마다 추천 이유 생성을 기다리는 일이 없다.
- `limit` 기본값은 화면 노출 개수가 아니라 저장할 개수다. NU-07 예산 조절바가 저장된 목록 위에서 도는 클라이언트 필터라, 적게 저장하면 예산을 좁혔을 때 결과가 0이 된다. 한 모드당 20개이며, 한 번의 취향 추출에서 나오는 상품은 `self`·`gift` 합쳐 최대 40개다. 두 리스트는 같은 후보 풀에서 뽑히므로 상품이 겹칠 수 있고, 그래서 실제 고유 상품 수는 40개보다 적다.
- 요청에 예산·관계·상황 입력이 없다. 리스트는 프로필 마다 다른 유니크한 함수이다. 관계를 나타내는 스키마가 없기 때문에 모두가 자신의 취향 관심사 요약 프로필을 볼수 있다.
- 최소 점수 컷을 둔다. 자체 DB에서 검색하면 딱 맞는 상품이 없어도 "가장 가까운 것"은 항상 나오므로, 기준이 없으면 관련 없는 상품으로 목록을 채우게 된다.
- 결과 0건은 장애가 아니므로 `200`과 빈 `items`를 반환하고 `emptyReason`으로 원인을 구분한다.
- `funnel`을 함께 반환한다. 결과가 이상할 때 어느 단계에서 후보가 줄었는지 알 수 있어야 다음에 무엇을 고칠지 데이터로 정할 수 있다.

### 리스트를 다시 만드는 시점

| 트리거 | 이유 |
|---|---|
| 새 대화로 취향/관심사가 업데이트 되어 프로필이 변경될때 | 필수. 보통은 추출 응답이 두 리스트를 함께 돌려주므로 별도 호출이 불필요하다 |
| 카탈로그 주간 배치 | 신상품 유입 반영 |
| 피드백 누적 | 순위 보정값이 바뀜 |
| TTL 7일 경과 | 카탈로그 스냅샷 노후화 |

</details>

<details>
<summary><strong>5. 피드백 수집 — 시퀀스 다이어그램과 설계 이유</strong></summary>

### 피드백 수집 - v3이후 고도화 내용

사용자가 추천 상품에 남긴 반응을 받아, 백엔드가 프로필과 제외 목록에 무엇을 반영해야 하는지 알려준다.

```mermaid
sequenceDiagram
    participant U as 사용자
    participant F as 프론트엔드
    participant S as Spring Backend
    participant A as AI Server

    U->>F: 좋아요 · 싫어요 · 이미 있음 (NU-08)
    F->>S: 피드백 전송
    S->>A: POST /v1/recommendations/{id}/feedback
    A->>A: 귀인 대상 판정 (상품 · 취향 항목 · 매핑)
    A-->>S: 200 accepted, effects
    S->>S: effects대로 프로필과 제외 목록 갱신
    Note over S,A: 다음 리스트 재생성 요청에 feedbackSummary로 반영
```

### 설계 이유

- 프로필 저장 주체는 백엔드이므로 AI 서버는 값을 직접 바꾸지 않고 무엇을 바꿔야 하는지만 `effects`로 알려준다.
- 같은 싫어요라도 귀인 대상이 다르다. 특정 상품 한 건인지, 취향 항목 자체인지, 취향 노드와 카테고리의 매핑 문제인지를 구분해야 다음 추천이 개선된다.
- `already_have`는 취향이 틀렸다는 신호가 아니라 맞았다는 신호다. 상품은 제외하되 `confidence`는 낮추지 않는다.
- 피드백은 즉시 리스트를 다시 만들지 않는다. 누적된 뒤 재생성 트리거에서 한 번에 반영한다.

</details>

<details>
<summary><strong>6. 카탈로그 운영 — 설계 이유</strong></summary>

### 카탈로그 커버리지

운영용 엔드포인트다. 취향 노드 대비 상품이 부족한 구간을 알려준다. 상품 개수만 세면 이미 많은 카테고리를 계속 더 수집하게 되므로, 노드 단위 커버리지와 가격대 분포를 함께 본다.

</details>

## API 계약 한눈에 보기

### 기능 분류

엔드포인트 9개는 6개 기능으로 묶인다. 번호는 위 프리뷰의 번호와 같다.

| # | 기능 | 하는 일 | 엔드포인트 | 화면 | 사용자 대기 |
|---|---|---|---|---|---|
| 1 | AI 서버 상태 확인 | 프로세스와 필수 의존성이 살아 있는지 확인 | 1개 | 없음 (운영) | 없음 |
| 2 | 취향 대화 | 대화로 취향을 수집하고 턴마다 세션 상태에 누적 | 3개 | NU-04 | **있음** — SSE 스트리밍 |
| 3 | 취향 추출과 리스트 생성 | 대화를 프로필로 확정하고 두 리스트를 함께 생성 | 2개 | NU-04 | **있음** — "분석 중" 폴링 |
| 4 | 추천 리스트 재생성 | 저장된 프로필로 한 모드의 리스트를 갱신 | 1개 | NU-03·06·07 | 없음 (백엔드 트리거) |
| 5 | 피드백 수집 | 사용자 반응을 받아 백엔드가 반영할 변경을 반환 | 1개 | NU-08 | 없음 |
| 6 | 카탈로그 운영 | 취향 노드 대비 수집이 필요한 구간 집계 | 1개 | 운영 | 없음 |

사용자가 AI 서버를 기다리는 기능은 2와 3뿐이다. 4~6은 백엔드나 배치가 부르므로 응답 시간이 화면 체감에 직접 걸리지 않는다. 단계 2의 최적화 대상도 이 두 기능에 한정된다.

### 엔드포인트 목록

| Request Method | URL | 기능 설명 |
|---|---|---|
| GET | `/health` | 서버 상태 확인 |
| POST | `/v1/chat/sessions` | 대화 세션 생성 |
| POST | `/v1/chat/sessions/{session_id}/messages` | 대화 턴 전송 및 응답 스트리밍 |
| DELETE | `/v1/chat/sessions/{session_id}` | 대화 세션 폐기 |
| POST | `/v1/chat/sessions/{session_id}/close` | 대화 종료 및 취향 추출 시작 |
| GET | `/v1/extractions/{job_id}` | 취향 추출 상태 및 결과 조회 |
| POST | `/v1/recommendations` | 추천 리스트 재생성 |
| POST | `/v1/recommendations/{recommendation_id}/feedback` | 추천 피드백 수집 |
| GET | `/v1/catalog/coverage` | 카탈로그 커버리지 조회 |

행 순서는 아래 「API별 요청·응답 계약」의 순서와 같다.

### 처리 방식 분류

같은 기능 안에서도 처리 방식이 갈린다. 백엔드가 호출 코드를 짤 때 이 표를 먼저 본다.

| 처리 방식 | API | 이유 |
|---|---|---|
| 동기 | `/health`<br>`POST /chat/sessions`<br>`DELETE /chat/sessions/{id}`<br>`/recommendations/{id}/feedback`<br>`/catalog/coverage` | 응답이 짧고 지연 편차가 작다 |
| 동기 · 무거움 | `POST /v1/recommendations` | 벡터 검색과 이유 생성이 들어가 수 초가 걸린다. 사용자 대기 경로가 아니라 유지한다 |
| 스트리밍 (SSE) | `POST /chat/sessions/{id}/messages` | 응답이 길어 전체 생성을 기다리면 화면이 멈춘 것처럼 보인다 |
| 비동기 (202 + 폴링) | `POST /chat/sessions/{id}/close`<br>`GET /v1/extractions/{jobId}` | 추출·요약·리스트 2벌이 이어서 돌아 지연 편차가 크다 |

### 상태를 가지는 API

| 구분 | API | 상태 |
|---|---|---|
| 상태 있음 | 기능 2·3 | Redis 세션 (유휴 30분, 최대 2시간), 추출 작업 (완료 후 10분) |
| 상태 없음 | 기능 1·4·5·6 | 요청마다 독립. `sessionId`를 사용하지 않는다 |

`NU-03`~`NU-12`는 서비스 화면 번호이고, 엔드포인트의 `/v1`은 API 계약 버전이다. 상세 설계 문서가 v3까지 개정되었지만 계약 자체는 아직 첫 버전이므로 `/v3` 경로를 새로 파지 않는다.

대화(기능 2·3)를 빼면 사용자가 AI 서버를 기다리는 화면이 없다. 나머지 화면은 백엔드가 저장한 리스트를 조회하므로, `recommendations`는 화면 진입 API가 아니라 갱신 API다.

---

## 핵심 API 설계

### 공통 설계 원칙

| 구분 | 설계 원칙 |
|---|---|
| 호출 방향 | 프론트엔드는 AI Server를 직접 호출하지 않으며, 모든 요청은 `Frontend → Spring Backend → AI Server` 순서로 전달한다. 대화 스트리밍도 백엔드가 받아 프론트엔드로 릴레이한다. |
| 인증·인가 | 사용자 인증과 친구 관계 권한 검사는 Spring Backend가 담당한다. AI Server는 `Authorization: Bearer {SERVICE_TOKEN}`으로 백엔드만 인증하고, 요청 본문의 `userId`를 식별자로 신뢰한다. |
| AI Server 책임 | 대화 진행, 취향 추출, 벡터 검색, 랭킹, 추천 이유 생성, 응답 검증과 정제를 담당한다. |
| 데이터 소유 | AI Server는 사용자 데이터를 저장하지 않는다. 취향 프로필과 추천 리스트는 백엔드가 소유하고, AI Server는 요청마다 받아 계산하고 돌려준다. |
| 소유 예외 | 상품 카탈로그만 AI Server가 소유한다. 상품 벡터가 임베딩 모델 버전에 묶여 있어 분리하면 버전 정합을 맞출 수 없다. |
| 휘발성 상태 | 대화 세션은 Redis에, 추출 작업 결과는 완료 후 10분만 보관한다. 세션 원문은 종료 시 즉시 삭제한다. |
| 대화 맥락 | 대화는 `sessionId`로 구분한다. 추천과 피드백은 대화 맥락을 사용하지 않는 독립 요청이다. |
| 모드 분기 | `self`와 `gift`는 검색·하드필터·다양성 선별을 공유하고, 스코어 함수와 이유 생성 프롬프트에서만 갈라진다. 엔드포인트를 나누지 않는다. |
| 사전 계산 | 추천 리스트는 화면 진입 때 계산하지 않고 미리 만들어 백엔드가 저장한다. 리스트가 프로필 주인만의 함수이기 때문이다. |
| 외부 결과 검증 | LLM 출력은 신뢰하지 않는다. 상품은 반드시 카탈로그에 존재하는 것만 반환하고, 응답 스키마의 필수 필드와 형식을 검증한다. |
| 실패 처리 | 요청 오류, 세션 오류, 모델 장애, 카탈로그 장애를 구분한다. 부분 실패는 전체 실패로 만들지 않는다. 추천 결과가 없는 경우는 장애가 아니므로 `200`과 `items: []`를 반환한다. |
| 프라이버시 | `gift` 응답에서는 `matchedSignals[].value`를 `null`로 두고 `label`만 반환한다. 원문 표현이 그대로 나가면 친구가 대화 내용을 역추론할 수 있다. |
| 버전 | 상세 설계 문서 버전(v1·v2·v3)과 API 계약 버전 `/v1`은 서로 다른 개념이다. |

## 공통 데이터 계약

### 표기 규칙

필드 표는 `필드 | 타입 | 설명` 3열로 통일한다. 아무 표기가 없으면 **필수**이며, 그렇지 않은 것만 설명 앞에 표기한다.

| 표기 | 의미 |
|---|---|
| (표기 없음) | 필수. 요청에는 반드시 포함하고, 성공 응답에는 항상 반환한다 |
| `선택.` | 요청에서 생략할 수 있다. 값이 제공되면 타입과 제약을 지켜야 한다 |
| `조건부 필수.` | 특정 조건이 성립할 때만 포함하거나 반환한다 |
| `또는 null` | 타입 열에 표기한다. 필드는 항상 반환하지만 값이 없으면 `null`이다 |

공통 헤더는 다음과 같다.

| 헤더 | 값 | 적용 |
|---|---|---|
| `Authorization` | `Bearer {SERVICE_TOKEN}` | 모든 엔드포인트. `/health` 제외 |
| `Content-Type` | `application/json` | 요청 본문이 있는 모든 엔드포인트 |
| `Accept` | `text/event-stream` | 턴 전송에만 적용 |

### `TasteProfile` 객체

취향 프로필은 백엔드가 저장하고 AI Server가 요청마다 받는다. 10개의 취향 배열과 요약, 대비 축으로 구성된다.

| 배열 | 정의 | 역할 |
|---|---|---|
| `interests` | 좋아하는 대상 | 검색어 |
| `hobbies` | 직접 하는 활동 | 검색어 |
| `preferences` | 상품의 속성 선호 (색·소재·무게·브랜드) | 순위 조정 |
| `lifestyle` | 생활 맥락 (1인 가구·재택) | 순위 조정 |
| `wants` | 갖고 싶다고 말한 것 | 검색어 · want 신호 |
| `unaffordable` | 갖고 싶은데 사지 않은 것 | 검색어 · 가장 강한 선물 신호 |
| `consumables` | 떨어지면 다시 사는 것 | 검색어 · need 신호 |
| `owned` | 이미 갖고 있는 것 | 배제 |
| `dislikes` | 싫어하는 것 | 배제 |
| `constraints` | 알레르기·사이즈 등 불가 조건 | 배제 |


### `ProfileItem` 객체

| 필드 | 타입 | 설명 |
|---|---|---|
| `value` | string | 사용자 어휘 그대로 저장한 취향 값. 최대 20자 |
| `confidence` | number | 0.0~1.0 |
| `linkRole` | string | `query`(검색) · `filter`(배제) · `weight`(가중) |
| `visibility` | string | `private` · `friends` · `public` |
| `intentType` | string | `need` · `want` · `both` |
| `deferralSignal` | boolean | 보류된 욕구인지 여부 |
| `deferralReason` | string 또는 null | 조건부 필수. `deferralSignal`이 참일 때 `justification` · `price` · `timing` |
| `evidence` | string | 발화에서 잘라낸 근거 조각. 최대 40자 |
| `taxonomyPath` | array&lt;string&gt; 또는 null | 택소노미 매핑 결과. 매핑 실패는 오류가 아니며 `null`로 둔다 |
| `firstSeenAt` | string(ISO8601) | 최초 관측 시각 |
| `updatedAt` | string(ISO8601) | 최종 갱신 시각 |

`deferralReason`에 따라 선물 신호의 강도가 다르다.

| `deferralReason` | 예 | 가중치 |
|---|---|---|
| `justification` | "나한테 사주긴 좀 그래" | 1.5 — 돈이 있어도 스스로 해결되지 않음 |
| `price` | "비싸서 못 샀어" | 1.4 |
| `timing` | "언젠가 사고 싶어" | 1.15 |

`value`를 카테고리로 정규화하지 않는다. "캠핑장에서 핸드드립"을 "아웃도어 > 캠핑"으로 바꿔 저장하면 이 사람과 캠핑 영상만 보는 사람이 똑같아진다. 취향의 구체성이 곧 선물 성공률이므로 이 손실이 크다.

### 추천 공통 응답

추출 결과 조회와 추천 리스트 재생성은 동일한 추천 결과 구조를 사용한다. 각 API의 성공 응답에서는 아래의 `items`와 `item` 필드를 함께 참조한다.

| 필드 | 타입 | 설명 |
|---|---|---|
| `recommendationId` | string | 피드백 수집 시 참조하는 리스트 식별자 |
| `generatedAt` | string(ISO8601) | 생성 시각 |
| `mode` | string | `self` 또는 `gift` |
| `priceRange` | object 또는 null | 목록의 가격 분포. 결과가 없으면 `null` |
| `items` | array&lt;item&gt; | 한 모드의 추천 목록. 최소 0개, 기본 최대 20개 |
| `emptyReason` | string 또는 null | `items`가 비었을 때의 원인 |
| `suggestion` | string 또는 null | 조건부 필수. 결과 없음 화면에서 안내할 행동 |
| `funnel` | object | 단계별 잔존 후보 수 |

#### `item` 객체

| 필드 | 타입 | 설명 |
|---|---|---|
| `productId` | string | 카탈로그 상품 식별자 |
| `title` | string | 상품명 |
| `price` | integer | 원화 가격 |
| `imageUrl` | string | HTTPS 상품 이미지 URL |
| `productUrl` | string | 상품 상세 페이지 HTTPS URL |
| `category` | string | 카탈로그 카테고리 |
| `priceBand` | integer | 가격대 구간. 다양성 선별과 조절바에 사용 |
| `rank` | integer | 0부터 시작하는 순위 |
| `score` | number | 모드별 최종 스코어 |
| `reason` | string | 이 사람과 이 상품이 어울리는 이유. 상품마다 새로 쓰지 않고, 같은 검색 쿼리에 걸린 상품은 같은 문장을 공유한다 |
| `matchedSignals` | array&lt;object&gt; | 이 상품이 걸린 취향 신호 |
| `ranking` | object | 스코어 인자와 랭커 버전 |

`matchedSignals`의 각 항목은 `field`, `value`, `label`, `tasteNodeId`, `via`, `similarity`, `contribution`을 가진다. `gift` 모드에서는 `value`가 항상 `null`이다.

```json
{
  "recommendationId": "r_5f6g",
  "generatedAt": "2026-09-02T14:45:00Z",
  "mode": "gift",
  "priceRange": { "min": 12000, "max": 185000, "currency": "KRW" },
  "items": [
    {
      "productId": "p_1234",
      "title": "티타늄 더블월 머그컵 350ml",
      "price": 148000,
      "imageUrl": "https://cdn.example.com/p1234.jpg",
      "productUrl": "https://example.com/products/1234",
      "category": "캠핑식기",
      "priceBand": 3,
      "rank": 0,
      "score": 0.809,
      "reason": "직접 사기엔 조금 망설여지는 물건이에요. 캠핑에서 커피 내려 드시는 걸 좋아해서 오래 쓸 수 있는 컵을 골랐어요.",
      "matchedSignals": [
        {
          "field": "unaffordable",
          "value": null,
          "label": "캠핑 장비",
          "tasteNodeId": "outdoor.camping.camping_dish",
          "via": "vector_content",
          "similarity": 0.87,
          "contribution": 0.42
        }
      ],
      "ranking": {
        "mode": "gift",
        "factors": { "wantSignal": 0.74, "deferralWeight": 1.5, "giftability": 0.81 },
        "rankerVersion": "gift-1.0.0"
      }
    }
  ],
  "emptyReason": null,
  "funnel": { "retrieved": 412, "afterHardFilter": 268, "afterScoreFloor": 91, "returned": 20 }
}
```

추천 가능한 상품이 없으면 오류 대신 다음과 같이 반환한다.

```json
{
  "recommendationId": "r_5f6h",
  "generatedAt": "2026-09-02T14:46:00Z",
  "mode": "gift",
  "priceRange": null,
  "items": [],
  "emptyReason": "NO_RELEVANT_CANDIDATE",
  "suggestion": "MORE_CONVERSATION",
  "funnel": { "retrieved": 180, "afterHardFilter": 132, "afterScoreFloor": 0, "returned": 0 }
}
```

| `emptyReason` | 의미 | 화면 대응 |
|---|---|---|
| `NO_PROFILE_SIGNAL` | 프로필에 `query` 역할 항목이 없어 검색을 시작할 수 없음 | 대화로 유도 |
| `ALL_EXCLUDED` | 후보가 제외 조건과 `constraints`에 전부 걸림 | 제외 조건 조정 안내 |
| `NO_RELEVANT_CANDIDATE` | 후보는 있었지만 최소 점수를 넘는 것이 없음 | 대화로 유도 또는 카탈로그 확충 |
| `CATALOG_GAP` | 해당 취향 노드에 상품이 부족함 | 대화로 유도. 운영 신호로도 사용 |

### 공통 오류 응답

| 필드 | 타입 | 설명 |
|---|---|---|
| `code` | string | 백엔드 분기용 상위 오류 코드 |
| `message` | string | 사용자에게 전달할 수 있는 오류 안내 문구 |
| `retryable` | boolean | 동일 요청 재시도로 회복 가능한지 여부 |
| `requestId` | string | 로그 추적용 요청 식별자 |
| `details` | object 또는 null | 세부 원인과 제한값. 추가 정보가 없으면 `null` |

```json
{
  "code": "LLM_UNAVAILABLE",
  "message": "일시적인 오류입니다. 잠시 후 다시 시도해 주세요.",
  "retryable": true,
  "requestId": "req_8f2a",
  "details": null
}
```

전체 오류 코드는 다음과 같다.

| HTTP | `code` | 의미 | `retryable` |
|---|---|---|---|
| `400` | `INVALID_REQUEST` | 스키마 위반, 필수 필드 누락 | false |
| `401` | `UNAUTHORIZED` | 서비스 토큰 없음 또는 불일치 | false |
| `404` | `SESSION_NOT_FOUND` | 세션 없음 또는 만료 | false |
| `404` | `JOB_NOT_FOUND` | 추출 작업 ID 없음 또는 보관 기간 경과 | false |
| `404` | `RECOMMENDATION_NOT_FOUND` | 피드백 대상 리스트 없음 | false |
| `409` | `SESSION_CLOSED` | 이미 종료된 세션에 메시지 전송 | false |
| `422` | `PROFILE_TOO_SPARSE` | 추천에 필요한 최소 신호 부족 | false |
| `429` | `RATE_LIMITED` | 호출 한도 초과 | true |
| `500` | `INTERNAL_ERROR` | 그 외 서버 오류 | true |
| `502` | `LLM_UNAVAILABLE` | LLM API 호출 실패 | true |
| `502` | `EMBEDDING_UNAVAILABLE` | 임베딩 API 호출 실패 | true |
| `503` | `CATALOG_UNAVAILABLE` | 카탈로그 DB 접근 실패 | true |

`EXTRACTION_FAILED`는 HTTP 오류 코드가 아니다. 추출 작업의 결과 상태이므로 `GET /v1/extractions/{jobId}`의 `200` 응답 안에 `status: "failed"`와 함께 담긴다.

### 모델 고유 실패 처리

모델을 쓰는 API라 일반 서버와 다른 실패가 있다. 부분 실패를 전체 실패로 만들지 않는 것이 원칙이다.

| 상황 | 대응 |
|---|---|
| JSON 스키마 위반 | 최대 2회 재시도. 그래도 실패하면 `EXTRACTION_FAILED` |
| 빈 응답 | 스키마 위반과 동일하게 처리 |
| 응답 지연 | 타임아웃 20초, 재시도 1회 |
| 턴 델타 파싱 실패 | 그 턴만 건너뛴다. 답변은 이미 전달됐고 같은 내용이 다음 턴에 다시 나온다 |
| 추천 이유 생성 실패 | 신호 나열 기본 문구로 대체한다. 추천 자체는 실패시키지 않는다 |
| 임베딩 실패 | 해당 항목만 건너뛰고 나머지로 검색한다. 전부 실패하면 `EMBEDDING_UNAVAILABLE` |

오류가 아닌 것은 다음과 같다.

| 상황 | 처리 |
|---|---|
| 추천 결과 0건 | `200` + `items: []` + `emptyReason` |
| 대화 중 취향이 모이지 않음 | `done` 이벤트의 `canClose: false` |
| 택소노미 매핑 실패 | `taxonomyPath: null`로 두고 로그에 쌓는다 |

---

## API별 요청·응답 계약

순서는 위 기능 분류를 따른다. 각 엔드포인트 줄에 소속 기능을 함께 표기한다.

### 1. 헬스 체크

`GET /health` · 기능 1 AI 서버 상태 확인

Spring Backend, 배포 플랫폼 또는 모니터링 시스템이 FastAPI 프로세스와 필수 초기화 상태를 확인한다. 반복 호출에 비용과 지연이 생기지 않도록 LLM과 임베딩 API는 호출하지 않는다. 이 엔드포인트만 서비스 토큰을 요구하지 않는다.

#### 요청

요청 본문과 필수 파라미터가 없다.

#### 응답

| HTTP | 응답 | 의미 |
|---|---|---|
| `200` | `status: "ok"` | HTTP 요청을 처리할 수 있음 |
| `503` | 공통 오류 응답, `code: CATALOG_UNAVAILABLE` | 필수 의존성 초기화가 완료되지 않음 |

```json
{
  "status": "ok",
  "version": "1.0.0",
  "dependencies": { "catalogDb": "ok" },
  "catalog": { "totalProducts": 8420, "lastBatchAt": "2026-09-02T06:00:00Z" }
}
```

| 필드 | 타입 | 설명 |
|---|---|---|
| `status` | string | 정상 상태에서는 `ok` |
| `version` | string | 배포된 AI 서버 버전 |
| `dependencies` | object | 필수 의존성별 상태. 현재는 카탈로그 DB만 포함 |
| `catalog` | object | 카탈로그 규모와 마지막 배치 시각 |

### 2. 대화 세션 생성

`POST /v1/chat/sessions` · 기능 2 취향 대화

취향 수집 대화를 시작하고 첫 발화를 반환한다. 온보딩에서 받은 값은 취향 항목이 아니라 첫 질문의 시드로만 쓴다.

#### 요청 필드

| 필드 | 타입 | 설명 |
|---|---|---|
| `userId` | string | 백엔드가 발급한 사용자 식별자. AI Server는 이 값을 검증하지 않는다 |
| `existingProfile` | TasteProfile 또는 null | 재대화면 기존 프로필을 주입한다. 첫 대화면 `null` |
| `onboarding` | object 또는 null | `seedCategories`, `excludeCategories`, `constraints`를 포함한다 |

```json
{
  "userId": "u_10293",
  "existingProfile": null,
  "onboarding": {
    "seedCategories": ["아웃도어", "커피"],
    "excludeCategories": ["주류"],
    "constraints": ["견과류 알레르기"]
  }
}
```

#### 성공 응답

`201 Created`

| 필드 | 타입 | 설명 |
|---|---|---|
| `sessionId` | string | 이후 턴 전송과 종료에 사용하는 세션 식별자 |
| `greeting` | string | 화면에 먼저 표시할 첫 발화 |
| `maxTurns` | integer | 이 세션의 최대 턴 수. 현재 20 |

```json
{
  "sessionId": "s_7a2b",
  "greeting": "안녕하세요! 요즘 어떻게 지내시는지 궁금해요.",
  "maxTurns": 20
}
```

#### 세션 수명

| 항목 | 값 |
|---|---|
| 저장소 | Redis (`key = sessionId`) |
| 유휴 TTL | 30분 |
| 최대 수명 | 2시간 |
| 최대 턴 수 | 20턴 |
| 유지하는 원문 | 20턴 전량 누적. 창을 잘라내지 않는다 (캐시 접두사 유지) |
| 종료 후 원문 | 즉시 삭제 |

#### 오류 응답

| HTTP | `code` | 발생 조건 |
|---|---|---|
| `400` | `INVALID_REQUEST` | 필수 필드 누락 또는 프로필 스키마 위반 |
| `401` | `UNAUTHORIZED` | 서비스 토큰 없음 또는 불일치 |
| `429` | `RATE_LIMITED` | `userId` 기준 대화 호출 한도 초과 |
| `502` | `LLM_UNAVAILABLE` | 첫 발화 생성을 위한 모델 호출 실패 |

### 3. 턴 전송

`POST /v1/chat/sessions/{sessionId}/messages` · 기능 2 취향 대화

사용자의 한 턴을 전달하고 모델 응답을 토큰 단위로 스트리밍한다. 응답 본문은 `text/event-stream`이며, 백엔드는 이 스트림을 프론트엔드로 릴레이한다.

#### 요청 필드

| 필드 | 타입 | 설명 |
|---|---|---|
| `message` | string, 1~500자 | 사용자가 전송을 확정한 발화 |

```json
{ "message": "주말마다 캠핑 가요" }
```

#### 성공 응답

`200 OK`, `Content-Type: text/event-stream`

| 이벤트 | 페이로드 | 내용 |
|---|---|---|
| `token` | `{"text": "..."}` | 사용자에게 보일 텍스트 조각 |
| `done` | `{"turn": 3, "maxTurns": 20, "canClose": false, "itemCount": 4}` | 턴 종료. `canClose`로 종료 가능 여부 전달 |
| `error` | 공통 오류 응답 | 스트림 도중 실패 |

```text
event: token
data: {"text":"캠핑 좋죠. "}

event: token
data: {"text":"주로 어디로 다니세요?"}

event: done
data: {"turn":3,"maxTurns":20,"canClose":false,"itemCount":4}
```

#### 한 턴을 처리하는 두 호출

턴 하나는 모델 호출 두 번으로 처리된다. 스트림에 실리는 것은 앞의 하나뿐이다.

| 호출 | 출력 | 사용자 대기 | 온도 |
|---|---|---|---|
| 응답 모델 | 사용자에게 보일 텍스트 (스트리밍) | 있음 | 0.7 |
| 추출 모델 | 델타 JSON (구조화 출력) | 없음 | 0.1 |

추출 호출의 입력은 대화 전체가 아니라 세 조각이다.

```text
[지금까지 파악한 것]   ← [STATE] 블록 (items ≤ 12 · axes ≤ 3)
[직전 AI 발화]
[이번 사용자 발화]
```

출력은 `response_format: json_schema`(`strict: true`)로 형식을 강제한다.

```json
{
  "items": [
    { "value": "핸드드립", "field": "hobbies", "confidence": 0.85,
      "evidence": "가서 커피 직접 내려 마시는 게 제일 좋아요",
      "intent": "none", "defer": "none", "urgency": "none" }
  ],
  "axes": [],
  "drop": []
}
```

| 키 | 규칙 |
|---|---|
| `value` | 사용자 어휘 그대로. 물건 이름을 쪼개지 않는다 |
| `field` | `TasteProfile`의 10개 배열 중 하나 |
| `confidence` | 0.0~1.0. 분명히 말했으면 0.8 이상 |
| `evidence` | 발화에서 잘라낸 조각, 최대 40자 |
| `intent`·`defer`·`urgency` | 문장 구조가 분명할 때만 채운다. `none`이면 서버가 `field` 기본값으로 메운다 |
| `axes` | 사용자가 스스로 밝힌 판단 기준 |
| `drop` | 사용자가 정정해 무효가 된 기존 항목 |

한 턴에 `items` 3개를 넘기지 않는다. 델타는 서버가 병합·정정한 뒤 Redis에 반영하고 원본은 버린다. 추출 호출이 실패하면 그 턴은 빈 델타로 넘어가고 대화는 끊기지 않는다. 델타는 SSE에 실리지 않으므로 프론트엔드는 파싱 책임을 지지 않는다.

#### 오류 응답

| HTTP | `code` | 발생 조건 |
|---|---|---|
| `400` | `INVALID_REQUEST` | 메시지 길이 위반 |
| `404` | `SESSION_NOT_FOUND` | 세션 없음 또는 TTL 만료 |
| `409` | `SESSION_CLOSED` | 이미 종료된 세션에 전송 |
| `429` | `RATE_LIMITED` | 대화 60회/분 초과 |
| `502` | `LLM_UNAVAILABLE` | 모델 호출 실패. 스트림이 시작된 뒤라면 `error` 이벤트로 전달 |

### 4. 세션 폐기

`DELETE /v1/chat/sessions/{sessionId}` · 기능 2 취향 대화

사용자가 대화 중 이탈하거나 취소했을 때 호출한다. 추출을 실행하지 않고 세션 원문과 상태를 즉시 삭제한다.

#### 응답

| HTTP | 응답 | 의미 |
|---|---|---|
| `204` | 본문 없음 | 삭제 완료 |
| `404` | 공통 오류 응답, `code: SESSION_NOT_FOUND` | 세션 없음 또는 이미 만료 |

### 5. 세션 종료 및 추출 시작

`POST /v1/chat/sessions/{sessionId}/close` · 기능 3 취향 추출과 리스트 생성

대화를 종료하고 취향 추출·요약 생성·리스트 2벌 생성을 하나의 작업으로 등록한다. 이 시점에 세션 원문을 삭제한다.

#### 요청

요청 본문이 없다.

#### 성공 응답

`202 Accepted`

| 필드 | 타입 | 설명 |
|---|---|---|
| `jobId` | string | 결과 조회에 사용하는 작업 식별자 |
| `status` | string | 등록 직후에는 `pending` |
| `pollAfterMs` | integer | 다음 폴링까지 대기할 시간 |
| `estimatedMs` | integer | 예상 총 소요 시간 |

```json
{ "jobId": "j_9c4d", "status": "pending", "pollAfterMs": 1000, "estimatedMs": 6000 }
```

#### 오류 응답

| HTTP | `code` | 발생 조건 |
|---|---|---|
| `404` | `SESSION_NOT_FOUND` | 세션 없음 또는 만료 |
| `409` | `SESSION_CLOSED` | 이미 종료된 세션 |
| `422` | `PROFILE_TOO_SPARSE` | 취향 항목이 최소 개수에 미달. 대화를 더 유도해야 함 |

### 6. 추출 결과 조회

`GET /v1/extractions/{jobId}` · 기능 3 취향 추출과 리스트 생성

추출 작업의 진행 상태와 결과를 조회한다. 완료 응답에는 취향 프로필과 `self`·`gift` 두 리스트가 함께 담긴다. 결과는 완료 후 10분간 보관하고 지운다.

#### 요청

요청 본문과 쿼리 파라미터가 없다.

#### 성공 응답

`200 OK`. `status`에 따라 본문이 달라진다.

| `status` | 함께 반환하는 필드 |
|---|---|
| `pending` | `pollAfterMs` |
| `running` | `progress`, `pollAfterMs` |
| `succeeded` | `profile`, `lists` |
| `failed` | `error` |

```json
{
  "jobId": "j_9c4d",
  "status": "succeeded",
  "profile": {
    "schemaVersion": "3.0",
    "userId": "u_10293",
    "summary": "캠핑을 다니면서 직접 커피를 내려 마시는 걸 즐깁니다. 가벼운 장비를 선호하고, 향이 강한 제품은 좋아하지 않습니다.",
    "interests": [
      {
        "value": "캠핑",
        "confidence": 0.91,
        "linkRole": "query",
        "visibility": "friends",
        "intentType": "both",
        "deferralSignal": false,
        "evidence": "주말마다 캠핑 가요",
        "taxonomyPath": ["아웃도어", "캠핑"],
        "firstSeenAt": "2026-09-02T14:32:00Z",
        "updatedAt": "2026-09-02T14:32:00Z"
      }
    ],
    "unaffordable": [
      {
        "value": "티타늄 머그컵",
        "confidence": 0.90,
        "linkRole": "query",
        "visibility": "friends",
        "intentType": "want",
        "deferralSignal": true,
        "deferralReason": "justification",
        "evidence": "나한테 그걸 사주긴 좀 그렇더라고요",
        "taxonomyPath": ["아웃도어", "캠핑", "캠핑식기"],
        "firstSeenAt": "2026-09-02T14:38:00Z",
        "updatedAt": "2026-09-02T14:38:00Z"
      }
    ],
    "hobbies": [], "preferences": [], "lifestyle": [], "wants": [],
    "owned": [], "consumables": [], "dislikes": [], "constraints": [],
    "axes": ["직접 손으로 하는 것 ↔ 자동으로 되는 것"]
  },
  "lists": {
    "self": { "...": "추천 공통 응답 (mode: self)" },
    "gift": { "...": "추천 공통 응답 (mode: gift)" }
  }
}
```

```json
{ "jobId": "j_9c4d", "status": "running", "progress": 0.6, "pollAfterMs": 1000 }
```

```json
{
  "jobId": "j_9c4d",
  "status": "failed",
  "error": { "code": "EXTRACTION_FAILED", "message": "취향 추출에 실패했습니다", "retryable": true }
}
```

작업 자체의 실패는 HTTP 오류가 아니라 `200` 응답의 `status: "failed"`로 전달한다. 폴링 경로에서 조회 실패와 작업 실패를 구분하기 위해서다.

#### 오류 응답

| HTTP | `code` | 발생 조건 |
|---|---|---|
| `404` | `JOB_NOT_FOUND` | 작업 ID 없음 또는 보관 기간 10분 경과 |

### 7. 추천 리스트 재생성

`POST /v1/recommendations` · 기능 4 추천 리스트 재생성

저장된 프로필로 한 모드의 리스트를 다시 만든다. 화면 진입 시 호출하는 엔드포인트가 아니다.

#### 요청 필드

| 필드 | 타입 | 설명 |
|---|---|---|
| `userId` | string | 레이트 리밋과 로그 기준 |
| `mode` | string | `self`(NU-03) 또는 `gift`(NU-06·07) |
| `profile` | TasteProfile | 백엔드가 저장한 프로필 전체 |
| `excludeCategories` | array&lt;string&gt; | 선택. 사용자가 설정한 제외 카테고리 |
| `excludeProductIds` | array&lt;string&gt; | 선택. 피드백으로 누적된 제외 상품 |
| `feedbackSummary` | object | 선택. `likedProductIds`, `dislikedProductIds`, `alreadyHaveProductIds`, `hiddenProductIds`, `dislikedSignals` |
| `limit` | integer | 선택. 기본 20. 화면 노출 개수가 아니라 저장할 개수 |

```json
{
  "userId": "u_10293",
  "mode": "gift",
  "profile": { "...": "TasteProfile 전체" },
  "excludeCategories": ["주류"],
  "excludeProductIds": ["p_881"],
  "feedbackSummary": {
    "likedProductIds": ["p_402"],
    "dislikedProductIds": ["p_119"],
    "alreadyHaveProductIds": ["p_555"],
    "hiddenProductIds": [],
    "dislikedSignals": ["캠핑 조명"]
  },
  "limit": 20
}
```

#### 성공 응답

`200 OK`와 추천 공통 응답을 반환한다. `items`가 빈 배열이어도 성공 응답이며 `emptyReason`으로 원인을 구분한다.

#### 오류 응답

| HTTP | `code` | 발생 조건 |
|---|---|---|
| `400` | `INVALID_REQUEST` | `mode` 값 위반, 프로필 스키마 위반 |
| `422` | `PROFILE_TOO_SPARSE` | `query` 역할 항목이 없어 검색을 시작할 수 없음 |
| `429` | `RATE_LIMITED` | 추천 10회/분 초과 |
| `502` | `EMBEDDING_UNAVAILABLE` | 취향 항목 임베딩 전량 실패 |
| `503` | `CATALOG_UNAVAILABLE` | 카탈로그 DB 접근 실패 |

`LLM_UNAVAILABLE`은 이 엔드포인트에서 발생하지 않는다. 추천 이유 생성이 실패하면 기본 문구로 대체하고 추천은 그대로 반환한다.

### 8. 피드백 수집

`POST /v1/recommendations/{recommendationId}/feedback` · 기능 5 피드백 수집

사용자가 추천 상품에 남긴 반응을 받아, 백엔드가 프로필과 제외 목록에 반영할 변경을 알려준다.

#### 요청 필드

| 필드 | 타입 | 설명 |
|---|---|---|
| `productId` | string | 반응 대상 상품 |
| `action` | string | `like` · `dislike` · `already_have` · `hidden` · `purchased` · `gift_satisfied` · `gift_unsatisfied` |
| `matchedSignals` | array&lt;object&gt; | 선택. 귀인 대상을 좁히기 위한 신호. 생략하면 상품 단위로만 반영 |

```json
{
  "productId": "p_1234",
  "action": "already_have",
  "matchedSignals": [
    { "field": "interests", "value": "캠핑장에서 핸드드립", "tasteNodeId": "outdoor.camping.camping_coffee" }
  ]
}
```

#### 성공 응답

| 필드 | 타입 | 설명 |
|---|---|---|
| `accepted` | boolean | 피드백 수용 여부 |
| `appliedToRanking` | boolean | 다음 리스트 생성의 순위 보정에 반영되는지 |
| `effects` | array&lt;object&gt; | 백엔드가 프로필과 제외 목록에 적용할 변경 |

```json
{
  "accepted": true,
  "appliedToRanking": true,
  "effects": [
    { "target": "product", "productId": "p_1234", "change": "exclude" },
    { "target": "profile_item", "value": "캠핑장에서 핸드드립", "change": "move_to_owned", "confidenceChange": 0.0 }
  ]
}
```

#### 피드백 반영 경로

| 피드백 | 귀인 대상 | 반영 |
|---|---|---|
| 특정 상품에만 `dislike` | 상품 | `excludeProductIds` 누적 |
| `already_have` | 상품 + 취향 확인 | 상품 제외, 항목을 `owned`로 이동. `confidence`는 낮추지 않는다 |
| 같은 항목에 `dislike` 반복 | 취향 항목 | `confidence` 하향 |
| 같은 카테고리에 `dislike` 반복 | 취향 노드-카테고리 매핑 | 매핑 가중치 하향 |
| `gift_satisfied` | 조합 전체 | 같은 노드의 유사 상품 가점 |

#### 오류 응답

| HTTP | `code` | 발생 조건 |
|---|---|---|
| `400` | `INVALID_REQUEST` | `action` 값이 열거형에 없음 |
| `404` | `RECOMMENDATION_NOT_FOUND` | `recommendationId`에 해당하는 리스트 없음 |

### 9. 카탈로그 커버리지

`GET /v1/catalog/coverage` · 기능 6 카탈로그 운영

내부 운영용 엔드포인트다. 취향 노드 대비 상품이 부족한 구간을 알려준다.

#### 성공 응답

| 필드 | 타입 | 설명 |
|---|---|---|
| `generatedAt` | string(ISO8601) | 집계 시각 |
| `totalProducts` | integer | 카탈로그 상품 수 |
| `totalNodes` | integer | 취향 노드 수 |
| `nodeCoverage` | number | 상품이 충분한 노드의 비율 |
| `gaps` | array&lt;object&gt; | 보강이 필요한 노드. `nodeId`, `productCount`, `bandsCovered`, `priority` |

```json
{
  "generatedAt": "2026-09-02T06:00:00Z",
  "totalProducts": 8420,
  "totalNodes": 312,
  "nodeCoverage": 0.71,
  "gaps": [
    { "nodeId": "hobby.craft.leather", "productCount": 8,  "bandsCovered": 1, "priority": "high" },
    { "nodeId": "pet.cat.toy",         "productCount": 21, "bandsCovered": 2, "priority": "medium" }
  ]
}
```

상품 개수만 세면 이미 많은 카테고리를 계속 더 수집하게 된다. `gaps`는 노드별 가격대 분포(`bandsCovered`)를 함께 보고 다음 수집 대상을 정한다.

---

## 호출 예시

> 아직 백엔드와 연결하지 않아 실제 호출 테스트는 진행하지 않았다. 아래 응답은 스키마 확인을 위해 작성한 예시이며 실행 결과가 아니다.

```bash
# 1) 세션 생성
curl -X POST https://ai.needu.internal/v1/chat/sessions \
  -H "Authorization: Bearer $SERVICE_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"userId":"u_10293","existingProfile":null,
       "onboarding":{"seedCategories":["아웃도어"],"excludeCategories":[],"constraints":[]}}'
# → 201 { "sessionId": "s_7a2b", "greeting": "...", "maxTurns": 20 }

# 2) 턴 전송 (SSE)
curl -N -X POST https://ai.needu.internal/v1/chat/sessions/s_7a2b/messages \
  -H "Authorization: Bearer $SERVICE_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"message":"주말마다 캠핑 가요"}'
# → event: token / event: done

# 3) 종료 및 추출 시작
curl -X POST https://ai.needu.internal/v1/chat/sessions/s_7a2b/close \
  -H "Authorization: Bearer $SERVICE_TOKEN"
# → 202 { "jobId": "j_9c4d", "status": "pending", "pollAfterMs": 1000 }

# 4) 추출 결과 폴링
curl https://ai.needu.internal/v1/extractions/j_9c4d \
  -H "Authorization: Bearer $SERVICE_TOKEN"
# → 200 { "status": "succeeded", "profile": {...}, "lists": {...} }

# 5) 리스트 재생성
curl -X POST https://ai.needu.internal/v1/recommendations \
  -H "Authorization: Bearer $SERVICE_TOKEN" \
  -H "Content-Type: application/json" \
  -d @request.json
# → 200 { "recommendationId": "r_5f6g", "items": [...], "funnel": {...} }

# 6) 피드백
curl -X POST https://ai.needu.internal/v1/recommendations/r_5f6g/feedback \
  -H "Authorization: Bearer $SERVICE_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"productId":"p_1234","action":"already_have"}'
```

---

## 인증과 권한

프론트엔드에서 AI 서버로 가는 경로가 없으므로 AI 서버는 백엔드 서버와만 연결된다.

| 계층 | 방식 |
|---|---|
| 네트워크 | 프라이빗 서브넷. 외부 인바운드 차단 |
| 인증 | `Authorization: Bearer {SERVICE_TOKEN}` 공유 토큰 |
| 사용자 식별 | 요청 본문의 `userId`. AI 서버는 사용자 인증을 하지 않는다 |
| 레이트 리밋 | `userId` 기준. 대화 60회/분, 추천 10회/분 |
| 시크릿 | LLM·임베딩 API 키, 서비스 토큰, DB 접속 정보는 시크릿 매니저에서 주입한다 |
| 로그 | 요청 본문 전체를 남기지 않는다. 대화 원문이 로그로 새면 원문 미저장 원칙이 무의미해진다 |

클라우드 담당에게 필요한 것은 다음과 같다.

- AI 서버용 프라이빗 서브넷과 백엔드로부터의 인바운드 규칙
- PostgreSQL(pgvector 확장 포함) 인스턴스와 Redis
- 카탈로그 배치용 스케줄러 (수집·속성추출·임베딩)
- 시크릿 매니저
- SSE를 지원하는 로드밸런서 설정 (응답 버퍼링 비활성화)

---



## 미확정 항목

| 항목 | 확정 시점 |
|---|---|
| LLM·임베딩 모델 선정 | 단계 2 추론 성능 최적화 |
| 취향 택소노미 사전 작성 범위 | 카탈로그 초기 수집과 함께 |
| 카탈로그 초기 수집 규모와 신선도 주기 | 카탈로그 배치 설계 |
| 최소 점수 컷 임계값 | 실측 데이터 확보 후 튜닝 |
| `already_have`의 `confidence` 조정 폭 | 피드백 누적 후 |

## 2단계에서 측정해야할 모델 성능 추론 최적화내용


| 구간 | 현재 특성 |
|---|---|
| 대화 턴 (SSE) | 첫 토큰 지연이 체감을 좌우한다 |
| 추출·요약 | 사용자가 "분석 중"으로 기다리는 유일한 구간 |
| 추천 이유 생성 | 리스트 생성에서 가장 무겁다. 사전 계산으로 이미 대기 경로에서 빠져 있다 |

---
