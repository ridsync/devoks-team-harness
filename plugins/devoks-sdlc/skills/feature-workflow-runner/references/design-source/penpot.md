# 디자인 소스 어댑터 — Penpot

> 선택 기준과 공통 구성은 `index.md`.

## 읽기 절차

Penpot 파일은 Read·Grep으로 열 수 없다 — Penpot MCP로만 읽는다.

1. 도구 스키마를 로드한다:
   ```
   ToolSearch("select:mcp__penpot__high_level_overview,mcp__penpot__penpot_api_info,mcp__penpot__execute_code,mcp__penpot__export_shape")
   ```
2. `high_level_overview`로 연결을 확인하고, `execute_code`로 현재 연결된 파일이 `design`의 대상 파일인지 확인한다. Penpot MCP는 워크스페이스에서 파일을 열고 MCP 플러그인을 연결해 둬야 동작한다.
3. `high_level_overview`·`penpot_api_info`로 공식 사용법을 먼저 읽는다 — Plugin API는 Penpot 쪽이 SSOT이고 버전마다 바뀐다.
4. `execute_code`로 대상 보드를 **읽기만** 한다: `design`에 적힌 W-n 보드(PC·모바일 변형)와 셸 보드(W-0 — 없으면 보드 안의 반복 영역)의 블록 순서·텍스트·구조. 필요하면 `export_shape`로 보드 이미지를 내보내 확인한다. 캔버스를 고치지 않는다.
5. 읽은 구조를 기준으로 2단계에서 파악한 프로젝트 스택·기존 컴포넌트·토큰으로 구현한다. 와이어프레임(lo-fi)의 회색 박스·시스템 폰트를 시각값으로 옮기지 않는다 — 시각값은 DESIGN.md·토큰이 정한다.

## 실패 시 `blocked`

**blocked 반환** — Penpot MCP 미등록, `ToolSearch` 로드 실패, 플러그인 미연결, 다른 파일이 연결됨, 보드 미발견이 해당한다.
blocker에 "Penpot 디자인 열람 불가"와 필요한 조치("Penpot에서 `<design_file>`을 열고 MCP 플러그인을 연결한 뒤 재위임" 등)를 적는다.

## 위임 전 확인 (HITL)

Penpot은 워크스페이스에서 대상 파일을 열고 MCP 플러그인을 연결해 둬야 읽힌다. 위임 전에 연결돼 있는지 사용자에게 한 번 확인한다. 보드는 이름으로 지목한다.

## 구현 후 대조

대상 보드 이미지(Penpot MCP `export_shape`)와 라이브 렌더 스크린샷(`devoks-browser:browser-devtools`)을 나란히 육안 대조한다. 자동 diff 지원은 `docs/ROADMAP.md`(저장소 루트)에서 추적한다.
