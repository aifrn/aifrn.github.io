# Snake Game 웹 서비스 기획서 (수정본)

Nov 18, 2026 · @임성국

## 1. 프로젝트 개요

PC와 모바일 브라우저에서 바로 즐기는 클래식 스네이크 게임입니다. Top 10 랭킹으로 경쟁 요소를 더합니다. 데이터 저장은 Vercel Marketplace의 Neon Postgres로 고정합니다(파일 저장 방식은 쓰지 않음).

| 항목 | 내용 |
| --- | --- |
| 서비스명 | Snake Game Web |
| 대상 기기 | PC(방향키), 모바일(화면 방향 버튼) |
| Frontend | Next.js (App Router) + React, HTML5 Canvas, Tailwind CSS |
| Backend / Hosting | Vercel (Next.js Route Handler로 API 구현) |
| Database | Neon Postgres (Vercel Marketplace 연동, `DATABASE_URL` 환경변수) |
| DB 드라이버 | `@neondatabase/serverless` (지원 종료된 `@vercel/postgres`는 사용하지 않음) |

Vercel 서버리스 환경은 파일 시스템에 영구 저장할 수 없습니다. 그래서 CSV/JSON 파일 저장 방식은 로컬에서만 동작하고 배포 후에는 기록이 사라집니다. 이 때문에 대안에서 제외했습니다.

## 2. 게임 플레이 정책

먹이는 항상 1개입니다. 먹을 때마다 10점이 오르고, 5개를 먹을 때마다 속도가 빨라집니다. 일시정지는 지원하지 않습니다.

| 항목 | 규칙 |
| --- | --- |
| 게임판 | 20 × 20칸. 화면 폭에 맞춰 칸 크기를 조절(PC 기준 칸당 20px, 400 × 400px) |
| 시작 상태 | 뱀 길이 3칸, 게임판 가운데에서 오른쪽으로 이동 |
| 시작 방식 | S2 진입 후 3·2·1 카운트다운, 이어서 자동 시작 |
| 먹이 | 한 번에 1개. 뱀이 없는 빈칸에 무작위로 생성, 먹으면 즉시 다음 먹이 생성 |
| 점수 | 먹이 1개당 +10점, 길이 +1칸 |
| 속도 | 초기 150ms마다 1칸 이동. 먹이 5개(50점)마다 10ms씩 빨라짐, 최소 60ms |
| 조작(PC) | 방향키 상하좌우. 게임 중에는 방향키로 페이지가 스크롤되지 않게 막음 |
| 조작(모바일) | 게임판 아래 십자형 방향 버튼 4개(▲▼◀▶, 버튼당 최소 56px). 화면 폭 768px 미만일 때 표시 |
| 반대 방향 입력 | 무시(오른쪽으로 가는 중에 왼쪽 입력 → 방향 유지) |
| 연속 입력 | 입력을 최대 2개까지 줄 세우고 1칸 이동할 때마다 1개씩 반영(빠른 ㄱ자 회전이 반대 방향 사망으로 이어지지 않게 함) |
| 게임 오버 | 벽 또는 자기 몸통에 부딪히면 종료 |
| 화면 표시 | 현재 점수(Score), High Score(현재 1위 점수, 기록이 없으면 0) |

내 점수가 1위 점수를 넘으면 High Score도 내 점수로 함께 바뀝니다. 이론상 최고 점수는 (400칸 − 시작 3칸) × 10 = 3,970점이며, 서버 검증의 상한으로 씁니다.

## 3. 랭킹 및 점수 기록 정책

등록된 기록은 모두 보관하고, 화면에는 상위 10개만 보여 줍니다. 이름 입력 폼은 Top 10에 들 때만 뜨며, 서버가 등록 직전에 다시 확인합니다.

- **순위 기준**: 점수 높은 순, 같은 점수면 먼저 등록한 기록(`created_at` 빠른 순)이 위입니다.
- **Top 10 진입 조건**: 점수가 10점 이상이고, 아래 둘 중 하나를 만족하면 진입입니다.
  - 등록된 기록이 10개 미만이면 무조건 진입
  - 내 점수가 현재 10위 점수보다 **높으면** 진입(같으면 선착순 규칙에 따라 탈락)
