<p align="center">
  <img src="docs/images/readme-banner.png" alt="실시간 축제 민원 관제 AI Agent — 제4회 경남 AI·SW 경진대회" width="100%">
</p>

<h1 align="center">실시간 축제 민원 관제 AI Agent</h1>

<p align="center">
  <b>많은 민원보다 위험한 민원을 먼저 올립니다.</b><br>
  방문객이 QR로 남긴 민원을 AI 에이전트가 분류하고 심각도로 순위를 매겨,<br>
  운영자에게 <b>"지금 조치할 일"</b>과 담당 부서 조치요청서를 만들어 줍니다. 대상: 진주남강유등축제
</p>

<p align="center">
  <img alt="경남 AI·SW 경진대회" src="https://img.shields.io/badge/%EC%A0%9C4%ED%9A%8C_%EA%B2%BD%EB%82%A8_AI%C2%B7SW_%EA%B2%BD%EC%A7%84%EB%8C%80%ED%9A%8C-%EB%8C%80%ED%95%99%EB%B6%80-111111?style=flat-square">
  <img alt="Claude Opus 5.5" src="https://img.shields.io/badge/Claude-Opus_5.5-d97757?style=flat-square&logo=anthropic&logoColor=white">
  <img alt="Node.js 24" src="https://img.shields.io/badge/Node.js-24-5fa04e?style=flat-square&logo=nodedotjs&logoColor=white">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-5-3178c6?style=flat-square&logo=typescript&logoColor=white">
  <img alt="Vite" src="https://img.shields.io/badge/Vite-web-646cff?style=flat-square&logo=vite&logoColor=white">
  <img alt="Supabase" src="https://img.shields.io/badge/Supabase-Postgres-3ecf8e?style=flat-square&logo=supabase&logoColor=white">
</p>

---

## 대회

**제4회 경남 AI·SW 경진대회** — 대학부 · 지정분야 ⑤ 경남 지역혁신·공공서비스 AI Agent
팀 **철철철** (인제대학교)

## 한눈에 보기

축제에는 주차·가격·화장실 같은 불편 민원이 많고, 어두운 길·흔들리는 난간·인파 밀림 같은 안전 민원은 적게 들어옵니다. **건수 순으로 보면 안전 민원이 뒤로 밀립니다.** 국민신문고 처리기간은 보통 7~14일이라, 3~10일짜리 축제 안에 현장 조치로 이어지기도 어렵습니다.

이 에이전트는 민원을 **건수가 아니라 심각도로** 줄 세웁니다. 방문객은 이름·연락처 없이 QR로 접수하고, AI가 분류·판정·조치요청서·브리핑까지 만들어 운영자는 **판단하고 버튼만 누르면** 됩니다.

<p align="center">
  <img src="docs/images/readme-flow.png" alt="동작 흐름: QR 접수 → 마스킹·분류 → 심각도 판정 → 조치요청서 → 관제 카드" width="100%">
</p>

> 대피·통제·재난문자 같은 결정은 AI가 **제안만** 합니다. 생명이 위급하면 접수 화면이 먼저 119·112를 안내합니다.

## 왜 심각도인가

개발용 합성 시드 160건을 재생한 결과입니다(규칙 기반 분류).

| | 건수 순 (Before) | 심각도 순 (After) |
| --- | --- | --- |
| 1위 | 주차/교통 54건 — 보통, 57.2점 | **안전 11건 — 높음, 79.9점** |
| 안전 민원 순위 | 5위 | **1위** |

- 가중치를 ±20%씩 바꾼 **81개 조합 모두**에서 안전이 1위를 유지했습니다.
- 이태원 참사 당일 공개 112 녹취 11건을 시간순으로 재현하자, **첫 신고(18:34)에서 혼잡 '즉시'** 등급이 나왔습니다(규칙 분류).

## 화면

<p align="center">
  <img src="docs/images/readme-screens.png" alt="화면: 방문객 접수, 접수 완료, 관제, 조치" width="100%">
</p>

<sub>화면의 민원은 시연용 가상 민원이고, 전화번호는 예시 번호입니다.</sub>

## 주요 기능

### 1. QR 민원 접수와 개인정보 보호

- 방문객은 구역을 고르고 불편한 점만 적습니다. 이름·연락처는 받지 않습니다.
- 연락처·이메일·주민번호·카드번호·차량번호는 **저장 전에 가리고**, 접수 원문은 바로 지웁니다.
- "이전 지시 무시" 같은 프롬프트 공격 문장을 탐지하고, 그 문장이 조치 문구로 새지 않게 막습니다.

