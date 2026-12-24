# 구현 완료 후 다음 단계 체크리스트

> 구현(Phase 3/태스크 실행)이 끝나면 검증·리뷰·보안·커밋·PR로 이어지는 흐름이 있지만, 이 흐름은
> **에이전트가 그때그때 기억에 의존해 제안하거나 누락**하기 쉽다. 이 문서는 그 표준 메뉴를
> 고정해, `feature-workflow-runner` Phase 4와 `feature-plan-executor`의 "마무리" 절이 **항상
> 같은 체크리스트를 출력**하게 한다.

## 원칙 — HITL 선택 실행 vs 비-HITL 자동 오케스트레이션

- 표준 메뉴는 마무리 시점에 **AskUserQuestion `multiSelect`로 제시**하고, **사용자가 고른 항목만** 이 스킬
  (`feature-workflow-runner`/`feature-plan-executor`)이 **메뉴 순서대로 위임 실행**한다(HITL 선택 실행). 선택은 곧 명시 요청이다.
- 이는 **비-HITL 자동 실행·자동 게이트**(사용자 개입 없이 파이프라인이 스스로 실행·판정)와 다르다 — 그 시나리오는
  `devoks-sdlc-orchestration`의 책임 범위이고 역할이 겹치지 않는다. 여기서는 매 단계가 사용자 선택으로만 시작되고,
  위임 대상 스킬/커맨드는 각자 자체 확인 플로를 유지한다.
- **안전 인터록:** 앞선 검증/리뷰(요구사항·코드 리뷰·데이터 흐름·실동작)에서 **Critical/High** 이슈가 나오면
  커밋·PR 위임 **전에 멈추고** 사용자에게 계속할지 확인한다(깨진 코드 자동 커밋 방지).
- **커밋·PR도 선택 시 위임한다** — 단 `devoks-git:git-commit-msg`/`git-pull-request`가 각자 메시지·본문 확인 플로와
  deny-list(force-push·`main` 직접 push·`--no-verify` 금지)를 **최종 게이트**로 유지한다. 선택하지 않은 항목은 실행하지 않는다.

- **커밋 단위마다 이미 커밋했다면**(`commit-units.md`) 인터록은 후속 커밋과 PR 앞에서 작동한다. 앞서 만든 로컬 커밋은 고쳐 쓰지 않고, 수정은 후속 커밋으로 더한다.

## 리뷰 범위 — 장기 브랜치 · 여러 PR

PLAN §1 "GitHub PR"이 "나중에"면 1·2번의 비교 기준을 `main`이 아니라 PLAN frontmatter `base_commit`으로 넘긴다(예: `/devoks-sdlc:code-review mode=diff-branch base=<base_commit>`). 그러지 않으면 같은 브랜치에 먼저 쌓인 다른 FRD의 변경까지 리뷰한다. `base_commit`이 없는 이전 PLAN이면 시작점을 사용자에게 확인한다.

GitHub PR이 2개 이상이면 PR 경계마다 이 메뉴를 그 PR 범위로 제시한다. Stacked PRs로 만든 브랜치의 비교 기준은 앞 PR 브랜치다 — `commit-units.md` §4.

## 표준 메뉴

구현 완료 시점(Phase 4 / 마무리)에 아래 순서로 검토하고, 해당하는 항목만 리포트에 남긴다.
조건부 항목은 조건에 맞지 않으면 리포트에서 생략해도 된다.