- **0점**: 먹이를 하나도 먹지 못한 기록은 등록 대상이 아닙니다.
- **이름 규칙**: 최대 5글자(한글 기준, 영문·숫자도 글자당 1자로 셌엄). 한글·영문·숫자만 허용하고 앞뒤 공백은 제거합니다.
- **빈 이름**: 입력을 비워 두면 "무명씨"로 등록합니다. 같은 이름의 중복 등록은 허용합니다.
- **서버 검증**: 등록 API가 아래 항목을 다시 검사합니다. 점수는 10의 배수, 10\~3,970점. 이름 규칙, Top 10 진입 여부, 플레이 시간(5-4)도 확인합니다. 한 게임(game\_id)당 기록은 한 번만 저장됩니다. 두 사람이 동시에 등록해 커트라인이 바뀌면 등록하지 않고 "아쉽게도 방금 순위가 바뀌었습니다"를 안내한 뒤 S4로 보냅니다.
- **프라이버시**: 이름(닉네임) 외에 이메일, 비밀번호, IP 등 어떤 개인정보도 수집·저장하지 않습니다.

## 4. 화면 구성 및 플로우

화면은 4개이고, 게임이 끝나면 Top 10 진입 여부에 따라 S3 또는 S4로 갈립니다. 점수와 game\_id는 URL이 아닌 앱 상태(sessionStorage)로 넘깁니다. 점수 없이 S3에 직접 들어오면 S1로 보냅니다.

| 화면(경로) | 주요 UI 요소 | 기능 및 인터랙션 |
| --- | --- | --- |
| S1. 시작 화면 (`/`) | 게임 타이틀, \[게임 시작\], \[랭킹 보기\] | \[게임 시작\] → S2, \[랭킹 보기\] → S4 |
| S2. 게임 플레이 (`/play`) | Canvas 게임판, Score, High Score(1위 점수), 조작 안내, 모바일 방향 버튼 | 진입 시 게임 시작 API로 game\_id 발급, High Score를 위해 Top 10 조회 → 카운트다운 후 시작. 게임 오버 시 진입 여부를 판정해 진입이면 S3, 아니면 S4 |
| S3. 이름 입력 (`/game-over`) | "Game Over", 내 점수, "축하합니다! Top 10에 진입했습니다.", 이름 입력란(최대 5자, 안내문 "비우면 무명씨"), \[등록하기\], 개인정보 미수집 안내 | \[등록하기\] 또는 Enter → API로 저장(중복 클릭 방지) → S4 |
| S4. 랭킹 화면 (`/ranking`) | "Top 10 Ranking", 순위·이름·점수 목록, \[처음으로\] | 진입 시 Top 10 조회. 방금 등록한 기록은 강조 표시. S2에서 바로 온 경우 "내 점수: N점" 표시. 기록이 없으면 "아직 기록이 없습니다". \[처음으로\] → S1 |

&#91;embedded content: 화면 흐름 · 4개 화면, 분기 1개\]

S4는 세 경로(랭킹 보기, 미진입, 등록 완료)로 들어오고, 나가는 길은 \[처음으로\] 하나입니다.

## 5. API 및 데이터베이스

테이블은 `games`(게임 시작 기록)와 `scores`(랭킹 기록) 두 개, API는 세 개입니다. 모든 게임은 시작할 때 서버에서 `game_id`를 받습니다. 점수 등록은 그 `game_id`로 한 번만 할 수 있습니다.

### 5-1. 테이블 설계

**games**: 게임 시작 시각을 서버 시계로 기록합니다.

| Column | Type | Constraint | 설명 |
| --- | --- | --- | --- |
| id | UUID | Primary Key, Default gen\_random\_uuid() | 게임 식별자(game\_id) |
| started\_at | TIMESTAMPTZ | Not Null, Default NOW() | 게임 시작 시각(DB 시계 기준) |

**scores**: Top 10 진입 기록만 저장합니다.

| Column | Type | Constraint | 설명 |
| --- | --- | --- | --- |
| id | BIGSERIAL | Primary Key | 레코드 번호 |
| game\_id | UUID | Not Null, UNIQUE, REFERENCES games(id) | 어느 게임의 기록인지. UNIQUE라서 같은 게임은 한 번만 저장 |
| player\_name | VARCHAR(5) | Not Null, Default '무명씨' | 플레이어 이름(최대 5글자) |
| score | INTEGER | Not Null, CHECK (score BETWEEN 10 AND 3970 AND score % 10 = 0) | 최종 점수 |
| created\_at | TIMESTAMPTZ | Not Null, Default NOW() | 등록 시각(동점일 때 선착순 정렬) |

