---
name: product-design-author
description: "제품 PRD(+TRD)를 받아 기능 FRD 착수 전에 화면 설계를 두 단계로 고정한다 — (1) 와이어프레임: 플랫폼 전제·화면 인벤토리·핵심 흐름·화면별 우선순위 블록과 상태·비주얼 비중·컴포넌트 후보를 담은 도구 독립 SSOT WIREFRAMES.md를 쓰고 저해상도로 그린다, (2) 비주얼(선택): 강조 화면(랜딩·전환·공유)을 대상으로 브랜드 모티프·이미지 에셋 출처·인터랙티브 요소(기능/디자인 분류와 채택·보류·기각)·모션 원칙을 정하고 방향 시안 2~3개 비교 → 선택 → 하이파이로 VISUAL.md를 쓴다. 그리기는 디자인 도구(Pencil .pen 또는 Penpot — 프로젝트가 선택)로 하고 문서와 1:1 대조한다. 결과는 디자인 시스템 기반 작업(B-n)과 기능 FRD의 입력이 되며, 기능에 해당하는 인터랙티브 요소는 PRD FR 후보로 보고한다. \"와이어프레임 그려줘\", \"화면 설계\", \"화면 목록 정리\", \"화면 흐름 잡아줘\", \"UX 흐름\", \"디자인 시작 전 화면 구성\", \"Pencil로 와이어프레임\", \"비주얼 디자인\", \"하이파이 시안\", \"브랜드 모티프 정하기\", \"랜딩 디자인 고도화\", \"WIREFRAMES 업데이트\", \"기존 디자인으로 WIREFRAMES 만들기\" 요청에서 사용한다. 디자인 파일만 있고 문서가 없으면 기존 프레임을 초안 재료로 읽어 문서를 먼저 만든다 — 이후 SSOT는 문서이고 프레임은 시각 참고다. 디자인 시스템 자체(방식·범위·컴포넌트 층·패키지 경계·멀티플랫폼 공유 전략·토큰 SSOT·테마·도구)를 정하는 일은 이 스킬이 아니라 devoks-sdlc:product-trd-author(TRD §2.1)가 맡는다. 화면 하나의 동작 규칙은 devoks-sdlc:feature-frd-author, 시안을 코드로 옮기는 일은 devoks-sdlc:feature-workflow-runner(FRD §6에 시안)가 맡는다."
argument-hint: "[phase=<wireframe|visual> (default: wireframe)] [src=<PRD 경로> (default: <out>/PRD.md)] [out=<디렉터리> (default: docs/product)] [tool=<pencil|penpot|figma|none> (default: pencil)]"
metadata:
  author: ridsync
  version: 1.5.1
---

# product-design-author — 제품 화면 설계 (와이어프레임 → 비주얼)

PRD는 "무엇을", TRD는 "어떤 구조로"를 정했지만 **화면에 무엇을 어떤 순서로, 어떤 인상으로 보여 줄지**는 비어 있다. 이 공백을 둔 채
기능마다 FRD를 쓰면 화면 상태가 제각각 정해지고, 디자인 시스템은 범위 없이 만들어지며, 와이어프레임을 그대로 구현한 화면은
정돈됐지만 밋밋하다. 이 스킬은 FRD 착수 전에 와이어프레임으로 구조·흐름을 검증하고, 강조 화면은 비주얼 단계에서 방향을 정해
디자인 시스템과 FRD의 입력을 만든다.

```
PRD + TRD(§2.1) ─▶ phase=wireframe ─▶ WIREFRAMES.md (+ <out>/design/wireframes.pen)
                         └─(강조 화면 있음)─▶ phase=visual ─▶ VISUAL.md (+ <out>/design/visual.pen)
   디자인 시스템 B-n FRD ◀── WIREFRAMES §5 컴포넌트 후보 + VISUAL §7 기준값 → DESIGN.md
   화면 F-n FRD        ◀── WIREFRAMES §4 화면 상태 (+ VISUAL 하이파이)
   PRD FR 후보          ◀── VISUAL §4 기능 분류 인터랙티브 요소 (보고만)
```

## 범위 (중요)

