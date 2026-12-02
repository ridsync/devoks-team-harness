# DevOKs Team Harness

Claude Code harness for the DevOKs team — plugins for code review, feature development, Git workflows, and React Native debugging.

> **한국어 문서**: [docs/README.ko.md](docs/README.ko.md)
> 
> **MCP & dependency setup**: [`docs/mcp-setup-guide.md`](docs/mcp-setup-guide.md)  
> **Plugin management** (create, validate, deploy): [`docs/plugin-management.md`](docs/plugin-management.md)

![DevOKs Team Harness plugin map](assets/devoks-harness-engineering-final.png)

---

## Plugin Overview

| Plugin | Contents | Required |
|--------|----------|----------|
| `devoks-core` | Core principles, convention presets, explicit setup flows — MCP checks plus project convention setup/management for `.claude/` | **Required** |
| `devoks-git` | Git commit, issue, and PR workflow commands | Recommended |
| `devoks-sdlc` | Unified SDLC workflow — product interview·PRD·TRD·wireframes & feature backlog, feature dev (FRD/PLAN/execution/UI), test authoring & triage, code review/refactoring/module analysis/security review, requirement & data-flow verification | Recommended |
| `devoks-browser` | Chrome DevTools MCP attach + Visual Diff verification | Optional |
| `devoks-rn` | React Native debugging — Metro DevTools CDP attach, emulator screenshots, JS console/state inspection | Optional (RN projects) |

All plugins except `devoks-core` declare a dependency on `devoks-core` in the marketplace catalog.

Marketplace identifier: **`devoks-plugins`** (install with `@devoks-plugins`). If you previously registered the old `devoks` marketplace, remove it and re-add: `/plugin marketplace remove devoks` → `/plugin marketplace add ridsync/devoks-team-harness`.

---

## Quick Start

```bash
# Prerequisite: gh CLI
brew install gh && gh auth login

# Start a Claude session
claude

# 1. Register marketplace (once)
/plugin marketplace add ridsync/devoks-team-harness

# 2. Install plugins
/plugin install devoks-core@devoks-plugins      # required — core rules, convention presets, setup/management flows
/plugin install devoks-git@devoks-plugins       # Git workflow (recommended)
/plugin install devoks-sdlc@devoks-plugins      # SDLC: feature · test · code review/security · verify (recommended)
/plugin install devoks-browser@devoks-plugins   # browser tools (optional)
/plugin install devoks-rn@devoks-plugins        # React Native debugging (optional — RN projects)

# 3. Initialize MCP servers & dependencies
/devoks-core:setup-mcp

# 4. Apply base rules/refs + choose a stack preset
/devoks-core:setup-project-harness
```

> **After plugin install, always run these two setup commands in order:**
> 1. `/devoks-core:setup-mcp`
> 2. `/devoks-core:setup-project-harness`
>
> Full dependency & MCP setup → [`docs/mcp-setup-guide.md`](docs/mcp-setup-guide.md)
>
> Update later: `/plugin marketplace update devoks-plugins`

---

## Fallback Installation (`setup.sh`)

Use when the plugin system is unavailable — copies commands, skills, rules, and refs directly into `.claude/`.

```bash
git clone https://github.com/ridsync/devoks-team-harness.git
cd /path/to/your-project
/path/to/devoks-team-harness/setup.sh

# update
/path/to/devoks-team-harness/setup.sh --update
```

> **Note:** `setup.sh` bootstraps base rules/refs and commands/skills, but it does **not** auto-apply a stack-specific `project-convention.md`. After setup, run `/setup-project-harness` in the project to choose a preset.

---

## How `devoks-core` Convention Setup Works

`devoks-core` no longer overwrites `.claude/rules/` or `.claude/refs/` on every SessionStart.
Instead, it uses an **explicit setup/apply model**:

1. `/devoks-core:setup-mcp` installs shared MCP servers and dependencies
2. `/devoks-core:setup-project-harness` copies base rules/refs and asks the user to choose a stack preset
3. The chosen preset is applied to `.claude/rules/project-convention.md`
4. Later changes are handled by explicit convention management flows — **not** by automatic overwrite