```sql
CREATE TABLE games (
  id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  started_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE scores (
  id          BIGSERIAL PRIMARY KEY,
  game_id     UUID NOT NULL UNIQUE REFERENCES games(id),
  player_name VARCHAR(5) NOT NULL DEFAULT '무명씨',
  score       INTEGER NOT NULL
              CHECK (score BETWEEN 10 AND 3970 AND score % 10 = 0),
  created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX scores_ranking_idx
  ON scores (score DESC, created_at ASC, id ASC);
```

PostgreSQL의 VARCHAR(5)는 바이트가 아닌 글자 수 기준이라 한글 5자가 들어갑니다. 이 SQL은 배포 전 Neon SQL Editor에서 한 번 실행합니다.

### 5-2. API

JSON에서는 `gameId`, DB에서는 `game_id`로 표기합니다.

| API | 호출 시점 | 요청 | 응답 |
| --- | --- | --- | --- |
| `POST /api/games` | S2 진입, 카운트다운 전 | 없음 | 201 `{ gameId }` |
| `GET /api/scores` | S2 진입, 게임 오버 직후, S4 진입 | 없음 | 200 `{ top10: [{ rank, id, player_name, score }] }` |
| `POST /api/scores` | S3 \[등록하기\] | `{ gameId, name, score }` | 5-5의 응답 표 참고 |

`POST /api/games`가 실패하면 한 번 더 시도합니다. 그래도 실패하면 게임은 그대로 진행합니다. 끝난 뒤 S4로 보내고 "서버 연결 문제로 기록을 등록할 수 없었습니다"를 표시합니다.

### 5-3. Top 10 조회 SQL

`GET /api/scores`가 실행하는 쿼리입니다. 등록 성공 응답과 409 응답의 `top10`도 같은 쿼리를 씁니다.

```sql
SELECT
  ROW_NUMBER() OVER (ORDER BY score DESC, created_at ASC, id ASC) AS rank,
  id,
  player_name,
  score
FROM scores
ORDER BY score DESC, created_at ASC, id ASC
LIMIT 10;
```

- **정렬**: 점수 높은 순입니다. 같은 점수면 먼저 등록한 순, 등록 시각까지 같으면 `id`가 작은 순입니다(3장 랭킹 정책).
- **순위 번호**: `ROW_NUMBER()`라 동점이어도 1, 2, 3…으로 겹치지 않습니다. 동점에 같은 순위를 주는 `RANK()`는 선착순 정책과 달라 쓰지 않습니다.
- **성능**: 인덱스 `scores_ranking_idx`와 정렬 순서가 같아서, 기록이 많아져도 앞의 10줄만 읽고 끝납니다.
- **내보내지 않는 값**: `game_id`와 `created_at`은 화면에 필요 없으므로 응답에 넣지 않습니다.
- **클라이언트 활용**: High Score는 `top10[0]?.score ?? 0`입니다. Top 10 진입은 `top10.length < 10 || score > top10[9].score`로 판정합니다.

```js
// app/api/scores/route.js 의 GET
import { neon } from '@neondatabase/serverless';
const sql = neon(process.env.DATABASE_URL);

export async function GET() {
  const top10 = await sql`
    SELECT ROW_NUMBER() OVER (ORDER BY score DESC, created_at ASC, id ASC) AS rank,
           id, player_name, score
    FROM scores
    ORDER BY score DESC, created_at ASC, id ASC
    LIMIT 10`;
  return Response.json({ top10 }, { headers: { 'Cache-Control': 'no-store' } });
}
```

`Cache-Control: no-store`는 오래된 랭킹이 캐시되어 보이지 않게 합니다. `rank`는 PostgreSQL에서 큰 정수로 돌아와 문자열일 수 있으니 화면에서는 숫자로 바꿔 씁니다.

### 5-4. 플레이 시간 검증

점수에 비해 플레이 시간이 너무 짧으면 등록을 거부합니다. 시간은 `games.started_at`부터 등록 요청까지를 DB 시계(`NOW()`)로 재므로, 클라이언트가 시간을 속일 수 없습니다.

