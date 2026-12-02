# DevOKs Team Harness

DevOKs 팀 Claude Code 하네스 — 코드리뷰·기능개발·Git 워크플로우·React Native 디버깅 플러그인 모음.

> **MCP 및 의존성 설치 가이드**: [`mcp-setup-guide.md`](mcp-setup-guide.md)  
> **플러그인 관리 가이드** (생성·검증·배포): [`plugin-management.md`](plugin-management.md)

![DevOKs Team Harness plugin map](../assets/devoks-harness-engineering-final.png)

---

> **English**: [README.md](../README.md)

## 플러그인 구성

| 플러그인 | 내용 | 필수 여부 |
|---------|------|----------|
| `devoks-core` | 기본 원칙, 컨벤션 preset, 명시적 setup 흐름 — MCP 점검 + 프로젝트 convention setup/management 제공 | **필수** |
| `devoks-git` | Git 커밋·이슈·PR 워크플로우 커맨드 | 권장 |
| `devoks-sdlc` | SDLC 워크플로우 통합 — 제품 기획 인터뷰·PRD·TRD·와이어프레임·기능 백로그, 기능개발(FRD·PLAN·실행·UI), 테스트 작성·triage, 코드리뷰·리팩토링·모듈분석·보안검증, 요구사항·데이터흐름 검증 | 권장 |
| `devoks-browser` | Chrome DevTools MCP 연결 + Visual Diff 검증 | 선택 |
| `devoks-rn` | React Native 디버깅 — Metro DevTools CDP 연결, 에뮬레이터 스크린샷, JS 콘솔/상태 조회 | 선택 (RN 프로젝트) |

마켓플레이스 카탈로그에서 `devoks-core`를 제외한 모든 플러그인은 `devoks-core`에 의존합니다.

마켓플레이스 식별자: **`devoks-plugins`** (`@devoks-plugins`로 설치). 예전 `devoks` 마켓플레이스를 등록했다면 제거 후 재등록: `/plugin marketplace remove devoks` → `/plugin marketplace add ridsync/devoks-team-harness`.

---

## 빠른 시작

```bash
# 사전 준비: gh CLI
brew install gh && gh auth login

# 클로드 세션 시작
claude

# 1. 마켓플레이스 등록 (최초 1회)
/plugin marketplace add ridsync/devoks-team-harness

# 2. 플러그인 설치
/plugin install devoks-core@devoks-plugins      # 필수 — core rule, convention preset, setup/management 흐름
/plugin install devoks-git@devoks-plugins       # Git 워크플로우 (권장)
/plugin install devoks-sdlc@devoks-plugins      # SDLC: 기능·테스트·코드리뷰/보안·검증 (권장)
/plugin install devoks-browser@devoks-plugins   # 브라우저 도구 (선택)
/plugin install devoks-rn@devoks-plugins        # React Native 디버깅 (선택 — RN 프로젝트)

# 3. MCP 서버·의존성 초기화
/devoks-core:setup-mcp

# 4. base rules/refs 적용 + stack preset 선택
/devoks-core:setup-project-harness
```

> **플러그인 설치 직후에는 아래 2개 setup을 순서대로 실행하세요:**
> 1. `/devoks-core:setup-mcp`
> 2. `/devoks-core:setup-project-harness`
>
> 전체 의존성·MCP 설치 → [`mcp-setup-guide.md`](mcp-setup-guide.md)
>
> 이후 업데이트: `/plugin marketplace update devoks-plugins`

---

## 폴백 설치 (`setup.sh`)

플러그인 시스템을 쓸 수 없을 때 — 커맨드·스킬·rules·refs를 `.claude/`에 직접 복사합니다.

```bash
git clone https://github.com/ridsync/devoks-team-harness.git
cd /path/to/your-project
/path/to/devoks-team-harness/setup.sh

# 업데이트
/path/to/devoks-team-harness/setup.sh --update
```

> **참고:** `setup.sh`는 base rules/refs 와 commands/skills 를 부트스트랩하지만, stack-specific `project-convention.md`는 자동 주입하지 않습니다. 설치 후 프로젝트에서 `/setup-project-harness`로 preset을 선택하세요.

---

## `devoks-core` Convention Setup 동작

`devoks-core`는 더 이상 SessionStart마다 `.claude/rules/`·`.claude/refs/`를 자동 overwrite 하지 않습니다.
대신 **명시적 setup/apply 모델**로 동작합니다.

