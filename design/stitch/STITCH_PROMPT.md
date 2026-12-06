# Stitch 전용 프롬프트 — debri 포트폴리오

## 사용 순서
1. Stitch에서 새 프로젝트 → **Web** 선택 → 디자인 시스템 자리에 `DESIGN.md` 내용을 붙여 넣거나 파일로 불러옵니다.
2. 프롬프트 입력창에 이미지를 첨부합니다(권장 순서).
   - `references/ref_05_layout.png` (레이아웃), `references/ref_01_moodboard.png` (무드), `references/ref_04_components.png` (컴포넌트)
   - 필요하면 `images/logo_lockup.png`도 함께 첨부합니다.
3. 아래 **프롬프트 1**을 붙여 넣어 데스크톱 화면을 만듭니다.
4. 결과가 나오면 **프롬프트 2**(모바일), **프롬프트 3**(A4 인쇄용), **프롬프트 4**(OpicTutor 상세) 순서로 이어서 생성합니다.
5. 내보낸 코드에서 이미지 자리에 `images/` 폴더의 실제 파일(hero_chain.png, cover_*.png, logo.svg)을 연결합니다.

---

## 프롬프트 1 — 데스크톱 원페이지

```text
Design a single-page developer portfolio website (desktop, 1440px wide, max content width 1200px) for "디브리 (곽윤직)", a 3rd-year Computer Science student at Pusan National University who is building backend skills now and heading toward blockchain smart contract development.

Follow the attached DESIGN.md exactly (light, print-first "Onchain Ledger Light" system: pure white #FFFFFF background with a very faint 48px grid, Mist #F6F7F9 cards with 1px #DDE1E8 borders, Ink #111318 text, Block Violet #5B3FE6 primary, Proof Green #2F7A0A for "confirmed", Pending Amber #9A5C00 for "pending", Signal Teal #0B7894 for AI/voice). This portfolio will also be printed on A4, so avoid any large dark areas. Fonts: Space Grotesk for display headings, IBM Plex Sans KR for all Korean text, JetBrains Mono for labels, hashes, nav and buttons. Use the attached images as layout, mood and component references.

CONCEPT: the whole page is a blockchain. Every section is a numbered block with a header row: mono label "BLOCK #NN" + thin divider line + status pill on the right ("confirmed" green or "pending" amber). Every project card shows on-chain style metadata (block number, short hash like 0x4be2…91c0, year).

SECTIONS, in order:

1. Sticky nav: logo on the left (mark = a lowercase "d" built from two chained blocks: hollow rounded square + vertical bar, with a green dot inside; wordmark "debri" in Space Grotesk Bold with a green period). Mono links: "#01 interests", "#02 projects", "#03 pending", "#04 resume". Right: violet button "resume.pdf ↓".

2. BLOCK #00 · GENESIS (hero, two columns).
   Left: mono eyebrow "● BLOCK #00 · GENESIS · 곽윤직 · 부산대 컴퓨터공학 3학년" (green dot).
   Huge headline: "From backend to onchain." with "onchain" in violet.
   Paragraph: "안녕하세요, 디브리입니다. 말하기 시험처럼 기준이 흐릿한 문제를 데이터와 AI로 또렷하게 만드는 일을 좋아합니다. 지금은 백엔드 엔지니어링을 다지고, 그 위에서 블록체인 스마트 컨트랙트 개발자로 나아갑니다."
   Buttons: primary "GitHub · kwakyun ↗", outline "대표 프로젝트 보기", outline "이력서 PDF ↓".
   Right: rounded 20px image panel — an illustration of 5 connected blocks (#0–#4) on a grid, the last one dashed amber "pending", very light violet and green tints behind.

3. BLOCK #01 · confirmed — title "백엔드에서 출발해 온체인으로". Three interest cards:
   - SHORT-TERM · BACKEND — "Java / Spring" — 엔터프라이즈 백엔드 기본기, Hyperledger Fabric 연동, Web3j로 이더리움 연결
   - SHORT-TERM · BACKEND — "Node.js · Python" — TypeScript 백엔드 → Solidity 생태계, FastAPI로 RAG 시스템 학습, pgvector 의미 검색
   - LONG-TERM GOAL — "Blockchain Contract Dev" — Ethereum · Solana, Solidity 스마트 컨트랙트, Hyperledger Fabric

4. BLOCK #02 · confirmed — title "직접 쓰는 서비스를 만듭니다". Two project cards in a 1.4 : 1 ratio.
   Card A (featured, violet border): label "BLOCK #02-A · FEATURED · AI 교육 플랫폼 · 팀 프로젝트", cover image (voice waveform + "IH" estimated-grade card), title "OpicTutor", text "진행자 Rin의 영어 질문에 음성으로 답하면 8문항 모의 인터뷰 뒤 ACTFL 루브릭과 RAG를 근거로 예상 등급(NL–AL)과 맞춤 교정 카드를 돌려주는 OPIc 학습 플랫폼". Stat row: "242 · TTS clips", "9 · rubrics", "30 · question bank". Chips: React 19, FastAPI, PostgreSQL 16 · pgvector, faster-whisper, LLM/Embedding API. Buttons: green "데모 영상 ▶", outline "소스 코드 ↗", outline "내 커밋 ↗". Footer mono: "role: 기획 · RAG 데이터 · TTS · 프론트엔드 전 화면".
   Card B: label "BLOCK #02-B · STARTUP · 전공 튜터링", cover image (tutor and learner nodes linked to a tutoring certificate with bronze/silver/gold badge tokens), title "전공한시간", text "검증된 대학생 튜터와 학습자를 1:1로 연결하는 전공 튜터링 서비스. 수업 이력을 블록체인 증명서·뱃지로 남겨 경력으로 활용하는 것이 목표입니다. 해커톤에서 하루 만에 MVP를 만들고 정식 서비스로 전환 중입니다." Small badge "[HUSS] 2026 AI START-UP SPRINT". Chips (solid = built): Next.js 14, NestJS, PostgreSQL, pnpm monorepo; chips (dashed = planned): FastAPI, pgvector, Supabase. Button: outline "소스 코드 ↗".

5. BLOCK #03 · pending — title "준비 중인 트랜잭션". Two cards with dashed amber borders and slightly dimmed cover images:
   - "이동 중인 사용자의 ZK proving 작업을 엣지로 offloading하고 migration하기" — label "TODO · Blockchain × Edge Computing" — cover: hexagon edge nodes, a moving user path, a proof job migrating between edges.
   - "AI 안경(스마트 글래스) 식별 모델" — label "TODO · AI Model" — cover: line-drawn glasses inside a green detection bounding box "smart_glasses 0.94". Button "프로젝트 계획서 ↗".

6. BLOCK #04 · resume — a full-width CTA band on Mist #F6F7F9 with a violet left border: headline "이력서를 한 장으로 받아 보세요", sub "관심 분야, 프로젝트, 기술 스택을 정리한 PDF입니다.", buttons primary "resume.pdf ↓" and outline "GitHub ↗".

7. Footer (mono, small, Dim color): "© 2026 디브리 (곽윤직) · kwakyun.github.io" on the left, "Built with AI assistance" on the right.

RULES: no stock photos, no emoji icons, no people photos, no 3D coins or neon crypto-exchange look, no gradient-filled text, no drop shadows, no dark full-width sections (depth = light tonal layers + 1px borders). Status must stay readable in black-and-white print: always pair color with the text label and solid vs dashed borders. Keep Korean copy exactly as written.
```

