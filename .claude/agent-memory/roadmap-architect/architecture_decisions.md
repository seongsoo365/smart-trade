---
name: Architecture Decisions
description: 에이전트 의존성, Valkey 스트림 이름, KIS API 패턴, 핵심 타입 계약
type: project
---

## Valkey Stream 이름 (확정)
- `smart-trade:market-analysis`  — 팀원1 Producer, 팀원3 Consumer
- `smart-trade:news-signals`     — 팀원2 Producer, 팀원3 Consumer
- `smart-trade:stock-selection`  — 팀원3 Producer, 팀원4 Consumer
- `smart-trade:trading-orders`   — 팀원4 Producer, 팀원5 Consumer

**Why:** 네임스페이스 접두사로 다른 Valkey 키와 충돌 방지.

## KIS API 핵심 사항
- 모의투자: 5 TPS 제한 → BullMQ max:4, duration:1000ms
- 실전: 20 TPS 제한 → BullMQ max:18, duration:1000ms
- 인증 토큰 만료: 24시간 → 만료 30분 전 자동 갱신 필수
- WebSocket 구독: H0STCNT0(체결가), H0STASP0(호가), H0STCNI0(내주문), H0STCNI9(모의)
- WebSocket HeartBeat: 20초 주기 (팀원5 스펙 기준)
- WebSocket 30초 단절 시 전체 거래 중단

## Gemini API 사용 패턴
- 무료 한도: 15 RPM / 1,500 RPD / 1M TPM
- BullMQ Rate Limiter: max:14, duration:60000ms (안전 마진)
- 일일 RPD 카운터는 Valkey에 저장
- 한도 초과 시 키워드 기반 폴백 자동 전환
- 페이로드에 계좌번호/API키 포함 금지 — 호출 전 검사 함수 필수

## Circuit Breaker 패턴
- CLOSED → OPEN: 연속 실패 3회
- OPEN → HALF_OPEN: 1분 후 자동
- HALF_OPEN → CLOSED: 정상 복구 확인 후
- 상태는 Valkey에 영속화 (프로세스 재시작 후에도 유지)

## 손실 한도 (하드코딩 위치)
- 파일: src/agents/agent5-trade-execution/risk-constants.ts
- RED -8%: 전체 포지션 50% 강제 청산
- BLACK -10%: 전량 즉시 청산
- 환경변수/설정 파일로 외부화 금지

## 운영 타임라인 핵심 이벤트
- 07:00: 팀원3 블랙리스트 갱신 (Valkey 캐시, TTL 24시간)
- 08:30: 팀원1 PreMarketAnalysis Stream 발행
- 08:45: 팀원3 StockSelectionResult Stream 발행
- 09:00: 팀원4→팀원5 주문 실행 시작
- 15:20: 강제 청산 신호 (SellReason: TIME_BASED_CLOSE)
- 15:25: 미체결 주문 전량 취소
- 17:00: PostMarketAnalysis + 일별 리포트

## DB 스키마 (PostgreSQL 16, smart_trade DB)
- orders: 주문 내역 (status: PENDING/FILLED/PARTIAL/CANCELLED/FAILED)
- portfolio_snapshots: 15분 주기 스냅샷
- risk_events: Circuit Breaker, 긴급청산 이벤트 로그