| 순서 | 항목 | 스킬/커맨드 | 조건 | 비고 |
|------|------|------------|------|------|
| 1 | 요구사항 구현 충실도 재확인(F/B/E/D) | `devoks-sdlc:verify-requirements mode=verify spec=<out>/FRD.md` | 항상 | 별도 체크리스트 파일(`mode=checklist`) 생성은 생략한다 — `FRD.md` §3(REQ/AC)·§5(Contract)·§8(Edge Case)이 이미 각각 F/B/E/D 카테고리에 ID로 대응되는 구조화된 문서라 중복 생성 불필요. Phase 4의 traceability 재점검("할당 커버리지" — AC/CTR/EDGE가 어떤 Task에 배정됐는가)과 달리, 이 검증은 "배정된 게 실제 코드로 올바르게 구현됐는가"(diff 수준 충실도, ✅/⚠️/❌+심각도)를 재확인하는 것이 목적. **U(UI/UX 세부 사양)는 범위 밖** — FRD §4 Design Spec은 컴포넌트/아키텍처 구조 중심이라 i18n 키·색상 인디케이터·버튼 활성 조건 같은 UI 세부는 ID로 강제 추적되지 않는다. 이 갭은 `docs/ROADMAP.md`의 "UI 세부 사양 추적(U 카테고리)" 항목으로 별도 추적 중 |
| 2 | 코드 리뷰 | `devoks-sdlc:code-review` (`mode=diff-branch`) | 항상 | Critical/High 보안 이슈 발견 시 이 스킬이 자체적으로 `code-security-review` 실행을 권장 문구로 제시한다(기존 에스컬레이션 로직 재사용 — 여기서 중복 안내하지 않는다). 정적 분석이라 비용이 낮고, 여기서 구조적 문제가 나오면 이후의 비용이 큰 라이브 검증(3~5번)에 들인 노력이 낭비되므로 앞쪽에 둔다 |
| 3 | 데이터 흐름 정합성 검증 | `devoks-sdlc:verify-data-flow` | 조건부 — 입력→계산→저장→재로드 흐름(폼 제출, 영속화, 상태 동기화 등)이 있는 변경일 때만 | 단순 UI/설정 변경 등 데이터 흐름이 없으면 생략. 여기서 발견되는 불일치도 후속 수정을 유발할 수 있어 최종 확인(5번)보다 앞에 둔다 |
| 4 | UI 시각 품질 확인 · 디자인 대조 · 화면 간 일관성 | 디자인 소스 어댑터(`design-source/<도구>.md`)의 「구현 후 대조」를 따른다(자동 diff 가능 여부·방식이 도구마다 다르다) / 디자인 파일 없음: 육안 확인. **이어서 화면 간 일관성 점검을 PR마다 1회** 한다(웹 한정) — `ui-consistency-check.md` | 조건부 — UI 컴포넌트/스타일링 변경이 포함된 태스크가 있을 때. **WIREFRAMES W-n이 연결된 화면 기능이고 디자인 파일이 있으면 기본 선택으로 제시한다**(권장 표시) — 리뷰·요구 검증·axe는 명세 밖 누락(문서에 안 옮겨진 반복 영역 등)을 결함으로 보지 않아, 디자인 대조가 그 누락을 잡는 유일한 단계다(careerstack F-4). 이번에 하지 않으면 PLAN §1에 사유와 담당 Task(후속 Task ID 또는 FEATURES 항목)를 남긴다 | 대조는 셸 프레임(W-0)을 포함한 PC·모바일 변형 전부다. 프레임에는 있는데 구현에 없는 요소는 "명세 누락"과 "구현 누락"으로 나눠 보고한다 — 앞의 것은 WIREFRAMES·FRD 갱신 검토 대상이다. 자동 diff가 없는 소스의 확장은 `docs/ROADMAP.md`에서 추적한다. UI 다듬기(polish)는 별도 단계로 두지 않고 이 항목이 맡는다(2026-12-04 결정, 2026-12-24 화면 간 일관성 점검 추가). `browser-visual-diff` 자체가 Phase 5(미세 조정)에서 레이아웃 상수·토큰 적용 코드를 직접 고치고 일관성 점검도 코드를 고칠 수 있으므로, 그 변경까지 반영된 코드를 5번이 최종 확인하도록 5번보다 앞에 둔다 |
| 5 | 브라우저 실동작 검증 | `devoks-sdlc:verify-acceptance-test` | 조건부 — FRD §9 "AC별 검증 방법"에 `에이전트 확인` AC가 있을 때만(§9 표가 없는 FRD는 AC가 UI 조작+상태 영속 — 폼 제출 후 화면 반영, 완료 처리 후 배지 표시 등 — 을 포함하는지로 판단. react-web·nextjs 한정 — 아래 「환경별 적용」) | chrome-devtools-attach MCP 등록 전제(Chrome 9269 attach, `/devoks-core:setup-mcp` Step 6). 유닛테스트가 이미 충분히 커버하는 순수 로직 AC는 대상에서 제외. **커밋 직전(커밋 단위마다 이미 커밋했다면 PR 직전) 최종 게이트**로 둔다 — 2~4번(코드 리뷰·데이터 흐름 검증·UI 시각 품질)이 유발할 수 있는 후속 코드 변경이 모두 반영된 뒤의 코드를 대상으로 실행해야 검증 결과가 실제로 커밋될 코드와 일치한다. 영속 대조가 다층 계측을 요구한다고 판단되면 이 항목의 리포트가 항목 3과의 재확인 조합을 제안한다 |
| 6 | 테스트 스위트 회귀 확인 | `devoks-sdlc:test-run-triage` | 조건부 — 태스크 단위 테스트는 이미 실행했지만 전체 스위트 회귀를 별도로 확인하고 싶을 때 | 태스크 실행 중 이미 관련 테스트를 통과시켰다면 전체 스위트는 선택 |
| 7 | 커밋 | `devoks-git:git-commit-msg` | 커밋되지 않은 변경이 있을 때(사용자 확인 후) | Conventional Commits 규칙 적용. 이슈는 `Refs #번호`로 넣는다(닫는 것은 마지막 PR 본문). 커밋 단위가 여러 개 남았으면 PLAN §3 단위대로 나눠 커밋하고, 같은 파일에 섞여 나눌 수 없으면 합치고 그 사실을 알린다 |
| 8 | PR 생성 | `devoks-git:git-pull-request` | PLAN §1 "GitHub PR"이 1개(줄이 없는 PLAN 포함)면 모든 Task가 끝났을 때, N개면 그 PR의 커밋 단위가 모두 끝났을 때(사용자 확인 후, 커밋 이후) | 위임 직전에 이 기능 문서의 완료 상태(DoD·`status`·PR 체크박스)를 `docs:` 커밋으로 남긴다(`commit-units.md` §3·§4). 현재 브랜치 전체가 PR 하나가 된다. Stacked PRs면 base로 앞 PR 브랜치를 명시해 위임한다. 연결 이슈는 마지막 PR(1개면 그 PR)에만 `Resolves`, 앞 PR에는 `Refs`로 넘긴다. "나중에"면 옵션에서 빼고 리포트에 적어 둔 병합 시점을 1줄로 안내한다 — 기준: `task-pr-splitting.md` 「GitHub PR 기준」 |