| Type | Source | Applied to project |
|------|--------|--------------------|
| **base rules** | `plugins/devoks-core/rules/agent-principles.md`, `memory-policy.md` | copied during explicit setup — common refs always, stack-scoped refs (frontmatter `scope: <preset list>`, e.g. `web-security.md` for React Web·Next.js) only when the chosen preset is listed |
| **refs** | `plugins/devoks-core/refs/*.md` | copied during explicit setup |
| **stack preset** | `plugins/devoks-core/conventions/<preset>/project-convention.md` | copied to `.claude/rules/project-convention.md` |
| **project active convention** | `.claude/rules/project-convention.md` | project-owned; no SessionStart overwrite |

The SessionStart hook now only checks MCP/project initialization state and prints guidance when needed.

---

## SDLC Workflow Pipeline

The HITL flow, from setup to PR. Run `/devoks-sdlc:workflow-map` in any session to print this as a table.

```mermaid
flowchart TD
    S["0 · Setup<br/>devoks-core:setup-mcp (once)<br/>devoks-core:setup-project-harness<br/>(existing code: now · greenfield: after TRD, before FRD)"]

    PRD["1 · Product definition (optional, long-term)<br/>product-interview → product-prd-author<br/>→ PRD.md + FEATURES.md (FRD seeds)"]

    TRD["2 · Technical design (optional)<br/>product-trd-author<br/>→ TRD.md + foundation items B-n"]

    WF["3 · Screen design (optional, UI products)<br/>product-design-author<br/>→ WIREFRAMES.md (+ VISUAL.md for key screens)"]

    D["Interview (optional, before 4)<br/>feature-interview<br/>→ approved summary flows into 4"]

    subgraph BUILD["4–6 · feature-workflow-runner (combined entry point)"]
        direction LR
        F["4 · Define requirements<br/>feature-frd-author<br/>→ FRD.md"]
        P["5 · Break down tasks<br/>feature-plan-author<br/>→ PLAN.md"]
        I["6 · Implement<br/>feature-plan-executor<br/>→ delegates to code-implementer"]
        F --> P --> I
    end

    subgraph VERIFY["7 · Verification chain (cheap static checks first, live run last)"]
        direction LR
        V1["Requirement fidelity<br/>verify-requirements"]
        V2["Code review<br/>code-review (mode=diff-branch)"]
        V3["Data flow · conditional<br/>verify-data-flow"]
        V4["UI visual quality · conditional<br/>browser-visual-diff"]
        V5["Live behavior · final gate<br/>verify-acceptance-test"]
        V6["Test regression · conditional<br/>test-run-triage"]
        V1 --> V2 --> V3 --> V4 --> V5 --> V6
    end

    C["8 · Wrap up<br/>devoks-git:git-commit-msg<br/>→ devoks-git:git-pull-request"]

    S --> BUILD
    S -.-> PRD
    PRD -.-> TRD
    TRD -.->|"preset · §3.1 (greenfield)"| S
    TRD -.-> F
    TRD -.-> WF
    WF -.-> F
    PRD -.-> F
    S -.-> D
    D -.-> F
    BUILD --> VERIFY
    VERIFY --> C
```

**Order matters in step 4.** Cheap static checks run first so structural problems surface before expensive live verification; `verify-acceptance-test` runs last, as the final gate right before commit, so it sees the code that every earlier step already amended. Conditions and the Critical/High interlock (stop before commit/PR) live in `plugins/devoks-sdlc/skills/feature-workflow-runner/references/post-implementation-checklist.md`.

**Optional, project-owned smoke test (reference only):** some installed projects maintain their own pre-release smoke-test skill outside `devoks-sdlc` — route/screen structure differs per project, so `devoks-sdlc` can't ship one generically. Example: `aware-react-app`'s `verify-app-smoke-test` (`.claude/skills/verify-app-smoke-test/SKILL.md`). If a project doesn't have one yet, `/devoks-sdlc:new-smoke-test-draft` scans that project's own route/screen files and generates a one-time starter skill into its `.claude/skills/`. Either way, `devoks-sdlc` only ships the generator — the resulting skill is immediately project-owned: `devoks-sdlc` doesn't own, execute, maintain, or delegate to it, and it stays outside the verification chain's execution menu above. See the project's own skill docs for how it runs.

