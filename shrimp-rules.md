# Development Guidelines

> **AI Agent 전용 문서** — 코딩 에이전트가 이 프로젝트에서 작업할 때 따라야 할 규칙 모음.

---

## 1. 프로젝트 개요

- **목적**: 한국 주식시장(코스피/코스닥) 자동매매 파이프라인
- **현황**: 기획 완료, 구현 시작 단계. `trade-plan/` 폴더의 마크다운이 설계 스펙이며 구현 코드가 없으면 해당 문서를 먼저 읽을 것
- **파이프라인 방향**: 팀원1(시황) → 팀원3(종목선정) → 팀원4(차트) → 팀원5(매매) / 팀원2(뉴스) → 팀원3

---

## 2. 디렉토리 구조

구현 시 아래 구조를 반드시 따를 것. 임의 디렉토리 생성 금지.

```
src/
  agents/
    market-analysis/     # 팀원1: 시황 분석
    news-analysis/       # 팀원2: 뉴스 분석
    stock-selection/     # 팀원3: 종목 선정
    chart-analysis/      # 팀원4: 차트 분석
    trade-execution/     # 팀원5: 매매 처리
  shared/
    types/               # 에이전트 간 계약 인터페이스 (단일 진실의 원천)
    valkey/              # Valkey 클라이언트 및 Streams 헬퍼
    bullmq/              # 큐 팩토리 및 Rate Limiter 설정
    db/                  # Drizzle ORM 스키마 및 클라이언트
    kis-api/             # KIS Developers API 클라이언트
    gemini/              # Google Gemini API 클라이언트
    notifications/       # Telegram / Discord 알림
  config/                # 환경 변수 스키마 및 로더
ecosystem.config.js      # PM2 프로세스 설정
podman-compose.yml       # 인프라 컨테이너 정의
trade-plan/              # 설계 스펙 (수정 금지)
```

### 규칙
- 에이전트 공통 로직은 `src/shared/`에만 둔다
- 에이전트별 로직은 각 `src/agents/<name>/` 내부에서만 구현한다
- `trade-plan/` 폴더의 파일은 참고용이며 수정하지 않는다
- `shrimp_data/` — Shrimp Task Manager 내부 데이터 디렉토리. 절대 수정·삭제 금지
- `.claude/` — Claude Code 설정·메모리 디렉토리. 절대 수정 금지
- `.mcp.json` — MCP 서버 설정 파일. 사용자 명시적 승인 없이 수정 금지
- `docs/ROADMAP.md` — 구현 우선순위 기준 문서. 새 기능 구현 전 반드시 참조, 수정 금지

---

## 3. TypeScript 코딩 규칙

- **`any` 타입 절대 금지** — `unknown` 또는 명시적 타입을 사용할 것
- `tsconfig.json`은 반드시 `"strict": true` 유지
- 에이전트 간 전달 데이터는 `src/shared/types/` 의 인터페이스만 사용
- 열거형 대신 `as const` 유니온 타입 사용 (예: `'BUY' | 'SELL'`)
- 비동기 함수는 모두 `async/await` 사용, `Promise.then()` 체이닝 금지
- 에러 처리: `try/catch` 내에서 `unknown` 타입으로 받고 `instanceof Error`로 좁힐 것

### 네이밍
- 파일명: `kebab-case.ts`
- 클래스/인터페이스/타입: `PascalCase`
- 함수/변수: `camelCase`
- 상수(불변값): `UPPER_SNAKE_CASE`

---

## 4. 에이전트 구현 규칙

### 팀원1 — 시황 분석 (`src/agents/market-analysis/`)
- `node-cron`으로 07:50, 08:00~15:30(5분 주기), 15:30, 17:00 스케줄 설정
- 출력 타입: `PreMarketAnalysis`, `IntraMarketAnalysis`, `PostMarketAnalysis` — `src/shared/types/market.ts`에 정의
- `marketDirectionScore`는 반드시 -100~+100 범위로 클램핑 후 발행
- Valkey Streams `market-analysis` 스트림에 발행