```latex
T_{min} = 3000 + 2 \sum_{k=1}^{n} \max\left(60,\ 150 - 10 \left\lfloor \frac{k-1}{5} \right\rfloor\right)\ \text{ms}
```

- n = 먹은 먹이 수 = 점수 ÷ 10
- 3000ms는 카운트다운 3초입니다. 괄호 안은 k번째 먹이를 먹을 때의 이동 간격입니다(2장 속도 규칙).
- 계수 2는 "먹이 하나에 최소 2칸은 움직인다"는 가정입니다. 설정값 `MIN_MOVES_PER_FOOD`로 둡니다.

| 점수 | 먹이 수 | 최소 플레이 시간 |
| --- | --- | --- |
| 50점 | 5 | 4.5초 |
| 100점 | 10 | 5.9초 |
| 450점 | 45 | 12.9초 |
| 1,000점 | 100 | 19.5초 |
| 3,970점(최대) | 397 | 55.1초 |

```js
function minPlayMs(score, minMovesPerFood = 2) {
  const n = score / 10;
  let ms = 3000;
  for (let k = 1; k <= n; k++) {
    ms += minMovesPerFood * Math.max(60, 150 - 10 * Math.floor((k - 1) / 5));
  }
  return ms;
}
```

- **유효 시간**: 시작 후 2시간이 지난 `game_id`는 등록할 수 없습니다(`GAME_EXPIRED`).
- **막는 범위**: 게임을 시작하자마자 높은 점수를 보내는 명백한 조작을 막습니다. `game_id`를 받고 충분히 기다렸다가 보내는 조작까지는 막지 못합니다.
- **정상 플레이어가 막힐 가능성**: 먹이가 머리 바로 옆에 연이어 생길 때만 생깁니다. 사실상 기록이 거의 없을 때의 10\~20점에서만 아주 드물게 일어납니다. 계수를 1로 낮추면 이 가능성은 0이 되지만 검사는 약해집니다.

### 5-5. 점수 저장 흐름

점수는 검증을 모두 통과하고 Top 10 조건을 다시 확인한 뒤에만 저장합니다. 판정과 저장은 하나의 트랜잭션으로 처리합니다. 같은 `game_id`로 여러 번 보내도 기록은 하나만 남습니다.

**S2 → S3 (클라이언트)**

1. S2 진입 시 `POST /api/games`로 `gameId`를 받은 뒤 카운트다운을 시작합니다.
2. 게임 오버 즉시 `gameId`와 최종 점수를 sessionStorage에 저장합니다.
3. `GET /api/scores`로 Top 10을 다시 조회해 진입 여부를 판정하고 S3 또는 S4로 보냅니다. 조회가 실패하면 S3로 보냅니다. 최종 판단은 서버가 합니다.
4. S3에서 \[등록하기\] 또는 Enter를 누르면 버튼을 비활성화합니다. 이어서 `POST /api/scores`로 `{ gameId, name, score }`를 보냅니다.

**서버 처리 순서 (`POST /api/scores`)**

1. 요청 본문을 JSON으로 읽습니다. 실패하면 400 `BAD_REQUEST`입니다.
2. `gameId`가 UUID 형식인지 확인합니다(아니면 400 `INVALID_GAME`). 점수는 정수이며 10\~3,970 사이이고 10의 배수여야 합니다(아니면 400 `INVALID_SCORE`).
3. 이름을 정리합니다. 앞뒤 공백을 제거하고 NFC로 정규화하며, 빈 값은 "무명씨"로 바꿉니다. 이어서 `^[가-힣A-Za-z0-9]{1,5}$` 규칙을 검사합니다(어기면 400 `INVALID_NAME`).
4. 아래 ①으로 게임을 조회합니다. 게임이 없으면 400 `INVALID_GAME`입니다. 이미 이 게임으로 저장된 기록이 있으면 새로 저장하지 않고, 그 기록과 Top 10을 200으로 돌려줍니다(재시도 처리).
5. 시작 후 2시간이 지났으면 400 `GAME_EXPIRED`입니다. 경과 시간이 `minPlayMs(score)`보다 짧으면 400 `TOO_FAST`입니다.
6. 아래 ②를 `sql.transaction([...])`으로 한 트랜잭션에서 실행합니다. 잠금을 걸고, 커트라인을 확인한 뒤 조건에 맞을 때만 저장합니다.
7. 저장된 행이 없으면 같은 `game_id` 기록이 그사이 생겼는지 확인합니다. 있으면 200, 없으면 409 `NOT_QUALIFIED`입니다.
8. 저장되면 5-3으로 Top 10을 조회하고, 목록에서 내 `id`의 위치로 순위를 구해 201로 응답합니다.

