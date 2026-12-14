# MCP & 의존성 설치 가이드

DevOKs 팀 하네스의 스킬·커맨드가 사용하는 MCP 서버와 외부 도구의 설치 방법을 정리합니다.

---

## 설치 정책 (중요)

DevOKs 플러그인은 범용·공유 MCP 서버(Figma·Playwright·Serena·CodeGraph·context7 등)를 **번들하지 않는다**. 플러그인마다 같은 서버를 중복 선언하면 user/project scope에 이미 설치된 서버와 충돌하고(서로 다른 인스턴스·포트·파일락), 사용 가능한 도구 수가 환경마다 달라지기 때문이다.

- **원칙**: 공유 MCP는 **user 또는 project scope에 1회만** 설치한다. 플러그인은 그 단일 서버를 참조만 한다.
- **번들 예외 없음**: `chrome-devtools-attach`(`:9269` 연결 전용 고유 설정)는 `/devoks-core:setup-mcp` Step 6으로, `devoks-rn`의 `metro-devtools`는 Step 5로 각각 user scope에 설치한다 (metro는 Metro URL 자동 조회·재시작 자동 적응). `devoks-browser`는 2.0.0부터 `chrome-devtools-attach`를 번들하지 않는다 — 이전엔 `:9269` 고유 설정을 이유로 예외였으나, 같은 이름의 정의가 플러그인과 user scope에 중복되고 Node 버전·PATH 같은 로컬 설정을 한 곳에서 다룰 수 없어 원칙에 맞췄다.
- **자동 안내**: `devoks-core`의 SessionStart 훅(`hooks/check-setup-state.sh`)이 매 세션 시작 시 권장 MCP의 설치 여부를 점검하고, **누락 항목만** 설치 명령과 함께 안내한다. 모두 설치돼 있으면 아무것도 출력하지 않는다(멱등·non-blocking).
- **도구 네임스페이스 주의**: 설치 방식에 따라 도구 prefix가 다르다 — 플러그인 설치 → `mcp__plugin_<plugin>_<server>__*`, `claude mcp add` → `mcp__<server>__*`. 스킬이 하드코딩한 prefix(Figma=`mcp__plugin_figma_figma__*`, Playwright=`mcp__plugin_playwright_playwright__*`)와 맞추려면 해당 서버는 **플러그인으로 설치**한다.

---

## 빠른 설치 (`/devoks-core:setup-mcp`)

`devoks-core`의 `/devoks-core:setup-mcp` 커맨드를 실행하면 누락된 권장 MCP를 현재 상태에 맞춰 한 번에 설치한다.

- **자동(shell)**: context7 를 `claude mcp add --scope user`로 설치. codegraph 도 같은 방식이지만 **코드 탐색 슬롯에 채택한 프로젝트용 opt-in**이다(5·6절 참조).
- **안내(플러그인)**: figma·playwright·serena 는 `/plugin install` 경로를 안내한다(자동 설치하지 않음) —
  figma·playwright는 prefix 일치, serena는 bare `claude mcp add`의 PyPI 패키지명 충돌 회피가 이유다. serena 도 opt-in이다.
- 이미 설정된 항목은 건너뛰고, 전역 설정 변경 전 실행 명령을 보여주고 확인받는다.

수동 설치가 필요하거나 각 서버의 세부 옵션·인증·초기화가 궁금하면 아래 절을 참고한다.

---

## 의존성 매트릭스

