---
name: feature-workflow-runner
description: FRD(기능 요구서) 초안을 받아 정련된 FRD를 완성하고, 이를 추적 가능한 PLAN(작업 분해)으로 만든 뒤, 각 태스크를 의존성 순서대로 단계 실행하는 통합 워크플로. EARS Acceptance Criteria, REQ/AC/CTR/EDGE↔TASK 추적성, `[P]` 병렬 마커, 커밋 단위 묶기, PLAN 체크박스 기반 진행 추적을 한 흐름으로 묶는다. "FRD 초안 줄게 PLAN 짜고 진행해줘", "기능 요구서를 작업으로 분해", "스펙→태스크 분해 후 단계 실행", "PLAN 만들고 태스크 추적하며 구현", "FRD/PLAN 워크플로" 같은 요청에서 사용한다. 단계별로 따로 돌리고 싶으면 devoks-sdlc:feature-frd-author / devoks-sdlc:feature-plan-author / devoks-sdlc:feature-plan-executor 를 쓴다.
argument-hint: "[frd=<초안 경로|본문> (default: 대화 초안)] [out=<디렉터리> (default: 워크스페이스)]"
metadata:
  author: ridsync
  version: 1.20.0
---

# feature-workflow-runner

FRD 초안 → **정련 FRD → PLAN(작업 분해) → 태스크 단계 실행 → 마무리** 를 끊김 없이 잇는 4 Phase 통합 워크플로.
요구사항이 빠짐없이 작업으로 변환되고(추적성), 작업이 되돌릴 수 있는 커밋 단위로 묶이며(분리), 진행 상태가
세션을 넘어 유지되도록(PLAN.md SSOT) 한다.

## 왜 이 워크플로우인가

거친 아이디어에서 바로 코딩에 들어가면 (1) 빠진 요구사항이 구현 끝에 드러나고, (2) 거대한 단일 커밋이
되어 리뷰·롤백이 어렵고, (3) 어디까지 했는지 추적이 안 된다. 이 스킬은 **EARS로 요구를 검증 가능하게
고정 → 각 작업에 `traces`를 달아 커버리지를 보장 → 커밋 단위로 묶기 → PLAN 체크박스로 진행을 영속**시켜
이 세 실패를 막는다. FRD/PLAN은 사람이 읽는 산출물이자 에이전트가 재개 가능한 상태 저장소다.

## 호출 방법

```
/devoks-sdlc:feature-workflow-runner [frd=<초안 경로|본문> (default: 대화 초안)] [out=<디렉터리> (default: 워크스페이스)]
```

> 표기: `key=값` 필수 · `[key=값]` 선택 · `(default: X)` 미지정 시 X로 진행.

- `frd` 없으면 현재 대화에서 초안을 받는다.
- `out` 없으면 기본 워크스페이스 **`docs/workspace/{date}-{feature-name}/`**. → `references/output-location.md`
- 워크스페이스에는 `FRD.md`·`PLAN.md`와 입력 초안·리소스 사본을 모은다. **생성/수정 코드는 워크스페이스가 아니라 프로젝트 본래 위치**에 둔다.

## 핵심 원칙

