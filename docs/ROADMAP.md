# ROADMAP.md

> 한국 주식시장(KOSPI/KOSDAQ) 5-에이전트 파이프라인 자동매매 시스템 개발 로드맵
> 최종 업데이트: 2026-05-10 | 현재 상태: Phase 0 준비 중

---

## 목차

1. [프로젝트 목표 및 성공 기준](#1-프로젝트-목표-및-성공-기준)
2. [핵심 제약사항 및 리스크](#2-핵심-제약사항-및-리스크)
3. [개발 단계 개요](#3-개발-단계-개요)
4. [Phase 0: 개발 환경 설정](#4-phase-0-개발-환경-설정-1주)
5. [Phase 1: 인프라 기반 구축](#5-phase-1-인프라-기반-구축-2주)
6. [Phase 2: 공통 코드 및 에이전트 뼈대 구현](#6-phase-2-공통-코드-및-에이전트-뼈대-구현-2주)
7. [Phase 3: 에이전트별 핵심 로직 구현](#7-phase-3-에이전트별-핵심-로직-구현-6주)
8. [Phase 4: 통합 테스트 및 모의투자 검증](#8-phase-4-통합-테스트-및-모의투자-검증-4주-이상)
9. [Phase 5: 실전 전환 및 운영 안정화](#9-phase-5-실전-전환-및-운영-안정화-2주)
10. [에이전트 간 데이터 계약](#10-에이전트-간-데이터-계약)
11. [마일스톤 체크리스트](#11-마일스톤-체크리스트)
12. [긴급 리스크 대응 계획](#12-긴급-리스크-대응-계획)
13. [개발 가이드라인 및 코딩 표준](#13-개발-가이드라인-및-코딩-표준)
14. [테스트 전략 및 도구](#14-테스트-전략-및-도구)

---

## 1. 프로젝트 목표 및 성공 기준

### 최종 목표

5개의 전문 에이전트(시황 분석 → 뉴스 분석 → 종목 선정 → 차트 분석 → 매매 처리)가 순차적으로 협업하여 장전 준비부터 장후 결산까지 무인 자동으로 동작하는 한국 주식시장 자동매매 시스템을 구축한다.

### 시스템 성능 KPI

| 지표 | 목표값 | 담당 에이전트 |
|------|--------|--------------|
| 주문 신호 → 체결 지연 | 1초 이내 | 팀원5 |
| 뉴스 수집 → 분석 지연 (장중) | 3분 이내 | 팀원2 |
| 공시 감지 → 알림 지연 | 30초 이내 | 팀원2 |
| 장중 시황 업데이트 주기 | 5분 이내 | 팀원1 |
| WebSocket 가동률 | 99.5% 이상 | 팀원5 |
| Gemini API 일일 호출 | 무료 한도(1,500 RPD) 이내 | 팀원2 |
| 긴급 청산 완료 시간 | 감지 후 3분 이내 | 팀원5 |

### 매매 성과 KPI

| 지표 | 목표값 |
|------|--------|
| 월간 수익률 | KOSPI 대비 +2% 이상 |
| 주간 매매 승률 | 55% 이상 |
| 최대 낙폭(MDD) | -15% 이하 |
| 샤프 비율 | 1.0 이상 |
| 일일 최대 손실 | -5% 이하 |
| 손절 규율 준수율 | 100% |

---

## 2. 핵심 제약사항 및 리스크

### 절대 금지 사항 (Non-negotiable)

| # | 제약 | 근거 |
|---|------|------|
| 1 | TypeScript `any` 타입 사용 절대 금지 | strict 모드 필수, 런타임 오류 방지 |
| 2 | Gemini API 페이로드에 계좌번호·API 키 등 민감 정보 포함 금지 | 보안 및 LLM 데이터 유출 방지 |
| 3 | 동일 종목 중복 주문 방지 — Valkey `SET NX` 분산 락 필수 | 이중 주문으로 인한 손실 방지 |
| 4 | 손실 한도를 설정 파일이 아닌 코드에 하드코딩 | 설정 오류로 인한 무제한 손실 방지 |
| 5 | 모의투자 1개월 이상 안정성 검증 전 실전 계좌 연결 금지 | 실제 자금 보호 |

### 손실 한도 하드코딩 기준 (코드에 직접 명시)

```typescript
// src/agents/agent5-trade-execution/risk-constants.ts
// 이 값은 환경변수나 설정 파일로 외부화 금지
export const RISK_LEVELS = {
  GREEN:  { threshold: -0.02, action: 'NORMAL' },
  YELLOW: { threshold: -0.04, action: 'REDUCE_NEW_BUY_50PCT' },
  ORANGE: { threshold: -0.06, action: 'STOP_NEW_BUY' },
  RED:    { threshold: -0.08, action: 'FORCE_LIQUIDATE_50PCT' },  // 🔴 하드코딩 필수
  BLACK:  { threshold: -0.10, action: 'FORCE_LIQUIDATE_ALL' },   // 🔴 하드코딩 필수
} as const;
```

### 주요 리스크 목록

| 리스크 | 심각도 | 대응 방안 |
|--------|--------|---------|
| KIS API 인증 토큰 만료 (24시간) | 높음 | 만료 30분 전 자동 갱신 로직 구현 |
| Gemini 무료 한도 소진 (15 RPM) | 중간 | BullMQ Rate Limiter + 키워드 폴백 |
| WebSocket 연결 단절 | 높음 | Exponential Backoff 재연결 + 30초 단절 시 거래 중단 |
| 모의투자 → 실전 API 엔드포인트 혼용 | 치명적 | 환경변수로 엔드포인트 분리, 배포 전 검증 |
| 장중 PC 절전 모드 진입 | 높음 | Windows 전원 설정 + PM2 시작 프로그램 등록 |
| 서킷브레이커 미작동 | 치명적 | 단위 테스트로 손실 한도 임계값 검증 필수 |

---

## 3. 개발 단계 개요

```
Phase 0 (1주)  → 개발 환경 설정 (WSL2, Podman, Node.js, API 키 발급)
Phase 1 (2주)  → 인프라 구축 (컨테이너, DB 스키마, Valkey, PM2)
Phase 2 (2주)  → 공통 코드 + 에이전트 뼈대 (타입 정의, Stream 클래스, Rate Limiter)
Phase 3 (6주)  → 에이전트별 핵심 로직 구현 (팀원1~5)
Phase 4 (4주+) → 통합 테스트 + 모의투자 검증 (최소 1개월)
Phase 5 (2주)  → 실전 전환 + 운영 안정화
```

### 단계별 요약표

| Phase | 기간 | 핵심 산출물 | 선행 조건 |
|-------|------|------------|----------|
| Phase 0 | 1주 | 개발 환경 완비 | 없음 |
| Phase 1 | 2주 | 인프라 스택 가동 | Phase 0 완료 |
| Phase 2 | 2주 | 공통 타입·유틸·Stream 클래스 | Phase 1 완료 |
| Phase 3 | 6주 | 에이전트 5개 핵심 로직 | Phase 2 완료 |
| Phase 4 | 4주+ | 모의투자 1개월 성과 리포트 | Phase 3 완료 |
| Phase 5 | 2주 | 실전 계좌 연결 + 운영 런북 | Phase 4 완료 |

**총 예상 기간: 약 17주 (최소)**

---

## 4. Phase 0: 개발 환경 설정 (1주)

### 목표

로컬 PC에서 전체 스택을 실행할 수 있는 개발 환경을 완비하고, 외부 API 계정 및 키를 모두 발급받는다.

### 선행 조건

없음 (시작점)

### 태스크 목록

#### 4.1 시스템 환경 준비

- [ ] `[S]` WSL2 활성화 (`wsl --install`) 및 Ubuntu 22.04 설치 확인
- [ ] `[S]` Podman Desktop 설치 및 WSL2 연동 설정 확인
- [ ] `[S]` Node.js 22 LTS 설치 (`winget install OpenJS.NodeJS.LTS`) — `node -v` 확인
- [ ] `[S]` Git 설치 및 전역 user.name / user.email 설정
- [ ] `[S]` PM2 전역 설치 (`npm install -g pm2`) — `pm2 -v` 확인
- [ ] `[S]` TypeScript + tsx 전역 설치 (`npm install -g typescript tsx`)
- [ ] `[S]` PC 절전 모드 비활성화 (제어판 > 전원 옵션)
- [ ] `[S]` Windows Update 활성 시간 09:00~16:00으로 설정

#### 4.2 외부 API 계정 및 키 발급

- [ ] `[M]` 🔴 **KIS Developers 모의투자 계정 신청 및 API 키 발급** (승인에 1~3 영업일 소요)
  - 모의투자 APP KEY / APP SECRET 발급
  - IP 화이트리스트 등록 (고정 IP 또는 DuckDNS DDNS 사용)
- [ ] `[S]` Google Gemini API 키 발급 (aistudio.google.com) — 무료 티어 확인
- [ ] `[S]` Telegram Bot 토큰 발급 (BotFather `/newbot`)
- [ ] `[S]` Discord Webhook URL 생성 (서버 설정 > 연동 > 웹후크)
- [ ] `[S]` DART Open API 인증키 발급 (dart.fss.or.kr)

#### 4.3 네트워크 환경 준비

- [ ] `[M]` 고정 IP 신청 또는 DuckDNS 무료 DDNS 설정
- [ ] `[S]` 공유기 포트포워딩 설정 (내부 고정 IP 할당)
- [ ] `[S]` 유선 이더넷 연결 전환 (Wi-Fi → LAN 케이블)

#### 4.4 프로젝트 초기화

- [ ] `[S]` `.gitignore` 설정 (`.env`, `node_modules`, `dist`, `*.log` 등)
- [ ] `[S]` `.env.example` 파일 생성 (API 키 항목 명세, 실제 값 없이)
- [ ] `[M]` `tsconfig.json` 작성 — `strict: true`, `noImplicitAny: true` 필수

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "Node16",
    "moduleResolution": "Node16",
    "strict": true,
    "noImplicitAny": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "outDir": "./dist",
    "rootDir": "./src"
  }
}
```

- [ ] `[S]` Vitest 설치 및 `vitest.config.ts` 초기 설정
- [ ] `[S]` **Playwright MCP 설치** 및 `tests/e2e/` 디렉토리 구조 초기화
  - `tests/unit/`, `tests/integration/`, `tests/e2e/`, `tests/e2e/screenshots/` 디렉토리 생성

### 완료 기준 (Definition of Done)

- [ ] `node -v` → v22.x.x 출력
- [ ] `pm2 -v` → 버전 출력
- [ ] `podman --version` → 버전 출력
- [ ] KIS API 모의투자 APP KEY / APP SECRET `.env` 파일에 저장 완료
- [ ] Gemini API 키 `.env` 파일에 저장 완료
- [ ] `tsc --version` → TypeScript 5.x 출력
- [ ] `.env` 파일이 `.gitignore`에 포함되어 있어 Git에 커밋되지 않음
- [ ] `tests/e2e/` 디렉토리 구조 존재 확인 및 Playwright MCP 설치 완료

---

## 5. Phase 1: 인프라 기반 구축 (2주)

### 목표

Podman Compose로 전체 인프라 컨테이너를 구동하고, PostgreSQL DB 스키마와 Valkey Stream 연결을 검증한다.

### 선행 조건

- Phase 0 완료 (Podman, Node.js, API 키 발급)

### 태스크 목록

#### 5.1 Podman Compose 환경 구성

- [ ] `[M]` 🔴 `podman-compose.yml` 작성 (6개 서비스: Valkey, PostgreSQL, Grafana, Prometheus, Loki, Nginx)
- [ ] `[S]` Valkey 8 컨테이너 구성 — 포트 6379, `valkey_data` 볼륨 마운트
- [ ] `[S]` PostgreSQL 16 컨테이너 구성 — 포트 5432, `pg_data` 볼륨 마운트, `POSTGRES_DB=smart_trade`
- [ ] `[S]` Grafana OSS 컨테이너 구성 — 포트 3000
- [ ] `[S]` Prometheus 컨테이너 구성 — 포트 9090, `prometheus.yml` 마운트
- [ ] `[S]` Loki 컨테이너 구성 — 포트 3100
- [ ] `[S]` Nginx 컨테이너 구성 — 포트 80/443, `nginx.conf` 마운트
- [ ] `[S]` `podman-compose up -d` 실행
- [ ] `[S]` **[테스트]** Vitest: `podman-compose ps` 결과 파싱 — 6개 서비스 전체 `healthy` 상태 자동 검증

#### 5.2 PostgreSQL DB 스키마

- [ ] `[M]` 🔴 Drizzle ORM 패키지 설치 및 `drizzle.config.ts` 설정
- [ ] `[M]` 🔴 `orders` 테이블 스키마 정의

```typescript
// src/db/schema/orders.ts
export const orders = pgTable('orders', {
  id:            uuid('id').primaryKey().defaultRandom(),
  signalId:      varchar('signal_id', { length: 50 }).notNull(),
  stockCode:     varchar('stock_code', { length: 10 }).notNull(),
  orderType:     varchar('order_type', { length: 10 }).notNull(),  // MARKET / LIMIT
  action:        varchar('action', { length: 10 }).notNull(),      // BUY / SELL / CANCEL
  reqPrice:      numeric('req_price', { precision: 12, scale: 2 }),
  execPrice:     numeric('exec_price', { precision: 12, scale: 2 }),
  reqQty:        integer('req_qty').notNull(),
  execQty:       integer('exec_qty').default(0),
  status:        varchar('status', { length: 20 }).notNull(),      // PENDING/FILLED/PARTIAL/CANCELLED/FAILED
  brokerOrderId: varchar('broker_order_id', { length: 50 }),
  fee:           numeric('fee', { precision: 10, scale: 2 }),
  strategy:      varchar('strategy', { length: 50 }),
  sellReason:    varchar('sell_reason', { length: 50 }),
  createdAt:     timestamp('created_at', { withTimezone: true }).defaultNow(),
  filledAt:      timestamp('filled_at', { withTimezone: true }),
});
```

- [ ] `[M]` `portfolio_snapshots` 테이블 스키마 정의 (15분 주기 스냅샷)
- [ ] `[M]` `risk_events` 테이블 스키마 정의 (Circuit Breaker, 긴급청산 로그)
- [ ] `[M]` Drizzle 마이그레이션 파일 생성 (`drizzle-kit generate`) 및 적용 (`drizzle-kit migrate`)
- [ ] `[M]` **[테스트]** Vitest integration: `orders` / `portfolio_snapshots` / `risk_events` CRUD 통합 테스트
  - NOT NULL 제약 조건 위반 시 오류 반환 확인
  - UUID 자동 생성 확인
  - `status` 컬럼 허용값 외 삽입 시 오류 확인
- [ ] `[S]` DB 연결 테스트 스크립트 작성 (`src/scripts/test-db-connection.ts`)

#### 5.3 KIS API 모의투자 계정 연결 검증

- [ ] `[M]` 🔴 KIS API 인증 토큰 발급 스크립트 작성 (`src/scripts/test-kis-auth.ts`)
- [ ] `[M]` **[테스트]** KIS REST API 실제 호출 검증 (Mock 금지 — 모의 계정 실제 엔드포인트 사용)
  - 토큰 발급 성공 확인
  - 잔고 조회 (`GET /uapi/domestic-stock/v1/trading/inquire-balance`) 성공 확인
  - 응답 스키마가 예상 타입과 일치하는지 확인

#### 5.4 Valkey 연결 및 Stream 검증

- [ ] `[M]` 🔴 `ioredis` (또는 `iovalkey`) 패키지 설치 및 Valkey 연결 클래스 작성
- [ ] `[S]` Valkey 연결 헬스체크 스크립트 (`PING` → `PONG` 확인)
- [ ] `[M]` Valkey Stream `XADD` / `XREAD` / `XREADGROUP` 기본 동작 구현
  - `market-analysis` 스트림 생성 및 읽기
  - `news-signals` 스트림 생성 및 읽기
  - `stock-selection` 스트림 생성 및 읽기
  - `trading-orders` 스트림 생성 및 읽기
- [ ] `[M]` **[테스트]** Vitest integration: producer → consumer 왕복 메시지 통합 테스트 (실제 Valkey 인스턴스 사용)
  - `XADD`로 발행한 메시지를 `XREADGROUP`으로 consumer group에서 수신 확인
  - ACK 처리 후 pending 목록에서 제거 확인
- [ ] `[S]` Valkey `SET NX` 분산 락 기본 동작 구현
- [ ] `[S]` **[테스트]** Vitest: `SET NX` 동시 호출 시 1건만 성공함을 확인 (실제 Valkey 인스턴스)

#### 5.5 PM2 기본 구성

- [ ] `[M]` `ecosystem.config.js` 기본 구조 작성 (에이전트 5개 프로세스 정의)

```javascript
// ecosystem.config.js (기본 구조)
module.exports = {
  apps: [
    { name: 'agent1-market-analysis',  script: 'dist/agents/agent1/index.js', ... },
    { name: 'agent2-news-analysis',    script: 'dist/agents/agent2/index.js', ... },
    { name: 'agent3-stock-selection',  script: 'dist/agents/agent3/index.js', ... },
    { name: 'agent4-chart-analysis',   script: 'dist/agents/agent4/index.js', ... },
    { name: 'agent5-trade-execution',  script: 'dist/agents/agent5/index.js', ... },
  ],
};
```

- [ ] `[S]` **[테스트]** `pm2 start --no-daemon`으로 더미 프로세스 정상 기동 후 `pm2 list`로 `online` 상태 확인
- [ ] `[S]` PM2 시작 프로그램 등록 (`pm2 startup`) 확인
- [ ] `[S]` PM2 로그 경로 설정 (`~/.pm2/logs/`)

#### 5.6 시크릿 및 환경변수 관리

- [ ] `[S]` `.env` 스키마 파일 정의 (예: `src/config/env.ts` — Zod로 환경변수 파싱 및 검증)
- [ ] `[S]` 모의투자 / 실전 투자 환경 분리 (`KIS_MODE=paper | live` 환경변수)

### 완료 기준 (Definition of Done)

- [ ] `podman-compose ps` — 6개 서비스 모두 `running` 상태
- [ ] `psql smart_trade` 접속 후 `orders`, `portfolio_snapshots`, `risk_events` 테이블 존재 확인
- [ ] Valkey Stream `XADD` / `XREADGROUP` 통합 테스트 통과
- [ ] KIS 모의투자 API 잔고 조회 실제 호출 성공 확인
- [ ] `ecosystem.config.js` lint 통과
- [ ] 환경변수 로드 시 누락된 필수 키 있으면 즉시 프로세스 종료 확인
- [ ] **[Phase 1 완료 게이트]** Playwright MCP로 Grafana(`:3000`) 접속 → 기본 대시보드 렌더링 스크린샷 확인 (`tests/e2e/screenshots/phase-1/grafana-basic.png`)

---

## 6. Phase 2: 공통 코드 및 에이전트 뼈대 구현 (2주)

### 목표

5개 에이전트가 공유하는 TypeScript 타입 정의, Valkey Stream 클래스, BullMQ Rate Limiter, Circuit Breaker, 로깅, 알림 모듈을 구현하고, 각 에이전트의 프로세스 진입점을 준비한다.

### 선행 조건

- Phase 1 완료 (DB 스키마, Valkey Stream 검증)

### 프로젝트 디렉토리 구조

```
src/
├── shared/
│   ├── types/          # 에이전트 간 데이터 계약 타입
│   ├── valkey/         # Stream Producer / Consumer 클래스
│   ├── bullmq/         # Rate Limiter, Queue 설정
│   ├── circuit-breaker/ # Circuit Breaker 구현
│   ├── logger/         # Loki 연동 로거
│   └── notifier/       # Telegram, Discord, 이메일
├── agents/
│   ├── agent1-market-analysis/
│   ├── agent2-news-analysis/
│   ├── agent3-stock-selection/
│   ├── agent4-chart-analysis/
│   └── agent5-trade-execution/
├── db/
│   └── schema/
└── config/
```

### 태스크 목록

#### 6.1 공통 TypeScript 타입 정의

- [ ] `[L]` 🔴 `src/shared/types/market-analysis.types.ts` — `PreMarketAnalysis`, `IntraMarketAnalysis`, `PostMarketAnalysis` 인터페이스
- [ ] `[L]` 🔴 `src/shared/types/news.types.ts` — `NewsSignalPackage`, `NewsAnalysisResult` 인터페이스
- [ ] `[L]` 🔴 `src/shared/types/stock-selection.types.ts` — `StockSelectionResult`, `SelectedStock` 인터페이스
- [ ] `[L]` 🔴 `src/shared/types/trading.types.ts` — `TradingOrderMessage`, `SellReason` 타입
- [ ] `[M]` `src/shared/types/risk.types.ts` — `RiskLevel`, `CircuitBreakerState` 타입
- [ ] `[S]` `src/shared/types/index.ts` — 전체 타입 re-export
- [ ] `[S]` **[테스트]** `tsc --noEmit` 통과 확인, ESLint `@typescript-eslint/no-explicit-any` 규칙 위반 0건 확인

> **주의**: `any` 타입 사용 금지. 미확정 구조는 `unknown`으로 선언 후 타입 가드로 좁힌다.

#### 6.2 Valkey Stream Producer / Consumer 클래스

- [ ] `[L]` 🔴 `src/shared/valkey/stream-producer.ts` — 제네릭 `StreamProducer<T>` 클래스
  - `publish(streamName: string, payload: T): Promise<string>` 메서드
  - 직렬화는 `JSON.stringify`, 역직렬화 시 타입 가드 적용
- [ ] `[L]` 🔴 `src/shared/valkey/stream-consumer.ts` — `StreamConsumer<T>` 클래스
  - `XREADGROUP` 기반 consumer group 처리
  - ACK / NACK, Dead Letter Queue 처리 포함
- [ ] `[L]` **[테스트]** Vitest integration: `StreamProducer` → `StreamConsumer` 왕복 테스트 (실제 Valkey 인스턴스)
  - JSON 직렬화·역직렬화 무결성 확인
  - Consumer group ACK 처리 후 pending 목록 0건 확인
  - 잘못된 페이로드 수신 시 NACK 후 Dead Letter Queue 이동 확인
- [ ] `[M]` Valkey 연결 풀 싱글톤 (`src/shared/valkey/connection.ts`)
- [ ] `[M]` Stream 이름 상수 정의

```typescript
// src/shared/valkey/stream-names.ts
export const STREAMS = {
  MARKET_ANALYSIS:  'smart-trade:market-analysis',
  NEWS_SIGNALS:     'smart-trade:news-signals',
  STOCK_SELECTION:  'smart-trade:stock-selection',
  TRADING_ORDERS:   'smart-trade:trading-orders',
} as const;
```

#### 6.3 BullMQ Rate Limiter 설정

- [ ] `[M]` 🔴 Gemini API Rate Limiter 큐 설정 (`src/shared/bullmq/gemini-queue.ts`)
  - `max: 14` (15 RPM 대비 안전 마진), `duration: 60000` ms
  - 일일 1,500 RPD 추적 카운터 (Valkey에 저장)
- [ ] `[M]` **[테스트]** Vitest: 14개 job을 1분 내 순서대로 처리하고, 15번째 job이 1분 경과 후에만 처리됨을 `performance.now()` timing assertion으로 검증
- [ ] `[M]` 🔴 KIS API Rate Limiter 큐 설정 (`src/shared/bullmq/kis-queue.ts`)
  - 모의투자: `max: 4`, `duration: 1000` ms (5 TPS 대비 안전 마진)
  - 실전: `max: 18`, `duration: 1000` ms (20 TPS 대비 안전 마진)
- [ ] `[S]` BullMQ Worker 베이스 클래스 작성

#### 6.4 Circuit Breaker 구현

- [ ] `[L]` 🔴 `src/shared/circuit-breaker/circuit-breaker.ts`
  - 상태: `CLOSED → OPEN (연속 실패 3회) → HALF_OPEN (1분 후) → CLOSED`
  - 상태 변경 시 Valkey에 영속화 (프로세스 재시작 후에도 유지)
  - 상태 변경 시 Telegram + Discord 알림 발송
- [ ] `[M]` **[테스트]** Vitest unit: Circuit Breaker 상태 전이 전체 시나리오 검증
  - 연속 실패 3회 → `CLOSED` → `OPEN` 전환 확인
  - `OPEN` 상태에서 60,000ms 경과 후 → `HALF_OPEN` 전환 확인 (타이머 Mock)
  - `HALF_OPEN`에서 성공 1회 → `CLOSED` 복귀 확인
  - Valkey 영속화: 프로세스 재시작 후 상태 복원 확인 (실제 Valkey)
- [ ] `[M]` Circuit Breaker 상태 조회 API 엔드포인트 (Fastify)

#### 6.5 로깅 시스템

- [ ] `[M]` 🔴 `src/shared/logger/index.ts` — Pino + Loki transport 연동
  - 에이전트 이름을 `label`로 포함하여 Grafana에서 필터링 가능하도록
  - 로그 레벨: `debug` (개발) / `info` (운영)
- [ ] `[S]` **[테스트]** 테스트 로그 발송 후 Loki Push API (`http://localhost:3100/loki/api/v1/push`) 응답 200 확인
- [ ] `[S]` Grafana 대시보드에서 Loki 데이터소스 연결 확인

#### 6.6 알림 시스템

- [ ] `[M]` 🔴 `src/shared/notifier/telegram.ts` — node-telegram-bot-api 연동
  - 주문 체결, 손절, Circuit Breaker, 긴급청산, 일별 리포트 메시지 포맷
  - 텔레그램 봇 명령어 처리: `/status`, `/positions`, `/halt`, `/resume`, `/liquidate_all`, `/report today`
- [ ] `[M]` **[테스트]** 실제 Telegram 봇으로 테스트 메시지 발송 → 실제 채팅방에서 수신 확인 (Mock 금지)
- [ ] `[M]` 🔴 `src/shared/notifier/discord.ts` — Discord Webhook 연동
- [ ] `[M]` **[테스트]** 실제 Discord Webhook으로 테스트 메시지 발송 → 실제 채널에서 수신 확인 (Mock 금지)
- [ ] `[S]` `src/shared/notifier/email.ts` — 손절/Circuit Breaker/긴급청산/월별 리포트 이메일
- [ ] `[S]` `src/shared/notifier/index.ts` — 이벤트별 채널 라우팅

#### 6.7 에이전트 진입점 (뼈대)

- [ ] `[S]` `src/agents/agent1-market-analysis/index.ts` — node-cron 스케줄러 + Stream Producer 연결
- [ ] `[S]` `src/agents/agent2-news-analysis/index.ts` — Stream Consumer + BullMQ Worker 연결
- [ ] `[S]` `src/agents/agent3-stock-selection/index.ts` — Stream Consumer + Producer 연결
- [ ] `[S]` `src/agents/agent4-chart-analysis/index.ts` — Stream Consumer + Producer 연결
- [ ] `[S]` `src/agents/agent5-trade-execution/index.ts` — Stream Consumer + KIS API 연결
- [ ] `[S]` `pm2 start ecosystem.config.js` — 5개 프로세스 시작/종료 확인

### 완료 기준 (Definition of Done)

- [ ] `tsc --noEmit` 오류 0건
- [ ] ESLint `@typescript-eslint/no-explicit-any` 규칙 위반 0건
- [ ] BullMQ Rate Limiter timing 테스트 통과 — Gemini 15번째 job이 1분 내 처리되지 않음 확인
- [ ] Circuit Breaker 상태 전이 단위 테스트 통과 (CLOSED → OPEN → HALF_OPEN → CLOSED)
- [ ] Valkey Stream 통합 테스트 통과 — Producer가 발행한 메시지를 Consumer가 수신 확인
- [ ] Telegram + Discord 실제 테스트 메시지 수신 성공
- [ ] **[Phase 2 완료 게이트]** Playwright MCP로 Grafana Loki 패널에서 테스트 로그 조회 시각 확인 (`tests/e2e/screenshots/phase-2/grafana-loki-logs.png`)

---

## 7. Phase 3: 에이전트별 핵심 로직 구현 (6주)

### 목표

5개 에이전트의 핵심 비즈니스 로직을 구현한다. 의존 관계에 따라 팀원1, 팀원2를 먼저 구현하고, 이후 팀원3 → 팀원4 → 팀원5 순으로 진행한다.

### 선행 조건

- Phase 2 완료 (공통 타입, Stream 클래스, BullMQ, Circuit Breaker)

### 구현 순서 (의존성 기반)

```
[병렬 구현 가능]
팀원1 (시황 분석)  ←── 외부 데이터 API 의존
팀원2 (뉴스 분석)  ←── Gemini API + 외부 뉴스 소스 의존

    ↓ 팀원1 + 팀원2 출력 필요

팀원3 (종목 선정)  ←── 팀원1, 팀원2 완료 후

    ↓ 팀원3 출력 필요

팀원4 (차트 분석)  ←── 팀원3 완료 후

    ↓ 팀원4 출력 필요

팀원5 (매매 처리)  ←── 팀원4 완료 후 + KIS WebSocket 검증 완료 후
```

> **테스트 원칙**: 모든 구현 태스크는 바로 다음 줄의 `[테스트]` 태스크와 쌍을 이룬다. 테스트 통과 전에는 다음 구현 태스크로 진행하지 않는다.

---

### 7.1 팀원1 — 시황 분석 에이전트 (1.5주)

**담당 스트림**: `smart-trade:market-analysis` (Producer)

#### 장전 시황 분석 (PreMarketAnalysis)

- [ ] `[M]` 🔴 node-cron 스케줄 등록 (`07:50`, `08:00`, `08:30`)
- [ ] `[M]` 해외 지수 수집 모듈 (DOW, S&P500, NASDAQ, VIX) — Yahoo Finance API
- [ ] `[S]` **[테스트]** Vitest: Yahoo Finance API 실제 호출 성공 확인 (Mock 금지) — DOW/S&P500/NASDAQ/VIX 응답 필드 존재 확인
- [ ] `[M]` 아시아 선물 수집 모듈 (코스피200 야간선물, 닛케이, 항셍)
- [ ] `[M]` 환율 수집 모듈 (USD/KRW, JPY/KRW, EUR/KRW, DXY) — 한국은행 API
- [ ] `[S]` **[테스트]** Vitest: 한국은행 API 실제 호출 성공 확인 (Mock 금지) — USD/KRW 환율값 숫자형 응답 확인
- [ ] `[S]` 원자재 수집 모듈 (WTI, 금, 구리)
- [ ] `[S]` 채권 금리 수집 모듈 (미 10년물/2년물, 한국 국고채)
- [ ] `[M]` DART API 당일 공시 수집 모듈 (07:50 ~ 08:20 범위)
- [ ] `[S]` **[테스트]** Vitest: DART API 실제 호출 성공 확인 (Mock 금지) — 당일 공시 목록 배열 응답 확인
- [ ] `[L]` 🔴 `market_score` 계산 로직
  ```
  market_score = (해외지수 × 0.35) + (선물gap × 0.30) + (환율 × 0.15) + (섹터 × 0.10) + (뉴스 × 0.10)
  ```
- [ ] `[M]` **[테스트]** Vitest unit: `market_score` 경계값 단위 테스트
  - 모든 입력 최대값 → `+100` 출력 확인
  - 모든 입력 최소값 → `-100` 출력 확인
  - 입력 0 → `0` 출력 확인
  - 가중치 합산이 정확히 1.0임을 상수 검증으로 확인
- [ ] `[M]` `marketDirectionLabel` 분류 로직 (`STRONG_BULL | BULL | NEUTRAL | BEAR | STRONG_BEAR`)
- [ ] `[M]` `PreMarketAnalysis` JSON 직렬화 후 Valkey Stream `XADD`
- [ ] `[S]` **[테스트]** Vitest integration: `PreMarketAnalysis` JSON 발행 → consumer 측 수신 및 타입 가드 통과 확인 (실제 Valkey)
- [ ] `[S]` 08:45 이상 감지 시 Telegram 알림 발송

#### 장중 시황 분석 (IntraMarketAnalysis)

- [ ] `[M]` 🔴 5분 주기 cron (`*/5 9-15 * * 1-5`) 등록
- [ ] `[M]` KOSPI/KOSDAQ 지수 실시간 수집 (KIS API)
- [ ] `[M]` 외국인/기관 순매수 5분 집계
- [ ] `[M]` 프로그램 매매 차익/비차익 집계
- [ ] `[L]` 🔴 리스크 레벨 산출 로직
  ```
  risk_level = (VIX × 0.20) + (ADR역전 × 0.25) + (외국인순매도강도 × 0.25) + (베이시스음전 × 0.15) + (이상거래량종목수 × 0.15)
  → LOW / MEDIUM / HIGH / CRITICAL
  ```
- [ ] `[M]` **[테스트]** Vitest unit: 리스크 레벨 산출 경계값 테스트
  - 각 입력을 최대로 설정했을 때 `CRITICAL` 반환 확인
  - 가중치 합산 1.0 상수 검증
  - `LOW` / `MEDIUM` / `HIGH` / `CRITICAL` 각 임계값 경계 테스트
- [ ] `[M]` 이벤트 트리거 감지 (지수 ±2% 돌파, 외국인 1,000억 순매도)
- [ ] `[M]` `IntraMarketAnalysis` Stream 발행 (매 5분)

#### 장후 시황 분석 (PostMarketAnalysis)

- [ ] `[M]` 17:00 cron 등록
- [ ] `[M]` 기술적 지표 계산 (MA5/20/60/120, RSI, MACD, 볼린저밴드)
- [ ] `[M]` 섹터별 등락률 랭킹 산출
- [ ] `[L]` 익일 시장 예측 모델 (252거래일 데이터 기반 앙상블)
- [ ] `[M]` `PostMarketAnalysis` Stream 발행
- [ ] `[S]` **[테스트]** Vitest integration: `PostMarketAnalysis` JSON 발행 → consumer 측 수신 및 타입 가드 통과 확인 (실제 Valkey)

#### 팀원1 완료 기준

- [ ] PreMarket / IntraMarket / PostMarket 3종 보고서 자동 발행 확인
- [ ] 외부 API 실제 호출 테스트 전부 통과 (Yahoo Finance, 한국은행, DART)
- [ ] `market_score` 경계값 단위 테스트 통과
- [ ] Stream 발행 통합 테스트 통과

---

### 7.2 팀원2 — 뉴스 분석 에이전트 (1.5주)

**담당 스트림**: `smart-trade:news-signals` (Producer), `smart-trade:market-analysis` (Consumer 일부)

> **중요**: Gemini API 페이로드에 계좌번호, API 키 등 민감 정보를 절대 포함하지 않는다.

#### 뉴스 수집 파이프라인

- [ ] `[M]` 수집 소스별 수집 모듈 구현
  - DART 공시 API (신뢰도 가중치 1.0) — 5분 폴링 (장중)
  - 주요 경제지 RSS (0.8) — 네이버/다음 경제 API
  - 통신사 RSS (0.75) — 연합뉴스
  - 포털 금융 API (0.6)
- [ ] `[M]` 뉴스 중복 제거 — Valkey에 URL 해시 캐시 (`SET NX`, TTL 24시간)
- [ ] `[M]` **[테스트]** Vitest integration: 동일 URL을 두 번 수집 시도했을 때 두 번째가 무시됨 확인 (실제 Valkey 인스턴스)
- [ ] `[M]` 뉴스 수집 주기 스케줄러
  - 장중 09:00~15:30: 5분 주기
  - 프리마켓 08:00~09:00: 10분 주기
  - 장외 15:30~익일: 30분 주기

#### Gemini API 연동

- [ ] `[L]` 🔴 `src/agents/agent2-news-analysis/gemini-client.ts` — Gemini 2.0 Flash 클라이언트
  - BullMQ Rate Limiter 큐를 통해서만 호출 (직접 호출 금지)
  - 요청 페이로드 검사: 민감 정보 포함 여부 사전 검증 함수 구현
- [ ] `[M]` **[테스트]** Vitest: Gemini API 실제 호출 → `NewsAnalysisResult` 스키마 검증 (Mock 금지)
  - `newsScore` 필드가 `-100 ~ +100` 범위 내 숫자임을 확인
  - `urgentAlertType`이 `'SURGE' | 'CRASH' | null` 중 하나임을 확인
- [ ] `[M]` **[테스트]** Vitest unit: 페이로드 민감 정보 스캔 함수 검증
  - 계좌번호 패턴 문자열이 페이로드에 포함될 때 호출 거부 확인
  - API 키 패턴 문자열 포함 시 호출 거부 확인
  - 민감 정보 없는 정상 페이로드는 통과 확인
- [ ] `[M]` 뉴스 감성 분석 프롬프트 작성 (한국어 금융 특화)
- [ ] `[M]` 감성 분류 로직 (`STRONG_POSITIVE | POSITIVE | NEUTRAL | NEGATIVE | STRONG_NEGATIVE`)
- [ ] `[M]` 투자 의미 해석 프롬프트 (주요 뉴스만 호출)
- [ ] `[S]` 시장 총평 프롬프트 (1시간 1회)
- [ ] `[M]` 🔴 Gemini 한도 초과 시 키워드 기반 규칙 감성 분석 폴백 구현
  - 급등 트리거 키워드: `어닝 서프라이즈`, `대규모 계약`, `신약 승인`, `지수 편입` 등
  - 급락 트리거 키워드: `실적 쇼크`, `리콜`, `과징금`, `횡령`, `유상증자` 등
- [ ] `[M]` **[테스트]** Vitest unit: Gemini Rate Limiter 한도 초과 상황 시뮬레이션 → 키워드 폴백 분석기가 자동 호출됨 확인
  - 각 급등 트리거 키워드 입력 시 `POSITIVE` 이상 감성 반환 확인
  - 각 급락 트리거 키워드 입력 시 `NEGATIVE` 이하 감성 반환 확인

#### 급등락 트리거 감지

- [ ] `[M]` 🔴 `urgentAlertType: 'SURGE' | 'CRASH' | null` 감지 로직
- [ ] `[S]` 긴급 알림 — SURGE/CRASH 감지 시 즉시 Telegram 발송

#### 출력 및 전달

- [ ] `[M]` 🔴 종목별 `newsScore` (-100 ~ +100) 계산 로직
  - `newsScore < -30` → 당일 매매 제외 패널티 (-20점) 플래그 포함
- [ ] `[M]` **[테스트]** Vitest unit: `newsScore` 경계값 및 패널티 적용 검증
  - `newsScore = -31` 입력 시 패널티 플래그 `true` 반환 확인
  - `newsScore = -30` 입력 시 패널티 플래그 `false` 반환 확인 (경계값)
- [ ] `[M]` `NewsSignalPackage` JSON 조립 후 Valkey Stream `XADD`
- [ ] `[S]` **[테스트]** Vitest integration: `NewsSignalPackage` JSON 발행 → consumer 수신 및 타입 가드 통과 확인 (실제 Valkey)
- [ ] `[S]` Valkey Cache에 종목별 최신 newsScore 저장 (TTL 1시간)

#### 팀원2 완료 기준

- [ ] Gemini API 실제 호출 및 스키마 검증 테스트 통과
- [ ] 페이로드 민감 정보 스캔 함수 단위 테스트 통과
- [ ] Rate Limiter 폴백 동작 테스트 통과
- [ ] 뉴스 중복 제거 통합 테스트 통과

---

### 7.3 팀원3 — 종목 선정 에이전트 (1주)

**담당 스트림**: `smart-trade:market-analysis` (Consumer), `smart-trade:news-signals` (Consumer), `smart-trade:stock-selection` (Producer)

#### 블랙리스트 관리

- [ ] `[M]` 🔴 07:00 cron 등록 — 블랙리스트 일일 갱신
  - 관리종목, 거래정지, 상장폐지 심사 중 종목 (KRX API)
  - 공매도 잔고 비율 15% 초과 종목
  - 뉴스 분석에서 횡령/배임/수사 플래그 감지 종목
- [ ] `[M]` 블랙리스트 Valkey 캐시 저장 (TTL 24시간, 07:00 갱신)
- [ ] `[M]` **[테스트]** Vitest integration: 블랙리스트에 등록된 종목이 `StockSelectionResult`에서 반드시 제외됨 확인 (실제 Valkey)
  - KRX 관리종목 코드 삽입 후 선정 로직 실행 → 결과 목록에 해당 코드 없음 확인
- [ ] `[S]` 블랙리스트 갱신 완료 Telegram 알림

#### Hard Filter

- [ ] `[M]` 🔴 Hard Filter 로직 구현
  - 5일 평균 거래량 > 50만주
  - 코스피 시가총액 > 1,000억원 / 코스닥 > 500억원
  - ATR(14) / 현재가 < 8%
  - 주가 > 1,000원
- [ ] `[M]` **[테스트]** Vitest unit: Hard Filter 각 조건별 통과/차단 케이스 검증 (경계값 포함)
  - 5일 평균 거래량 정확히 500,000주 → 통과 확인 (경계값)
  - 5일 평균 거래량 499,999주 → 차단 확인 (경계값 미만)
  - ATR/현재가 정확히 8% → 차단 확인 (경계값)
  - 주가 1,000원 → 통과, 999원 → 차단 확인

#### 스코어링 시스템

- [ ] `[L]` 🔴 `TotalScore` 계산 로직
  ```
  TotalScore = (시황섹터 × 0.25) + (뉴스 × 0.20) + (기술적 × 0.25) + (수급 × 0.20) + (재무 × 0.10)
  ```
  - 각 카테고리 0~100점 정규화
  - `newsScore < -30` → TotalScore -20점 패널티 적용
- [ ] `[M]` **[테스트]** Vitest unit: `TotalScore` 계산 검증
  - 가중치 합산이 정확히 1.0임을 상수 검증
  - 모든 카테고리 100점 입력 → `TotalScore` 100점 출력 확인
  - `newsScore = -31` 입력 시 최종 점수에 -20 패널티 반영 확인
  - 각 카테고리 정규화 결과가 0~100 범위 내임을 검증
- [ ] `[M]` 섹터 분산 규칙 검증
  - 동일 섹터 최대 30%
  - 10종목 이상 선정 시 4개 이상 섹터 필수
- [ ] `[M]` **[테스트]** Vitest unit: 섹터 분산 규칙 자동 조정 검증
  - 동일 섹터 종목이 30% 초과하는 입력 → 자동으로 섹터 비중 조정 후 30% 이내임을 확인
- [ ] `[M]` 상위 N종목 선정 (투자 규모별: 3~5 / 5~10 / 10~20종목)

#### 출력 및 전달

- [ ] `[M]` 🔴 08:45 cron — `StockSelectionResult` JSON 조립 후 Stream `XADD`
- [ ] `[S]` **[테스트]** Vitest integration: `StockSelectionResult` 발행 → consumer 수신 및 타입 가드 통과 확인 (실제 Valkey)
- [ ] `[S]` 14:00 익일 예비 스크리닝 cron

#### 팀원3 완료 기준

- [ ] 블랙리스트 제외 통합 테스트 통과
- [ ] Hard Filter 경계값 단위 테스트 통과
- [ ] `TotalScore` 계산 및 패널티 단위 테스트 통과
- [ ] 섹터 분산 자동 조정 단위 테스트 통과

---

### 7.4 팀원4 — 차트 분석 에이전트 (1.5주)

**담당 스트림**: `smart-trade:stock-selection` (Consumer), `smart-trade:trading-orders` (Producer)

#### 기술적 지표 계산

- [ ] `[M]` 이동평균 계산 (SMA 5/20/60/120일, EMA 12/26일) — KIS API 일별/분별 OHLCV
- [ ] `[M]` RSI(14) 계산 및 과매수(>70)/과매도(<30) 판단
- [ ] `[M]` MACD(12, 26, 9) 계산 — 시그널 교차 감지
- [ ] `[M]` 볼린저밴드(20, 2) 계산 — 스퀴즈 감지
- [ ] `[M]` ATR(14) 계산 — 손절선 산출에 사용
- [ ] `[S]` 스토캐스틱(5/3/3) 계산
- [ ] `[M]` 피봇 포인트 및 피보나치 되돌림 자동 계산

#### 캔들 패턴 인식

- [ ] `[M]` 강세 반전 패턴 감지 (망치형, 강세 장악형, 샛별형)
- [ ] `[M]` 약세 반전 패턴 감지 (유성형, 약세 장악형, 저녁별형)

#### 매수 시그널 스코어링

- [ ] `[L]` 🔴 `BuySignalScore` 계산 로직 (0~100점)
  ```
  추세(30) + 모멘텀(25) + 패턴(20) + 거래량(15) + 지지선(10)
  ```
  - `≥75` → `STRONG` (전량 매수)
  - `55~74` → `NORMAL` (1차 분할 매수)
  - `35~54` → `WEAK` (대기)
  - `<35` → `NO_SIGNAL` (보류)
- [ ] `[M]` **[테스트]** Vitest unit: `BuySignalScore` 계산 경계값 단위 테스트
  - 추세/모멘텀/패턴/거래량/지지선 각 카테고리 최대값 → 합계 100 확인
  - 점수 75 → `STRONG`, 74 → `NORMAL` (경계값 분기 확인)
  - 점수 55 → `NORMAL`, 54 → `WEAK` (경계값 분기 확인)
  - 점수 35 → `WEAK`, 34 → `NO_SIGNAL` (경계값 분기 확인)

#### 매수/매도 기준 수립

- [ ] `[M]` 🔴 분할 매수 로직 (1차 50% / 2차 30% / 3차 20%)
  - 2차 진입 조건: 1차 매수가 대비 -3%
  - 3차 진입 조건: 1차 매수가 대비 -6%
  - 중단 조건: 1차 매수가 대비 -10% 초과
- [ ] `[M]` 손절선 계산 로직
  - 1순위: ATR 기반 (`매수가 - ATR × 1.5`)
  - 2순위: 주요 지지선 이탈 (`지지선 강도 7 이상 구간 ±0.5%`)
  - 3순위: 고정 손절 (매수가 기준 -7%)
- [ ] `[M]` 익절 기준 계산 (종목 유형별: 대형주 +3%/+5%/+8%, 중형주 +4%/+7%/+12% 등)
- [ ] `[M]` 🔴 트레일링 스탑 로직
  - 활성화: 수익률 +5% 도달
  - 작동: 최고가 × (1 - 0.03) = 트레일링 손절선
  - 매 100ms 모니터링 루프에서 갱신
- [ ] `[M]` **[테스트]** Vitest unit: 트레일링 스탑 시나리오 검증
  - 수익률 +5% 도달 시 트레일링 스탑 활성화 플래그 `true` 확인
  - 최고가 갱신 시 손절선이 `최고가 × 0.97`로 상향 갱신됨 확인
  - 현재가가 `최고가 × 0.97` 이하로 하락 시 `SELL` 신호 발생 확인

#### 시간 기반 청산 신호

- [ ] `[M]` 🔴 15:00 cron — 손실 포지션 정리 신호 (`SellReason: 'TIME_BASED_CLOSE'`)
- [ ] `[M]` 🔴 15:10 cron — 수익 미달 포지션 정리 신호
- [ ] `[M]` 🔴 15:20 cron — 전량 강제 청산 신호 (`SellReason: 'TIME_BASED_CLOSE'`)
- [ ] `[M]` **[테스트]** Vitest unit: 시간 기반 청산 신호 자동 생성 검증 (시간 Mock 사용)
  - 시각을 15:20으로 Mock 설정 → 보유 포지션 전량에 대한 `SELL` 신호 자동 생성 확인
  - `SellReason`이 `'TIME_BASED_CLOSE'`임을 확인

#### 출력 및 전달

- [ ] `[M]` 🔴 `TradingOrderMessage[]` 조립 후 Valkey Stream `XADD`
- [ ] `[S]` **[테스트]** Vitest integration: `TradingOrderMessage[]` 발행 → consumer 수신 및 타입 가드 통과 확인 (실제 Valkey)
- [ ] `[S]` 분석 결과 PostgreSQL 저장 (추후 백테스팅 활용)

#### 팀원4 완료 기준

- [ ] `BuySignalScore` 경계값 단위 테스트 전부 통과
- [ ] 트레일링 스탑 시나리오 단위 테스트 통과
- [ ] 시간 기반 청산 신호 자동 생성 테스트 통과 (시간 Mock)
- [ ] `TradingOrderMessage` Stream 통합 테스트 통과

---

### 7.5 팀원5 — 매매 처리 에이전트 (1.5주)

**담당 스트림**: `smart-trade:trading-orders` (Consumer)

> **주의**: KIS API WebSocket 연결은 팀원5 구현 전에 반드시 별도 검증 스크립트로 테스트해야 한다.

#### KIS API 연동

- [ ] `[M]` 🔴 KIS API 인증 토큰 관리 (`src/agents/agent5-trade-execution/kis-auth.ts`)
  - OAuth2 access token 발급 (만료 24시간)
  - 만료 30분 전 자동 갱신 cron
  - 모의투자 / 실전 엔드포인트 분리 (`KIS_MODE` 환경변수)
- [ ] `[L]` 🔴 KIS WebSocket 클라이언트 (`src/agents/agent5-trade-execution/kis-websocket.ts`)
  - 구독: `H0STCNT0` (체결가), `H0STASP0` (호가), `H0STCNI0` (내 주문 체결), `H0STCNI9` (모의투자)
  - HeartBeat: 20초 주기 Ping/Pong
  - 재연결: Exponential Backoff (1s → 2s → 4s → 최대 30s)
  - **30초 이상 단절 시 전체 거래 중단 + 알림**
- [ ] `[M]` **[테스트]** Vitest + ws 클라이언트: KIS WebSocket `H0STCNT0` 실시간 체결가 수신 확인 (모의 계정 실제 연결)
  - 연결 후 30초 이내 체결가 데이터 수신 확인
  - 수신 메시지 스키마가 예상 타입과 일치하는지 확인
- [ ] `[M]` **[테스트]** Vitest: WebSocket 강제 단절 후 Exponential Backoff 재연결 확인
  - 연결 끊기 → 1초 후 재연결 시도 → 2초 후 재연결 시도 → ... 순서 확인
  - 30초 이상 재연결 실패 시 거래 중단 플래그 `true`로 설정 확인
- [ ] `[L]` KIS REST API 주문 클라이언트
  - 주식 주문 (매수/매도): `POST /uapi/domestic-stock/v1/trading/order-cash`
  - 주문 취소: `POST /uapi/domestic-stock/v1/trading/order-rvsecncl`
  - 잔고 조회: `GET /uapi/domestic-stock/v1/trading/inquire-balance`
  - 미체결 조회: `GET /uapi/domestic-stock/v1/trading/inquire-psbl-rvsecncl`
- [ ] `[M]` **[테스트]** Vitest: 모의투자 API 실제 매수 주문 → 체결 확인 (KIS 모의 계정 실제 호출, Mock 금지)
  - 주문 후 `orders` 테이블에 `PENDING` 상태 레코드 삽입 확인
  - WebSocket `H0STCNI9` 체결 통보 수신 후 `FILLED` 상태 갱신 확인

#### 중복 주문 방지

- [ ] `[M]` 🔴 Valkey `SET NX` 분산 락 구현
  - 키: `lock:order:{stockCode}:{direction}` (예: `lock:order:005930:BUY`)
  - TTL: 30초
  - 락 획득 실패 시 주문 폐기 + 로그 기록
- [ ] `[M]` **[테스트]** Vitest integration: 동일 종목 동시 중복 주문 시도 시 1건만 처리, 나머지 차단 확인 (실제 Valkey)
  - 동일 `stockCode + direction` 조합으로 동시에 10개 주문 시도 → 정확히 1건만 처리됨 확인
- [ ] `[M]` `signal_id + stock_code + direction` 조합 멱등성 키 관리
- [ ] `[M]` 미체결 주문 캐시 (동일 방향 신규 주문 차단)

#### 주문 처리 로직

- [ ] `[M]` 주문 유형 선택 로직 (시장가 / 지정가)
  - 긴급 손절 / 장 마감 10분 이내 → 시장가
  - 스프레드 ≤ 0.1% → 지정가 (매도1호가 + 1틱)
  - 스프레드 > 0.5% → 시장가
- [ ] `[M]` 미체결 전환 정책
  - 30초 경과 → 현재가 기준 재정정 (1회)
  - 60초 경과 → 취소 후 시장가 재주문
- [ ] `[M]` 주문 수량 계산 (`calculateOrderQuantity`) — 수수료 0.015% 버퍼 포함
- [ ] `[M]` 주문 내역 PostgreSQL `orders` 테이블 저장 (PENDING → FILLED/CANCELLED/FAILED 상태 관리)

#### 실시간 모니터링

- [ ] `[L]` 🔴 손절/익절 감시 루프 (100ms 간격)
  - 고정 손절: `현재가 ≤ 평균단가 × (1 - 손절비율)`
  - 트레일링 스탑: `현재가 ≤ 최고가 × (1 - 트레일링%)`
  - 목표가 도달: `현재가 ≥ 목표가`
- [ ] `[M]` 15분 주기 포트폴리오 스냅샷 저장 (`portfolio_snapshots`)

#### Circuit Breaker 및 리스크 관리

- [ ] `[L]` 🔴 포트폴리오 손실 한도 감시 (하드코딩 필수)
  - `GREEN(-2%)` → 정상
  - `YELLOW(-4%)` → 신규 매수 50% 축소
  - `ORANGE(-6%)` → 신규 매수 전면 중단
  - `RED(-8%)` → 전체 포지션 50% 강제 청산
  - `BLACK(-10%)` → 전량 즉시 청산
- [ ] `[M]` **[테스트]** Vitest unit: `RISK_LEVELS` 상수가 환경변수로 오버라이드 불가함을 검증
  - `process.env`를 조작한 후 `RISK_LEVELS.RED.threshold` 값이 여전히 `-0.08`임을 확인
  - `process.env`를 조작한 후 `RISK_LEVELS.BLACK.threshold` 값이 여전히 `-0.10`임을 확인
- [ ] `[M]` **[테스트]** Vitest unit: 손실 한도 도달 시 강제 청산 자동 실행 검증
  - 포트폴리오 손실률을 `-8%`로 설정 → `FORCE_LIQUIDATE_50PCT` 액션 자동 트리거 확인
  - 포트폴리오 손실률을 `-10%`로 설정 → `FORCE_LIQUIDATE_ALL` 액션 자동 트리거 확인
- [ ] `[M]` 비정상 시장 감지
  - 종목 1분 변동폭 > ±5% → 해당 종목 주문 중단
  - KOSPI/KOSDAQ -3% 이상 급락 → 전체 매수 중단
  - WebSocket 수신 단절 > 30초 → 전체 거래 중단

#### 긴급 전량 청산

- [ ] `[L]` 🔴 긴급 청산 로직 (`src/agents/agent5-trade-execution/emergency-liquidation.ts`)
  ```
  1. 전체 미체결 주문 일괄 취소 (병렬)
  2. 보유 종목 전량 시장가 매도 (최대 10종목 동시)
  3. 체결 확인 (최대 3분 대기)
  4. 미체결 잔여분 재취소 후 시장가 재주문
  5. 완료 보고서 생성 + 관리자 알림
  ```
- [ ] `[M]` 🔴 **[테스트]** 긴급 청산 성능 테스트: 10종목 보유 상태에서 전량 시장가 매도 → `performance.now()` 기준 **3분(180,000ms) 이내 완료** assertion
  - 테스트는 KIS 모의 계정으로 실제 주문 실행
  - 총 소요 시간이 180,000ms 이하임을 `expect(elapsed).toBeLessThan(180_000)` 으로 검증

#### 일별 리포트

- [ ] `[M]` 17:00 cron — 일별 매매 리포트 생성
  - 총 거래 횟수, 실현 손익, 수익률, 평균 슬리피지, 평균 체결 지연
  - 종목별 손익, 전략별 성과, 리스크 지표
- [ ] `[S]` Telegram 및 이메일 발송

#### 팀원5 완료 기준

- [ ] KIS WebSocket 실시간 체결가 수신 테스트 통과 (모의 계정)
- [ ] WebSocket 재연결 Exponential Backoff 테스트 통과
- [ ] `SET NX` 중복 주문 차단 통합 테스트 통과 (실제 Valkey)
- [ ] `RISK_LEVELS` 하드코딩 값 오버라이드 불가 테스트 통과
- [ ] RED(-8%) / BLACK(-10%) 강제 청산 자동 실행 테스트 통과
- [ ] KIS 모의 주문 체결 E2E 테스트 통과
- [ ] 긴급 청산 성능 테스트 통과 (180,000ms 이내)

---

### 7.6 Phase 3 전체 완료 게이트

- [ ] 팀원1 ~ 팀원5 모든 완료 기준 체크리스트 통과
- [ ] **[Phase 3 완료 게이트]** Playwright MCP로 Grafana 대시보드에서 5개 에이전트 상태 패널이 모두 `GREEN`으로 표시되는지 시각 확인 (`tests/e2e/screenshots/phase-3/grafana-all-agents-green.png`)

---

## 8. Phase 4: 통합 테스트 및 모의투자 검증 (4주 이상)

### 목표

5개 에이전트의 전체 파이프라인 E2E 테스트를 완료하고, KIS API 모의투자 환경에서 **최소 1개월** 동안 실제 시장 조건으로 운영 안정성과 매매 성과를 검증한다.

### 선행 조건

- Phase 3 완료 (5개 에이전트 핵심 로직 구현)
- KIS API 모의투자 계정 활성화
- `KIS_MODE=paper` 환경변수 설정 확인

### 태스크 목록

#### 8.1 전체 파이프라인 E2E 테스트

- [ ] `[L]` 🔴 전체 파이프라인 시나리오 테스트 스크립트 작성
  - 07:00 블랙리스트 갱신 → 08:30 장전 보고서 → 08:45 종목 선정 → 09:00 매매 실행 흐름
  - 15:20 강제 청산 → 17:00 일별 리포트 생성 흐름
- [ ] `[L]` **[테스트]** Playwright MCP (`tests/e2e/grafana-phase4.spec.ts`): Grafana에서 파이프라인 각 단계별 데이터 흐름 패널 시각 확인
  - `market-analysis` Stream 처리 지연 패널 데이터 정상 표시 확인
  - `trading-orders` Stream 처리 지연 패널 데이터 정상 표시 확인
  - 에이전트 상태 패널 5개 모두 `GREEN` 확인
- [ ] `[M]` 에이전트 간 Valkey Stream 메시지 유실 없음 확인
- [ ] `[M]` 각 에이전트 프로세스 비정상 종료 후 PM2 자동 재시작 및 재처리 확인
- [ ] `[M]` Podman 컨테이너 재시작 후 전체 파이프라인 정상 복구 확인

#### 8.2 운영 타임라인 검증

| 시각 | 검증 항목 | 담당 |
|------|----------|------|
| 07:00 | 팀원3 블랙리스트 갱신 완료 + Telegram 알림 | 팀원3 |
| 08:30 | 팀원1 PreMarketAnalysis Stream 발행 | 팀원1 |
| 08:45 | 팀원3 StockSelectionResult Stream 발행 | 팀원3 |
| 09:00 | 팀원4 TradingOrderMessage Stream 발행, 팀원5 주문 실행 | 팀원4, 팀원5 |
| 09:05~15:20 | IntraMarketAnalysis 5분 주기 발행 확인 | 팀원1 |
| 15:20 | 강제 청산 신호 발행 및 청산 실행 확인 | 팀원4, 팀원5 |
| 15:25 | 미체결 주문 전량 취소 확인 | 팀원5 |
| 17:00 | PostMarketAnalysis + 일별 리포트 생성 | 팀원1, 팀원5 |

- [ ] `[M]` **[테스트]** Vitest: node-cron 스케줄 단위 테스트 — 각 시각의 cron 표현식이 올바른 시각에 트리거됨을 시간 Mock으로 검증
- [ ] `[M]` **[테스트]** Vitest: 운영 타임라인 전체 흐름 시뮬레이션 (시간 Mock 활용)
  - 07:00 Mock → 블랙리스트 갱신 함수 호출 확인
  - 15:20 Mock → 전량 청산 신호 생성 확인

#### 8.3 성능 및 안정성 검증

- [ ] `[M]` 🔴 주문 신호 → 체결 지연 측정 — **1초 이내** 달성 확인
- [ ] `[M]` 🔴 뉴스 수집 → 분석 지연 측정 — **3분 이내** 달성 확인
- [ ] `[M]` 🔴 WebSocket 가동률 측정 — **99.5% 이상** 달성 확인
- [ ] `[M]` 🔴 **[테스트]** Vitest performance: `performance.now()` 기준 긴급 청산 **180,000ms 이내** 완료 assertion (10종목 기준, KIS 모의 계정 실제 실행)
- [ ] `[M]` Gemini API 일일 호출 수 모니터링 (1,500 RPD 한도 내 유지)
- [ ] `[S]` 메모리 사용량 측정 (에이전트 5개 합계 ~1.0 GB 이내)

#### 8.4 리스크 한도 검증 (회귀 테스트 — CI 포함)

- [ ] `[M]` 🔴 **[테스트]** Vitest (CI 필수): 손실 한도 하드코딩 회귀 테스트
  - `RISK_LEVELS.RED.threshold === -0.08` 상수 검증 (환경변수 오버라이드 시도 후에도 불변)
  - `RISK_LEVELS.BLACK.threshold === -0.10` 상수 검증
- [ ] `[M]` 🔴 **[테스트]** Vitest: 손실 한도 시나리오 테스트
  - RED -8% 도달 시 → 전체 포지션 50% 강제 청산 자동 실행 확인
  - BLACK -10% 도달 시 → 전량 즉시 청산 자동 실행 확인
- [ ] `[M]` Circuit Breaker CLOSED → OPEN → HALF_OPEN → CLOSED 전체 시나리오 검증
- [ ] `[M]` Valkey `SET NX` 분산 락 — 동시 중복 주문 시도 시 1건만 체결 확인

#### 8.5 모의투자 운영 (최소 4주)

- [ ] `[L]` 🔴 모의투자 1주차: 파이프라인 안정화, 오류 수정
- [ ] `[L]` 🔴 모의투자 2주차: 스코어링 파라미터 튜닝
- [ ] `[L]` 🔴 모의투자 3주차: 리스크 관리 검증
- [ ] `[L]` 🔴 모의투자 4주차+: 성과 측정 및 실전 전환 판단
  - 주간 매매 승률 55% 이상 달성 여부
  - MDD -15% 이하 유지 여부
  - Circuit Breaker 발동 횟수 월 1회 이하 여부
- [ ] `[M]` **[테스트]** Playwright MCP: 모의투자 성과 Grafana 대시보드(MDD, 승률, 수익률 패널) 스크린샷 수집 (`tests/e2e/screenshots/phase-4/`)

#### 8.6 모니터링 대시보드

- [ ] `[L]` Grafana 대시보드 구성
  - 에이전트별 프로세스 상태 패널
  - 실시간 포트폴리오 손익 패널
  - Valkey Stream 처리 지연 패널
  - Gemini API 호출 수 / 남은 한도 패널
  - Circuit Breaker 상태 패널
  - WebSocket 연결 상태 패널
- [ ] `[M]` Prometheus 메트릭 수집 설정 (에이전트별 커스텀 메트릭)
- [ ] `[S]` Loki 로그 패널 (에이전트별 필터)
- [ ] `[M]` Grafana 알림 규칙 설정 (WebSocket 단절, Circuit Breaker 발동)

### 완료 기준 (Definition of Done)

- [ ] 4주 이상 무중단 모의투자 운영 완료
- [ ] 운영 타임라인 8개 체크포인트 모두 자동 동작 확인
- [ ] 주요 KPI 3개 이상 달성 (승률 55%+, MDD -15%-, 주문 지연 1초-)
- [ ] 실전 전환 Go/No-Go 리뷰 완료
- [ ] **[Phase 4 완료 게이트]** Playwright MCP로 전체 Grafana 대시보드 패널 `GREEN` 상태 스크린샷 확보 (`tests/e2e/screenshots/phase-4/grafana-final-green.png`), 빈 패널 0개 확인

---

## 9. Phase 5: 실전 전환 및 운영 안정화 (2주)

### 목표

모의투자 검증 완료 후 실전 계좌로 전환하고, 소액부터 단계적으로 자금을 투입하며 운영 매뉴얼과 장애 대응 런북을 완비한다.

### 선행 조건

- Phase 4 완료 (4주+ 모의투자 검증, Go/No-Go 리뷰 승인)

### 태스크 목록

#### 9.1 실전 계좌 전환

- [ ] `[M]` 🔴 KIS Developers 실전 계좌 API 키 발급 및 IP 화이트리스트 등록
- [ ] `[M]` 🔴 `KIS_MODE=live` 환경변수 전환 — 엔드포인트 변경 확인
- [ ] `[M]` 실전 API Rate Limit 재확인 (20 TPS) 및 BullMQ 설정 조정
- [ ] `[M]` **[테스트]** 실전 KIS API 토큰 발급 → 잔고 조회 실제 호출 확인 (주문 실행 전 반드시 검증 선행)
  - 응답 스키마가 모의 계정과 동일한지 확인
  - 인증 토큰 만료 시간이 24시간임을 확인
- [ ] `[S]` 소액 (총 투자금의 10%) 테스트 주문 1건 실행 → 체결 확인

#### 9.2 단계적 자금 투입 계획

| 단계 | 투자 비중 | 조건 |
|------|---------|------|
| 1단계 | 총 투자금의 10% | 실전 전환 직후 1주 |
| 2단계 | 총 투자금의 30% | 1주 정상 운영 후 |
| 3단계 | 총 투자금의 60% | 2주 정상 운영 후 |
| 4단계 | 총 투자금의 100% | 1개월 정상 운영 후 |

#### 9.3 운영 문서 작성

- [ ] `[M]` 운영 매뉴얼 작성 (`docs/operations-manual.md`)
  - 일일 운영 체크리스트
  - PM2 프로세스 관리 명령어
  - Podman 컨테이너 관리 명령어
  - 환경변수 변경 절차
- [ ] `[M]` 장애 대응 런북 작성 (`docs/incident-runbook.md`)
  - WebSocket 단절 대응 절차
  - KIS API 인증 만료 대응 절차
  - Circuit Breaker 발동 시 대응 절차
  - 긴급 수동 청산 절차
  - PostgreSQL/Valkey 장애 대응 절차
- [ ] `[S]` 텔레그램 봇 명령어 사용 가이드

#### 9.4 Grafana 대시보드 완성 및 검증

- [ ] `[M]` 실전 운영 기준 Grafana 대시보드 최종 구성 (모의투자 대비 임계값 조정)
- [ ] `[M]` **[테스트]** Playwright MCP: 전체 Grafana 대시보드 패널 정상 렌더링 스크린샷 확보 (`tests/e2e/screenshots/phase-5/grafana-live-dashboard.png`), 빈 패널 0개 확인
- [ ] `[M]` **[테스트]** Telegram / Discord / 이메일 각 채널로 테스트 알림 발송 → 실제 수신 확인 (3개 채널 전부)

#### 9.5 최종 점검

- [ ] `[S]` 바이러스 백신 예외 등록 확인 (프로젝트 폴더, Node.js)
- [ ] `[S]` PM2 시작 프로그램 등록 확인 (`pm2 startup`)
- [ ] `[S]` UPS(무정전전원장치) 구비 확인
- [ ] `[S]` 월별 성과 리포트 자동 생성 스케줄 확인

### 완료 기준 (Definition of Done)

- [ ] 실전 KIS API 잔고 조회 실제 호출 성공 확인
- [ ] 실전 계좌 소액 테스트 주문 → 체결 확인
- [ ] 운영 매뉴얼 및 장애 런북 문서화 완료
- [ ] Telegram / Discord / 이메일 알림 실제 수신 확인
- [ ] **[Phase 5 완료 게이트]** Playwright MCP로 실전 Grafana 대시보드 전체 패널 정상 스크린샷 확보
- [ ] 1주 이상 실전 운영 후 이상 없음 확인

---

## 10. 에이전트 간 데이터 계약

### Valkey Stream 구조

| 스트림 이름 | Producer | Consumer | 발행 주기 |
|------------|----------|----------|---------|
| `smart-trade:market-analysis` | 팀원1 | 팀원3 | 08:30 (장전), 5분 (장중), 17:00 (장후) |
| `smart-trade:news-signals` | 팀원2 | 팀원3 | 5분 (장중), 상시 |
| `smart-trade:stock-selection` | 팀원3 | 팀원4 | 08:45, 이벤트 기반 |
| `smart-trade:trading-orders` | 팀원4 | 팀원5 | 09:00~15:20, 이벤트 기반 |

### 핵심 TypeScript 인터페이스

```typescript
// 팀원1 출력 (팀원3 소비)
interface PreMarketAnalysis {
  timestamp: string;
  sessionType: 'PRE_MARKET';
  marketDirectionScore: number;  // -100 ~ +100
  marketDirectionLabel: 'STRONG_BULL' | 'BULL' | 'NEUTRAL' | 'BEAR' | 'STRONG_BEAR';
  sectorScores: {
    semiconductor: number; battery: number; energy: number;
    finance: number; bio: number; consumer: number;
  };
  tradingRecommendations: {
    suggestedApproach: 'AGGRESSIVE' | 'MODERATE' | 'CONSERVATIVE' | 'HOLD';
    keyRisks: string[];
    watchSectors: string[];
  };
}

// 팀원1 장중 출력 (팀원5 리스크 판단 참조)
interface IntraMarketAnalysis {
  timestamp: string;
  sessionType: 'INTRA_MARKET';
  riskIndicators: {
    currentRiskLevel: 'LOW' | 'MEDIUM' | 'HIGH' | 'CRITICAL';
    riskScore: number;
  };
  tradingSignals: {
    recommendedAction: 'BUY' | 'HOLD' | 'REDUCE' | 'SELL';
  };
}

// 팀원2 출력 (팀원3 소비)
interface NewsSignalPackage {
  generatedAt: Date;
  stockNewsScores: {
    [stockCode: string]: {
      newsScore: number;           // -100 ~ +100
      hasUrgentAlert: boolean;
      urgentAlertType: 'SURGE' | 'CRASH' | null;
      topKeywords: string[];
    };
  };
  marketOverview: {
    overallSentiment: number;      // -1.0 ~ 1.0
    dominantThemes: string[];
    llmSummary: string;
  };
}

// 팀원4 → 팀원5 전달 단위
interface TradingOrderMessage {
  messageId: string;
  messageType: 'BUY_SIGNAL' | 'SELL_SIGNAL' | 'CANCEL' | 'UPDATE';
  priority: 'HIGH' | 'NORMAL' | 'LOW';
  timestamp: string;
  expiresAt: string;
  stock: {
    code: string;
    name: string;
    market: 'KOSPI' | 'KOSDAQ';
    currentPrice: number;
  };
  order: {
    side: 'BUY' | 'SELL';
    orderType: 'LIMIT' | 'MARKET' | 'CONDITIONAL';
    quantity: number;
    price: number;
    buy?: {
      signalScore: number;
      signalLevel: 'STRONG' | 'NORMAL' | 'WEAK';
      splitOrder: boolean;
      splitStage: 1 | 2 | 3;
      stopLossPrice: number;
      takeProfitPrices: number[];
      trailingStopConfig: { activatePrice: number; trailPercent: number };
    };
    sell?: {
      sellReason: SellReason;
      originalBuyPrice: number;
      profitLossRate: number;
    };
  };
}

type SellReason =
  | 'TAKE_PROFIT_1' | 'TAKE_PROFIT_2' | 'TAKE_PROFIT_FULL'
  | 'STOP_LOSS_FIXED' | 'STOP_LOSS_ATR' | 'STOP_LOSS_SUPPORT'
  | 'TRAILING_STOP' | 'TIME_BASED_CLOSE' | 'PORTFOLIO_RISK_LIMIT'
  | 'BEARISH_SIGNAL' | 'MANUAL_OVERRIDE';
```

---

## 11. 마일스톤 체크리스트

### M0 — 개발 환경 완비 (Phase 0 완료)

- [ ] WSL2 + Podman + Node.js 22 + PM2 설치 완료
- [ ] KIS API 모의투자 키 발급 완료
- [ ] Gemini API 키 발급 완료
- [ ] `.env` 파일 구성 완료 (Git 제외 확인)
- [ ] Playwright MCP 설치 및 `tests/e2e/` 디렉토리 구조 초기화 완료

### M1 — 인프라 가동 (Phase 1 완료)

- [ ] Podman Compose 6개 서비스 모두 실행
- [ ] PostgreSQL 3개 테이블 마이그레이션 완료 + CRUD 통합 테스트 통과
- [ ] Valkey Stream 기본 동작 검증 + producer/consumer 왕복 테스트 통과
- [ ] KIS 모의 계정 잔고 조회 실제 호출 성공
- [ ] Playwright MCP: Grafana(`:3000`) 기본 대시보드 렌더링 스크린샷 확보

### M2 — 공통 코드 완비 (Phase 2 완료)

- [ ] 에이전트 간 TypeScript 타입 계약 완성 (`any` 타입 0건)
- [ ] Valkey Stream Producer/Consumer 클래스 완성 + 통합 테스트 통과
- [ ] Gemini BullMQ Rate Limiter timing 테스트 통과
- [ ] Circuit Breaker 상태 전이 테스트 통과 (CLOSED → OPEN → HALF_OPEN → CLOSED)
- [ ] Telegram/Discord 실제 메시지 수신 성공
- [ ] Playwright MCP: Grafana Loki 패널 테스트 로그 조회 시각 확인

### M3 — 에이전트 구현 완료 (Phase 3 완료)

- [ ] 팀원1: PreMarket/IntraMarket/PostMarket 3종 보고서 자동 발행 + 각 외부 API 실제 호출 테스트 통과
- [ ] 팀원2: 뉴스 수집 + Gemini 감성 분석 + 키워드 폴백 정상 동작 + 페이로드 민감 정보 스캔 테스트 통과
- [ ] 팀원3: 07:00 블랙리스트 갱신 + 08:45 종목 선정 자동 실행 + TotalScore 단위 테스트 통과
- [ ] 팀원4: BuySignalScore 경계값 테스트 통과 + 15:20 강제 청산 신호 발행 테스트 통과
- [ ] 팀원5: KIS API 모의 주문 체결 + 손실 한도 하드코딩 검증 + 긴급청산 180,000ms 이내
- [ ] Playwright MCP: 5개 에이전트 상태 패널 전부 `GREEN` 스크린샷 확보

### M4 — 모의투자 검증 완료 (Phase 4 완료)

- [ ] 4주 이상 모의투자 무중단 운영
- [ ] 운영 타임라인 자동화 8개 체크포인트 통과
- [ ] 긴급 청산 180,000ms 이내 확인
- [ ] RISK_LEVELS 하드코딩 회귀 테스트 CI 통과
- [ ] Grafana 모니터링 대시보드 완성
- [ ] 실전 전환 Go/No-Go 리뷰 승인
- [ ] Playwright MCP: 전체 대시보드 패널 `GREEN` 스크린샷 확보

### M5 — 실전 운영 시작 (Phase 5 완료)

- [ ] KIS API 실전 계좌 연결 및 잔고 조회 실제 호출 성공
- [ ] 실전 소액 테스트 주문 체결 성공
- [ ] Telegram / Discord / 이메일 실제 수신 확인 (3채널)
- [ ] 운영 매뉴얼 + 장애 런북 완성
- [ ] Playwright MCP: 실전 Grafana 대시보드 전체 패널 스크린샷 확보
- [ ] 단계적 자금 투입 1단계 시작

---

## 12. 긴급 리스크 대응 계획

### 시나리오별 대응

| 시나리오 | 즉각 조치 | 복구 절차 |
|---------|---------|---------|
| KIS API 인증 토큰 만료 | 자동 갱신 실패 시 Telegram 알림 → 수동 토큰 재발급 | `kis-auth.ts` 재실행 |
| WebSocket 30초 이상 단절 | 전체 거래 자동 중단 + Telegram 알림 | Exponential Backoff 재연결, 미복구 시 수동 재시작 |
| Circuit Breaker OPEN | 신규 매수 금지 + 알림 | 다음 거래일 00:00 자동 복귀 |
| BLACK 리스크 레벨 도달 | 전량 즉시 청산 자동 실행 + 이메일 알림 | 청산 완료 확인 후 원인 분석 |
| Gemini API 한도 소진 | 키워드 폴백 자동 전환 | 익일 00:00 자동 복귀 |
| PostgreSQL 장애 | 에이전트 안전 종료 + 알림 | Podman 컨테이너 재시작 |
| Valkey 장애 | 전체 거래 중단 + 알림 | Podman 컨테이너 재시작 |
| 긴급 수동 청산 | 텔레그램 `/liquidate_all` 명령 (2단계 확인) | 체결 확인 후 PM2 중지 |

### 수동 운영 전환 절차

```bash
# 1. 신규 매수 중단
/halt  (텔레그램 봇 명령)

# 2. 긴급 전량 청산 (2단계 확인 필요)
/liquidate_all

# 3. 모든 에이전트 중지
pm2 stop all

# 4. 원인 분석 후 재시작
pm2 start ecosystem.config.js
```

---

## 13. 개발 가이드라인 및 코딩 표준

### TypeScript 필수 규칙

```
1. any 타입 절대 금지
   - 대안: unknown + 타입 가드, 제네릭, 구체적 인터페이스
   - ESLint 규칙: @typescript-eslint/no-explicit-any: error

2. 타입 가드 함수 필수 (외부 API 응답, Stream 메시지 역직렬화)
   function isPreMarketAnalysis(v: unknown): v is PreMarketAnalysis { ... }

3. 인터페이스 우선 (type alias는 유니온/인터섹션에만)

4. 환경변수는 Zod로 파싱 — 누락 시 즉시 프로세스 종료
   const env = z.object({ KIS_APP_KEY: z.string().min(1) }).parse(process.env);
```

### 보안 필수 규칙

```
1. .env 파일은 절대 Git에 커밋하지 않는다
2. Gemini API 호출 페이로드에 민감 정보 포함 금지
   - 계좌번호, API 키, 실명, 주민번호 포함 여부를 호출 전 검사 함수로 검증
3. 로그에 API 키, 토큰, 계좌번호 출력 금지
4. 손실 한도는 코드에 하드코딩 (환경변수/설정 파일 금지)
```

### 에러 처리 원칙

```typescript
// 외부 API 호출은 반드시 try-catch + 구체적 에러 타입
try {
  const result = await kisApi.placeOrder(order);
} catch (error) {
  if (error instanceof KisApiError) {
    logger.error({ error, order }, 'KIS API 주문 실패');
    await notifier.telegram('주문 실패: ' + error.message);
  }
  throw error; // 상위로 전파하여 Circuit Breaker가 감지
}
```

### 코드 품질 자동화

```bash
# package.json scripts
"lint":      "eslint src --ext .ts --max-warnings 0",
"typecheck": "tsc --noEmit",
"test":      "vitest run",
"build":     "tsc",
"precommit": "npm run typecheck && npm run lint && npm run test"
```

### 운영 타임라인 상수 (변경 시 전체 검색 필요)

```typescript
// src/config/schedule.ts
export const SCHEDULE = {
  BLACKLIST_UPDATE:       '0 7 * * 1-5',       // 07:00 평일
  PRE_MARKET_DATA_START:  '50 7 * * 1-5',      // 07:50
  PRE_MARKET_REPORT:      '30 8 * * 1-5',      // 08:30
  STOCK_SELECTION:        '45 8 * * 1-5',      // 08:45
  MARKET_OPEN:            '0 9 * * 1-5',       // 09:00
  INTRA_MARKET:           '*/5 9-15 * * 1-5',  // 5분 주기
  LOSS_CLOSE:             '0 15 * * 1-5',      // 15:00
  PARTIAL_CLOSE:          '10 15 * * 1-5',     // 15:10
  FORCE_CLOSE:            '20 15 * * 1-5',     // 15:20 🔴 강제청산
  CANCEL_PENDING:         '25 15 * * 1-5',     // 15:25
  POST_MARKET_REPORT:     '0 17 * * 1-5',      // 17:00
} as const;
```

---

## 14. 테스트 전략 및 도구

### 테스트 실행 원칙

모든 API 연동 및 비즈니스 로직 구현 후 **즉시** 해당 테스트를 실행한다. 테스트 통과 전에는 다음 구현 태스크로 진행하지 않는다.

```
구현 태스크 → [즉시] 테스트 실행 → 통과 확인 → 다음 태스크
                    ↑
            테스트 실패 시 현재 태스크로 복귀 (다음 진행 불가)
```

### 테스트 도구 매핑

| 대상 | 도구 | 비고 |
|------|------|------|
| API 연동 (KIS REST/WebSocket, Gemini, DART, 한국은행) | Vitest + 실제 API (모의 계정) | Mock 금지 |
| 비즈니스 로직 (스코어링, 손절, 리스크 레벨) | Vitest unit test | 경계값·엣지케이스 필수 |
| Valkey Stream / BullMQ 연동 | Vitest integration test | 실제 Valkey 인스턴스 사용 |
| WebSocket (KIS H0STCNT0 등) | Vitest + ws 클라이언트 | 재연결·단절 시나리오 포함 |
| Grafana 대시보드 / 웹 UI | Playwright MCP | 화면 렌더링·패널 데이터 시각 확인 |
| 전체 파이프라인 E2E | Playwright MCP | Grafana 브라우저 시각 확인 |

### Playwright MCP 활용 규칙

- Grafana(`:3000`) 대시보드 패널의 데이터 정상 표시를 스크린샷으로 확인한다
- 각 Phase 완료 게이트에서 반드시 Playwright MCP 시각 확인을 수행한다
- E2E 테스트 파일은 `tests/e2e/*.spec.ts`에 저장한다
- Phase별 스크린샷은 `tests/e2e/screenshots/phase-N/`에 보관한다

### 테스트 디렉토리 구조

```
tests/
├── unit/              # Vitest 단위 테스트
│   ├── agent1/
│   ├── agent2/
│   ├── agent3/
│   ├── agent4/
│   └── agent5/
├── integration/       # Vitest 통합 테스트 (실제 Valkey, PostgreSQL)
│   ├── valkey-stream/
│   ├── bullmq/
│   └── db/
└── e2e/               # Playwright MCP E2E 테스트
    ├── grafana-phase1.spec.ts
    ├── grafana-phase2.spec.ts
    ├── grafana-phase3.spec.ts
    ├── grafana-phase4.spec.ts
    └── screenshots/
        ├── phase-1/
        ├── phase-2/
        ├── phase-3/
        ├── phase-4/
        └── phase-5/
```

### 핵심 테스트 항목 (CI 필수 포함)

| 테스트 | 도구 | CI 포함 |
|--------|------|---------|
| TypeScript `any` 타입 0건 | ESLint + tsc | yes |
| Gemini 페이로드 민감 정보 스캔 | Vitest unit | yes |
| RISK_LEVELS 하드코딩 값 오버라이드 불가 | Vitest unit | yes |
| Valkey SET NX 중복 주문 차단 | Vitest integration | yes |
| Circuit Breaker 상태 전이 전체 시나리오 | Vitest unit | yes |
| 긴급 청산 3분(180,000ms) 이내 완료 | Vitest performance | yes |
| Grafana 대시보드 패널 렌더링 | Playwright MCP | Phase 완료 시 |

---

*이 로드맵은 살아있는 문서입니다. 각 Phase 완료 후 실제 소요 기간과 발견된 이슈를 반영하여 업데이트하세요.*

*작성일: 2026-05-10 | 기준 문서: 주식_자동매매_서비스_기획안.md, trade-plan/ 에이전트별 스펙*