| 입력 | 쓸 스킬 |
|---|---|
| PRD가 있고 사용자 화면이 있는 제품의 화면 목록·흐름·와이어프레임 | **이 스킬** (`phase=wireframe`) |
| 와이어프레임 이후 강조 화면의 비주얼 방향·하이파이·모티프·에셋·인터랙티브 요소 | **이 스킬** (`phase=visual`) |
| PRD·TRD 변경, 화면·디자인 변경 요청 반영 | **이 스킬** (갱신 모드) |
| 디자인 시스템 방식(컴포넌트 기반·컴포넌트 층·패키지 경계·멀티플랫폼 공유 전략·토큰 SSOT·테마·디자인 도구) | `devoks-sdlc:product-trd-author` §2.1 |
| 토큰 이름·컴포넌트 계약(`DESIGN.md`) | 디자인 시스템 B-n → `devoks-sdlc:feature-frd-author` |
| 화면 하나의 동작 규칙·EARS AC | `devoks-sdlc:feature-frd-author` (W-n 상태를 입력으로) |
| 시안을 코드로 구현 | `devoks-sdlc:feature-workflow-runner`(FRD §6에 시안 — 구현은 `code-implementer`) · 이슈가 있으면 `devoks-sdlc:new-feature-by-github-issue` |
| PRD가 없음 | `devoks-sdlc:product-interview` → `product-prd-author` 먼저 |

- 하지 않는 것: 토큰 이름·컴포넌트 API, EARS AC, 엔드포인트, 코드·스캐폴딩, PRD·TRD·FEATURES.md 수정(영향만 보고). 와이어프레임 단계에서는 색·폰트·브랜드도 다루지 않는다(비주얼 단계 몫).

## 호출 방법

```
/devoks-sdlc:product-design-author [phase=<wireframe|visual> (default: wireframe)] [src=<PRD 경로> (default: <out>/PRD.md)] [out=<디렉터리> (default: docs/product)] [tool=<pencil|penpot|figma|none> (default: pencil)]
```

> 표기: `key=값` 필수 · `[key=값]` 선택 · `(default: X)` 미지정 시 X로 진행.

- 산출물: `phase=wireframe` → `<out>/WIREFRAMES.md`(+ 디자인 파일), `phase=visual` → `<out>/VISUAL.md`(+ 디자인 파일). 같은 문서가 이미 있으면 **갱신 모드**. 문서는 없고 디자인 파일만 있으면 일반 작성에 "기존 디자인이 있을 때" 입력 규칙을 더한다.
- 디자인 파일 경로 — 위에서부터 처음 해당하는 것을 쓴다: ① 기존 문서 frontmatter `design_file`, ② 저장소에 이미 있는 디자인 파일(예: `docs/design/wireframes.pen` — 기존 경로를 옮기지 않는다), ③ 기본값 `<out>/design/wireframes.pen`·`<out>/design/visual.pen`(`<out>` 이름이 이미 `design`이면 `design/`을 한 번 더 붙이지 않고 `<out>/` 바로 아래). `design_file`은 문서 위치 기준 상대 경로로 적는다(예: 같은 디렉터리면 `./wireframes.pen`).
- "비주얼 디자인", "하이파이", "모티프" 같은 요청이면 `phase`가 없어도 `visual`로 본다. `phase=visual`인데 `WIREFRAMES.md`가 없으면 멈춘다 — 구조 없이 그린 비주얼은 검증할 기준이 없다. HITL이면 와이어프레임 단계를 제안하고 동의하면 `phase=wireframe`으로 바로 이어서 진행, 비-HITL이면 중단·보고.
- `tool=none`: 문서만 쓴다(디자인 도구가 없거나 비-HITL 실행). 이후 같은 문서로 `tool=pencil`·`tool=penpot`·`tool=figma`로 재실행하면 그리기만 이어서 한다.
- 도구 어댑터: `pencil` → `references/tool-pencil.md`, `penpot` → `references/tool-penpot.md`, `figma` → `references/tool-figma.md`. 어느 도구도 이 스킬이나 프로젝트에 고정되지 않는다 — 프로젝트가 TRD §2.1이나 `tool` 인자로 고른다. 문서 형식은 도구와 무관하다 — 다른 도구는 어댑터 파일만 추가한다.

## 절차 — phase=wireframe

### 0. 입력 수집 · 모드 판별