### 팀원2 — 뉴스 분석 (`src/agents/news-analysis/`)
- BullMQ Rate Limiter: `max: 14, duration: 60_000` (15 RPM 안전 마진 1 확보)
- Gemini API 한도 초과(429) 감지 시 → 키워드 규칙 기반 폴백으로 자동 전환
- `NewsSignalPackage`를 Valkey Streams `news-signal` 스트림에 발행
- 중복 뉴스 제거: Valkey에 URL 해시를 키로 `SET NX EX 86400` 저장 후 중복이면 건너뜀
- **Gemini 호출 페이로드에 계좌번호, API 키, 개인정보 포함 절대 금지**

### 팀원3 — 종목 선정 (`src/agents/stock-selection/`)
- `news_score < -0.3`: 해당 종목 당일 제외 + `TotalScore` -20점 패널티 적용
- Hard Filter(거래량, 시총, ATR 기준)를 점수 계산 전에 먼저 적용
- 블랙리스트 갱신은 07:00에 실행, Valkey SET에 저장
- 핸드오프 JSON을 Valkey Streams `chart-signal` 스트림에 발행
- `TotalScore = (시황_섹터 × 0.25) + (뉴스 × 0.20) + (기술적 × 0.25) + (수급 × 0.20) + (재무 × 0.10)` 공식 변경 금지

### 팀원4 — 차트 분석 (`src/agents/chart-analysis/`)
- `BuySignalScore < 50` 종목은 주문 패킷 생성하지 않음
- 분할 매수 비율(50%/30%/20%)은 상수로 하드코딩, 설정 파일로 빼지 않음
- 트레일링 스톱: `activationRate: 0.10`, `gapRate: 0.05` 고정
- `TradingOrderMessage[]`를 Valkey Streams `order-queue` 스트림에 발행
- 15:20에 단기 손실 포지션 청산 신호 발행하는 `node-cron` 잡 반드시 구현

### 팀원5 — 매매 처리 (`src/agents/trade-execution/`)
- **종목별 중복 주문 방지**: 주문 전 반드시 `SET <ticker>:lock NX EX 30` 실행, 실패 시 주문 거부
- BullMQ Rate Limiter: 실전 `max: 18, duration: 1000` / 모의 `max: 4, duration: 1000`
- Circuit Breaker 상태 머신(`CLOSED → OPEN → HALF_OPEN`) 반드시 구현, `failureThreshold: 3`, `resetTimeout: 60_000`
- 모든 주문 체결/실패는 `orders` 테이블에 즉시 기록
- 리스크 레벨 BLACK 감지 시 → 미체결 취소 → 전 포지션 시장가 매도 → Telegram/Discord 긴급 알림 순으로 실행

---

## 5. 에이전트 간 데이터 계약

### 핵심 규칙
- 모든 인터페이스는 `src/shared/types/` 에서만 정의하고 import
- 에이전트 파일 내에서 인라인 타입 정의 금지
- 인터페이스 변경 시 → 해당 인터페이스를 사용하는 상류/하류 에이전트 파일 동시 수정

### Valkey Streams 스트림 이름 (변경 금지)

| 스트림 키 | 발행 에이전트 | 수신 에이전트 |
|-----------|------------|------------|
| `market-analysis` | 팀원1 | 팀원3 |
| `news-signal` | 팀원2 | 팀원3 |
| `chart-signal` | 팀원3 | 팀원4 |
| `order-queue` | 팀원4 | 팀원5 |
| `execution-result` | 팀원5 | (모니터링) |

### 핵심 타입 위치

```
src/shared/types/
  market.ts          # PreMarketAnalysis, IntraMarketAnalysis, PostMarketAnalysis
  news.ts            # NewsAnalysisResult, NewsSignalPackage
  stock.ts           # StockSelectionHandoff (팀원3→팀원4 핸드오프)
  order.ts           # TradingOrderMessage, ChartAnalysisHandoff, SellReason
  risk.ts            # RiskLevel, CircuitBreakerState
```

