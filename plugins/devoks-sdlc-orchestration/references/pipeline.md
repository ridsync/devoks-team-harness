# orchestration 파이프라인 명세 (단계 1b MVP + 단계 2 검증 강화 + 0.3.0 자체 검증·사람 인계 보강)

`orchestration-run` 스킬이 따르는 비-HITL 파이프라인의 실행 SSOT. 모든 단계는
`${CLAUDE_PLUGIN_ROOT}/references/orchestration-policy.md`(deny-list·격리·한도·에스컬레이션)를 준수한다.

> ⚠️ **미검증 전제:** 크로스-플러그인 에이전트 호출(`devoks-sdlc:code-implementer` 등)은 post-publish 스모크로만
> 최종 확인된다(dev-live 갭). 아래 위임은 모두 **단일 지점**(§위임 규약)을 거치므로, 전제가 반증되면 그 지점만 교체한다.

---

## RUN 상태 스키마

RUN은 대상 프로젝트 워크스페이스에 `RUN.md`(진행 SSOT)를 만들고 frontmatter에 메타를 고정한다.

```yaml
---
run-id: <이슈식별자-YYYYMMDD-nn>
issue-ref: <Linear 이슈 URL/식별자>       # D4: MVP는 수동 입력
policy-version: 0.3.0                      # 실행 시점 정책 버전 고정(감사용)
status: intake|planning|implementing|verifying|delivering|done|escalated
gates: { static: -, requirements: -, code-review: -, security: -, data-flow: -, ui: -, acceptance: -, tests: - }
---
```

- **게이트 값은 4가지뿐이다** — `pass`(실제 실행해 통과, 근거 명령·종료코드 기록) · `fail` · `flagged`(자동 검증 불가라 사람 확인으로 넘김 — **검증됨이 아니다**) · `not-run`(사유 필수). `-`는 아직 도달하지 않은 상태다. `flagged`·`not-run`을 `pass`로 쓰지 않는다 — 통과한 것처럼 보이는 미검증이 가장 위험하다.
- `RUN.md`는 `devoks-sdlc`의 PLAN-as-SSOT 원칙을 차용 — 세션이 끊겨도 재개 가능(체크박스·status·gates로 재개점 판정).
- 중간 산출은 사람 검토용 리포트가 아니라 **머신 가독 상태 + 이벤트 로그**(D 대비표). 사람은 예외(에스컬레이션) 시만 본다.

---

## 위임 규약 (단일 지점 — 전제 반증 시 여기만 교체)

기존 HITL 스킬은 **수정하지 않는다**. 자율 안전(A등급) 에이전트를 `dependencies`로 선언한 `devoks-sdlc`에서
**이름으로 위임 호출**한다(설계 근거: `docs/orchestration-design.md` "재사용 경계"):

| 용도 | 위임 대상 | 방식 |
|---|---|---|
| 구현 | `devoks-sdlc:code-implementer` | Agent 도구 `subagent_type`, worktree 격리, 단일 태스크 |
| 코드리뷰 | `devoks-sdlc:code-reviewer` | Agent 도구, 리포트 수령 |
| 보안 | `devoks-sdlc:code-security-reviewer` | Agent 도구, 리포트 수령 |
| 실동작 검증 | `devoks-sdlc:acceptance-test-runner` | Agent 도구, 시나리오 표 주입(스킬 본문 아님) |
| 테스트 작성 | `devoks-sdlc:test-writer` | 필요 시 |

> B등급 verify **스킬**(`verify-requirements`·`verify-data-flow`·`verify-acceptance-test`)의 **본문은 호출하지 않는다**
> (Phase 0 사용자 합의 때문). 실동작은 위 runner 에이전트로, 요구사항/데이터흐름은 §Verify의 대체 경로로 처리한다.
>
> ⚠️ **불변식(질문 억제 근거):** 오케스트레이터는 HITL 스킬(`feature-*`)의 **본문을 호출하지 않으므로**, 그 스킬들이 쓰는 AskUserQuestion 문답은 비-HITL RUN 경로에 절대 진입하지 않는다. 이 불변식이 깨져(오케스트레이터가 HITL 스킬 본문을 직접 구동하도록 바뀌면) 비로소 스킬 측 **질문 억제 플래그**가 필요해진다 — 현재는 불필요(YAGNI).

---

## Stage 1 — Intake / 정규화

1. 트리거 입력(Linear 이슈 식별자/URL)을 받아 `RUN.md` 생성, `run-id`·`issue-ref`·`policy-version` 고정.
2. 이슈 본문에서 목표·제약·수용 조건을 추출. 입력이 빈약하면 **정책 기본값·코드베이스 스캔**으로 보완하되,
   **추측 상한**을 넘거나 스펙이 결정 불가면 진행하지 않고 **에스컬레이션**(정책 §7).