1. `/devoks-core:setup-mcp`로 공유 MCP/의존성을 정리
2. `/devoks-core:setup-project-harness`로 base rules/refs 와 stack preset 적용
3. 선택한 preset을 `.claude/rules/project-convention.md`에 주입
4. 이후 갱신은 setup/management 흐름으로만 수행 (자동 overwrite 금지)

| 유형 | 소스 | 프로젝트 적용 방식 |
|------|------|--------------------|
| **base rules** | `plugins/devoks-core/rules/agent-principles.md`, `memory-policy.md` | explicit setup 시 복사 — 공통 refs는 항상, 스택 한정 refs(frontmatter `scope: <preset 목록>`, 예: React Web·Next.js의 `web-security.md`)는 선택한 preset이 목록에 있을 때만 |
| **refs** | `plugins/devoks-core/refs/*.md` | explicit setup 시 복사 |
| **stack preset** | `plugins/devoks-core/conventions/<preset>/project-convention.md` | `.claude/rules/project-convention.md`로 주입 |
| **project active convention** | `.claude/rules/project-convention.md` | 프로젝트 소유, SessionStart overwrite 없음 |

SessionStart 훅은 이제 MCP/프로젝트 초기화 상태만 점검합니다.

---

## SDLC 워크플로우 흐름

준비부터 PR까지의 HITL 흐름입니다. 세션 중에는 `/devoks-sdlc:workflow-map` 으로 같은 내용을 표로 출력할 수 있습니다.

```mermaid
flowchart TD
    S["0 · 준비<br/>devoks-core:setup-mcp (최초 1회)<br/>devoks-core:setup-project-harness<br/>(기존 코드: 지금 · 그린필드: TRD 직후, FRD 전)"]

    PRD["1 · 제품 정의 (선택, 장기 프로젝트)<br/>product-interview → product-prd-author<br/>→ PRD.md + FEATURES.md (FRD 시드)"]

    TRD["2 · 기술 설계 (선택)<br/>product-trd-author<br/>→ TRD.md + 기반 작업 B-n"]

    WF["3 · 화면 설계 (선택, 화면 있는 제품)<br/>product-design-author<br/>→ WIREFRAMES.md (+ 강조 화면 VISUAL.md)"]

    D["인터뷰 (선택, 4 앞)<br/>feature-interview<br/>→ 승인된 요약이 4로 이어짐"]

    subgraph BUILD["4–6 · feature-workflow-runner (통합 진입점)"]
        direction LR
        F["4 · 요구 정의<br/>feature-frd-author<br/>→ FRD.md"]
        P["5 · 작업 분해<br/>feature-plan-author<br/>→ PLAN.md"]
        I["6 · 구현<br/>feature-plan-executor<br/>→ code-implementer 위임"]
        F --> P --> I
    end

    subgraph VERIFY["7 · 검증 체인 (정적·저비용 먼저 → 실동작 마지막)"]
        direction LR
        V1["요구사항 충실도<br/>verify-requirements"]
        V2["코드 리뷰<br/>code-review (mode=diff-branch)"]
        V3["데이터 흐름 · 조건부<br/>verify-data-flow"]
        V4["UI 시각 품질 · 조건부<br/>browser-visual-diff"]
        V5["실동작 검증 · 최종 게이트<br/>verify-acceptance-test"]
        V6["테스트 회귀 · 조건부<br/>test-run-triage"]
        V1 --> V2 --> V3 --> V4 --> V5 --> V6
    end

    C["8 · 마무리<br/>devoks-git:git-commit-msg<br/>→ devoks-git:git-pull-request"]

    S --> BUILD
    S -.-> PRD
    PRD -.-> TRD
    TRD -.->|"preset · §3.1 (그린필드)"| S
    TRD -.-> F
    TRD -.-> WF
    WF -.-> F
    PRD -.-> F
    S -.-> D
    D -.-> F
    BUILD --> VERIFY
    VERIFY --> C
```

**4단계는 순서에 의미가 있습니다.** 정적·저비용 검증을 앞에 두어 구조적 문제를 먼저 걸러내고, `verify-acceptance-test` 는 앞선 단계가 유발한 수정이 모두 반영된 코드를 대상으로 **커밋 직전 최종 게이트**로 실행합니다. 각 항목의 조건과 Critical/High 안전 인터록(커밋·PR 전 정지)은 `plugins/devoks-sdlc/skills/feature-workflow-runner/references/post-implementation-checklist.md` 가 SSOT입니다.