---

## 6. 메시지 브로커 (Valkey Streams) 규칙

- Valkey 8을 Redis OSS 대체재로 사용. `ioredis` 클라이언트 사용 (`valkey` 전용 클라이언트가 없을 경우 `ioredis`로 대체 가능)
- Streams 발행: `XADD <stream> * field value` 형식
- 소비: Consumer Group 방식 사용, 에이전트별 고유 그룹명 설정
- ACK 처리: 메시지 처리 성공 시 반드시 `XACK` 실행
- 분산 락: `SET <key> <value> NX EX <ttl>` 패턴만 사용 (SETNX 명령 단독 사용 금지)
- **Redis, Redis Streams 언급 금지** — 모두 Valkey로 명명

---

## 7. DB 규칙 (PostgreSQL 16 + Drizzle ORM)

- **Raw SQL 금지** — Drizzle ORM의 쿼리 빌더만 사용
- 마이그레이션: `drizzle-kit` 사용, 직접 `ALTER TABLE` 실행 금지
- 테이블은 3개만 존재 (`orders`, `portfolio_snapshots`, `risk_events`) — 새 테이블 추가 시 반드시 사용자 승인 먼저

### `orders` 테이블 `status` 값
`PENDING | FILLED | PARTIAL | CANCELLED | FAILED` — 다른 값 삽입 금지

### `portfolio_snapshots` 저장 주기
- 장중: 15분 주기 자동 기록
- 장 마감 후: 15:45에 최종 스냅샷 1회 저장

### `risk_events` 기록 필수 트리거
- Circuit Breaker `OPEN` 전환 시
- 리스크 레벨 ORANGE 이상 전환 시
- BLACK 긴급 청산 실행 시

---

## 8. LLM 호출 보안 규칙

- Gemini API 호출 페이로드에 포함 **절대 금지** 목록:
  - KIS API 앱키, 앱시크릿, 액세스 토큰
  - 계좌번호
  - 개인 식별 정보
  - 실제 포트폴리오 잔고 금액
- 환경 변수는 반드시 `src/config/env.ts` 에서 `zod` 스키마로 검증 후 사용
- `.env` 파일은 절대 커밋하지 않으며, `.env.example`만 저장소에 유지

---

## 9. 리스크 관리 하드코딩 규칙

아래 임계값은 **코드 상수로 하드코딩**하며, 설정 파일/환경 변수로 분리 금지.

```typescript
// src/agents/trade-execution/constants.ts
export const RISK_THRESHOLDS = {
  YELLOW: -0.02,   // -2%
  ORANGE: -0.04,   // -4%
  RED:    -0.06,   // -6%
  BLACK:  -0.08,   // -8% → 전 포지션 시장가 청산
} as const;

export const POSITION_LIMITS = {
  MAX_SINGLE_STOCK_WEIGHT: 0.10,   // 단일 종목 최대 10%
  MAX_DAILY_LOSS:          0.05,   // 일일 최대 손실 5%
  MAX_CONSECUTIVE_LOSS_DAYS: 3,    // 연속 손실 최대 3일
} as const;

export const TRAILING_STOP = {
  ACTIVATION_RATE: 0.10,  // +10% 도달 시 활성화
  GAP_RATE:        0.05,  // 최고가 대비 -5%
} as const;
```

---

## 10. 파일 연동 규칙

인터페이스/타입 변경 시 반드시 함께 수정해야 할 파일 목록:

| 변경 대상 | 함께 수정해야 할 파일 |
|-----------|-------------------|
| `PreMarketAnalysis` | `src/agents/market-analysis/*.ts`, `src/agents/stock-selection/receiver.ts` |
| `NewsSignalPackage` | `src/agents/news-analysis/publisher.ts`, `src/agents/stock-selection/receiver.ts` |
| `StockSelectionHandoff` | `src/agents/stock-selection/publisher.ts`, `src/agents/chart-analysis/receiver.ts` |
| `TradingOrderMessage` | `src/agents/chart-analysis/publisher.ts`, `src/agents/trade-execution/receiver.ts` |
| Valkey 스트림 키 이름 | 해당 스트림의 발행/수신 에이전트 파일 모두, `podman-compose.yml` 환경 변수 |
| DB 스키마 (`src/shared/db/schema.ts`) | Drizzle 마이그레이션 파일 생성 후 `orders`, `portfolio_snapshots`, `risk_events` 쿼리 파일 모두 확인 |
| `ecosystem.config.js` PM2 설정 | `CLAUDE.md` 운영 타임라인과 일치 여부 확인 |

---

## 11. 금지 사항

- **`any` 타입 사용** — 발견 즉시 `unknown` 또는 명시적 타입으로 교체
- **Redis / Docker Desktop / Kafka 도입** — 각각 Valkey 8, Podman, Valkey Streams로 대체됨
- **Gemini 페이로드에 민감정보 포함** — 보안 규칙 섹션 참조
- **실전 KIS API로 테스트** — 모의투자 환경에서 1개월 이상 검증 후 실전 전환
- **리스크 임계값을 환경 변수/설정 파일로 분리** — 반드시 코드 상수로 유지
- **Raw SQL 직접 실행** — Drizzle ORM 쿼리 빌더만 허용
- **`trade-plan/` 폴더 파일 수정** — 설계 스펙은 읽기 전용
- **중복 주문 없이 KIS API 호출** — 반드시 Valkey `SET NX` 락 획득 후 주문
- **새 npm 패키지 설치 시 사용자 확인 없이 진행** — 기술 스택에 없는 패키지는 먼저 사용자에게 묻기
- **`shrimp_data/`, `.claude/`, `.mcp.json` 임의 수정** — 인프라·도구 설정 파일은 손대지 않는다
- **`docs/ROADMAP.md` 무시하고 구현 순서 임의 결정** — 반드시 ROADMAP 우선순위를 따를 것

---

## 12. AI 의사결정 기준

### 새 기능 구현 위치 결정

```
에이전트 고유 로직? → src/agents/<name>/ 내부
두 개 이상 에이전트가 사용? → src/shared/ 로 분리
타입 정의? → src/shared/types/ 에만
외부 API 클라이언트? → src/shared/<service-name>/ 에 단일 클라이언트
```

### 스케줄 변경 시

1. `ecosystem.config.js`의 PM2 cron 설정 수정
2. `CLAUDE.md`의 운영 타임라인 표와 일치하는지 검증
3. 불일치 발견 시 사용자에게 알릴 것

### 에러 발생 시 처리 순서

```
팀원5 KIS API 에러 → Circuit Breaker 실패 카운트 증가
                   → OPEN 전환 시 risk_events 기록
                   → OPEN 상태에서 주문 요청 오면 즉시 거부
                   → Telegram 알림 발송
```

### 새 에이전트 구현 시작 순서

새 에이전트를 처음 구현할 때 반드시 아래 순서를 따를 것:

```
1. docs/ROADMAP.md 확인 → 현재 단계의 우선 구현 대상인지 검증
2. trade-plan/<에이전트명>.md 정독 → 입력/출력 계약 파악
3. src/shared/types/<관련>.ts 에 인터페이스 정의 (코드 작성 전 가장 먼저)
4. src/shared/<외부서비스>/ 클라이언트 구현 (해당 에이전트에 필요한 경우)
5. src/agents/<name>/ 에이전트 로직 구현
6. ecosystem.config.js 에 PM2 프로세스 항목 등록
7. podman-compose.yml 환경 변수에 새 스트림 키 추가 (필요 시)
```

### 모호한 명세 해석 기준

1. `trade-plan/<에이전트명>.md` 를 먼저 읽는다
2. 해당 파일에도 없으면 `CLAUDE.md`의 에이전트별 스펙 섹션을 읽는다
3. 여전히 모호하면 구현 전 사용자에게 확인한다
4. 비즈니스 규칙(손실 한도, 스코어 가중치 등)은 임의 변경 금지