- PRD(`src`)와 같은 디렉터리의 `FEATURES.md`를 읽는다. PRD가 없으면 멈추고 PRD부터 안내한다 — 아이디어만 있으면 `product-interview`, 기획 메모가 있으면 `product-prd-author`. 시나리오 없이 그린 화면은 근거가 없다.
- `<out>/TRD.md`가 있으면 §2.1 UI 기반(플랫폼·뷰포트·컴포넌트 기반·디자인 도구)을 따른다. §2.1 값이 `제안` 상태면 제안값으로 쓰고 §1에 "(TRD 제안)"으로 표시한다. 없거나 §2.1이 비었으면 PRD §7 제약에서 플랫폼을 가정하고 §7 오픈 이슈에 "TRD §2.1 미정"을 남긴다. TRD §2.1의 디자인 도구가 `tool` 값(`pencil`·`penpot`·`figma`·`none`)으로 대응되고 서로 다를 때만 HITL에서 확인한다 — 대응되지 않는 서술(예: "디자이너 도구 미정")이면 `tool`을 따른다.
- 사용자 화면이 없는 제품(API·배치 전용)이면 쓰지 않고 그 판단을 보고한다.
- 저장소에 기존 화면 코드가 있으면(brownfield) 라우트·페이지 목록을 가볍게 훑어 현행 화면을 W-n에 "현행"으로 표시한다 — 재설계 대상은 PRD 요구와 닿는 화면만.
- `<out>/WIREFRAMES.md` 존재 → 갱신 모드로. 없고 디자인 파일(위 경로 ②, 또는 사용자가 알려 준 디자인 파일)에 화면 프레임이 이미 있으면 → 일반 작성으로 가되 아래 "기존 디자인이 있을 때" 규칙으로 프레임을 초안 재료로 읽는다.

### 1. 범위 제안 — 한 메시지로

`references/design-guide.md` §2를 따른다. **플랫폼 전제**(주 타깃 플랫폼·역할별 기기·기준/보조 뷰포트)를 맨 앞에 두고, 화면 인벤토리 초안·그릴 핵심 흐름·충실도·도구 사전 조건·제외 화면을 **한 메시지에** 담아 확인받는다. 사용자는 "좋아"나 고칠 줄만 답하면 된다.
- 플랫폼 전제는 TRD §2.1이 확정이면 인용만 하고, `제안`이거나 TRD가 없으면 첫 확인 항목으로 묻는다 — 확인 전에는 인벤토리를 확정하지 않는다. 논의 결과가 TRD와 다르면 보고에 "TRD §2.1 갱신 필요"를 남긴다(TRD는 고치지 않는다).
- **비-HITL**(서브에이전트 위임, `/loop`, 자동 파이프라인, 사용자가 묻지 말라고 한 경우): 묻지 않는다. 제안 범위로 진행하고 보고에 확인 목록을 남긴다. 플랫폼 전제가 확정되지 않았으면 보고 첫머리에 blocker로 남긴다.
- 화면 구성을 바꾸는 PRD 미결 질문(Q-n)이 있어도 멈추지 않는다 — 제안값으로 가정해 같은 메시지에서 확인한다(가이드 §2).

### 2. WIREFRAMES.md 작성

`assets/WIREFRAMES.template.md` 골격을 따른다(헤더 구조를 바꾸지 않는다 — 갱신 모드·FRD·디자인 시스템 B-n·비주얼 단계가 이 구조를 참조한다). 규칙은 가이드 §3~§5.
- 모든 W-n은 F-n/FR-n·S-n으로 역추적되고, 화면이 있는 모든 MVP F-n은 W-n을 가진다.
- 화면마다 우선순위 블록(실제 핵심 문구 초안)·주요 동작 1개(동작마다 확인 여부·결과)·상태(기본/로딩/빈/오류/확인·피드백 + 해당 게이트)·검증할 제약·**비주얼 비중**(표준/강조 — 가이드 §4)을 쓴다.
- §5 컴포넌트 후보는 2화면 이상 또는 변형 3개 이상만, 역할 이름으로, 층 태그(`primitive`/`domain` — feature 층은 제외)를 붙여서(가이드 §5).

### 3. 그리기 — 도구 어댑터