**옵션 — 프로젝트 전용 스모크 테스트 (참고용):** 일부 설치 대상 프로젝트는 `devoks-sdlc` 밖에서 자체 배포 전 스모크 테스트 스킬을 직접 소유·관리합니다 — 라우트·화면 구조가 프로젝트마다 달라 `devoks-sdlc`가 범용으로 제공하기 어렵기 때문입니다. 예: `aware-react-app`의 `verify-app-smoke-test`(`.claude/skills/verify-app-smoke-test/SKILL.md`). 아직 자체 스킬이 없다면 `/devoks-sdlc:new-smoke-test-draft`가 그 프로젝트의 라우트/화면 정의 파일을 스캔해 `.claude/skills/`에 1회성 초안을 생성해 줍니다. 어느 쪽이든 `devoks-sdlc`는 이 **생성기만** 배포합니다 — 생성된 결과물은 즉시 프로젝트 소유가 되어 `devoks-sdlc`가 소유·실행·유지보수하거나 위임하지 않으며, 위 검증 체인의 실행 메뉴에도 포함되지 않는 참고 항목입니다. 실행 방법은 해당 프로젝트 자신의 스킬 문서를 참고하세요.

**단발 작업(순서 없음):** `code-analyze-module` · `code-refactoring` · `code-review` · `code-security-review` · `test-author` · `new-ui-draft` · `new-smoke-test-draft`, 그리고 `FRD.md`/`PLAN.md` 산출물 없이 가볍게 구현할 때 쓰는 `new-feature-by-github-issue`.

---

## 사용 가능한 스킬

| 스킬 | 호출 | 플러그인 |
|------|------|---------|
| `workflow-map` | `/devoks-sdlc:workflow-map` | devoks-sdlc |
| `product-interview` | `/devoks-sdlc:product-interview` | devoks-sdlc |
| `product-prd-author` | `/devoks-sdlc:product-prd-author` | devoks-sdlc |
| `product-trd-author` | `/devoks-sdlc:product-trd-author` | devoks-sdlc |
| `product-design-author` | `/devoks-sdlc:product-design-author` | devoks-sdlc |
| `feature-interview` | `/devoks-sdlc:feature-interview` | devoks-sdlc |
| `feature-frd-author` | `/devoks-sdlc:feature-frd-author` | devoks-sdlc |
| `feature-plan-author` | `/devoks-sdlc:feature-plan-author` | devoks-sdlc |
| `feature-plan-executor` | `/devoks-sdlc:feature-plan-executor` | devoks-sdlc |
| `feature-workflow-runner` | `/devoks-sdlc:feature-workflow-runner` | devoks-sdlc |
| `verify-requirements` | `/devoks-sdlc:verify-requirements` | devoks-sdlc |
| `verify-data-flow` | `/devoks-sdlc:verify-data-flow` | devoks-sdlc |
| `verify-acceptance-test` | `/devoks-sdlc:verify-acceptance-test` | devoks-sdlc |
| `code-review` | `/devoks-sdlc:code-review` | devoks-sdlc |
| `code-security-review` | `/devoks-sdlc:code-security-review` | devoks-sdlc |
| `test-author` | `/devoks-sdlc:test-author` | devoks-sdlc |
| `test-run-triage` | `/devoks-sdlc:test-run-triage` | devoks-sdlc |
| `code-analyze-module` | `/devoks-sdlc:code-analyze-module` | devoks-sdlc |
| `code-refactoring` | `/devoks-sdlc:code-refactoring` | devoks-sdlc |
| `new-feature-by-github-issue` | `/devoks-sdlc:new-feature-by-github-issue` | devoks-sdlc |
| `new-ui-draft` | `/devoks-sdlc:new-ui-draft` | devoks-sdlc |
| `new-smoke-test-draft` | `/devoks-sdlc:new-smoke-test-draft` | devoks-sdlc |
| `browser-devtools` | `/devoks-browser:browser-devtools` | devoks-browser |
| `browser-visual-diff` | `/devoks-browser:browser-visual-diff` | devoks-browser |
| `maintain-project-harness` | `/devoks-core:maintain-project-harness` | devoks-core |
| `metro-devtools-attach` | `/devoks-rn:metro-devtools-attach` | devoks-rn |

