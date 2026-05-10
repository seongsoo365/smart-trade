---
name: Project Overview
description: 스마트트레이드 프로젝트 전반 현황 — 단계, 스택, 제약사항 요약
type: project
---

한국 주식시장(KOSPI/KOSDAQ) 5-에이전트 파이프라인 자동매매 시스템. 2026-05-10 기준 기획 단계이며 구현 코드는 없다.

**Why:** 데이터 기반 자동매매로 코스피 대비 +2% 초과 수익 목표. 리스크 우선 운영 원칙.

**How to apply:** 구현 코드가 없으므로 파일 탐색 전 항상 trade-plan/ 스펙 문서를 먼저 확인. docs/ROADMAP.md가 단일 실행 계획 문서.

## 스택
- Node.js 22 + TypeScript strict (any 절대 금지)
- Fastify, BullMQ, Valkey 8 Streams, PostgreSQL 16 + Drizzle ORM
- Google Gemini 2.0 Flash (무료 티어: 15 RPM / 1,500 RPD)
- Podman + Podman Compose (WSL2), PM2
- KIS Developers REST API + WebSocket

## 5개 에이전트 순서 (파이프라인)
팀원1(시황) → 팀원2(뉴스) → 팀원3(종목선정) → 팀원4(차트분석) → 팀원5(매매처리)
- 팀원1, 팀원2는 병렬 구현 가능
- 팀원3은 팀원1+팀원2 완료 후 구현
- 팀원4는 팀원3 완료 후, 팀원5는 팀원4 완료 후

## 절대 제약사항
1. TypeScript any 금지
2. Gemini 페이로드에 민감 정보 금지
3. Valkey SET NX 분산 락 필수 (중복 주문 방지)
4. 손실 한도 코드 하드코딩: RED -8%, BLACK -10%
5. 모의투자 1개월+ 검증 후 실전 전환

## 개발 단계 (총 ~17주)
Phase 0 (1주): 환경 설정
Phase 1 (2주): 인프라 (Podman, DB, Valkey)
Phase 2 (2주): 공통 코드 (타입, Stream, BullMQ, CircuitBreaker)
Phase 3 (6주): 에이전트별 핵심 로직
Phase 4 (4주+): 모의투자 검증
Phase 5 (2주): 실전 전환
