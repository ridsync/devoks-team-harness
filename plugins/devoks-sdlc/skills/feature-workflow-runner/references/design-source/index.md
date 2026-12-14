# 디자인 소스 어댑터 — 색인

화면 Task의 `design` 값(디자인 소스)을 **읽어서 구현하는** 도구별 절차의 색인이다. 도구는 프로젝트가 고른다(TRD §2.1 · `tool` 인자 · `design_file`) —
워크플로우 문서는 도구 이름을 나열하지 않고 이 색인과 어댑터만 가리킨다. 그림을 **그리는** 절차는 `${CLAUDE_PLUGIN_ROOT}/skills/product-design-author/references/tool-<도구>.md`가 맡는다(역할이 달라 파일을 나눈다).

## 어댑터 선택 (`design` 값의 형태로 판별)

| `design` 값 | 어댑터 |
|---|---|
| Figma URL(`figma.com/...`) | `figma.md` |
| `.pen` 경로 | `pencil.md` |
| Penpot 파일 URL | `penpot.md` |
| 위 어디에도 해당 없음 | 어댑터 없음 — 추측 구현 금지, `blocked`(blocker: "지원 어댑터 없는 디자인 소스: <값>") |

## 지원 범위

| 도구 | 읽어서 구현(이 폴더) | 그려서 작도(`product-design-author` `tool=`) |
|---|---|---|
| Figma | ✅ `figma.md` | 어댑터 미작성 — 도구 자체로는 가능, `tool-figma.md`만 없다(`docs/ROADMAP.md` 보류 항목) |
| Pencil | ✅ `pencil.md` | ✅ `tool-pencil.md` |
| Penpot | ✅ `penpot.md` | ✅ `tool-penpot.md` |

표의 빈칸은 도구의 한계가 아니라 **어댑터 작성 여부**다. 도구를 쓴 적이 없어도 어댑터는 두 방향 모두 같은 구성으로 추가할 수 있다.

## 어댑터 공통 구성

각 어댑터는 같은 절 구성이다: ① 읽기 절차(도구 스키마 로드 → 연결·대상 확인 → 공식 가이드 선행 → 대상 프레임 **읽기만**) ② 실패 시 `blocked` 조건과 blocker 문구 ③ 위임 전 확인(HITL) ④ 구현 후 대조(체크리스트 4번이 따른다).
공통 규칙(문서가 SSOT·프레임은 시각 참고·명세 누락 후보 보고·추측 구현 금지)은 `code-implementer`의 「디자인 소스가 걸린 태스크」 절이 SSOT이며 어댑터에 다시 쓰지 않는다.

## 도구를 추가할 때

1. 이 폴더에 `<도구>.md`를 같은 절 구성으로 추가하고, 위 선택 표에 `design` 값의 형태를 한 줄 더한다.
2. `code-implementer` frontmatter `tools:`에 그 도구의 MCP prefix를 더한다(정적 식별자라 여기서만 고친다).
3. 그리는 절차가 필요하면 `product-design-author/references/tool-<도구>.md`와 `tool` 슬롯 값을 더한다.
이 세 곳 밖의 워크플로우 문서는 고치지 않는다 — 고쳐야 한다면 도구 이름이 새어 나간 것이다.