`tool=none`이면 건너뛴다. `tool=pencil`이면 `references/tool-pencil.md`, `tool=penpot`이면 `references/tool-penpot.md`, `tool=figma`이면 `references/tool-figma.md`의 §2~§4 순서대로: 사전 조건 확인(열린 `.pen`·연결된 Penpot 파일·접근 가능한 Figma 파일(또는 새로 만들 팀)이 없으면 HITL은 한 번 요청, 비-HITL은 건너뜀) → **도구 공식 가이드 선행 로드**(Pencil `read_skill` / Penpot `high_level_overview`·`penpot_api_info` / Figma 공식 스킬 `figma-use`·`figma-generate-design`) → lo-fi 회색조로 W-n 프레임 작성 → 프레임 목록을 문서 §2와 1:1 대조.
그리지 못했으면 문서는 그대로 완성하고 보고에 이유와 재실행 방법을 남긴다.

### 4. 검증 → 보고

§4 "검증할 제약"을 판정해 §6에 남기고(미작도면 "판단 불가 — 미작도"), 가이드 §7 체크리스트를 돌려 고친 뒤 보고한다.
보고: 산출물 경로, 모드, 화면 수·프레임 대조 결과, §6 결과 중 PRD·TRD 영향(갱신 필요 항목), 확인 목록(착수를 막는 것 먼저), 다음 단계 — TRD가 없으면 먼저 `/devoks-sdlc:product-trd-author`(§2.1 확정·디자인 시스템 B-n 생성). **강조 화면이 있으면** `/devoks-sdlc:product-design-author phase=visual`, 그다음 디자인 시스템 B-n(`FEATURES.md` 기반 구역의 시드로 `/devoks-sdlc:feature-frd-author frd=<시드>`, 시드가 없으면 "TRD 갱신 필요") → MVP 화면 F-n FRD(W-n을 관련 문서로).
`WIREFRAMES.md`는 `version: 0.1.0`, `status: draft`로 시작한다.

## 절차 — phase=visual

`references/visual-guide.md`가 규칙의 SSOT다. 와이어프레임은 그대로 UI가 되지 않는다 — 이 단계는 강조 화면의 인상과 디자인 시스템 기준값을 정한다.

1. **입력 점검**(가이드 §3 표): `WIREFRAMES.md`(없으면 위 규칙), PRD 지표·가정, TRD §2.1(없어도 진행 — 모션 구현 수단은 preset 기본값·§9). WIREFRAMES 플랫폼 전제가 미확정이면 결정 라운드 첫 항목. 비주얼 비중 "강조" 화면을 대상으로 잡고, 비중이 없으면 제안 + "WIREFRAMES 갱신 필요", 강조할 화면이 없으면 단계 건너뛰기를 제안한다. `VISUAL.md`가 있으면 갱신 모드.
2. **결정 라운드 — 한 메시지**(가이드 §2·§4): 대상 화면·브랜드 모티프(적용 지점 포함)·이미지 에셋 출처(추천+되돌리는 조건)·인터랙티브 요소 후보 표(분류 + 채택 추천 — 가이드 §5)·방향 시안 2~3개 콘셉트·도구 사전 조건·브랜드 자산 사실 질문을 번호별 결정 항목으로 묻는다.
3. **방향 시안 라운드**: 같은 대표 화면 1개를 방향마다 그려 나란히 비교하고 선택받는다(어댑터 §5 — `tool-<도구>.md`).
4. **하이파이 라운드**: 선택한 방향으로 대상 화면을 그리고 프레임을 §6과 1:1 대조한다.
5. **VISUAL.md 작성**: `assets/VISUAL.template.md` 골격. §7에는 시안이 쓴 기준값만(토큰 이름·API 금지) — 색은 용도(text/fill/surface/decorative)와 대비율을 계산해 함께 적고 미달 값을 처리한다(가이드 §7), §8에는 PRD FR 후보·TRD §2.1 반영 대상(디자인 도구·에셋 형식·모션 구현 수단 — 비주얼 결정 자체는 ADR이 아니다, 가이드 §8).
6. **보고**: 결정 요약, 방향 선택 결과, 하이파이 프레임 대조, PRD·TRD 갱신 필요 항목, 보류 요소와 확장 지점, 다음 단계 — TRD가 없으면 먼저 `/devoks-sdlc:product-trd-author`, 기능 요소를 채택·보류했으면 `/devoks-sdlc:product-prd-author`(갱신 모드)로 FR 반영 → 디자인 시스템 B-n(입력: WIREFRAMES §5 + VISUAL §7) → 화면 F-n FRD.
- **비-HITL**: 결정은 `proposed`로 쓰고, 그릴 수 있으면 방향 시안까지만 그린다. 방향 선택·하이파이는 하지 않고 보고 첫머리에 "방향 선택 필요 — 하이파이·디자인 시스템 B-n 보류"를 blocker로 남긴다.
- 화면 구조를 바꾸고 싶어지면 VISUAL에서 바꾸지 않는다 — "WIREFRAMES 갱신 필요"로 보고한다.