3. `status: intake → planning`.

## Stage 2 — Plan / 분해 (HITL 스킬 재사용 대신 자체 제어 흐름)

FRD/PLAN **저작 스킬은 HITL이라 재사용 불가** → 오케스트레이터가 그 **규약만** 적용해 직접 산출한다(파일 복사 없음):
1. 요구사항을 **EARS 5패턴** AC로 정형화(`WHEN…SHALL`/`WHILE`/`IF…THEN`/`WHERE`/보편). 각 AC는 테스트와 1:1.
2. 작업을 단일·검증가능·증분 Task로 분해하고 `TASK-ID`·`[P]`(병렬 가능)·`size`(S/M/L)·`test`(required/skip)·`traces`(REQ/AC/CTR/EDGE) 부여. `test: e2e` Task 라우팅은 아직 없다(`docs/ROADMAP.md` 추적) — E2E가 필요한 AC(§9 검증 방법 `E2E` — 구형식 `테스트 코드(E2E)` 포함)는 Task를 만들지 않고 검증 방법을 **`사람 확인`으로 낮춰** RUN에 기록하며, Stage 5 체크리스트로 넘긴다. 낮춘 사실과 사유(`test: e2e` 라우팅 없음)도 RUN에 남긴다. 각 AC에는 **검증 방법**(`단위·통합`/`에이전트 확인`/`사람 확인`/`출시 후 계측` — `E2E`는 위처럼 `사람 확인`으로 낮춘다)을 붙여 RUN에 기록한다 — 기준은 `devoks-sdlc`의 `feature-workflow-runner/references/ac-review.md`. 이 값이 아래 Stage 4 게이트와 Stage 5 사람 확인 목록의 입력이다.
3. Task를 커밋 단위로 묶는다(기준: `devoks-sdlc` `task-pr-splitting.md` 「커밋 단위 기준」 — 사용자 질문 없음, 모호하면 커밋 1개). GitHub PR은 이슈당 draft PR 1개라 PLAN §1에 항상 "1개"로 적는다(D1).
4. **traces 커버리지 0 누락** 자기검증(모든 REQ/AC/CTR/EDGE가 Task로 커버). 누락이면 에스컬레이션.
5. 1~4의 결과를 `RUN.md`와 같은 워크스페이스에 `FRD.md`·`PLAN.md`로 쓴다 — 형식은 `devoks-sdlc` `feature-workflow-runner`의 `assets/FRD.template.md`·`assets/PLAN.template.md`(헤더 구조 유지 — 특히 FRD §9 "AC별 검증 방법"·§10 "Assumptions & Open Questions" 표), FRD frontmatter `status: review`(AC 사용자 미검토). 이 두 파일이 `code-implementer`의 `frd`·`plan` 입력, Stage 4 요구사항 게이트 (c)의 FRD 입력, Stage 3·5의 §10 `미확인 결정` 기록·수집 위치다 — 따로 두면 위임 입력과 기록 위치가 갈라진다.
6. `RUN.md`에 Task 목록·의존성 그래프 기록, `status: planning → implementing`.

## Stage 3 — Implement (worktree 병렬)

1. 선행이 끝난 Task부터, **동시 최대 4개**(정책 §5) worktree에 배치해 `code-implementer`에 병렬 위임.
   - `[P]` Task만 동시 실행. 같은 파일군을 만지는 Task는 순차(worktree로 충돌 격리하되 병합 순서 고려).
2. 각 위임은 단일 Task + 검증 근거(명령·exit code·출력 tail·`test: required` 시 테스트 케이스) 리턴을 요구.
3. `done` 리포트의 근거를 확인해야 Task를 완료로 표시. `blocked`면 **재시도 최대 2회**(정책 §5) 후 에스컬레이션. 결정 공백(위임 전 공통 예외 ③·`kind: decision-needed`·`결정`의 `없음(임의)`·AC 완결 대조)은 `devoks-sdlc` `task-delegation.md` 「결정 공백 게이트」의 비-HITL 처리를 따른다(`devoks-sdlc` 4.2.0 이상) — 위임 입력에 `run: non-hitl`을 넘기고, 그 게이트의 재위임 1회는 위 재시도 횟수에 넣지 않으며, 그래도 남으면 `spec-gap`으로 에스컬레이션한다. 남긴 `미확인 결정`은 Stage 5 「사람 확인 필요」에 올린다.
4. 모든 Task 완료 → worktree 병합(barrier) → 같은 게이트의 AC 완결 대조(병렬 실행 규칙 — 병합 직후) → `status: implementing → verifying`.

