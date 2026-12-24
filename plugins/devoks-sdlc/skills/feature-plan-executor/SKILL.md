---
name: feature-plan-executor
description: PLAN.md(작업 분해)를 받아 각 태스크를 의존성 순서대로 단계 실행하고 진행 상태를 추적한다. 선행이 끝난 Task부터 `size` 마커로 라우팅해(S 직접·M 위임·L 분해 재검토) code-implementer 에이전트에 구현·검증을 위임(기본 경로) → done 리포트의 검증 근거·인계 노트 확인 → PLAN 체크박스 `[x]`·frontmatter status 갱신. PLAN.md를 진행 SSOT로 삼아 세션이 끊겨도 재개 가능. "PLAN대로 진행해줘", "태스크 단계 실행", "작업 계획 따라 구현", "PLAN 체크리스트 진행", "다음 태스크 이어서" 같은 요청에서 사용한다. 구현 착수 전 브랜치·이슈 사전체크(제안→확인→적용)를 수행한다. 커밋은 사용자가 착수 때 고른 방식(커밋 단위마다 자동/매번 확인/안 함)대로만 하고, 푸시·PR 생성은 마무리(PR이 여러 개면 PR 경계)에서 사용자가 고를 때만 위임한다. 전체 흐름은 devoks-sdlc:feature-workflow-runner.
argument-hint: "[plan=<PLAN.md 경로> (default: 최근 PLAN)] [commit=<커밋 번호> (default: 전체)] [task=<TASK-ID> (default: 전체)]"
metadata:
  author: ridsync
  version: 1.11.0
---

# plan-executor — 태스크 단계 실행 (Phase 3)

PLAN.md를 SSOT로 태스크를 의존성 순서대로 실행하고 진행을 추적한다. `devoks-sdlc:feature-workflow-runner` 의 **Phase 3만** 단독 실행한다.

## 범위 (중요)

- **한다:** 구현 착수 전 브랜치·이슈 사전체크(제안→확인→적용), 태스크의 `size` 라우팅(S 직접/M 위임/L 분해 재검토)과 `code-implementer` 위임(기본 경로), 리포트 판정·인계 노트 윈도잉, PLAN 체크박스·status 갱신, 커밋 단위 경계 처리, 진행 추적, 마무리 보고. → `../feature-workflow-runner/references/branch-issue-precheck.md`, `../feature-workflow-runner/references/task-delegation.md`
- **안 한다(태스크 실행 중):** 사용자가 고르지 않은 커밋, 푸시·PR 생성. 커밋은 착수 때 고른 커밋 방식대로만 한다(`../feature-workflow-runner/references/commit-units.md`). **단 마무리에서 사용자가 AskUserQuestion으로 명시 선택한 다음 단계 항목**(검증·리뷰·테스트·커밋·PR)은 메뉴 순서대로 위임 실행한다(HITL 선택 실행 — `../feature-workflow-runner/references/post-implementation-checklist.md`).

## 호출 방법

```
/devoks-sdlc:feature-plan-executor [plan=<PLAN.md 경로> (default: 최근 PLAN)] [commit=<커밋 번호> (default: 전체)] [task=<TASK-ID> (default: 전체)]
```

> 표기: `key=값` 필수 · `[key=값]` 선택 · `(default: X)` 미지정 시 X로 진행.

- `plan` 없으면 가장 최근 `docs/workspace/*/PLAN.md` 를 후보로 제시·확인한다. → `../feature-workflow-runner/references/output-location.md`
- `commit` 은 PLAN §3의 `### 커밋 N` 번호다(예: `commit=2`). 이전 이름 `pr=PR2`도 같은 뜻으로 받는다.
- **코드는 PLAN Task의 `file:`(프로젝트 본래 위치)에 작성**한다. 워크스페이스에는 문서(진행 보고 등)만, 코드는 두지 않는다.

## 절차