## 기존 디자인이 있을 때 — 초안 재료로 읽기

별도 모드가 아니라 위 일반 절차(wireframe §1~§4, 이어서 visual)의 **입력 규칙**이다. 문서보다 디자인이 먼저 있는 프로젝트(이 스킬 도입 전 착수, 디자이너가 먼저 작업 등)에서만 적용한다.

> **원칙: 문서가 SSOT, 프레임은 시각 참고.** 기존 프레임은 문서 초안의 재료로 **이번 한 번** 읽는다. 문서가 확정된 뒤에는 구현·FRD·검증 모두 문서를 따르고, 프레임은 배치·인상을 확인하는 참고로만 쓴다. 캔버스를 바꾸고 싶으면 갱신 모드(문서 먼저)로 다룬다. 규칙: 가이드 §9.

1. **읽기** — 어댑터(`tool-<도구>.md` §7)로 프레임 목록·블록 순서·문구를 읽는다. 읽을 수 없으면(디자인 도구 MCP 없음·파일 미오픈·비-HITL) PRD만으로 추측해 쓰지 않고 멈춰 보고한다. 보고에는 재실행 방법(파일을 열고 HITL로 실행)을 남긴다.
2. **프레임 커버리지 표 — §1 범위 제안에 함께 담는다** — **모든 최상위 프레임**을 다음 중 하나로 배정한다: `W-n`(화면) / `W-n 상태` / `W-0`(반복 영역 — 헤더·내비·푸터 등의 셸 변형, 확인 모달 같은 W-0 상태 프레임 포함) / `VISUAL §6`(하이파이) / `제외 — 사유`. PRD 근거를 못 찾은 프레임은 `미확정 (PRD 근거 없음)`으로 둔다. 같은 메시지에 다음도 담는다: PRD에는 있는데 프레임이 없는 화면(신규 W-n 후보), 프레임 이름 변경 여부(기본은 유지하고 매핑만), 디자인 이후 생긴 결정 중 문서에 넣을 것. **배정되지 않은 프레임이 0이어야 다음으로 간다** — 앱 셸·하이파이처럼 "화면이 아닌 프레임"이 빠지는 것을 이 점검 하나로 막는다.
3. **작성** — §2 템플릿으로 WIREFRAMES.md를 쓴다. 이미 그린 화면은 캔버스 내용을 옮기고, 캔버스에 없는 칸(상태·검증할 제약·비주얼 비중)은 제안으로 채운다. 새 W-n은 문서부터 쓰고 그린다. 마지막에 전체 프레임을 §2와 1:1 대조한다.
4. **하이파이 → 같은 실행에서 visual까지(HITL)** — `VISUAL §6`에 배정된 프레임이 있으면 WIREFRAMES 확인 뒤 VISUAL.md를 이어서 쓴다. 결정·방향 시안 라운드는 건너뛴다. 이미 그린 방향은 `VD-n accepted (기존 디자인)`으로 기록하고, 모티프·에셋·인터랙티브 요소는 캔버스에 보이는 것만 기록한다(대안·이유가 없으면 `미확정`). §7 기준값은 시안 값을 읽고 대비율 판정은 그대로 한다. §6 "구성" 칸에는 lo-fi와 달라진 배치·강조 숫자·섹션 묶음을 **문장으로** 적는다 — 구현과 FRD AC가 따르는 것은 프레임 경로가 아니라 이 문장이다.
   - 사용자가 미루거나 비-HITL이면: 해당 W-n을 비주얼 비중 "강조"로 두고, §7에 `WQ-n 하이파이 미문서화 — <프레임> · 막는 것: <F-n> FRD`를 남긴다. 그러면 `feature-frd-author` 착수 점검 ③이 그 F-n에서 잡는다. 맡을 F-n이 없으면 보고에 "FEATURES 등재 필요"를 적는다(`../feature-workflow-runner/references/traceability.md` "미룬 일의 담당 ID").
