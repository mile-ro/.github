# 데이터 모델 (크리스마스 마일섬 MVP)

> 기준: [backend](https://github.com/mile-ro/backend) `dev` 브랜치(2026-12-17, `0781797`)의 Flyway 마이그레이션 `V1`~`V7`와 JPA 엔티티. 엔티티가 표와 어긋나면 앱이 뜨지 않게 해뒀음(`ddl-auto=validate`).
> DB는 PostgreSQL이며, 이 문서가 코드와 다르면 코드가 맞고, 이 문서를 고친다.
> API에서 이 값들이 어떻게 오가는지는 [API 명세](api-spec.md)에 있다.

## 목차

1. [한눈에](#1-한눈에)
2. [테이블](#2-테이블)
3. [JSONB 칸의 모양](#3-jsonb-칸의-모양)
4. [저장하지 않고 계산하는 값](#4-저장하지-않고-계산하는-값)
5. [보안: 무엇을 어떻게 지키나](#5-보안-무엇을-어떻게-지키나)
6. [DB 밖의 데이터](#6-db-밖의-데이터)
7. [MVP에서 안 쓰는 테이블과 칸](#7-mvp에서-안-쓰는-테이블과-칸)
8. [마이그레이션 이력](#8-마이그레이션-이력)

---

## 1. 한눈에

| 테이블 | 한 줄 = | MVP에서 |
|---|---|---|
| `users` | 사용자 1명(가입 없이 만든 익명 사용자 포함) | 씀 |
| `sessions` | 브라우저 하나의 로그인 상태(세션 쿠키) | 씀 |
| `maps` | 마일섬 1개 | 씀 |
| `letters` | 편지 1통(초안 포함) | 씀 |
| `deliveries` | 봉인된 편지 1통의 배송(누가, 어디로, 언제 받는지) | 씀 |
| `archives` | 보관함에 담은 편지 | 안 씀(1:1용) |
| `email_verifications` | 이메일 인증 메일 1통 | 안 씀(이메일용) |

관계

| 관계 | 내용 |
|---|---|
| `users` 1 : N `sessions` | 한 사람이 브라우저마다 세션을 가짐 |
| `users` 1 : 0..1 `maps`(PERSONAL) | 개인 마일섬은 한 사람에 하나(`maps_one_personal_per_owner`) |
| `users` 1 : N `letters` | 보낸 사람(`sender_id`) |
| `maps` 1 : N `letters` | 마일섬에 남긴 편지(`map_id`). 크리스마스 편지만 값이 있음 |
| `letters` 1 : 0..1 `deliveries` | 봉인하면 배송이 하나 생김(`letter_id` UNIQUE) |
| `users` 1 : N `deliveries` | 받는 사람(`recipient_user_id`) = 마일섬 주인 |

```mermaid
erDiagram
    users ||--o{ sessions : "세션(브라우저마다)"
    users ||--o| maps : "주인(PERSONAL은 1명당 1개)"
    users ||--o{ letters : "보낸 사람 sender_id"
    users ||--o{ deliveries : "받는 사람 recipient_user_id"
    users ||--o{ archives : "보관(MVP 안 씀)"
    users ||--o{ email_verifications : "인증(MVP 안 씀)"
    maps |o--o{ letters : "마일섬 편지 map_id"
    letters ||--o| deliveries : "봉인하면 1개"
    letters ||--o{ archives : "(MVP 안 씀)"
    letters ||--o{ email_verifications : "(MVP 안 씀)"

    users {
        BIGINT user_id PK
        VARCHAR email UK "MVP에서는 비어 있음"
        BIGINT kakao_id UK "MVP에서는 비어 있음"
        TIMESTAMPTZ verified_at
        TIMESTAMPTZ created_at
    }
    sessions {
        BIGINT session_id PK
        BIGINT user_id FK
        VARCHAR token_hash UK "SHA-256 해시"
        TIMESTAMPTZ expires_at
        TIMESTAMPTZ revoked_at
        TIMESTAMPTZ created_at
    }
    maps {
        BIGINT map_id PK
        UUID public_id UK "API의 milemapId"
        BIGINT owner_user_id FK
        VARCHAR kind "PERSONAL | PLACE"
        VARCHAR name "주인 이름"
        CHAR home_sigungu_code "주인 지역(도착지)"
        VARCHAR manage_token_hash UK
        TIMESTAMPTZ opens_at "12/25 00:00 KST"
        TIMESTAMPTZ created_at
    }
    letters {
        BIGINT letter_id PK
        BIGINT sender_id FK
        VARCHAR sender_nickname
        VARCHAR hanmadi "1:1 편지용"
        JSONB letter_data "본문·사진(암호화)"
        CHAR departure_sigungu_code
        VARCHAR share_token_hash UK "1:1 편지용"
        VARCHAR status "DRAFT | SEALED"
        TIMESTAMPTZ sealed_at
        TIMESTAMPTZ first_opened_at
        VARCHAR type "DISTANCE | MAILBOX"
        BIGINT map_id FK
        JSONB envelope "봉투(평문)"
        TIMESTAMPTZ hidden_at
        TIMESTAMPTZ created_at
        TIMESTAMPTZ updated_at
    }
    deliveries {
        BIGINT delivery_id PK
        BIGINT letter_id FK "UNIQUE"
        BIGINT recipient_user_id FK
        CHAR arrival_sigungu_code
        TIMESTAMPTZ arrived_at
        TIMESTAMPTZ created_at
    }
    archives {
        BIGINT archive_id PK
        BIGINT user_id FK
        BIGINT letter_id FK
        TIMESTAMPTZ archived_at
    }
    email_verifications {
        BIGINT verification_id PK
        BIGINT user_id FK
        VARCHAR email
        VARCHAR token_hash UK
        VARCHAR purpose "DRAFT | SEAL | ARCHIVE"
        BIGINT letter_id FK
        TIMESTAMPTZ expires_at
        TIMESTAMPTZ used_at
        TIMESTAMPTZ created_at
    }
```

`archives`, `email_verifications`는 MVP에서 쓰지 않는다. `letters.map_id`는 마일섬 편지(`type = 'MAILBOX'`)에만 값이 있다.

---

## 2. 테이블

표의 「필수」는 `NOT NULL`이다. 모든 시각은 `TIMESTAMPTZ`(UTC로 저장, API에서 KST로 내보냄)이다.

### `users` 사용자

| 칸 | 타입 | 필수 | 내용 |
|---|---|---|---|
| `user_id` | BIGINT | O | PK, 자동 증가 |
| `email` | VARCHAR(255) | | UNIQUE. MVP에서는 항상 비어 있음 |
| `kakao_id` | BIGINT | | UNIQUE. MVP에서는 항상 비어 있음 |
| `verified_at` | TIMESTAMPTZ | | 이메일 인증 시각. `GET /api/me`의 `emailVerified` |
| `created_at` | TIMESTAMPTZ | O | 만든 시각 |

- `POST /api/sessions`가 `email`, `kakao_id` 없이 익명 사용자를 만든다.

### `sessions` 세션

| 칸 | 타입 | 필수 | 내용 |
|---|---|---|---|
| `session_id` | BIGINT | O | PK |
| `user_id` | BIGINT | O | FK → `users` |
| `token_hash` | VARCHAR(255) | O | UNIQUE. 쿠키 토큰 원문의 SHA-256(소문자 hex 64자). 원문은 저장하지 않음 |
| `expires_at` | TIMESTAMPTZ | O | 만든 시각 + 90일 |
| `revoked_at` | TIMESTAMPTZ | | 강제로 끊은 시각(관리 링크를 새로 받을 때 다른 세션을 끊음) |
| `created_at` | TIMESTAMPTZ | O | |

- 유효한 세션 = `revoked_at`이 비었고 지금이 `expires_at` 전.
- 인덱스: `sessions_user_id_idx (user_id)`.
- 관리 링크로 되찾으면 원래 주인(`user_id`)에게 세션 줄이 하나 더 생긴다(새 사용자를 만들지 않음).

### `maps` 마일섬

| 칸 | 타입 | 필수 | 내용 |
|---|---|---|---|
| `map_id` | BIGINT | O | PK. 내부용이라 밖으로 내보내지 않음 |
| `public_id` | UUID | O | UNIQUE, 기본값 `gen_random_uuid()`. API의 `milemapId`, 공유 링크 `/c/{public_id}` |
| `owner_user_id` | BIGINT | O | FK → `users`. 주인 |
| `kind` | VARCHAR(10) | O | `PERSONAL` 또는 `PLACE`. MVP는 `PERSONAL`만 만듦(`PLACE`는 장소 우체통용 자리) |
| `name` | VARCHAR(20) | O | 주인 이름(1~20자). 화면에는 「○○의 마일섬」으로 보임 |
| `home_sigungu_code` | CHAR(5) | O | 주인 지역(편지의 도착지) |
| `manage_token_hash` | VARCHAR(64) | O | UNIQUE. 관리 링크 토큰 원문의 SHA-256. 새로 받으면 덮어씀 |
| `opens_at` | TIMESTAMPTZ | O | 열리는 시각. 만든 해의 12/25 00:00 KST |
| `created_at` | TIMESTAMPTZ | O | |

- 제약: `CHECK (kind IN ('PERSONAL', 'PLACE'))`.
- 인덱스: `maps_one_personal_per_owner` UNIQUE `(owner_user_id) WHERE kind = 'PERSONAL'` → 한 사람에 개인 마일섬 하나. 동시에 두 번 만들어도 DB가 하나만 받음(`409 MAILBOX_ALREADY_EXISTS`).
- 상태(`COLLECTING` 등)와 편지 수는 저장하지 않고 계산한다([4절](#4-저장하지-않고-계산하는-값)).

### `letters` 편지

| 칸 | 타입 | 필수 | 내용 |
|---|---|---|---|
| `letter_id` | BIGINT | O | PK. API의 `letterId` |
| `sender_id` | BIGINT | O | FK → `users`. 쓴 사람 |
| `sender_nickname` | VARCHAR(20) | O | 닉네임. 처음에는 서버가 풀(25개)에서 뽑고, 쓰는 사람이 다시 뽑거나 직접 적어 바꿀 수 있다. 앱은 1~10자만 받는다(칸 길이 20은 그대로) |
| `hanmadi` | VARCHAR(100) | | 한마디(1:1 편지에서 쓰는 짧은 문구). 1:1 편지용이라 크리스마스 편지는 항상 비어 있음 |
| `letter_data` | JSONB | | 본문·사진. **KMS 봉투 암호화**한 값([3절](#letter_data-본문사진-암호화)) |
| `departure_sigungu_code` | CHAR(5) | | 출발 지역. 봉인할 때 필수 |
| `share_token_hash` | VARCHAR(255) | | UNIQUE. 1:1 편지 공유 링크용. 크리스마스 편지는 항상 비어 있음 |
| `status` | VARCHAR(20) | O | `DRAFT`(쓰는 중) 또는 `SEALED`(봉인) |
| `sealed_at` | TIMESTAMPTZ | | 봉인 시각. API의 `departedAt` |
| `first_opened_at` | TIMESTAMPTZ | | 받는 사람이 처음 연 시각. 다시 열어도 바뀌지 않음. 마일섬 보기 핀의 `openedAt`(주인에게만) |
| `type` | VARCHAR(20) | O | `DISTANCE`(1:1) 또는 `MAILBOX`(크리스마스). 기본값 `DISTANCE`. MVP는 `MAILBOX`만 만듦 |
| `map_id` | BIGINT | | FK → `maps`. 크리스마스 편지만 값이 있음 |
| `envelope` | JSONB | | 봉투(오브제·스티커·누끼 키). **평문**([3절](#envelope-봉투-평문)) |
| `hidden_at` | TIMESTAMPTZ | | 주인이 숨긴 시각. 값이 있으면 지도·편지 수에서 빠짐. 지금은 채우는 API가 없음 |
| `created_at` | TIMESTAMPTZ | O | |
| `updated_at` | TIMESTAMPTZ | O | 임시 저장·닉네임 변경·봉인 때 바뀜 |

제약

| 이름 | 내용 | 뜻 |
|---|---|---|
| (V1) | `CHECK (status IN ('DRAFT', 'SEALED'))` | |
| (V2) | `CHECK (type IN ('DISTANCE', 'MAILBOX'))` | |
| `letters_map_chk` | `CHECK ((type = 'MAILBOX') = (map_id IS NOT NULL))` | 크리스마스 편지면 마일섬이 꼭 있고, 1:1 편지면 없음 |
| `letters_sealed_chk` | `CHECK ((status = 'SEALED') = (sealed_at IS NOT NULL))` | 봉인 상태와 봉인 시각이 늘 같이 있음 |
| `letters_mailbox_data_chk` | `CHECK (type <> 'MAILBOX' OR letter_data IS NULL OR (letter_data ? 'v' AND letter_data ? 'ct'))` | 크리스마스 편지의 `letter_data`는 비었거나 암호화된 모양이어야 함. 평문이 실수로 들어가면 DB가 거절 |

인덱스

| 이름 | 내용 | 뜻 |
|---|---|---|
| `letters_sender_id_idx` | `(sender_id)` | 내가 쓴 편지 찾기 |
| `letters_map_id_idx` | `(map_id) WHERE map_id IS NOT NULL` | 마일섬 보기에서 그 마일섬의 편지 찾기 |
| `letters_one_draft_per_map_uq` | UNIQUE `(sender_id, map_id) WHERE status = 'DRAFT' AND map_id IS NOT NULL` | 한 사람이 한 마일섬에 쓰는 초안은 하나. 봉인한 편지는 빠져서 봉인 뒤 또 쓸 수 있음 |

- 닉네임은 같은 마일섬 안에서 안 겹치게 뽑지만, 풀(25개)을 다 쓰면 겹칠 수 있어서 고유 제약은 없다(V5에서 지움).
- 상태 흐름: 초안 만들기 → `DRAFT` → 봉인 → `SEALED`(+ `deliveries` 한 줄). 봉인 뒤에는 고칠 수 없다.

### `deliveries` 배송

| 칸 | 타입 | 필수 | 내용 |
|---|---|---|---|
| `delivery_id` | BIGINT | O | PK |
| `letter_id` | BIGINT | O | FK → `letters`, UNIQUE(편지 하나에 배송 하나) |
| `recipient_user_id` | BIGINT | O | FK → `users`. 받는 사람 = 마일섬 주인 |
| `arrival_sigungu_code` | CHAR(5) | | 도착 지역 = 봉인할 때의 `maps.home_sigungu_code` |
| `arrived_at` | TIMESTAMPTZ | O | 도착 시각 = `maps.opens_at`(12/25 00:00 KST). 마일섬 보기 핀의 `arrivedAt`은 이 시각이 지난 뒤에만 나감 |
| `created_at` | TIMESTAMPTZ | O | 봉인 시각 |

- 봉인할 때 `letters`를 `SEALED`로 바꾸는 것과 같은 트랜잭션에서 만든다.
- 「받은 편지 열기」의 권한(받는 사람인지)과 시간(도착했는지)은 이 표로만 판단한다.
- 인덱스: `deliveries_recipient_user_id_idx (recipient_user_id)`.
- 1:1 편지에서는 거리로 도착 시각을 계산하는 자리다(30분~2.3일). 크리스마스 편지는 거리와 상관없이 12/25 0시에 도착한다.

### `archives` 보관함 (MVP에서 안 씀)

| 칸 | 타입 | 필수 | 내용 |
|---|---|---|---|
| `archive_id` | BIGINT | O | PK |
| `user_id` | BIGINT | O | FK → `users` |
| `letter_id` | BIGINT | O | FK → `letters`. 봉인된 편지만 |
| `archived_at` | TIMESTAMPTZ | O | |

- 제약: UNIQUE `(user_id, letter_id)`.

### `email_verifications` 이메일 인증 (MVP에서 안 씀)

| 칸 | 타입 | 필수 | 내용 |
|---|---|---|---|
| `verification_id` | BIGINT | O | PK |
| `user_id` | BIGINT | O | FK → `users` |
| `email` | VARCHAR(255) | O | |
| `token_hash` | VARCHAR(255) | O | UNIQUE. 메일 링크 토큰의 SHA-256 |
| `purpose` | VARCHAR(20) | O | `DRAFT`, `SEAL`, `ARCHIVE` |
| `letter_id` | BIGINT | O | FK → `letters` |
| `expires_at` | TIMESTAMPTZ | O | |
| `used_at` | TIMESTAMPTZ | | 사용한 시각(한 번만) |
| `created_at` | TIMESTAMPTZ | O | |

---

## 3. JSONB 칸의 모양

### `envelope` 봉투 (평문)

도착 전에도 지도 핀으로 보여야 해서 암호화하지 않는다. 개인정보를 담지 않는다.

```json
{
  "design": "TREE",
  "decoration": { "stickers": [ { "key": "star", "x": 0.4, "y": 0.2, "scale": 1, "rotation": 0 } ] },
  "envelopeImageKey": "letters/12/envelope/7a8b9c0d-1e2f-4a3b-8c4d-5e6f7a8b9c0d.png"
}
```

| 칸 | 내용 |
|---|---|
| `design` | 오브제 코드. 프론트 값: 마일로 옷 `MILO_ELF`, `MILO_SANTA`, `MILO_SNOWMAN`, `MILO_REINDEER`, `MILO_BUNGEO`(12/12부터). 예전 값 `MILO`, `ENVELOPE`, `BUNGEOPPANG`, `TREE`, `GIFT`, 누끼 스티커 `PHOTO`는 이미 저장된 편지에만 있다. 「내 사진으로 만들기」의 마일로 얼굴은 서버로 보내지 않아서 어디에도 저장되지 않는다 |
| `decoration` | 스티커 꾸미기. `stickers[]`만, 50개 이하, 전체 16KB 이하. `scale`(기본 1), `rotation`(기본 0)은 생략 가능. 지금 프론트는 쓰지 않음 |
| `envelopeImageKey` | 누끼 스티커 이미지의 S3 키. 테두리·크기·회전은 이미지에 구워져 있음 |

- 셋 다 없으면 `envelope` 자체가 비어 있다. PATCH로 보낸 칸만 덮어쓴다.

### `letter_data` 본문·사진 (암호화)

암호화하기 전 값
```json
{
  "content": "혜지야 메리 크리스마스!",
  "photoKey": "letters/12/photo/0b6f3c1a-2d4e-4f5a-8b9c-0d1e2f3a4b5c.jpg",
  "photoLayout": { "x": 0.1, "y": 0.2, "scale": 1.2 }
}
```

DB에 들어가는 값
```json
{ "v": 1, "kid": "<실제로 쓴 KMS 키 ARN>", "edk": "<base64>", "iv": "<base64>", "ct": "<base64>" }
```

| 칸 | 내용 |
|---|---|
| `v` | 형식 버전(1) |
| `kid` | 데이터 키를 만든 KMS 키 |
| `edk` | KMS가 암호화해 준 데이터 키 |
| `iv` | AES-GCM 논스(12바이트, 매번 새로) |
| `ct` | 위 평문 JSON을 AES-256-GCM으로 암호화한 값(인증 태그 포함) |

- 저장할 때마다 KMS에서 데이터 키를 새로 받아 암호화한다. 평문 데이터 키는 저장하지 않는다.
- 읽을 때는 `edk`를 KMS로 풀어서 쓴다. `v`가 없는 값은 암호화를 넣기 전의 평문(옛 1:1 편지)이라 그대로 읽는다.
- `photoKey`, `photoLayout`은 「사진 빼기」로 함께 지워진다.

---

## 4. 저장하지 않고 계산하는 값

| 값 | 계산 |
|---|---|
| 집계 대상 편지 | 그 마일섬의 `letters` 중 `status = 'SEALED'`이고 `hidden_at IS NULL` |
| `letterCount` | 집계 대상 편지 수 |
| 해금 점수 `unlockScore`(지금 프론트는 안 씀) | 집계 대상 편지의 서로 다른 시·군 수 + 서로 다른 보낸 사람(`sender_id`) 10명 이상이 보낸 시·군 수. 묶는 규칙은 [API 명세](api-spec.md#해금-점수-unlockscore) |
| 핀 순서 | 집계 대상 편지를 `sealed_at`, `letter_id` 오름차순 |
| 마일섬 상태 `status` | 위에서부터: `CLOSED`(지금 ≥ 다음 해 1/1 00:00 KST) → `COLLECTING`(지금 < `opens_at`) → `OPENED`(집계 대상 편지 1통 이상이고 모두 `first_opened_at` 있음) → `READY_TO_OPEN` |
| 편지를 쓸 수 있는지 | 지금 < `maps.opens_at` |
| 받은 편지를 열 수 있는지 | 지금 ≥ `deliveries.arrived_at`이고 내가 `recipient_user_id` |

---

## 5. 보안: 무엇을 어떻게 지키나

| 데이터 | 저장 방법 |
|---|---|
| 세션 쿠키 토큰, 관리 링크 토큰 | 원문은 사용자에게만 한 번 주고, DB에는 SHA-256 해시만. DB가 새어도 쿠키·링크를 만들 수 없음 |
| 편지 본문, 사진 키, 사진 위치 | `letter_data`에 KMS 봉투 암호화(AES-256-GCM). 키는 AWS KMS가 관리하고 서버는 EC2 IAM 역할로만 부름 |
| 사진 파일 | S3 비공개 버킷, 서버 측 암호화(SSE-KMS). 보여 줄 때만 5분짜리 읽기 주소 |
| 위치 | 시군구 코드 5자리만 저장. 좌표·주소는 서버로 오지 않음 |
| 봉투, 닉네임, 출발 지역, 상태 | 지도에 보여야 해서 평문 |

---

## 6. DB 밖의 데이터

| 데이터 | 위치 | 내용 |
|---|---|---|
| 시군구 목록 | backend `src/main/resources/sigungu.csv` | 시군구 코드(행정안전부 5자리), 이름, 중심 좌표. 256개, 2026-10-01 행정구역 기준. 코드 검증과 1:1 거리 계산에 씀. 출처는 같은 폴더의 `SIGUNGU_DATA_SOURCE.md` |
| 사진 파일 | S3 `letters/{letterId}/photo/{UUID}.{jpg\|png\|webp}` | 본문 사진. 최대 5MB |
| 누끼 스티커 | S3 `letters/{letterId}/envelope/{UUID}.{jpg\|png\|webp}` | 봉투 이미지. 최대 5MB |
| 닉네임 풀 | backend 코드(`NicknamePool`) | 25개 |

---

## 7. MVP에서 안 쓰는 테이블과 칸

1:1 거리 편지와 이메일 인증을 위해 만들어 둔 자리다. 지금 API로는 채워지지 않는다. 개발할 때 이 문서에 더한다.

| 대상 | 쓰일 곳 |
|---|---|
| `archives` 테이블 | 보관함 |
| `email_verifications` 테이블, `users.email`, `users.verified_at` | 이메일 인증 |
| `users.kakao_id` | 카카오 로그인 |
| `letters.hanmadi`, `letters.share_token_hash`, `letters.type = 'DISTANCE'` | 1:1 거리 편지 |
| `maps.kind = 'PLACE'` | 장소 우체통 |
| `letters.hidden_at` | 주인이 편지 숨기기(API 없음) |

---

## 8. 마이그레이션 이력

마이그레이션은 **추가만** 한다. 배포할 때 옛 버전과 새 버전이 잠깐 같은 DB를 같이 쓰기 때문이다(롤링 배포: 서버를 한 대씩 새 버전으로 바꾸는 방식).

| 버전 | 날짜 | 내용 |
|---|---|---|
| V1 `init` | 12/2 | `users`, `letters`, `deliveries`, `archives`, `sessions`, `email_verifications` |
| V2 `milemap` | 12/4 | `maps` 추가. `letters`에 `type`, `map_id`, `envelope`, `hidden_at` 추가, `hanmadi` 필수 해제. `letters_map_chk`, `letters_sealed_chk`, 닉네임 고유 인덱스 `letters_map_nickname_uq` |
| V3 `indexes` | 12/4 | FK 조회용 인덱스 `letters_sender_id_idx`, `deliveries_recipient_user_id_idx`, `sessions_user_id_idx` |
| V4 `letter_data_shape` | 12/4 | `letters_mailbox_data_chk`(크리스마스 편지 본문은 암호화된 모양만) |
| V5 `drop_map_nickname_unique` | 12/4 | `letters_map_nickname_uq` 삭제(닉네임 풀을 다 쓰면 겹칠 수 있어서) |
| V6 `one_draft_per_map` | 12/4 | `letters_one_draft_per_map_uq`(한 마일섬에 한 사람 초안 하나) |
| V7 `letters_map_id_index` | 12/17 | `letters_map_id_idx`(마일섬 보기에서 편지를 빨리 찾기) |

backend `docs/milemap-spec.md`의 데이터 모델 부분은 V2까지만 담고 있어서, V3~V7(특히 V5에서 지운 닉네임 고유 인덱스)이 빠져 있다. 최신은 이 문서다.