- **추적성 우선** — 모든 `AC/CTR/EDGE`는 최소 한 Task의 `traces`에 등장한다(누락 0). 근거 없는 Task도 두지 않는다.
- **검증 가능한 요구** — AC는 EARS로 써서 그대로 테스트가 된다. 통과/실패를 판정 못 하는 문장은 요구가 아니다.
- **설계는 제안 후 확인** — 요구 누락은 묻고(추측 금지), 설계 공백은 합리적 안을 먼저 제안한 뒤 확인한다. 복잡도 임계 초과 시(신호 목록·기준: `references/design-spec.md`) FRD §4에 컴포넌트 구조·패턴(`DSN`)·모듈 배치를 채운다.
- **증분 분해·커밋 단위** — 머지해도 안 깨지는 크기로 쪼개고, 커밋 메시지 한 줄로 설명되고 따로 되돌릴 수 있는 단위로 묶는다. GitHub PR은 기본 1개이고, 나눌 이유가 있고 앞 PR만 병합해도 안전할 때만 N개로 나눈다.
- **PLAN이 진행 SSOT** — 완료는 검증 통과 후에만 `[x]`. 세션 도구는 미러일 뿐 PLAN을 이긴다.
- **실행은 태스크까지** — 구현 착수 전 브랜치·이슈 사전체크(제안→확인→적용) 후, 태스크 구현·검증은 `size` 라우팅(S 직접/M 위임/L 분해 재검토)에 따라 `code-implementer` 위임(기본 경로)·직접 실행으로 처리하고, 리포트 판정·인계 노트 윈도잉·진행 갱신은 메인 루프가 수행. → `references/branch-issue-precheck.md`, `references/task-delegation.md`. 태스크 실행 중에는 사용자가 착수 때 고른 커밋 방식 외의 커밋과 푸시·PR·타 커맨드 오케스트레이션을 하지 않는다(`references/commit-units.md`). **단 Phase 4 마무리에서 사용자가 AskUserQuestion으로 명시 선택한 항목**(검증·리뷰·테스트·커밋·PR)은 메뉴 순서대로 위임 실행한다(HITL 선택 실행 — `references/post-implementation-checklist.md`).
- **읽기 전 변경 금지 + 재사용 우선** — 손대기 전 관련 코드를 읽고, 기존 유틸/훅/패턴을 먼저 찾아 재사용한다.

## 자산 · 레퍼런스

| 파일 | 언제 읽나 |
|------|-----------|
| `assets/FRD.template.md` | Phase 1 — 정련 FRD 골격 |
| `assets/PLAN.template.md` | Phase 2 — PLAN 골격 |
| `references/ears-acceptance-criteria.md` | Phase 1 — AC를 EARS로 쓸 때 |
| `references/design-spec.md` | Phase 1 — §4 설계 스펙(컴포넌트/패턴/배치)·`DSN`·능동 제안 절차 |
| `references/adr-guide.md` | Phase 1·3 — `DSN` ADR 승격·구현 중 결정의 ADR 후보 판정·형식(`assets/ADR.template.md`)·`docs/decisions/` 규칙 |
| `references/traceability.md` | Phase 2·4 — `traces` 커버리지 검증(누락 0) |
| `references/task-pr-splitting.md` | Phase 2 — Task 분해·`[P]`·`size`/`test` 부여 기준·커밋 단위·GitHub PR 기준·의존성 그래프 |
| `references/progress-tracking.md` | Phase 1·2·3 — FRD/PLAN 승인 전환, PLAN 체크박스/status 갱신, 재개 절차 |
| `references/branch-issue-precheck.md` | Phase 3 — 구현 착수 전 브랜치·이슈 사전체크(제안→확인→적용) |
| `references/commit-units.md` | Phase 3 — 커밋 방식 확인·커밋 단위 경계 처리·`base_commit`·PR 경계와 다음 PR 브랜치 |
| `references/task-delegation.md` | Phase 3 — `code-implementer` 위임 프로토콜(`size` 라우팅·공통 예외 ③·손익분기·입력 계약·done/blocked 리포트·결정 공백 게이트·인계 노트 윈도잉·에스컬레이션) |
| `references/output-location.md` | 시작 시 — 산출물 워크스페이스 경로 규칙(문서/코드 분리) |
| `references/post-implementation-checklist.md` | Phase 4 — 구현 완료 후 다음 단계(검증/리뷰/보안/테스트/커밋/PR) 표준 체크리스트 |
| `references/example-walkthrough.md` | 막힐 때 — 도메인 중립 FRD→PLAN 완성 예시 |

---

## Phase 1 — FRD 정련

거친 초안을 `assets/FRD.template.md` 형식으로 완성한다.

