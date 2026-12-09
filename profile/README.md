<div align="center">

<img src="https://raw.githubusercontent.com/mile-ro/.github/main/profile/banner.svg" alt="마일로 milero" width="100%">

<br><br>

**링크를 스토리에 올리면, 친구들이 가입 없이 편지를 남기고<br>12월 25일 0시(KST)에 모든 편지가 한꺼번에 열립니다.**

<br>

[![서비스](https://img.shields.io/badge/service-milero.kr-d63c3c?style=for-the-badge)](https://milero.kr)
[![frontend](https://img.shields.io/badge/frontend-Next.js-000000?style=for-the-badge&logo=nextdotjs)](https://github.com/mile-ro/frontend)
[![backend](https://img.shields.io/badge/backend-Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)](https://github.com/mile-ro/backend)
[![infra](https://img.shields.io/badge/infra-Docker_·_Caddy-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://github.com/mile-ro/infra)

<sub>English: milero lets friends leave letters through a shared link, and every letter opens at once at 00:00 KST on Christmas. No sign-up needed.</sub>

</div>

---

<img src="https://raw.githubusercontent.com/mile-ro/.github/main/profile/preview.jpg" alt="마일로 앱 화면: 링크로 초대, 편지 쓰기, 오픈 카운트다운, 편지 열어보기" width="100%">

## 이렇게 써요

| 1. 만들어요 | 2. 초대해요 | 3. 모여요 | 4. 열어요 |
| :---: | :---: | :---: | :---: |
| 닉네임과 동네만 정하면<br>내 마일맵 완성 | 공유 링크를<br>스토리에 올리기 | 친구가 가입 없이<br>편지를 남겨요 | 12/25 0시<br>모든 편지 도착 |

## ✉️ 핵심 기능

| 기능 | 설명 |
| --- | --- |
| 마일맵 만들기 | 닉네임과 동네만 정하면 내 마일맵이 만들어집니다. 이메일이 필요 없습니다. |
| 가입 없는 초대 | 공유 링크(`milero.kr/c/…`)를 스토리에 올리면 친구는 로그인 없이 편지를 남깁니다. |
| 편지 쓰기 | 닉네임이 자동으로 정해집니다. 본문 1,000자, 사진 1장(5MB 이하), 오브제 선택, 내 사진으로 스티커 만들기를 지원합니다. |
| 지도 위의 핀 | 편지는 출발 지역에서 날아와 내 지도에 핀으로 쌓입니다. 도착 전에는 내용이 보이지 않습니다. |
| 12/25 0시 일괄 개봉 | 봉인한 편지는 모두 12/25 0시(KST)에 도착합니다. 주인은 한 통씩 열어 보고 스토리로 공유합니다. |
| 관리 링크로 복구 | 쿠키를 잃어도 관리 링크로 내 마일맵을 되찾습니다. 서버에는 링크의 해시만 남습니다. |

시즌은 12/1부터 12/24까지 마일맵을 만들 수 있고, 12/25 0시부터는 새 편지를 쓸 수 없습니다.
화면별 요구사항은 [backend/docs](https://github.com/mile-ro/backend/blob/dev/docs/milemap-requirements.md)에 있습니다.

## 🏗 아키텍처

```mermaid
flowchart LR
    U([브라우저]) -->|HTTPS| C[Caddy]
    C -->|/api/*| B[backend<br/>Spring Boot]
    C -->|그 외| F[frontend<br/>Next.js]
    B --> P[(PostgreSQL)]
    B -->|presigned URL 발급| S3[(S3 사진)]
    B -->|편지 암호화| K[KMS]
    U -.->|사진 직접 업로드| S3
    A[Alloy] -->|지표| G[Grafana Cloud]
    B -.->|/actuator/prometheus| A
    C -.->|지표| A
```

- 한 대의 서버에서 Docker Compose로 Caddy, frontend, backend, PostgreSQL을 함께 운영합니다.
- Caddy가 HTTPS를 맡고 `/api/*`는 backend로, 나머지는 frontend로 보냅니다.
- 편지 본문은 편지마다 새 KMS 데이터 키로 AES-256-GCM 암호화해 저장합니다.
- `dev` 브랜치에 머지하면 GitHub Actions가 이미지를 빌드하고, 서버에서 한 개씩 교체하는 롤링 배포가 진행됩니다.

요청 흐름, 배포, 보안, 관측까지 자세한 내용은 [아키텍처 문서](https://github.com/mile-ro/.github/blob/main/docs/architecture.md)를 참고하세요.

## 📦 레포지토리

| 레포 | 역할 | 기술 |
| --- | --- | --- |
| [frontend](https://github.com/mile-ro/frontend) | 웹 화면 | Next.js, React, TypeScript |
| [backend](https://github.com/mile-ro/backend) | API 서버 | Spring Boot, Java 25, PostgreSQL |
| [infra](https://github.com/mile-ro/infra) | 서버 구성, 배포, 모니터링 | Docker Compose, Caddy, Grafana Alloy |
| [common](https://github.com/mile-ro/common) | 협업 규칙 (브랜치·커밋·PR) | |

각 레포의 설치와 실행 방법은 해당 레포 README에 있습니다.

## 🤝 함께하기

작업은 이슈에서 시작합니다. 브랜치, 커밋, PR 규칙은 [CONTRIBUTING](https://github.com/mile-ro/common/blob/main/CONTRIBUTING.md)을 따릅니다.
