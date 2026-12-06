---
version: alpha
name: Onchain Ledger Light — debri portfolio
description: 백엔드에서 블록체인 스마트 컨트랙트 개발로 향하는 개발자 '디브리(곽윤직)'의 원페이지 포트폴리오. 프로젝트 하나하나를 체인 위의 블록으로 보여 주는, 흰 배경·인쇄 우선 디자인 시스템.
colors:
  primary: "#5B3FE6"
  on-primary: "#FFFFFF"
  primary-container: "#ECE8FF"
  primary-text: "#5B3FE6"
  secondary: "#2F7A0A"
  on-secondary: "#FFFFFF"
  tertiary: "#0B7894"
  on-tertiary: "#FFFFFF"
  warning: "#9A5C00"
  on-warning: "#FFFFFF"
  neutral: "#FFFFFF"
  surface: "#F6F7F9"
  surface-high: "#EEF0F4"
  outline: "#DDE1E8"
  on-surface: "#111318"
  on-surface-variant: "#5B6070"
  on-surface-dim: "#676C7C"
  secondary-container: "#EEF7E6"
  warning-container: "#FFF6E6"
typography:
  display-xl:
    fontFamily: Space Grotesk
    fontSize: 88px
    fontWeight: 700
    lineHeight: 1.02
    letterSpacing: -0.04em
  headline-lg:
    fontFamily: Space Grotesk
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Space Grotesk
    fontSize: 30px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: -0.02em
  title-md:
    fontFamily: IBM Plex Sans KR
    fontSize: 24px
    fontWeight: 700
    lineHeight: 1.35
  body-lg:
    fontFamily: IBM Plex Sans KR
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.7
  body-md:
    fontFamily: IBM Plex Sans KR
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.7
  label-caps:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 0.08em
  hash-mono:
    fontFamily: JetBrains Mono
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.5
  button:
    fontFamily: JetBrains Mono
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1
  sm:
    display-xl:
      fontFamily: Space Grotesk
      fontSize: 48px
      fontWeight: 700
      lineHeight: 1.05
      letterSpacing: -0.03em
    headline-lg:
      fontFamily: Space Grotesk
      fontSize: 32px
      fontWeight: 700
      lineHeight: 1.2
      letterSpacing: -0.02em
rounded:
  sm: 6px
  md: 8px
  lg: 16px
  xl: 20px
  full: 9999px
spacing:
  base: 8px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 40px
  section: 96px
  max-width: 1200px
  grid-cell: 48px
  sm-margin: 20px
  lg-margin: 40px
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 320ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  block-confirm:
    duration: 600ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    padding: 12px 20px
  button-secondary:
    backgroundColor: "{colors.neutral}"
    textColor: "{colors.on-surface}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    padding: 12px 20px
  button-accent:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.on-secondary}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    padding: 12px 20px
  block-card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    rounded: "{rounded.xl}"
    padding: 24px
  chip:
    backgroundColor: "{colors.surface-high}"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-caps}"
    rounded: "{rounded.sm}"
    padding: 5px 10px
  status-confirmed:
    backgroundColor: "{colors.secondary-container}"
    textColor: "{colors.secondary}"
    typography: "{typography.label-caps}"
    rounded: "{rounded.full}"
  status-pending:
    backgroundColor: "{colors.warning-container}"
    textColor: "{colors.warning}"
    typography: "{typography.label-caps}"
    rounded: "{rounded.full}"
---

# Design System: Onchain Ledger Light — debri portfolio

## Overview

**콘셉트: "From backend to onchain."** 포트폴리오 전체를 하나의 블록체인처럼 설계한다. 페이지의 각 섹션은 번호가 매겨진 블록(`BLOCK #00 · GENESIS`, `#01`, `#02` …)이고, 완료된 프로젝트는 `confirmed`, 준비 중인 프로젝트는 `pending` 트랜잭션으로 표시한다. 주인공은 부산대 컴퓨터공학 3학년 **디브리(곽윤직)** — 단기 목표는 백엔드 엔지니어링, 장기 목표는 이더리움·솔라나 스마트 컨트랙트 개발이다.

- **매체:** 웹과 **인쇄(A4 포트폴리오)** 를 함께 고려한다. 흰 바탕에 잉크색 텍스트, 넓은 여백. 프린터 잉크를 많이 쓰는 큰 어두운 면을 만들지 않는다.
- **성격:** 정밀하고 기술적이지만 차갑지 않다. 블록 익스플로러의 질서(번호·해시·상태)를 깔끔한 화이트 레이아웃에 얹는다.
- **독자:** 채용 담당자, 연구실 교수, 해커톤·창업 심사위원. 30초 안에 "무엇을 만들었고 어디로 가는 사람인지" 읽혀야 한다.
- **감정:** 신뢰(검증된 기록), 진행감(체인이 이어진다), 호기심(pending 블록).
- **레퍼런스 이미지:** `@references/ref_01_moodboard.png`, `@references/ref_05_layout.png`