> **규칙 SSOT는 `devoks-sdlc:feature-frd-author`다.** 이 Phase는 그 스킬의 Phase 0(의도·방향 게이트)과 절차 0~7을 그대로 따른다 — 입력 양식(`../feature-frd-author/assets/FRD.intake.md`) 인식, 인터뷰 진입 조건(Outcome·User 공백·방향 갈래일 때만, Success·Non-goals만 비면 제안 후 일괄 확인), 시드의 `미확정`·`제안` 값 재확인, 제품 TRD 준수, FEATURES 미등재 안내 모두 포함. 아래는 실행 순서 요약이며, 판정 기준이 다르게 읽히면 frd-author가 이긴다 — 규칙을 여기에 다시 서술하지 않는다(2026-10-29 게이트 변경이 이 파일에 반영되지 않아 drift가 났던 재발 방지).

0. **워크스페이스 확정 · 초안 원문 보존** — feature-name·date(`yyyyMMdd`)로 `out` 기본 경로 `docs/workspace/{date}-{feature-name}/` 를 정한다(디렉토리명·날짜·`assets/` 레이아웃 SSOT는 `references/output-location.md`). 시안·시각 리소스 사본은 **`<out>/assets/`** 에 `RES-ASSET-NNN_<slug>` 네이밍으로 저장하고(시안 외 대용량·저장소 안 리소스는 경로만 기록), FRD §6.3 Assets 표 ID와 일치시킨다. **본문으로 받은 거친 초안은 `<out>/FRD.draft.md` 로 원문 그대로 보존**한다: 짧은 출처 헤더(어떤 스킬·호출에서 받았는지) + 초안 원문 verbatim, 정련 중 사용자 확인으로 확정된 결정은 같은 파일 하단에 누적(추측 금지). 정련 결과는 `FRD.md`. → 형식 근거는 `references/output-location.md`(SSOT). 초안이 `## 기능 정련 요약` 형식이면 frd-author 절차 0의 입력 처리 규칙을 따른다. `FRD.draft.md`가 이미 있으면 덮어쓰지 않고 먼저 읽는다.
1. 초안에서 Goal(대상 사용자·Why now·Success·Non-goals 포함)·Context·요구사항 후보를 추출한다.
2. 각 요구사항을 `REQ-xxx` + EARS `AC-xxx-y` 로 정형화한다(정상 경로 + 예외 경로 최소 1쌍). → `references/ears-acceptance-criteria.md`
3. 수치·세팅·상태전이를 §5 Contract(`CTR-xxx`)로 빼고, Edge Case를 §8(`EDGE-xxx`)로 정리한다. 요구가 **기존 데이터의 특정 필드/형태**에 의존하면 실환경에 그 형태가 실제로 존재하는지 확인하는 EDGE를, **상태 확정·I/O를 유발하는 반복 트리거 조작**(`.claude/refs/interaction-integrity.md` §1 적용 대상)을 포함하면 연타 시 기대 동작 EDGE를 반드시 추가한다(판정·기재 기준은 `devoks-sdlc:feature-frd-author` 절차 4와 동일).
4. §6 Resources(참고 코드·외부 문서·시안·API)와 §7 Constraints(위험/의존 제약·기술 제약)를 채운다(제품 TRD가 있으면 frd-author 절차 5대로 참조). 커밋 단위와 GitHub PR 병합 방식은 이 단계에서 정하지 않는다(PLAN 단계 — `references/task-pr-splitting.md`).
5. **§4 설계 스펙** — 제품 TRD가 있으면 그 구조 안에서(frd-author 절차 6). 복잡도 임계 초과 시 코드 패턴을 먼저 탐색(기존 상태관리·훅·유틸·모델)하고 **설계안을 제안·확인**한 뒤 컴포넌트 구조·패턴(`DSN`)·모듈 배치를 채운다. 단순 기능은 §4.1만 간결히(화면 기능은 §4.5 재사용 표까지). → `references/design-spec.md`
6. **누락 슬롯은 한 번에 모아 사용자에게 확인**한다(추측 금지 — 요구는 묻고, 설계는 제안 후 확인). **AC 리뷰(EARS 문장 그대로, 개수로 분할하지 않음)를 보여 주고 명시 승인을 받은 뒤** 쓴다(형식·승인 규칙: `references/ac-review.md`). 프레임 없는 W-n의 화면 기능은 AC 리뷰 전에 작도한다(frd-author 절차 7 "프레임 선행"). 검증되지 않은 가정·보류 질문은 §10에 남긴다. 여기서 모아 묻는 것은 슬롯·정책과 Success·Non-goals 제안값이고, 의도 수준 공백(Outcome·User·방향)은 frd-author Phase 0 게이트가 맡는다. 확정되면 `<out>/FRD.md` 작성.