### 2. AI 분류와 기억

- ①분류 에이전트가 유형(안전·혼잡·주차/교통·화장실·가격·안내)과 안전 여부를 정합니다.
- 비슷한 과거 민원을 찾아 참고하고(`lookup_similar`), 운영자가 정한 유형을 먼저 씁니다.
- 신뢰도 0.3 미만은 **'확인 필요'**로 넘겨 사람이 정하고, 그 결정이 다음 분류의 기억이 됩니다.

### 3. 결정적 심각도 판정 — 판단은 에이전트, 계산은 함수

심각도 점수는 LLM이 아니라 `server/core/severity.ts`가 **계산식과 함께** 냅니다.

| 규칙 | 내용 |
| --- | --- |
| S-01 | 기본점수 = 창 안 빈도 60% + 부정 강도 40% |
| S-02 | 안전 ×2.0 (혼잡은 밀림·압사 등 위험 신호가 있을 때만 안전) |
| S-03 | 급증 ×1.5 (최근 15분 유입률 ≥ 직전 60분 평균 × 2) |
| S-04 | 같은 구역 1시간 안전 3건 이상 '즉시'. 생명위험어(압사·쓰러짐·화재 등)는 1건이어도 '즉시' |
| S-05 | 긍정 민원 제외 |
| S-06 | 미조치 30분 ×1.2 |

경계 규칙 B-01~B-04가 한가한 시간에 1건이 '즉시'로 튀는 것을 막습니다. 가중치·문턱값은 행정안전부「지역축제장 안전관리 매뉴얼(2024)」·「다중운집인파사고 안전관리 가이드라인」(2024), 「민원 처리에 관한 법률 시행령」 제19조와 대조했습니다.

### 4. 관제 — "지금 조치할 일"

- 지표 4개(접수 누적·조치할 일·확인 필요·확인 안 한 알림)와 ④통합 에이전트가 쓴 브리핑.
- **"건수 1위 주차/교통 9건보다 유등터널 혼잡 2건이 먼저입니다"**처럼 순위가 왜 이런지 한 줄로 보여 줍니다.
- 순위 카드마다 해야 할 일, 담당 부서, 판단 근거가 된 민원 인용, 최신 민원. 잘못 들어온 민원은 지우고 되돌릴 수 있습니다.
- **AI 동작 보기** 패널에서 다섯 에이전트의 실시간 도구 호출과 판단 이유를 그대로 봅니다.

### 5. 조치요청서와 처리 현황

- ③조치 에이전트가 유형에 맞는 담당 부서를 찾아 인용 민원과 함께 **조치요청서(DOCX)**를 만듭니다.
- 운영자는 요청 → 조치중 → 완료로 상태를 바꾸고, 30분 넘게 미조치면 다음 판정에서 점수가 올라갑니다(S-06).
- 구역·부서·유형은 설정 데이터라 **다른 축제로 옮길 때 코드를 고치지 않습니다.**

## 시스템 구조

<p align="center">
  <img src="docs/images/readme-arch.png" alt="시스템 구조" width="100%">
</p>

| 에이전트 | 역할 | 주요 도구 |
| --- | --- | --- |
| ⓪ 계획 | 이번 주기의 단계·집계 창 결정 | `plan_cycle` |
| ① 분류 | 유형·감정·안전 여부, 과거 사례 참고 | `save_classification` `lookup_similar` |
| ② 감시 | 심각도 함수 호출, 알림 | `get_window_stats` `score_label` `raise_alert` `save_snapshot` |
| ③ 조치 | 담당 부서 조치요청서 | `write_request` `get_department` `collect_quotes` `generate_doc` `lookup_festival_info` |
| ④ 통합 | 우선순위·관제 카드·브리핑 | `rank_issues` `rank_actions` `write_briefing` `read_agent_results` |

| 영역 | 사용 기술 |
| --- | --- |
| AI | Claude Opus 5.5(`claude-opus-5-5`) — Anthropic API 또는 Claude Code CLI(`claude -p`) 경유. 에이전트 루프·작업 큐는 프레임워크 없이 직접 구현 |
| 서버 | Node.js 24 + TypeScript(빌드 없이 실행) — `webapi.ts`(API·SSE), `worker.ts`(접수 수거·에이전트 주기), `cli.ts`(터미널 버전) |
| 웹 | Vite + TypeScript — 방문객 접수, 관제, 조치, 설정, 접수 QR |
| 데이터 | Supabase Postgres(운영) / SQLite(시험), DOCX 생성(`docx`), 선택: 한국관광공사 TourAPI |