## Stage 4 — Verify 체인 (단계 2: 자동 게이트)

순서 SSOT = `post-implementation-checklist.md`(요구사항 → 코드리뷰 → 데이터 흐름 → UI → 실동작 → 테스트 회귀). 이 체인 **앞에 0단계(정적·테스트 선행 게이트)를 추가**한다 — 체인 순서를 바꾸는 것이 아니라 비용이 싼 결정적 검사를 먼저 둔다. **각 게이트를 자동 실행**하고 결과를 `RUN.md`의 `gates`에 기록한다(값 규칙은 RUN 상태 스키마).

0. **정적·테스트 선행 게이트 (`gates.static`)** — worktree 병합(barrier) **직후** 병합된 결과물 전체에 대해 실행한다. Task별로 통과했어도 병합이 깨뜨릴 수 있고, 값싼 검사로 실패하면 비싼 리뷰·실동작 단계에 들일 노력이 낭비된다.
   - 프로젝트 convention이 정한 **format 검사 · lint · 타입체크 · 변경 관련 단위·통합 테스트**를 실행한다. 명령은 convention `Test/E2E`·`Lint/Format` 슬롯과 `CLAUDE.md > Commands`에서 읽는다 — 슬롯이 `미확정`이라 명령이 정의되지 않았으면 추측하지 않고 `not-run`(사유 기록) + draft PR에 "정적 게이트 미정의" 플래그를 남긴다 — **이것이 `not-run`으로 딜리버리(draft)에 진행할 수 있는 유일한 예외**다(정책 §4). 명령이 정의돼 있는데 실패·미실행이면 진행하지 않는다.
   - **테스트 변조 가드:** 이번 diff에서 테스트 삭제·`skip`/`only`/`xit` 추가·단언 제거·커버리지/lint 임계값·제외 목록 변경이 있으면 정상 수정이 아닌 한 **게이트 실패 + 에스컬레이션**한다(통과시키려는 약화가 가장 흔한 위조다 — `task-delegation.md` 금지 항목과 같은 기준).
   - **커버리지:** convention **Coverage** 슬롯에 하한이 있으면 그 값으로 판정하고, `미확정`이면 수치 게이트 없이 "커버리지 하한 미정"을 플래그로 남긴다(없는 기준을 만들어 판정하지 않는다).
1. **요구사항 (`gates.requirements`)** — B등급 스킬 본문은 호출하지 않으므로 아래 대체 경로를 쓴다. **구현한 에이전트와 다른 에이전트**가 판정한다(같은 맥락이 쓴 코드를 같은 맥락이 확인하면 같은 오해를 공유한다).
   - (a) `traces` 커버리지 누락 0 — `traceability.md` 점검 스크립트.
   - (b) 검증 방법이 `단위·통합`(구형식 `테스트 코드`)이고 `test: required` Task가 배정된 AC는 실제 테스트에 AC ID가 박혀 있는지 확인한다(미연결은 `fail`). E2E 때문에 `사람 확인`으로 낮춘 AC는 대상이 아니다.
   - (c) AC별 구현 충실도를 ✅/⚠️/❌로 판정하는 독립 검토를 `code-reviewer`에 위임한다. **코드리뷰 게이트(2)와 별개의 새 호출**로, 입력은 FRD와 diff뿐이며 구현·이전 게이트 맥락을 넘기지 않는다. ❌가 하나라도 있으면 `fail`, ⚠️는 PR 본문 리스크에 남긴다. (c)의 위임 방식은 크로스-플러그인 호출이라 post-publish 스모크 전까지 미검증이다.
2. **코드리뷰 (`gates.code-review`)** — `code-reviewer` 위임. **Critical/High 발견 시 게이트 실패**(정책 §4) → draft 유지·머지 차단.
3. **보안 (`gates.security`)** — `code-security-reviewer` 위임. 심각도 임계 동일 적용.
4. **데이터 흐름 (`gates.data-flow`)** — `verify-data-flow`는 사람이 앱 구동을 요구하는 지점이 있어 **MVP 완전자율 부적합**(D6식) →
   조건부: 자동 계측 가능 범위만 확인(`pass`는 그 범위에 한정), 아니면 `flagged` + **"데이터 흐름 검증 필요"** 플래그를 draft PR에 남긴다.
5. **UI 시각 품질 (`gates.ui`)** — 해당 시 visual diff(조건부). 디자인 소스가 없거나 도구를 쓸 수 없으면 `flagged`(육안 확인 필요).
6. **브라우저 실동작 검증 (`gates.acceptance`, D6, 조건부·직렬)** — 대상은 검증 방법이 `에이전트 확인`인 AC다. dev server + Chrome(9269) **감지 시** `acceptance-test-runner`에
   시나리오 표를 주입해 커밋 직전 직렬 실행(정책 §3 allowlist 예외). **미감지 시** `flagged` + "실동작 검증 필요" 플래그로 위임.
   Chrome attach는 싱글턴이라 병렬 불가 → 병합 후 단일 직렬.
