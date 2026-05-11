# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

---

## 프로젝트 개요

한국 주식시장(코스피/코스닥) 자동매매 시스템. 5개의 전문 에이전트가 순차적으로 협업하는 파이프라인 구조이며, **현재는 기획 단계**다. 구현 코드는 아직 없고, `trade-plan/` 폴더의 마크다운 파일들이 설계 스펙 역할을 한다.

---

## 기술 스택 (구현 예정)

### 공통 인프라
- **메시지 브로커**: Valkey 8 Streams (Redis OSS fork, Apache 2.0) — 에이전트 간 유일한 통신 채널
- **DB**: PostgreSQL 16 + Drizzle ORM (Node.js) / asyncpg (Python)
- **캐시/분산 락**: Valkey 8
- **LLM**: Google Gemini API (Gemini 2.0 Flash, 무료 티어)
- **알림**: node-telegram-bot-api + Discord Webhook
- **인프라**: Podman + Podman Compose (WSL2 필요), PM2 (Node.js·Python 에이전트 통합 관리)
- **브로커 API**: KIS Developers REST API + WebSocket

### Node.js 에이전트 (팀원2·3·5)
- **런타임**: Node.js 22 + TypeScript (strict)
- **웹 프레임워크**: Fastify
- **작업 큐**: BullMQ (Valkey 기반) — Gemini API Rate Limit, KIS API TPS 제어
- **스케줄러**: node-cron
- **Valkey 클라이언트**: iovalkey

### Python 에이전트 (팀원1·4)
- **런타임**: Python 3.12
- **웹 프레임워크**: FastAPI + uvicorn
- **기술적 지표**: pandas-ta (130개+ 지표, 캔들 패턴 61개 내장, TA-Lib 대비 Windows 설치 단순)
- **데이터 처리**: pandas + numpy
- **ML 예측 모델**: scikit-learn (팀원1 익일 방향 앙상블)
- **Valkey 클라이언트**: valkey-py
- **타입 검사**: mypy (strict)

### 모니터링 (단계별 적용)
- **개발 Phase 0~3**: PM2 monit + 구조화 JSON 로그 파일 (컨테이너 불필요)
- **운영 Phase 4~5**: Grafana Cloud 무료 티어 (활성 시계열 10k, 로그 50GB) + prometheus remote_write

> Kafka·Redis·Docker Desktop·Nginx(개발 단계)는 사용하지 않는다.
> Valkey Streams·Valkey 8·Podman·직접 포트 바인딩으로 대체.

---

## 시스템 아키텍처

5개 에이전트가 단방향으로 데이터를 전달하는 파이프라인이다.

```
외부 데이터 소스 (해외지수, 뉴스, DART, KIS API)
        │
   ┌────┴────┐
[팀원1]     [팀원2]
시황 분석    뉴스 분석
   └────┬────┘
        ▼
     [팀원3]
     종목 선정
        ▼
     [팀원4]
     차트 분석
        ▼
     [팀원5]
     매매 처리 → KIS API → 체결
```

에이전트 간 데이터 전달은 **Valkey Streams**를 사용한다 (언어 무관 JSON 메시지). 각 에이전트는 PM2 프로세스로 독립 실행된다.

```
[팀원1: Python] ──Valkey Stream──┐
[팀원2: Node.js]──Valkey Stream──┤→ [팀원3: Node.js] ──Valkey Stream──→ [팀원4: Python] ──Valkey Stream──→ [팀원5: Node.js] → KIS API
```

---

## 에이전트별 핵심 스펙

### 팀원1 — 시황 분석 (`trade-plan/팀원1_시황분석_에이전트.md`) · **Python FastAPI**