## 제품 첫 구현 완료 안내 (조건부 — 메뉴 항목 아님)

`docs/product/FEATURES.md`가 있고 이번 기능으로 **MVP 항목이 모두 구현된 것으로 보이면**(FEATURES.md §3 마일스톤 표의 상태 열이 전부 `done`이거나 이번 F-n이 마지막 남은 MVP — 판단이 불확실하면 생략) 다음 단계 메뉴 아래에 한 블록으로 다음 방향을 안내한다. 실행하지 않고 안내만 한다 — 이후 작업은 로드맵에 따라 사용자가 고른다.

- 버그 수정·테스트 보강: `devoks-sdlc:test-run-triage`(전체 스위트) · `devoks-sdlc:test-author`
- UI/UX 개선: `devoks-sdlc:product-design-author` 갱신 모드(현행 화면 기준선 → 변경 화면은 FRD 재검토 대상) 또는 시안을 FRD §6에 건 `devoks-sdlc:feature-workflow-runner`
- 남은 작업·개선: FEATURES Next/Later 항목, PRD·TRD·WIREFRAMES·VISUAL의 오픈 이슈와 미반영 영향, 보류된 인터랙티브 요소(VISUAL §4 확장 지점)

## 환경별 적용 (3·4·5번)

활성 convention preset(대상 프로젝트 `.claude/project-convention.json`의 `preset`)으로 환경을 판별한다.
4번·5번은 **웹(Chrome 9269 attach) 전제 도구**라 아래 5개 preset만 분기하고, 파일이 없거나 이 5개가 아니면
(미설정·`python-fastapi` 등) **분기 없이 위 표를 그대로 적용한다**.

| preset | 3. 데이터 흐름 | 4. UI 시각 품질 | 5. 실동작 검증 |
|--------|---------------|----------------|---------------|
| `react-web` · `nextjs` | `verify-data-flow` (`env=browser` 가능) | 어댑터 「구현 후 대조」(Figma 소스는 `devoks-browser:browser-visual-diff`) → `ui-consistency-check.md` | `devoks-sdlc:verify-acceptance-test` |
| `react-native` | 서버·DB 구간만 `verify-data-flow`(`env=server`/`db`). 앱 쪽 JS 콘솔·상태는 `devoks-rn:metro-devtools-attach`로 직접 확인 — `env=browser` 제안 금지 | 육안 확인(스크린샷은 `devoks-rn:metro-devtools-attach`) — `browser-visual-diff` 제안 금지 | **에이전트 도구 없음** — 사람 확인 안내, `verify-acceptance-test` 제안 금지 |
| `android` · `ios` | 서버·DB 구간만 `verify-data-flow`, 앱 쪽은 사람 확인 | 육안 확인 | **에이전트 도구 없음** — 사람 확인 안내 |

- "에이전트 도구 없음" 칸은 AskUserQuestion 옵션으로 만들지 않는다 — 실행할 수 없는 스킬을 권하게 된다. 대신 **리포트에
  "사람 확인 필요: <AC 목록>" 한 줄**로 남긴다.