**One-off tasks (no fixed order):** `code-analyze-module` · `code-refactoring` · `code-review` · `code-security-review` · `test-author` · `new-ui-draft` · `new-smoke-test-draft`, plus `new-feature-by-github-issue` for lightweight feature work that skips the `FRD.md` / `PLAN.md` artifacts.

---

## Available Skills

| Skill | Invoke | Plugin |
|-------|--------|--------|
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

## Available Agents

| Agent | Plugin | Delegated by |
|-------|--------|--------------|
| `code-reviewer` *(agent-internal only)* | devoks-sdlc | `code-review` skill (Phase 1) |
| `code-security-reviewer` *(agent-internal only)* | devoks-sdlc | `code-security-review` skill (Phase 1) |
| `code-implementer` *(agent-internal only)* | devoks-sdlc | `feature-plan-executor` skill, `feature-workflow-runner` skill (Phase 3) |
| `code-analyzer` *(agent-internal only)* | devoks-sdlc | `code-analyze-module` skill (Phase 1) |
| `test-writer` *(agent-internal only)* | devoks-sdlc | `test-author` skill (Phase 1), `new-ui-draft` skill (step 7) |
| `acceptance-test-runner` *(agent-internal only)* | devoks-sdlc | `verify-acceptance-test` skill (Phase 1–4) |
| `browser-visual-diff-capture` *(agent-internal only)* | devoks-browser | `browser-visual-diff` skill (Phase 1–4) |

---

## Available Commands

`devoks-sdlc` has no commands — every entry point is a skill (as of 2026-09-02, when `code-analyze-module`, `code-refactoring`, and `new-feature-by-github-issue` moved to skills too).

### devoks-core

| Command | Description |
|---------|-------------|
| `/devoks-core:setup-mcp` | Install/check recommended MCP servers and dependencies |
| `/devoks-core:setup-project-harness` | Apply base rules/refs, choose a stack preset for `project-convention.md`, and confirm the project structure slots (directories, segments, shared placement) — existing code is compared against the target structure (TRD §3.1 or preset guidance) instead of being frozen as-is. Also records the code-navigation tools adopted after measurement and ensures a project `.claude/CLAUDE.md` exists (delegates creation to the built-in `/init`, which writes to the repo root — the step offers to move it into `.claude/`; checks the run-commands and sensitive-files sections the harness reads) |

### devoks-git

| Command | Description |
|---------|-------------|
| `/devoks-git:git-commit-msg` | Generate Conventional Commits message |
| `/devoks-git:git-create-issue` | Create a GitHub issue |
| `/devoks-git:git-pull-request` | Create a PR (CODEOWNERS-based reviewer assignment) |

> A PreToolUse hook (`hooks/remind-commit-convention.sh`) reminds the Footer author convention right before `git commit` runs, non-blocking — this also covers ad-hoc commits that don't go through the command.

---

## Dependency Summary

> DevOKs plugins do **not** bundle general-purpose MCP servers (Figma, Playwright, Serena, CodeGraph, context7). Install them once at **user/project scope** to avoid duplicate instances and conflicts with your local MCP setup. The `devoks-core` SessionStart hook (`hooks/check-setup-state.sh`) detects missing servers each session and prints install guidance. Code-navigation tools (rg, ast-grep, LSP, CodeGraph, Serena) are opt-in: only those adopted in the project convention's Code Navigation slot are checked (default is rg + ast-grep; the rest are adopted after measurement — see `devoks-core/refs/code-navigation.md`). **No bundled exceptions:** `chrome-devtools-attach` (`:9269` attach-specific config) is registered at user scope via `/devoks-core:setup-mcp` Step 6 — `devoks-browser` no longer bundles it as of 2.0.0 (Node 22+ recommended). `devoks-rn` needs `metro-devtools` at user scope — install it via `/devoks-core:setup-mcp` Step 5, which copies the bundled `metro-mcp.js` to `~/.devoks/mcp/`; it discovers the Metro URL automatically, so no manual update is needed after a Metro restart. See [`docs/mcp-setup-guide.md`](docs/mcp-setup-guide.md) → "설치 정책".