- 출력: `PreMarketAnalysis` (08:30), `IntraMarketAnalysis` (5분 주기), `PostMarketAnalysis` (17:00)
- `marketDirectionScore`: -100 ~ +100, `marketDirectionLabel`: `STRONG_BULL | BULL | NEUTRAL | BEAR | STRONG_BEAR`
- 장중 리스크 레벨: `LOW | MEDIUM | HIGH | CRITICAL`
- 익일 방향 예측: scikit-learn 앙상블 모델 (252거래일 롤링 윈도우), yfinance로 해외지수 수집
- pandas-ta로 지수별 MA/RSI/MACD 계산

### 팀원2 — 뉴스 분석 (`trade-plan/팀원2_뉴스분석_에이전트.md`) · **Node.js**

- 출력: `NewsSignalPackage` — 종목별 `newsScore` (-100 ~ +100), `urgentAlertType: 'SURGE' | 'CRASH' | null`
- Gemini API 무료 한도(15 RPM / 1,500 RPD)를 BullMQ Rate Limiter로 준수
- 한도 초과 시 키워드 기반 규칙 분석으로 자동 폴백
- Gemini 호출 페이로드에 계좌번호·API 키 등 민감 정보 절대 포함 금지

### 팀원3 — 종목 선정 (`trade-plan/팀원3_종목선정_에이전트.md`) · **Node.js**

- 종합 점수: `TotalScore = (시황_섹터×0.25) + (뉴스×0.20) + (기술적×0.25) + (수급×0.20) + (재무×0.10)`
- `newsScore < -0.3` → 당일 매매 제외, TotalScore -20점 패널티
- Hard Filter: 5일 평균 거래량 > 50만주, 시총 코스피 > 1,000억, ATR(14)/현재가 < 8%
- 블랙리스트: 관리종목·거래정지·공매도 잔고 15% 초과·횡령수사 감지 종목

### 팀원4 — 차트 분석 (`trade-plan/팀원4_차트분석_에이전트.md`) · **Python FastAPI**

- `BuySignalScore` (0~100점): 추세(30%) + 모멘텀(25%) + 거래량(20%) + 패턴(15%) + 타이밍(10%)
- ≥70 → 강력 매수, 50~69 → 조건부 매수, <50 → 보류
- 분할 매수: 1차 50% / 2차 30% / 3차 20%
- 트레일링 스톱: +10% 도달 시 활성화, 최고가 대비 -5%에서 손절
- **pandas-ta**: RSI/MACD/볼린저밴드/ATR/스토캐스틱/OBV 전 지표 (`df.ta.xxx()` 패턴)
- **캔들 패턴**: `df.ta.cdl_pattern(name='hammer')` 등 61개 패턴 내장 함수 사용
- 출력: `TradingOrderMessage[]` (JSON → Valkey Stream → 팀원5)

### 팀원5 — 매매 처리 (`trade-plan/팀원5_매매처리_에이전트.md`) · **Node.js**

- KIS Developers REST API + WebSocket (H0STCNT0 체결가, H0STCNI0 내 주문 체결)
- API Rate Limit: 실전 20 TPS, 모의 5 TPS → BullMQ로 제어
- Valkey `SET NX`로 종목별 중복 주문 방지 (TTL 30초)
- Circuit Breaker: `CLOSED → OPEN (연속 실패 3회) → HALF_OPEN (1분 후)`
- 리스크 레벨: `GREEN(-2%) / YELLOW(-4%) / ORANGE(-6%) / RED(-8%) / BLACK(<-8%, 전량청산)`
- 긴급 청산 완료 시간 목표: 감지 후 3분 이내

---

## 에이전트 간 계약 (Valkey Streams JSON 스키마)

> Python·Node.js 모두 동일한 JSON 형식을 사용한다. TypeScript 인터페이스는 Node.js 측 타입 참조용이다.

