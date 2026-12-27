# API 명세 (크리스마스 마일섬 MVP)

> 기준: [backend](https://github.com/mile-ro/backend) `dev` 브랜치 코드(2026-12-17, `0781797`), 프론트 값은 [frontend](https://github.com/mile-ro/frontend) `dev`(2026-12-19, `9eb2303`). 코드와 이 문서가 다르면 코드가 맞고, 이 문서를 고친다.
> 범위: 지금 실제로 돌아가는 API 14개. 1:1 거리 편지와 이메일 인증 API는 아직 만들지 않았고, 추후 개발하며 추가할 예정.
> 데이터가 어디에 어떻게 저장되는지는 [데이터 모델](data-model.md)에 있음.

## 용어

| 말 | 뜻 |
|---|---|
| 마일섬 | 크리스마스 편지를 받는 사람(주인)의 지도. 12/12에 화면 이름이 「마일맵」에서 「마일섬」으로 바뀌었다([frontend#105](https://github.com/mile-ro/frontend/pull/105)). 코드 이름은 그대로 `milemap`(`milemapId`, `/api/milemaps`)과 `MAILBOX`(`hasMailbox`, `MAILBOX_CLOSED`, `type = 'MAILBOX'`)이고 모두 마일섬을 가리킨다. 서버 오류 메시지에는 아직 「마일맵」이 남아 있다 |
| 주인 / 친구 | 마일섬을 만든 사람 / 편지를 써서 보내는 사람 |
| 핀 | 마일섬 지도 위에 보이는 편지 1통의 표시. 내 마일섬(C03)과 친구 마일섬(C01)은 12/16부터 3D 지도이고([frontend#116](https://github.com/mile-ro/frontend/pull/116)), 보낸 편지는 도착 전이어도 바로 출발 지역에 마일로 요정으로 선다. 편지가 많으면 최근 48통만 세운다 |
| 마일스톤 장식 | 조건을 채우면 3D 지도에 저절로 생기는 장식 5종: 트리(편지 1통), 해안 꼬마전구(누적 100km), 산타 오두막(5통), 하늘 편지 기차(300km), 오로라(20통). 누적 거리는 받은 편지마다 주인 동네까지의 직선 거리를 더한 값이다. 프론트가 핀으로 계산하고 서버에 저장하지 않는다([frontend#127](https://github.com/mile-ro/frontend/pull/127)) |
| 봉투 · 오브제 | 봉투(`envelope`)는 핀에 보이는 편지의 겉모습이다. 오브제는 그중 고르는 모양으로, 12/12부터 3D 마일로 옷 5개(`MILO_ELF`(기본), `MILO_SANTA`, `MILO_SNOWMAN`, `MILO_REINDEER`, `MILO_BUNGEO`)를 고른다([frontend#103](https://github.com/mile-ro/frontend/pull/103)). 예전 오브제(`MILO`, `ENVELOPE`, `BUNGEOPPANG`, `TREE`, `GIFT`)는 이미 그 값으로 저장된 편지를 그릴 때만 쓴다. 3D 지도에서는 고른 옷을 입은 요정으로 그리고, 예전 오브제와 `PHOTO`, `null`도 정해 둔 마일로 옷을 입혀 그린다 |
| 누끼 스티커 | 사진에서 배경을 오려 낸 이미지를 봉투 모양으로 쓰는 것(`PHOTO`). 서비스에서 빼기로 해서 프론트에 만드는 입구가 없다(서버 기능은 그대로) |
| 마일로 얼굴 | 「내 사진으로 만들기」로 내 사진을 3D 마일로 얼굴에 입히는 것([frontend#111](https://github.com/mile-ro/frontend/pull/111)). 사진은 브라우저 안에서만 쓰고 서버에 보내지 않아서, 새로고침하면 사라지고 친구 지도와 받는 사람 화면에는 보이지 않는다 |
| 봉인 | 쓴 편지를 확정해 마일섬에 보내는 것. 봉인하면 고칠 수 없다 |
| 도착 · 배송 | 봉인한 편지는 12/25 0시에 주인에게 도착한다. 도착 시각과 받는 사람을 적어 두는 DB 기록이 배송(`deliveries`)이다 |
| 집계 대상 편지 | 마일섬의 편지 수(`letterCount`), 핀, 상태 계산에 들어가는 편지([2절](#마일섬-상태-status)) |
| 화면 코드 | `A01`, `C03` 같은 기획·디자인의 화면 번호 |

## 목차

0. [용어](#용어)
1. [공통 규칙](#1-공통-규칙)
2. [시즌과 마일섬 상태](#2-시즌과-마일섬-상태)
3. [API 한눈에](#3-api-한눈에)
4. [화면 ↔ API](#4-화면--api)
5. [세션 · 사용자](#5-세션--사용자)
6. [마일섬](#6-마일섬)
7. [편지](#7-편지)
8. [사진](#8-사진)
9. [에러 코드 전체](#9-에러-코드-전체)
10. [알려진 제약](#10-알려진-제약)
11. [바뀐 점 (12/5 이후)](#11-바뀐-점-125-이후)

---

## 1. 공통 규칙

| 항목 | 내용 |
|---|---|
| 기준 주소 | `/api`. 프론트와 같은 도메인으로 부른다(Caddy는 서버 앞에서 요청을 받는 웹서버로, `/api/*`만 백엔드로 보냄). CORS 없음 |
| 인증 | 세션 쿠키 `session`. `POST /api/sessions`로 받는다. 세션이 필요한 API는 쿠키가 없거나 만료·강제 종료면 `401 NO_SESSION` |
| 쿠키 속성 | `HttpOnly`, `Secure`, `SameSite=Lax`, `Path=/`, `Max-Age` 90일. 쿠키 값(토큰 원문)은 DB에 저장하지 않고 SHA-256 해시만 저장한다 |
| 글자 수 | 본문 1,000자, 이름 20자 같은 제한은 UTF-16 기준으로 센다. 이모지 하나는 2자로 센다 |
| 요청 본문 | JSON. 본문을 보낼 때는 `Content-Type: application/json`. 모르는 칸은 무시한다 |
| 응답 시각 | 모든 시각은 ISO-8601 **KST 오프셋(`+09:00`)**이다. 예: `2026-12-25T00:00:00+09:00` |
| 서버 시각 | 열기·닫기 판단은 모두 서버 시각으로 한다. 프론트는 응답의 `Date` 헤더로 서버 시각을 맞춘다 |
| ID | 마일섬 ID `milemapId`는 UUID(`maps.public_id`), 편지 ID `letterId`는 숫자다. 마일섬 내부 번호(`map_id`)는 밖으로 내보내지 않는다 |
| 링크 | 공유 링크 `https://milero.kr/c/{milemapId}`, 관리 링크 `https://milero.kr/m/{관리 토큰}`. 앞부분은 환경 변수 `SHARE_LINK_URL_PREFIX`, `MANAGE_LINK_URL_PREFIX`로 바꿀 수 있다 |
| 캐시 | 사람마다 다르거나 토큰·본문·사진 주소가 실리는 응답은 `Cache-Control: no-store`(API별로 적었다) |
| 사진 주소 | 응답의 사진·누끼 주소는 S3 비공개 버킷의 **5분짜리** 읽기 주소(presigned GET)이다. 만료되면 그 API를 다시 부른다 |
| Swagger | `/api/swagger-ui.html`(문서 JSON은 `/api/docs`). `SWAGGER_ENABLED=true`일 때만 켜지고 운영에서는 꺼 둔다 |

### 에러 응답

모든 에러 본문은 같은 모양이다. 프론트는 `code`로만 갈래를 나누고, `message`는 화면에 그대로 보여 줘도 되는 문장이다.

```json
{ "code": "MAILBOX_CLOSED", "message": "이미 닫힌 마일맵입니다." }
```

모든 API에 공통으로 생길 수 있는 에러다. API별 표에는 다시 적지 않는다.

| 상태 | code | 언제 |
|---|---|---|
| 400 | `INVALID_REQUEST` | 깨진 JSON, 필수 본문이 없음, 칸 타입이 틀림(예: `letterId`가 숫자가 아님), 길이 검증 실패 |
| 404 | `NOT_FOUND` | 없는 주소 |
| 405 | `METHOD_NOT_ALLOWED` | 그 주소에서 쓸 수 없는 메서드 |
| 415 | `INVALID_REQUEST` | 본문이 JSON이 아님(`Content-Type`이 틀림) |
| 429 | `TOO_MANY_REQUESTS` | 쓰기 요청 한도 초과(아래). `Retry-After` 헤더에 다시 보낼 때까지 남은 초가 온다 |
| 500 | `INTERNAL_ERROR` | 예상 못 한 서버 오류. 원인은 서버 로그에만 남기고 응답에는 넣지 않는다 |

### 쓰기 요청 한도 (429)

| 항목 | 내용 |
|---|---|
| 대상 | `/api/`로 시작하는 `POST` · `PUT` · `PATCH` · `DELETE` |
| 제외 | `GET` 전부, 받은 편지 열기 `POST /api/letters/{letterId}/open`(12/25 0시에 한꺼번에 여는 것을 막지 않으려고) |
| 한도(일반) | IP 하나당 1분(시계 기준 0초~59초)에 120번. 환경 변수 `RATE_LIMIT_WRITES_PER_MINUTE`로 바꾼다 |
| 한도(자동 저장) | 편지 임시 저장 `PATCH /api/letters/{letterId}`는 따로 세어 IP 하나당 1분에 300번. 일반 한도를 쓰지 않고, 일반 한도가 다 차도 막히지 않는다. 환경 변수 `RATE_LIMIT_AUTOSAVE_PER_MINUTE`로 바꾼다 |
| IP | 서버 앞 웹서버(Caddy)가 넣는 `X-Forwarded-For`의 첫 값 |
| 세는 곳 | 백엔드 서버 메모리. 운영은 백엔드가 2개라 실제로는 요청이 어느 쪽으로 가느냐에 따라 최대 2배까지 통과할 수 있다 |

---

## 2. 시즌과 마일섬 상태

### 시즌 (서버 고정값, KST)

| 이름 | 값 |
|---|---|
| 마일섬을 만들 수 있는 기간 | 12/1 00:00 ~ 12/24 23:59:59. 그 밖에는 `403 SEASON_CLOSED` |
| 열리는 시각 `opensAt` | 그해 12/25 00:00. 마일섬을 만들 때 저장한다 |
| 편지를 쓸 수 있는 기간 | 열리는 시각 전까지. 그 뒤에는 쓰기·고치기·봉인이 모두 `409 MAILBOX_CLOSED` |
| 시즌 종료 | 열린 해의 다음 해 1/1 00:00 (= 12/31 24시) |

### 마일섬 상태 `status`

저장하지 않고 부를 때마다 계산한다. 위에서부터 먼저 맞는 것을 쓴다.

| 상태 | 조건 | 화면 |
|---|---|---|
| `CLOSED` | 지금 ≥ 시즌 종료 | C08 시즌 종료 |
| `COLLECTING` | 지금 < 열리는 시각 | C03 내 마일섬(카운트다운), C01 친구 마일섬 |
| `OPENED` | 집계 대상 편지가 1통 이상이고 모두 열어 봄 | C07 다 본 후 |
| `READY_TO_OPEN` | 그 밖(편지가 0통이거나 안 연 편지가 남음) | C05 12/25 오픈. 0통이면 프론트가 `letterCount = 0`을 보고 「도착한 편지가 없어요」로 바꿈 |

**집계 대상 편지** = 봉인(`SEALED`)됐고 주인이 숨기지 않은 편지. 쓰다 만 초안과 숨긴 편지는 핀, `letterCount`, `OPENED` 판단에서 모두 빠진다. (숨기기 API는 아직 없어서 지금은 봉인된 편지 = 집계 대상 편지다.)

---

## 3. API 한눈에

| # | 메서드 | 주소 | 이름 | 인증 | 성공 |
|---|---|---|---|---|---|
| 1 | POST | `/api/sessions` | 세션 만들기 | 필요 없음 | 201 / 200 |
| 2 | GET | `/api/me` | 내 상태 보기 | 세션 필요 | 200 |
| 3 | POST | `/api/milemaps` | 마일섬 만들기 | 세션 필요 | 201 |
| 4 | GET | `/api/milemaps/{milemapId}` | 마일섬 보기 | 선택(있으면 주인 판단) | 200 |
| 5 | POST | `/api/milemaps/sessions` | 관리 링크로 주인 세션 받기 | 필요 없음 | 200 |
| 6 | POST | `/api/milemaps/{milemapId}/manage-link` | 관리 링크 새로 받기 | 세션 필요 | 201 |
| 7 | POST | `/api/letters` | 편지 초안 만들기 | 세션 필요 | 201 / 200 |
| 8 | GET | `/api/letters/{letterId}` | 편지 하나 보기 | 세션 필요 | 200 |
| 9 | PATCH | `/api/letters/{letterId}` | 편지 임시 저장 | 세션 필요 | 204 |
| 10 | POST | `/api/letters/{letterId}/nickname` | 닉네임 다시 뽑기 | 세션 필요 | 200 |
| 11 | POST | `/api/letters/{letterId}/seal` | 봉인하기 | 세션 필요 | 200 |
| 12 | POST | `/api/letters/{letterId}/open` | 받은 편지 열기 | 세션 필요 | 200 |
| 13 | POST | `/api/letters/{letterId}/photo/upload-url` | 사진 올릴 주소 받기 | 세션 필요 | 200 |
| 14 | DELETE | `/api/letters/{letterId}/photo` | 사진 빼기 | 세션 필요 | 204 |

---

## 4. 화면 ↔ API

| 화면 | 부르는 API |
|---|---|
| A01 랜딩 | `GET /api/me`(401이면 처음 온 사람), 「내 마일섬 만들기」에서 `POST /api/sessions` |
| A02 이름 · A07 내 위치(주인) | 없음(입력만. 위치는 기기 안에서 시군구 코드로 바꿈) |
| C00 관리 링크 저장 | `POST /api/milemaps`(응답의 `manageUrl`을 보여 줌) |
| C03 내 마일섬 | `GET /api/milemaps/{milemapId}` |
| C03-m · C03-n · C07 관리 링크 | `POST /api/milemaps/{milemapId}/manage-link` |
| C01 친구 마일섬 | `GET /api/milemaps/{milemapId}`, 「편지 쓰기」에서 `POST /api/sessions` |
| C02 편지 쓰기 | `POST /api/letters` → `GET /api/letters/{letterId}`(이어 쓰기), `PATCH`(자동 저장, 직접 적은 닉네임), `POST …/nickname`, 사진 3단계, `DELETE …/photo` |
| A03 오브제 고르기(마일로 옷 고르기) | `PATCH /api/letters/{letterId}` `{ envelopeDesign }`(`MILO_*`) |
| 마일로 얼굴 만들기(내 사진) | 없음(서버에 저장하지 않음) |
| A03-b 누끼 스티커(프론트에 입구 없음) | `POST …/photo/upload-url`(`ENVELOPE_IMAGE`) → S3 `PUT` → `PATCH` `{ envelopeImageKey, envelopeDesign: "PHOTO" }` |
| A07 출발 위치(방문자) | `PATCH /api/letters/{letterId}` `{ sigunguCode }` |
| A08 봉인 확인 | `GET /api/letters/{letterId}`(요약), `POST /api/letters/{letterId}/seal` |
| C05 · C07 · C08 | `GET /api/milemaps/{milemapId}`(`status`로 화면 선택) |
| C06 편지 열람 | `POST /api/letters/{letterId}/open` |
| C09 · C10 · C10-b 되찾기 | `GET /api/me`, `POST /api/milemaps/sessions`, `GET /api/milemaps/{milemapId}` |

---

## 5. 세션 · 사용자

### 1) POST `/api/sessions` 세션 만들기

처음 온 사람에게 익명 사용자와 세션 쿠키를 만들어 준다. 가입 없이 「이 브라우저 = 사용자 N번」으로 알아보려는 것이다. 마일섬 만들기, 편지 쓰기처럼 세션이 필요한 API보다 먼저 부른다.

- 인증: 필요 없음
- 요청: 본문 없음
- 응답: 본문 없음

| 상태 | 의미 |
|---|---|
| 201 | 익명 사용자와 세션을 새로 만듦. `Set-Cookie: session=…` |
| 200 | 이미 쓸 수 있는 쿠키가 있음. 쿠키를 새로 주지 않고 사용자도 늘리지 않음 |

- 쿠키를 받기 전에 동시에 두 번 보내면 서버가 구분할 수 없어 사용자가 둘 생길 수 있다. 프론트에서 연달아 누르는 것을 막는다.

### 2) GET `/api/me` 내 상태 보기

앱에 들어왔을 때 어느 화면으로 보낼지 정하는 데 필요한 것만 준다. 마일섬 내용은 「마일섬 보기」에서 받는다.

- 인증: 세션 필요 · 응답 `Cache-Control: no-store`

응답 `200`
```json
{ "milemapId": "3f2a8c1e-7b1d-4c2e-9a0f-1b2c3d4e5f60", "hasMailbox": true, "draftLetterId": null, "emailVerified": false }
```

| 칸 | 타입 | 내용 |
|---|---|---|
| `milemapId` | UUID \| null | 내가 만든 마일섬. 없으면 `null` |
| `hasMailbox` | boolean | `milemapId != null`과 같음 |
| `draftLetterId` | number \| null | **지금은 항상 `null`**. 쓰던 초안은 `POST /api/letters`가 200으로 돌려줘서 여기서 따로 주지 않는다 |
| `emailVerified` | boolean | 이메일 인증을 마쳤는지. MVP에서는 항상 `false` |

| 상태 | code | 의미 |
|---|---|---|
| 401 | `NO_SESSION` | 세션 없음. **에러가 아니라 「처음 온 사람」 신호**로 쓴다 |

---

## 6. 마일섬

### 3) POST `/api/milemaps` 마일섬 만들기

크리스마스 편지를 받을 내 지도를 만든다. 만들면 친구에게 뿌릴 공유 링크와 나만 쓰는 관리 링크가 생긴다.

- 인증: 세션 필요 · 응답 `Cache-Control: no-store`
- 사용자당 1개. 12/1~12/24에만 만들 수 있다.

요청
```json
{ "name": "혜지", "sigunguCode": "11440" }
```

| 칸 | 필수 | 규칙 |
|---|---|---|
| `name` | O | 1~20자, 공백만은 안 됨, 제어문자(NUL 등) 안 됨. 「○○의 마일섬」은 프론트가 붙인다 |
| `sigunguCode` | O | 시군구 코드 5자리(목록에 있는 코드). 좌표는 받지 않는다 |

응답 `201`
```json
{
  "milemapId": "3f2a8c1e-7b1d-4c2e-9a0f-1b2c3d4e5f60",
  "name": "혜지",
  "shareUrl": "https://milero.kr/c/3f2a8c1e-7b1d-4c2e-9a0f-1b2c3d4e5f60",
  "manageUrl": "https://milero.kr/m/<관리 토큰>",
  "status": "COLLECTING",
  "letterCount": 0
}
```
- `manageUrl`의 토큰 원문은 **이 응답에서 한 번만** 나간다. 서버에는 해시만 있어서 다시 보여 줄 수 없다.

| 상태 | code | 의미 |
|---|---|---|
| 401 | `NO_SESSION` | 세션 없음 |
| 400 | `INVALID_REQUEST` | 이름이 비었거나 20자 초과이거나 제어문자가 있음 |
| 403 | `SEASON_CLOSED` | 만들 수 있는 기간이 아님 |
| 400 | `INVALID_LOCATION` | 시군구 코드가 없거나 목록에 없는 코드 |
| 409 | `MAILBOX_ALREADY_EXISTS` | 이미 내 마일섬이 있음(동시에 두 번 보내도 DB가 하나만 받음) |

판정 순서: 위 표 순서(401 → 400 이름 → 403 → 400 지역 → 409).

### 4) GET `/api/milemaps/{milemapId}` 마일섬 보기

주인과 친구가 **같은 주소**를 쓴다. 쿠키가 그 마일섬 주인 것이면 주인 화면, 아니면 친구 화면이다.

- 인증: 선택. 쿠키가 없거나 만료여도 401이 아니라 친구로 본다 · 응답 `Cache-Control: no-store`

응답 `200`
```json
{
  "milemapId": "3f2a8c1e-7b1d-4c2e-9a0f-1b2c3d4e5f60",
  "name": "혜지",
  "status": "COLLECTING",
  "letterCount": 1,
  "ownerSigunguCode": "11440",
  "pins": [
    {
      "letterId": 12,
      "senderNickname": "커비",
      "envelopeDesign": "MILO_SANTA",
      "envelopeImageUrl": null,
      "departureSigunguCode": "26350",
      "departedAt": "2026-12-03T21:10:00+09:00",
      "arrivedAt": null,
      "openedAt": null
    }
  ],
  "isOwner": true,
  "shareUrl": "https://milero.kr/c/3f2a8c1e-7b1d-4c2e-9a0f-1b2c3d4e5f60",
  "unlockScore": 1
}
```

| 칸 | 내용 |
|---|---|
| `name` | **주인 이름**(「○○의 마일섬」의 ○○). 마일섬 제목이 아니다 |
| `status` | [마일섬 상태](#마일섬-상태-status) |
| `letterCount` | 집계 대상 편지 수 |
| `ownerSigunguCode` | 주인 지역(도착지) |
| `pins[]` | 집계 대상 편지마다 하나. 봉인한 순서대로 |
| `pins[].letterId` | **주인일 때만** 값이 있고 친구에게는 `null`(편지 열기는 주인만 하므로) |
| `pins[].envelopeDesign` | 오브제 코드(마일로 옷 `MILO_*`, 예전 오브제 `MILO`·`ENVELOPE`·`BUNGEOPPANG`·`TREE`·`GIFT`, 누끼면 `PHOTO`). 고르지 않았으면 `null`(프론트는 기본 마일로 `MILO_ELF`로 그림) |
| `pins[].envelopeImageUrl` | 누끼 스티커 읽기 주소(5분). 없으면 `null`. 3D 지도에서는 쓰지 않음 |
| `pins[].departureSigunguCode` | 출발 지역 |
| `pins[].departedAt` | 봉인한 시각 |
| `pins[].arrivedAt` | 도착 시각. 이미 도착한 편지에만 값이 있고, 도착 전이면 `null`(프론트는 `null`이어도 지도에 요정을 세움). 크리스마스 편지는 12/25 0시부터 값이 생긴다 |
| `pins[].openedAt` | 주인이 처음 연 시각. 안 열었으면 `null`. **주인일 때만** 값이 있고 친구에게는 항상 `null` |
| `isOwner` | 쿠키가 주인 것인지. 쿠키를 잃은 주인도 `false`로 보인다(관리 링크로 되찾은 뒤 다시 부름) |
| `shareUrl` | 주인일 때만. 친구에게는 `null` |
| `unlockScore` | 해금 점수(정수). 주인과 친구에게 같은 값. 지금 프론트는 쓰지 않음. [계산 방법](#해금-점수-unlockscore) |

| 상태 | code | 의미 |
|---|---|---|
| 404 | `MAILBOX_NOT_FOUND` | 없는 마일섬. UUID 모양이 아닌 ID도 같음 |

#### 해금 점수 `unlockScore`

- 점수 = 편지가 온 서로 다른 시·군 수 + 서로 다른 보낸 사람 10명 이상이 편지를 보낸 시·군 수.
- 집계 대상 편지로만 센다. 도착했는지, 열었는지는 보지 않는다.
- 시·군 묶음: 서울과 광역시는 구를 모두 합쳐 하나, 광주(`12200`~`12399`)도 하나. `수원시장안구`처럼 시 아래 구는 그 시 하나. 군은 광역시 안에 있어도 각각 하나.
- 서버는 계속 보내지만 지금 프론트는 쓰지 않는다. 12/17부터 마일스톤 장식은 편지 수와 누적 거리로 연다([frontend#127](https://github.com/mile-ro/frontend/pull/127)).

### 5) POST `/api/milemaps/sessions` 관리 링크로 주인 세션 받기

쿠키를 잃은 주인(인스타그램 등 앱 안 브라우저(인앱)를 껐다 켬 등)이 저장해 둔 관리 링크로 돌아올 때 부른다. 새 사용자를 만들지 않고 원래 주인에게 세션을 새로 준다.

- 인증: 필요 없음 · 응답 `Cache-Control: no-store`
- 토큰은 서버·프록시 접속 기록에 남지 않게 주소가 아니라 **본문**으로 받는다.

요청
```json
{ "token": "<관리 링크의 토큰>" }
```

응답 `200` + `Set-Cookie`(그 마일섬 주인의 세션. 이미 다른 쿠키가 있어도 덮어씀)
```json
{ "milemapId": "3f2a8c1e-7b1d-4c2e-9a0f-1b2c3d4e5f60" }
```

| 상태 | code | 의미 |
|---|---|---|
| 400 | `INVALID_REQUEST` | 본문이 없거나 토큰이 비었음 |
| 404 | `INVALID_MANAGE_TOKEN` | 없는 토큰, 또는 새로 받아서 무효가 된 옛 토큰(둘을 구분하지 않음) |

### 6) POST `/api/milemaps/{milemapId}/manage-link` 관리 링크 새로 받기

관리 링크가 새었을 때 새 링크로 바꾼다.

- 인증: 세션 필요 · 응답 `Cache-Control: no-store`
- 요청: 본문 없음

응답 `201`
```json
{ "manageUrl": "https://milero.kr/m/<새 관리 토큰>" }
```
- 옛 링크는 이 순간부터 쓸 수 없다(되찾기에서 404).
- 지금 브라우저의 세션만 남기고 주인의 다른 세션은 모두 끊는다(옛 링크로 다른 사람이 세션을 받아 갔을 수 있어서).
- 링크 「다시 보기」는 없다(서버에 원문이 없음).

| 상태 | code | 의미 |
|---|---|---|
| 401 | `NO_SESSION` | 세션 없음 |
| 404 | `MAILBOX_NOT_FOUND` | 없는 마일섬. UUID 모양이 아닌 ID도 같음 |
| 403 | `NOT_MAILBOX_OWNER` | 쿠키가 이 마일섬 주인이 아님 |

판정 순서: 401 → 404 → 403.

---

## 7. 편지

### 편지 편집 API 공통 판정 순서

임시 저장(PATCH), 닉네임 다시 뽑기, 봉인은 아래 순서로 먼저 걸리는 에러를 돌려준다. 프론트는 코드 하나씩만 보고 갈래를 나눈다.

| 순서 | 상태 | code | 의미 |
|---|---|---|---|
| 0 | 401 | `NO_SESSION` | 세션 없음 |
| 1 | 404 | `LETTER_NOT_FOUND` | 없는 편지 |
| 2 | 403 | `NOT_LETTER_OWNER` | 내가 쓴 편지가 아님(쿠키를 잃고 새 세션이 된 경우도 여기) |
| 3 | 404 | `LETTER_NOT_FOUND` | 마일섬이 없는 편지(1:1 편지. MVP에서는 만들 수 없음) |
| 4 | 409 | `ALREADY_SEALED` | 이미 봉인된 편지 |
| 5 | 409 | `MAILBOX_CLOSED` | 마일섬이 열리는 시각(12/25 0시)이 지남 |
| 6 | 400 | (API별) | 값 검증 |

### 7) POST `/api/letters` 편지 초안 만들기

친구가 C02(편지 쓰기)에 들어가는 순간 한 번 부른다. 닉네임은 서버가 뽑아 준다. 친구는 이 이름을 [다시 뽑거나](#10-post-apilettersletteridnickname-닉네임-다시-뽑기) [직접 적은 이름](#9-patch-apilettersletterid-편지-임시-저장)으로 바꿀 수 있다.

- 인증: 세션 필요
- 같은 사람이 같은 마일섬에 쓰던 초안이 있으면 새로 만들지 않고 **그 초안을 `200`으로** 돌려준다(새로 만들면 `201`). 초안은 마일섬마다 한 사람에 하나이다(동시에 두 번 불러도 DB가 하나만 둠).
- 봉인한 뒤에는 같은 마일섬에 또 쓸 수 있다. 편지 수 제한은 없다.

요청 (본문 전체를 생략해도 되지만 `milemapId`가 없으면 403)
```json
{ "milemapId": "3f2a8c1e-7b1d-4c2e-9a0f-1b2c3d4e5f60" }
```

| 칸 | 필수 | 규칙 |
|---|---|---|
| `milemapId` | O | 편지를 남길 마일섬 |
| `envelopeDesign` | | 30자 이하. 새로 만들 때만 저장 |
| `envelopeDecoration` | | JSON 객체, 16KB 이하. 새로 만들 때만 저장 |
| `content` | | 본문 1,000자 이하. 새로 만들 때만 저장(암호화) |

- 쓰던 초안을 돌려줄 때(200)는 `envelopeDesign`, `envelopeDecoration`, `content`를 **무시**한다. 값은 `PATCH`로 고친다. 지금 프론트는 `milemapId`만 보낸다.

응답 `201` / `200`
```json
{ "letterId": 12, "senderNickname": "커비" }
```
- 닉네임 풀(25개): 커비, 소니, 미니, 감자, 신지, 에디, 카일, 카티, 해나, 훈, 데이빗, 미아, 옴마, 감야, 우찬, 카본, 상현, 지니, 뚜뚜, 쳇쳇, 스카이, 테리, 도리, 로보, 아크.
- 같은 마일섬에서 아직 안 쓰인 이름(초안 포함) 중 무작위로 뽑는다. 풀을 다 쓰면(26통째부터) 쓰인 이름에서 다시 뽑아 이름이 겹칠 수 있다(번호는 붙이지 않음). 여러 명이 동시에 만들면 풀이 남아 있어도 겹칠 수 있다.

| 상태 | code | 의미 |
|---|---|---|
| 401 | `NO_SESSION` | 세션 없음 |
| 400 | `INVALID_REQUEST` | `envelopeDesign` 30자 초과, `content` 1,000자 초과, 깨진 JSON |
| 403 | `DISTANCE_LETTER_CLOSED` | `milemapId` 없이 만듦(1:1 편지는 아직 못 씀) |
| 400 | `INVALID_ENVELOPE_DECORATION` | `envelopeDecoration`이 객체가 아니거나 16KB 초과 |
| 404 | `MAILBOX_NOT_FOUND` | 없는 마일섬. UUID 모양이 아닌 ID도 같음 |
| 403 | `MAILBOX_OWNER_CANNOT_WRITE` | 주인이 자기 마일섬에 씀 |
| 409 | `MAILBOX_CLOSED` | 12/25 0시가 지나 닫힌 마일섬 |

판정 순서: 위 표 순서. 다 통과하면 쓰던 초안(200) 또는 새 초안(201).

### 8) GET `/api/letters/{letterId}` 편지 하나 보기

쓰던 편지 이어 쓰기(C02)와 봉인 확인 요약(A08)에 쓴다. 12/25에 받은 편지를 여는 것은 이 API가 아니라 「받은 편지 열기」이다(처음 연 시각을 남겨야 해서).

- 인증: 세션 필요 · 응답 `Cache-Control: no-store`

응답 `200`
```json
{
  "letterId": 12,
  "senderNickname": "커비",
  "envelopeDesign": "PHOTO",
  "envelopeDecoration": null,
  "envelopeImageUrl": "https://<bucket>.s3.ap-northeast-2.amazonaws.com/letters/12/envelope/…png?X-Amz-…",
  "content": "혜지야 메리 크리스마스!",
  "photo": { "url": "https://…/letters/12/photo/…jpg?X-Amz-…", "layout": { "x": 0.1, "y": 0.2, "scale": 1.2 } },
  "departureSigunguCode": "26350",
  "status": "DRAFT",
  "sealedAt": null
}
```

| 칸 | 내용 |
|---|---|
| `envelopeDesign` | 오브제 코드. 없으면 `null` |
| `envelopeDecoration` | 스티커 꾸미기 JSON(`{ "stickers": [...] }`). 없으면 `null`. 지금 프론트는 쓰지 않음 |
| `envelopeImageUrl` | 누끼 스티커 읽기 주소(5분). 없으면 `null` |
| `content` | 본문. 볼 권한이 없으면 `null` |
| `photo` | 본문 사진. 사진이 없거나 볼 권한이 없으면 `null`. `url`은 주소를 못 만들면 `null`, `layout`은 저장 안 했으면 `null` |
| `departureSigunguCode` | 출발 지역. 없으면 `null` |
| `status` | `DRAFT` 또는 `SEALED`(마일섬의 `status`와 다른 값) |
| `sealedAt` | 봉인 시각. 봉인 전이면 `null` |

본문·사진을 볼 수 있는 사람
- **쓴 사람**: 언제나 본다.
- **받는 사람(마일섬 주인)**: 도착(12/25 0시) 뒤에만 본다. 그 전에는 `content`, `photo`가 `null`이다.

| 상태 | code | 의미 |
|---|---|---|
| 401 | `NO_SESSION` | 세션 없음 |
| 404 | `LETTER_NOT_FOUND` | 없는 편지, 또는 마일섬이 없는 1:1 편지 |
| 403 | `NOT_LETTER_OWNER` | 쓴 사람도 받는 사람도 아님 |

판정 순서: 401 → 404 → 403.

### 9) PATCH `/api/letters/{letterId}` 편지 임시 저장

보낸 칸만 바꾼다. 보내지 않은 칸과 `null`인 칸은 그대로 둔다. 임시 저장 버튼은 없고 프론트가 자동으로 보낸다(입력이 1.5초 멈추거나 화면을 떠날 때).

- 인증: 세션 필요
- 응답 `204`(본문 없음)

요청 (모든 칸 선택)
```json
{
  "content": "혜지야 메리 크리스마스!",
  "photoLayout": { "x": 0.1, "y": 0.2, "scale": 1.2 },
  "photoKey": "letters/12/photo/0b6f3c1a-2d4e-4f5a-8b9c-0d1e2f3a4b5c.jpg",
  "envelopeDesign": "MILO_SANTA",
  "envelopeDecoration": { "stickers": [ { "key": "star", "x": 0.4, "y": 0.2, "scale": 1, "rotation": 0 } ] },
  "envelopeImageKey": "letters/12/envelope/7a8b9c0d-1e2f-4a3b-8c4d-5e6f7a8b9c0d.png",
  "sigunguCode": "26350",
  "senderNickname": "산타할아버지"
}
```

| 칸 | 규칙 | 저장 위치 |
|---|---|---|
| `content` | 1,000자 이하 | `letter_data`(암호화) |
| `photoLayout` | `{ x, y, scale }` 딱 세 칸, 모두 숫자(절댓값 1,000,000 이하) | `letter_data`(암호화) |
| `photoKey` | 본문 사진 키. [사진 올리기](#13-post-apilettersletteridphotoupload-url-사진-올릴-주소-받기) 응답의 `key`. 이 편지의 `letters/{letterId}/photo/` 폴더 것만 받고, S3에 실제로 올라가 있어야 함 | `letter_data`(암호화) |
| `envelopeDesign` | 영문·숫자·`_`·`-` 1~30자. 프론트 값: 마일로 옷 `MILO_ELF`, `MILO_SANTA`, `MILO_SNOWMAN`, `MILO_REINDEER`, `MILO_BUNGEO`(서버는 목록을 확인하지 않음) | `envelope`(평문) |
| `envelopeDecoration` | `{ "stickers": [...] }`만. 16KB 이하, 스티커 50개 이하. 스티커는 `key`(영문·숫자·`_`·`-` 1~50자), `x`, `y` 필수, `scale`, `rotation` 선택. 다른 칸이 있으면 거절 | `envelope`(평문) |
| `envelopeImageKey` | 누끼 스티커 키. `letters/{letterId}/envelope/{이름}.(jpg\|png\|webp)` 모양만 받음. S3에 있는지는 확인하지 않음 | `envelope`(평문) |
| `sigunguCode` | 출발 지역 5자리(목록에 있는 코드) | `departure_sigungu_code`(평문) |
| `senderNickname` | 직접 적은 닉네임. 앞뒤 공백을 빼고 1~10자, 제어문자(NUL·줄바꿈 등) 안 됨. 겹쳐도 됨. 다시 뽑기와 같은 칸을 바꾼다 | `sender_nickname`(평문) |

- 봉투 칸(`envelope`)은 도착 전에도 지도 핀에 보여야 해서 평문이고, 본문·사진 칸(`letter_data`)은 KMS 봉투 암호화로 저장한다([데이터 모델](data-model.md#letter_data-본문사진-암호화)).
- 값 검증에 하나라도 걸리면 아무것도 저장하지 않는다.
- 같은 편지에 동시에 저장하면 서버가 한 줄로 세워서 서로의 칸을 덮어쓰지 않는다.

| 상태 | code | 의미 |
|---|---|---|
| (공통) | | [편집 API 공통 판정 순서](#편지-편집-api-공통-판정-순서) 0~5 |
| 400 | `CONTENT_TOO_LONG` | 본문 1,000자 초과 |
| 400 | `INVALID_REGION` | 목록에 없는 출발 지역 |
| 400 | `INVALID_ENVELOPE` | `envelopeDesign`, `envelopeDecoration`, `envelopeImageKey` 중 하나가 규칙에 안 맞음 |
| 400 | `INVALID_PHOTO_LAYOUT` | `photoLayout`이 `{x, y, scale}` 숫자 세 칸이 아님 |
| 400 | `INVALID_PHOTO_KEY` | `photoKey` 모양이 틀렸거나 이 편지의 사진 폴더 것이 아님 |
| 404 | `PHOTO_NOT_UPLOADED` | S3에 사진이 아직 없음 |
| 400 | `PHOTO_MISMATCH` | 올라간 파일의 형식이나 크기가 허용 조건과 다름 |
| 400 | `NICKNAME_REQUIRED` | `senderNickname`이 빈 값이거나 공백만 |
| 400 | `NICKNAME_TOO_LONG` | `senderNickname`이 10자 초과 |
| 400 | `INVALID_NICKNAME` | `senderNickname`에 제어문자가 있음 |

값 검증 순서: 위 표 순서(`CONTENT_TOO_LONG` → … → `INVALID_NICKNAME`). `senderNickname`을 보내지 않거나 `null`이면 이름은 그대로다.

### 10) POST `/api/letters/{letterId}/nickname` 닉네임 다시 뽑기

C02에서 「다시 뽑기」를 누르면 새 닉네임을 받는다. 바로 저장된다.

- 인증: 세션 필요 · 요청 본문 없음

응답 `200`
```json
{ "senderNickname": "아크" }
```
- 지금 이름은 다시 주지 않는다. 뽑는 규칙은 [초안 만들기](#7-post-apiletters-편지-초안-만들기)와 같다.

에러: [편집 API 공통 판정 순서](#편지-편집-api-공통-판정-순서) 0~5(값 검증 없음).

### 11) POST `/api/letters/{letterId}/seal` 봉인하기

A08에서 편지를 마일섬에 보낸다. 봉인하면 고칠 수 없다.

- 인증: 세션 필요 · 요청 본문 없음

응답 `200`
```json
{ "shareUrl": null }
```
- 크리스마스 편지는 공유 링크가 없어서 `shareUrl`은 항상 `null`이다.
- 서버가 한 트랜잭션으로 편지를 `SEALED`로 바꾸고, 마일섬 주인에게 가는 배송 한 줄을 만든다(받는 사람 = 주인, 도착 지역 = 주인 지역, 도착 시각 = 12/25 0시). 둘 중 하나라도 실패하면 모두 되돌린다.
- 필수 값: 본문(공백만은 안 됨), 출발 지역.

| 상태 | code | 의미 |
|---|---|---|
| (공통) | | [편집 API 공통 판정 순서](#편지-편집-api-공통-판정-순서) 0~5. 두 번 눌렀으면 `409 ALREADY_SEALED`(프론트는 성공으로 봄) |
| 400 | `MISSING_FIELDS` | 본문 또는 출발 지역이 비었음 |

### 12) POST `/api/letters/{letterId}/open` 받은 편지 열기

12/25 0시 이후 마일섬 주인이 편지를 한 통씩 연다(C06).

- 인증: 세션 필요 · 요청 본문 없음 · 응답 `Cache-Control: no-store`
- [쓰기 요청 한도](#쓰기-요청-한도-429)에서 빠진다.
- 처음 열 때만 연 시각(`first_opened_at`)을 남긴다. 다시 열어도 `200`이고 같은 내용이다. 모든 편지를 열면 마일섬 상태가 `OPENED`가 된다.
- 시즌 종료(`CLOSED`) 뒤에도 열 수 있다.

응답 `200`
```json
{
  "senderNickname": "커비",
  "recipientName": "혜지",
  "envelopeDesign": "TREE",
  "envelopeDecoration": null,
  "envelopeImageUrl": null,
  "content": "혜지야 메리 크리스마스!",
  "hanmadi": null,
  "photo": { "url": "https://…/letters/12/photo/…jpg?X-Amz-…", "layout": { "x": 0.1, "y": 0.2, "scale": 1.2 } },
  "departureSigunguCode": "26350",
  "arrivalSigunguCode": "11440",
  "departedAt": "2026-12-03T21:10:00+09:00",
  "arrivedAt": "2026-12-25T00:00:00+09:00"
}
```

| 칸 | 내용 |
|---|---|
| `recipientName` | 받는 사람 = 주인 이름(마일섬 보기 응답의 `name`과 같은 값) |
| `hanmadi` | 항상 `null`(1:1 편지에서 쓰는 짧은 문구 칸) |
| `photo` | 사진이 없으면 `null`. `url`은 5분짜리 읽기 주소 |
| `arrivalSigunguCode` | 도착 지역(주인 지역) |
| `departedAt` | 봉인한 시각 |
| `arrivedAt` | 도착 시각(12/25 0시) |

| 상태 | code | 의미 |
|---|---|---|
| 401 | `NO_SESSION` | 세션 없음. 프론트는 관리 링크로 되찾기(C09)로 보냄 |
| 404 | `LETTER_NOT_FOUND` | 없는 편지, 또는 배송이 없는 편지(봉인 전) |
| 403 | `NOT_RECIPIENT` | 받는 사람(마일섬 주인)이 아님 |
| 409 | `NOT_YET_ARRIVED` | 12/25 0시 전 |

판정 순서: 401 → 404 → 403 → 409.

---

## 8. 사진

본문 사진과 누끼 스티커는 우리 서버를 거치지 않고 S3에 직접 올린다. 3단계다.

1. `POST /api/letters/{letterId}/photo/upload-url`로 60초짜리 업로드 주소와 `key`를 받는다.
2. 받은 주소로 파일을 `PUT`한다. `Content-Type`과 크기가 1단계에서 보낸 값과 같아야 S3가 받아 준다(다르면 S3가 403).
3. 편지에 붙인다.
   - 본문 사진: `PATCH /api/letters/{letterId}` `{ "photoKey": key, "photoLayout": {...} }`
   - 누끼 스티커: `PATCH /api/letters/{letterId}` `{ "envelopeImageKey": key, "envelopeDesign": "PHOTO" }`

| 용도 `purpose` | 폴더 | 누구에게 보이나 |
|---|---|---|
| `LETTER_PHOTO` | `letters/{letterId}/photo/` | 쓴 사람, 도착 뒤 받는 사람 |
| `ENVELOPE_IMAGE` | `letters/{letterId}/envelope/` | 지도 핀이라 친구에게도 바로 보임 |

- 파일은 jpeg, png, webp만, 최대 5MB(5,242,880바이트)이다. 버킷은 비공개이고 서버 측 암호화(SSE-KMS)가 켜져 있다.
- 누끼 스티커의 테두리·크기·회전은 프론트가 이미지에 구워서 올린다. 서버는 키만 저장한다.

### 13) POST `/api/letters/{letterId}/photo/upload-url` 사진 올릴 주소 받기

- 인증: 세션 필요

요청 (본문 필수)
```json
{ "purpose": "LETTER_PHOTO", "contentType": "image/jpeg", "contentLength": 482113 }
```

| 칸 | 규칙 |
|---|---|
| `purpose` | `LETTER_PHOTO` 또는 `ENVELOPE_IMAGE` |
| `contentType` | `image/jpeg`, `image/png`, `image/webp` |
| `contentLength` | 파일 크기(바이트). 1 이상 5,242,880 이하 |

응답 `200`
```json
{ "key": "letters/12/photo/0b6f3c1a-2d4e-4f5a-8b9c-0d1e2f3a4b5c.jpg", "uploadUrl": "https://<bucket>.s3.ap-northeast-2.amazonaws.com/letters/12/photo/…?X-Amz-…" }
```
- `key` 모양: `letters/{letterId}/{photo|envelope}/{UUID}.{jpg|png|webp}`. 부를 때마다 새 키다.
- 바꾸고 싶으면 새 주소를 받아 새 키로 올린 뒤 PATCH로 키를 바꾼다.

| 상태 | code | 의미 |
|---|---|---|
| 401 | `NO_SESSION` | 세션 없음 |
| 404 | `LETTER_NOT_FOUND` | 없는 편지 |
| 403 | `NOT_LETTER_OWNER` | 내 편지가 아님 |
| 409 | `ALREADY_SEALED` | 봉인된 편지 |
| 409 | `MAILBOX_CLOSED` | 12/25 0시 지남 |
| 400 | `INVALID_PURPOSE` | `purpose`가 두 값이 아님 |
| 400 | `UNSUPPORTED_CONTENT_TYPE` | jpeg, png, webp가 아님 |
| 400 | `INVALID_CONTENT_LENGTH` | 크기가 없거나 0 이하 |
| 400 | `PHOTO_TOO_LARGE` | 5MB 초과 |

판정 순서: 위 표 순서.

### 14) DELETE `/api/letters/{letterId}/photo` 사진 빼기

본문 사진을 뺀다. S3 파일을 지우고 `letter_data`의 `photoKey`, `photoLayout`을 비운다. 누끼 스티커는 건드리지 않는다.

- 인증: 세션 필요
- 응답 `204`. 사진이 없어도 `204`.

| 상태 | code | 의미 |
|---|---|---|
| 401 | `NO_SESSION` | 세션 없음 |
| 404 | `LETTER_NOT_FOUND` | 없는 편지 |
| 403 | `NOT_LETTER_OWNER` | 내 편지가 아님 |
| 409 | `ALREADY_SEALED` | 봉인된 편지 |
| 409 | `MAILBOX_CLOSED` | 12/25 0시 지남 |

---

## 9. 에러 코드 전체

| code | 상태 | 메시지 | 나오는 API |
|---|---|---|---|
| `INVALID_REQUEST` | 400 · 415 | 요청 형식이 올바르지 않습니다. | 전부 |
| `NOT_FOUND` | 404 | 요청한 주소를 찾을 수 없습니다. | 없는 주소 |
| `METHOD_NOT_ALLOWED` | 405 | 이 주소에서 쓸 수 없는 메서드입니다. | 틀린 메서드 |
| `TOO_MANY_REQUESTS` | 429 | 요청이 너무 많아요. 잠시 후 다시 시도해 주세요. | 쓰기 요청 전부(열기 제외) |
| `INTERNAL_ERROR` | 500 | 서버에 문제가 생겼습니다. 잠시 후 다시 시도해 주세요. | 전부 |
| `NO_SESSION` | 401 | 세션이 없거나 만료되었습니다. 다시 시작해 주세요. | 세션 필요 API |
| `SEASON_CLOSED` | 403 | 지금은 마일맵을 만들 수 없는 기간입니다. | 3 |
| `INVALID_LOCATION` | 400 | 올바르지 않은 지역입니다. | 3 |
| `MAILBOX_ALREADY_EXISTS` | 409 | 이미 내 마일맵이 있습니다. | 3 |
| `MAILBOX_NOT_FOUND` | 404 | 마일맵을 찾을 수 없습니다. | 4, 6, 7 |
| `INVALID_MANAGE_TOKEN` | 404 | 관리 링크가 올바르지 않거나 더 이상 쓸 수 없습니다. | 5 |
| `NOT_MAILBOX_OWNER` | 403 | 내 마일맵이 아닙니다. | 6 |
| `DISTANCE_LETTER_CLOSED` | 403 | 지금은 마일맵 없이 편지를 쓸 수 없습니다. | 7 |
| `INVALID_ENVELOPE_DECORATION` | 400 | 봉투 꾸미기 값은 16KB 이하의 JSON 객체여야 합니다. | 7 |
| `MAILBOX_OWNER_CANNOT_WRITE` | 403 | 내 마일맵에는 편지를 쓸 수 없습니다. | 7 |
| `MAILBOX_CLOSED` | 409 | 이미 닫힌 마일맵입니다. | 7, 9, 10, 11, 13, 14 |
| `LETTER_NOT_FOUND` | 404 | 편지를 찾을 수 없습니다. | 8~14 |
| `NOT_LETTER_OWNER` | 403 | 내가 쓴 편지가 아닙니다. | 8, 9, 10, 11, 13, 14 |
| `ALREADY_SEALED` | 409 | 이미 봉인된 편지입니다. | 9, 10, 11, 13, 14 |
| `CONTENT_TOO_LONG` | 400 | 본문은 1,000자 이하여야 합니다. | 9 |
| `INVALID_REGION` | 400 | 존재하지 않는 출발 지역입니다. | 9 |
| `INVALID_ENVELOPE` | 400 | 봉투 값이 올바르지 않습니다. | 9 |
| `INVALID_PHOTO_LAYOUT` | 400 | 사진 위치 값이 올바르지 않습니다. | 9 |
| `INVALID_PHOTO_KEY` | 400 | 사진 경로 형식이 올바르지 않습니다. | 9 |
| `PHOTO_NOT_UPLOADED` | 404 | 업로드된 사진을 찾을 수 없습니다. | 9 |
| `PHOTO_MISMATCH` | 400 | 업로드된 사진이 허용 조건과 다릅니다. | 9 |
| `NICKNAME_REQUIRED` | 400 | 닉네임은 필수입니다. | 9 |
| `NICKNAME_TOO_LONG` | 400 | 닉네임은 10자 이하여야 합니다. | 9 |
| `INVALID_NICKNAME` | 400 | 닉네임에 쓸 수 없는 글자가 있습니다. | 9 |
| `MISSING_FIELDS` | 400 | 본문과 출발 지역을 모두 채워야 봉인할 수 있습니다. | 11 |
| `NOT_RECIPIENT` | 403 | 받는 사람이 아닙니다. | 12 |
| `NOT_YET_ARRIVED` | 409 | 아직 도착하지 않은 편지입니다. | 12 |
| `INVALID_PURPOSE` | 400 | 사진 용도가 올바르지 않습니다. | 13 |
| `UNSUPPORTED_CONTENT_TYPE` | 400 | jpeg, png, webp 사진만 올릴 수 있습니다. | 13 |
| `INVALID_CONTENT_LENGTH` | 400 | 사진 크기가 올바르지 않습니다. | 13 |
| `PHOTO_TOO_LARGE` | 400 | 사진 크기가 허용 한도를 넘었습니다. | 13 |

프론트가 스스로 만드는 코드(서버 응답 아님): `NETWORK_ERROR`(연결 실패), `TIMEOUT`(15초, 사진 업로드는 2분), `INVALID_RESPONSE`(응답 모양이 이 명세와 다름), `UPLOAD_FAILED`(S3 `PUT` 실패), `UNKNOWN`(본문에 `code`가 없음).

---

## 10. 알려진 제약

| 내용 | 영향 | 관련 |
|---|---|---|
| PATCH에서 `null`은 「그대로 둠」이라 `envelopeImageKey`를 비울 수 없음 | 누끼 스티커를 붙였다가 다른 오브제로 바꿔도 키가 남음. 프론트는 `envelopeDesign`이 `PHOTO`일 때만 누끼를 보여 줌 | 백엔드 수정 필요 |
| 자동 저장(PATCH)에도 IP당 한도가 있음(1분 300번) | 한 사람이 1분에 최대 약 40번 저장해서, 같은 IP에서 8명 이상이 쉬지 않고 같이 쓰면 429가 날 수 있음(서버 한 대 기준) | [backend#70](https://github.com/mile-ro/backend/issues/70), [backend#81](https://github.com/mile-ro/backend/pull/81) |
| `GET /api/me`의 `draftLetterId`는 항상 `null` | 쓰던 초안은 `POST /api/letters`가 200으로 돌려줌 | |
| 쓰던 초안을 돌려줄 때 `POST /api/letters` 본문의 값은 무시 | 값은 PATCH로 고침 | |
| 숨기기 API 없음 | `hidden_at`은 있지만 지금은 채우는 API가 없음 | |

---

## 11. 바뀐 점 (12/5 이후)

12/5 이후 코드에 들어온 변경이다.

| 날짜 | 변경 | PR |
|---|---|---|
| 12/5 | 사진 업로드 주소 발급·삭제도 12/25 0시 뒤에는 `409 MAILBOX_CLOSED` | [backend#51](https://github.com/mile-ro/backend/issues/51) |
| 12/5 | 업로드 주소 응답 이름을 `key`로 확정(누끼도 같은 API라 `photoKey`가 아님) | [backend#51](https://github.com/mile-ro/backend/issues/51) |
| 12/6 | **사진 붙이기 전용 `PUT /api/letters/{letterId}/photo` 없앰** → PATCH의 `photoKey`·`photoLayout`으로 붙임. `photoKey`는 이 편지 폴더 것만 받고 S3에 있는지 확인(`INVALID_PHOTO_KEY`, `PHOTO_NOT_UPLOADED`, `PHOTO_MISMATCH`) | [backend#56](https://github.com/mile-ro/backend/issues/56), [#60](https://github.com/mile-ro/backend/issues/60) |
| 12/6 | 사진 읽기 주소 5분 | [backend#56](https://github.com/mile-ro/backend/issues/56) |
| 12/6 | 봉인·열기·편지 하나 보기의 시각을 KST 오프셋(`+09:00`)으로 | [backend#53](https://github.com/mile-ro/backend/issues/53), [#54](https://github.com/mile-ro/backend/issues/54), [#55](https://github.com/mile-ro/backend/issues/55) |
| 12/7 | Swagger 추가, 주소를 `/api` 아래로 | [backend#59](https://github.com/mile-ro/backend/issues/59) |
| 12/8 | 닉네임 다시 뽑기·임시 저장도 12/25 0시 뒤에는 `409 MAILBOX_CLOSED` | [backend#64](https://github.com/mile-ro/backend/issues/64) |
| 12/8 | 편지 하나 보기·열기 응답에 `Cache-Control: no-store` | [backend#65](https://github.com/mile-ro/backend/issues/65) |
| 12/8 | 쓰기 요청 IP당 1분 120번 제한(`429 TOO_MANY_REQUESTS`), 편지 열기는 제외 | [backend#69](https://github.com/mile-ro/backend/issues/69) |
| 12/12 | (프론트) 오브제 고르기를 3D 마일로 옷 고르기로 바꿈(`MILO_*`), 누끼 스티커 만들기를 잠시 뺌 | [frontend#103](https://github.com/mile-ro/frontend/pull/103) |
| 12/12 | (프론트) 화면 이름 「마일맵」 → 「마일섬」. API 이름은 그대로 | [frontend#105](https://github.com/mile-ro/frontend/pull/105) |
| 12/13 | 임시 저장 PATCH에 `senderNickname`(직접 적은 닉네임) 추가, 닉네임 1~10자(전에는 20자), `INVALID_NICKNAME` 추가 | [backend#74](https://github.com/mile-ro/backend/pull/74) |
| 12/14 | 마일섬 보기 핀에 `arrivedAt`(도착 시각), `openedAt`(주인이 처음 연 시각, 주인에게만) 추가 | [backend#79](https://github.com/mile-ro/backend/pull/79) |
| 12/15 | 마일섬 보기 응답에 `unlockScore`(랜드마크 해금 점수) 추가 | [backend#80](https://github.com/mile-ro/backend/pull/80) |
| 12/15 | (프론트) 「내 사진으로 만들기」를 마일로 얼굴 만들기로 바꿈(서버에 저장하지 않음), 누끼 스티커는 빼기로 함 | [frontend#111](https://github.com/mile-ro/frontend/pull/111) |
| 12/16 | (프론트) 내 마일섬과 친구 마일섬 지도를 3D로 바꿈 | [frontend#116](https://github.com/mile-ro/frontend/pull/116) |
| 12/17 | 자동 저장 PATCH의 쓰기 한도를 따로 셈(IP당 1분 300번) | [backend#81](https://github.com/mile-ro/backend/pull/81) |
| 12/17 | (프론트) 주인이 놓던 랜드마크를 저절로 생기는 마일스톤 장식 5종으로 바꿈. `unlockScore`와 배치 저장 API([backend#75](https://github.com/mile-ro/backend/pull/75), 닫힘)는 쓰지 않음 | [frontend#127](https://github.com/mile-ro/frontend/pull/127) |

이 문서에 없는 API
- 1:1 거리 편지(편지 상태 보기, 도착 시간 계산, 받을 지역 정하기, 캘린더 파일, 링크 재발급, 편지 목록, 링크로 편지 열기)와 이메일 인증(인증 메일 보내기, 인증 링크 확인)은 아직 만들지 않음. 개발할 때 이 문서에 추가함.
