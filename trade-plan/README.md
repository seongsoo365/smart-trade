# Agent Teams — 주식 자동매매 시스템

> 5개 전문 에이전트가 협업하는 자동매매 파이프라인 전체 요약.

---

## 팀 구성 및 역할

| 팀원 | 역할 | 입력 | 출력 | 파일 |
|------|------|------|------|------|
| 팀원1 | 시황 분석 | 해외지수, 선물, 환율, 채권 | `PreMarketAnalysis` / `IntraMarketAnalysis` / `PostMarketAnalysis` | [팀원1](./팀원1_시황분석_에이전트.md) |
| 팀원2 | 뉴스 분석 | RSS, DART 공시, 증권사 리포트 | `NewsSignalPackage` | [팀원2](./팀원2_뉴스분석_에이전트.md) |
| 팀원3 | 종목 선정 | 팀원1 + 팀원2 결과 | 우선순위 종목 리스트 (JSON) | [팀원3](./팀원3_종목선정_에이전트.md) |
| 팀원4 | 차트 분석 | 팀원3 선정 종목 | `TradingOrderMessage[]` | [팀원4](./팀원4_차트분석_에이전트.md) |
| 팀원5 | 매매 처리 | 팀원4 주문 패킷 | 체결 결과, 일일 보고서 | [팀원5](./팀원5_매매처리_에이전트.md) |

---

## 데이터 흐름 (파이프라인)

```
외부 데이터 소스
  │
  ├─ 해외지수/선물/환율 ──→ [팀원1: 시황 분석]
  │                               │ PreMarketAnalysis
  │                               │ IntraMarketAnalysis (5분 주기)
  │                               │
  └─ 뉴스/공시/RSS ──────→ [팀원2: 뉴스 분석]
                                  │ NewsSignalPackage
                                  │
                    팀원1 + 팀원2 ─┘
                                  ↓
                         [팀원3: 종목 선정]
                          · 스코어링 (0~100점)
                          · 블랙리스트 필터
                          · 상위 N종목 확정
                                  │ 핸드오프 JSON
                                  ↓
                         [팀원4: 차트 분석]
                          · 기술적 지표 계산
                          · BuySignalScore 산출
                          · 분할 매수/손절/익절 기준 설정
                                  │ TradingOrderMessage[]
                                  ↓
                         [팀원5: 매매 처리]
                          · KIS API 주문 실행
                          · 체결 모니터링
                          · 리스크 레벨 관리
                          · 일일 결산 보고
```

---

## 핵심 데이터 계약 (TypeScript Interfaces)

### 팀원1 출력

```typescript
// 장전 분석 (08:30 발행)
interface PreMarketAnalysis {
  marketDirectionScore: number;          // -100 ~ +100
  marketDirectionLabel: 'STRONG_BULL' | 'BULL' | 'NEUTRAL' | 'BEAR' | 'STRONG_BEAR';
  tradingRecommendations: {
    suggestedApproach: 'AGGRESSIVE' | 'MODERATE' | 'CONSERVATIVE' | 'HOLD';
  };
}

// 장중 분석 (5분 주기)
interface IntraMarketAnalysis {
  riskIndicators: {
    currentRiskLevel: 'LOW' | 'MEDIUM' | 'HIGH' | 'CRITICAL';
  };
  tradingSignals: {
    recommendedAction: 'BUY' | 'HOLD' | 'REDUCE' | 'SELL';
  };
}
```

### 팀원2 출력

```typescript
interface NewsSignalPackage {
  stockNewsScores: {
    [stockCode: string]: {
      newsScore: number;           // -100 ~ +100
      hasUrgentAlert: boolean;
      urgentAlertType: 'SURGE' | 'CRASH' | null;
    };
  };
  marketOverview: { overallSentiment: number };
}
```

### 팀원3 출력 (종목 선정 기준)

```
TotalScore(i) = (시황_섹터 × 0.25) + (뉴스 × 0.20)
              + (기술적   × 0.25) + (수급 × 0.20) + (재무 × 0.10)

news_score < -0.3 → 당일 매매 제외
뉴스 점수 < -0.3 → TotalScore -20점 패널티
```