| 플러그인 / 스킬 | 필수 | 선택 |
|----------------|------|------|
| **devoks-core** | — | — |
| **devoks-git** | `gh` CLI | — |
| **devoks-sdlc** (feature commands) | `gh` CLI | — |
| **devoks-sdlc** (`product-design-author` skill · `code-implementer` agent · feature-workflow-runner — 디자인 소스) | — (`tool=none`이거나 디자인 소스가 없으면 불필요) | **프로젝트가 고른 디자인 도구의 MCP만** — 도구는 TRD §2.1·`tool` 인자·`design` 값으로 정해지며 하네스는 특정 도구에 종속되지 않는다. Figma: Figma MCP + `figma:figma-design-to-code`(구현 시)·`figma:figma-use`·`figma:figma-generate-design`(그릴 때) 스킬 — 같은 플러그인 설치(아래 §2), 최초 사용 시 브라우저 로그인, 에디터에 파일을 열어 둘 필요 없음 / Pencil: `mcp__pencil__*` — Pencil 앱/에디터 확장이 등록, 에디터에 `.pen` 파일이 열려 있어야 동작 / Penpot: `mcp__penpot__*`(서버를 `penpot`으로 등록한 경우) — 공식 `penpot-mcp` 서버를 직접 등록, Penpot에서 파일을 열고 MCP 플러그인을 연결해 둬야 동작. Pencil·Penpot은 `setup-mcp` 비대상 |
| **devoks-sdlc** (feature skills: frd/plan) | — | — |
| **devoks-sdlc** (verify-data-flow) | Chrome DevTools MCP | Playwright MCP |
| **devoks-sdlc** (code review/refactor/security) | — | — |
| **devoks-sdlc** (test author/triage) | — | — |
| **devoks-browser** (chrome-devtools) | Chrome DevTools MCP(user scope — `/devoks-core:setup-mcp` Step 6, 3절 참조) | — |
| **devoks-browser** (visual-diff) | Figma MCP, Chrome DevTools MCP (attach) | Playwright MCP (폴백) |
| **devoks-rn** (`metro-devtools-attach`) | `devoks-rn` 플러그인, Metro 실행 중 | `metro-devtools` (user scope — `/devoks-core:setup-mcp` Step 5); `adb` / `xcrun simctl` (스크린샷) |

---

## 1. GitHub CLI (`gh`)

devoks-git 커맨드와 devoks-sdlc의 GitHub 이슈 기반 커맨드에 필요합니다.

```bash
# macOS
brew install gh

# 인증
gh auth login
# → 브라우저 또는 토큰으로 로그인

# 확인
gh api user --jq '.login'
```

---

## 2. Figma MCP

`devoks-sdlc:feature-workflow-runner`(`code-implementer` 화면 Task), `devoks-browser:browser-visual-diff` 에 필요합니다.

### 설치

Claude Code 내에서:
```
/plugin install figma@claude-plugins-official
```

> ⚠️ **`claude mcp add`나 `~/.claude.json` 수동 등록으로 설치하지 마세요.** 설치 방식이 도구 prefix를 결정합니다 —
> 플러그인 설치는 `mcp__plugin_figma_figma__*`, 일반 등록은 `mcp__figma__*`가 됩니다. devoks 스킬은 전자를 하드코딩하고
> 있어 일반 등록으로 깔면 **Figma를 쓰는 스킬이 전부 깨집니다.** (SSOT: `plugins/devoks-core/commands/setup-mcp.md`)

### 함께 제공되는 스킬

이 플러그인은 MCP 서버뿐 아니라 공식 Figma 스킬도 함께 번들합니다. devoks 쪽에서는 그중
**`figma:figma-design-to-code`** 를 사용합니다 — `get_design_context` 호출 전 선행 로드가 필수이며,
asset(아이콘·이미지) 재현 규칙과 응답 힌트 우선순위(Code Connect > 컴포넌트 문서 > 디자인 어노테이션 > 토큰 > raw hex)를 공급합니다.
`code-implementer`·`browser-visual-diff-capture`가 이 게이트를 강제하고, 로드에 실패하면
추측 구현 대신 중단하거나 `blocked`를 반환합니다.

### 인증

Figma 계정 연결은 최초 도구 호출 시 브라우저 OAuth 플로우로 진행됩니다.

---

## 3. Chrome DevTools MCP

`devoks-browser:browser-devtools` 스킬, `devoks-browser:browser-visual-diff`의 라이브 렌더 캡처(**기본 도구**), `devoks-sdlc:verify-data-flow`(browser 환경)에 필요합니다.

### 3-1. devoks 사용자 — `/devoks-core:setup-mcp` Step 6으로 user scope 등록

`devoks-browser`는 2.0.0부터 `chrome-devtools-attach`(`:9269` attach 전용 설정)를 번들하지 않는다
(2026-06-17~2026-10-23은 `plugin.json`의 `mcpServers`로 번들했다). `setup-mcp` Step 6이 등록을 안내하며,
직접 하려면 다음 한 줄이다:

```bash
claude mcp add chrome-devtools-attach --scope user -- npx chrome-devtools-mcp@latest --browserUrl http://127.0.0.1:9269
```