## Colors

흰 바탕 우선. 화면의 약 70%는 흰색과 아주 옅은 회색 표면, 20%는 Block Violet, 10% 이하는 신호색(Green·Teal·Amber)이다. 모든 텍스트 색은 흰 배경 대비 4.5:1 이상이다.

- **Block Violet (#5B3FE6) — primary:** 이더리움을 연상시키는 브랜드 색. 주요 CTA 배경(흰 글씨), 블록 번호 라벨, 링크, 대표 프로젝트 카드 테두리. 흰 배경 대비 6.4:1.
- **Proof Green (#2F7A0A) — secondary:** "검증됨" 신호. `confirmed` 배지(배경 #EEF7E6), 로고의 점, 수치 강조, 데모 버튼. 넓은 면적에 칠하지 않는다.
- **Signal Teal (#0B7894) — tertiary:** AI·음성 관련 요소(OpicTutor 파형, 학습자 노드).
- **Pending Amber (#9A5C00) — warning:** 준비 중 프로젝트의 점선 테두리와 `pending` 배지(배경 #FFF6E6) 전용.
- **Paper (#FFFFFF) — neutral:** 페이지 배경. 48px 격자선(#EEF0F4)을 아주 옅게 깔아 모눈종이 느낌을 준다. 인쇄할 때는 격자를 빼도 된다.
- **Mist (#F6F7F9) / Cloud (#EEF0F4):** 카드와 카드 안쪽 패널.
- **Hairline (#DDE1E8):** 모든 테두리와 구분선.
- **Ink (#111318) / Slate (#5B6070) / Dim (#676C7C):** 제목·본문, 보조 텍스트, 해시·메타데이터.

어두운 배경이 꼭 필요한 곳(로고 반전 등)만 Ink를 배경으로, 흰색을 텍스트로 뒤집는다(`@images/logo_lockup.png`의 inverse lockup).

## Typography

세 가지 Google Fonts만 쓴다. 레퍼런스: `@references/ref_03_typography.png`

- **Space Grotesk (Display, 라틴):** 히어로 문구 "From backend to onchain.", 섹션 제목, 프로젝트 이름. 굵게(700), 자간을 좁혀(-0.02 ~ -0.04em) 단단한 인상을 준다.
- **IBM Plex Sans KR (본문, 한글):** 모든 한국어 본문과 한글 제목. 줄간격 1.7, `word-break: keep-all`. 인쇄 본문은 10~11pt를 기준으로 한다.
- **JetBrains Mono (데이터):** 블록 번호, 해시(`0x4be2…91c0`), 날짜, 상태 배지, 버튼 라벨, 내비게이션. 라벨은 대문자 + 0.08em 자간.

## Layout

- **원페이지 스크롤**, 최대 폭 1200px, 데스크톱 좌우 여백 40px / 모바일 20px.
- **8px 스페이싱 스케일**, 섹션 사이 96px. 배경은 48px 격자.
- **섹션 헤더 패턴:** `BLOCK #NN` 라벨 — 가로 구분선 — 상태 배지(오른쪽) 한 줄, 그 아래 headline-lg 제목.
- **섹션 순서:** Nav → `#00 Genesis`(히어로: 왼쪽 텍스트, 오른쪽 체인 일러스트) → `#01 Interests`(3열 카드) → `#02 Projects`(OpicTutor 큰 카드 1.4 : 전공한시간 카드 1) → `#03 Pending`(2열 점선 카드) → `#04 Resume`(CTA 밴드) → Footer.
- **모바일:** 모든 그리드는 1열로 쌓고, 히어로 일러스트는 텍스트 아래로 내린다.
- **인쇄(A4):** 내비게이션과 스티키 요소를 숨기고, 섹션(블록) 단위로 페이지가 나뉘게 한다(`break-inside: avoid`). 링크는 버튼과 함께 URL 텍스트(`github.com/kwakyun/...`)로도 보이게 한다.
- 레퍼런스: `@references/ref_05_layout.png`

## Elevation & Depth

그림자 대신 **옅은 톤 레이어 + 1px 테두리**로 깊이를 만든다.

- 배경(Paper) → 카드(Mist) → 카드 안 요소(Cloud) 순으로 한 단계씩 진해진다.
- 강조할 카드만 테두리를 Violet으로 바꾼다. 일러스트 뒤에는 아주 옅은 보라·초록 틴트(불투명도 15% 안팎)만 둔다.
- 드롭섀도, 글래스모피즘, 블러 카드는 쓰지 않는다(인쇄하면 탁해진다).

## Shapes

- 카드 20px, 내부 패널 16px, 버튼·입력 8px, 칩 6px, 상태 배지는 완전한 pill.
- 블록 일러스트는 둥근 정사각형(14px)과 육각형(엣지 노드)으로 통일한다.
- 선은 1px(구분선) 또는 2px(일러스트·강조 테두리). 준비 중 요소는 점선(6px dash).

## Motion & Micro-interaction

- 버튼·링크 호버: 120ms ease-out으로 테두리가 Violet으로 바뀐다.
- 섹션 진입: 스크롤 시 블록 카드가 아래에서 12px 떠오르며 페이드인(320ms).
- `block-confirm`: 상태 배지가 처음 보일 때 점(●)이 한 번 펄스한다. 반복 애니메이션은 없다.
- `prefers-reduced-motion`이면 모든 이동을 끈다. 인쇄물에는 모션이 없다.

## Voice & Content Strategy

- **톤:** 담백하고 구체적. 숫자로 말한다("루브릭 9종", "음성 242개"). 과장·느낌표 금지.
- **이중 언어:** 히어로 한 줄과 라벨은 영어, 설명은 한국어. 한 문장 안에서 한영을 괄호로 병기하지 않는다.
- **용어 고정:** 섹션은 "BLOCK", 완료는 `confirmed`, 준비 중은 `pending`, 프로젝트명은 OpicTutor / 전공한시간 그대로.
- **버튼:** 결과를 말하는 짧은 라벨 + 화살표 기호. 외부 링크 `↗`, 다운로드 `↓`, 재생 `▶`.
- **AI 활용 표기:** 푸터에 "Built with AI assistance"를 남긴다.

## Components

레퍼런스: `@references/ref_04_components.png`, `@references/ref_02_colors.png`

- **Nav:** 왼쪽 로고(마크 28px + 워드마크 "debri."), 가운데·오른쪽에 모노 링크 `#01 interests · #02 projects · #03 pending · #04 resume`, 오른쪽 끝 primary 버튼 `resume.pdf ↓`. 스크롤 시 배경 흰색 90% + 하단 1px 구분선. 인쇄 시 숨김.
- **Logo:** 두 개의 블록(속이 빈 둥근 사각형 + 세로 막대)이 이어져 소문자 "d"가 되는 마크, 안쪽에 Proof Green 점. 워드마크는 Space Grotesk Bold "debri" + 초록색 마침표. 파일: `@images/logo.svg`, `@images/logo_lockup.png`
- **Block card (프로젝트):** 상단 바(`BLOCK #02 · FEATURED` 라벨 + 상태 배지) → 커버 이미지(16:10) → 제목(headline-md) → 한 줄 설명 → 하단에 해시·연도(모노)와 링크 버튼.
- **Pending card:** Block card와 같은 구조, 테두리만 Amber 점선, 커버 이미지 불투명도 85%.
- **Interest card:** `SHORT-TERM` / `LONG-TERM` 라벨, 기술 이름(Space Grotesk 24px), 연결 기술 한 줄.
- **Stat:** 큰 숫자(Space Grotesk 44px) + 모노 라벨. OpicTutor 상세에서 `242 TTS clips`, `9 rubrics`, `NL–AL grades`.
- **Chip:** 기술 스택. 계획 단계 기술은 점선 테두리 + Slate 텍스트.
- **Status badge:** 점 + 모노 텍스트 pill. confirmed = Green, pending = Amber.
- **Images:** `@images/hero_chain.png`(히어로), `@images/cover_opictutor.png`, `@images/cover_jeongong.png`, `@images/cover_zk_edge.png`, `@images/cover_ai_glasses.png`(프로젝트 커버). 모두 흰 격자 배경·옅은 틴트 스타일의 오리지널 일러스트다.

## Do's and Don'ts

- **Do:** 블록 번호·해시·상태 같은 "온체인 메타데이터"를 모든 카드에 일관되게 붙인다.
- **Do:** Green은 신호로만, 화면당 몇 군데에만 쓴다.
- **Do:** 흑백 인쇄에서도 구분되도록 상태는 색과 함께 텍스트(`confirmed`/`pending`)와 선 모양(실선/점선)으로 표시한다.
- **Do:** 실제 프로젝트 이름, 수치, 링크를 그대로 쓴다.
- **Don't:** 코인 시세 사이트나 NFT 마켓 같은 네온 범벅·3D 코인 이미지·과한 그라데이션 텍스트를 쓰지 않는다.
- **Don't:** 스톡 사진, 이모지 아이콘, 사람 얼굴 사진을 넣지 않는다.
- **Don't:** 페이지 전체를 어두운 배경으로 칠하지 않는다(인쇄용).
- **Don't:** 베이지·종이 질감·세리프 등 기존 포트폴리오의 에디토리얼 스타일을 가져오지 않는다.
- **Don't:** Pretendard처럼 Google Fonts에 없는 폰트를 쓰지 않는다.