## 사용 가능한 에이전트

| 에이전트 | 플러그인 | 위임 주체 |
|---------|---------|---------|
| `code-reviewer` *(agent-internal only)* | devoks-sdlc | `code-review` 스킬 (Phase 1) |
| `code-security-reviewer` *(agent-internal only)* | devoks-sdlc | `code-security-review` 스킬 (Phase 1) |
| `code-implementer` *(agent-internal only)* | devoks-sdlc | `feature-plan-executor` 스킬, `feature-workflow-runner` 스킬 (Phase 3) |
| `code-analyzer` *(agent-internal only)* | devoks-sdlc | `code-analyze-module` 스킬 (Phase 1) |
| `test-writer` *(agent-internal only)* | devoks-sdlc | `test-author` 스킬 (Phase 1), `new-ui-draft` 스킬 (7단계) |
| `acceptance-test-runner` *(agent-internal only)* | devoks-sdlc | `verify-acceptance-test` 스킬 (Phase 1~4) |
| `browser-visual-diff-capture` *(agent-internal only)* | devoks-browser | `browser-visual-diff` 스킬 (Phase 1~4) |

---

## 사용 가능한 커맨드

`devoks-sdlc`는 진입점이 전부 스킬이라 커맨드가 없습니다(2026-09-02, `code-analyze-module`·`code-refactoring`·`new-feature-by-github-issue`까지 스킬로 이전 완료).

### devoks-core

| 커맨드 | 설명 |
|--------|------|
| `/devoks-core:setup-mcp` | 권장 MCP 서버·의존성 설치/점검 |
| `/devoks-core:setup-project-harness` | base rules/refs 적용 후 stack preset 기반 `project-convention.md` 구성 + 프로젝트 구조 슬롯(디렉터리·세그먼트·공용 위치) 확정 — 기존 코드는 목표 구조(TRD §3.1 또는 preset 고려사항)와 비교해 현행이 그대로 규칙으로 굳지 않게 한다. 실측 뒤 채택한 코드 탐색 도구를 기록하고, 프로젝트 `.claude/CLAUDE.md`가 있는지 확인한다(생성은 내장 `/init`에 위임 — `/init`이 루트에 만들면 `.claude/`로 이동을 제안, 하네스가 읽는 실행 명령·민감 파일 항목 점검) |

### devoks-git

| 커맨드 | 설명 |
|--------|------|
| `/devoks-git:git-commit-msg` | Conventional Commits 커밋 메시지 생성 |
| `/devoks-git:git-create-issue` | GitHub 이슈 생성 |
| `/devoks-git:git-pull-request` | PR 생성 (CODEOWNERS 기반 리뷰어 할당) |

> PreToolUse 훅(`hooks/remind-commit-convention.sh`)이 `git commit` 실행 직전 Footer author 컨벤션을 non-blocking으로 리마인드합니다 — 커맨드를 거치지 않은 즉흥 커밋에도 적용됩니다.

---

## 의존성 요약

> DevOKs 플러그인은 범용 MCP 서버(Figma·Playwright·Serena·CodeGraph·context7)를 **번들하지 않습니다.** 중복 인스턴스와 로컬 MCP 충돌을 막기 위해 **user/project scope에 1회만** 설치하세요. `devoks-core`의 SessionStart 훅(`hooks/check-setup-state.sh`)이 세션마다 미설치 항목을 감지해 설치를 안내합니다. 코드 탐색 도구(rg·ast-grep·LSP·CodeGraph·Serena)는 opt-in이라 프로젝트 convention의 Code Navigation 슬롯에 채택된 것만 점검합니다(기본은 rg·ast-grep, 나머지는 실측 뒤 채택 — `devoks-core/refs/code-navigation.md`). **번들 예외 없음:** `chrome-devtools-attach`(`:9269` 연결 전용 설정)는 `/devoks-core:setup-mcp` Step 6으로 user scope에 등록합니다 — `devoks-browser`는 2.0.0부터 번들하지 않습니다(Node 22 이상 권장). `devoks-rn`의 `metro-devtools`는 `/devoks-core:setup-mcp` Step 5로 user scope에 설치합니다 — 번들된 `metro-mcp.js`를 `~/.devoks/mcp/`에 복사해 등록하며, Metro URL을 자동 조회하므로 Metro 재시작마다 수동 갱신이 불필요합니다. 자세한 내용 → [`mcp-setup-guide.md`](mcp-setup-guide.md) → "설치 정책".

