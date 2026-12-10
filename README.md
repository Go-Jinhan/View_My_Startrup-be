<div align="center">

# 🚀 View My Startup — Backend

**스타트업 정보를 조회·검색·정렬하고, 모의 투자 및 기업 비교 기능으로 확장할 수 있는 REST API 서버**

![Node.js](https://img.shields.io/badge/Node.js-ESM-339933?logo=node.js&logoColor=white&labelColor=339933)
![Express](https://img.shields.io/badge/Express-4.21-000000?logo=express&logoColor=white&labelColor=000000)
![Prisma](https://img.shields.io/badge/Prisma-5.22-2D3748?logo=prisma&logoColor=white&labelColor=2D3748)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white&labelColor=4169E1)
![Render](https://img.shields.io/badge/Deploy-Render-46E3B7?logo=render&logoColor=black&labelColor=46E3B7)
![Status](https://img.shields.io/badge/status-in%20progress-yellow?labelColor=D97706)

</div>

---

## 📌 프로젝트 개요

**View My Startup**은 스타트업의 투자 금액·매출·고용 인원 등 핵심 지표를 한눈에 보고, 사용자가 가상의 금액을 투자(모의 투자)하거나 기업을 서로 비교해 볼 수 있는 서비스입니다. 이 저장소는 그 서비스의 **백엔드 API 서버**입니다.

Prisma ORM으로 PostgreSQL 스키마를 모델링했고, 목록 조회(정렬·페이지네이션)·키워드 검색·상세 조회 API를 구현했습니다. 투자(모의 투자) 및 비교 API는 라우트 자리만 잡아 둔 **개발 예정 단계**입니다.

### ✨ 주요 기능

| 구분 | 기능 | 상태 |
| --- | --- | :---: |
| 기업 목록 | 오프셋 기반 페이지네이션 + 11가지 정렬 기준 | ✅ |
| 기업 검색 | 이름·설명 대상 대소문자 무시 부분 일치 검색, 전체 개수/페이지 정보 제공 | ✅ |
| 기업 상세 | ID 기반 단건 조회 (없으면 404) | ✅ |
| 공통 처리 | `BigInt` JSON 직렬화, 중앙 집중식 에러 핸들링, CORS | ✅ |
| 시드 데이터 | 카테고리·스타트업·모의 투자자 목업 데이터 시딩 | ✅ |
| 모의 투자 | 투자 생성 / 수정 / 삭제 | 🛠 예정 |
| 기업 비교 | 내 기업과 비교 대상 기업 비교·정렬 | 🛠 예정 |

---

## 🏗 아키텍처

```mermaid
flowchart LR
    Client["🖥 Frontend<br/>(React)"] -- "HTTP / JSON" --> App

    subgraph Server["Express Server (app.js)"]
        direction TB
        App["Router<br/>/api/startups"] --> AH["asyncHandler<br/>에러 → 400 / 404 / 500"]
        AH --> OB["orderByFunction<br/>정렬 키 → Prisma orderBy"]
        AH --> PG["paginationHandler<br/>총 개수 · 페이지 계산"]
        AH --> RP["replacer<br/>BigInt → string"]
    end

    AH -- "Prisma Client" --> DB[("PostgreSQL<br/>Render")]
    Seed["prisma/seed.js<br/>+ mocks"] -. "npm run seed" .-> DB
```

### 요청 처리 흐름 (목록 조회)

```mermaid
sequenceDiagram
    participant C as Client
    participant R as Express Router
    participant O as orderByStartup
    participant P as Prisma
    participant H as paginationHandler

    C->>R: GET /api/startups?offset=0&limit=10&order=revenueDesc
    R->>O: order 문자열 변환
    O-->>R: { revenue: 'desc' }
    R->>P: startup.findMany(skip, take, orderBy, include Category)
    P-->>R: startups[]
    R->>H: startups, offset, limit
    H->>P: startup.count()
    H-->>R: { totalStartups, currentPage, totalPages, hasNextPage, startups }
    R-->>C: JSON (BigInt → string)
```

---

## 🗄 데이터베이스 ERD

```mermaid
erDiagram
    Category ||--o{ Startup : "분류"
    Startup  ||--o{ MockInvestor : "모의 투자 받음"

    Category {
        int     id PK
        string  category "VarChar(20)"
    }

    Startup {
        int     id PK
        string  name UK
        bigint  actualInvest "실제 누적 투자 금액"
        bigint  simInvest "모의 누적 투자 금액"
        bigint  revenue "매출액"
        int     employees "고용 인원"
        string  description
        int     count "선택 횟수"
        int     compareCount "비교 선택 횟수"
        string  image "nullable"
        int     categoryId FK
    }

    MockInvestor {
        int     id PK
        string  name "VarChar(10)"
        bigint  investAmount "투자 금액"
        string  comment
        string  password "VarChar(40)"
        int     startupId FK
    }
```

> 금액 필드는 큰 값을 안전하게 담기 위해 `BigInt`를 사용하며, API 응답에서는 문자열로 변환됩니다.

---

## 📡 API 엔드포인트

Base URL: `http://localhost:8001` (환경 변수 `PORT`로 변경 가능)

| Method | Endpoint | 설명 | 상태 |
| :---: | --- | --- | :---: |
| `GET` | `/api/startups` | 기업 목록 조회 (페이지네이션 + 정렬) | ✅ |
| `GET` | `/api/startups/search` | 이름·설명 키워드 검색 | ✅ |
| `GET` | `/api/startups/:startupsId` | 기업 상세 조회 | ✅ |
| `POST` | `/api/investments` | 모의 투자 생성 | 🛠 예정 |
| `PATCH` | `/api/investments/:investmentId` | 모의 투자 수정 | 🛠 예정 |
| `DELETE` | `/api/investments/:investmentId` | 모의 투자 삭제 | 🛠 예정 |

### 쿼리 파라미터

**`GET /api/startups`**

| 파라미터 | 기본값 | 설명 |
| --- | :---: | --- |
| `offset` | `0` | 건너뛸 항목 수 |
| `limit` | `10` | 한 번에 가져올 항목 수 |
| `order` | `id` | 정렬 기준 (아래 표 참고, 알 수 없는 값은 `id` 오름차순) |

| `order` 값 | 의미 |
| --- | --- |
| `id` | ID 오름차순 (기본) |
| `actualInvestDesc` / `actualInvestAsc` | 실제 누적 투자 금액 |
| `simInvestDesc` / `simInvestAsc` | 모의 누적 투자 금액 |
| `revenueDesc` / `revenueAsc` | 매출액 |
| `employeesDesc` / `employeesAsc` | 고용 인원 |
| `countDesc` / `countAsc` | 선택 횟수 |

**`GET /api/startups/search`**

| 파라미터 | 기본값 | 설명 |
| --- | :---: | --- |
| `keyword` | - | 검색어 (`name`, `description`에서 대소문자 무시 부분 일치) |
| `offset` | `0` | 건너뛸 항목 수 |
| `limit` | `10` | 한 번에 가져올 항목 수 |

### 응답 예시

<details>
<summary><b>GET /api/startups?limit=2&order=revenueDesc</b></summary>

```json
{
  "totalStartups": 30,
  "currentPage": 1,
  "totalPages": 15,
  "hasNextPage": true,
  "startups": [
    {
      "id": 1,
      "name": "예시 스타트업",
      "actualInvest": "1000000000",
      "simInvest": "500000000",
      "revenue": "2000000000",
      "employees": 25,
      "description": "...",
      "count": 12,
      "compareCount": 3,
      "image": null,
      "categoryId": 1,
      "Category": { "id": 1, "category": "..." }
    }
  ]
}
```

> 위 값은 응답 구조를 보여주기 위한 예시이며 실제 데이터와 다를 수 있습니다.

</details>

<details>
<summary><b>GET /api/startups/search?keyword=코드</b></summary>

```json
{
  "totalCount": 3,
  "totalPage": 1,
  "hasNextPage": false,
  "startups": [ { "id": 7, "name": "..." } ]
}
```

</details>

### 에러 응답

| 상태 코드 | 발생 조건 |
| :---: | --- |
| `400` | Prisma 검증 오류 (잘못된 파라미터 등) |
| `404` | 존재하지 않는 기업 ID (Prisma `P2025`) |
| `500` | 그 외 서버 오류 |

---

## 🛠 기술 스택

| 분류 | 사용 기술 |
| --- | --- |
| Runtime | Node.js (ES Modules) |
| Framework | Express 4 |
| ORM | Prisma 5 |
| Database | PostgreSQL (Render 배포) |
| Middleware | cors, dotenv |
| 기타 | nodemon (개발 서버), superstruct · is-email (검증용 의존성, 아직 라우트에 적용 전) |

---

## 📁 프로젝트 구조

```
.
├── app.js                    # Express 앱 및 라우트 정의
├── asyncHandlerFunction.js   # 비동기 핸들러 + 에러 → 상태 코드 매핑
├── orderByFunction.js        # order 쿼리 → Prisma orderBy 변환
├── paginationHandler.js      # 페이지네이션 메타데이터 계산
├── http/test.http            # REST Client용 요청 모음
└── prisma/
    ├── schema.prisma         # 데이터 모델
    ├── migrations/           # 마이그레이션 이력
    ├── mocks/                # 시드용 목업 데이터 (startups, investors)
    └── seed.js               # 시딩 스크립트
```

---

## ⚙️ 실행 방법

### 사전 준비

- Node.js 18 이상
- PostgreSQL 데이터베이스 (로컬 또는 Render 등 클라우드)

### 1. 설치

```bash
git clone <repository-url>
cd View_My_Startrup-be
npm install
```

### 2. 환경 변수 설정

프로젝트 루트에 `.env` 파일을 만듭니다. (`.gitignore`에 포함되어 커밋되지 않습니다.)

```env
DATABASE_URL="postgresql://USER:PASSWORD@HOST:5432/DB_NAME"
PORT=8001   # 선택, 기본값 8001
```

### 3. 데이터베이스 준비

```bash
npx prisma migrate deploy   # 마이그레이션 적용
npx prisma generate         # Prisma Client 생성
npm run seed                # 목업 데이터 시딩
```

> ⚠️ `npm run seed`는 시딩 전에 `MockInvestor`, `Startup`, `Category` 테이블의 기존 데이터를 **모두 삭제**합니다. 운영 DB에서는 실행하지 마세요.

### 4. 서버 실행

```bash
npm run dev     # nodemon (개발)
npm start       # node (운영)
```

서버가 시작되면 `Server Started :8001` 로그가 출력됩니다.

### 5. 동작 확인

```bash
curl "http://localhost:8001/api/startups?limit=3&order=revenueDesc"
curl "http://localhost:8001/api/startups/search?keyword=코드"
curl "http://localhost:8001/api/startups/1"
```

`http/test.http`는 VS Code [REST Client](https://marketplace.visualstudio.com/items?itemName=humao.rest-client) 확장으로 바로 실행할 수 있습니다.

### NPM Scripts

| 스크립트 | 명령 | 설명 |
| --- | --- | --- |
| `dev` | `nodemon app.js` | 파일 변경 시 자동 재시작 |
| `start` | `node app.js` | 서버 실행 |
| `seed` | `node ./prisma/seed.js` | 목업 데이터 시딩 |

---

## 💡 구현 시 고민한 점

- **라우트 순서**: `/api/startups/:startupsId`는 `/search` 같은 구체적 경로까지 가로챌 수 있어, 더 구체적인 라우트를 위에 배치했습니다.
- **BigInt 직렬화**: `JSON.stringify`가 `BigInt`를 처리하지 못해 `replacer`로 문자열 변환 후 응답합니다.
- **에러 처리 일원화**: `asyncHandler`가 Prisma 에러를 400/404/500으로 매핑해 라우트마다 `try/catch`를 반복하지 않습니다.
- **정렬 안전성**: 클라이언트가 보낸 `order` 문자열을 화이트리스트(`switch`)로만 변환해 임의의 컬럼 정렬을 막습니다.

## 🔭 향후 계획

- 모의 투자 생성·수정·삭제 API (비밀번호 해시 저장 포함)
- 기업 비교 API 및 선택/비교 횟수(`count`, `compareCount`) 집계
- `superstruct` 기반 요청 값 검증 적용
- 검색 API의 `keyword` 누락, `offset`/`limit` 비정상 값에 대한 입력 검증 강화

---

<div align="center">

**Jin Han Bae** · 2024.11

</div>