```typescript
// 팀원4(Python) → 팀원5(Node.js) 전달 단위 — Valkey Stream 메시지 페이로드
interface TradingOrderMessage {
  ticker: string;
  orderType: 'BUY' | 'SELL';
  priceType: 'MARKET' | 'LIMIT';
  quantity: number;
  buySignalScore: number;
  stopLoss: number;
  targets: { target1: number; target2: number };
  exitConditions: {
    trailingStopActivationRate: number;
    trailingStopGapRate: number;
    maxHoldingDays: number;
    forcedExitTime: string; // 'HH:MM'
  };
}

type SellReason =
  | 'TARGET_1_REACHED' | 'TARGET_2_REACHED' | 'TRAILING_STOP'
  | 'STOP_LOSS' | 'CRASH_NEWS_ALERT' | 'MA20_BREAKDOWN'
  | 'MAX_HOLDING_DAYS' | 'FORCED_CLOSE_TIME' | 'RISK_LEVEL_HIGH'
  | 'MANUAL_OVERRIDE';
```

---

## DB 스키마 요약

PostgreSQL 16 테이블 3개 (`smart_trade` DB):

- `orders`: 주문 내역 (status: `PENDING | FILLED | PARTIAL | CANCELLED | FAILED`)
- `portfolio_snapshots`: 15분 주기 포트폴리오 스냅샷
- `risk_events`: Circuit Breaker·긴급청산 등 리스크 이벤트 로그

---

## 인프라 실행 (Podman Compose)

```bash
# 개발 단계 — 핵심 컨테이너 2개만 실행 (Valkey + PostgreSQL)
podman-compose up -d valkey postgres

# 에이전트 프로세스 — PM2로 Node.js·Python 통합 관리
pm2 start ecosystem.config.js
pm2 logs
pm2 monit
```

```js
// ecosystem.config.js 예시 — Python/Node.js 혼용
module.exports = {
  apps: [
    { name: 'agent1-market', script: 'src/agents/agent1/main.py', interpreter: 'python3' },
    { name: 'agent2-news',   script: 'src/agents/agent2/index.js' },
    { name: 'agent3-select', script: 'src/agents/agent3/index.js' },
    { name: 'agent4-chart',  script: 'src/agents/agent4/main.py', interpreter: 'python3' },
    { name: 'agent5-trade',  script: 'src/agents/agent5/index.js' },
  ]
};
```

포트 (개발 단계 최소 구성):
- Valkey: 6379
- PostgreSQL: 5432

포트 (운영 단계 추가):
- Grafana Cloud: 외부 SaaS (로컬 컨테이너 없음)
- Nginx: 80/443 (외부 대시보드 노출 시에만)

---

## 운영 타임라인 요약

| 시각 | 핵심 이벤트 |
|------|-----------|
| 07:00 | 팀원3 블랙리스트 갱신 |
| 08:30 | 팀원1 → 팀원3 장전 보고서 전달 |
| 08:45 | 팀원3 → 팀원4 선정 종목 전달 |
| 09:00 | 팀원4 → 팀원5 주문 패킷 전달, 장 개시 |
| 15:20 | 단기 포지션 강제 청산 시작 |
| 15:25 | 미체결 주문 전량 취소 |
| 17:00 | 팀원1 장후 보고서, 팀원5 일일 결산 |

---

## 주요 제약 사항

- **모의투자 먼저**: KIS API 모의 환경에서 1개월 이상 검증 후 실전 전환
- **any 타입 금지**: TypeScript strict 모드 `any` 불가 / Python mypy strict 모드 적용
- **Gemini 페이로드 보안**: 계좌번호·API 키 등 민감 정보 LLM 호출에 포함 금지
- **분산 락 필수**: 동일 종목 중복 주문 방지를 위해 Valkey `SET NX` 항상 사용 (팀원5 Node.js)
- **손실 한도 하드코딩**: 일간 -8% → RED 자동 청산, -10% → BLACK 전량 청산은 설정 파일이 아닌 코드에 명시
- **Python 패키지 관리**: `requirements.txt` + venv 또는 `uv`로 재현 가능한 환경 유지
- **Valkey Streams JSON 호환**: Python·Node.js 에이전트 간 메시지는 반드시 UTF-8 JSON, snake_case 필드명