완료 기준: §1에 대상 사용자·Success·Non-goals(최소 1개)가 있고 §10이 채워짐(없으면 "없음"). 모든 REQ가 검증 가능한 AC를 갖고, 측정값은 CTR로, 예외는 EDGE로 분리됨. 기존 데이터 의존 요구·반복 트리거 조작 요구는 각각 해당 EDGE가 최소 1개 있음. 복잡도 임계 초과 기능은 §4 설계 스펙(컴포넌트/패턴/배치)이 채워지고 확인됨. ID 체계(`REQ`/`AC`/`CTR`/`EDGE`/`DSN`)가 일관되어 다음 단계(PLAN)의 `traces`로 바로 인용 가능. `FRD.md` 작성 시 frontmatter `status` — AC 승인 받았으면 `approved`, 아니면 `review`(§9 "AC별 검증 방법" 표·Success↔AC 연결 포함), FEATURES 시드 입력이면 FRD `feature:` 기입 + 백로그 행 `📝 frd`. → `references/progress-tracking.md`

## Phase 2 — PLAN 작성

`<out>/FRD.md` 를 `assets/PLAN.template.md` 형식의 작업 분해로 변환한다.

0. **FRD 승인 처리** — `FRD.md` 로드 시 frontmatter `status`가 `review`이면 `approved`로 갱신(FRD 최종 상태)하고 PLAN §1에 "FRD AC 사용자 미검토" 한 줄을 남긴다(이미 `approved`면 해당 없음). → `references/progress-tracking.md`
1. Approach를 1~2문장으로, GitHub PR 병합 방식을 적는다(§1 — 기본 1개). Resource Check(§2)는 FRD §6에서 가져온다.
2. 요구사항을 Task로 쪼갠다: 단일·검증가능·증분. 각 Task에 `TASK-ID`, (가능하면) `[P]`, `size`(S/M/L — 실행 라우팅 신호, 애매하면 M, `L`은 분해 재검토), `test`(required/skip/e2e — 테스트 필요 여부, 애매하면 required, 신규 E2E는 별도 `e2e` Task), `file:`, `traces:` 부여. → `references/task-pr-splitting.md`
3. Task를 **커밋 단위**(`### 커밋 N — <커밋 메시지 초안>`)로 묶는다 — 작은 기능은 1개. FRD의 메모는 참고일 뿐, `task-pr-splitting.md` 「커밋 단위 기준」으로 이 단계에서 직접 판단하고 따로 묻지 않는다. PR 수는 같은 문서 「GitHub PR 기준」으로 정한다(기본 1개, N개는 사용자 확인 후). → `references/task-pr-splitting.md`
4. §4 의존성 그래프(mermaid, **사이클 금지**)와 §5 DoD를 작성한다.
5. **커버리지 검증**: FRD의 모든 `AC/CTR/EDGE`가 어떤 Task `traces`에 등장하는지 점검(누락 0). → `references/traceability.md` 의 comm 스크립트.
6. 확정되면 `<out>/PLAN.md` 작성. 누락이 있으면 담당 Task를 추가한 뒤에만 다음 단계로. 기존 PLAN.md가 `in-progress`이거나 미체크 Task가 남아 있으면 덮어쓰지 않는다(처리: `devoks-sdlc:feature-plan-author` 절차 7 "진행 중 PLAN 보호"와 동일).