> **구버전(1.x)에서 올라온 경우**: 1.x가 번들한 서버가 남아 있으면 `claude mcp list`에
> `plugin:devoks-browser:chrome-devtools-attach`와 user scope 항목이 함께 보인다(같은 `:9269`에 인스턴스 2개).
> `devoks-browser`를 2.0.0 이상으로 업데이트하면 번들 쪽이 사라진다. 번들에만 의존하던 환경은
> 업데이트 후 서버가 없어지므로 위 명령(또는 `setup-mcp`)으로 등록해야 한다.
>
> **Node 22 이상 권장**: 패키지 `engines`는 `^20.19.0`을 허용하지만 Node 20.19.0에서 `get_css_styles`가
> `longhandValues.intersection is not a function`으로 실패한다(`Set.prototype.intersection`은 Node 22+,
> 2026-10-23 실측 — 나머지 도구는 Node 20에서도 동작). 특정 Node로 고정하려면 `-e PATH=<node22 bin>:...`을
> 붙여 등록한다(로컬 선택 — `setup-mcp`는 nvm 경로를 대신 정하지 않는다).

### 3-2. devoks 없이 단독으로 쓰는 경우 — `~/.claude.json`에 직접 등록

3-1의 `claude mcp add`와 같은 결과이며, JSON을 직접 편집하려면:

```json
{
  "mcpServers": {
    "chrome-devtools-attach": {
      "command": "npx",
      "args": ["chrome-devtools-mcp@latest", "--browserUrl", "http://127.0.0.1:9269"],
      "type": "stdio"
    }
  }
}
```

> ⚠ **주의**: `~/.claude.json`과 `~/.claude/settings.json`은 다른 파일입니다.
> MCP 서버 등록은 `~/.claude.json`에 해야 합니다. (공식 `chrome-devtools-mcp` 플러그인의 스킬 파일만
> 필요하면 `/plugin install chrome-devtools-mcp@claude-plugins-official` — 마켓플레이스는
> `chrome-devtools-plugins`가 아니라 `claude-plugins-official`이다. 2026-08-10 확인.)

### 3-3. Chrome 디버그 모드로 실행

> `setup-mcp.md` Step 6은 이 명령을 **런처 스크립트**(`~/.devoks/bin/chrome-debug.sh`)로 만들어
> 두도록 승격했다(포트·user-data-dir 고정, 시작 URL만 인자, 이미 떠 있으면 재실행 안 함).
> 아래는 런처 없이 직접 한 번 띄울 때의 최소 명령이다.
>
> 두 문서는 SSOT-미러 관계가 아니다 — `setup-mcp.md`는 대상 프로젝트에 설치되는 실행형 지침
> (플러그인 루트 밖 참조 불가라 자기완결적이어야 함)이고, 이 문서는 harness 저장소 자체의
> 유지보수자용 배경 설명이다. 목적이 달라 동기화 의무 없이 각자 독립적으로 고친다.

```bash
# macOS
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
  --remote-debugging-port=9269 \
  --user-data-dir="$HOME/.claude/chrome-dev-mcp/" \
  http://localhost:5500

# 연결 확인
curl -s http://127.0.0.1:9269/json | python3 -m json.tool
```

### 사용하는 도구 prefix

```
mcp__chrome-devtools-attach__*
```

> `mcp__plugin_chrome-devtools-mcp_chrome-devtools__*` 와 혼용하지 마세요 (다른 prefix).

---

## 4. Playwright MCP

`devoks-browser:browser-visual-diff`의 라이브 렌더 캡처 **폴백 도구**입니다(기본 도구는 Chrome DevTools MCP).

### 설치

```
/plugin install playwright@claude-plugins-official
```

> ⚠️ **`@playwright/playwright-mcp` 형식이나 `claude mcp add` 수동 등록으로 설치하지 마세요.**
> 마켓플레이스 참조 형식은 `<플러그인>@<마켓플레이스>`이며(예: `figma@claude-plugins-official`),
> `@playwright/playwright-mcp`는 존재하지 않는 참조라 실패합니다(2026-08-10 확인 — 과거엔 맞았을
> 수 있으나 현재는 아니다). SSOT: `plugins/devoks-core/commands/setup-mcp.md` Step 4.

---

## 5. CodeGraph MCP