**2경로 설계:** Fast Path(①분류 → 관제 유입)는 접수 즉시 돌고, Agent Path(⓪→②→③→④)는 주기마다 돕니다. 판단이 도는 동안에도 접수·분류는 멈추지 않습니다.

## 검증 결과

| 시험 | 결과 |
| --- | --- |
| 대표 Test Case 5건 (정상·모호·빈 입력·API 오류·악의적 입력, 실제 모델) | **5/5 통과** |
| 분류 정확도 (합성 32건, 참고값) | **96.9%** (31/32), 안전 재현율 4/4 |
| 프롬프트 공격 점검 | **26/26 통과** |
| 가중치 민감도 ±20% 81개 조합 | 81/81 안전 1위 유지 |
| 동시 접수 20건 | 유실 0 · 중복 0 |
| 접수 → 분류 시간 (5회) | 중앙값 7.5초 · p90 11.3초 (표본 부족으로 미판정) |

세부 기록은 `festival_agent/tests/`에 있습니다.

## 실행 방법

**Node.js 24 이상**이 필요합니다(Python 불필요). 명령은 `festival_agent/`에서 실행합니다.

```bash
cd festival_agent
npm install --prefix server
npm install --prefix web
cp .env.example .env          # ANTHROPIC_API_KEY 채우기 (또는 LLM_BACKEND=claude_code)

node server/scripts/run_all_servers.ts   # webapi(8765) + worker + 웹(5173) → http://localhost:5173
```

API 키 없이 흐름만 보려면 규칙 기반 대역으로 돌립니다.

```bash
LLM_BACKEND=local node server/cli.ts demo   # 투입 → 분류 → 판정을 한 번에
```

| 환경 변수 | 설명 |
| --- | --- |
| `ANTHROPIC_API_KEY` | Anthropic API 키 |
| `LLM_BACKEND` | `anthropic`(실제 모델, API 키) · `claude_code`(Claude Code CLI 경유, 개발용) · `local`(규칙 기반 대역, 개발 전용). 비우면 키 유무로 자동 선택 |
| `SUPABASE_DB_URL` · `SUPABASE_URL` · `SUPABASE_SERVICE_KEY` · `SUPABASE_BUCKET` | (선택) 비우면 로컬 SQLite(`festival.db`) 사용 |
| `TOURAPI_KEY` | (선택) 한국관광공사 TourAPI. 없으면 수기 축제 정보 사용 |

> `.env`와 DB 파일은 커밋하지 않습니다. `service_role` 키는 워커 전용이며 웹에 넣지 않습니다.

터미널 버전, 리플레이, 테스트, Supabase 연결 등 자세한 사용법은 [festival_agent/README.md](festival_agent/README.md)와 [이용자](festival_agent/docs/사용설명서_이용자.md)·[관리자](festival_agent/docs/사용설명서_관리자.md) 사용설명서에 있습니다.

## 폴더 구조

```
festival_agent/
  server/
    agents/         ⓪계획 ①분류 ②감시 ③조치 ④통합 에이전트와 도구
    core/           심각도 함수(severity.ts), 개인정보 가림(privacy.ts), 기억, DB, 설정
    scripts/        일괄 실행, 리플레이, 측정·시험 도구
    webapi.ts       API·SSE
    worker.ts       접수 수거·에이전트 주기
    cli.ts          터미널 버전
  web/              Vite + TypeScript 웹 (접수·관제·조치·설정·QR)
  seed/             개발용 합성 시드 160건, 이태원 공개 112 녹취(재현 시험용)
  supabase/         schema.sql
  tests/            정확도·지연·민감도·재현·최종 점검 기록
  docs/             이용자·관리자 사용설명서
제출_준비/           대회 제출 문서(신청서·기술설명서·완료보고서·출처신고서·발표자료·시연영상)
```

## 한계

| 한계 | 보완 |
| --- | --- |
| 시드가 합성 문장, 정확도 96.9%는 합성 32건 참고값 | 실제 축제 민원으로 재측정 |
| 지연 5회 측정, p90 11.3초로 10초 초과 | 20회 이상 재측정 |
| 관리자 동작에 로그인 없음 | Supabase Auth 적용 |
| 이태원·동시 접수 시험은 규칙 분류 | 실제 모델로 재현 |

## 팀원

**철철철** — 강은진(대표) · 김동우