완료 기준: 모든 Task가 `size:`·`test:`·`file:`·`traces:`를 가지고 ID 규칙(`TASK-\d+`)을 지킴, `size`/`test` 분포 자기점검 통과(기준: `devoks-sdlc:feature-plan-author` 완료 기준, 부여 기준 SSOT는 `references/task-pr-splitting.md`), `[P]`가 의존성 그래프와 모순 없음(병렬 Task는 서로를 가리키지 않음), 모든 Task가 커밋 단위에 속함(제목은 한 줄 커밋 메시지 초안·커밋 간 의존 단방향), §1에 "GitHub PR" 줄 존재, 커버리지 점검 출력 공백(누락 0) + DoD 섹션 존재. `PLAN.md` 작성 시 frontmatter `status: draft → approved`, FRD에 `feature:`가 있으면 백로그 행 `🗂️ plan`. → `references/progress-tracking.md`

## Phase 3 — 태스크 단계 실행

`<out>/PLAN.md` 를 SSOT로 의존성 순서대로 실행한다. → `references/progress-tracking.md`

1. PLAN을 읽어 미완 Task와 의존성 그래프를 파악, 세션 Task/Todo 목록을 PLAN에 맞춰 구성한다. PLAN `status`가 아직 `draft`이면 `approved`로 보정. → `references/progress-tracking.md`
2. **선행이 모두 `[x]`인 Task**를 골라 착수(세션 도구 in_progress). 앞 커밋 단위를 끝낸 뒤 다음 단위로 넘어가고, `[P]` Task는 같은 단위 안에서 순서를 바꿔도 된다.
3. **브랜치·이슈 사전체크(최초 1회)** — 첫 구현 착수 직전, 현재 브랜치·연결 이슈를 확인하고 브랜치명·이슈 초안을 제안한 뒤 사용자 확인 후 적용한다(모드 `full`; 선택지는 AskUserQuestion 단일선택 — `branch-issue-precheck.md` §4). 커밋 단위가 2개 이상이면 **커밋 방식**을 같은 호출에서 함께 묻고, 브랜치 적용 후 PLAN `base_commit`을 기록한다. → `references/branch-issue-precheck.md`, `references/commit-units.md`
4. 각 Task: **`size` 마커로 라우팅 후 구현·검증** — `S`는 메인 루프 직접, `M`(및 마커 없음)은 `code-implementer` 위임(기본 경로), `L`은 분해 재검토(못 쪼개면 §1에 기록된 사유로 갈림 — 판단 축은 직접, 스펙 닫힘 축은 위임), 공통 예외(③ 스펙 미완결·① tools 밖 도구·② 사용자 직접 요청)는 직접, `test: e2e` Task는 `size`와 무관하게 `test-writer` 위임. 위임 전 공통 예외 ③을 점검한다. 위임 시 Task 블록 원문·`plan`·`frd` 경로·`context`(인계 노트 윈도잉 적용)·`run`(비-HITL 실행이면 `non-hitl`)·`design`(화면 Task)을 주입하면, 에이전트가 코드 읽기→기존 패턴 재사용 구현→테스트/린트 검증(`test: required` Task는 AC ID를 테스트 설명에 박아 양방향 추적, `test: skip`은 테스트 작성 생략)까지 수행하고 done|blocked 리포트를 리턴한다. 한 번에 한 태스크만. → `references/task-delegation.md`
5. **리포트 판정 후 진행 갱신(메인 루프 수행)** — `done`은 검증 근거(실행 명령·**종료코드**·출력 **tail 1줄 원문**·포맷 실행 여부·`test: required` Task 시 테스트 파일·케이스명 — 하나라도 빠지면 done 아님, 재실행 트리거 해당 시 동일 명령 재실행)과 **결정 공백 게이트**(`없음(임의)`·신고 안 된 결정·AC 완결 대조) 통과 후에만 PLAN 체크박스 `- [ ]` → `- [x]`, frontmatter `status`를 `approved` → `in-progress`로(첫 착수 시), **인계 노트는 윈도잉 규칙에 맞게 수집해 다음 위임의 `context`에 주입**한다. `blocked`이면 `[x]`로 바꾸지 않고 에스컬레이션(스펙 문제(`kind: decision-needed` 포함)→사용자 확인·FRD 기록 후 재위임, 기계적 문제→직접 해소 후 재위임, 스코프 초과→인수·재분해), 막힌 이유를 명시한다.
6. **커밋 단위 경계** — 단위의 모든 Task가 `[x]`이면 경계 검증 후 착수 때 고른 방식대로 커밋한다(고르지 않았으면 커밋하지 않는다). 푸시·PR 생성은 하지 않는다. PR이 2개 이상이면 PR 경계마다 멈춰 Phase 4 메뉴를 그 PR 범위로 제시한다. → `references/commit-units.md`

