# 디자인 소스 어댑터 — Figma

> 선택 기준과 공통 구성은 `index.md`.

## 읽기 절차

Task 설명·`context`·FRD에 Figma URL이나 노드 ID가 있으면 아래 순서를 따른다.

1. URL에서 `fileKey`와 `nodeId`(`node-id=598-562` → `598:562`, 하이픈→콜론)를 추출한다.
   브랜치 URL(`.../branch/:branchKey/...`)이면 `branchKey`를 `fileKey`로 쓴다.
   `node-id`가 없는 파일 단위 URL이면 스펙 공백이므로 **blocked** 반환.
2. 도구 스키마를 로드한다:
   ```
   ToolSearch("select:mcp__plugin_figma_figma__get_design_context,mcp__plugin_figma_figma__get_screenshot")
   ```
3. **`get_design_context` 호출 전에 공식 Figma 스킬을 먼저 로드한다** (건너뛰지 않는다):
   ```
   Skill(skill="figma:figma-design-to-code")
   ```
   asset(아이콘·이미지) 재현 규칙과 응답 힌트 우선순위(Code Connect 스니펫 > 컴포넌트 문서 링크 > 디자인 어노테이션 > 디자인 토큰 > raw hex·절대좌표)를 공급한다.
4. `get_design_context(fileKey, nodeId, skillNames="figma-design-to-code")`로 조회한다.
   `get_screenshot`은 확인용 보조이며 `get_design_context`의 대체재가 아니다.
   응답이 sparse metadata이거나 하위 레이어 ID만 오면 구현 대상 하위 노드로 한 번 더 호출한다.
5. 반환 코드(React + Tailwind)는 **레퍼런스**다 — 2단계에서 파악한 프로젝트의 스택·기존 컴포넌트·토큰으로 변환해 구현한다. 그대로 붙여넣지 않는다.

## 실패 시 `blocked`

**blocked 반환** — figma 플러그인 미설치, `ToolSearch` 로드 실패, 권한 오류, 노드 미발견이 해당한다.
blocker에 "Figma MCP/스킬 사용 불가"와 필요한 조치(`/plugin install figma@claude-plugins-official` 등)를 적는다.
아이콘을 임의의 인라인 SVG로 그리거나 설명만으로 레이아웃을 지어내는 우회는 금지다.

## 위임 전 확인 (HITL)

노드 ID가 없는 파일 단위 URL이면 위임 전에 대상 노드를 받는다.

## 구현 후 대조

`devoks-browser:browser-visual-diff`로 Figma 노드와 라이브 렌더를 자동 diff한다(react-web·nextjs 한정 — 그 밖 preset은 육안 확인).
