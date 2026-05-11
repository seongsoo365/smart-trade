---
name: Architecture Decisions
description: 에이전트 언어 결정, Valkey 스트림 이름, KIS API 패턴, 핵심 타입 계약, 인프라 구성
type: project
---

## 에이전트별 구현 언어 (2026-05-11 확정)

| 에이전트 | 언어 | 이유 |
|---------|------|------|
| 팀원1 (시황분석) | Python 3.12 + FastAPI | scikit-learn 앙상블 ML 모델 필수 |
| 팀원2 (뉴스분석) | Node.js 22 + TypeScript | 기존 유지 |
| 팀원3 (종목선정) | Node.js 22 + TypeScript | 기존 유지 |
| 팀원4 (차트분석) | Python 3.12 + FastAPI | pandas-ta (130개+ 지표, 61개 캔들 패턴) 사용 |
| 팀원5 (매매처리) | Node.js 22 + TypeScript | 기존 유지 |

**Python 주요 패키지**: pandas-ta, pandas, numpy, scikit-learn, yfinance, fastapi, uvicorn, valkey-py, mypy, pydantic v2
**TA-Lib 미사용**: Windows C 컴파일 빌드 실패 방지 → pandas-ta로 대체

## 인프라 구성 변경 (2026-05-11 확정)
- **Podman Compose 개발 단계**: Valkey + PostgreSQL 2개 컨테이너만 (`podman-compose up -d`)
- **Podman Compose 운영 단계**: `--profile monitoring` → Prometheus 추가
- **Grafana**: 로컬 컨테이너 제거 → **Grafana Cloud 무료 티어 (SaaS)** 사용
- **Loki**: 로컬 컨테이너 제거 → 구조화 JSON 파일 로그로 대체 (`logs/*.jsonl`)
- **Nginx**: `--profile external` 프로파일, 외부 노출 필요 시만 실행

## Valkey Stream 이름 (확정) + 크로스 언어 계약
- `smart-trade:market-analysis`  — 팀원1(Python) Producer, 팀원3(Node.js) Consumer
- `smart-trade:news-signals`     — 팀원2(Node.js) Producer, 팀원3(Node.js) Consumer
- `smart-trade:stock-selection`  — 팀원3(Node.js) Producer, 팀원4(Python) Consumer
- `smart-trade:trading-orders`   — 팀원4(Python) Producer, 팀원5(Node.js) Consumer

**JSON 계약**: 모든 메시지는 UTF-8 JSON, **snake_case** 필드명 사용
**Python 타입**: `src/shared/python/types.py` Pydantic v2 모델
**Node.js 타입**: `src/shared/types/` TypeScript 인터페이스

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