## Phase 4 — 마무리 / 검증

1. PLAN §5 DoD 각 항목 점검 후 `[x]`:
   - 커버리지 재점검(누락 0) — `references/traceability.md` comm 스크립트 재실행.
   - §9 `단위·통합`·`E2E` AC ↔ 테스트 연결 점검 — 같은 문서 「`단위·통합`·`E2E` AC ↔ 테스트 연결 점검」(미연결은 보고, 차단 안 함).
   - 핵심 로직 테스트 통과를 실제 실행 출력으로 확인. 마지막 실행 뒤 코드가 바뀌지 않았으면 그 출력(커밋 단위 경계 검증·done 리포트)을 근거로 쓰고 다시 돌리지 않는다.
   - Edge case 처리 확인.
2. 모든 Task `[x]` + DoD 충족 시 frontmatter `status: done`. FRD에 `feature:`가 있으면 FEATURES 행도 `✅ done`(첫 착수 때는 `🚧 in-progress`) — `references/progress-tracking.md` "제품 백로그 상태 동기화".
3. 미완 Task·임시 코드·추후 작업(예: 커밋/PR, 추가 테스트)을 명시적으로 보고한다(은폐 금지). 각 done 리포트의 **미확인·리스크** 항목("없음" 제외), `미확인 결정`·`문구 초안`·`미대조 AC`도 Task별로 모아 함께 보고한다(`references/task-delegation.md`).
4. **다음 단계 (AskUserQuestion 다중선택 → 선택 항목 위임 실행)** — (제품 첫 구현 완료로 보이면 같은 문서의 "제품 첫 구현 완료 안내"를 함께 출력) `references/post-implementation-checklist.md`의 표준 메뉴에서 해당 항목만 골라 검증/마무리 2개 질문의 `multiSelect`로 제시하고, **고른 항목을 메뉴 순서대로 위임 실행**한다(HITL 선택 실행). 읽기전용 검증/리뷰/테스트는 즉시 실행, 커밋·PR은 각 git 커맨드 자체 확인 플로를 최종 게이트로 위임한다. **앞선 검증에서 Critical/High가 나오면 커밋·PR 전에 멈추고 확인**한다. → `references/post-implementation-checklist.md`

## 재진입 / 분기

- 이미 정련된 FRD가 있으면 Phase 1을 건너뛰고 Phase 2부터.
- 이미 PLAN이 있으면 Phase 3(실행)부터 — PLAN 체크박스 상태로 재개 지점을 정한다.
- 단계만 따로 돌리려면 분리 스킬: `devoks-sdlc:feature-frd-author`(1) / `devoks-sdlc:feature-plan-author`(2) / `devoks-sdlc:feature-plan-executor`(3).

## 프로젝트 규칙 정합

산출·구현 시 해당 저장소의 규칙 파일(`.claude/rules/`, `.claude/refs/`, `CLAUDE.md` 등)이 있으면 직접 읽어 따른다.
특히 **커밋/푸시/PR은 사용자가 명시 요청(Phase 3 착수 때 고른 커밋 방식 또는 Phase 4 마무리 선택)할 때만** 위임 실행하고, 그 외 자동 커밋·푸시는 하지 않는다.