### 팀원4 출력

```typescript
interface TradingOrderMessage {
  ticker: string;
  orderType: 'BUY' | 'SELL';
  priceType: 'MARKET' | 'LIMIT';
  quantity: number;
  buySignalScore: number;          // ≥ 70 = 강력 매수
  stopLoss: number;
  targets: { target1: number; target2: number };
  exitConditions: {
    trailingStopActivationRate: number;  // +10% 도달 시 활성화
    trailingStopGapRate: number;         // 최고가 대비 -5%
    maxHoldingDays: number;
    forcedExitTime: string;              // '15:20'
  };
}
```

### 팀원5 리스크 레벨

```
GREEN  → 정상 (일간 손익 > -2%)
YELLOW → 신규 매수 50% 축소
ORANGE → 신규 매수 중단
RED    → 단기 포지션 전량 청산
BLACK  → 전 포지션 시장가 청산 + 당일 매매 종료
```

---

## 통합 운영 타임라인

```
07:00  팀원3 — 블랙리스트 갱신
07:50  팀원1 — 데이터 수집 시작
08:00  팀원1 — 1차 시황 분석 실행
08:20  팀원2 — 야간 뉴스/공시 분석 완료
08:30  팀원1 → 팀원3 — 장전 시황 보고서 전달
08:45  팀원3 → 팀원4 — 선정 종목 전달
08:50  팀원4 — 기술적 지표 일괄 계산
08:50  팀원5 — KIS WebSocket 연결 수립
09:00  팀원4 → 팀원5 — 매수 주문 패킷 전달
09:00  팀원5 — 주문 실행 시작 (장 개시)
~15:20 팀원1 — 5분 주기 장중 시황 업데이트
~15:20 팀원2 — 실시간 뉴스 이상 감지 모니터링
~15:20 팀원4 — BuySignalScore 실시간 업데이트
~15:20 팀원5 — 체결 모니터링, 트레일링 스톱 관리
15:20  팀원4/5 — 단기 손실 포지션 청산
15:25  팀원5 — 미체결 주문 전량 취소
15:30  팀원1 — 장후 분석 시작
15:35  팀원5 — 일일 결산 계산
15:40  팀원5 — Discord 일일 보고서 발송
15:45  팀원3 — 당일 성과 기록 및 피드백 저장
17:00  팀원1 — 장후 보고서 생성
```

---

## 기술 스택 요약

| 분류 | 기술 | 용도 |
|------|------|------|
| 언어/런타임 | TypeScript / Node.js 22 | 모든 에이전트 |
| 메시지 버스 | Valkey 8 Streams | 에이전트 간 데이터 전달 |
| 큐 | BullMQ | 작업 우선순위, API Rate Limit |
| DB | PostgreSQL 16 | 주문 내역, 스냅샷, 리스크 이벤트 |
| LLM | Google Gemini 2.0 Flash | 뉴스 감성 분석, 시황 요약 |
| 브로커 API | KIS Developers REST + WebSocket | 실제 주문 처리 |
| 모니터링 | Grafana OSS + Prometheus + Loki | 대시보드, 로그 |
| 컨테이너 | Podman + Podman Compose | 인프라 컨테이너 관리 |
| 프로세스 | PM2 | Node.js 에이전트 자동 재시작 |

---

## KPI 종합

| 에이전트 | 핵심 KPI | 목표 |
|---------|---------|------|
| 팀원1 (시황) | 익일 방향 예측 정확도 | 55% 이상 |
| 팀원2 (뉴스) | 감성 분석 정확도 | 75% 이상 |
| 팀원3 (종목) | 선정 종목 양봉 비율 (주간) | 55% 이상 |
| 팀원4 (차트) | BuySignalScore ≥ 70 익일 양봉 비율 | 60% 이상 |
| 팀원5 (매매) | 일일 손실 한도 준수율 | 100% |
| 팀원5 (매매) | 긴급 청산 완료 시간 | 3분 이내 |
| 전체 | 벤치마크(KOSPI) 초과 수익 | 월간 달성 |

---

*작성일: 2026-05-08 | Agent Teams 협업*