| Plugin | Required | Optional |
|--------|----------|----------|
| devoks-core | — | — |
| devoks-git | `gh` CLI | — |
| devoks-sdlc | `gh` CLI | Figma MCP; Chrome DevTools MCP (`verify-acceptance-test`, `verify-data-flow`); `devoks-browser` plugin (visual-diff) |
| devoks-browser | Chrome DevTools MCP + `~/.claude.json` | Playwright MCP, Figma MCP |
| devoks-rn | `devoks-rn` plugin + Metro running; `metro-devtools` at user scope (`/devoks-core:setup-mcp` Step 5) | `adb` / `xcrun simctl` (screenshots) |

Full setup guide → [`docs/mcp-setup-guide.md`](docs/mcp-setup-guide.md)

---

## Directory Structure

```
devoks-team-harness/
├── .claude-plugin/marketplace.json    # marketplace catalog
├── plugins/
│   ├── devoks-core/
│   │   ├── hooks/                     # SessionStart → MCP/project state check (no auto overwrite)
│   │   ├── commands/                  # setup-mcp, setup-project-harness
│   │   ├── skills/                    # project convention management
│   │   ├── rules/                     # base rules: agent-principles, memory-policy (+ management contract)
│   │   ├── refs/                      # setup 시 주입하는 reference docs
│   │   └── conventions/               # stack-specific project convention presets (bundled, referenced via ${CLAUDE_PLUGIN_ROOT})
│   ├── devoks-git/
│   │   ├── hooks/                     # PreToolUse(Bash) → git commit convention reminder (non-blocking)
│   │   └── commands/                  # Git commands — commit · issue · PR
│   ├── devoks-sdlc/                    # SDLC — feature · test · code review/security · verify
│   ├── devoks-browser/               # browser tools — DevTools attach · visual diff
│   └── devoks-rn/                    # React Native debugging — Metro CDP attach
├── shared/
│   ├── setup/claude.json.template     # ~/.claude.json MCP config template
│   └── templates/CLAUDE.md.project.template
├── docs/
│   ├── README.ko.md                   # Korean README
│   ├── mcp-setup-guide.md             # MCP dependency setup
│   ├── plugin-management.md           # plugin create · validate · deploy workflow
│   ├── CHANGELOG.md                   # completed work & decisions (all plugins)
│   └── ROADMAP.md                     # future improvements (TODO, open items only)
├── setup.sh                           # fallback install script
└── README.md
```

> This tree shows **what lives where**, not how many. The authoritative per-plugin inventory is the **Available Skills / Agents / Commands** tables above — do not add counts here, they drift.

> `plugins/devoks-core/rules/agent-principles.md`, `memory-policy.md` and `plugins/devoks-core/refs/*` are seeded into projects by explicit setup. Stack-specific `project-convention.md` comes from `plugins/devoks-core/conventions/*` presets, is applied explicitly, and remains project-owned afterward.

---

## Roadmap

Planned plugin structure & content improvements are tracked in [`docs/ROADMAP.md`](docs/ROADMAP.md) (TODO format, open items only); completed work and dropped decisions are recorded in [`docs/CHANGELOG.md`](docs/CHANGELOG.md). Highlights: native Android/iOS expansion (`devoks-android`·`devoks-ios`), add a `devoks-release` plugin for the Deploy/Release phase, auto-generate the catalog tables to prevent README drift, and consolidate the severity rubric to a single SSOT.

---

## License

MIT License — Copyright (c) 2026 DevOKs-Lab. See [LICENSE.md](LICENSE.md) for the full text.