**opt-in** — 코드 탐색 슬롯(Project Decisions Code Navigation)에 `codegraph`를 채택한 프로젝트에서만 설치합니다. 다중 파일·다중 홉 호출 관계 탐색용이며, 어떤 devoks 스킬도 이 도구를 전제하지 않습니다. 채택은 실측 뒤에 합니다(`plugins/devoks-core/refs/code-navigation.md` §5).

### 설치 및 초기화

공식 플러그인이 없어 CLI를 직접 설치해야 합니다:

```bash
# CodeGraph CLI 설치 (GitHub → npm 전역 설치, 실제 패키지명 @colbymchenry/codegraph)
npm install -g colbymchenry/codegraph

# MCP 서버로 등록
claude mcp add codegraph --scope user -- codegraph serve --mcp

# 프로젝트 인덱싱 (선택)
codegraph install "$CLAUDE_PROJECT_DIR"
```

SSOT: `plugins/devoks-core/commands/setup-mcp.md` Step 3(codegraph). (2026-08-10 확인·정정 —
과거 버전은 `codegraph-mcp`라는 별개 패키지명을 안내했으나 실제 CLI는 위 명령으로 동작한다.)

---

## 6. Serena MCP

**opt-in** — 코드 탐색 슬롯에 `serena`를 채택한 프로젝트에서만 설치합니다. 심볼 단위 편집용이며, 어떤 devoks 스킬도 이 도구를 전제하지 않습니다. 채택은 실측 뒤에 합니다(`plugins/devoks-core/refs/code-navigation.md` §5).

### 설치

```
/plugin install serena@claude-plugins-official
```

> ⚠️ **`claude mcp add`나 `~/.claude.json` 수동 등록(`uvx serena@latest`)으로 설치하지 마세요.**
> PyPI의 `serena` 패키지는 이 도구(`oraios/serena` 코드 심볼탐색 에이전트)와 **무관한 별개
> 프로젝트**(AMQP 0-9-1 클라이언트)입니다 — 이름이 같을 뿐입니다(2026-08-10 확인,
> `pypi.org/project/serena`). 그대로 실행하면 엉뚱한 패키지가 설치됩니다.
>
> 프로젝트 경로는 설치 시점 CLI 플래그(`--project`)가 아니라 **런타임 `activate_project`/
> `onboarding` 도구 호출**로 지정합니다 — 슬롯에 serena가 채택돼 있으면 SessionStart 훅이 `.serena/project.yml` 부재 시
> 이 도구 사용을 안내합니다. SSOT: `plugins/devoks-core/commands/setup-mcp.md` Step 4.

---

## 7. Metro DevTools MCP (React Native)

`devoks-rn:metro-devtools-attach` 스킬 — JS 콘솔 확인, Zustand·TanStack Query 상태 조회, 네트워크 모니터링에 필요합니다. 에뮬레이터 스크린샷은 MCP 없이 `adb`/`xcrun simctl`로 즉시 사용 가능합니다.

### 7-1. 플러그인 설치

```
/plugin install devoks-rn@devoks-plugins
/reload-plugins
```

### 7-2. metro-devtools MCP 설치 (`/devoks-core:setup-mcp` Step 5)

`devoks-rn` 플러그인에 번들된 `metro-mcp.js`를 `~/.devoks/mcp/`에 복사한 뒤 user scope에 등록합니다.  
Metro `/json` 엔드포인트로 WebSocket URL을 **자동 조회**하므로, Metro 재시작 후 별도 갱신 없이 자동 적응합니다.

```bash
# 1. 스크립트를 devoks 관리 경로에 복사
mkdir -p ~/.devoks/mcp
SCRIPT=$(find ~/.claude/plugins/cache/devoks-plugins/devoks-rn -name "metro-mcp.js" \
          -path "*/scripts/*" 2>/dev/null | sort -V | tail -1)
cp "$SCRIPT" ~/.devoks/mcp/metro-mcp.js

# 2. user scope에 등록
claude mcp add metro-devtools --scope user \
  -- node --experimental-websocket ~/.devoks/mcp/metro-mcp.js
```

Claude Code 재시작 후 `mcp__metro-devtools__*` 도구가 활성화됩니다.

> ⚠ `devoks-rn` 플러그인 업데이트 후에는 위 1·2단계를 재실행해 스크립트를 갱신하세요.

### 사용하는 도구 prefix

```
mcp__metro-devtools__*
```

