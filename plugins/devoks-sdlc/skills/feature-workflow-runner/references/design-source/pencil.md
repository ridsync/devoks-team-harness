# 디자인 소스 어댑터 — Pencil (`.pen`)

> 선택 기준과 공통 구성은 `index.md`.

## 읽기 절차

`design`(또는 WIREFRAMES frontmatter `design_file`)이 `.pen`이면 아래 순서를 따른다. `.pen`은 암호화돼 있어 **Read·Grep으로 열지 않는다** — Pencil MCP로만 읽는다.

1. 도구 스키마를 로드한다:
   ```
   ToolSearch("select:mcp__pencil__get_app_state,mcp__pencil__read_skill,mcp__pencil__execute")
   ```
2. `get_app_state`로 에디터에 열린 파일이 대상 `.pen`인지 확인한다. Pencil MCP는 에디터에 파일이 열려 있어야 동작한다.
3. `read_skill()`로 Pencil 공식 가이드를 먼저 읽는다 — `execute`의 읽기·스크린샷 사용법은 Pencil 쪽이 SSOT이고 버전마다 바뀐다.
4. `execute`로 대상 프레임을 **읽기만** 한다: `design`에 적힌 W-n 프레임(PC·모바일 변형)과 셸 프레임(W-0 — 없으면 프레임 안의 반복 영역)의 블록 순서·텍스트·구조. 필요하면 프레임 스크린샷으로 확인한다. 캔버스를 고치지 않는다.
5. 읽은 구조를 기준으로 2단계에서 파악한 프로젝트 스택·기존 컴포넌트·토큰으로 구현한다. 와이어프레임(lo-fi)의 회색 박스·시스템 폰트를 시각값으로 옮기지 않는다 — 시각값은 DESIGN.md·토큰이 정한다.

## 실패 시 `blocked`

**blocked 반환** — Pencil MCP 미등록, `ToolSearch` 로드 실패, 파일 미오픈(`A file needs to be open in the editor`)이나 다른 파일이 열림, 프레임 미발견이 해당한다.
blocker에 "Pencil 디자인 열람 불가"와 필요한 조치("에디터에 `<design_file>`을 열어 두고 재위임" 등)를 적는다.

## 위임 전 확인 (HITL)

Pencil은 에디터에 파일이 열려 있어야 읽힌다. 위임 전에 대상 `.pen`이 열려 있는지 사용자에게 한 번 확인한다. `.pen` 프레임은 이름으로 지목한다 — node ID는 문서 값이 캔버스와 어긋나거나 하위 노드일 수 있으므로, 넘기려면 그 ID가 해당 이름의 최상위 프레임인지 조회해 확인하고 확인하지 못했으면 이름만 넘긴다. 받은 쪽은 이름과 ID가 어긋나면 이름을 따르고 리포트에 남긴다.

## 구현 후 대조

대상 프레임 스크린샷(Pencil MCP `execute`)과 라이브 렌더 스크린샷(`devoks-browser:browser-devtools`)을 나란히 육안 대조한다. 자동 diff 지원은 `docs/ROADMAP.md`(저장소 루트)에서 추적한다.