---

## 프롬프트 2 — 모바일

```text
Create the mobile version (390px wide) of the same portfolio using the same DESIGN.md (white background). Stack every grid into one column, 20px side margins. Nav collapses to logo + a mono "menu" button. Hero: headline at 48px, the chain illustration moves below the buttons. Project cards keep the BLOCK header row, cover image on top, stats in a 3-column row, chips wrap. Keep all Korean copy and the confirmed/pending status pills.
```

## 프롬프트 3 — A4 인쇄용 (선택)

```text
Create a print version of the same portfolio as A4 portrait pages (794×1123px each) using the same DESIGN.md. Pure white pages, no grid background, no nav. Page 1: logo, hero headline "From backend to onchain.", intro paragraph, contact line "GitHub github.com/kwakyun · Portfolio kwakyun.github.io", then BLOCK #01 interests as a compact 3-column row. Page 2: BLOCK #02 projects — OpicTutor and 전공한시간 stacked, each with cover image, description, stats, chips and the repository URL printed as text. Page 3: BLOCK #03 pending projects and BLOCK #04 resume. Keep confirmed/pending pills with text labels and solid vs dashed borders so they read in black-and-white printing.
```

## 프롬프트 4 — OpicTutor 상세 화면 (선택)

```text
Add a detail page for "OpicTutor" in the same design system, reached from the featured card. Layout: BLOCK #02-A header with "confirmed" pill, large cover image, then a 2-column section: left "문제 정의" and "대상 사용자 & 핵심 경험" text blocks; right a "내 역할" list of 6 role cards (설계 · 협업 구조 / RAG 코퍼스 / TTS 파이프라인 / 프론트엔드 M2 / 품질 · 버그 / 문서 · 데모). Below: a tech stack table with mono row labels (Frontend, Backend, Database, Speech & AI, Quality), then a "결과" panel with three rows: green "✓ 동작 중", amber "! 해결할 문제", violet "→ 다음 단계". Back link "← 포트폴리오로" in the nav.
```