```sql
-- ① 게임 조회: 경과 시간(ms)과 이미 저장된 기록이 있는지
SELECT
  EXTRACT(EPOCH FROM (NOW() - g.started_at)) * 1000 AS elapsed_ms,
  s.id AS score_id
FROM games g
LEFT JOIN scores s ON s.game_id = g.id
WHERE g.id = $1;

-- ② 저장 (한 트랜잭션)
SELECT pg_advisory_xact_lock(1001);   -- 동시 등록을 한 줄로 세움, 트랜잭션이 끝나면 자동 해제

WITH cutoff AS (
  SELECT score FROM scores
  ORDER BY score DESC, created_at ASC, id ASC
  OFFSET 9 LIMIT 1
)
INSERT INTO scores (game_id, player_name, score)
SELECT $1, $2, $3
WHERE NOT EXISTS (SELECT 1 FROM cutoff)
   OR $3 > (SELECT score FROM cutoff)
ON CONFLICT (game_id) DO NOTHING
RETURNING id;
```

**응답과 화면 처리**

| 상황 | HTTP | 응답 본문 | 화면 처리 |
| --- | --- | --- | --- |
| 저장 성공 | 201 | `{ id, rank, top10 }` | `id`를 sessionStorage에 두고 S4로 이동, 해당 행 강조 |
| 이미 저장된 게임(재시도) | 200 | `{ id, rank, top10 }` | 저장 성공과 같게 처리. 그사이 Top 10 밖으로 밀렸으면 `rank`는 null |
| 순위 밖(동시 등록 등) | 409 | `{ code: "NOT_QUALIFIED", top10 }` | "아쉽게도 방금 순위가 바뀌었습니다" 안내 후 S4 |
| 입력값 오류 | 400 | `{ code: "BAD_REQUEST" 또는 "INVALID_NAME" 또는 "INVALID_SCORE" }` | S3에 머물며 입력란 아래에 안내 |
| 게임 확인 실패 | 400 | `{ code: "INVALID_GAME" 또는 "GAME_EXPIRED" 또는 "TOO_FAST" }` | "이 기록은 등록할 수 없습니다" 안내 후 S4 |
| DB · 네트워크 오류 | 500 또는 응답 없음 | `{ code: "SERVER_ERROR" }` | S3에 머물며 "저장하지 못했습니다. 다시 시도해 주세요." 버튼을 다시 활성화합니다. 같은 `gameId`로 다시 보내므로 중복 저장되지 않습니다 |

저장하는 값은 두 가지뿐입니다. `games`에는 `id`와 시작 시각, `scores`에는 `game_id`·이름·점수·등록 시각을 남깁니다. IP와 브라우저 정보는 남기지 않습니다. `games`에는 모든 게임의 행이 쌓이므로, 등록되지 않은 오래된 행은 아래 SQL로 지웁니다.

```sql
DELETE FROM games g
WHERE g.started_at < NOW() - INTERVAL '1 day'
  AND NOT EXISTS (SELECT 1 FROM scores s WHERE s.game_id = g.id);
```

**검토가 필요한 결정 사항**

- [ ] **동시 등록 처리 수준**: 위처럼 잠금을 쓸지(정확, 권장), 잠금 없이 조건부 INSERT만 쓸지 정해야 합니다.
- [ ] **최소 이동 칸 수(`MIN_MOVES_PER_FOOD`)**: 2(권장)로 둘지, 정상 플레이어가 절대 막히지 않는 1로 둘지 정해야 합니다.
- [ ] **games 정리 주기**: 정리 SQL을 필요할 때 직접 실행할지, Vercel Cron으로 하루 한 번 자동 실행할지 정해야 합니다.
- [ ] **도배 방지**: `POST /api/games`와 `POST /api/scores`의 연속 호출을 제한할지 정해야 합니다(예: Vercel 방화벽의 요청 횟수 제한).
- [ ] **이름 허용 문자**: 완성형 한글만 허용하면 "ㅋㅋ" 같은 자모 이름과 공백이 들어간 이름은 막힙니다. 이대로 둘지 정해야 합니다.
- [ ] **금칙어 필터**: 욕설 등 부적절한 이름을 걸러낼지 정해야 합니다.
- [ ] **잘못된 기록 삭제**: Neon 콘솔에서 직접 지울지, 관리자 기능을 따로 만들지 정해야 합니다.

