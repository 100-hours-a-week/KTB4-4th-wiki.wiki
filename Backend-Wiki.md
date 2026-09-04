# 프로젝트 이름 Backend Wiki

### [서비스 바로가기](여기에_서비스_URL_삽입)
[Backend Repository](여기에_백엔드_레포_URL_삽입)

<br />

## 목차
> - [개발 일정](#개발-일정)
> - [컨벤션 룰](#컨벤션-룰)
> - [트러블 슈팅](#트러블-슈팅)
> - [ERD](#ERD)
> - [API](#API)
> - [배포 환경 및 CI/CD 파이프라인](#배포-환경-및-CI/CD-파이프라인)
> - [코드 품질 관리 도구](#코드-품질-관리-도구)

<br />

## 개발 일정
| 기간 | 주요 작업 |
|------|-------------|
| MM/DD ~ | 작업 내용 작성 |

<br />

## 컨벤션 룰

### 1. 코드 스타일 가이드
> 예시 <br>
1. EditorConfig 설정

| 설정 항목 | 값 | 설명 |
| -- | -- | -- |
| charset | utf-8 |  |
| end_of_line | lf |  |
| indent_style | space |  |
| insert_final_newline | true |  |
| trim_trailing_whitespace | true |  |
| max_line_length | 120 |  |

### 2. CheckStyle 설정
> 예시 <br>

| 항목 | 규칙 |
| -- | -- |
| 클래스명 |  |
| 변수명 및 메서드명 |  |
| 상수명 |  |
| 패키지명 |  |
| 탭 사용 |  |
| 줄 바꿈 |  |
| 최대 라인 길이 |  |
| 제어문 블록 {} |  |
| 연산자 배치 |  |
| import 순서 |  |
| 주석 스타일 |  |

### 3. 커밋 메시지 컨벤션
> 예시 
<br>

** 커밋 메시지는 type: message 형식을 따르며, 아래의 규칙을 따릅니다. **  

**제목 규칙**

- 제목은 다음 대소문자 스타일 중 하나를 따라야 합니다:
    - sentence-case
    - start-case
    - pascal-case
    - upper-case
    - lower-case
- 제목 끝에 마침표(.)를 사용하지 않습니다.
- 제목은 최소 5자 이상이어야 합니다.
- 전체 헤더는 72자를 초과하지 않아야 합니다.

| 타입 | 설명 |
| -- | -- |
| build |  |
| chore |  |
| content |  |
| docs |  |
| feat |  |
| fix |  |
| refactor |  |
| style |  |
| test |  |
| deploy |  |

#### 커밋 메시지 형식
<pre><code>type: 제목 (#이슈번호)

본문 (선택 사항)

</code></pre>

예시
<pre><code>feat: 기능 요약 (#이슈번호)

기능에 대한 간단한 설명 추가

</code></pre>

### 4. 추가 규칙
> 예시 <br>
<ul>
<li>PR 제목은 커밋 메시지와 동일한 형식을 유지합니다.</li>
<li>한 번의 PR은 하나의 목적을 가져야 합니다.</li>
<li>코드 리뷰를 거친 후 병합을 수행합니다.</li>
</ul>
<p>이 컨벤션을 준수하여 팀의 코드 품질을 유지하고 원활한 협업을 진행합시다!</p>
<!-- notionvc: template-id-placeholder -->

<br />

## 트러블 슈팅
- [1. 트러블 슈팅 제목](링크)

<br />

## ERD
> [ERD 이미지 또는 링크 삽입](https://www.erdcloud.com/d/MSLxyXWx5rwmmwBfz)

### 1. `users`

| 항목 | 내용 |
|---|---|
| 한글 테이블명 | 사용자 |
| 설명 | Kakao OAuth 2.0을 통해 가입한 사용자의 식별 정보, 기본 프로필 및 서비스 이용 상태를 관리하는 테이블이다. |
| 기능적 역할 | 외부 인증 식별자와 서비스 내부 사용자 ID를 연결하고, 프로필/온보딩/계정 상태/마지막 로그인 정보를 관리한다.<br>서비스 내 사용자 관련 데이터의 기준 엔터티 역할을 한다. |
| 주요 관계 | `auth_sessions`, `push_subscriptions`, `calendar_connections`와 1:N, `user_taste_profiles`와 1:1 관계를 가진다.<br>추천/클릭/피드백 테이블을 통해 `products`와 연결된다. |
| PK | `id` |
| FK | 없음 |

#### 컬럼 목록

| 컬럼명 | 데이터 타입 | 제약조건 / 기본값 | PK/FK |
|---|---|---|---|
| `id` | `BIGINT` | `NOT NULL` | PK |
| `external_id` | `BIGINT` | `NULL` | - |
| `nickname` | `VARCHAR(50)` | `NOT NULL` | - |
| `profile_image_url` | `VARCHAR(2048)` | `NULL` | - |
| `gender` | `ENUM('MALE', 'FEMALE')` | `NOT NULL` | - |
| `birth_date` | `DATE` | `NULL` | - |
| `is_onboarding_complete` | `BOOLEAN` | `NOT NULL; DEFAULT FALSE` | - |
| `status` | `VARCHAR(30)` | `NOT NULL; DEFAULT 'ONBOARDING'` | - |
| `blocked_at` | `DATETIME(6)` | `NULL` | - |
| `last_login_at` | `DATETIME(6)` | `NULL` | - |
| `created_at` | `DATETIME(6)` | `NOT NULL; DEFAULT CURRENT_TIMESTAMP(6)` | - |
| `updated_at` | `DATETIME(6)` | `NULL` | - |
| `deleted_at` | `DATETIME(6)` | `NULL` | - |

| 컬럼명 | 컬럼 설명 | 데이터 타입 선택 근거 |
|---|---|---|
| `id` | 서비스 내부 사용자 식별자 | 사용자 증가와 다른 테이블의 공통 참조를 고려해 `BIGINT`를 사용한다. |
| `external_id` | OAuth 제공자가 발급한 외부 사용자 식별자 | 현재 Kakao 식별자가 숫자라는 전제에 따라 `BIGINT`를 사용한다. 자체 로그인 사용자는 `NULL`일 수 있다. |
| `nickname` | 서비스에서 사용하는 닉네임 | 가변 길이 문자열이며 서비스 정책상 최대 길이를 제한하기 위해 사용한다. |
| `profile_image_url` | OAuth 프로필 이미지 URL | 긴 외부 URL을 수용하기 위해 최대 2,048자를 허용한다. |
| `gender` | 사용자 성별 | 현재 허용되는 값이 고정되어 있으므로 DB에서 유효값을 제한한다. |
| `birth_date` | 생년월일 | 시각 정보가 필요하지 않은 날짜 값이므로 `DATE`를 사용한다. |
| `is_onboarding_complete` | 온보딩 완료 여부 | 참·거짓 두 상태를 표현하므로 `BOOLEAN`을 사용한다. |
| `status` | 가입 진행, 정상 이용, 차단 등 사용자 상태 | 향후 상태가 추가될 가능성을 고려해 `ENUM` 대신 `VARCHAR`를 사용한다. 허용값은 애플리케이션 정책으로 관리한다. |
| `blocked_at` | 계정 차단 시각 | 서비스 시간 정책에 맞춰 날짜와 시각을 함께 저장하며, 차단되지 않은 경우 `NULL`이다. |
| `last_login_at` | 마지막 로그인 시각 | 사용자 활동 및 보안 확인에 필요한 마지막 로그인 시점을 저장한다. |
| `created_at` | 레코드 생성 시각 | 생성 시각을 자동 기록하고 다른 시각 컬럼과 정밀도를 통일한다. |
| `updated_at` | 레코드 최종 수정 시각 | 사용자 정보의 마지막 변경 시점을 저장한다. |
| `deleted_at` | 사용자 탈퇴 시각 | 연관 데이터의 참조를 유지하면서 탈퇴 상태를 표현하기 위해 논리 삭제 시각을 저장한다. |

#### 설계 근거

현재는 Kakao OAuth 2.0만 지원하지만 향후 자체 로그인이나 다른 OAuth 공급자가 추가될 가능성을 고려하여 외부 식별자 컬럼을 `kakao_id`가 아닌 `external_id`로 정의했다. 자체 가입 사용자는 외부 식별자가 없을 수 있으므로 `NULL`을 허용한다. 외부 식별자와 별도로 내부 PK인 `id`를 사용하여 인증 공급자의 식별자 정책이 변경되더라도 다른 업무 테이블의 참조 관계가 영향을 받지 않도록 했다.

사용자 기본 정보만 `users`에 저장하고 인증 세션, 푸시 구독, 캘린더 연결, 취향 프로필은 별도 테이블로 분리했다. 이를 통해 기능별 데이터의 생명주기와 접근 권한을 독립적으로 관리할 수 있다.

#### 향후 확장성

여러 로그인 방식을 동시에 지원하게 되면 `provider`, `provider_user_id`, `user_id`를 관리하는 별도 외부 인증 계정 테이블로 분리할 수 있다. 이 경우 하나의 사용자가 Kakao와 자체 계정 등 여러 인증 수단을 연결할 수 있다.

현재 `status`와 `is_onboarding_complete`가 모두 온보딩 상태에 관여할 수 있으므로 각 컬럼의 책임을 명확히 해야 한다. 온보딩 단계가 복잡해지면 별도의 진행 상태 또는 단계별 이력 테이블로 확장할 수 있다. 해외 사용자를 지원하게 되면 애플리케이션과 DB의 기준 시각을 UTC로 통일하고 화면에서 사용자 시간대로 변환하는 방식을 검토한다.

---

### 2. `auth_sessions`

| 항목 | 내용 |
|---|---|
| 한글 테이블명 | 로그인 인증 세션 |
| 설명 | JWT 인증에서 Refresh Token과 기기별 로그인 상태를 관리하는 테이블이다.<br>Access JWT 원문은 저장하지 않는다. |
| 기능적 역할 | API 요청은 Access JWT의 서명과 만료 시각을 이용해 무상태로 인증하고,<br>토큰 갱신·로그아웃·회원 탈퇴·보안 조치가 필요한 경우 이 테이블에서 Refresh Token과 로그인 상태를 확인한다. |
| 주요 관계 | 여러 로그인 세션이 하나의 사용자를 참조하므로 `users`와 N:1 관계를 가진다.<br>사용자 한 명이 여러 기기에서 독립적인 로그인 세션을 유지할 수 있다. |
| PK | `id` |
| FK | `user_id` → `users.id` |

#### 컬럼 목록

| 컬럼명 | 데이터 타입 | 제약조건 / 기본값 | PK/FK |
|---|---|---|---|
| `id` | `BIGINT` | `NOT NULL` | PK |
| `user_id` | `BIGINT` | `NOT NULL` | FK → `users.id` |
| `refresh_token_hash` | `BINARY(32)` | `NOT NULL; UNIQUE` | UK |
| `device_name` | `VARCHAR(100)` | `NULL` | - |
| `ip_address` | `VARBINARY(16)` | `NULL` | - |
| `refresh_expires_at` | `DATETIME(6)` | `NOT NULL` | - |
| `last_used_at` | `DATETIME(6)` | `NULL` | - |
| `revoked_at` | `DATETIME(6)` | `NULL` | - |
| `revoke_reason` | `ENUM('LOGOUT', 'WITHDRAWN', 'SECURITY', 'EXPIRED')` | `NULL` | - |
| `created_at` | `DATETIME(6)` | `NOT NULL; DEFAULT CURRENT_TIMESTAMP(6)` | - |
| `updated_at` | `DATETIME(6)` | `NOT NULL; DEFAULT CURRENT_TIMESTAMP(6)` | - |

| 컬럼명 | 컬럼 설명 | 데이터 타입 선택 근거 |
|---|---|---|
| `id` | 기기별 로그인 세션 식별자 | 사용자별 다중 로그인 세션을 독립적으로 관리하기 위해 대리키를 사용한다.<br>Refresh JWT의 세션 식별 클레임으로 활용할 수 있다. |
| `user_id` | 세션 소유 사용자 | 하나의 사용자가 여러 세션을 가질 수 있도록 사용자 FK를 별도로 둔다. |
| `refresh_token_hash` | 현재 유효한 Refresh Token의 SHA-256 해시 | 토큰 원문을 저장하지 않으며, 32바이트 해시를 고정 길이 바이너리로 저장한다. |
| `device_name` | 사용자가 로그인 기기를 구분하기 위한 표시 이름 | 브라우저 또는 기기 이름의 가변 길이를 수용한다. |
| `ip_address` | 세션 생성 또는 마지막 사용 IP 주소 | IPv4와 IPv6를 모두 저장할 수 있도록 최대 16바이트 바이너리를 사용한다. |
| `refresh_expires_at` | Refresh Token의 절대 만료 시각 | 만료 여부와 정리 대상 세션을 조회할 수 있도록 별도 시각을 저장한다. |
| `last_used_at` | Refresh Token이 마지막으로 사용된 시각 | 장기간 사용하지 않은 세션 만료와 이상 사용 탐지에 활용한다. |
| `revoked_at` | 로그아웃 또는 보안 조치로 세션이 폐기된 시각 | 활성 세션은 `NULL`이며 값이 존재하면 더 이상 토큰 갱신을 허용하지 않는다. |
| `revoke_reason` | 세션 폐기 사유 | 현재 필요한 폐기 사유를 제한하여 일관된 상태를 유지한다.<br>Refresh Token 회전은 세션 폐기가 아니므로 `ROTATED`를 제외한다. |
| `created_at` | 로그인 세션 생성 시각 | 로그인 발생 시점을 자동 기록한다. |
| `updated_at` | 세션 정보 최종 수정 시각 | 토큰 회전, 마지막 사용 시각 및 폐기 상태 변경 시점을 추적한다. |

#### 설계 근거

Access JWT만 사용한 완전한 무상태 구조에서는 발급된 토큰을 만료 전에 강제로 무효화하기 어렵다. 본 서비스에는 익명 채팅 신고와 회원 탈퇴 기능이 있고, 탈퇴 또는 보안 조치 시 다른 기기의 로그인도 종료해야 하므로 Access JWT는 무상태로 검증하되 Refresh Token과 로그인 상태는 DB에서 관리하는 혼합 방식을 사용한다.

Refresh Token은 원문 대신 해시를 저장한다. Refresh JWT에는 세션 식별자인 `auth_session_id`를 포함하고, 토큰 갱신 시 서명 검증 후 해당 세션의 현재 해시와 비교한다. 정상 갱신 시 새 Refresh Token을 발급하고 `refresh_token_hash`를 교체한다. 로그아웃이나 회원 탈퇴 시 `revoked_at`을 설정하여 이후 갱신을 차단한다.

#### 향후 확장성

Refresh Token 회전 이력과 탈취 토큰 재사용 내역을 장기간 감사해야 한다면 개별 토큰을 저장하는 `refresh_tokens` 테이블을 별도로 둘 수 있다. 사용자별 활성 세션 조회를 위해 `(user_id, revoked_at)`, 만료 세션 정리를 위해 `refresh_expires_at` 인덱스를 검토한다.

기기 관리 기능이 강화되면 안정적인 기기 식별을 위한 `device_id`, 플랫폼 구분을 위한 `platform`, 마지막 사용 IP를 별도로 기록하는 `last_ip_address` 등을 추가할 수 있다. Access JWT를 즉시 무효화해야 하는 정책이 생기면 짧은 만료 시간과 함께 세션 상태 조회 또는 `jti` 차단 목록을 사용할 수 있다.

---

### 3. `push_subscriptions`

| 항목 | 내용 |
|---|---|
| 한글 테이블명 | 푸시 구독 |
| 설명 | PWA와 Web Push API를 통해 사용자의 개별 기기에 알림을 발송하기 위한 구독 정보를 관리하는 테이블이다. |
| 기능적 역할 | 알림 이벤트 발생 시 사용자의 활성 구독을 조회해 모든 등록 기기로 메시지를 발송한다.<br>페이지가 열려 있으면 React가, 백그라운드 또는 종료 상태에서는 Service Worker가 알림을 처리한다. |
| 주요 관계 | 여러 기기 구독이 하나의 사용자를 참조하므로 `users`와 N:1 관계를 가진다. |
| PK | `id` |
| FK | `user_id` → `users.id` |

#### 컬럼 목록

| 컬럼명 | 데이터 타입 | 제약조건 / 기본값 | PK/FK |
|---|---|---|---|
| `id` | `BIGINT` | `NOT NULL` | PK |
| `user_id` | `BIGINT` | `NOT NULL` | FK → `users.id` |
| `registration_id` | `BIGINT` | `NOT NULL` | - |
| `status` | `ENUM('ACTIVE', 'REVOKED')` | `NOT NULL; DEFAULT 'ACTIVE'` | - |
| `created_at` | `DATETIME(6)` | `NOT NULL; DEFAULT CURRENT_TIMESTAMP(6)` | - |
| `updated_at` | `DATETIME(6)` | `NULL` | - |
| `deleted_at` | `DATETIME(6)` | `NULL` | - |

| 컬럼명 | 컬럼 설명 | 데이터 타입 선택 근거 |
|---|---|---|
| `id` | 푸시 구독 식별자 | 사용자별 다중 기기 구독을 구분하기 위해 대리키를 사용한다. |
| `user_id` | 구독 소유 사용자 | 사용자별 활성 구독을 조회하기 위한 참조 키다. |
| `registration_id` | 별도로 관리되는 Web Push 등록 정보의 식별자 | 숫자형 내부 등록 ID를 참조한다는 전제의 타입이다. 실제 구독 객체 자체를 저장한다면 아래 확장 구조가 필요하다. |
| `status` | 푸시 구독의 활성 또는 폐기 상태 | 허용 상태가 명확히 고정되어 있으므로 `ENUM`으로 무결성을 관리한다. |
| `created_at` | 구독 생성 시각 | 기기 등록 시점을 자동 기록한다. |
| `updated_at` | 구독 정보 최종 수정 시각 | 상태 또는 구독 정보의 변경 시점을 저장한다. |
| `deleted_at` | 구독 논리 삭제 시각 | 구독 이력을 유지하면서 발송 대상에서 제외하기 위해 사용한다. |

#### 설계 근거

한 사용자가 스마트폰, 태블릿, PC 등 여러 기기에서 서비스를 사용할 수 있으므로 사용자와 구독을 1:N 관계로 분리했다. 백엔드는 `ACTIVE` 상태인 구독만 조회하여 발송하고, 만료되거나 사용자가 권한을 철회한 구독은 `REVOKED`로 전환한다.

#### 향후 확장성

Web Push API의 구독 객체를 DB에 직접 저장한다면 `registration_id`만으로는 부족할 수 있다. 이 경우 `endpoint`, `p256dh_key`, `auth_key`, `expiration_time`, `user_agent` 등을 별도 컬럼 또는 구독 상세 테이블로 관리해야 한다. 동일 구독의 중복 저장을 방지하기 위해 `endpoint` 또는 등록 정보에 유니크 제약조건을 둘 수 있다.

푸시 공급자가 추가되면 `provider`, `platform`을 추가하고, 반복 발송 실패 횟수와 마지막 성공·실패 시각을 저장하여 자동 폐기 정책을 적용할 수 있다.

---

### 4. `calendar_connections`

| 항목 | 내용 |
|---|---|
| 한글 테이블명 | 외부 캘린더 연결 |
| 설명 | 사용자의 외부 캘린더 연동 상태와 연결·해제 시각을 관리하는 테이블이다. |
| 기능적 역할 | 외부 캘린더에서 수집된 일정을 이벤트와 알림 기능에 활용할 수 있도록 사용자별 연결 상태를 제공한다. |
| 주요 관계 | 여러 캘린더 연결이 하나의 사용자를 참조하므로 `users`와 N:1 관계를 가진다.<br>사용자는 캘린더를 연결하지 않거나 여러 캘린더 연결을 가질 수 있다. |
| PK | `id` |
| FK | `user_id` → `users.id` |

#### 컬럼 목록

| 컬럼명 | 데이터 타입 | 제약조건 / 기본값 | PK/FK |
|---|---|---|---|
| `id` | `BIGINT` | `NOT NULL` | PK |
| `user_id` | `BIGINT` | `NOT NULL` | FK → `users.id` |
| `status` | `ENUM('CONNECTED', 'DISCONNECTED', 'REAUTH_REQUIRED')` | `NOT NULL; DEFAULT 'DISCONNECTED'` | - |
| `connected_at` | `DATETIME(6)` | `NULL` | - |
| `disconnected_at` | `DATETIME(6)` | `NULL` | - |
| `updated_at` | `DATETIME(6)` | `NOT NULL; DEFAULT CURRENT_TIMESTAMP(6)` | - |

| 컬럼명 | 컬럼 설명 | 데이터 타입 선택 근거 |
|---|---|---|
| `id` | 캘린더 연결 식별자 | 사용자별 여러 캘린더 연결을 독립적으로 관리하기 위해 대리키를 사용한다. |
| `user_id` | 캘린더를 연결한 사용자 | 하나의 사용자에게 여러 연결을 허용하기 위해 PK가 아닌 FK로 사용한다. |
| `status` | 연결됨, 연결 해제, 재인증 필요 상태 | 허용 상태가 정해져 있으므로 `ENUM`으로 유효값을 제한한다. |
| `connected_at` | 외부 캘린더가 연결된 시각 | 연결 전이거나 연결 이력이 없으면 `NULL`이다. |
| `disconnected_at` | 외부 캘린더 연결이 해제된 시각 | 연결 상태라면 `NULL`이고 연결 해제 시 시각을 기록한다. |
| `updated_at` | 연결 정보 최종 수정 시각 | 연결 상태나 인증 상태의 변경 시점을 관리한다. |

#### 설계 근거

현재 기획은 Kakao 톡캘린더 단일 연결을 중심으로 하지만, 향후 Google Calendar 등 여러 외부 캘린더에서 이벤트를 가져올 가능성을 고려해 사용자당 하나의 행으로 제한하지 않았다. `user_id` 대신 별도 `id`를 PK로 사용하여 사용자와 캘린더 연결을 1:N 구조로 확장했다.

#### 향후 확장성

다중 캘린더 연결을 실제로 구분하려면 `provider`, `external_account_id`, `calendar_id`, `created_at` 컬럼이 추가로 필요하다. 동일 외부 계정의 중복 연결을 방지하려면 `(user_id, provider, external_account_id)`에 유니크 제약조건을 적용할 수 있다.

OAuth Access Token이나 Refresh Token을 저장해야 한다면 현재 상태 테이블에 평문으로 추가하지 않고 암호화된 별도 인증 정보 테이블로 분리한다. 동기화 상태를 관리하기 위해 `last_synced_at`, `sync_cursor`, `sync_error` 등을 추가할 수 있다.

---

### 5. `user_taste_profiles`

| 항목 | 내용 |
|---|---|
| 한글 테이블명 | 사용자 취향 프로필 |
| 설명 | AI 대화 분석 결과와 사용자가 온보딩에서 직접 선택한 취향·관심사·제한 정보를 관리하는 테이블이다. |
| 기능적 역할 | 개인 상품 추천과 선물 추천에서 사용하는 사용자의 최신 취향 정보를 통합해 제공한다. |
| 주요 관계 | `user_id`가 PK이자 FK이므로 `users`와 1:1 관계를 가진다.<br>AI 대화 및 분석 결과를 바탕으로 갱신되고 추천 테이블 생성에 활용된다. |
| PK | `user_id` |
| FK | `user_id` → `users.id` |

#### 컬럼 목록

| 컬럼명 | 데이터 타입 | 제약조건 / 기본값 | PK/FK |
|---|---|---|---|
| `user_id` | `BIGINT` | `NOT NULL` | PK, FK → `users.id` |
| `recent_tastes` | `JSON` | `NOT NULL` | - |
| `recent_interests` | `JSON` | `NOT NULL` | - |
| `ai_summary` | `TEXT` | `NOT NULL` | - |
| `created_at` | `DATETIME(6)` | `NOT NULL; DEFAULT CURRENT_TIMESTAMP(6)` | - |
| `updated_at` | `DATETIME(6)` | `NULL` | - |
| `selected_tastes` | `JSON` | `NULL; 최대 5개` | - |
| `food_restrictions` | `JSON` | `NULL` | - |
| `unwanted_product` | `JSON` | `NULL` | - |

| 컬럼명 | 컬럼 설명 | 데이터 타입 선택 근거 |
|---|---|---|
| `user_id` | 취향 프로필 소유 사용자 | 사용자당 하나의 최신 프로필만 유지하기 위해 PK와 FK를 함께 사용한다. |
| `recent_tastes` | AI가 최근 대화에서 분석한 취향 키워드와 관련 데이터 | 분석 결과의 항목 수와 구조가 가변적이므로 `JSON`을 사용한다. |
| `recent_interests` | AI가 분석한 최근 관심사 | 관심사 목록과 부가 정보가 유동적이므로 `JSON`을 사용한다. |
| `ai_summary` | AI가 생성한 사용자 취향 요약 | 분석 결과의 문장 길이가 일정하지 않으므로 `TEXT`를 사용한다. |
| `created_at` | 취향 프로필 생성 시각 | 최초 생성 시점을 자동 기록한다. |
| `updated_at` | 취향 프로필 최종 갱신 시각 | 최신 AI 분석 결과가 반영된 시점을 확인한다. |
| `selected_tastes` | 사용자가 온보딩에서 직접 선택한 취향 키워드 | 선택 항목의 조합이 가변적이므로 `JSON`을 사용한다. 최대 개수는 애플리케이션에서 검증한다. |
| `food_restrictions` | 알레르기, 식단 등 음식 관련 제한 키워드 | 복수의 가변 항목을 저장하기 위해 `JSON`을 사용한다. |
| `unwanted_product` | 사용자가 추천받고 싶지 않은 상품 또는 조건 | 제외 대상의 종류와 개수가 가변적이므로 `JSON`을 사용한다. |

#### 설계 근거

사용자 한 명은 가장 최신 상태의 취향 프로필 하나를 가지므로 `user_id`를 PK로 사용했다. 분석 결과와 온보딩 선택지는 구조와 길이가 변경될 가능성이 높아 `JSON`으로 저장하며, 서술형 AI 요약은 가변 길이를 고려해 `TEXT`로 저장한다.

이 데이터는 개인정보를 바탕으로 생성되므로 회원 탈퇴 시 관련 행을 하드 딜리트하는 정책을 적용한다. 따라서 다른 도메인 테이블과 달리 `deleted_at`을 두지 않았다.

#### 향후 확장성

취향 키워드별 검색, 통계, 가중치 계산이 중요해지면 JSON 데이터를 취향 코드 및 사용자-취향 연결 테이블로 정규화할 수 있다. JSON 구조 변경에 대비해 `schema_version` 또는 분석 모델 버전을 추가할 수 있다.

취향 변화 이력이 필요하면 현재 테이블은 최신 상태만 유지하고, 별도의 프로필 스냅샷 또는 분석 이력 테이블을 추가한다. 음식 제한 정보는 민감 정보가 될 수 있으므로 접근 권한, 암호화 및 보존 기간 정책을 별도로 정의한다.

---

### 6. `products`

| 항목 | 내용 |
|---|---|
| 한글 테이블명 | 상품 |
| 설명 | 크롤링 또는 외부 API를 통해 수집한 추천 대상 상품의 기본 정보, 가격, 판매처 및 구매 링크를 관리하는 테이블이다. |
| 기능적 역할 | 개인 추천, 선물 추천, 클릭, 피드백 및 익명 질문 기능에서 공통으로 참조하는 상품 기준 정보를 제공한다. |
| 주요 관계 | `personal_recommendations`, `gift_recommendations`, `product_clicks`,<br>`product_feedbacks`, `anonymous_rooms`와 1:N 관계를 가진다. |
| PK | `id` |
| FK | 없음 |

#### 컬럼 목록

| 컬럼명 | 데이터 타입 | 제약조건 / 기본값 | PK/FK |
|---|---|---|---|
| `id` | `BIGINT` | `NOT NULL` | PK |
| `external_id` | `VARCHAR(255)` | `NULL` | - |
| `name` | `VARCHAR(300)` | `NOT NULL` | - |
| `category` | `VARCHAR(100)` | `NULL` | - |
| `description` | `TEXT` | `NULL` | - |
| `price` | `DECIMAL(12, 2)` | `NULL` | - |
| `image_url` | `VARCHAR(2048)` | `NULL` | - |
| `seller_name` | `VARCHAR(200)` | `NULL` | - |
| `purchase_url` | `VARCHAR(2048)` | `NULL` | - |
| `status` | `ENUM('ACTIVE', 'SOLD_OUT', 'UNAVAILABLE')` | `NOT NULL; DEFAULT 'ACTIVE'` | - |
| `created_at` | `DATETIME(6)` | `NOT NULL; DEFAULT CURRENT_TIMESTAMP(6)` | - |
| `updated_at` | `DATETIME(6)` | `NOT NULL; DEFAULT CURRENT_TIMESTAMP(6)` | - |
| `deleted_at` | `DATETIME(6)` | `NULL` | - |

| 컬럼명 | 컬럼 설명 | 데이터 타입 선택 근거 |
|---|---|---|
| `id` | 서비스 내부 상품 식별자 | 외부 데이터 출처와 독립된 참조 기준을 제공하고 상품 증가를 수용하기 위해 사용한다. |
| `external_id` | 외부 API가 제공한 상품 식별자 | 공급자별 식별자 형식이 다를 수 있어 문자열을 사용한다. 크롤링 상품은 외부 ID가 없어 `NULL`일 수 있다. |
| `name` | 상품명 | 비교적 긴 외부 상품명을 수용하도록 최대 길이를 설정한다. |
| `category` | 상품 카테고리 | 외부 수집 데이터의 가변적인 카테고리 값을 수용한다. |
| `description` | 상품 상세 설명 | 설명 길이가 일정하지 않으므로 `TEXT`를 사용한다. |
| `price` | 상품 판매 가격 | 부동소수점 오차 없이 금액을 저장하기 위해 `DECIMAL`을 사용한다. |
| `image_url` | 상품 이미지 URL | 긴 외부 URL을 수용한다. |
| `seller_name` | 판매처 또는 판매자 이름 | 판매처명의 가변 길이를 수용한다. |
| `purchase_url` | 상품 구매 페이지 URL | 외부 구매 링크의 최대 길이를 고려한다. |
| `status` | 판매 가능, 품절, 구매 페이지 이용 불가 상태 | 상태 추가 가능성이 낮고 값의 무결성이 중요하므로 `ENUM`을 사용한다. |
| `created_at` | 상품 레코드 생성 시각 | 상품이 최초 수집된 시점을 기록한다. |
| `updated_at` | 상품 정보 최종 갱신 시각 | 재고, 가격, URL 등 외부 정보가 마지막으로 갱신된 시점을 기록한다. |
| `deleted_at` | 상품 논리 삭제 시각 | 과거 추천·클릭·피드백 참조를 유지하면서 신규 노출에서 제외한다. |

#### 설계 근거

상품 데이터는 API 또는 크롤링으로 수집될 수 있으므로 외부 식별자가 없는 경우를 허용한다. 내부 PK인 `id`를 사용하여 외부 공급처의 ID 변경이나 수집 방식 변경이 추천·클릭·피드백 관계에 영향을 주지 않도록 했다.

상품 상태는 구매 URL 접근 가능 여부와 재고 상태를 기준으로 `ACTIVE`, `SOLD_OUT`, `UNAVAILABLE`로 제한했다. 현재 상태 종류의 변동 가능성이 낮다고 판단하여 DB에서 `ENUM`으로 무결성을 관리한다.

#### 향후 확장성

여러 API 또는 쇼핑몰에서 같은 외부 ID가 발생할 수 있으므로 `source_type` 또는 `provider_id`를 추가하고 `(provider_id, external_id)`에 유니크 제약조건을 적용할 수 있다. `external_id IS NULL`만으로 크롤링 상품을 구분하기보다 데이터 출처를 명시적으로 저장하는 편이 확장에 유리하다.

다중 통화를 지원하면 `currency_code`를 추가하고, 가격 변동 분석이 필요하면 별도 가격 이력 테이블을 둔다. 카테고리 계층, 다중 이미지, 여러 판매처를 지원하게 되면 각각 별도 테이블로 정규화할 수 있다.

---

### 7. `personal_recommendations`

| 항목 | 내용 |
|---|---|
| 한글 테이블명 | 개인 상품 추천 |
| 설명 | AI 대화를 통해 분석한 사용자의 현재 필요에 적합한 상품 추천 결과를 관리하는 테이블이다. |
| 기능적 역할 | 선물보다는 사용자가 직접 구매해 사용할 가능성이 높은 상품의 점수와 추천 사유를 제공한다. |
| 주요 관계 | `users`와 `products` 사이의 연결 테이블로 각각 N:1 관계를 가지며, 사용자와 상품의 N:M 관계를 표현한다. |
| PK | (`user_id`, `product_id`) |
| FK | `user_id` → `users.id`, `product_id` → `products.id` |

#### 컬럼 목록

| 컬럼명 | 데이터 타입 | 제약조건 / 기본값 | PK/FK |
|---|---|---|---|
| `user_id` | `BIGINT` | `NOT NULL` | PK(1), FK → `users.id` |
| `product_id` | `BIGINT` | `NOT NULL` | PK(2), FK → `products.id` |
| `score` | `DECIMAL(8, 6)` | `NOT NULL` | - |
| `reason` | `VARCHAR(500)` | `NULL` | - |
| `created_at` | `DATETIME(6)` | `NOT NULL; DEFAULT CURRENT_TIMESTAMP(6)` | - |
| `updated_at` | `DATETIME(6)` | `NULL` | - |

| 컬럼명 | 컬럼 설명 | 데이터 타입 선택 근거 |
|---|---|---|
| `user_id` | 추천을 받는 사용자 | 사용자 중심 조회와 중복 방지를 위해 복합 PK의 첫 번째 컬럼으로 사용한다. |
| `product_id` | 추천된 상품 | 동일 사용자에게 같은 상품이 중복 저장되지 않도록 복합 PK에 포함한다. |
| `score` | 사용자와 상품 간 추천 적합도 점수 | 정렬 결과의 정밀도와 재현성을 유지하기 위해 고정소수점을 사용한다. |
| `reason` | 상품 추천 사유 | 사용자에게 노출하거나 추천 결과를 해석하는 짧은 설명을 저장한다. |
| `created_at` | 추천 결과 생성 시각 | 추천이 최초 생성된 시점을 기록한다. |
| `updated_at` | 추천 결과 최종 갱신 시각 | 점수 또는 추천 사유가 갱신된 시점을 기록한다. |

#### 설계 근거

동일한 상품이 개인 추천과 선물 추천에 모두 포함될 수 있지만 추천 목적과 사용자에게 제공하는 설명이 다르므로 두 테이블을 분리했다. `user_id`와 `product_id`를 복합 PK로 사용하여 동일 사용자-상품 조합의 중복을 방지하고, 사용자별 추천 목록을 함께 조회하는 패턴에 맞췄다.

대리키와 복합 UK 조합보다 JPA 복합키 구현이 복잡해지는 단점이 있지만, 추천 결과는 사용자와 상품 조합 자체가 식별자이며 읽기 중심 데이터라는 점을 고려해 복합 PK를 선택했다.

#### 향후 확장성

현재 구조는 사용자별 최신 추천 결과에 적합하다. 추천 이력, 모델 비교, A/B 테스트가 필요해지면 `recommendation_batch_id`, `model_version`, `generated_at`, `expires_at`을 추가하거나 추천 실행 단위 테이블을 분리할 수 있다.

사용자별 상위 추천을 빠르게 조회하려면 `(user_id, score)` 인덱스를 검토하고, 점수 범위가 정해져 있다면 `CHECK` 제약조건을 추가한다.

---

### 8. `gift_recommendations`

| 항목 | 내용 |
|---|---|
| 한글 테이블명 | 선물 상품 추천 |
| 설명 | 사용자의 취향을 바탕으로 해당 사용자가 선물로 받고 싶어 할 가능성이 높은 상품 추천 결과를 관리하는 테이블이다. |
| 기능적 역할 | 친구가 선물을 선택할 때 추천 점수, 추천 사유 및 취향 키워드를 제공한다. |
| 주요 관계 | `users`와 `products` 사이의 연결 테이블로 각각 N:1 관계를 가지며, 사용자와 상품의 N:M 관계를 표현한다. |
| PK | (`user_id`, `product_id`) |
| FK | `user_id` → `users.id`, `product_id` → `products.id` |

#### 컬럼 목록

| 컬럼명 | 데이터 타입 | 제약조건 / 기본값 | PK/FK |
|---|---|---|---|
| `user_id` | `BIGINT` | `NOT NULL` | PK(1), FK → `users.id` |
| `product_id` | `BIGINT` | `NOT NULL` | PK(2), FK → `products.id` |
| `score` | `DECIMAL(8, 6)` | `NOT NULL` | - |
| `reason` | `VARCHAR(500)` | `NULL` | - |
| `taste_keywords` | `JSON` | `NULL` | - |
| `created_at` | `DATETIME(6)` | `NOT NULL; DEFAULT CURRENT_TIMESTAMP(6)` | - |
| `updated_at` | `DATETIME(6)` | `NULL` | - |

| 컬럼명 | 컬럼 설명 | 데이터 타입 선택 근거 |
|---|---|---|
| `user_id` | 선물 추천의 대상 사용자 | 사용자별 선물 추천 조회와 중복 방지를 위해 복합 PK의 첫 번째 컬럼으로 사용한다. |
| `product_id` | 선물로 추천된 상품 | 동일 대상 사용자에게 같은 상품이 중복 저장되지 않도록 복합 PK에 포함한다. |
| `score` | 취향과 상품 간 선물 적합도 점수 | 정밀한 추천 순위를 재현하기 위해 고정소수점을 사용한다. |
| `reason` | 해당 상품을 선물로 추천한 사유 | 추천 결과의 설명 가능성을 위해 짧은 서술형 내용을 저장한다. |
| `taste_keywords` | 추천에 활용된 사용자 취향 키워드 | 키워드 개수와 구조가 가변적이므로 `JSON`을 사용한다. |
| `created_at` | 추천 결과 생성 시각 | 추천이 최초 생성된 시점을 기록한다. |
| `updated_at` | 추천 결과 최종 갱신 시각 | 점수, 사유 또는 키워드가 갱신된 시점을 기록한다. |

#### 설계 근거

개인 추천은 사용자가 직접 필요로 할 상품을, 선물 추천은 다른 사람이 선물하기 적합한 상품을 표현한다. 두 범주의 경계가 완전히 배타적이지 않아 같은 상품이 양쪽에 존재할 수 있지만, 추천 목적과 노출 맥락이 다르므로 별도 테이블로 관리한다.

`user_id`와 `product_id`를 복합 PK로 사용하여 동일 대상 사용자-상품 조합의 중복을 방지하고, 사용자별 추천 목록 조회에 맞는 키 순서를 사용한다. `taste_keywords`를 함께 저장하여 추천 근거를 사용자에게 설명하거나 결과를 분석할 수 있도록 했다.

#### 향후 확장성

생일, 기념일 등 추천 상황에 따라 결과가 달라지면 `event_id` 또는 `recommendation_context`를 추가할 수 있다. 추천 요청자에 따라서도 결과가 달라진다면 `requester_user_id`와 `recipient_user_id`를 구분해야 한다.

추천 모델 이력과 A/B 테스트가 필요하면 추천 실행 단위, 모델 버전 및 만료 시각을 관리하는 별도 테이블로 확장할 수 있다. 키워드별 검색이 중요해지면 `taste_keywords`를 정규화할 수 있다.

---

### 9. `product_clicks`

| 항목 | 내용 |
|---|---|
| 한글 테이블명 | 상품 클릭 및 구매 후속 확인 |
| 설명 | 사용자가 추천 상품의 구매 링크를 클릭한 이력과 일정 기간 이후 실제 구매 여부를 확인하는 상태를 관리하는 테이블이다. |
| 기능적 역할 | 추천 상품 클릭 후 7일이 지나면 구매 여부를 질문하고, 응답 결과를 추천 및 AI 학습 데이터로 제공한다. |
| 주요 관계 | 여러 클릭 레코드가 하나의 사용자와 상품을 각각 참조하므로 `users`, `products`와 N:1 관계를 가진다. |
| PK | `id` |
| FK | `user_id` → `users.id`, `product_id` → `products.id` |

#### 컬럼 목록

| 컬럼명 | 데이터 타입 | 제약조건 / 기본값 | PK/FK |
|---|---|---|---|
| `id` | `BIGINT` | `NOT NULL` | PK |
| `user_id` | `BIGINT` | `NOT NULL` | FK → `users.id` |
| `product_id` | `BIGINT` | `NOT NULL` | FK → `products.id` |
| `recommendation_type` | `ENUM('SELF', 'FRIEND')` | `NOT NULL` | - |
| `clicked_at` | `DATETIME(6)` | `NOT NULL; DEFAULT CURRENT_TIMESTAMP(6)` | - |
| `follow_up_at` | `DATETIME(6)` | `NOT NULL; clicked_at + 7일` | - |
| `follow_up_status` | `ENUM('PENDING', 'ASKED', 'ANSWERED')` | `NOT NULL; DEFAULT 'PENDING'` | - |
| `purchase_status` | `ENUM('NOT_SELECTED', 'PURCHASED', 'NOT_PURCHASED')` | `NOT NULL; DEFAULT 'NOT_SELECTED'` | - |
| `answered_at` | `DATETIME(6)` | `NULL` | - |
| `created_at` | `DATETIME(6)` | `NOT NULL; DEFAULT CURRENT_TIMESTAMP(6)` | - |
| `updated_at` | `DATETIME(6)` | `NULL` | - |
| `deleted_at` | `DATETIME(6)` | `NULL` | - |

| 컬럼명 | 컬럼 설명 | 데이터 타입 선택 근거 |
|---|---|---|
| `id` | 상품 클릭 및 후속 확인 레코드 식별자 | 사용자와 상품 조합의 상태를 독립적으로 관리하기 위해 대리키를 사용한다. |
| `user_id` | 구매 링크를 클릭한 사용자 | 사용자별 클릭 및 후속 질문 대상을 조회한다. |
| `product_id` | 클릭된 상품 | 상품별 클릭과 구매 전환 데이터를 집계한다. |
| `recommendation_type` | 본인 구매 추천 또는 친구 선물 추천 구분 | 클릭 경로가 두 종류로 고정되어 있으므로 `ENUM`을 사용한다. |
| `clicked_at` | 가장 최근 구매 링크 클릭 시각 | 후속 질문 기준 시각으로 사용한다. 대기 중 재클릭하면 최신 시각으로 갱신한다. |
| `follow_up_at` | 구매 여부 질문 예정 시각 | 배치 작업이 질문 대상을 직접 조회할 수 있도록 계산 결과를 저장한다. |
| `follow_up_status` | 질문 대기, 질문 완료, 응답 완료 상태 | 정해진 후속 처리 단계를 DB에서 제한한다. |
| `purchase_status` | 미응답, 구매함, 구매하지 않음 상태 | 구매 여부와 아직 선택하지 않은 상태를 명확히 구분한다. |
| `answered_at` | 사용자가 구매 여부에 응답한 시각 | 응답 전에는 `NULL`이고 응답 완료 시 기록한다. |
| `created_at` | 레코드 생성 시각 | 최초 클릭 기반 레코드 생성 시점을 기록한다. |
| `updated_at` | 레코드 최종 갱신 시각 | 재클릭, 질문 또는 응답 상태의 변경 시점을 기록한다. |
| `deleted_at` | 레코드 논리 삭제 시각 | 분석 데이터의 이력을 유지하면서 업무 조회에서 제외한다. |

#### 설계 근거

사용자가 상품 구매 링크를 클릭한 뒤 실제 구매로 이어졌는지 확인하기 위해 클릭 시각과 후속 질문 상태를 한 테이블에서 관리한다. 클릭 목적은 본인 구매와 친구 선물 두 종류로 한정되므로 `recommendation_type`을 `ENUM`으로 정의했다.

`asked_at`은 별도로 두지 않았다. 질문 예정 시각인 `follow_up_at`과 현재 처리 단계인 `follow_up_status`를 통해 질문 여부를 판단할 수 있기 때문이다. 후속 질문 대기 중 같은 상품을 다시 클릭하면 `clicked_at`과 `follow_up_at`을 최신 값으로 갱신하여 마지막 관심 시점을 기준으로 7일을 다시 계산한다.

#### 향후 확장성

현재 재클릭 갱신 정책을 안정적으로 적용하려면 어떤 행을 갱신할지 결정하는 사용자-상품-추천유형 기준이 필요하다. 애플리케이션 트랜잭션으로 제어하거나 활성 후속 레코드를 식별하는 별도 키 및 유니크 정책을 검토할 수 있다.

후속 질문 배치 조회를 위해 `(follow_up_status, follow_up_at)` 인덱스가 필요하다. 클릭 데이터가 크게 증가하면 클릭 원본 이벤트와 후속 구매 확인 상태를 분리하고, `clicked_at` 기준 파티셔닝 또는 아카이빙을 적용할 수 있다. 추천 성과 분석을 위해 `recommendation_batch_id`, `source_screen`, `campaign_id` 등을 추가할 수 있다.

---

### 10. `product_feedbacks`

| 항목 | 내용 |
|---|---|
| 한글 테이블명 | 상품 피드백 |
| 설명 | 특정 상품에 대한 사용자의 긍정·부정 평가와 부정 사유를 관리하는 테이블이다. |
| 기능적 역할 | 사용자별 상품 선호 정보를 수집하고 이후 추천 결과 및 AI 학습 데이터에 활용한다. |
| 주요 관계 | 여러 피드백이 하나의 사용자와 상품을 각각 참조하므로 `users`, `products`와 N:1 관계를 가진다.<br>`(user_id, product_id)` UK를 통해 사용자 한 명이 상품 하나에 하나의 현재 피드백만 가지도록 제한한다. |
| PK | `id` |
| FK | `user_id` → `users.id`, `product_id` → `products.id` |
| UK | (`user_id`, `product_id`) — README 설계 의도이며 실제 DDL에 추가 필요 |

#### 컬럼 목록

| 컬럼명 | 데이터 타입 | 제약조건 / 기본값 | PK/FK |
|---|---|---|---|
| `id` | `BIGINT` | `NOT NULL` | PK |
| `user_id` | `BIGINT` | `NOT NULL; product_id와 복합 UNIQUE` | FK → `users.id` |
| `product_id` | `BIGINT` | `NOT NULL; user_id와 복합 UNIQUE` | FK → `products.id` |
| `feedback_type` | `ENUM('POSITIVE', 'NEGATIVE')` | `NOT NULL` | - |
| `dislike_reason` | `VARCHAR(500)` | `NULL` | - |
| `is_anonymous` | `BOOLEAN` | `NOT NULL; DEFAULT FALSE` | - |
| `created_at` | `DATETIME(6)` | `NOT NULL; DEFAULT CURRENT_TIMESTAMP(6)` | - |
| `updated_at` | `DATETIME(6)` | `NULL` | - |
| `deleted_at` | `DATETIME(6)` | `NULL` | - |

| 컬럼명 | 컬럼 설명 | 데이터 타입 선택 근거 |
|---|---|---|
| `id` | 상품 피드백 식별자 | JPA에서 복합키를 처리하는 복잡도를 줄이고 쓰기 중심 테이블의 행을 단순하게 식별하기 위해 대리키를 사용한다. |
| `user_id` | 피드백 작성 사용자 | 사용자-상품 조합의 유일성을 보장하면서 사용자 참조를 유지한다. |
| `product_id` | 피드백 대상 상품 | 사용자-상품 조합의 유일성을 보장하면서 상품 참조를 유지한다. |
| `feedback_type` | 상품에 대한 긍정 또는 부정 평가 | 허용 상태가 두 종류로 고정되어 있으므로 `ENUM`을 사용한다. |
| `dislike_reason` | 부정 평가 사유 | 부정 피드백에서만 선택적으로 입력하므로 `NULL`을 허용한다. |
| `is_anonymous` | 피드백 표시 시 작성자 익명 처리 여부 | 익명 여부를 참·거짓으로 표현한다. |
| `created_at` | 피드백 생성 시각 | 피드백이 최초 등록된 시점을 기록한다. |
| `updated_at` | 피드백 최종 수정 시각 | 평가나 부정 사유가 수정된 시점을 기록한다. |
| `deleted_at` | 피드백 논리 삭제 시각 | 피드백 이력을 보존하면서 일반 조회에서 제외한다. |

#### 설계 근거

사용자 한 명이 특정 상품에 대해 하나의 현재 평가만 가지도록 `(user_id, product_id)` 복합 유니크 제약조건을 사용한다. 처음에는 두 컬럼을 복합 PK로 사용하는 방식을 고려했으나, 이 테이블은 추천 결과보다 쓰기와 수정이 중심이고 JPA 복합키 구현 복잡도에 비해 클러스터드 인덱스의 이점이 크지 않다고 판단하여 대리키 `id`를 PK로 사용했다.

긍정과 부정 두 상태만 존재하므로 `feedback_type`을 `ENUM`으로 제한한다. `dislike_reason`은 부정 평가일 때만 의미가 있으므로 선택값으로 두며, 해당 조건은 애플리케이션 검증 또는 `CHECK` 제약조건으로 보완할 수 있다.

#### 향후 확장성

평가 수준이 세분화되면 별점이나 점수 컬럼을 추가할 수 있다. 부정 사유가 표준화되거나 복수 선택이 필요해지면 사유 코드 테이블과 피드백-사유 연결 테이블로 분리할 수 있다.

논리 삭제된 행도 `(user_id, product_id)` 유니크 제약조건을 점유한다. 사용자가 같은 상품에 다시 피드백을 남길 때 기존 행을 복구·갱신할지, 피드백 이력을 별도 테이블로 분리할지 정책을 정해야 한다. 추천 모델 학습 시 익명 여부와 무관하게 내부 사용자 ID를 사용할 수 있는지 개인정보 및 동의 정책도 함께 정의해야 한다.

---
<br />

<h3>11. <code>user_consents</code></h3>

항목 | 내용
-- | --
한글 테이블명 | 사용자 약관 동의
설명 | 사용자별 약관 및 개인정보·AI 활용 등의 동의 상태와 적용된 정책 버전, 동의 및 철회 시점을 관리하는 테이블
기능적 역할 | 사용자가 어떤 동의 항목에 대해 어떤 정책 버전을 기준으로 동의했는지 관리하며, 동의 철회 여부 및 시점을 추적한다.
주요 관계 | users 1 : N user_consents, consent_types 1 : N user_consents
PK | user_id
FK | user_id → users.id


<!-- notionvc: 63df1878-4c79-4d08-8bce-78cd82b7f397 -->