| 플러그인 | 필수 | 선택 |
|---------|------|------|
| devoks-core | — | — |
| devoks-git | `gh` CLI | — |
| devoks-sdlc | `gh` CLI | Figma MCP; Chrome DevTools MCP(`verify-acceptance-test`·`verify-data-flow`); `devoks-browser` 플러그인(visual-diff) |
| devoks-browser | Chrome DevTools MCP + `~/.claude.json` | Playwright MCP, Figma MCP |
| devoks-rn | `devoks-rn` 플러그인 + Metro 실행; user scope `metro-devtools` (`/devoks-core:setup-mcp` Step 5) | `adb` / `xcrun simctl` (스크린샷) |

전체 설치 가이드 → [`mcp-setup-guide.md`](mcp-setup-guide.md)

---

## 디렉토리 구조

```
devoks-team-harness/
├── .claude-plugin/marketplace.json    # 마켓플레이스 카탈로그
├── plugins/
│   ├── devoks-core/
│   │   ├── hooks/                     # SessionStart → MCP/프로젝트 상태 점검 (자동 overwrite 없음)
│   │   ├── commands/                  # setup-mcp, setup-project-harness
│   │   ├── skills/                    # project convention 관리
│   │   ├── rules/                     # base rules: agent-principles, memory-policy (+ 운영 계약)
│   │   ├── refs/                      # setup 시 주입하는 reference docs
│   │   └── conventions/               # 기술스택별 project convention preset (번들, ${CLAUDE_PLUGIN_ROOT}로 참조)
│   ├── devoks-git/
│   │   ├── hooks/                     # PreToolUse(Bash) → git commit 컨벤션 리마인더 (non-blocking)
│   │   └── commands/                  # Git 커맨드 — commit · issue · PR
│   ├── devoks-sdlc/                    # SDLC — 기능 · 테스트 · 코드리뷰/보안 · 검증
│   ├── devoks-browser/               # 브라우저 도구 — DevTools attach · visual diff
│   └── devoks-rn/                    # React Native 디버깅 — Metro CDP attach
├── shared/
│   ├── setup/claude.json.template     # ~/.claude.json MCP 설정 템플릿
│   └── templates/CLAUDE.md.project.template
├── docs/
│   ├── README.ko.md                   # 한국어 README (이 문서)
│   ├── mcp-setup-guide.md             # MCP 의존성 설치 가이드
│   ├── plugin-management.md           # 플러그인 생성·검증·배포 워크플로우
│   ├── CHANGELOG.md                   # 완료 작업·결정 이력 (전 플러그인)
│   └── ROADMAP.md                     # 추후 개선 사항 (TODO, 열린 항목만)
├── setup.sh                           # 폴백 설치 스크립트
└── README.md                          # English README
```

> 이 트리는 **무엇이 어디에 있는지**를 보여주며 개수는 다루지 않습니다. 플러그인별 정확한 목록은 위 **사용 가능한 스킬 / 에이전트 / 커맨드** 표가 SSOT입니다 — 여기에 개수를 적지 않습니다(드리프트).

> `plugins/devoks-core/rules/agent-principles.md`, `memory-policy.md` 와 `plugins/devoks-core/refs/*` 는 explicit setup으로 프로젝트에 seed 됩니다. stack-specific `project-convention.md`는 `plugins/devoks-core/conventions/*` preset에서 선택 주입되며, 이후에는 프로젝트가 소유합니다.

---

## 로드맵

플러그인 구조·내용 개선 후보는 [`ROADMAP.md`](ROADMAP.md)에 TODO 형식으로 추적하고(열린 항목만), 완료된 작업과 폐기 결정은 [`CHANGELOG.md`](CHANGELOG.md)에 기록합니다. 주요 항목: Android·iOS 네이티브 확장(`devoks-android`·`devoks-ios`), Deploy/Release 단계용 `devoks-release` 신설, 카탈로그 표 자동 생성(README drift 방지), 심각도 분류 SSOT 통합.

---

## 라이선스

MIT License — Copyright (c) 2026 DevOKs-Lab. 전체 조항은 [`../LICENSE.md`](../LICENSE.md)를 참고하세요.