## 6. 바이브코딩 단계별 프롬프트 가이드

이 기획서를 먼저 Claude Code에 제공한 뒤 아래 4단계를 순서대로 지시합니다. 각 단계가 끝날 때마다 로컬에서 실행해 확인합니다.

1. **라우팅과 화면 뼈대**: "Next.js App Router와 Tailwind로 `/`, `/play`, `/game-over`, `/ranking` 4개 화면을 만들고 기획서 4장대로 버튼 이동을 연결해 줘. 아직 게임 로직과 DB는 만들지 마."
2. **게임 로직**: "`/play`에 Canvas 스네이크 게임을 기획서 2장 규칙대로 구현해 줘. 20×20칸, 먹이 1개, 10점씩, 5개마다 10ms 가속(150→60ms), 반대 방향 무시, 입력 버퍼 2개, 모바일 방향 버튼을 넣어 줘. 게임 오버가 되면 최종 점수를 콜백으로 넘겨 줘."
3. **DB와 API**: "Vercel Marketplace의 Neon Postgres를 쓸 거야. `@neondatabase/serverless`와 `DATABASE_URL` 환경변수로 기획서 5장의 `scores` 테이블과 games 테이블 생성 SQL(5-1)을 만들어 줘. `GET/POST /api/scores`와 POST /api/games도 만들어 줘. 등록은 5-5 흐름(플레이 시간 검증, game\_id 중복 방지 포함)을 그대로 따라야 해. 파일에 저장하는 방식은 쓰지 마."
4. **분기 연결과 배포 점검**: "게임 오버 시 Top 10 진입 여부를 판정해 S3/S4로 보내는 로직을 연결하고, S3 등록 후 S4에서 내 기록을 강조해 줘. 기록 0개, 동점, 빈 이름, 동시 등록(409), 같은 game\_id 재전송(200), 너무 빠른 등록(TOO\_FAST) 경우를 테스트해 줘. 그다음 Vercel에 배포하고 배포 환경에서도 저장이 되는지 확인해 줘."

## 7. 변경 이력 (원안 대비)

| 항목 | 원안 | 수정본 |
| --- | --- | --- |
| 데이터 저장 | Vercel Postgres 또는 CSV/JSON 파일 | Neon Postgres(Vercel Marketplace)만 사용 |
| 라우터 | React Router 또는 App Router | Next.js App Router로 고정 |
| 이름 길이 | 3\~5자 / 3자 이내 / VARCHAR(10) 혼재 | 한글 기준 최대 5글자, VARCHAR(5) |
| 빈 이름 | 정의 없음 | "무명씨"로 등록 |
| 기록 보관 | "상위 10개만 유지" | 전부 보관, 상위 10개만 노출 |
| Top 10 조건 | 10위 점수보다 높을 때 | 기록 10개 미만이면 무조건 진입, 0점 제외, 서버 재검증 추가 |
| High Score | 와이어프레임에만 있음 | 현재 1위 점수 |
| Pause | 와이어프레임에만 있음 | 지원하지 않음(버튼 제거) |
| 먹이 | 와이어프레임에 여러 개 | 한 번에 1개 |
| 속도·점수 | 정의 없음 | 10점씩, 5개마다 가속(150→60ms) |
| 모바일 | 방향키만 | 화면 방향 버튼 추가 |
| S4 하단 버튼 | \[다시 시작\] | \[처음으로\] |
| 개발 단계 | 3단계 | 4단계(분기 연결·배포 점검 추가) |
| 중복 저장 방지 | 없음 | games 테이블, scores.game\_id(UNIQUE) 추가. 재시도해도 한 번만 저장 |
| 점수 검증 | 범위만 검사 | 게임 시작 API(POST /api/games)와 플레이 시간 검증 추가 |
| Top 10 조회 | 정렬 기준만 정의 | 조회 SQL 명시, 동점이면 id까지 비교해 정렬 |