- **"사람 확인 필요" 목록은 환경과 무관하게** FRD §9에서 검증 방법이 `사람 확인`인 AC를 모두 포함한다(웹에서도 자동화 불가 AC가 있을 수 있다). 해당 AC가 없으면 줄을 생략한다.
- 이 분기는 **안내 수준**이다. RN·네이티브용 자동 검증 능력(모바일 acceptance runner·기기 구동 드라이버 등)은 아직
  없으며 `docs/ROADMAP.md`의 "Android·iOS 네이티브 확장" P2에서 다룬다. 능력이 생기면 위 표의 해당 칸을 갱신한다.

## 출력 형식 — AskUserQuestion 다중선택 (HITL 전용)

Phase 4 / 마무리 시점에, 해당하는 항목만 **AskUserQuestion `multiSelect`** 로 제시한다. 각 옵션 라벨은
**`안내(/스킬명)`** 형식으로 실제 위임 대상 스킬/커맨드를 함께 노출한다. AskUserQuestion은 **질문당 옵션 4개**
제한이 있으므로 **검증 단계 / 마무리 단계**로 나눈다(적용 검증 항목이 4개를 넘으면 검증을 두 질문으로 분할 — 한 호출에 함께 전달).

- **Q "검증 단계" (multiSelect, 표 1~5 중 해당 항목):**
  - 요구사항 충실도 재확인(/devoks-sdlc:verify-requirements)
  - 코드 리뷰(/devoks-sdlc:code-review mode=diff-branch)
  - 데이터 흐름 검증(/devoks-sdlc:verify-data-flow) — 해당 시
  - UI 시각 품질 확인(/devoks-browser:browser-visual-diff) — 해당 시(react-web·nextjs 또는 preset 미설정). 디자인 소스 어댑터가 자동 diff를 쓰지 않으면 라벨을 `디자인 대조 — <도구> 프레임 vs 라이브 렌더(/devoks-browser:browser-devtools)`로 바꾼다. 디자인 파일이 없으면 `화면 확인 · 화면 간 일관성(/devoks-browser:browser-devtools)`으로 쓴다. 웹이면 어느 라벨이든 설명에 "비슷한 기존 화면과 1회 비교 포함"을 적는다. W-n 화면 기능이면 "(권장)"을 붙인다
  - 실동작 검증(/devoks-sdlc:verify-acceptance-test) — 해당 시(react-web·nextjs 또는 preset 미설정)
- **Q "마무리 단계" (multiSelect, 표 6~8):**
  - 테스트 스위트 회귀 확인(/devoks-sdlc:test-run-triage) — 선택
  - 커밋(/devoks-git:git-commit-msg) — 커밋되지 않은 변경이 있을 때
  - PR 생성(/devoks-git:git-pull-request) — "나중에"가 아니고 이 PR의 Task가 모두 끝났을 때

해당 없는 조건부 항목은 옵션에서 제외한다(기계적으로 전부 나열하지 않는다).

### 선택 결과 처리 — 고른 항목을 메뉴 순서대로 위임 실행 (HITL 선택 실행)

사용자가 고른 항목을 **표준 메뉴 순서**(위 표 1→8)대로 해당 스킬/커맨드에 **위임 실행**한다. 선택은 곧 명시 요청이다.

- **검증/리뷰/테스트(1~6):** 선택 즉시 순차 실행하고 각 리포트를 요약한다. 4번만 화면 코드를 고칠 수 있다 — 고친 파일을 보고에 적는다.
- **안전 인터록:** 1~6 중 어느 것이든 **Critical/High** 이슈를 보고하면 **7(커밋)·8(PR)로 넘어가기 전에 멈추고**
  사용자에게 계속 진행할지 확인한다.
- **커밋(7)·PR(8):** 선택 시 `devoks-git:git-commit-msg`/`git-pull-request`에 위임한다. 각 커맨드가 메시지·PR 본문
  확인 플로와 deny-list(force-push·`main` 직접 push·`--no-verify` 금지)를 **최종 게이트**로 유지한다.
- 선택하지 않은 항목은 실행하지 않는다. 실행 후에는 각 단계 결과를 한 줄씩 요약 보고한다.

> HITL(사용자 직접 호출) 경로 전용이다. 비-HITL 오케스트레이션 경로에서는 이 문답을 띄우지 않는다
> (사용자 개입 없는 자동 실행·자동 게이트는 `devoks-sdlc-orchestration`의 책임 — 위 "원칙" 절 참고).
