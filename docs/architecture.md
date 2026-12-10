# 아키텍처

마일로(milero)의 전체 구조입니다. 각 레포의 실행 방법은 해당 레포 README를 참고하세요.

## 1. 한눈에 보기

```mermaid
flowchart LR
    U([브라우저]) -->|HTTPS| C[Caddy]
    subgraph EC2["서버 (Docker Compose)"]
        C -->|/api/*| B[backend<br/>Spring Boot :8080]
        C -->|그 외| F[frontend<br/>Next.js :3000]
        B --> P[(PostgreSQL 18<br/>외부 비공개)]
        AL[Alloy]
    end
    B -->|presigned URL 발급| S3[(S3 사진)]
    B -->|데이터 키 발급·복호화| K[KMS]
    U -.->|사진 직접 업로드·조회| S3
    AL -->|지표 전송| G[Grafana Cloud]
```

| 구성 요소 | 역할 |
| --- | --- |
| Caddy | HTTPS 종료, 경로 분기, 요청 본문 10MB 제한 |
| frontend | 화면 렌더링 (Next.js App Router). `/api/*` 호출은 같은 도메인으로 보냅니다. |
| backend | 세션, 마일맵, 편지, 사진 URL 발급 API |
| PostgreSQL | 모든 서비스 데이터. 서버 밖으로 포트를 열지 않습니다. |
| S3 | 편지 사진 저장. 서버는 파일을 거치지 않고 presigned URL만 발급합니다. |
| KMS | 편지 본문 암호화용 데이터 키 발급 |
| Alloy → Grafana Cloud | 서버·Caddy·DB·Spring 지표 수집과 알림 |

운영 서버는 서비스마다 2개씩, 개발 서버는 1개씩 띄웁니다.

## 2. 요청 흐름

### 편지 남기기 (방문자)

```mermaid
sequenceDiagram
    participant V as 방문자 브라우저
    participant C as Caddy
    participant B as backend
    participant S as S3
    participant D as PostgreSQL

    V->>C: POST /api/sessions (익명 세션)
    C->>B: 전달
    B-->>V: 세션 쿠키
    V->>C: POST /api/letters (초안 생성, 닉네임 배정)
    B->>D: 초안 저장
    V->>C: PATCH /api/letters/{id} (자동 저장)
    V->>B: POST /api/letters/{id}/photo/upload-url
    B-->>V: presigned 업로드 URL (60초)
    V->>S: 사진 업로드 (5MB 이하)
    V->>B: POST /api/letters/{id}/seal
    B->>D: 봉인 (도착 시각 = 12/25 0시 KST)
```

### 편지 열기 (주인, 12/25 이후)

주인이 마일맵을 열면 backend가 마일맵 상태(`COLLECTING`, `READY_TO_OPEN`, `OPENED`, `CLOSED`)를 계산해 내려줍니다. 편지를 열 때 본문을 복호화하고 사진은 300초짜리 읽기 URL로 보여 줍니다.

## 3. 세션과 인증

- 가입이 없습니다. 첫 행동(만들기, 편지 남기기)에서 익명 세션 쿠키가 만들어집니다.
- 마일맵을 만들면 **관리 링크**를 한 번만 보여 줍니다. 서버에는 해시만 저장하므로 다시 볼 수 없고, 쿠키를 잃으면 이 링크로 되찾습니다. 새로 받으면 옛 링크는 즉시 무효가 됩니다.
- 공유 링크는 마일맵 UUID 기반이라 추측하기 어렵고, 방문자는 편지 내용을 볼 수 없습니다.

## 4. 데이터와 보안

| 항목 | 방식 |
| --- | --- |
| 편지 본문 | 편지마다 KMS 데이터 키를 새로 받아 AES-256-GCM으로 암호화. 평문 키는 저장하지 않습니다. |
| 사진 | S3 presigned URL로만 업로드·조회. 업로드 URL 60초, 읽기 URL 300초 |
| 관리 링크 | 해시만 저장 |
| 쓰기 요청 | IP당 분당 120회 제한 (넘으면 429) |
| DB | 외부 비공개 포트, 스키마는 Flyway로 관리 |
| 운영 엔드포인트 | `/actuator/health`, `/actuator/prometheus`만 열고, Caddy가 `/api/*`만 backend로 보내 밖에서는 닿지 않습니다. Swagger는 운영에서 끕니다. |
| 컨테이너 | backend는 root가 아닌 사용자로 실행 |

## 5. 배포

```mermaid
flowchart LR
    M[dev 머지] --> GA[GitHub Actions]
    GA -->|이미지 빌드·push| R[(ECR)]
    GA -->|SSM Run Command| E[서버]
    E -->|deploy.sh| RO[롤링 교체]
```

- AWS 권한은 액세스 키 없이 OIDC로 임시 발급받습니다.
- 이미지 태그는 커밋 앞 7자리이며 같은 태그는 덮어쓰지 않습니다(ECR IMMUTABLE).
- `deploy.sh`는 한 개씩 Caddy에서 빼고, 새 태그로 교체하고, 헬스 체크 뒤 다시 넣습니다. 실패하면 그 자리만 이전 태그로 되돌리고 멈춥니다.
- 서버에서 배포는 한 번에 하나만 실행합니다(flock).
- 종료 신호를 받으면 backend는 처리 중인 요청을 최대 20초까지 끝내고 꺼집니다.
- 개발 서버는 1개라 교체하는 동안 잠깐 끊깁니다.

## 6. 관측

Alloy가 1분마다 지표를 모아 Grafana Cloud로 보냅니다.

- 서버: CPU, 메모리, 디스크
- Caddy: 요청 수, 상태 코드(5xx), 응답 시간
- PostgreSQL: 연결 수
- Spring: DB 커넥션 풀, API별 요청 수와 응답 시간, JVM 메모리

## 7. 레포 지도

| 레포 | 이 문서와 연결되는 부분 |
| --- | --- |
| [frontend](https://github.com/mile-ro/frontend) | 화면, 라우트 |
| [backend](https://github.com/mile-ro/backend) | API, 도메인, DB 마이그레이션, [API 명세](https://github.com/mile-ro/backend/blob/dev/docs/milemap-spec.md) |
| [infra](https://github.com/mile-ro/infra) | Compose, Caddy, 배포 스크립트, Alloy |
| [common](https://github.com/mile-ro/common) | 협업 규칙 |