7. **테스트 회귀 (`gates.tests`)** — `test-run-triage`로 **전체 스위트** 회귀 확인(0단계는 변경 관련 범위, 이 단계는 전체). 실패 분류가 `flaky`면 재실행 결과를 근거로 남기고 통과시키지 않는다.

### 게이트 실패 처리 (단계 2)
- **자동 수정 루프 최대 2회**(정책 §5): 실패 게이트의 원인을 Task로 만들어 `code-implementer` 재위임 → 재검증.
- **리뷰·보안 지적은 Task로 만들기 전에 확인한다** — 메인 루프가 해당 코드를 읽어 실제 문제인지 판단하고, 맞는 것만 Task로 만든다. 틀린 지적은 근거(`file:line`)와 함께 PR 본문에 남긴다. 단 **Critical/High를 틀렸다고 판단해도 게이트를 통과시키지 않는다** — 근거를 붙여 에스컬레이션하고 사람이 판정한다.
- 2회 내 미해결 → `status: verifying → escalated`, blocked 자동 분류(아래) + 에스컬레이션.
- 모든 게이트 통과 → `status: verifying → delivering`.

### blocked 자동 분류 (단계 2)
`blocked` 리포트를 범주로 분류해 에스컬레이션 메시지에 태그:
`spec-gap`(스펙 공백) · `flaky`(비결정 테스트) · `env-gap`(검증 환경 재현 불가) · `severity-block`(심각도 초과) · `deny-list`(정책 저촉) · `budget`(한도 초과).

## Stage 5 — Deliver (draft PR)

1. Conventional Commits로 커밋(`devoks-git` 규약 재사용). PLAN §3 커밋 단위대로 나누되, 병렬 구현·게이트 수정으로 같은 파일에 섞여 나눌 수 없으면 합치고 `RUN.md`에 남긴다. **deny-list 준수**(force-push·main 직접 push·`--no-verify` 금지).
2. **draft PR** 생성(D1: auto-merge 금지). 본문 = 추적성(traces)·게이트별 상태 표(`pass`/`fail`/`flagged`/`not-run` + 근거)·테스트 요약·리스크·미해결 플래그. 아울러 **「사람 확인 필요」 체크리스트**를 반드시 둔다 — 자동화가 판정하지 못한 것을 사람이 놓치지 않게 하는 인계점이다:
   - 검증 방법이 `사람 확인`인 AC 전부(웹이어도 자동화 불가 AC 포함. RN·Android·iOS는 `에이전트 확인` 대상도 도구가 없어 여기로 온다)
   - `flagged`·`not-run` 게이트와 그 사유(실동작·데이터 흐름·UI·정적 게이트 미정의·커버리지 하한 미정 등)
   - AC가 사용자 미검토(`status: review`)였다는 사실, 정책 §8 자동화 제외 해당 여부
   - done 리포트 `결정`의 `문구 초안`(의미가 갈리는 확인·경고·복구·법적 문구)
   - FRD §10의 `미확인 결정` 행 전부(사용자 확인 없이 권장안으로 정해진 결정 — `task-delegation.md` 「결정 공백 게이트」)
   - 에이전트가 검증하지 못한 항목 1~2줄(agent-principles "No Silent Gaps") — 없으면 "없음"을 쓰되 실제로 모두 확인했을 때만
3. 심각도 차단 or 자동화 제외(정책 §8) 항목이 걸리면 **머지 차단 + 필수 사람 리뷰** 플래그.
4. `status: delivering → done`(또는 게이트 미통과분이 있으면 draft 유지).

## Stage 6 — Report + 에스컬레이션

1. RUN 종료 리포트(성공/부분/실패) + 아티팩트 링크(PR·RUN.md).
2. **에스컬레이션(이중 채널, 정책 §6)** — 원본 이슈(Linear) 코멘트 + Slack 알림 동시.
   - **MVP fallback:** 어댑터(Linear/Slack) 미배선 시 **콘솔 + RUN 종료 리포트**로 대체(단계 3에서 배선).
   - 시크릿·전체 diff 원문 노출 금지(요약·경로·라인 참조만).

---

## 재개 (resume)

세션이 끊기면 `RUN.md`의 `status`·`gates`·Task 체크박스만 다시 읽어 재개점을 판정한다(`devoks-sdlc` progress-tracking 원칙 차용).