> `mcp__plugin_devoks-rn_metro-devtools__*` 및 `mcp__chrome-devtools-attach__*` 와 혼용하지 마세요.

자세한 디버깅 패턴·트러블슈팅 → `devoks-rn:metro-devtools-attach` 스킬 또는 `/devoks-core:setup-mcp` 커맨드.

---

## 8. ast-grep CLI (선택 — MCP 아님)

호출 인자·멀티라인 같은 구조 패턴 검색과, 동일 AST 패턴 N건의 일괄 치환(코드모드)에 씁니다. MCP 서버가 아니라 CLI 의존성이라 스키마 비용이 없고, 코드 탐색 도구의 기본 세트(rg + ast-grep)에 속합니다.

```bash
brew install ast-grep          # macOS
# 또는
npm install -g @ast-grep/cli

ast-grep --version
```

`sgconfig.yml` 스캐폴드는 이 문서도 `setup-mcp.md`도 만들지 않습니다 — 규칙 디렉토리 경로와
언어 id가 스택·레이아웃에 따라 달라서, 스택을 확정하는 `setup-project-harness`가 적용한
preset의 "구조 패턴 일괄 치환(ast-grep)" 절이 SSOT입니다(각 preset에 실측 함정 표 포함).

SSOT: `plugins/devoks-core/commands/setup-mcp.md` Step 7 +
`plugins/devoks-core/conventions/<preset>/project-convention.md`.

---

## 9. Context7 MCP (선택)

라이브러리 문서 조회에 사용됩니다 (devoks-sdlc의 웹 검색 대안).

```bash
# ~/.claude.json
{
  "mcpServers": {
    "context7": {
      "command": "npx",
      "args": ["-y", "@upstash/context7-mcp@latest"],
      "type": "stdio"
    }
  }
}
```

---

## `~/.claude.json` 전체 템플릿

`shared/setup/claude.json.template` 파일을 복사해 사용하세요:

```bash
cp devoks-team-harness/shared/setup/claude.json.template ~/.claude.json
# 이후 필요 없는 항목 제거 및 경로 수정
```

---

## Claude Code `/mcp` 명령어 참고

```
/mcp list              # 등록된 MCP 서버 목록 및 상태
/mcp add <name>        # MCP 서버 추가 (대화형)
/mcp remove <name>     # MCP 서버 제거
```

---

## 플러그인 조합별 최소 설치

### 최소 구성 (Git 워크플로우만)
```bash
brew install gh && gh auth login
/plugin install devoks-core@devoks-plugins
/plugin install devoks-git@devoks-plugins
```

### 기능개발 구성
```bash
# 위 최소 구성 +
/plugin install devoks-sdlc@devoks-plugins
/plugin install figma@claude-plugins-official    # Figma 시안으로 화면 구현 시
```

### 코드 품질 구성
```bash
# 최소 구성 +
/plugin install devoks-sdlc@devoks-plugins
# serena·codegraph는 opt-in — 코드 탐색 슬롯에 채택한 프로젝트에서만 설치한다 (5·6절 참조)
# 기본 도구(rg·ast-grep)는 8절 참조
```

### React Native 구성
```bash
# 최소 구성 +
/plugin install devoks-rn@devoks-plugins
# Metro 실행 후 /devoks-core:setup-mcp Step 5 실행 — metro-devtools user scope 등록 (7절 참조)
```

### 풀 구성
```bash
# 전체 설치
/plugin install devoks-core@devoks-plugins
/plugin install devoks-git@devoks-plugins
/plugin install devoks-sdlc@devoks-plugins
/plugin install devoks-browser@devoks-plugins
# /plugin install devoks-rn@devoks-plugins   # RN 프로젝트 시

# MCP 설치
/plugin install figma@claude-plugins-official
/plugin install playwright@claude-plugins-official
# serena는 opt-in(채택한 프로젝트에서만): /plugin install serena@claude-plugins-official (6절 참조)
# chrome-devtools-attach는 플러그인이 아니라 user scope 등록 — /devoks-core:setup-mcp Step 6 (3절 참조)
# codegraph도 opt-in — 공식 플러그인이 없어 CLI 직접 설치 (5절 참조)
# ast-grep은 MCP가 아니라 CLI — brew install ast-grep (8절 참조)
# RN 프로젝트: /devoks-core:setup-mcp Step 5 실행 — metro-devtools user scope 등록 (7절 참조)
```