1. **상태 로드** — PLAN.md를 읽어 `[x]`/`[ ]` Task와 §4 의존성 그래프를 파악. 세션 Task/Todo를 PLAN 상태에 맞춘다. PLAN `status`가 아직 `draft`이면 `approved`로 보정. → `../feature-workflow-runner/references/progress-tracking.md`
2. **다음 Task 선택** — **선행이 모두 `[x]`인 미완 Task**를 고른다. 앞 커밋 단위의 Task를 모두 끝낸 뒤 다음 단위로 넘어간다(변경이 섞이면 커밋을 나눌 수 없다). `[P]` Task는 같은 커밋 단위 안에서 순서를 바꿔도 된다. (`commit`/`task` 인자 있으면 그 범위로 한정.)
3. **브랜치·이슈 사전체크 (최초 1회)** — 첫 구현 착수 **직전**에 현재 브랜치·연결 이슈를 확인하고, 브랜치명·이슈 초안을 제안한 뒤 사용자 확인 후 적용한다(모드 `full`; 선택지는 AskUserQuestion 단일선택 — `branch-issue-precheck.md` §4). 실행할 커밋 단위가 2개 이상이면 **커밋 방식**을 같은 호출에서 함께 묻고, 브랜치 적용 후 PLAN `base_commit`을 기록한다. → `../feature-workflow-runner/references/branch-issue-precheck.md`, `../feature-workflow-runner/references/commit-units.md`
4. **라우팅 → 구현·검증** — Task의 `size` 마커를 기계적으로 적용한다: `S`는 메인 루프 직접, `M`(및 마커 없음)은 `code-implementer` 위임(기본 경로), `L`은 분해 재검토(못 쪼개면 §1에 기록된 사유로 갈림 — 판단 축(설계 변경·인터페이스 파급)은 직접, 스펙 닫힘 축(관심사가 얽혔지만 각각의 스펙은 확정됨)은 위임), 공통 예외(③ 스펙 미완결·① tools 밖 도구·② 사용자 직접 요청)는 직접, `test: e2e` Task는 `size`와 무관하게 `test-writer` 위임(입력·리포트·버그 처리: `task-delegation.md` 「E2E Task 위임」). 위임 전 공통 예외 ③(스펙 미완결)을 점검한다. 위임 시 Task 블록 원문·`plan`·`frd` 경로·`context`(인계 노트 윈도잉 적용)·`run`(비-HITL 실행이면 `non-hitl`)·`design`(화면 Task)을 주입하면, 에이전트가 코드 읽기→기존 패턴 재사용 구현→테스트/린트/포맷 검증까지 수행하고 done|blocked 리포트를 리턴한다. **한 번에 한 태스크만**(`[P]`는 선택 순서의 자유일 뿐 동시 fan-out 아님). → `../feature-workflow-runner/references/task-delegation.md`
5. **리포트 처리** — `done`이면 검증 근거(실행 명령·**종료코드**·출력 **tail 1줄 원문**·포맷 실행 여부·`test: required` Task 시 테스트 파일·케이스명)를 확인하고(다섯 가지 중 하나라도 빠지면 done 아님; 의심 시 동일 명령 재실행), **결정 공백 게이트**(`없음(임의)`·신고 안 된 결정·AC 완결 대조)를 통과한 뒤 **인계 노트를 윈도잉 규칙에 맞게 수집해 다음 위임의 `context`에 주입**한다. `blocked`이면 스펙 문제(`kind: decision-needed` 포함)는 사용자 확인 후 결정을 FRD와 `context`에 덧붙여 재위임, 기계적 문제는 직접 해소 후 재위임, 스코프 초과(사실상 `L`)는 메인 루프가 인수하거나 재분해.
6. **진행 갱신 (메인 루프가 수행)** — **검증 근거(명령·종료코드·tail 1줄 원문) 확인 후에만** PLAN `- [ ]` → `- [x]`, 첫 착수 시 frontmatter `status: approved → in-progress`. 실패·blocked이면 `[x]`로 바꾸지 않고 막힌 이유 명시. 에이전트는 PLAN·FRD를 수정하지 않는다.
7. **커밋 단위 경계** — 단위의 모든 Task가 `[x]`이면 경계 검증 후 고른 방식대로 커밋한다. → `../feature-workflow-runner/references/commit-units.md`
8. **PR 경계** — PLAN의 GitHub PR이 2개 이상이고 한 PR의 마지막 커밋 단위가 끝났으면 멈추고 마무리 메뉴를 그 PR 범위로 제시한다. → `../feature-workflow-runner/references/commit-units.md` §4
9. **반복** — 다음 Task로(위임 단계부터). 모든 Task 완료 시 마무리(아래).

## 마무리

- DoD 각 항목 점검 후 `[x]`: 커버리지 누락 0 재점검(`../feature-workflow-runner/references/traceability.md`), §9 `단위·통합`·`E2E` AC ↔ 테스트 연결 점검(같은 문서 — 미연결은 보고), 핵심 테스트 통과 확인(마지막 실행 뒤 코드가 바뀌지 않았으면 그 출력을 근거로 쓰고 다시 돌리지 않는다), Edge case 확인.
- 모든 Task `[x]` + DoD 충족 시 `status: done`.
- PLAN의 FRD frontmatter에 `feature:`가 있으면 FEATURES.md 행을 첫 착수 시 `🚧 in-progress`, PLAN `done` 시 `✅ done`으로 바꾼다. 규칙: `../feature-workflow-runner/references/progress-tracking.md` "제품 백로그 상태 동기화".
- 미완 Task·임시 코드·추후 작업(커밋/PR 포함)을 명시적으로 보고(은폐 금지). 각 done 리포트의 **미확인·리스크** 항목("없음" 제외), `미확인 결정`·`문구 초안`·`미대조 AC`도 Task별로 모아 함께 보고한다(`../feature-workflow-runner/references/task-delegation.md`).
- 구현 중 PLAN·FRD §4에 없던 엔지니어링 결정(새 의존성 채택·구조 변경 등)이 내려졌으면 "ADR 후보"로 함께 보고하고, 확인되면 메인 루프가 `docs/decisions/`에 기록한다(서브에이전트는 쓰지 않는다 — `../feature-workflow-runner/references/adr-guide.md` §4).
- **다음 단계 (AskUserQuestion 다중선택 → 선택 항목 위임 실행)** — (제품 첫 구현 완료로 보이면 같은 문서의 "제품 첫 구현 완료 안내"를 함께 출력) `../feature-workflow-runner/references/post-implementation-checklist.md`의 표준 메뉴에서 해당 항목만 골라 검증/마무리 2개 질문의 `multiSelect`로 제시하고, **고른 항목을 메뉴 순서대로 위임 실행**한다(HITL 선택 실행). 읽기전용 검증/리뷰/테스트는 즉시 실행, 커밋·PR은 각 git 커맨드 자체 확인 플로를 최종 게이트로 위임한다. **앞선 검증에서 Critical/High가 나오면 커밋·PR 전에 멈추고 확인**한다.

## 재개

세션이 끊겼다 다시 시작해도 PLAN.md의 체크박스·status가 SSOT이므로, 1단계만 다시 수행하면 정확히 이어서 진행한다.