5. **보고** — wireframe 보고 항목에 다음을 더한다: 프레임 커버리지(배정 수·제외 수·PRD 근거 없음 수), 이름 변경 여부, 하이파이 처리(VISUAL.md 작성 / 미룸 — WQ-n), "이후 SSOT는 문서 — 프레임은 시각 참고".

## 갱신 모드

PRD·TRD(·WIREFRAMES) 버전이 frontmatter보다 높거나 화면·디자인 변경 요청이 오면, 변경 목록(W-n·VD-n·IX-n과 연쇄 영향 — FRD·디자인 시스템 B-n)을 만들어 **확인 후** 쓴다(비-HITL이면 보고만). 문서를 먼저 고치고 디자인 파일을 맞춘다. 삭제한 W-n은 `dropped`, 바뀐 비주얼 결정은 `superseded`로 남긴다. 상세: 가이드 §8, 비주얼 가이드 §10.

## 완료 기준

**wireframe**
- 모든 W-n이 F-n/FR-n·S-n으로 역추적되고, 화면이 있는 MVP F-n이 모두 W-n을 가진다.
- 모든 핵심 시나리오가 §3 흐름에 있고, 모든 W-n에 우선순위 블록·주요 동작(확인 여부·결과)·상태(확인·피드백 포함)·검증할 제약·비주얼 비중이 있다.
- 확인 모달을 쓰면 (그렸을 때) W-0 확인 모달 프레임(또는 배치가 다른 `<동작> 확인`)이 있고, 확인 모달·토스트를 쓰면 §5에 공용 오버레이 후보가 있다(가이드 §6).
- §5 컴포넌트 후보가 층 태그(primitive/domain)와 함께 있고(feature 층 없음), 색·토큰 값·EARS AC·엔드포인트가 없다.
- `tool=pencil`·`tool=penpot`·`tool=figma`로 그렸으면 프레임과 §2가 1:1로 대조됐다 / 그리지 못했으면 이유와 재실행 방법이 보고에 있다.
- 플랫폼 전제(주 타깃·역할별 기기·뷰포트)가 확인됐거나 TRD 확정값을 인용했다 / 미확정이면 blocker로 보고했다.
- 범위 확인은 한 메시지로 묶였다(HITL) / 확인 목록이 보고에 있다(비-HITL).
- 기존 디자인을 읽었으면 모든 최상위 프레임이 W-n·상태·W-0·VISUAL §6·제외(사유) 중 하나에 배정됐다(미배정 0). 하이파이 프레임이 있었으면 VISUAL.md를 같은 실행에서 썼다 / 미뤘으면 해당 W-n이 "강조"이고 §7에 담당 ID가 붙은 WQ-n이 있다.
- 담당 ID 없는 `후속`·`추후` 표기 0건(WIREFRAMES·VISUAL 모두).

**visual**
- 대상이 강조 화면으로 한정되고, 모티프·에셋 출처에 대안·이유·되돌리는 조건이 있다.
- 모든 인터랙티브 요소에 분류와 채택 결정이 있고, 기능 채택·보류는 PRD FR 후보로, 보류는 확장 지점과, 기각은 이유와 함께 보고됐다.
- 방향 시안 비교 후 선택된 방향으로 하이파이가 그려졌다 / 비-HITL이면 blocker로 보고했다 / 그리지 못했으면 이유와 재실행 방법이 보고에 있다.
- §7에 기준값만 있고 WIREFRAMES의 화면 구조를 바꾸지 않았다.
- §6 하이파이 화면마다 "구성" 칸(lo-fi 대비 달라진 배치·강조·묶음)이 문장으로 채워졌다.
- §7 색 기준값마다 용도·대비율이 있고, text 4.5:1(큰 글자 3:1)·정보 fill과 조작 요소 경계 3:1(WCAG 1.4.3·1.4.11) 미달 값은 decorative 재분류 또는 대체값 제안으로 처리됐다.

> 와이어프레임 규칙: `references/design-guide.md` · 비주얼 규칙: `references/visual-guide.md` · 도구별 절차: `references/tool-pencil.md`·`references/tool-penpot.md`·`references/tool-figma.md`
