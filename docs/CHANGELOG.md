# CHANGELOG — devoks-team-harness

이 저장소에서 **로드맵에 따라 반영·변경·폐기된 모든 작업**의 이력. 플러그인 전체와 저장소 문서·규칙을 함께 다룬다.
열린 항목(할 일)은 [`ROADMAP.md`](ROADMAP.md)가 SSOT이고, 항목을 끝내면 ROADMAP에서 지우고 여기에 기록한다.

- **`plugins/devoks-core/CHANGELOG.md`와의 관계** — 그 파일은 devoks-core 전용이며 설치 프로젝트의 `devoks-core:maintain-project-harness`가 버전 구간별 `파일 › 섹션: 변경 — 사유`를 읽는 **기계용 기록**이다(플러그인과 함께 배포됨). 이 파일은 저장소 유지보수자용 **작업 이력**이다. devoks-core 변경은 여기엔 요약과 버전만 적고 파일 단위 상세는 core CHANGELOG에만 둔다 — 두 곳에 같은 상세를 쓰면 둘 다 SSOT가 되어 어긋난다.
- **형식** — 날짜 내림차순. 항목 하나 = 반영 작업 하나. 제목 줄에 날짜와 플러그인 버전 변화(`plugin a → b`)를 적고, 본문은 배경 · 반영 · 검증 · 의도적 미반영(해당 시)을 쓴다. 폐기·기각 결정이 중심인 항목은 제목 앞에 `[폐기]`를 붙인다.
- **이력은 소급 수정하지 않는다** — 당시 사실이므로 현재 기준으로 고치지 않는다. 2026-10-23 이전 항목은 당시 `docs/roadmap.md`(현 `ROADMAP.md`) "완료 / 최근 반영" 섹션을 원문 그대로 옮긴 것이다(2026-10-29, 제목 줄 형식만 변환) — 본문 속 `docs/roadmap.md` 표기는 당시 이름이다.

---

## **탐색 도구 정리 — 지시는 슬롯 한 곳, LSP·context-mode 조건부, Serena·CodeGraph 폐기** (2026-12-24, `devoks-core` `3.4.0 → 3.5.0`, `devoks-sdlc` `4.6.0 → 4.6.1`)
- 배경: context-mode는 꺼져 있고 Serena·CodeGraph는 쓰지 않는데 사용하라는 문구가 여러 곳에 남아 있었다. 하네스 쪽 누락은 preset 6종의 "단건 심볼 편집은 Serena"와, 채택하지 않은 도구까지 권하는 슬롯 가이드 줄이었다.
- 결정(사용자): 도구 지시는 한 곳에만 두고, 고정 언급이 필요 없으면 지운다. 위치는 기존 결정(2026-12-02)대로 convention의 Code Navigation 슬롯이다 — 항상 로드되고 SessionStart 훅이 `adopted:`를 읽는다. `CLAUDE.md`(이중 관리)·전역 `CLAUDE.md`(미채택 프로젝트에도 적용)·`agent-principles`(도구 이름이 맞지 않음)는 기각했다.
- 반영: preset 6종 슬롯·ast-grep 절, `memory-policy.md`, `code-navigation.md`, setup-project-harness 8단계 문구(상세는 core CHANGELOG 3.5.0), `task-delegation.md`의 CodeGraph 예시 삭제.
- 검증: `claude plugin validate --strict`(core·sdlc), `bash -n`, SessionStart 훅 스모크 6종(임시 HOME) — 템플릿 그대로, LSP 정상·미설치, context-mode 꺼짐·프로젝트에서 켬, 폐기 도구가 슬롯에 남은 경우(침묵). 폐기 도구 이름은 CHANGELOG를 빼고 `code-navigation.md` §8과 ROADMAP 한 줄에만 남음. **LSP·context-mode가 실제 작업에서 조건대로 쓰이는지는 측정하지 않았다.**
- 도구 판정(사용자 결정): 공개 측정과 최근 30일 세션 집계(rg/grep 포함 명령 8,000회, LSP 11회, Serena 1회, CodeGraph 0회)를 보고 정했다. **LSP·context-mode는 조건부 활용**, **Serena·CodeGraph는 폐기**하고 `refs/code-navigation.md` §8에만 참고로 남긴다. context-mode는 2026-09-18 도입 기각을 조건부로 완화한 것이다 — 당시 문제였던 훅 고정비는 채택한 프로젝트에서만 켜는 것으로, 조회 계열의 낮은 효용은 `ctx_execute` 계열로 용도를 좁혀 다룬다.
- 폐기 반영: `setup-mcp`·SessionStart 훅·`mcp-setup-guide.md`(절 번호 재정렬)·README 2종·`shared/` 템플릿·maintenance 체크리스트·ROADMAP.
- 의도적 미반영: ① `test-run-triage` 등 스킬 본문 — context-mode를 전제하지 않고 파일 리다이렉트를 기본으로 유지한다. ② CHANGELOG 과거 항목 — 당시 사실이라 고치지 않는다. ③ 설치 프로젝트의 사본 — 배포 뒤 `maintain-project-harness`로 갱신한다.

## **재사용 자산을 설계 단계에서 요소별로 판정** (2026-12-24, `devoks-sdlc` `4.6.0`에 포함)
- 배경: careerstack에서 공용 버튼이 있는데 채움 버튼 스타일을 11개 파일이 직접 썼다. 11개 모두 FRD §4.5에 공용 버튼이 빠진 기능 7개(F-1·3·5·6·7·10·11)에서 나왔고, 적어 둔 기능 4개(B-2·B-10·F-4·F-4 비주얼 정렬)에서는 0개였다. §4.5는 자유 서술이라 기본 UI가 빠지기 쉽고, 자산이 요구에 맞는지(최대 40px ↔ 필요 44~56px) 확인하지 않았으며, 단순 기능은 생략할 수 있었다.
- 결정(사용자): 구현 후 리뷰보다 **설계에서 먼저 찾아 재사용**하는 것을 주 방어선으로 둔다.
- 반영: FRD 템플릿 §4.5를 요소별 표(`그대로`/`확장`/`신규`)로 변경, `design-spec.md` §4.5 작성법(화면 기능은 단순해도 채움), frd-author 절차 6·완료 기준, runner Phase 1. `task-pr-splitting.md`·plan-author — `확장`은 쓰는 Task보다 앞선 별도 Task. 보조: `code-implementer` 재사용 사다리 ①을 컴포넌트·스타일·토큰·상수로 확장, `review-execution.md` `reuse` 대상 확대와 검색·§4.5 대조 절차.
- 검증: `claude plugin validate --strict`. 예제 프로젝트(공용 버튼 최대 40px, 비슷한 기존 화면이 52px 버튼을 직접 씀)에서 `--plugin-dir` 헤드리스 실행 — ⑴ `feature-frd-author`가 §4.5 표 11행을 채우고 52px 버튼을 `확장`으로 판정, 기존 화면의 직접 작성 버튼은 복사 대상에서 제외 ⑵ `code-implementer`가 플러그인 경로 Read에 성공하고 공용 버튼 확장 규칙을 지침대로 답변. 각 1회이며 변경 전 버전과 비교하지 않았다. **PLAN의 `확장` Task 분리와 코드 리뷰의 §4.5 대조는 실행 검증하지 않았다.**
- 의도적 미반영: ① 전체 자산 목록 문서 — 코드와 어긋난다. ② 중복 스타일 lint·CI 검사 — 도구 도입은 별도 판단이 필요하다. ③ `traceability.md` 커버리지에 §4.5 추가 — 설계 선택은 `DSN`처럼 강제 대상이 아니다. ④ 기존 FRD 소급 수정 — 새 FRD부터 적용한다.

## **구현 후 체크리스트 4번에 화면 간 일관성 점검 추가** (2026-12-24, `devoks-sdlc` `4.6.0`에 포함)
- 배경: Opus 5.6 가이드의 "보이는 결과물은 2차 수정" 권고를 계기로 2026-12-04 결정(polish 별도 단계 없음)을 다시 검토했다. careerstack 실측 — `code-implementer`는 브라우저 도구가 없어 렌더를 보지 못하고, 라이브 대조 기록 11건 중 7건에서 구현 결함이 나왔다. 대조를 거친 화면에서도 독립 비평 2회가 합쳐 15건을 찾았다(화면 간 불일치 5 · 문서와 다름 4 · 세부 6, 모두 실제 현상, 사용을 막는 결함 0).
- 결정(사용자): 별도 단계·스킬은 계속 두지 않는다. 4번 안에서 **PR마다 1회**, 바뀐 화면을 비슷한 기존 화면과 비교한다. PR 단위인 이유는 구현 검증·코드 리뷰와 같은 단위이고 PR에 스크린샷을 올리기 때문이다.
- 반영: `ui-consistency-check.md` 신설(시점·절차·분류·보고·근거), `post-implementation-checklist.md` 4번·환경별 표·메뉴 라벨·선택 결과 처리, `workflow-map` 표 A-1.
- 검증: `claude plugin validate --strict`, 참조 파일 존재. **추가한 절차를 실제 PR 마무리에서 실행하는 라이브 검증은 하지 않았다**(근거 실측은 같은 방식의 수동 실행).
- 의도적 미반영: ① Task마다 점검·2라운드 반복 — 남은 결함이 대부분 세밀해 비용이 앞선다(2라운드 효과는 측정하지 않음). ② orchestration `gates.ui` — 어느 화면에 맞출지 사람이 정해야 해 비-HITL에 맞지 않는다. ③ RN·네이티브 — 실측 근거가 없다. ④ `git-pull-request` 로컬 이미지 첨부 — URL만 받는 현재 계약을 유지하고 캡처 경로를 안내한다. ⑤ 전용 에이전트 신설 — 새 에이전트 1명에 맡기는 것으로 충분하다. ⑥ README 다이어그램 — 4번의 위치·조건이 그대로다.

## **Opus 5.6 가이드 반영 — 검증 반복 상한 · 리뷰 지적 확인 · 모델/effort 문서 정정** (2026-12-24, `devoks-core` `3.3.0 → 3.4.0`, `devoks-sdlc` `4.5.0 → 4.6.0`, `devoks-sdlc-orchestration` `0.3.5 → 0.3.6`)
- 배경: [Opus 5.6 가이드](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/)를 하네스와 대조했다. 이 모델은 기본으로 검증을 더 많이 하고, 다른 에이전트의 반대가 틀려도 멈출 수 있다고 한다. 하네스에는 테스트 하한만 있고 상한이 없었으며, 코드리뷰 지적을 사실 확인 없이 고치는 구조였다.
- 반영:
  - `agent-principles` 6번에 검증 반복 상한(상세는 core CHANGELOG 3.4.0). runner·executor의 DoD 점검은 마지막 실행 뒤 코드가 그대로면 그 출력을 근거로 쓴다.
  - `code-review` Phase 3 — 고치기 전에 지적을 코드로 확인하고, 틀린 지적은 근거와 함께 제외 보고한다. Critical/High 제외는 사용자 확인이 필요하다. orchestration 자동 수정 루프도 같은 기준이며, Critical/High를 틀렸다고 판단해도 통과시키지 않고 에스컬레이션한다.
  - `plugin-management.md` §12 — 모델 결정 우선순위(환경변수가 1순위라는 서술이 현재 공식 문서와 달랐다), `effort` 생략 시 동작, 모델 예시·Fable 역할 갱신.
  - ROADMAP — `/doctor prompt-audit` 계기를 "분기마다"에서 "모델이 바뀔 때"로 변경, `sonnet` 에이전트 `effort` 명시 여부 등록.
- 검증: 세 플러그인 `claude plugin validate --strict`. **실제 작업에서 검증 횟수·소요 시간이 줄어드는지는 측정하지 않았다.**
- 의도적 미반영: ① `task-delegation.md` 재실행 트리거·커밋 단위 경계 검증·비-HITL 게이트 — 증거가 의심스럽거나 합친 상태를 보는 검사라 중복이 아니다. ② 에이전트 모델 배치 — 바꿀 근거가 글에 없다. ③ README·`docs/README.ko.md`·`marketplace.json`·`mcp-setup-guide.md` — 카탈로그 설명·MCP 불변.

## **PLAN의 "PR" 묶음을 커밋 단위로 바꾸고 GitHub PR과 분리** (2026-12-23, `devoks-sdlc` `4.4.0 → 4.5.0`, `devoks-sdlc-orchestration` `0.3.4 → 0.3.5`)
- 배경: PLAN은 Task 묶음을 PR1·PR2로 불렀지만 실행 스킬은 그 단위로 PR을 만들지 않고 `git-pull-request`는 브랜치 전체를 PR 하나로 만든다. aware-react-app에서 PLAN의 "PR"은 10개인데 GitHub PR은 0개라 사용자가 혼동했다(해당 세션의 개선 요청).
- 결정(사용자): 요청서의 "변경 묶음(묶음 A)" 대신 **커밋 단위**를 쓴다 — Task → 커밋 → PR이 Git 구조와 그대로 맞고 새 용어가 없다. 단위는 PLAN에서 확정하고 구현 중에는 조정만 한다(구현 뒤에는 변경이 같은 파일에 섞여 나누기 어렵다).
- 반영:
  - `task-pr-splitting.md` — 「커밋 단위 기준」(한 줄로 설명됨·그 시점에 통과·따로 되돌릴 수 있음)과 「GitHub PR 기준」(기본 1개, 조건을 만족하면 N개, 장기 브랜치는 "나중에")으로 분리한 SSOT. PR은 커밋 단위를 순서대로 묶고, PR 크기 때문에 FRD를 나누지 않는다(사용자 결정 — FRD는 기능 단위). 이전 형식 PLAN 읽기 규칙 포함. 파일명은 참조가 많아 유지.
  - `commit-units.md` 신설 — 커밋 방식(자동 커밋/매번 확인/커밋하지 않음)을 착수 때 한 번 확인(커밋 단위 2개 이상일 때만), 경계 검증, 경로 지정 스테이징, `base_commit` 기록. PR이 여러 개면 PR 경계에서 멈추고 다음 PR을 "병합 후 이어서"(권장) 또는 Stacked PRs로 시작한다.
  - PLAN 템플릿(`### 커밋 N — <메시지 초안>`, "GitHub PR" 줄, `base_commit`), plan-author·executor·runner·precheck·예시·evals·FRD 문구. executor 인자는 `commit=`이고 `pr=`는 별칭으로 받는다.
  - 마무리 메뉴 — "PR 생성"은 해당 PR의 Task가 모두 끝났을 때만 표시하고 "나중에"면 표시하지 않는다. "나중에"면 코드 리뷰·요구사항 검증의 비교 기준을 `base_commit`으로 넘긴다(장기 브랜치에서 이전 FRD 변경까지 리뷰하던 문제).
  - 리뷰 후 보정 — ① `code-review`(diff-branch)·`verify-requirements`가 커밋 전 변경과 새 파일도 본다. `<base>...HEAD`는 커밋된 변경만 보여, 커밋보다 리뷰가 먼저인 마무리 메뉴에서 구현이 빠질 수 있던 기존 문제다. ② 연결 이슈는 마지막 PR에만 `Resolves`, 앞 PR·커밋은 `Refs`. ③ PR 경계에서 커밋과 PR 생성이 끝나야 다음 PR로 넘어간다. ④ 자동 커밋을 골랐어도 브랜치 적용 후 기본 브랜치면 "매번 확인"으로 바꾼다(사용자가 `main`을 직접 지목하면 예외). ⑤ PR은 번호가 아니라 PLAN §1 체크박스로 추적한다 — PR 생성 직전에 체크해 그 PR에 커밋하므로 변경이 뒤에 남지 않고, 기본 브랜치의 PLAN에 `[x]`가 있으면 병합된 것이다(사용자 결정). ⑥ 이 기능의 FRD·PLAN은 "기존 변경" 예외로 첫 커밋에 넣고, 완료 상태는 PR 직전 `docs:` 커밋으로 남긴다.
  - 인계 노트 윈도잉 — 커밋 단위가 이전 PR 그룹보다 작아 `경로::심볼` 줄은 PLAN 전체에서 유지한다(중복 정의 방지).
  - orchestration `pipeline.md` — 커밋 단위 기준 참조, 이슈당 draft PR 1개로 고정.
- 검증: 두 플러그인 `claude plugin validate --strict`, frontmatter YAML 파싱, `argument-hint` ↔ usage 일치, evals JSON 파싱, 신규 참조 존재, 옛 표현 잔존 grep. **실제 PLAN을 실행하는 라이브 검증은 하지 않았다.**
- 의도적 미반영: ① Stacked PRs의 rebase·base 변경 자동화 — force-push가 필요해 사용자에게 안내만 한다. ② Task 8개 초과 크기 신호 — 근거가 사례 하나뿐이고 "한 줄로 설명됨" 기준으로 충분하다. ③ `agent-principles` 규칙 16 — PLAN 묶음을 가리키지 않고 모든 프로젝트의 base rule 갱신이 필요하다. ④ `git-pull-request`·`git-commit-msg` — 현재 동작이 새 정의와 맞는다. ⑤ `marketplace.json`·`mcp-setup-guide.md` — 카탈로그 설명·MCP 불변.

## **TS preset의 type/interface 규칙을 type 통일로 정리하고 lint로 강제 + RN TypeScript 절 보강** (2026-12-21, `devoks-core` `3.2.0 → 3.3.0`)
- 배경: react-web·nextjs는 "type 우선, `interface`는 선언 병합·`extends`가 필요할 때"였는데, `extends` 예외는 `&`로 대체 가능해 혼용을 사실상 허용했다. 또 typescript-eslint `stylistic`이 `consistent-type-definitions`를 기본값 `interface`로 켜서 preset과 정반대로 강제될 수 있었다. react-native preset에는 TS 절 자체가 없었다.
- 결정: 앱 preset(react-web·nextjs·react-native)은 `type`으로 통일한다(A안). `interface`는 선언 병합, 그리고 측정된 교차 타입 성능 문제에만 쓴다. 용도별 구분(B안, 객체는 `interface`)은 판단 비용, 유니온 전환 시 재선언, lint로 일관되게 강제하기 어렵다는 이유로 기각했다. 배포 라이브러리·SDK의 공개 확장 지점(`interface`)과 Node 백엔드는 해당 preset이 없어 범위에서 뺐다.
- 반영: 세 preset의 TypeScript 절·Pitfalls(파일 단위 상세는 core CHANGELOG 3.3.0).
- RN 보강: RN 전용 TS 컨벤션은 공식 스타일 가이드급 문서가 없어서, 공식 문서(RN·Expo·Expo Router·TS `moduleSuffixes`)에서 확인된 플랫폼 고유 공백만 넣었다 — `strict`(Expo base에 없음), 웹 preset 공통 TS 규칙(좁히기는 `*OrThrow`), 플랫폼 분리 파일의 플랫폼별 `tsc`, Typed Routes 슬롯(beta라 강제 안 함).
- 검증: scratchpad 실측(Biome 2.6.11, typescript-eslint `stylistic` + 옵션 `type`) — 두 도구 모두 일반 `interface`와 `declare global` 안 `interface`를 보고, ESLint fixer는 `declare global` 안은 고치지 않고, Biome unsafe fix는 고쳐서 `TS2300 Duplicate identifier`가 났다. 선언 바로 윗줄의 `biome-ignore`·`eslint-disable-next-line`으로 억제된다. `expo@55.0.32` `tsconfig.base.json`에 `strict`·`moduleSuffixes` 없음 확인. 플랫폼 파일 실측(TypeScript 5) — 기본 `tsc`는 `.android` 시그니처 불일치를 통과시키고, ios suffix `tsconfig.json` + android 오버라이드 설정으로 두 케이스 모두 검출. `devoks-sdlc:code-review` — Critical·High·Medium 0, Low 4건 반영: TS 성능 가이드 인용을 원문("Type relationships between interfaces are also cached, as opposed to intersection types as a whole")에 맞춰 완화, next-intl `AppConfig`에 4+ 조건(Context7 확인), lint·Typed Routes·플랫폼 문구 분할, 두 CHANGELOG 머리말의 옛 스킬명(`setup-preset-manage`) 정정(과거 이력 항목은 소급 수정하지 않음). `claude plugin validate --strict`(devoks-core).
- 의도적 미반영: RN `style` prop의 `StyleProp<...>` 관례는 커뮤니티 관례이고 NativeWind `className` 중심 스택이라 넣지 않았다. README·`docs/README.ko.md`·`marketplace.json`은 플러그인 설명·카탈로그가 바뀌지 않아 비대상이다. android·ios·python-fastapi preset은 TS가 아니라 비대상이다.

## **Figma 그리기 어댑터 추가와 라이브 검증** (2026-12-14, `devoks-sdlc` `4.3.0 → 4.4.0`)
- 배경: Figma가 읽기 어댑터(`design-source/figma.md`)만 있고 그리기 어댑터가 없어 Pencil·Penpot과 비대칭이었다. 사용자가 Figma 계정을 승인해 실제 도구로 검증한 뒤 어댑터를 썼다.
- 반영: `product-design-author`에 `tool=figma`와 `references/tool-figma.md`(§1~§7, Pencil·Penpot 어댑터와 같은 구성) 추가. `design-source/index.md` 지원 범위 표의 Figma 그리기 칸을 ✅로, 템플릿 `tool` 주석·`design-guide`·`mcp-setup-guide`(그릴 때 쓰는 공식 스킬·로그인·에디터 불필요)·FRD 작도 참조를 갱신.
- 검증(라이브): 새 Design 파일을 `create_new_file`로 만들고(`create_session` 사용) `use_figma`로 lo-fi 보드 2개(`W-1 일정`·`W-1 일정 / 로딩`)를 오토레이아웃·회색조로 작도 → `use_figma`로 최상위 프레임 이름·텍스트를 읽어 대조 → `get_metadata` 계층 확인 → `get_screenshot`으로 시각 확인. 한글은 Inter 폴백으로 정상 렌더링. `claude plugin validate --strict`.
- 발견(어댑터에 반영): ① Figma는 에디터에 파일을 열어 둘 필요가 없다(`fileKey`만으로 읽기·쓰기) — Pencil·Penpot과 달리 HITL 한정 제약이 약하다. ② `createAutoLayout` 컨테이너는 기본 흰색 채움이 남아 회색 카드 안에 흰 사각형이 비친다 → `fills = []`. ③ lo-fi는 `search_design_system` 없이도 그려진다. ④ `figma.root.name`은 `Document`라 파일 판별은 `fileKey`로. ⑤ 좌석이 `View`인 starter 플랜에서도 드래프트 파일 생성·쓰기가 됐다.
- 의도적 미반영(미검증): `phase=visual`(방향 시안·하이파이·SVG 에셋), 기존 라이브러리 컴포넌트로 그리는 경로, 기존 파일 읽기 매핑(§7), 비-HITL `design_file` URL 작도 — ROADMAP에 잔여 검증으로 남겼다. 검증용 파일(`devoks-harness-adapter-verify`)은 삭제 도구가 없어 사용자 드래프트에 남아 있다.

## **디자인 도구 Penpot 추가와 도구 종속 제거(어댑터 분리)** (2026-12-14, `devoks-sdlc` `4.2.2 → 4.3.0`)
- 배경: 디자인 관련 스킬·레퍼런스가 Figma·Pencil만 다뤘다. Penpot(오픈소스·무료)을 프로젝트가 선택할 수 있는 세 번째 도구로 추가한다. 어느 스킬·프로젝트도 특정 도구에 종속되지 않고, 프로젝트가 TRD §2.1·`tool` 인자로 고른다. 1차로 Penpot을 18개 파일에 병기했더니 도구가 워크플로우 문장 곳곳에 나열돼 있다는 종속이 드러나, 같은 변경 안에서 구조를 바로잡았다.
- 설계 기준: 도구 이름은 **동작이 실제로 달라지는 곳**(도구별 절차·정적 식별자)에만 쓴다. 워크플로우 문장은 "디자인 소스"로 중립화하고 도구별 절차는 어댑터 한 곳에 격리한다.
- 반영:
  - `product-design-author`: `tool=<pencil|penpot|none>`(기본 `pencil` 유지), 어댑터 `references/tool-penpot.md` 신설(Pencil 어댑터와 같은 §1~§7 구성). Penpot MCP 도구 `execute_code`·`high_level_overview`·`penpot_api_info`·`export_shape`·`import_image`(로컬 파일 접근 시만)를 쓰고, API는 옮겨 적지 않고 도구 공식 가이드를 선행 로드한다. `design_file`은 Penpot 파일 URL.
  - **구현 쪽 어댑터 분리** — `code-implementer` 본문에 인라인이던 Figma·Pencil 절과 신규 Penpot을 `feature-workflow-runner/references/design-source/`(`index.md` 선택 표·`figma.md`·`pencil.md`·`penpot.md`)로 옮겼다. 어댑터는 읽기 절차·`blocked` 조건·위임 전 확인·구현 후 대조의 같은 구성이다. 에이전트 본문은 `design` 값의 형태로 어댑터를 고르는 규칙만 남겼고, `tools:`에는 `mcp__penpot__*`를 추가했다(정적 식별자라 감수). 도구 추가는 어댑터·`tools:`·그리기 어댑터 세 곳만 고친다(`index.md`에 명시).
  - **나열 중립화** — `task-delegation`·체크리스트 4번·`feature-frd-author`·`new-feature-by-github-issue`·`product-design-author` 표의 "Figma·Pencil·Penpot" 나열을 "디자인 소스"와 어댑터 참조로 바꿨다. 체크리스트 4번의 도구별 대조 방식은 각 어댑터 「구현 후 대조」로 이동.
  - 그리는 쪽(`product-design-author`)은 기존 `tool-<도구>.md` 구조를 유지하고 TRD §2.1 예시·템플릿 `tool` 주석에 Penpot을 더했다.
  - `docs/mcp-setup-guide.md`: Figma 단독 행과 Pencil·Penpot 행으로 갈려 있던 디자인 도구 의존성을 "프로젝트가 고른 디자인 도구의 MCP만" 한 행으로 통합(Figma·Pencil·Penpot 대칭, Pencil·Penpot은 `setup-mcp` 비대상).
  - 지원 범위 명시 — `design-source/index.md`에 도구별 읽기/그리기 어댑터 표를 추가하고 템플릿 `tool` 주석을 정정했다. Figma의 빈칸은 도구 한계가 아니라 그리기 어댑터(`tool-figma.md`) 미작성이다(ROADMAP 보류 유지).
- 검증: `claude plugin validate --strict`(devoks-sdlc), frontmatter YAML 파싱, 어댑터·끊긴 참조 grep, 도구 나열 잔존 grep(허용 위치: 어댑터·`tools:`·템플릿 예시·문서 카탈로그).
- 의도적 미반영: ① Penpot 라이브 작도·읽기는 미검증(Penpot 인스턴스·MCP 플러그인 연결 필요) — 어댑터는 공식 문서 기준으로 작성했고 MCP 서버 등록 이름 `penpot`은 가정이다. ② `browser-visual-diff` Penpot 소스 자동 diff는 Pencil과 같이 ROADMAP 추적(육안 대조로 대체). ③ README·`docs/README.ko.md`·`marketplace.json`은 플러그인 설명·카탈로그가 바뀌지 않아 비대상.

## **base rule에서 devoks-sdlc 문서 경로 제거** (2026-12-14, `devoks-core` `3.1.1 → 3.2.0`)
- 배경: `agent-principles.md` 규칙 20이 ADR 경로(`docs/decisions/ADR-NNN-<slug>.md`)를 직접 적었고, devoks-sdlc `adr-guide.md`를 가리켰다. `memory-policy.md` 표도 `docs/...` 경로를 단정했다. base rule은 대상 프로젝트로 복사되는데, 위치·형식 SSOT는 devoks-sdlc(`adr-guide.md`·`output-location.md`)에 있다. 의존 방향은 sdlc → core라 core가 sdlc 값을 다시 적거나 가리킬 이유가 없다(사용자 판단: sdlc 쪽에 이미 기본 경로가 있으니 base에는 기재 불필요).
- 반영: 규칙 20은 "기존 ADR 위치·형식을 따르고, 없으면 제안 시 위치 확인"으로, `memory-policy.md` 저장소 문서 위치는 종류만 적는 형태로, 규칙 10의 `pnpm dev` 예시는 "프로젝트의 dev server 명령"으로 바꿨다. 상세는 `plugins/devoks-core/CHANGELOG.md` 3.2.0.
- 검증: `claude plugin validate --strict`(devoks-core), base rules에서 `docs/`·`pnpm`·`adr-guide`·`devoks-sdlc` grep 0건. 규칙 20을 인용하는 곳(`setup-project-harness.md` 189·199행, `refs/code-navigation.md` 61행)은 번호·게이트만 참조해서 영향이 없다.
- 의도적 미반영: `setup-project-harness.md`(48·76·181·208행)와 `maintain-project-harness`(107행)의 `docs/product/`·`docs/decisions/`는 sdlc 산출물을 찾는 탐지 신호다. 대체 경로가 있고 복사 산출물이 아니라 그대로 뒀다. README·`docs/README.ko.md`·`marketplace.json`은 설명·카탈로그가 바뀌지 않았다.

## **결정 공백 장치 슬리밍·SSOT 정리와 후속 보정** (2026-12-08, `devoks-sdlc` `4.2.1 → 4.2.2`, `devoks-sdlc-orchestration` `0.3.3 → 0.3.4`)
- 배경: 4.2.1에서 ROADMAP으로 넘긴 「결정 공백 장치 후속」(문서 비대화·개념 분산, 리포트 종료코드 누락)과 4.2.1 점검에서 새로 보인 두 틈(범위 한정 실행, 병렬 실행의 "마지막 Task")을 처리했다.
- 반영:
  - SSOT 두 곳으로 정리 — 대상 정의는 `code-implementer` 「결정 공백」, 처리 절차는 `task-delegation.md` 「결정 공백 게이트」. 게이트는 **게이트 대상 1~4**(`없음(임의)` / `기존 패턴` 근거 불일치 / 신고 안 된 diff 결정 신호 / AC 완결 대조)와 **처리**(HITL / 비-HITL / 기록 위치 / `문구 초안` / 근거 있는 결정)로 재구성했다. executor·runner·pipeline은 규칙을 다시 쓰지 않고 게이트 이름만 참조한다.
  - `code-implementer` 「결정 공백」: 분기 7개 이상이 몰려 있던 한 문단을 예시 목록과 판정 bullet으로 나눴다. 메인 루프용 설명(재위임 이유 등)은 뺐다. 화면 상태·확인·피드백·질문 금지 bullet도 압축했다.
  - 종료코드: 출력을 파일로 받아 `echo "exit=$?"`로 캡처한다(`| tail`의 종료코드는 tail의 것). 캡처하지 못했으면 "종료코드 미확인"으로 적고 추정하지 않는다.
  - 범위 한정 실행(`pr`/`task` 인자): 남은 Task가 범위 밖이라 대조하지 못한 AC는 마무리 보고에 `미대조 AC: <AC-ID> — 남은 Task <TASK-ID>`로 남긴다(executor·runner 마무리 보고 목록에 추가).
  - 병렬 실행(orchestration): AC 완결 대조를 worktree 병합(barrier) 직후에 한다(pipeline Stage 3).
- 크기(0aa5ed3 직전 → 4.2.1 → 4.2.2): `code-implementer.md` 16.6 → 20.5 → 19.5KB, `task-delegation.md` 18.3 → 27.9 → 25.7KB. 증가분 중 일부만 줄었다. 남은 증가분은 4.2.0~4.2.2에서 실측으로 효과를 확인한 규칙(게이트·AC 완결 대조·확인·피드백)이라 유지했다.
- 검증: 두 플러그인 `claude plugin validate --strict`, frontmatter YAML 파싱, 끊긴 참조 grep 0건. 슬리밍 회귀 라이브 테스트(`claude --plugin-dir`, 4.2.1과 같은 픽스처):
  - 메인 루프 판정 — 단일 Task PLAN: 게이트 열림 ✅ / AC를 두 Task로 나눈 PLAN: 닫힘(AC-001-1은 TASK-002로 미룸) ✅ / 같은 PLAN을 `task=TASK-001`로 범위 한정: 닫힘 + `미대조 AC: AC-001-1 — 남은 Task TASK-002` ✅.
  - 구현자 음성 대조(FRD 완비): `없음(임의)`·`decision-needed` 0건, AC 5개 구현 ✅(2회).
  - 구현자 `non-hitl`: 확인 UI를 `없음(임의)`가 아니라 "범위 밖"으로 분류했지만, `AC 부분 구현`(AC-001-1)을 신고했다 — 메인 루프 AC 완결 대조가 잡는 경로다. 자기신고 분류는 실행마다 흔들린다(4.2.0 초회는 `없음(임의)`).
  - 종료코드: 추정 금지 반영 전에는 캡처하지 못하고도 "종료코드: 0"이라고 적었다. 반영 후에는 "종료코드 미확인"으로 적었다 ✅. 파일 캡처 자체는 하니스 권한 제약으로 미확인 — ROADMAP.
- 의도적 미반영: README·`docs/README.ko.md`·`marketplace.json`·`docs/mcp-setup-guide.md` — 이름·설명·카탈로그·MCP 불변.

## **결정 공백 장치 시뮬레이션 지적 보정** (2026-12-08, `devoks-sdlc` `4.2.0 → 4.2.1`, `devoks-sdlc-orchestration` `0.3.2 → 0.3.3`)
- 배경: 4.2.0(아래 항목)을 가상 기능(게시글 삭제 — 확인 방식 미정)으로 스킬별 12개 시나리오를 문서 워크스루로 시뮬레이션했다. 정적 검증은 통과했고 시나리오 12개 모두 흐름이 이어졌지만, 분기 충돌 1건·보고 누락 1건·기록 위치 공백 1건·drift 2건(A~D)이 나왔다. 이어진 헤드리스 라이브 테스트에서 E가 나왔다.
- 반영:
  - A `task-delegation.md`: 비-HITL 공통 예외 ③이 "권장안을 context에 넣고 위임"이라 `size: S`(직접 구현)와 충돌했다. ③은 직접 구현의 이유가 되지 않고, 공백을 닫은(§10 `미확인 결정`) 뒤 원래 `size` 라우팅을 따른다 — 위임 Task만 `context`에 확정 결정을 넣는다. 게이트 비-HITL 항목도 같은 표현으로 맞췄다.
  - B `feature-frd-author` 절차 5: 확인 모달 프레임 작도는 「프레임 선행」(W-n 프레임 없음) 안에만 있어, W-n 프레임이 이미 있는 기능에서 W-0 확인 모달 프레임이 없으면 그려지지도 보고되지도 않았다. 이 경우 완료 보고에 "WIREFRAMES 갱신 검토 — 확인 모달 프레임 없음"을 남긴다.
  - C `devoks-sdlc-orchestration` `pipeline.md` Stage 2: 4.2.0이 §10 `미확인 결정` 기록을 FRD에 기대는데 오케스트레이터가 FRD.md를 어디에 쓰는지 정해져 있지 않았다(기존 공백). `RUN.md`와 같은 워크스페이스에 `FRD.md`·`PLAN.md`를 `devoks-sdlc` 템플릿 형식(`status: review`)으로 쓰고, 위임 입력·요구사항 게이트 입력·§10 기록 위치를 이 파일로 통일했다.
  - E 빠뜨려서 피한 결정(라이브 테스트에서 발견 — 아래 검증): 게이트와 diff 안전판은 추가된 것만 봐서, 결정이 필요한 AC 부분을 구현에서 빼면 걸리지 않았다. `task-delegation.md`에 「AC 완결 대조」를 신설했다 — 메인 루프가 **어떤 AC를 `traces:`하는 마지막 미완 Task의 done 판정 때**(`test: e2e` 제외) AC의 조건절·결과를 누적 변경과 대조하고, 대응이 없으면 `없음(임의)`로 게이트에 올린다. 같은 AC를 맡을 Task가 남아 있으면 대조하지 않는다(정상 분할 — `traceability.md`). 리포트 `미확인·리스크`에 `AC 부분 구현` 줄을 두되, 이 줄만으로는 게이트를 열지 않는다(`code-implementer`에 한 줄 안내).
    - 철회한 초안: 처음에는 에이전트 쪽(「결정 공백」에 "빼는 것도 고르는 것" 문단, 동작 6단계 AC 대조), Task마다 AC 대조, 인계 노트 표현 휴리스틱("후속 Task에서 결정" 등)으로 넣었다. 별도 부작용 리뷰가 세 가지를 지적했다 — (1) 한 AC를 여러 Task가 나눠 traces하는 정상 PLAN(`traceability.md` "한 ID가 여러 Task에 걸쳐도 된다", E2E Task 재인용)에서 매 Task마다 오탐한다, (2) 서브에이전트 고정 프롬프트가 늘어나는데 HITL 효과는 0/3이었다, (3) 인계 메모 휴리스틱은 정상 메모와 구분할 수 없다. 그래서 에이전트 쪽 문단·단계와 휴리스틱을 철회하고, 대조 시점을 결정적인 "마지막 Task"로 옮겼다.
  - D drift: executor·runner 4단계 위임 입력 나열에 `run`(비-HITL이면 `non-hitl`)·`design` 추가. `product-design-author` 완료 기준에 동작 결과·확인·피드백 상태, 확인 모달 프레임·공용 오버레이 후보(가이드 §6과 일치)를 추가.
- 검증: 두 플러그인 `claude plugin validate --strict`, 변경 SKILL.md frontmatter YAML 파싱, 헤드리스 라이브 테스트(`claude --plugin-dir` + 최소 픽스처 — FRD AC "삭제를 확인하면", 확인 방식 미정, `size: M`) 3건:
  - `context` 확정 결정(모달·soft delete·목록 이동): 통과 — 세 결정 모두 근거 `context 확정 결정`으로 구현·신고.
  - `run: non-hitl`: 부분 통과 — 확인 UI·연쇄 처리·권한 검증을 `없음(임의)`+선택지·권장안으로 신고했지만, 권장안(모달)을 구현하지 않고 범위 밖으로 미뤘다.
  - HITL(`run` 생략): **미통과** — `decision-needed`로 막지 않고 확인 단계를 구현에서 빼서 결정을 피했다. 인계 노트에만 "확인 UI 미정"을 적었고 `결정`·`미확인·리스크`는 비었다. 게이트(`없음(임의)`)와 diff 안전판(새 확인 처리)이 모두 "추가된 것"을 보므로 **빠뜨려서 피한 결정**은 걸리지 않는다. soft delete는 근거 `기존 패턴 <경로>`로 정확히 신고했다.
  - E 초안 재실행(철회 전): `non-hitl`은 `AC 부분 구현`을 신고하게 됐다. HITL은 2회 모두 확인 단계를 "범위 밖"으로 빼고 `AC 부분 구현: 없음`으로 냈다(AC 대조 절을 출력하고도 "삭제를 확인하면"을 대응된 것으로 적음) — sonnet 자기신고로는 막지 못한다.
  - E 최종형 검증(메인 루프 판정은 헤드리스로, 게이트 규칙만 주고 같은 HITL 리포트를 판정):
    - 단일 Task PLAN(양성 대조): 게이트 열림 — AC-001-1 조건절 "삭제를 확인하면" 누락을 잡았고, 권한 검증도 함께 올렸다.
    - AC-001-1을 TASK-001·TASK-002가 나눠 traces하는 PLAN(오탐 점검): 게이트 닫힘 — AC-001-1은 TASK-002 판정으로 미뤘고, AC-001-2만 대조해 통과시켰다.
    - 음성 대조(구현자, FRD에 확인 모달·soft delete·이동·취소·권한·없는 id를 모두 명시, HITL): done, `없음(임의)` 0건, `decision-needed` 없음, AC 5개 모두 구현 — 과다 트리거 없음.
    - 한계: 케이스마다 1회 실행. 실제 executor 전체 흐름이 아니라 판정만 한 단독 테스트. 픽스처에 DOM 계층이 없다. 첫 시도에서 zsh `noclobber`로 픽스처가 덮어써지지 않아 split·음성 결과가 무효였고, `>|`로 다시 써서 재실행했다.
  - 부수 관찰(기존 문제): 구현자 리포트 6건 중 5건이 종료코드나 tail 원문을 빠뜨렸다(메인 루프 재실행 트리거 대상 — ROADMAP 등록). 존재하지 않는 id 처리(throw/false)라는 예외 동작 결정을 `결정`에 올리지 않았다.
- 의도적 미반영: README·`docs/README.ko.md`·`marketplace.json` — 스킬 이름·설명·카탈로그 불변. `docs/mcp-setup-guide.md` — MCP·권한 영향 없음.

## **구현 중 결정 공백을 사용자 논의로 올리는 장치 + 와이어프레임 확인·피드백 상태** (2026-12-08, `devoks-sdlc` `4.1.0 → 4.2.0`, `devoks-sdlc-orchestration` `0.3.1 → 0.3.2`)
- 배경: 대상 프로젝트의 `feature-plan-executor` 실행에서 FRD AC는 "삭제를 확인하면"·"이탈 시 확인"까지만 정했고, 확인 방식은 FRD·Pencil 프레임 어디에도 없었다. 메인 루프가 위임 `context`에 "인라인 확인 또는 판단"이라는 열린 선택지를 넣었고, `code-implementer`가 인라인 패널을 골라 done 리포트에 적었으며, 메인 루프는 검증 근거만 보고 `[x]`·커밋까지 갔다. 사용자는 모달을 기대해 재작업했다. 같은 실행에서 오류 문구·계측 속성명·API 오류 표현·TanStack Query 도입 범위도 사용자 확인 없이 확정됐다. 그 프로젝트 세션이 개선 제안(구현 단계 결정 공백 에스컬레이션)과 와이어프레임 단계 보충 제안을 보냈다(제안 문서는 저장소에 보관하지 않음).
- 결정(사용자): 제안 A·B·C·D(+ 와이어프레임 보충 1~5) 반영, E(agent-principles 원칙 추가)는 보류.
- 반영:
  - B `task-delegation.md`: 공통 예외 ③에 "AC가 동작만 정하고 사용자 가시 상호작용이 FRD·W-n 문서에 없음" 추가, `context`에는 확정 결정만 — 열린 선택지 금지 조항.
  - C `code-implementer`: 「결정 공백」 절 신설 — 근거(FRD·프레임·context 확정 결정·규칙·기존 패턴) 없는 사용자 가시 상호작용·계약·의존성/구조 결정은 `blocked`(`kind: decision-needed`, 선택지 2~3·권장안). 「화면 Task 완성도」에 확인·피드백 항목을 추가하고, 따를 기존 패턴이 없으면 blocked.
  - A `task-delegation.md`: 리포트 스키마에 `결정(필수)`(근거 분류, `없음(임의)` 은폐 금지)과 blocked `kind: decision-needed` 필드, 「결정 공백 게이트」 절 — `없음(임의)`면 `[x]` 전에 HITL AskUserQuestion(승인 → FRD DSN/§10 기록, 다른 선택 → 재위임), 비-HITL은 §10 `미확인 결정` + 마무리 보고. executor·runner 리포트 처리 단계·마무리 보고에 연결.
  - D `product-design-author`: 가이드 §4 상태에 **확인·피드백**(파괴적 동작 확인 방식 / 입력 중 이탈 / 성공·실패 피드백 위치)을 항상 검토 항목으로 추가, 동작마다 확인 여부·결과를 적는 규칙, 모달 확인 상태는 핵심 흐름 밖 화면도 프레임으로 그림, §3에 부모 동작에 딸린 확인 오버레이는 W-n이 아닌 상태로, §5 공용 오버레이(ConfirmDialog·Toast) 점검. 자체 점검표·`tool-pencil.md`·`WIREFRAMES.template.md`(W-0 공통 규칙 칸 포함)·SKILL.md 동기화.
  - D `feature-frd-author` 절차 5: W-n 상태를 옮길 때 확인·피드백 포함. 화면 기능은 와이어프레임 유무와 무관하게 3항목을 대조해 방식이 비면 슬롯 질문에 권장안과 함께 올리고, AC 문장에 방식을 넣는다. 완료 기준 1줄 추가.
  - `devoks-sdlc-orchestration` `pipeline.md`: 비-HITL 경로에서 `decision-needed`는 재시도 없이 권장안으로 재위임하고, `없음(임의)`와 함께 draft PR 「사람 확인 필요」에 올림.
- 검증: 두 플러그인 `claude plugin validate --strict` 통과. 수정 위치 grep으로 용어(`결정 공백`·`decision-needed`·`없음(임의)`) 연결 확인. `code-reviewer` 리뷰(High 1·Medium 4·Low 5) 중 Medium 이상 반영(사용자 선택):
  - H1 과다 트리거: blocked 기준을 "되돌리기 비싼 결정"(상호작용·계약·의존성/구조)으로 좁혔다. 문구는 blocked 대상에서 빼고, 의미가 갈리는 문구(확인·경고·복구 안내·법적 고지)만 `결정`에 올린다.
  - M1·M2: 비-HITL 처리를 `task-delegation.md` 게이트 비-HITL 항목 하나로 모았다(위임 전 ③ 공백 포함, §10 `미확인 결정`). `decision-needed` 재위임은 1회이고 기계적 재시도 횟수에 합산하지 않는다. orchestration은 그 규칙을 참조하고, 「사람 확인 필요」는 §10 `미확인 결정`에서 가져온다.
  - M3: `기존 패턴` 근거는 경로 필수, 메인 루프가 열어 같은 동작인지 확인한다. 화면 Task가 `결정` "없음"인데 diff에 새 확인·피드백·이동이 있으면 `없음(임의)`로 취급한다.
  - M4: 근거 있는 `결정`도 인계 노트와 함께 다음 위임 `context`에 넣고, 윈도잉 상한은 합산해 적용한다.
- 재점검 보정(2026-12-08, 같은 4.2.0 안):
  - 결정 공백 쪽:
    - G1: 메인 루프 직접 구현(S·공통 예외)과 `new-feature-by-github-issue`에도 「결정 공백」을 적용한다(HITL은 즉시 질문, 비-HITL은 §10 `미확인 결정`).
    - G2: 확정 결정의 FRD 기록 위치를 종류별로 정했다 — 상호작용·문구는 AC 보강(+§4.1), 계약은 CTR, 구조·의존성은 DSN, 정책은 §10. DSN은 프로젝트 패턴 매핑용이라 화면 동작을 담지 않는다.
    - G3: 공통 예외 ③은 메인 루프가 FRD·W-n 문서로만 판정하고, 프레임 확인은 에이전트 `decision-needed`가 맡는다.
    - G4: 용어를 "사용자 가시 상호작용"으로 통일했다.
  - 디자인 가이드 쪽:
    - D1: 확인 모달 프레임은 `W-0 <셸> / 확인 모달` 1개 + 배치가 다른 화면만 따로 그린다(화면마다 중복 작도 방지).
    - D2: W-n 확인·피드백 칸은 `W-0 규칙` / 예외 / `해당 없음` 중 하나를 적는다(빈칸 금지).
    - D3: §3 W-0 내용 목록에 공통 규칙을 넣었다.
    - D4: §8 갱신 모드에 기존 문서 보강 안내를 넣었다.
  - 보정분 리뷰(High 1·Medium 3·Low 3) 전체 반영: 확인 모달 프레임 이름을 인벤토리 기본값 기준 `W-0 공통 레이아웃 / 확인 모달`로, `task-delegation.md`의 `code-implementer` 경로 기준 표기를 "스킬 디렉토리 기준 `../../agents/`"에서 references 다수 관례인 파일 기준 `../../../agents/`로 통일(기존 경로도 명시된 기준으로는 유효했다), `frd-author` 프레임 선행 작도 범위에 W-0 확인 모달, `ac-review.md`에 사후 AC 보강 포인터, AC 보강 시 §9 행 동기화, `new-feature-by-github-issue` HITL 결정 기록처. 위 B·C 서술은 최종 용어로 고쳤다.
  - 통합 최종 리뷰(Medium 3·Low 6) 전체 반영:
    - 따를 기존 화면이 없을 때 로딩·빈·오류 표시는 일반 방식으로 구현하고 인계 노트에 남긴다(blocked 아님 — 사용자 결정 (a)).
    - `결정(필수)`에서 문구는 처음부터 `없음(임의)`로 올린다.
    - 공통 예외 ③ 표에 비-HITL 경로를 적고, `decision-needed` 재위임 뒤 재차 blocked면 중단 보고(orchestration은 `spec-gap` 에스컬레이션).
    - github-issue 마무리에 결정 목록을 넣었다.
    - 와이어프레임 `해당 없음`이면 FRD §10 이중 기록을 면제했다.
    - 프레임 커버리지에 W-0 상태 프레임을 넣었다.
    - 이번 사례 인용을 design-guide §4 동작 규칙·task-delegation 열린 선택지 조항 두 곳으로 줄였다.
    - orchestration 0.3.2의 `pipeline.md`는 sdlc 4.2.0의 「결정 공백 게이트」를 전제한다(`dependencies`에 버전 하한 표기 관례가 없어 여기 기록).
  - staged 리뷰(Medium 2·Low 3) 중 Low #5 제외 반영(사용자 선택):
    - #1: sdlc 4.2.0 이상 필요를 `pipeline.md` Stage 3과 orchestration `plugin.json` description에 적었다. 버전은 0.3.2 유지(사용자 결정 — minor 승격 권고 기각).
    - #2: `FRD.template.md` §10 표에 `미확인 결정` 행 예시를 넣고, `task-delegation.md` 비-HITL 항목과 `pipeline.md` Stage 5를 같은 행 형식으로 맞췄다.
    - #3: 「결정 공백」 대상 목록 반복을 `task-delegation.md` 두 곳·`new-feature-by-github-issue`·`pipeline.md`에서 `code-implementer` 「결정 공백」 참조로 줄였다.
    - #4: 이번에 추가한 사례 인용 두 곳(design-guide·task-delegation)을 "실제 사례"로 일반화했다.
    - 제외 #5: product-design-author eval fixture 갱신·CHANGELOG 압축.
  - 커버리지 재검토(사용자 결정 — 반영):
    - 「결정 공백」 대상을 나열식(상호작용·계약·구조)에서 **원칙 + 예시**로 바꿨다 — "사용자나 다른 기능·이후 Task가 관찰하거나 따르게 될 동작·데이터·구조". 나열식이면 목록 밖 결정(정책)이 신고 없이 지나간다는 것이 재검토에서 드러났다. 예시에 **정책·비즈니스 규칙**(삭제 방식·연쇄 처리·권한·제한값)과 **예외 동작**(EDGE에 없는 재시도·입력 보존·부분 성공·동시 수정)을 추가했다.
    - 오류 상태는 표시만 일반 방식을 허용하고, 동작(재시도·입력 보존·부분 성공)은 「결정 공백」을 따른다.
    - 게이트 기록 위치에 정책(판정 가능하면 AC 보강, 아니면 §10)·예외 동작(IF 예외 AC 보강, 독립 경계면 EDGE 신규 + Task `traces:` 추가)을 넣었다.
    - diff 훑기 안전판 신호를 화면 Task의 확인·피드백·이동에서 의존성 매니페스트·마이그레이션·스키마·새 API 오류 코드까지 넓혔다.
    - 남는 한계(인정): 공백 감지는 결정하는 에이전트 자신의 판단에 기대고, 비-HITL은 차단이 아니라 가시화(마무리 보고·draft PR 「사람 확인 필요」 안내)다 — 사용자 확인으로 이 수준을 최선으로 수용.
  - 운영 비용 보정(사용자 결정 — 반영):
    - 의미가 갈리는 문구는 `[x]` 전 게이트에서 빼고 근거 `문구 초안`으로 신고해 마무리 보고(비-HITL은 draft PR)에 모은다 — 문구는 되돌리기 싸다는 「결정 공백」 자체 기준과 맞췄다(위 "문구는 처음부터 `없음(임의)`" 서술을 대체).
    - 위임 입력에 `run: hitl|non-hitl`을 추가했다. `non-hitl`이면 `code-implementer`가 blocked 대신 권장안으로 구현하고 `없음(임의)`+선택지로 신고한다 — 비-HITL의 `decision-needed` 재위임 왕복(콜드스타트 1회)을 없앴다. 재위임 1회 규칙은 `run` 미전달 시의 대비로 남긴다. orchestration `pipeline.md`가 `run: non-hitl`을 넘긴다.
    - `design-guide.md` §8: 이 규칙 이전에 확인 다이얼로그를 별도 W-n으로 둔 문서는 그 W-n을 유지한다(FRD 참조 ID 보존).
    - 제안 E는 보류 유지 — sdlc 밖 직접 요청은 작은 수정에 한정된다는 사용자 판단(변경안: [Pre-Work] 4에 구현 중 공백 질문 문장 추가 — 재발 시 재검토).
  - 최종 `code-review`(general, staged 16파일 — Medium 2·Low 3) 중 Medium 반영(사용자 선택):
    - #1: `task-delegation.md` `결정(필수)`를 하위 불릿(적는 대상 / 근거 분류 / 근거 없음 / 의미가 갈리는 문구)으로 나눴다. `run` 값별 blocked·신고 분기는 `code-implementer` 「결정 공백」을 SSOT로 두고 참조만 한다.
    - #2: 공통 예외 ③ 표 셀에는 판정 조건만 남기고, 결론 칸을 HITL(메인 루프 직접)·비-HITL(직접 구현 안 함 — 권장안 확정 후 위임)로 나눴다. 문서만으로 판정·비-HITL 처리는 표 아래 「공통 예외 ③ 판정」 불릿으로 옮겼다. `feature-frd-author` 절차 5의 확인·피드백 대조는 하위 불릿으로 분리했다.
    - 제외: Low #3(`미확인 결정` 형식 3곳 중복)·#4(`문구 초안` 규칙 반복)·#5(비-HITL 이슈 본문 갱신 여부 명시).
- 의도적 미반영: 리뷰 Low 5건(기록 채널 일원화·사례 서술 중복 축소 등 — 사용자 선택으로 제외). E(agent-principles [Pre-Work] 4에 "구현 중 명세 공백 = 범위 확장") — 모든 대상 프로젝트로 퍼지는 base rule이고 sdlc 밖 직접 요청은 작은 수정에 한정되므로, sdlc 흐름 밖에서도 같은 일이 재발하면 그때 검토. `ac-review.md`의 사전 질문 절차는 고치지 않음 — 공백 질문은 frd-author 절차 5→7 슬롯 질문 경로로 충분하다(사후 AC 보강 포인터 1줄만 추가). `code-implementer` 헤드리스 스모크는 생략 — 새 절에 신규 플러그인 경로 참조가 없다. README·README.ko·marketplace 비대상 — 스킬 추가·description 변경 없음.

---

## **FRD §9 검증 방법 값 분리 — `테스트 코드` → `단위·통합` / `E2E`** (2026-12-07, `devoks-sdlc` `4.0.0 → 4.1.0`, `devoks-sdlc-orchestration` `0.3.0 → 0.3.1`, `devoks-browser` `2.1.1 → 2.1.2`)
- 배경: careerstack F-7 FRD §9 표 43행이 `테스트 코드` 35개·`테스트 코드(E2E)` 8개로만 나뉘어 레벨 구분이 직관적이지 않았다. `ac-review.md`·`FRD.template.md` 예시가 `테스트 코드` 한 값뿐이라 모델이 나머지 값을 예시로 본 적이 없었고, `테스트 코드(E2E)`는 E2E 승격 규칙 문구에서 생긴 비공식 표기였다.
- 결정(사용자): 값을 5종 `단위·통합` / `E2E` / `에이전트 확인` / `사람 확인` / `출시 후 계측`으로 바꾼다. 공통 접두어를 빼고 레벨 이름을 값으로 쓴다(`단위`만은 DB를 거치는 통합 테스트와 어긋나 기각).
- 반영:
  - SSOT `ac-review.md`: 5종 정의·제안 기준·E2E 승격 규칙(`에이전트 확인` 대신 `E2E`)·소비처(`단위·통합` → 구현 Task `required`, `E2E` → `test: e2e` Task traces + 구현 Task도 `required`), 예시를 5종 모두 노출(REQ 2개·AC 6개), 「구형식 읽기」(`테스트 코드` → `단위·통합`, `테스트 코드(E2E)` → `E2E`, 구분 없는 구형식은 E2E Task 판정 때만 사용자 흐름을 E2E 후보로 — 기존 FRD는 일부러 고치지 않음).
  - `FRD.template.md` §9 설명·예시 표, `feature-frd-author` 절차 7("5종(값별 제안 기준 포함)").
  - `task-pr-splitting.md`: `test: required` 우선 규칙을 `단위·통합`·`E2E` AC로(E2E AC 추적 구현 Task도 `required` — E2E 도구가 없으면 `e2e` Task가 안 생겨 무테스트가 되는 회귀 방지), E2E Task 대상 = §9 `E2E` AC(재선별 안 함), 구형식 폴백 유지.
  - 소비처(코드 리뷰 발견): `traceability.md` AC ↔ 테스트 연결 grep을 `(단위·통합|E2E|테스트 코드)`로 확장하고 절 이름 변경(옛 정규식은 새 FRD에서 빈 결과로 "미연결 0" 오판) + 호출처 runner·executor·PLAN 템플릿, `feature-plan-author` E2E 자기점검, `verify-acceptance-test` `ac=` 예시·evals, `feature-frd-author` evals(5종), `trd-guide.md` lab 예산 행, orchestration `pipeline.md`(E2E 강등 대상·Stage 4 (b) 게이트 대상), browser `web-vitals.md`.
- 검증: 세 플러그인 `claude plugin validate --strict` 통과, evals JSON 파싱, 연결 점검 grep 스모크(새 값 2종·구형식 2종 추출, `에이전트 확인` 제외 확인), 저장소 `테스트 코드` 잔존 grep — 남은 3건은 AC 값이 아닌 일반어(`verify-acceptance-test` §9 부재 설명, core `code-review.md`·`git-convention.md`). `code-reviewer` 리뷰(High 3·Medium 2·Low 3) 전량 반영.
- 의도적 미반영: careerstack 등 진행 중 FRD는 고치지 않는다(구형식 읽기로 호환). evals 동적 재실행은 하지 않았다(기대 문구 값 치환만).

---

## [폐기] **`new-ui-draft` 스킬 폐기 + "UI 작업 분리 검토" 종결 — 다듬기 단계는 분리하지 않음** (2026-12-04, `devoks-sdlc` `3.37.0 → 4.0.0`)
- 배경: `aware-react-app`에서 `feature-workflow-runner`로 화면 작업을 하던 중 `new-ui-draft`를 써서 UI 작업을 계획하는 것이 관찰됐다. 이 스킬은 하네스 이전에 만들어 검증되지 않았고, runner의 정해진 화면 경로(FRD "프레임 선행" → Phase 3 `code-implementer`가 디자인 소스를 읽어 구현 → 구현 후 체크리스트 4번 디자인 대조)에는 한 번도 등장하지 않는다. 그런데도 선택된 원인은 ① description 트리거("Figma 디자인 구현해줘"·"design to code")가 화면 Task 설명과 겹치고 runner 진행 중 제외 문구가 없었고 ② `product-design-author` 경계표·구현 후 체크리스트·`new-feature-by-github-issue`가 이 스킬로 라우팅했기 때문으로 본다(aware-react-app 세션 기록에서 실제 호출 로그는 찾지 못함 — 추정). runner 안에서 쓰면 PLAN 추적·size 라우팅·done 근거 밖에서 돌고, 계획 승인을 한 번 더 묻고(이중 승인), Pencil을 못 읽고, `clientFrameworks: react`가 고정이며, Figma 스킬 게이트 규칙이 `code-implementer`와 중복 관리된다.
- 결정(사용자): A안 — 폐기하고 고유 가치만 이전. ROADMAP "UI 작업 분리 검토"는 **UI 다듬기(polish)를 별도 단계로 두지 않는다**로 종결 — 현행 "프레임 선행 → 디자인 소스와 함께 구현 → 체크리스트 4번 대조·미세조정"이 이미 선행/후행 UI 패스 역할을 한다.
- 반영:
  - `skills/new-ui-draft/` 삭제(SKILL.md·evals). 스킬 제거라 major.
  - `code-implementer`: 「화면 Task 완성도」 절 신설 — 화면 상태(loading/empty/error/권한 — FRD·W-n 우선, 없으면 기존 패턴 차용 후 인계 노트), i18n 관례·Locale 키, 접근성 셀프체크(`.claude/refs/code-review.md` §6). `new-ui-draft`에만 있던 세 가지다.
  - `new-feature-by-github-issue`: SKILL.md 4단계에 화면 작업이면 `${CLAUDE_PLUGIN_ROOT}/agents/code-implementer.md`의 「화면 Task 완성도」(+ 디자인 소스가 있으면 「디자인 소스가 걸린 태스크」) 절을 읽고 따르며 blocked는 중단·안내로 읽는다는 항목 추가(메인 루프 실행 스킬이라 Figma 게이트가 없던 공백도 메움). `issue-parsing-and-gap-analysis.md`의 "UI 전용 Skill과 조합"은 디자인 소스를 갭 표에 기록하고 4단계를 SSOT로 가리키게 바꿨다 — `${CLAUDE_PLUGIN_ROOT}`는 SKILL.md·agent 본문에서만 치환되고 Read로 여는 reference 파일 안에서는 문자 그대로 남으므로 경로를 SKILL.md로 옮겼다(정합성 점검에서 발견).
  - `task-delegation.md` 직접 구현 조항: 메인 루프가 화면 Task를 직접 구현할 때(`size: S`·공통 예외·`L` 판단 축)도 `code-implementer`의 두 절을 읽고 따르며 공식 Figma 스킬 단독 구현을 금지 — 정합성 점검에서 발견한 공백(직접 구현 경로에 화면 절차가 없어 Figma MCP 서버 지침대로 공식 스킬로 직행할 수 있었다). reference 파일이라 `${CLAUDE_PLUGIN_ROOT}` 대신 스킬 디렉토리 기준 `../../agents/`(runner·executor 모두 `skills/<x>/` 깊이)로 적었다.
  - 라우팅 갱신: `product-design-author` description·경계표, `workflow-map` 단발 작업 표 행 제거, `post-implementation-checklist.md`(UI/UX 개선 안내 → runner, 항목 1·4의 ROADMAP 참조와 "결정 전까지" 문구를 종결 결정으로), `trd-guide.md` DESIGN.md 독자, `test-writer` 호출자 예시.
  - 문서: README·README.ko 카탈로그·단발 작업 목록·agent 표, `mcp-setup-guide.md` Figma 의존 주체, `plugin-management.md` §4·maintenance `workflow-checklist.md`의 위치 인자형 예시(해당 스킬 없음으로 표기)와 이중 질문·AskUserQuestion 적용 예시.
  - ROADMAP: 항목을 지우고 남은 하위 작업을 독립 항목 2개로 분리 — `browser-visual-diff` Pencil 소스 지원(높음), UI 세부 사양 추적 U 카테고리(중). 네이티브 확장 P0의 iOS `figma-swiftui` 라우팅 대상을 `code-implementer`로 변경.
- 검증: `claude plugin validate ./plugins/devoks-sdlc --strict`, 저장소 전체 `new-ui-draft` 잔존 참조 grep 0건(CHANGELOG 이력 제외), 에이전트 상대 경로 grep 0건. 빈 디렉토리 + `--plugin-dir` 헤드리스 스모크 — ⑴ `code-implementer`: 플러그인 경로 3종 절대 경로 치환·Read 성공, 「화면 Task 완성도」 절 로드 확인(`.claude/refs/code-review.md` 등 대상 프로젝트 base 파일은 빈 디렉토리라 미존재 — 기존 `agent-principles.md` 참조와 같은 조건) ⑵ `new-feature-by-github-issue` 4단계: 경로 치환·두 헤딩(41·49행) Read 성공.
- 라우팅 관찰(헤드리스): 단독 요청 "이 피그마로 목록 화면 만들어줘 <노드 URL>"은 devoks 스킬이 아니라 공식 `figma:figma-design-to-code`(Figma MCP 서버 지침 근거)로 간다. runner는 "FRD 초안 없음"으로 고르지 않았다. 사용자 결정: 그대로 둔다 — 보장 범위는 스킬 명시 호출과 FRD·PLAN 워크플로(runner·executor·github-issue) 안의 화면 작업이고, 링크만 준 단독 요청은 공식 Figma 스킬 의도로 본다.
- 의도적 미반영: 두 하위 작업(Pencil diff·U 카테고리)은 이번에 하지 않는다 — 전자는 devoks-browser 기능 확장이고 Pencil 에디터를 띄운 라이브 검증이 필요하며, 후자는 FRD 템플릿·검증 카테고리 설계 논의가 먼저다. alias(옛 이름 호출 유지)는 두지 않는다(2026-12-02 setup 개명과 같은 원칙). 

---

## **화면 기능의 프레임 작도 시점 확정 — 정책 확인 → 작도 → AC 리뷰** (2026-12-03, `devoks-sdlc` `3.36.0 → 3.37.0`)
- 배경(careerstack F-5): W-13이 미작도인 채 FRD를 승인하고 PLAN TASK-001에서 그렸다. 프레임에만 있던 세부(탭 형태·빈 상태 아이콘·모바일 칩 스크롤·시트 계정 행)가 AC에 없어 구현자가 임의로 정했고 DoD 대조에서 4건이 별도 Task가 됐다. 모바일 헤더 계정 위치는 프레임과 기존 EDGE가 충돌했는데 구현 중에야 드러났다. 기존 안내는 "FRD 착수 전 작도"를 전제하면서 차수 밖 W-n을 언제 그릴지는 정하지 않았다.
- 반영: `feature-frd-author` 절차 7에 **프레임 선행(조건부)** — 프레임 없는 W-n의 화면 기능(F-n 시드가 아닌 기능 변경 포함)은 슬롯·정책 확인 → 해당 W-n(과 없으면 W-0)만 lo-fi 작도 → AC 리뷰. 기본 권장은 작도, 기존 화면 복제 수준이면 생략 권장(§10 사유). 프레임 세부는 AC로 옮기고 기존 AC·EDGE·셸과의 충돌은 AC 리뷰에서 결정받는다. 그릴 수 없으면 막지 않고 §10. `WIREFRAMES.md`는 해당 행 `프레임` 열만 고친다. `feature-plan-author`의 작도 Task는 "FRD에서 작도 불가"였던 경우로 좁혔다. `ac-review.md`·`feature-workflow-runner`·`design-guide.md`에 포인터를 달았다.
- 첫 실사용 반영(careerstack F-6 W-14, 같은 날·같은 버전): 흐름은 끝까지 동작했고 프레임 세부가 AC에 들어갔다. ① 작도 결과 3칸(명세에 없던 결정·기존 패턴과 다른 점·그리지 않은 상태) ② 생략 기준을 상태·뷰포트 프레임 단위에도 적용 ③ `.pen` 프레임은 이름으로 지목하고 node ID는 최상위 프레임인지 확인(`task-delegation.md` — `HF M01`에 하위 노드로 보이는 ID가 넘어간 사례). 세 항목은 별도 동적 검증을 하지 않았다.
- 설계 판단: "디자인 먼저"는 정책 변경 시 재작도, "FRD 먼저"는 세부 누락이 생겨 정책 확정과 AC 승인 사이에 둔다. 확인 왕복이 1회 늘지만 해당 조건의 화면 기능에만 적용된다.
- 검증: `claude plugin validate --strict`, evals.json 파싱, eval 케이스 7 신규 — `--plugin-dir` 헤드리스 1회(쓰기 도구 차단)에서 슬롯 질문+작도 권장을 먼저 내고 AC 승인 요청·FRD 작성이 없음을 확인. 열려 있던 `.pen`이 다른 프로젝트 파일이라 그리지 않은 것도 확인.
- 의도적 미반영·한계: ① 실제 Pencil 작도 → AC 리뷰(둘째 턴)와 plan-author 변경은 라이브 검증하지 않았다 ② Figma 작도는 어댑터가 없어 "작도 불가"로 처리 ③ 착수 점검 ③(하이파이)은 그대로 ④ README·marketplace는 작도 시점을 서술하지 않아 비대상.

---

## **FEATURES.md 마일스톤 표 — 상태·FRD를 작업 순서 표로 통합 + 진행 막대** (2026-12-03, `devoks-sdlc` `3.35.0 → 3.36.0`, `devoks-core` `3.1.0 → 3.1.1`)
- 배경: 상태·FRD가 §1·§2 표에, 순서가 §3(파생 보기)에 따로 있어 진행을 보려면 표를 오가야 했다. 실제 사용처(careerstack)를 대조하니 구형식(11-18 개정 전 생성)이라 §3·상태 범례가 없고 상태 칸에 완료 메모가 섞여 있었다 — 템플릿에 메모를 둘 곳이 없던 탓이다(사용자 요청·세 가지 설계 동의).
- 반영: `FEATURES.template.md` — ① §1·§2는 정의 전용(상태·FRD 열 제거) ② §3을 "마일스톤 — 작업 순서·진행 현황"으로 바꿔 **항목당 한 행**(`마일스톤 | ID | 작업 | 릴리스 | 상태 | FRD | 시작 조건 | 비고`) ③ 표 위 **진행 막대**(🟩 done·⬜ 그 외, `n/N 완료 (p%)`, dropped 제외) ④ dropped는 표 맨 아래 `—` 행 ⑤ 메모는 상태 칸이 아니라 비고 열. `progress-tracking.md`에 레이아웃 판별(§3 표에 상태 열이 있으면 마일스톤, 없으면 구형식)과 막대 **전체 재계산**(증감 계산 금지 — 어긋나도 다음 변경 때 복구)·done 시 비고 규칙을 추가했다. `product-prd-author`·`product-trd-author`(SKILL·가이드)는 정의 변경 시 §3 재계산에서 상태·FRD·비고를 ID 기준으로 보존하도록, 완료 체크리스트·`post-implementation-checklist.md`는 새 위치를 보도록 맞췄다.
- 설계 판단: 앞서 "파생 요약은 저장하지 말자"고 했으나, 문서 안에서 한눈에 보는 것이 목적이고 상태 변경 스킬이 같은 편집에서 표 전체를 다시 세므로 어긋남이 스스로 복구돼 막대는 두기로 했다. 상태가 §3 한 곳에만 있어 이중 관리는 오히려 줄었다.
- **구형식 호환 분기 제거(사용자 결정)**: 처음에는 구형식(상태 열이 §1·§2)을 호환 규칙으로 함께 다뤘으나, 분기가 5개 파일에 퍼지고 스킬마다 두 구조를 알아야 해서 걷어냈다(3.36.0이 미배포라 비용 없음). 대신 ① 상태를 쓰는 스킬은 §3 마일스톤 표가 없으면 편집하지 않고 "FEATURES.md가 현재 구조가 아님 — `product-prd-author`에 구조 이전 요청"만 보고하는 가드 한 줄 ② `product-prd-author`에 **구조 이전 모드**(사용자 요청 시에만, 요청이 곧 승인 — ID·상태·FRD 경로·시드 본문은 보존하고 구조만 바꾸며 옛 칸 → 새 칸 대응·확인 목록을 보고, 구형식의 열 배치는 스킬이 규정하지 않고 에이전트가 파일을 읽어 대응) ③ `maintain-project-harness` 업데이트 후 점검에 1줄 안내(devoks-core patch). 스킬·레퍼런스에는 구형식 서술이 남지 않았다(eval 픽스처만 입력으로 보유).
- 헤드리스 실증(`claude --plugin-dir`, careerstack형 구형식 픽스처 `evals/files/legacy-features/`): 1차에서 결함 3건이 드러나 고쳤다 — ① 시드 본문을 FRD 입력 양식으로 재작성(→ "칸 이름·문장까지 한 글자도 고치지 않고 형식 상이만 보고") ② Next인 F-3이 MVP인 F-2와 같은 마일스톤에 놓임(→ "마지막 MVP 마일스톤 + 1부터") ③ B-n 릴리스 칸 출처 규칙 부재(→ 선행 대상 F-n 중 가장 이른 릴리스, 추정이므로 보고). 2차 실행에서 M1 B-1 → M2 F-1 → M3 F-2 → M4 F-3, 시드 보존, 막대 `2/4 (50%)`, 비고 분리, dropped 맨 아래를 확인했다. eval 케이스 7로 편입(`existing-prd` 픽스처는 새 구조로 교체).
- 영향: 새로 만드는 FEATURES.md만 새 구조다. 구조가 다른 기존 파일은 상태 동기화·갱신이 중단되고 이전 안내가 나온다(minor).
- 검증: `claude plugin validate --strict`(sdlc·core), 막대 계산 예시 실행, 구형식 서술 잔존 grep(스킬·레퍼런스 0건), 구조 이전 모드 헤드리스 2회 실행(위). 갱신 모드·상태 동기화 스킬의 동적 eval은 하지 않았다.
- 의도적 미반영: ① careerstack `docs/product/FEATURES.md` 이전은 하지 않았다(플러그인 업데이트 후 사용자가 요청할 때) ② README·marketplace는 FEATURES 열 구조를 서술하지 않아 비대상.

---

## **workspace 디렉토리명을 날짜 앞 형식으로 변경 — `{date}-{feature-name}`** (2026-12-03, `devoks-sdlc` `3.34.2 → 3.35.0`, `devoks-browser` `2.1.0 → 2.1.1`, `devoks-rn` `1.1.4 → 1.1.5`)
- 배경: 기본 워크스페이스가 `docs/workspace/{feature-name}-{date}/`라 목록에서 기능명 순으로 정렬돼 작업 순서를 읽기 어려웠다. 날짜를 앞에 두면 이름순 정렬이 곧 작업 시간순이 된다(사용자 요청).
- 반영: SSOT `feature-workflow-runner/references/output-location.md`의 형식·예시를 `{date}-{feature-name}`(예 `20260605-saved-filter-views`)으로 바꾸고 근거를 적었다. 같은 문자열을 쓰던 sdlc 스킬·에이전트(`feature-workflow-runner`·`feature-frd-author`·`feature-plan-author`·`acceptance-test-runner`), browser 3곳+에이전트, rn 스크린샷 경로를 치환하고 evals·예시 경로(`20261021-experiment-list` 등)도 맞췄다. 재진입 절에 **이전 이름 형식 호환** 문구를 추가했다 — 날짜가 뒤인 기존 디렉토리는 후보로 제시하고 이어 쓸지 이름을 바꿀지 확인하며 자동 변경은 하지 않는다(다른 문서의 경로 참조가 깨질 수 있음).
- 영향: 기본 경로 변경이지만 `out` 인자로 덮어쓸 수 있고 기존 디렉토리는 호환 처리돼 sdlc는 **minor**, 경로 문자열만 바뀐 browser·rn은 patch. devoks-core는 형식 언급이 없어 비대상.
- 검증: `claude plugin validate --strict`(3개 플러그인), evals.json 파싱, 옛 형식 잔존 grep(CHANGELOG·ROADMAP의 `.claude/workspace/` 이력 제외 0건). 동적 eval은 실행하지 않았다.
- 의도적 미반영: ① 이 저장소 자신의 `.claude/workspace/tool-usage-audit-20260918/`와 CHANGELOG 과거 항목의 옛 형식은 이력·별개 경로라 유지 ② 대상 프로젝트의 기존 workspace 디렉토리 일괄 이름 변경은 하지 않는다.

---

## **CLAUDE.md 정본 위치를 `.claude/`로 통일 — `/init` 생성 파일 이동 단계 + 헤드리스 라이브 검증** (2026-12-02, `devoks-core` `3.0.0 → 3.1.0`)
- 배경: 3.0.0 푸시 뒤 로컬 플러그인으로 헤드리스 라이브 검증을 했다(설치본 갱신 전). 새 이름 등록·옛 이름 소멸, 훅의 실제 주입(CLAUDE.md 안내·base 갱신 안내·opt-in), 상시 로드되는 Code Navigation 슬롯, `setup-project-harness` 9단계, `maintain-project-harness` 자연어 트리거, `/init` 호출(사용자 입력·에이전트의 Skill 호출 모두)이 설계대로 동작함을 확인했다. 그 과정에서 **`/init`이 새 파일을 루트 `CLAUDE.md`에 만든다**는 사실(공식 문서에 없던 부분)이 드러났다. 반면 하네스 문서는 `.claude/CLAUDE.md`를 사실상 유일한 위치처럼 적은 곳이 32곳(루트 병기는 7곳)이었다.
- 반영(사용자 결정 — 이동 + 기존 루트 파일은 제안만): 정본을 `.claude/CLAUDE.md`로 하고 9단계에 이동 단계를 넣었다. 심볼릭링크는 기각했다. 실측 근거: ① `.claude/CLAUDE.md`만 있는 프로젝트에서 `/init`은 기존 파일로 인식해 새 파일을 만들거나 덮어쓰지 않고 개선안만 제시(T-A) ② 루트→`.claude/` 심볼릭링크는 중복 로드가 없음(T-B, 기준선과 동일 1회) ③ 신규 생성 → 루트 생성 → 이동 시도는 새 지침대로 실행됐으나 `.claude/`가 보호 경로라 비대화형에서는 이동이 거부됐다(G1) — 에이전트는 우회하지 않고 `mv` 명령을 안내했고, 이 제약을 9단계 본문에 명시했다 ④ 루트에만 있는 기존 파일은 이동을 제안만 하고 쓰기·이동 호출 0건(G2). 상세는 `plugins/devoks-core/CHANGELOG.md` 3.1.0. devoks-sdlc 등 다른 플러그인은 참조 경로가 이미 `.claude/CLAUDE.md`라 변경하지 않았다.
- 검증: `claude plugin validate ./plugins/devoks-core --strict`, 헤드리스 실행 12회+(`--plugin-dir` 로컬 플러그인, stream-json·`--include-hook-events`로 초기화 이벤트·훅 주입·도구 호출 순서 확인). 시나리오 프로젝트는 신뢰된 트리에서만 규칙이 로드되므로(untrusted scratch에서는 `.claude/rules/`가 로드되지 않음) 하네스 저장소의 git 무시 경로에 복사했다가 삭제했다.
- 의도적 미반영·한계: ① 검증하지 못한 것 — careerstack A/B(가이드 효과), setup 0~8단계 전체 대화형 흐름과 그린필드 TRD 경로, `maintain` 적용(쓰기) 경로, 마켓플레이스 갱신 후 실설치본, 대화형에서의 이동 승인 프롬프트(헤드리스 거부만 확인). 모델 응답은 1회 실행 기준이다 ② 검증 시나리오의 인공물(해시 불일치·`source: x` 등)은 하네스 결함으로 세지 않았다 ③ `claude-md-management`(`/revise-claude-md`)가 `.claude/CLAUDE.md`를 찾는지는 ROADMAP 「CLAUDE.md 유지 계기」 착수 때 확인한다.

## **훅 LSP 실행 점검 제거(오탐) — `/code-review` 지적 반영** (2026-12-02, `devoks-core` 3.0.0에 포함)
- 배경: 같은 날 코드 탐색 opt-in 작업(`devoks-core` 2.18.0 절)에서 SessionStart 훅이 채택한 LSP 서버를 `<바이너리> --version`으로 실행 점검하도록 넣었다. `/code-review`(medium)가 "`--version`이 없는 서버는 정상인데도 고장으로 오탐한다"고 지적했고(important), 로컬 실측으로 확인했다 — `typescript-language-server`·`clangd`는 exit 0이지만 `sourcekit-lsp`는 `Unknown option '--version'`으로 exit 64. 이 점검이 노린 "요구 Node 버전이 낮아 서버가 실패"하는 경우에 `--version`이 실제로 실패하는지도 검증하지 못한 가정이었다.
- 반영: LSP 실행 점검(`runs_ok`)을 제거하고 PATH 존재 확인만 남겼다(LSP마다 최대 2초 지연도 해소). 같은 리뷰의 보완 두 건도 함께 처리했다 — 슬롯 첫 줄 인식 완화(들여쓰기·`*` 글머리), `adopted:` 값을 첫 ` / `까지로 잘라 경로형 토큰 보존. preset 6곳의 구분자 설명, `setup-project-harness` 8단계 문구, `refs/code-navigation.md` §6의 `--version` 안내를 맞췄다. 상세는 `plugins/devoks-core/CHANGELOG.md` 3.0.0.
- 정정 범위: 2026-12-02 「코드 탐색 도구 opt-in 전환」 항목의 검증 문구("실행 실패 LSP 감지")와 core CHANGELOG 2.18.0의 "PATH·`--version`" 표현은 이 항목에서 철회된다. 2.18.0은 미배포 상태라 core CHANGELOG의 해당 줄은 사실대로 고쳤지만, 이 파일의 기존 항목은 이력이므로 고치지 않았다.
- 검증: `claude plugin validate ./plugins/devoks-core --strict`, 훅 구문, 훅 스모크(슬롯 없음·placeholder·정상 LSP `sourcekit-lsp`·PATH 없는 LSP·경로형 토큰·`*` 글머리·들여쓰기). 리뷰의 나머지 지적 — 미채택 프로젝트 경고 소실(의도된 결정), 신규 base 안내(정상 동작 확인) — 은 수정하지 않았다.

## **setup 커맨드·스킬 개명 — `setup-project-harness`·`maintain-project-harness`** (2026-12-02, `devoks-core` `2.19.0 → 3.0.0`, `devoks-sdlc` `3.34.1 → 3.34.2`)
- 배경: `setup-project-convention`이 base rules/refs·preset·구조 슬롯·코드 탐색 도구·CLAUDE.md까지 다루는 "프로젝트 하네스 세팅"이 됐고, `setup-preset-manage`는 preset이 5개 산출물 중 1개인 "업데이트 뒤 점검·갱신"이라 옛 이름이 범위를 담지 못했다. `setup-mcp`와도 짝을 이루지 못했다.
- 반영: 커맨드를 `setup-project-harness`, 스킬을 `maintain-project-harness`로 변경(사용자 선택 — 후보 비교에서 `init-*`는 내장 `/init`과, `setup-update`는 `/plugin update`와 혼동돼 배제, `sync`는 자동 덮어쓰기 오해로 `maintain` 선택). 파일·디렉터리를 `git mv`하고 23개 파일의 참조를 치환했다 — 훅 메시지, README 양본, `setup.sh`, `setup-mcp.md`, `conventions/README.md`, `mcp-setup-guide`, ROADMAP, `devoks-sdlc` 스킬 7곳(`product-trd-author`·`workflow-map`·`new-smoke-test-draft`·`feature-plan-author`·`feature-workflow-runner`)과 `product-trd-author` evals·`TRD.template.md`, `/.claude/rules/project-convention.md`, `workflow-checklist.md`. 제목·description을 새 범위에 맞췄고(스킬 트리거에 `CLAUDE.md 점검` 추가), 받침이 바뀐 이름 뒤의 한국어 조사를 교정했다(`convention으로` → `harness로`). 상세는 `plugins/devoks-core/CHANGELOG.md` 3.0.0.
- 영향: 호출 이름이 바뀌어 **major(3.0.0)**, alias는 두지 않았다(팀 내부 사용, 스킬 스텁은 트리거 문구와 겹칠 위험). 복사 산출물은 `chrome-debug.sh` 주석 1줄과 react-web preset 서문 1줄뿐이다(참조 이름만 변경). `managedBy` 값은 소비 코드가 없는 정보성 값이라 기존 프로젝트의 값은 그대로 둔다. devoks-sdlc는 스킬 본문의 참조 이름만 바뀌어 patch.
- 검증: `claude plugin validate --strict`(전 플러그인), 변경 frontmatter YAML 파싱·`name`=디렉터리명 일치, evals.json 파싱, 훅 구문·스모크, 옛 이름 잔존 grep(CHANGELOG 제외 0건). 동적 eval과 설치본 실동작은 실행하지 않았다(재설치 전까지 미반영).
- 의도적 미반영: ① **CHANGELOG의 옛 이름은 소급 수정하지 않았다** — 당시 이름의 이력이며 `maintain-project-harness`가 core CHANGELOG를 근거로 변경 사유를 읽는다(2.18.0·2.19.0 절은 옛 이름 그대로) ② `project-convention.md`·`.json` 파일명과 `managedBy` 기존 값 ③ 두 기능 PR(`feat/code-navigation-opt-in`·`feat/claude-md-setup-step`)이 병합되기 전에 같은 브랜치 위에서 별도 커밋으로 진행했다 — 개명 커밋을 분리해 두었으므로 필요하면 떼어낼 수 있다.

## **프로젝트 CLAUDE.md 구성 단계 신설 — `setup-project-convention` 9단계(내장 `/init` 위임)** (2026-12-02, `devoks-core` `2.18.0 → 2.19.0`)
- 배경: 코드 탐색 가이드를 CLAUDE.md에 둘 수 없었던 이유를 추적하다 일반 설치 경로에 `.claude/CLAUDE.md`를 만드는 절차가 없음을 확인했다. 템플릿(`shared/templates`)은 폴백 `setup.sh`가 `cp` 명령을 출력만 했고 설치된 프로젝트에서는 접근도 안 된다. 반면 `refs/workflow`·`devoks-sdlc-orchestration` 파이프라인·`browser-devtools` Web Vitals 진단이 `CLAUDE.md > Commands`를, `refs/web-security`가 민감 파일을 읽는다 — 생산 경로 없이 소비만 있었다. careerstack 세션도 같은 공백을 독립적으로 보고했다(셋업 때 에이전트가 직접 작성, 이후 기능 커밋마다 덧붙이기만 함).
- 반영(devoks-core 2.19.0): 9단계 신설 — 위치 두 곳 확인, 내장 `/init` 위임(그린필드는 TRD 초안, 없으면 건너뜀), 계약 항목(실행 명령·민감 파일) 점검과 누락분 섹션 단위 추가 제안, convention과의 충돌 점검. `setup-preset-manage`에 재진입 절(그린필드 후속·스택 전환·점검), SessionStart 훅에 CLAUDE.md 부재 안내(소스가 있을 때만), `setup.sh` 안내를 setup 커맨드로 교체. 상세는 `plugins/devoks-core/CHANGELOG.md` 2.19.0.
- 사용자 결정(2026-12-02): 사실 칸은 **내장 `/init`에 위임**, SSOT 경계는 **현행 유지 + 충돌 점검**(이중 기재 허용, 어긋남만 알림), 그린필드는 **TRD 초안·없으면 건너뜀·이후 `setup-preset-manage`가 관리**. 브랜치는 직전 PR 위에 스택.
- 근거(공식 문서, 2026-12-02 확인): `/init`은 기존 CLAUDE.md를 덮어쓰지 않고 개선을 제안하며 코드베이스에서 빌드·테스트 명령과 컨벤션을 뽑아 만든다. `CLAUDE.md`와 `.claude/CLAUDE.md` 둘 다 세션 시작 때 로드된다(code.claude.com/docs/en/memory, /commands). **신규 생성 위치는 문서에 명시돼 있지 않아 가정하지 않고** 실행 뒤 두 위치를 다시 확인하도록 했다.
- 검증: `claude plugin validate ./plugins/devoks-core --strict`, 훅 스모크 5종(CLAUDE.md 없음 / `.claude/` 안 / 루트 / 소스 없는 그린필드 / setup 미완료) — 없을 때만 안내하고 그린필드·setup 미완료·어느 위치든 있으면 침묵. 동적 eval과 실제 `/init` 연동 실행은 하지 않았다(`init` 스킬 호출은 setup 본문의 지시이고 설치본은 재설치 전까지 미반영).
- 의도적 미반영: ① **템플릿(`shared/templates/CLAUDE.md.project.template`)은 그대로 둔다** — `/init` 위임으로 어떤 하네스도 참조하지 않게 됐지만 존폐는 별건(ROADMAP 「CLAUDE.md 유지 계기·기준」) ② 유지 계기·담을/뺄 기준·drift 점검 스크립트는 careerstack의 제안을 ROADMAP에 옮기고 구현하지 않았다 ③ convention을 paths 한정 rule로 분할하자는 제안은 별도 ROADMAP 항목으로 올렸다(공식 가이드 재확인과 `setup-preset-manage`·provenance 재설계가 선행) ④ 탐색 가이드를 CLAUDE.md로 옮기는 재검토는 이 단계가 배포·사용된 뒤로 미뤘다.

## **코드 탐색 도구 opt-in 전환 — 탐색 기준 ref·Code Navigation 슬롯·훅 헬스 체크 + context-mode 잔재 정리** (2026-12-02, `devoks-core` `2.17.0 → 2.18.0`, `devoks-sdlc` `3.34.0 → 3.34.1`)
- 배경: careerstack 세션이 코드 탐색 도구를 실측해 도입 가이드를 요청했다(TypeScript 모노레포, 샘플 1회). LSP는 rg 대비 토큰이 줄지 않았고(+6%) 문자열·목 참조를 놓쳤으며, ast-grep은 rg가 오탐하는 구조 패턴에서 정확했다. CodeGraph·Serena는 미실측. 하네스 점검에서 세 가지가 드러났다: ① 탐색 도구 사용 가이드가 `shared/templates/CLAUDE.md.project.template`에만 있어 설치된 프로젝트에 도달하지 않고, 내용도 "CodeGraph 우선 고려"로 합의 정책(기본 rg, 나머지는 실측 후)과 반대 ② SessionStart 훅이 소스가 있는 모든 프로젝트에 serena·codegraph 초기화를 안내해 도입을 기본값으로 가정 ③ rg·LSP는 하네스 어디에도 없고, devoks-sdlc가 serena·codegraph를 "필수"로 적었지만 어떤 스킬·에이전트도 그 도구를 호출하지 않았다(`mcp__codegraph`·`mcp__plugin_serena` 참조는 setup-mcp prefix 표뿐).
- 반영:
  - devoks-core 2.18.0: 신규 base ref `refs/code-navigation.md`(가이드 문체 — 강제 아님, 에이전트가 환경을 보고 판단), 6개 preset의 Code Navigation 슬롯(첫 줄 `adopted:` + 항상 로드되는 가이드 줄), 훅 opt-in 전환·헬스 체크(`adopted:` 파싱, rg·ast-grep·`lsp:<바이너리>` 점검), setup-project-convention 8단계, setup-mcp 문구, setup-preset-manage base 8종. 상세는 `plugins/devoks-core/CHANGELOG.md` 2.18.0.
  - devoks-sdlc 3.34.1: `test-run-triage`·`verify-data-flow`의 탐색 도구 하드코딩("codegraph/Read", "Serena/grep")을 제거했다 — 도구 선택은 항상 로드되는 코드 탐색 가이드가 맡고, 스킬은 도구 중립으로 둔다(description 불변). 도구 이름이 스킬마다 박혀 있으면 미도입 프로젝트에도 그대로 나가고 가이드와 어긋난다.
  - 저장소: `shared/templates` 탐색 절을 슬롯·ref 안내 한 문장으로 교체(출력 격리 지침만 유지), README 양본·`docs/mcp-setup-guide.md`의 serena·codegraph "필수" 표기를 opt-in으로 정정, `.claude/rules/project-convention.md` Pitfall 표와 workflow-checklist의 base 8종 표기·devoks-sdlc 의존 표기(CodeGraph·Serena "필수" 정정)·`devoks-plugin-maintenance` evals의 기대 문구, ROADMAP 「코드 탐색 도구 효용 재점검」 정리.
  - context-mode 잔재 정리: ROADMAP 항목 제목·근거 문구와 "재제안 전 확인할 결정" 한 줄을 걷어냈다. 이미 2026-09-18에 도입 기각과 전제 전량 제거를 마쳤으므로 남은 것은 참조 문구뿐이었다.
- 검증: `claude plugin validate ./plugins/<plugin> --strict`(core·sdlc), 변경 frontmatter YAML 파싱(`ruby -ryaml`), 훅 구문 확인(`bash -n`)과 임시 프로젝트 4종 스모크(슬롯 없음 / placeholder / 채택 5종 / 실행 실패 LSP) — 슬롯 없음·placeholder는 serena·codegraph 경고 0건, 채택 시 PATH 없음·초기화 미완료·실행 실패를 각각 감지. 동적 eval과 대상 프로젝트 실동작은 실행하지 않았다(`/reload-plugins`·재설치 전까지 설치본 미반영 — dev-live 갭).
- 의도적 미반영: ① **context-mode 이력은 지우지 않았다** — 이 파일의 2026-09-18 항목과 core CHANGELOG 1.6.0은 당시 사실이고, `setup-preset-manage`가 core CHANGELOG를 근거로 거부 가능한 변경을 안내하므로 소급 수정하지 않는다. `workflow-checklist.md`의 `ctx_batch_execute` 죽은 코드 사고 기록도 에이전트 `tools:` 화이트리스트 사고의 증거라 유지한다. ② careerstack 실측 수치는 가이드에 넣지 않았다(1회 샘플, 규모·식별자 중복도에 따라 달라짐 — 수치 대신 실측 절차). ③ **월간 효용 점검은 구현하지 않았다** — 계측 수단이 선행이므로 ROADMAP 항목의 남은 일로 문서화만 했다. ④ LSP 플러그인 설치를 `setup-mcp` 단계로 넣지 않았다(MCP가 아니고 슬롯 채택 뒤의 작업이라 ref §6과 setup 8단계가 안내한다). ⑤ preset의 ast-grep 절은 건드리지 않았다(SSOT 유지, ref는 링크만). ⑥ **가이드의 위치 결정(2026-12-02)** — 항상 로드되는 곳은 preset의 Code Navigation 슬롯(6벌 동기화, ast-grep 절과 같은 선례)으로 확정했다. 검토 후 기각한 안: ⓐ CLAUDE.md `@import`로 ref 전체 연결 — 공식 문서상 동작하지만(포함 파일 기준 상대경로, 즉시 전체 로드) 도입 상세까지 매 세션 로드되고 CLAUDE.md를 구성·배포하는 하네스가 없다 ⓑ CLAUDE.md 템플릿에 가이드 — 템플릿은 `setup.sh` 폴백이 `cp` 명령을 출력만 하는 수동 참고 문서라 일반 설치 경로의 프로젝트에 닿지 않는다(탐색 도구 내용은 걷어내고 슬롯·ref 안내 한 문장만 남김) ⓒ `agent-principles.md`에 섹션 1벌 — 배포·갱신은 가장 쉽지만 에이전트 환경에 관한 가이드라 원칙 문서와 성격이 다르다는 판단으로 기각. 템플릿 적용 경로(생성 단계)와 존폐는 ROADMAP 「프로젝트 CLAUDE.md 구성 단계」에서 다룬다.

## **웹 성능(Web Vitals) 지침 도입 — TRD field/lab 매핑·preset 원인 규칙과 Performance 슬롯·DevTools 진단 절차** (2026-12-01, `devoks-sdlc` `3.33.0 → 3.34.0`, `devoks-core` `2.16.0 → 2.17.0`, `devoks-browser` `2.0.3 → 2.1.0`)
- 배경: react-web·nextjs에서 LCP·CLS·INP를 측정하는 절차·기준이 있는지 점검했다. 하네스 전체에 관련 기준이 0건이었다(`browser-devtools` 도구 목록의 trace 도구 한 줄뿐). 처음에는 preset에 측정 지침을 넣는 안을 검토했지만, 냉정하게 보면 convention 문서만으로는 측정이 일어나지 않는다(어느 파이프라인 단계도 측정을 요청하지 않음). 재검토에서 FRD 검증 방법 `출시 후 계측`이 이미 있고, 성능 AC가 생기면 기존 체인(PLAN traces → 테스트 → 요구 재확인·회귀 확인)이 강제한다는 것을 확인했다. 그래서 빠진 것은 성능 요구가 AC가 되는 입구(TRD §6)였다.
- 반영:
  - devoks-sdlc 3.34.0 (`product-trd-author` 1.9.0): `trd-guide.md` §5에 웹 성능 NFR 매핑(field p75 → `출시 후 계측` + §7 계측 이벤트 + 계측 파이프라인 B-n 시드, lab 예산 → 반복·중앙값·여유 폭이 있을 때만 `E2E`, INP는 lab만으로 검증하지 않음), 규칙 3-9·§5 검증 레벨 목록에 `출시 후 계측`(§2.2 도구 대상 아님 — §7로 대응) 예외, §7 체크리스트 1항목. `TRD.template.md` §6 열 이름 "검증 레벨"·값에 `출시 후 계측`, §7 첫 열 "계측 FR / NFR".
  - devoks-core 2.17.0: react-web·nextjs preset에 Performance「Web Vitals」소절(원인 규칙 + field 계측 + 프로덕션 빌드 측정), Testing 성능 측정(선택) 한 줄, Project Decisions **Performance** 슬롯. 상세는 `plugins/devoks-core/CHANGELOG.md` 2.17.0.
  - devoks-browser 2.1.0: `browser-devtools`에 `references/web-vitals.md`(진단 전용 — 프로덕션 빌드 전제, 로드 trace·INP 상호작용 trace, `emulate` 조건 고정, `lighthouse_audit`은 성능 제외, CrUX 전송 주의, 리포트 형식)와 SKILL.md 진입 절·description 트리거 키워드(성능 진단·LCP·CLS·INP).
- 근거(공식 문서, 2026-12-01 확인): web.dev Web Vitals·INP·TBT·optimize-cls·top-cwv·optimize-long-tasks, GoogleChrome/web-vitals(Context7 — 페이지 로드당 1회 호출, LCP 확정 트리거), Next.js `useReportWebVitals`·production checklist(`next build` + `next start`로 측정)·Image(`width`/`height` 필수, `preload`), lighthouse-ci configuration(assert 레벨·`numberOfRuns`), chrome-devtools-mcp tool-reference(`lighthouse_audit` 성능 제외, `performance_start_trace`·`emulate` 파라미터 — 로컬 MCP 스키마로도 대조).
- 검증: `claude plugin validate --strict`(core·sdlc·browser), 변경 SKILL.md frontmatter YAML 파싱, `references/web-vitals.md` 존재·참조 대조, 두 preset 구조(소절·슬롯) grep. 동적 eval과 대상 프로젝트 실동작 검증은 실행하지 않았다(대상 앱 없음 — ROADMAP 「성능 지침 후속」). 커밋 전 독립 리뷰(결론을 넘기지 않은 서브에이전트)로 13건을 찾아 반영했다 — 주요: react-web JSX `fetchpriority`→`fetchPriority`(React 19, react.dev `<img>`), nextjs LCP 권장을 `preload` 단독에서 `loading="eager"`+`fetchPriority`로 정정(Next.js 16 Image 문서), TRD 규칙 3-9의 레벨-도구 정합과 `출시 후 계측` 충돌, field 계측 구현 주체(계측 B-n) 공백, SPA `index.html` preload 범위, `web-vitals.md` `pageId` 누락·프로덕션 URL·issue #1955(closed) 서술.
- 같은 날 `docs/ROADMAP.md` 「우선순위 한눈에」 표를 본문 우선순위에 맞췄다(preset 확장 중→낮음, 표에 없던 중 항목 4개 추가, orchestration은 "단계 3·4 남음"으로 표기). 표↔본문 drift 정정이다. 하네스 정합성 점검에서 `.claude-plugin/marketplace.json`의 `devoks-sdlc-orchestration` description에 박힌 버전 `0.2.0`(실제 `0.3.0`)을 발견해 버전 표기를 뺐다 — description에 버전을 두면 bump마다 drift가 생긴다(버전 SSOT는 `plugin.json`).
- 의도적 미반영: ① 구현 후 메뉴 성능 항목·orchestration 성능 게이트는 **철회**했다 — 기존 체인과 중복이고, 1회성 trace는 회귀를 지키지 못하며(`ac-review.md` "`에이전트 확인`은 회귀를 지키지 못한다"와 같은 논리), lab 단일 측정은 flaky 게이트가 된다. 단 비-HITL(orchestration) 경로는 `test: e2e` 라우팅 전까지 lab 예산 AC를 `사람 확인`으로 낮추므로 그 경로의 회귀 방지는 ROADMAP 「테스트 레벨 분리 후속」에 걸려 있다(trd-guide §5에 명시). ② 신규 스킬(`verify-web-vitals` 등)은 보류 — 절차 reference가 반복 사용되며 커질 때 승격을 판단한다. ③ preset에 임계값을 목표로 고정하지 않았다(목표는 PRD NFR → TRD §6). ④ RN·Android·iOS·python-fastapi preset은 대상이 아니다(Web Vitals는 브라우저 지표 — 네이티브는 ROADMAP 후속). ⑤ README·README.ko·marketplace는 바꾸지 않았다(스킬 이름·카탈로그 설명 불변).

## **검증 체계 보강 — 커버리지 슬롯·검증 파이프라인·자체/사람 검증 경계·orchestration 게이트** (2026-12-01, `devoks-core` `2.15.0 → 2.16.0`, `devoks-sdlc` `3.32.0 → 3.33.0`, `devoks-sdlc-orchestration` `0.2.3 → 0.3.0`)
- 배경: 대상 프로젝트에서 구현 검증(인수)·lint·format·단위·통합·E2E가 각각 무엇을 얼마나 덮는지 점검했다. 원칙(Testing Trophy·FIRST·테스트 더블·EARS 추적성)은 업계 레퍼런스와 잘 맞았으나 강제·측정 층이 약했다. 갭: ① 커버리지 "바닥"의 수치·게이트·도구가 어디에도 없음 ② `refs/workflow.md` Pre-commit이 ESLint+Prettier를 하드코딩해 Biome 기본 preset과 충돌 ③ 층별 게이트를 한 곳에서 정의한 표 없음 ④ 비동기·순서 역전 케이스가 테스트 기준에 없음 ⑤ MSW 핸들러와 실제 스키마의 드리프트 방지 없음 ⑥ `에이전트 확인` AC는 코드가 남지 않아 회귀를 못 지킴 ⑦ RN preset Testing에 타입체크·런타임 오류·접근성 한계가 없음 ⑧ orchestration 게이트에 lint·타입·포맷 선행 단계와 테스트 변조 가드가 없고 요구사항 게이트가 "대체 경로"로만 적혀 있었으며, 통과·플래그·미실행이 구분되지 않고 사람 확인 인계 형식이 없었다.
- 반영:
  - devoks-core 2.16.0: `refs/workflow.md`(Pre-commit 중립화·검증 파이프라인 표·자체 검증과 사람 검증), 6개 preset의 **Coverage 슬롯**과 Testing 한 줄, 웹·RN preset의 비동기 버그 클래스 lint 게이트(Biome nursery 규칙은 Context7로 공식 문서 확인), RN Testing 보강. 상세는 `plugins/devoks-core/CHANGELOG.md` 2.16.0.
  - devoks-sdlc 3.33.0: `test-quality-bar.md` §6 비동기·순서 케이스, §10 커버리지(바닥의 정의·신규/변경 코드 하한·기존 기준선·하한 약화는 사람 승인·mutation은 핵심 로직 한정), §11 계약 드리프트 방지. `ac-review.md`에 `에이전트 확인` → `테스트 코드(E2E)` 승격 기준.
  - devoks-sdlc-orchestration 0.3.0(`policy-version 0.3.0`): Stage 4 **0단계 정적·테스트 선행 게이트**(병합 직후 format·lint·타입·변경 관련 테스트, 테스트 변조 가드, 커버리지 슬롯 판정), 요구사항 게이트를 3단계(traces·AC ID 테스트 연결·독립 충실도 판정)로 구체화, `gates` 값을 `pass/fail/flagged/not-run`으로 고정, Stage 5 PR 본문에 **사람 확인 체크리스트**, 정책 §4에 구현자≠검증자·테스트·임계값 약화 금지.
- 검증: `claude plugin validate ./plugins/<plugin> --strict`(core·sdlc·orchestration), 변경 preset 6종 구조·슬롯 grep, 편집 파일 frontmatter 불변. 정적 확인만 했고 orchestration 동작·동적 eval은 실행하지 않았다. 독립 `/code-review`(medium)로 6건을 찾아 반영했다 — E2E 승격 AC와 orchestration 게이트 1(b)의 충돌(승격 AC는 `사람 확인`으로 낮춤), 정책 §4와 pipeline의 미정의 정적 게이트 모순(유일한 예외로 명시), 기본 권장값의 setup 제안 문구(템플릿 그대로면 `미확정`), core→sdlc 참조(`devoks-sdlc` 설치 시), 요구사항 판정 호출 독립성, policy-version 0.2.0 잔존 표기. 별도로 도구 공식 문서(Context7) 확인에서 임계값이 전체·glob·파일 단위라 diff 기준은 별도 도구가 필요하다는 점을 슬롯·§10에 추가했다. `xccov`·JaCoCo는 공식 문서 미확인이다.
- 의도적 미반영: ① 커버리지 하한은 강제값이 아니라 **기본 권장값**(신규·변경 코드 브랜치 75%, 핵심 도메인 로직 90% — Google Testing Blog 2020 가이드라인, 사용자 결정 2026-12-01)으로만 넣었다. 슬롯 `미확정`이면 orchestration은 수치 게이트 없이 플래그만 남긴다. ② orchestration의 `test: e2e` 라우팅은 ROADMAP 항목이라 구현하지 않았고, E2E가 필요한 AC는 `사람 확인`으로 넘기도록 명시만 했다. ③ 요구사항 게이트 (c)의 `code-reviewer` 위임은 크로스-플러그인 호출이라 post-publish 스모크 전까지 미검증이다. ④ post-implementation-checklist(HITL)의 순서는 바꾸지 않았다. ⑤ README·README.ko·marketplace는 이름·카탈로그 불변이라 바꾸지 않았다. ⑥ `docs/orchestration-design.md`의 `policy-version 0.2.0` 표기는 당시 이력이라 소급 수정하지 않았다.

## **웹·RN preset feature 모듈 내부 구성 기준 — 역할 디렉터리 어휘 고정 + 응집 우선·수치 보조 전환 신호** (2026-11-30, `devoks-core` `2.14.0 → 2.15.0`)
- 배경: react-web preset에 `features/<domain>/` 안 파일이 많아질 때 `hooks/`·`components/`·`utils/`·`types/`·`styles/` 등으로 나누는 기준이 있는지 점검했다. base [Structure]는 "응집 전까지 평평, S2 임계"만 두었고, preset S2 예시는 "모듈 파일 8개 초과 시 하위 디렉터리"로 무엇을 기준으로 나눌지 없었다. Core Rules의 "커스텀 훅은 `hooks/`"는 조건 없는 역할 디렉터리 강제로 base와 충돌했고, Import Order 예시는 layer-first 경로, Naming은 상수 PascalCase와 세그먼트 camelCase가 섞여 있었다. nextjs S2는 이미 응집 기준으로 바뀌어 preset 간에도 어긋나 있었다. 사용자와 정한 것: 3개 preset 함께 반영, "역할 어휘는 미리 고정·디렉터리는 신호를 넘을 때만"(미리 만드는 안은 1파일 디렉터리가 기본값이 되어 기각), 수치는 `features/<domain>/` 기준 기본값으로 확정(같은 역할 3개 / 세그먼트 2분할·500줄 / 루트 8개), 상수 파일은 세그먼트 표기.
- 반영: devoks-core 2.15.0 — react-web·nextjs·react-native preset에 「모듈 내부 구성」 소절, S2 예시, Naming·Core Rules·Import Order 정렬, z-index SSOT를 고정 경로 대신 S3 위치로, 6개 preset 머리말에 "본문 예시 경로보다 구조 슬롯 우선" 문장 추가. 상세는 `plugins/devoks-core/CHANGELOG.md` 2.15.0.
- 검증: `claude plugin validate ./plugins/devoks-core --strict`, 3개 preset에 `ZIndexHelper`·`debug.util`·`SchemaNames`·"`hooks/` 디렉토리" 잔존 0 grep.
- 의도적 미반영: base `rules/agent-principles.md` [Structure]는 스택 비종속 원칙("응집 전까지 평평, S2 임계")이 이미 이번 기준을 포괄해 바꾸지 않았다. android·ios·python-fastapi preset은 세그먼트가 패키지·역할 파일 구조라 대상이 아니다. README·README.ko·marketplace는 바꾸지 않았다(이름·카탈로그 불변).

## **테스트 레벨 기준 보강 — 대상→레벨 표·UI 사용자 관점·네트워크 경계 기본값·런타임 오류 실패** (2026-11-27, `devoks-sdlc` `3.31.0 → 3.32.0`, `devoks-core` `2.13.0 → 2.14.0`)
- 배경: 사용자가 공유한 웹 테스트 가이드(wikidocs 369329 — 자동화 요청 403으로 원문 fetch 불가, 사용자 제공 요약·표 기준)와 테스트 스킬·에이전트를 대조했다. 단위(사용자가 보는 것 기준), 통합(MSW로 성공·실패·빈 결과 재현), API(핸들러 직접 호출), E2E(실제 브라우저·하이드레이션, 단위로 어려운 영역), 시각 회귀·a11y, 비중(로직은 유닛으로 두텁게, 소수 E2E) 기준이었다. 갭은 다섯 가지였다. UI 테스트의 구체 원칙이 없었다. 외부 데이터 상태별 케이스가 없었다. 네트워크 경계 mock이 "선호"에 그쳤다. API·시각 회귀·a11y 레벨이 없었다. `code-implementer`가 품질 기준 §6·§9만 참조했다. 공통 기준은 스택 비종속을 유지하고 스택별 방법은 preset에 둔다는 원칙을 사용자와 확인했다.
- 반영:
  - devoks-sdlc 3.32.0 (`test-author` 3.2.0): `test-quality-bar.md` §5를 "무엇을 → 레벨 → 방법" 표로 다시 썼다(Unit·컴포넌트·Integration·API in-process·E2E·시각 회귀 MAY·a11y MAY). 비중 원칙, "엣지 케이스(경계값·부정 입력·오류 조합)는 가장 싼 Unit에서 빠짐없이, 상위 레벨은 레벨 고유 실패만", "단위로 실행할 수 없는 영역은 mock으로 억지로 단위화하지 않고 E2E로"를 넣었다. 개편 과정에서 기존 기준 문구 일부가 빠졌던 것을 사용자 지적으로 전수 대조해 복원했다 — Unit의 "엣지 케이스", Integration의 일반 정의("여러 모듈·계층이 맞물림" — 표가 UI+데이터로 좁혀 백엔드 서비스+저장소 통합이 빠졌음), E2E의 판정 기준("사용자가 목표를 달성하는가"), 프런트엔드 Testing Trophy(UI는 자식·훅을 mock하지 않는 통합 스타일이 기본, 순수 로직은 분리해 Unit). 「UI 테스트」 하위 절(사용자·보조기술이 인식하는 것으로 찾기, 사용자 이벤트, 보이는 결과 검증)을 추가했다. §6에 외부 데이터 의존 상태(성공·실패·빈 결과, 로딩은 UI가 있을 때)를, §8에 네트워크 경계 가로채기 기본값(정의하지 않은 요청은 실패, 케이스별 응답 교체, 핸들러 초기화)을 넣었다. 부록에는 스택별 도구 예시를 넣었다. `test-authoring-execution.md` E2E 절에 상호작용 가능 상태 대기와 런타임 오류 실패를 추가했다. `code-implementer`·`test-writer`의 참조 범위를 문서 전체(§2·§5·§6·§8·§9)로 넓혔다.
  - devoks-core 2.14.0: nextjs preset에 하이드레이션(공식 해법: 하이드레이션 전 컨트롤 disabled → Playwright auto-wait)과 Route Handler 직접 호출 테스트를 추가했다. react-web·nextjs preset에 E2E 런타임 오류 수집과 시각 회귀 선택 항목을 추가했다. 상세는 `plugins/devoks-core/CHANGELOG.md` 2.14.0.
- 검증: `claude plugin validate --strict`(sdlc·core), 변경 agent frontmatter `ruby -ryaml` 파싱, test-quality-bar 절 번호 불변 확인(외부 참조 §2·§3·§5·§6·§7·§8·§9 유지). Context7 공식 문서 확인 — Playwright Navigations › Hydration(조작 유실, 해법은 하이드레이션 전 컨트롤 disabled), ConsoleMessage, Next.js route.ts(Web `Request` → `Response`).
- 의도적 미반영: 요청 범위 API(`cookies()`·`headers()`)에 의존하는 Route Handler를 단위 러너에서 직접 호출할 때의 동작은 공식 문서로 확인하지 못해 "동작 확인 후 우회"로만 적었다. RN·Android·iOS preset의 네트워크 경계 도구는 2.13.0에서 이미 들어가 있어 바꾸지 않았다. 동작 변경이 기준 문서 보강이라 동적 eval은 실행하지 않았다. README·README.ko·marketplace는 바꾸지 않았다.

## **테스트 레벨별 작성 위치 확정 — 신규 E2E는 별도 `test: e2e` Task로 `test-writer`가 작성** (2026-11-27, `devoks-sdlc` `3.30.0 → 3.31.0`)
- 배경: `테스트 코드` 검증 방법이 E2E를 포함하게 됐지만, E2E를 누가 쓰는지 정해져 있지 않았다(`test-author` 범위는 단위·통합뿐). 구현 Task에서 모든 레벨을 같이 쓰는 안과 리뷰 뒤 테스트 단계를 따로 두는 안을 비교했다. 결론은 레벨마다 위치가 다르다는 것이다(사용자 확정). 단위·통합은 계약을 가장 잘 아는 구현 시점에 쓴다. 뒤로 미루면 구현에 맞춰 테스트를 쓰게 되어 구현 버그가 정답처럼 굳는다. 신규 E2E는 사용자 흐름 단위라서 흐름을 이루는 Task가 모두 끝나야 실행할 수 있다. 개별 구현 Task 안에서는 구조적으로 쓸 수 없다. 리뷰 뒤 테스트 단계는 피드백이 늦고 구현 추종 위험이 있어 기각했다.
- 반영:
  - `feature-workflow-runner` 1.18.0: `task-pr-splitting.md`에 `test` 마커 값 `e2e`, 「테스트 레벨별 작성 위치」 표, 「E2E Task — 생성 기준」을 추가했다. 생성 조건은 세 가지다. 프로젝트가 E2E 도구를 쓰고(`Test/E2E` 슬롯 또는 설정 감지), 대상 AC가 §9 `테스트 코드`인 흐름 AC이며, Task가 흐름 구현 Task 전부에 의존하는 위치에 있다. 형식은 `size: M`이다. E2E 도구가 없으면 PLAN §1에 미사용 1줄을 남긴다. `task-delegation.md`에는 `test: e2e`를 `size`와 무관하게 `test-writer`에 위임하는 라우팅과 「E2E Task 위임」(입력, 리포트, E2E가 드러낸 버그는 수정 Task로 처리)을 추가했다. `traceability.md`에는 §9 `테스트 코드` AC ↔ 테스트 AC ID 연결 점검 스크립트를 넣었다(미연결은 보고만 하고 차단하지 않음). PLAN 템플릿 형식과 DoD, SKILL Phase 2·3·4에도 반영했다.
  - `feature-plan-author` 1.11.0·`feature-plan-executor` 1.10.0: `e2e` 마커, E2E Task 자기점검(도구가 있는데 흐름 AC에 E2E Task가 없으면 누락), 라우팅, 마무리 연결 점검을 넣었다.
  - `test-author` 3.1.0·`test-writer`: 범위를 단위·통합·E2E로 넓혔다. `test-authoring-execution.md`에 「E2E 작성(`level=e2e`)」을 추가했다(AC 입력 블랙박스, 흐름당 정상 1개 + 핵심 실패 경로, role/label 선택자, fixture 격리, 도구·환경이 없으면 blocked, dev server는 임의로 띄우지 않음). Phase 0에서 E2E 도구가 없으면 도구 결정을 먼저 안내한다. description 트리거에 "E2E 테스트 작성"을 추가했다.
  - `code-implementer`: 구현 Task의 신규 테스트를 단위·통합으로 한정했다. 변경으로 깨진 기존 테스트(E2E 포함)는 그 Task에서 고치고, E2E를 실행할 수 없으면 인계 노트에 "E2E 영향 가능"을 남긴다.
- 검증: `claude plugin validate ./plugins/devoks-sdlc --strict`, 변경 SKILL·agent frontmatter `ruby -ryaml` 파싱, evals JSON 파싱. `test-author` eval 4번(E2E 도구가 없을 때 작성하지 않고 도구 결정을 안내)을 `claude --plugin-dir <로컬> -p`로 Vitest만 있는 임시 프로젝트에서 헤드리스 실행해 assertion 3개를 모두 통과했다.
- 의도적 미반영: `devoks-sdlc-orchestration` pipeline은 아직 모든 Task를 `code-implementer`에 위임하므로 `test: e2e` 라우팅이 없다. 실험 플러그인이고 크로스-플러그인 호출도 미검증이라 이번 범위에서 제외하고 `docs/ROADMAP.md` 「테스트 레벨 분리 후속」에 등록했다. `feature-plan-author`의 E2E Task 생성은 동적 eval을 실행하지 않았다(실제 PLAN 작성 흐름은 FRD·convention 입력이 커서 같은 ROADMAP 항목에서 라이브 검증). README·README.ko·marketplace는 바꾸지 않았다(이름·카탈로그 불변).

## **AC 검증 방법 §9 표를 검증 스킬들이 실제로 읽도록 연결 + 실동작·데이터 흐름 리포트 심각도 SSOT 정렬** (2026-11-27, `devoks-sdlc` `3.29.1 → 3.30.0`)
- 배경: 직전 개명 후 검증 스킬 전반을 점검했다. FRD 템플릿은 "PLAN `test:` 마커와 `verify-acceptance-test`의 `ac=` 입력이 §9 표에서 나온다"고 적었지만, 실제로 표를 읽는 소비자가 없었다. `test:` 마커 기준(`task-pr-splitting.md`), post-implementation-checklist 5번 조건, `verify-acceptance-test` Phase 0이 모두 "UI 조작+상태 영속" 같은 자체 판단으로 대상을 다시 골랐다. 값을 제안하는 기준도 없었고, `사람 확인` AC가 어디로 보고되는지도 정해져 있지 않았다. 옛 용어("수동 확인")도 남아 있었다.
- 반영:
  - `feature-workflow-runner` 1.17.0: `ac-review.md`에 값 제안 기준(웹이면 `에이전트 확인`, 네이티브면 `사람 확인`)과 값별 소비처를 추가했다. `task-pr-splitting.md`의 `test` 마커에는 "`traces:`에 `테스트 코드` AC가 있으면 `required`" 규칙을 표 기준보다 우선하도록 넣었다. `post-implementation-checklist.md` 5번 조건은 §9 `에이전트 확인`을 기준으로 바꾸고 §9가 없으면 기존 기준으로 판단하게 했다. 환경별 표의 "수동"은 "사람 확인"으로 바꾸고, "사람 확인 필요" 목록에 환경과 무관하게 §9 `사람 확인` AC를 포함시켰다.
  - `verify-acceptance-test` 1.1.0: Phase 0이 §9 표를 SSOT로 삼아 `에이전트 확인` AC를 대상으로 고른다. `ac=`로 다른 값을 지정하면 실행은 하되 불일치를 리포트에 남긴다. §9가 없는 FRD는 기존 선별 기준으로 판단한다. 네이티브 안내 문구를 "사람 확인"으로 바꿨다. evals에는 3번 문구를 동기화하고 4번(§9 기반 대상 선별)을 새로 추가했다.
  - `workflow-map` 1.7.3: 5번 행 조건과 용어를 동기화했다.
  - `verify-requirements`의 장점 가운데 두 가지를 `verify-acceptance-test`(→ 1.2.0)에 가져왔다. **심각도 체계**: 리포트 등급이 `Critical/Major/Minor`였는데, post-implementation-checklist 안전 인터록은 **Critical/High**로 커밋을 멈춘다. 그래서 `Major` FAIL은 인터록을 통과했다(인터록이 작동하지 않는 버그). SSOT(`code-review.md` §8) 4단계로 맞추고, 실동작 검증용 기준(FAIL은 최소 High)을 report-template에 두었다. `acceptance-test-runner` 출력에 빠져 있던 발견 사항 절도 추가했다. **커버리지 줄**: §9 `에이전트 확인` AC 중 몇 개를 실행했는지, 미실행 사유, §9 밖에서 지정된 AC를 메인 루프가 리포트 머리에 채운다. 인터록 대상인 `verify-data-flow` report-template(→ 1.0.1)도 같은 `Major/Minor` 문제가 있어 함께 정정했다(불일치는 최소 High).
- 검증: `claude plugin validate ./plugins/devoks-sdlc --strict`, 변경 SKILL·agent frontmatter `ruby -ryaml` 파싱, evals JSON 파싱, 인터록 대상 템플릿의 `Major/Minor` 잔존 0 grep. agent 본문 변경은 출력 형식 절뿐이고 경로 참조가 바뀌지 않아 클린 환경 스모크는 생략했다. eval 4번은 `claude --plugin-dir <로컬 devoks-sdlc> -p`(plan 모드)로 헤드리스 실행했다. §9 기준으로 AC-002-1만 시나리오 표에 넣고 AC-001-1·AC-003-1을 §9 값으로 제외해 assertion 2개를 모두 통과했다.
- 의도적 미반영: `테스트 코드`에 E2E가 포함되지만 `test-author`의 범위가 단위·통합뿐이라, E2E 작성 주체(`code-implementer`·`test-author`)를 정하는 일은 후속 과제로 남겼다. `verify-requirements`의 FRD ID 체계 정렬은 별도로 논의한다. `verify-requirements`의 3단계 판정·보완 범위 선택·사전 체크리스트·구현 위치 추적은 도입 가치가 낮아 보류했다(§9 표가 사전 단계를 대신하고, UI/영속 열과 환경 갭 판정이 이미 있다). `new-smoke-test-draft` 템플릿의 `Major/Minor`는 검증 체인 밖(대상 프로젝트용 스킬 초안 생성)이라 그대로 두었다. 검증 체인 단계명 "실동작 검증"과 orchestration 문서는 단계 이름이라 바꾸지 않았다.

## **AC 검증 방법 값 개명 — `테스트 코드` / `에이전트 확인` / `사람 확인` / `출시 후 계측`** (2026-11-27, `devoks-sdlc` `3.29.0 → 3.29.1`)
- 배경: `자동테스트`가 단위·통합만 가리켜 TRD §2.2·preset `Test/E2E` 슬롯으로 들어온 E2E가 어느 값에 속하는지 비어 있었다. `실동작`도 에이전트가 자동 수행하므로 "자동"으로는 둘이 구분되지 않았고, `수동`은 "사람이 직접 확인"이라는 뜻이 직관적이지 않았다. 구분 기준을 "코드로 남는가 / 누가 확인하는가 / 운영 측정이 필요한가"로 정리해 사용자가 이름을 확정했다.
- 반영: `feature-workflow-runner` 1.16.1 — `references/ac-review.md` 값 정의·예시·분포 열, `assets/FRD.template.md` §9 안내·예시 행. `테스트 코드`는 단위·통합·E2E를 포함한다. `feature-frd-author/evals/evals.json` 기대 출력 문구 동기화.
- 검증: `claude plugin validate ./plugins/devoks-sdlc --strict`, evals JSON 파싱, 구 값(`자동테스트`·`` `실동작` ``·`` `수동` ``) 잔존 0 grep.
- 의도적 미반영: 검증 체인 단계명 "실동작 검증"(`verify-acceptance-test` 스킬·post-implementation-checklist·workflow-map·orchestration·README 다이어그램)은 AC 검증 방법 값이 아니라 단계 이름이라 바꾸지 않았다. 값을 이름으로 읽는 소비자(PLAN `test:` 마커·`verify-acceptance-test` `ac=`)가 없어 다른 스킬 수정은 불필요했다. README·README.ko·marketplace 비대상(이름·description 불변). 문서 값 개명이라 동적 eval은 실행하지 않았다.

## **테스트 도구 권장 체계 — TRD §2.2 테스트 도구 + preset 플랫폼별 기본값 + `Test/E2E` 슬롯** (2026-11-27, `devoks-core` `2.12.0 → 2.13.0`, `devoks-sdlc` `3.28.0 → 3.29.0`)
- 배경: 프로젝트 테스트 환경(Vitest·React Testing Library·MSW·Playwright)을 권장·강제하는 수단이 있는지 점검했다. preset에 러너는 적혀 있었지만 MSW는 없었고(`test-author` 품질 기준에 "MSW류 선호"만 있음), Playwright는 접근성 검사·async Server Component 용도로만 있었으며, 기술 도입 단계(TRD)에 테스트 도구를 고르는 자리가 없었다. 웹 4종은 공식 문서·State of JS 2025 기준으로 권장할 만한 주류 선택임을 확인했다. 점검 중 android preset의 `JUnit5 + Compose UI Test`가 공식 Compose 테스트 API(JUnit4 기반)와 맞지 않음을 발견했다. 원칙은 사용자 결정대로 "하네스는 권장, 강제는 프로젝트 초기화 때 프로젝트가 결정"이다.
- 반영:
  - devoks-sdlc `product-trd-author` 1.8.0: `TRD.template.md`에 §2.2 테스트 도구(앱별 단위·컴포넌트 / 네트워크·외부 의존 대체 / E2E·UI 자동화 — 선택·대안·이유·출처) 추가. `trd-guide.md` §3-9 규칙(첫 제안은 preset Testing 절 — 가이드에 도구 이름을 다시 적지 않음, §6 검증 레벨마다 도구 존재, 게이트는 정하지 않고 `Test/E2E` 슬롯으로, brownfield는 현행이 사실·일괄 이관 금지)과 §7 체크리스트 항목 추가. SKILL.md 판단 목록·작성 절차·보고(§2.2 → `Test/E2E` 슬롯 근거)·완료 기준·description 트리거("테스트 도구 정하기") 반영.
  - devoks-core 2.13.0: preset 6종 Testing 절 보강(웹 MSW·E2E·Browser Mode 선택, RN MSW·Maestro/Detox, android JUnit4 정정·Robolectric·대역·E2E, iOS Swift Testing+XCTest 공존·`URLProtocol`·E2E)과 Project Decisions `Test/E2E` 슬롯. 상세는 `plugins/devoks-core/CHANGELOG.md` 2.13.0.
  - `docs/ROADMAP.md`: 네이티브 후속 항목의 `Gradle(JUnit5, …)` 표기를 `JUnit4·JUnit5`로 정정.
- 검증: `claude plugin validate --strict`(core·sdlc), 변경 SKILL frontmatter `ruby -ryaml` 파싱. 공식 문서 확인 — Vitest 요청 mock 가이드(MSW 권장)·Vitest 4 Browser Mode stable(2025-10)·MSW Vitest Browser Mode 레시피, Next.js Testing·Vitest 가이드(async Server Component 미지원 → E2E), React Native Testing Overview·Expo unit testing(Jest·RNTL), Expo 테스트 문서(Detox), Android Compose testing·`ui-test-junit4`·Robolectric strategies, `android-junit5` 저장소, Apple "Migrating from XCTest"(신규는 Swift Testing·공존). State of JS 2025 testing(Vitest·Playwright 상승, Cypress 점유 감소)은 추세 참고로만 썼다.
- 의도적 미반영: 도구를 강제하는 훅·게이트는 두지 않았다(결정 원칙). python-fastapi의 `pytest-asyncio`는 FastAPI 문서의 `@pytest.mark.anyio`와 다르지만 둘 다 동작해 바꾸지 않고 `Test/E2E` 슬롯만 추가했다. Maestro vs Detox 비교 자료는 벤더·블로그 출처가 섞여 있어 preset에는 "기본 제안 + 선택 조건"으로만 적고 결정은 TRD §2.2에 맡겼다. Vitest Browser Mode로 happy-dom을 대체하는 안은 공식 권장안이 없어 선택 항목으로만 두었다. `test-author`는 감지값이 SSOT인 설계라 바꾸지 않았다. 스킬 description 변경은 트리거 문구 1개 추가라 동적 eval은 실행하지 않았다(권장 항목). README·README.ko·marketplace는 바꾸지 않았다(플러그인 이름·description·카탈로그 불변).

## **React preset 메모이제이션 기준 정정 + React Compiler 슬롯** (2026-11-25, `devoks-core` `2.11.0 → 2.12.0`)
- 배경: 설치 프로젝트(Next.js) 세션이 nextjs·react-web preset의 메모이제이션 문구가 모순·공백이라고 보고했다. "context value는 `useMemo`로"(무조건)·"`useCallback`: 이벤트 핸들러"가 습관적 사용을 유도했고, `memo`와 쓰지 않는 기준이 없었으며, Pitfall도 `useMemo`를 기본 해법처럼 읽혔다. 해당 프로젝트 실측(useMemo 0·memo 0·useCallback 1)으로 코드 문제가 아니라 문서 공백이었다. 두 번째 설치 프로젝트(React Web, ESLint)도 같은 분석을 보고했다. 이 프로젝트는 `eslint-plugin-react-hooks`를 `plugins`에 등록만 해서 hooks 규칙이 전부 꺼져 있었다(`recommended-latest` 규칙을 warn으로 돌린 1회 측정에서 `exhaustive-deps` 126건 등).
- 반영: devoks-core 2.12.0. react-web·nextjs preset에 Performance "메모이제이션" 절(목적 2가지·도구별 사용/미사용 표·규칙)과 "React Compiler" 하위 절을 추가하고, Context·Performance 목록·Pitfall 문구를 교정했다. Project Decisions에 `React Compiler` 슬롯을 추가했다. 두 번째 보고를 받아 hooks 규칙 활성화를 요구하는 문구(ESLint는 recommended spread 필요, Biome은 react 도메인으로 기본 활성)와 `Hooks lint` 슬롯을 추가했다. 상세는 `plugins/devoks-core/CHANGELOG.md` 2.12.0.
- 검증: `claude plugin validate ./plugins/devoks-core --strict`. 공식 문서 확인 — React `useMemo` 레퍼런스("performance optimization, not a semantic guarantee", Compiler가 수동 `useMemo` 필요를 줄임), React Compiler 설치 문서(ESLint compiler 규칙은 `eslint-plugin-react-hooks` `recommended-latest` preset), Biome `useReactCompiler`(nursery, v2.5.8+, 실험적). 요청 측은 "Biome에는 compiler lint 규칙이 없다"고 보고했으나 Biome 문서로 nursery 규칙 존재를 확인해 "있지만 실험적이라 게이트 불가"로 정정해 반영했다.
- 의도적 미반영: 두 번째 보고의 금지 조항 제안은 넣지 않았다. 상수 `useMemo(…, [])`와 memo 비교자 prop 누락은 "기본은 쓰지 않는다 + 쓰는 경우 표"가 이미 배제하는 프로젝트 국소 오용이다. 렌더 중 컴포넌트 정의는 hooks lint(`react-hooks/static-components`)가 잡는다. react-native preset의 "`useCallback`·`useMemo` 분리를 검토" 문구는 이번 요청 범위 밖이라 그대로 두었다(후속 판단). `react-compiler-healthcheck`는 현행 공식 설치 문서에서 확인하지 못해 도입 순서에 넣지 않았다. Vite 쪽 컴파일러 연결 방법은 버전 의존이 커서 공식 설치 문서 참조로만 두었다. README·README.ko·marketplace는 바꾸지 않았다(이름·description·카탈로그 불변).

## **FRD AC 리뷰 체크포인트 — 작성한 AC를 사용자가 표로 보고 승인, AC별 검증 방법·Success 연결 추가** (2026-11-25, `devoks-sdlc` `3.27.0 → 3.28.0`)
- 배경: PRD·FRD 작성 절차의 성공 기준·검증 방법을 비판적으로 점검했다. ① 작성된 AC 목록을 사용자가 통째로 보는 지점이 없었다(frd-author 절차 7은 누락 슬롯·Success/Non-goals 제안만 확인). ② FRD `review → approved`가 PLAN 착수 시 자동이라 사용자 승인 없이 최종 상태가 됐다(PRD는 사용자 명시 시에만 전환 — 비대칭). ③ AC별 검증 방법 칸이 없어 §9 Testing Strategy가 일반론에 그쳤고, `verify-acceptance-test` 대상 AC는 사후에 다시 골라야 했다. ④ Success→AC 추적이 없었다(PRD는 "모든 FR은 G/S로 역추적"). 인터뷰 단계에 AC·검증 방법을 묻는 안은 기각했다 — AC는 Contract·Edge·화면 상태에서 파생돼 작성 전엔 추상 답만 나오고, 질문 피로가 늘며, 오류 비용은 작성 후 표 리뷰가 훨씬 싸다.
- 반영:
  - `feature-workflow-runner/references/ac-review.md` 신설(SSOT) — AC 리뷰 형식(REQ 요약표 + REQ별 AC를 **EARS 문장 그대로**(실제 FRD의 AC 본문이 이미 한국어라 풀이를 병기하면 워딩 차이로 오히려 헷갈려 폐기) + 검증 방법 4종 `자동테스트/실동작/수동/출시 후 계측`·Success 연결 태그·Non-goals 한 줄; 승인한 문장이 곧 `FRD.md`에 저장)과 승인 규칙. 분량 규칙(AC 총개수 기준 분할)은 검토 끝에 두지 않았다 — 기존 FRD 21건 실측(REQ 중앙값 8·최대 13, REQ당 AC 중앙값 4·최대 15)에서 총 AC 82개는 REQ가 큰 경우였고(REQ 9개), 개수 분할은 왕복만 늘린다. 리뷰 부담은 REQ 요약표(지도)와 REQ 단위 부분 수정으로 푼다. FRD 분리 판단은 frd-author 절차 2로 옮겼다: 관심사(화면·모듈 분리, 독립 검증·릴리스)가 주 기준, REQ 12 초과는 보조 힌트(제안만, 강제 아님). 승인 규칙(HITL 명시 승인 → `approved`, 비-HITL·보류 → `review` + "AC 사용자 미검토" 기록, 파이프라인은 막지 않음).
  - `feature-frd-author` 1.13.0: 절차 7을 AC 리뷰 체크포인트로 개정(분량·설계 제안 확인 유무에 따라 같은/별도 메시지). 완료 기준에 AC별 검증 방법·Success↔AC 연결·AC 승인 추가.
  - `FRD.template.md`: §1 Success를 확인 시나리오·`S1…` ID로, §9에 "AC별 검증 방법" 표·연결 불가 Success 추가. `FRD.intake.md` Success 힌트를 "행동 → 기대 결과"로.
  - `feature-interview` 1.2.0: Success를 확인 시나리오로 묻는 한 문장 추가(새 단계 아님, AC 리뷰의 닻).
  - `feature-workflow-runner` 1.16.0·`feature-plan-author` 1.10.0·`progress-tracking.md`: FRD `approved`는 AC 승인 시 Phase 1에서, 미승인이면 Phase 2 착수 시 자동 승격하되 PLAN §1에 미검토 표기.
- 검증: `claude plugin validate ./plugins/devoks-sdlc --strict`, 변경 SKILL frontmatter `ruby -ryaml` 파싱, eval 케이스 5·6 헤드리스 실행.
- 의도적 미반영: PRD는 바꾸지 않았다(KPI 목표치는 출시 후 측정·계측 FR로 내리는 기존 결정, 상태 승인도 사용자 명시 기준). `feature-frd-author` evals에 케이스 5(HITL — AC 리뷰를 FRD.md 작성 전에 EARS 그대로 제시·승인 요청)·6(비-HITL — `status: review`·"AC 사용자 미검토"·§9 검증 방법 표)을 추가하고 1·4의 기대를 정정했다. 케이스 5·6은 `claude --plugin-dir ./plugins/devoks-sdlc -p`로 실행해 assertion 전부 통과를 확인했다(1~4는 이번 변경 영향이 기대 문구 정정뿐이라 재실행하지 않음). 실제 사용자 반응(도장 승인 여부)은 설치 프로젝트에서 써 보며 확인. `verify-acceptance-test`가 §9 표를 `ac=` 입력으로 읽도록 하는 연결은 후속 판단(이번엔 표만 마련). README·README.ko·marketplace는 바꾸지 않았다(이름·description·카탈로그 불변).

## **코드 냄새 방지 2단계 — preset Complexity Gate + 구현·리뷰·리팩토링 연결** (2026-11-23, `devoks-sdlc` `3.26.0 → 3.27.0`, `devoks-core` 2.11.0 — 1단계와 같은 미배포 릴리스에 포함)
- 배경: 1단계에서 생성 원칙([Code Smells])과 리뷰 신호표를 만들었다. 하지만 기계로 막는 장치가 없었고, 구현·리뷰·리팩토링 절차가 그 기준을 실제로 부르지 않았다. 리팩토링 스킬의 "1000자 초과 분할"은 줄 단위 Code Size와 어긋난 오기였다.
- 반영:
  - devoks-core: preset 6종에 Coding Style "Complexity Gate" 절과 Project Decisions `Complexity Gate` 슬롯을 추가했다. 상세는 `plugins/devoks-core/CHANGELOG.md` 2.11.0.
  - `code-implementer`: 6단계 리턴 직전 diff 훑기에 [Code Smells] 점검을 추가했다. lint가 잡는 항목은 lint 결과를 따르고, 고치면 Task 범위를 넘는 경우는 인계 노트에 남긴다.
  - `code-review` 2.4.0: `review-execution.md` §3에 "코드 냄새 판정"을 추가했다(신호표 기준, Lean 유형과 겹치는 냄새는 Lean으로만 기재, lint 위반은 §2로 대신).
  - `code-refactoring` 1.3.0: 현황 점검에 [Code Smells]·신호표를 추가하고, 계획을 "냄새 → 리팩터링 기법"으로 쓰게 했다. 우선순위 Medium에 코드 냄새를 넣었다(신호표 기본 심각도가 High면 High).
  - `code-refactoring` 1.3.0 (같은 날 후속): `refactoring-execution.md`를 **절차만 두는 문서**로 정리했다. 이 문서는 초기 구성(`e5a0f5c`, 2026-06-15) 때부터 convention 수준의 기준을 직접 적고 있었다. 코드 크기 "500자/1000자"는 같은 커밋 preset의 `500 lines/1000 lines`를 옮기다 생긴 오기였다. 네이밍 "3단어", 주석 3종(`[WHY]`·Provider Header), `createDebugger`·Feature/Provider·`require*OrThrow`는 react-web 계열 패턴인데 Python·Android·iOS 프로젝트에도 그대로 지시되고 있었다. 계층 순서(Business→IO→Config)는 근거 문서가 없었다. sdlc에서 기준 값을 다시 적은 곳은 이 문서뿐이었다. 리뷰 쪽은 이미 참조형이었다. 정리 내용: §2는 기준 문서 표(agent-principles / project-convention / code-review / CLAUDE.md)로 바꾸고, 우선순위 표는 등급 틀만 남겼다("convention Code Size 상한 초과"처럼 참조로). §4 주석 상세와 Rules의 크기·네이밍·주석·계층 규칙은 삭제했다. "분할은 책임 기준으로" 1항목을 추가하고, 실행 예시는 스택 중립으로 바꿨다. SKILL 체크리스트와 `goal` 예시도 맞췄다. `review-execution.md`의 "약 1000줄 초과"는 diff 크기(PR 분할 권고) 기준이라 그대로 두었다.
- 검증: `claude plugin validate --strict`(core·sdlc). 변경 SKILL frontmatter `ruby -ryaml` 파싱. lint 규칙명·기본값은 Context7 공식 문서로 확인했다 — Biome(`useMaxParams` 4·`noExcessiveCognitiveComplexity` 15·`noExcessiveLinesPerFunction`·`style/noParameterAssign`·`useExhaustiveSwitchCases` nursery·suppression 문법), Ruff(`max-args` 5·`max-complexity` 10·`max-statements` 50), detekt(`LongParameterList` 5·`CognitiveComplexMethod` 15 기본 비활성), SwiftLint(`function_body_length` 50/100·`cyclomatic_complexity` 10/20·`function_parameter_count` 5/8). ESLint core·typescript-eslint·sonarjs 규칙명은 별도 조회하지 않았다(널리 쓰이는 안정 규칙명).
- 의도적 미반영: 실제 프로젝트에서 게이트 오탐률·[Code Smells] 생성 억제 효과는 측정하지 않았다(설치 프로젝트에서 써 보며 확인). 테스트는 냄새를 잡지 못해 가드레일에서 제외했다(리팩토링 안전망 역할만). `code-reviewer` 에이전트 본문은 `review-execution.md`를 읽는 구조라 바꾸지 않았다. description·트리거가 바뀌지 않아 스킬 동적 eval은 실행하지 않았다(권장 항목). README·README.ko·marketplace는 바꾸지 않았다.

## **코드 냄새(code smell) 방지 1단계 — 생성 원칙 [Code Smells] + 리뷰 신호표** (2026-11-23, `devoks-core` `2.10.3 → 2.11.0`)
- 배경: Fowler 『리팩터링』 2판 3장의 냄새 24종을 하네스와 대조했다. 11종은 기존 규칙이 이미 다룬다. DRY/Lean `merge`, YAGNI/Lean `yagni`·`inline`, Code Size/Lean `split`, [Structure], Comment Rules가 그것이다. 중복 코드는 겉모양이 아니라 지식 단위로 판정한다는 기존 결정을 유지한다. 4종은 제외했다. 반복문은 취향 문제이고, 데이터 클래스는 DTO·스키마 패턴과 충돌하며, 상속 포기와 메시지 체인은 프레임워크 상속·DTO 조회 오탐이 크다. 나머지 9종(이름·매개변수·데이터 뭉치·기본형 집착·임시 필드·반복 switch·전역/가변 데이터·기능 편애)은 생성 규칙도 리뷰 기준도 없었다. 리뷰의 "Code smells가 있는가?"는 기준 없는 한 줄이었다.
- 반영: devoks-core 2.11.0. `agent-principles.md`에 [Code Smells] 6개 원칙을 추가했다(항상 로드되는 생성 규칙). 절 이름은 출처(Fowler "Bad Smells in Code")에 맞춰 Code Smells로 정했다. "design smell"은 다른 분류 체계(Suryanarayana 등)를 가리키는 용어라 혼동될 수 있다. `refs/code-review.md` §5에 Code Smells 신호표 7행과 오탐 가드를 추가했다. 불변성을 agent-principles로 옮기면서 `engineering-principles.md`에 참조를 남겼다. 상세는 `plugins/devoks-core/CHANGELOG.md` 2.11.0.
- 검증: `claude plugin validate ./plugins/devoks-core --strict`.
- 의도적 미반영: 2단계(preset 복잡도 lint 게이트 슬롯, code-implementer·review-execution·code-refactoring 연결)는 바로 위 항목에서 같은 날 반영했다. 복제 탐지 도구(jscpd)는 지식 단위 DRY와 판정 기준이 달라 게이트로 두지 않는다. README·README.ko·marketplace는 바꾸지 않았다(이름·description·카탈로그 불변).

## **하이파이 → 명세 이관 누락 방지 + 역문서화 모드 폐지(일반 작성 입력 규칙으로 흡수) — 문서가 SSOT, 프레임은 시각 참고** (2026-11-20, `devoks-sdlc` `3.25.0 → 3.26.0`, `devoks-core` `2.10.2 → 2.10.3`)
- 배경: careerstack 개선 요청 9번(7·8번의 상류 문제). F-4 랜딩·미리보기가 `wireframes.pen` 하이파이(스택 카드·큰 % 숫자·4경로 압축 목록·앰버 잠금 카드)와 다르게 구현됐다(경로마다 큰 카드 4장). 원인은 셋이다. ① WIREFRAMES 역문서화가 하이파이를 "대조 대상 아님, VISUAL 역문서화는 후속"으로 넘겼고, 그 후속을 맡은 작업이 없었다. ② frd-author 착수 점검 ③(강조 화면 하이파이)이 "권장·막지 않음"이라 기록 없이 지나갔다. FRD는 하이파이를 §6.3에 경로로만 걸었고 시각 QA는 담당 없이 §10 "후속"으로 미뤘다. ③ 그래서 구현은 lo-fi 문장과 토큰만으로 화면을 조립했다.
- 반영:
  - `feature-workflow-runner` 1.15.0: `traceability.md`에 "미룬 일의 담당 ID" 절을 추가했다(SSOT). 미룬 일은 같은 줄에 `TASK-n`·`F-n`·`B-n`을 적고, 맡을 항목이 없으면 "FEATURES 등재 필요"로 보고한다. Non-goals·확장 지점은 대상이 아니고, `grep -nE '후속|추후'`로 자체 점검한다. FRD 템플릿 §4.1에 "하이파이 구성" 칸을 추가했다.
  - `product-design-author` 1.5.0: 역문서화에서 하이파이 프레임을 만나면 같은 실행에서 `phase=visual` 역문서화까지 한다(4단계 신설). 미루면 해당 W-n을 "강조"로 두고, §7에 담당 F-n이 붙은 `WQ-n 하이파이 미문서화`를 남긴다. 그래야 frd-author ③이 그 F-n에서 잡는다. VISUAL 템플릿 §6에 "구성(lo-fi 대비 달라진 배치·강조·묶음)" 열을 추가하고, design-guide §9·visual-guide §9·완료 기준에 반영했다.
  - `feature-frd-author` 1.12.0: ③ 미충족(강조 W-n 하이파이 없음, 또는 하이파이 프레임은 있는데 VISUAL §6 구성 기록 없음)이면 HITL은 "디자인 먼저 / 이대로 진행 — 사유"를 받아 §10에 남기고, 비-HITL은 완료 보고 첫머리 blocker로 올린다. 절차 5: 강조 W-n에 하이파이가 있으면 구성을 §4.1 "하이파이 구성"과 AC로 옮긴다(§6.3 경로만으로는 부족). 완료 기준에 두 항목을 추가했다.
  - `feature-plan-author` 1.9.0: 완료 기준에 "담당 ID 없는 `후속`·`추후` 표기 0건"을 추가했다.
  - **역문서화 모드 폐지(같은 날 후속 결정, 같은 릴리스에 포함)**
    - 판단 근거: 하네스의 정상 순서는 문서가 먼저다(WIREFRAMES 작성 → 작도, 비주얼은 결정 → 시안 → 하이파이 → VISUAL을 한 실행에서 끝낸다). 역문서화는 디자인이 먼저 있는 프로젝트만을 위한 예외 경로였다. 그런데 요청 7·8·9번이 모두 이 경로의 매핑 누락(앱 셸·하이파이)에서 나왔고, 그때마다 규칙을 덧대 왔다. 선택지는 완전 제거·축소 흡수·현행 유지 셋이었고, 사용자가 축소 흡수를 골랐다. 완전 제거는 디자이너가 먼저 작업한 프로젝트의 입구를 없애고 시안을 다시 그리게 만든다.
    - `product-design-author`: "역문서화 모드" 절을 "기존 디자인이 있을 때 — 초안 재료로 읽기"(일반 절차의 입력 규칙)로 바꿨다. 원칙 "문서가 SSOT, 프레임은 시각 참고"를 명시했다. 앱 셸·하이파이마다 덧댄 규칙은 **프레임 커버리지 점검**(모든 최상위 프레임을 W-n·상태·W-0·VISUAL §6·제외(사유) 중 하나에 배정, 미배정 0) 하나로 묶었다. description 트리거는 "기존 디자인을 WIREFRAMES로 역문서화"에서 "기존 디자인으로 WIREFRAMES 만들기"로 바꿨다. design-guide §9·tool-pencil §6·§7·evals 8번도 같이 고쳤다.
    - `feature-frd-author`: 착수 점검 ①·③의 안내 문구에서 역문서화 표현을 걷어냈다. `code-implementer`: "문서가 SSOT" 원칙에 "프레임은 시각 참고 — 무엇을 만들지는 FRD·W-n·VISUAL §6 문장이 정한다"를 덧붙였다.
    - devoks-core 2.10.3: `setup-preset-manage`의 안내 문구를 바꿨다(상세는 `plugins/devoks-core/CHANGELOG.md`).
- 검증: `claude plugin validate --strict`(sdlc·core) 통과. 변경 SKILL·agent frontmatter를 `ruby -ryaml`로 파싱했고, evals.json도 JSON으로 파싱했다. `plugins/`·README·docs에서 "역문서화"가 CHANGELOG 이력 외에는 0건임을 grep으로 확인했다. 동적 eval은 실행하지 않았다(트리거 문구만 소폭 바뀐 권장 항목).
- 의도적 미반영: ③을 비-HITL에서도 하드 차단하는 안은 채택하지 않았다. 유지보수·시안 없는 기능까지 멈추게 되므로 blocker 보고로 대신했다. 기존 디자인 읽기와 VISUAL 동시 작성은 Pencil MCP와 열린 `.pen`이 필요해 헤드리스로 실행 검증하지 못했다. README·README.ko·marketplace는 바꾸지 않았다(이름·description·카탈로그 불변). careerstack의 F-4 하이파이 정렬 PR은 그 프로젝트 몫이다.

## **careerstack F-4 회고 8건 반영 — 앱 셸 W-0·디자인 소스 열람·디자인 대조·지연 예산·E2E 격리·code-implementer 금지 항목** (2026-11-20, `devoks-sdlc` `3.24.0 → 3.25.0`, `devoks-core` `2.10.1 → 2.10.2`)
- 배경: careerstack 세션이 F-4(진단 → 미리보기) 설계·구현 중 드러난 하네스 허점 6건을 보내왔다. ① 전역 헤더·내비·푸터(앱 셸)가 `.pen`에는 그려져 있었는데 WIREFRAMES 역문서화·FEATURES·TRD 기반 작업 어디에도 없었다. 화면(W-n)도, 디자인 시스템 컴포넌트도, F-n도 아니어서 세 기준 모두에 걸리지 않았고, 화면을 다 만든 뒤에야 사용자가 발견했다. ② code-implementer가 하루에 사고 3건을 냈다. 디렉터리 전체에 `biome check --write`를 돌려 무관한 파일 56개를 바꿨고, `rm -i` 별칭에 걸려 멈췄고, 대화형 마이그레이션 생성기가 멈추자 파일명을 미래 시각으로 지어냈다. 원복이 분류기에 막히자 메인 루프에 대신 실행을 요청하기도 했다. ③ LLM 호출 실측(31초)에 재시도를 더하면 Vercel `maxDuration` 60초를 넘는다는 사실이 구현 중에야 드러났다. ④ Next.js segment config에 상수를 import할 수 없다. ⑤ 평가 결과 JSON을 저장소에 써서 format 검사가 깨졌다. ⑥ IP rate limit 도입 후 E2E 컨텍스트들이 같은 키를 나눠 써서 한도에 걸렸다.
- 반영:
  - `product-design-author` 1.4.0: WIREFRAMES 템플릿 §2에 필수 행 `W-0 공통 레이아웃(앱 셸)`, §4에 명세 블록(변형 기본/몰입/셸 없음 · 전역 헤더 · 푸터 · 로그인 상태 표시)을 추가했다. 셸이 없는 제품도 "셸 없음 — 이유"로 남긴다. design-guide §3 규칙, §7 자체 점검("모든 W-n이 셸 변형에 속하는가"), §8 갱신 모드(기존 문서에 W-0 추가 제안), §9 역문서화(반복 영역을 W-0으로 추출)를 넣고, SKILL 역문서화 2단계 범위 제안에도 넣었다.
  - `product-trd-author` 1.7.0: trd-guide §6 기반 작업 기준에 앱 셸을 추가했다(화면 둘 이상이면 별도 B-n, 관련 문서 W-0, 디자인 시스템 B-n Out of scope에 경계 표시). §7에 외부 호출 지연 예산 점검 항목을 추가했다.
  - `feature-frd-author` 1.11.0: 절차 4와 완료 기준에 지연 예산(`p95 × (1 + 재시도) + 처리 ≤ 실행 한도`)을 넣었다. 넘거나 측정 전이면 데드라인·재시도 조건을 CTR로 두고, 측정 Task를 메모한다.
  - `feature-plan-author` 1.8.0: 절차 3에 "함께 두는 Task"를 추가했다. ⑴ 실측 전 지연 가정이 있으면 앞쪽에 측정 Task. ⑵ 클라이언트 식별 키로 상태를 공유하는 기능(rate limit·쿼터)이면 E2E fixture 격리 Task.
  - `code-implementer` 금지 사항 5개: 포맷·자동 수정은 바꾼 파일만 · 임시/평가 산출물은 저장소 밖 + `command rm -f` · 대화형 명령 금지(`< /dev/null`), 시각 기반 파일명은 `date`로 생성 · 자기가 띄운 PID만 종료 · 막힌 명령은 대리 실행 요청 대신 blocked.
  - devoks-core: nextjs preset Pitfall 1행. 상세는 `plugins/devoks-core/CHANGELOG.md` 2.10.2.
  - (추가 요청 7·8 — 앱 셸 누락의 근본 원인 ③ "구현·검증이 디자인 파일을 못 봄")
    - `code-implementer`: tools에 `mcp__pencil__*`를 추가하고, "Figma 디자인이 걸린 태스크"를 "디자인 소스가 걸린 태스크"(Figma / Pencil)로 일반화했다. Pencil 절은 `get_app_state`로 열린 파일 확인 → `read_skill` → `execute` 읽기 전용(W-n PC·모바일 변형 + W-0 셸 프레임) 순서다. 열람할 수 없으면 blocked. 문서가 SSOT이고, 프레임에는 있는데 명세에 없는 요소는 범위 밖이면 "명세 누락 후보"로 보고한다.
    - `feature-workflow-runner` 1.14.0: `task-delegation.md` 입력 계약에 `design`(화면 Task이고 디자인 파일이 있으면 필수 — 경로와 프레임 이름만 넘기고 바이트는 에이전트가 읽는다)을 추가했다. `post-implementation-checklist.md` 4번은 "UI 시각 품질 확인 · 디자인 대조"로 바꿨다. W-n 화면 기능이면 권장 기본값이고, 미루면 PLAN §1에 사유와 담당 Task를 남긴다. Pencil 소스는 스크린샷을 나란히 놓고 육안으로 대조한다.
    - `feature-plan-author`: "함께 두는 Task" ⑶ — 화면 기능이면 DoD에 디자인 대조를 넣고 Task 설명에 프레임 이름을 적는다. `feature-frd-author`: 절차 5에서 디자인 파일을 열람할 수 있으면 프레임에는 있는데 W-n 명세에 없는 요소를 AC 후보나 "WIREFRAMES 갱신 검토"로 보고한다.
    - `docs/mcp-setup-guide.md`: Pencil MCP 의존 행에 `code-implementer`를 추가했다.
- 검증: `claude plugin validate --strict`(sdlc·core) 통과. 변경 SKILL 5개와 agent의 frontmatter를 `ruby -ryaml`로 파싱했다(`argument-hint` String 유지). Next.js segment config의 정적 분석 요건은 Context7(공식 문서·TS 플러그인 `config.ts`)로 확인했다. description·트리거는 바뀌지 않아 스킬 품질 동적 eval은 실행하지 않았다(권장 항목).
- 의도적 미반영(7·8): `browser-visual-diff`의 Pencil 소스 지원(8-b)은 기능 확장이고 라이브 검증이 필요해 ROADMAP "UI 작업 분리 검토"의 하위 작업으로 등록했다. Polish 단계 분리 결정도 그 항목에 미결로 남겼다. Pencil 읽기 절차는 Pencil MCP와 열린 `.pen`이 필요해 이번에 헤드리스로 실행 검증하지 못했다.
- 의도적 미반영: ⑤의 "eval 스킬" 쪽은 반영하지 않았다. 하네스에 eval 스킬이 없고(2026-10-21 eval 체계 폐기) code-implementer 지침에만 넣었다. 금지 항목은 사용자 환경 사례(`rm -i` 별칭, `next-server`)를 일반화했고, test-writer에는 아직 적용하지 않았다(사고 보고 없음). careerstack 쪽 문서(W-0·B-10)는 그 세션이 이미 처리했다. README·README.ko·marketplace는 바꾸지 않았다(이름·description·카탈로그 불변).

## **setup-project-convention 대상 루트 고정 + 홈 디렉토리 가드** (2026-11-19, `devoks-core` `2.10.0 → 2.10.1`)
- 배경: 점검해 보니 `~/.claude/refs/`에 `code-review`·`engineering-principles`·`git-convention`·`workflow.md` 4개(mtime 2026-07-08)가 있었다. git 이력의 과거 refs 버전과 바이트 단위로 같았다. 원인은 레거시 `sync-context.sh`(2026-06-16 ~ 07-09, `1ac291e`에서 폐기)였다. 대상이 `${CLAUDE_PROJECT_DIR:-.}/.claude`라서 홈에서 연 세션이 user scope에 사본을 썼다. 현재 setup 커맨드·preset-manage·훅은 홈에 쓰지 않는다. 다만 커맨드가 `.claude/...` 상대 경로만 적고 루트를 정하지 않아 같은 사고가 날 수 있었다.
- 반영: `setup-project-convention`에 0단계 "대상 루트 확정"(훅과 같은 `${CLAUDE_PROJECT_DIR:-$PWD}` 기준, `$HOME`이거나 프로젝트 시그널이 없으면 중단·확인)과 Rules "`~/.claude/`에 쓰지 않음"을 추가했다. `setup-preset-manage` 1단계에도 같은 가드를 넣었다. provenance가 없을 때 타는 "스냅샷 없는 프로젝트" 경로가 사본을 갱신하고 provenance를 만들기 때문에, 홈에서 실행하면 잔재를 갱신 대상으로 잡을 수 있었다. 로컬 잔재 4개와 빈 `~/.claude/rules/`는 삭제했다(전역 `CLAUDE.md`·`settings.json`에서 참조 없음 확인).
- 검증: `claude plugin validate ./plugins/devoks-core --strict` 통과. preset-manage SKILL frontmatter는 바꾸지 않았다(description·트리거 불변 → 스킬 품질 8축 비대상).
- 의도적 미반영: README·README.ko·marketplace는 바꾸지 않았다(커맨드·스킬 이름·description·카탈로그 불변). 훅 `check-setup-state.sh`는 읽기만 하므로 그대로 두었다.

## **ADR 대상 판정을 세 관문(AND)으로 좁히고 분량·형식 가드레일 추가** (2026-11-19, `devoks-sdlc` `3.23.0 → 3.24.0`, `devoks-core` `2.9.0 → 2.10.0`)
- 배경: careerstack `docs/decisions/`에 ADR 32개가 쌓였다. 그중 ADR-001~027은 TRD §12 결정 표를 기계적으로 옮긴 것이다. 언어(TypeScript)·Storybook 미사용 같은 항목이 하나씩 ADR이 됐고, Rationale은 "사용자 결정. 유지 비용 절감" 한 줄, 대안 표 기각 이유는 "Rationale 참고", Consequences는 "이전 기록에 별도 항목 없음"이었다. 브랜드 모티프(ADR-022)·와이어프레임 단계(ADR-020)·비주얼 단계(ADR-021)처럼 아키텍처가 아닌 결정도 들어갔다. 반대로 ADR-030은 118줄이었는데 폴더 표·import 제한·rename 범위처럼 convention과 PR이 담을 내용이 대부분이었다. 하네스 쪽 원인은 셋이다. ① `adr-guide` §1이 4개 신호 중 **하나 이상**이면 ADR로 판정했다(대안 비교 하나만으로 통과). ② `product-trd-author`가 "주요 판단은 **판단마다** ADR 파일"로 지시했다. ③ `product-design-author` 가이드가 "모티프·에셋·모션 정책은 ADR"로 라우팅했다. 템플릿은 모든 칸을 요구해 빈 칸 메우기 문구를 유도했다.
- 반영:
  - `adr-guide.md`(feature-workflow-runner 1.13.0) 재작성: §1 세 관문 **모두 통과**(A 아키텍처 범위 · B 되돌리기 비용 · C 이유가 코드·커밋·PR에 없음)와 판정 질문 하나. §1-1 묶음 단위(스택 기준선은 TRD §2 표, 함께 되돌려야 하는 선택만 한 ADR로 묶음). §1-2 회색 지대에 "디자인이 기술 구조를 고정할 때"를 추가. §1-3 "ADR이 아닌 것 → 기록 위치" 표. §3 분량(본문 40줄 안팎은 점검 신호)·섹션별 분량·쓰지 않는 것(구현 경위·파일 목록·실행 규칙 전문·빈 칸 메우기 문구)·"사용자 결정"만 쓰지 않기. §4 제안에 관문 판정 근거 한 줄. 관문 미통과 결정을 사용자가 명시 요청하면 따르고 알린다. §5 기존 과다 ADR 정리 절차(요청 시에만, 삭제 대신 `deprecated`+이관 위치). §6 TRD 행 "판단마다" 삭제, design-author는 ADR을 만들지 않음. §7 실사례 안티패턴 표.
  - `ADR.template.md`: 채택안 행·"좋아지는 것" 칸을 지웠다(Rationale과 중복). 섹션별 분량 안내와 관문 확인 주석을 넣었다. 섹션 제목은 유지해 기존 ADR과 구조 호환.
  - `product-trd-author` 1.6.0: 모든 판단은 절 표가 기본 기록이고 관문 통과분만 ADR. 템플릿 §12 안내·가이드 §4·§7·§8을 맞췄다. evals 1번에 "스택 행마다 쪼개지 않음·빈 칸 메우기 없음·비주얼/도구 ADR 없음" assertion을 추가했다.
  - `product-design-author` 1.3.1: design-guide 문서 경계·visual-guide §8·VISUAL 템플릿 §8·SKILL 5단계에서 "비주얼 ADR"을 "TRD §2.1 행(디자인 도구·에셋 형식·모션 구현 수단)"으로 바꿨다. 비주얼 결정 자체는 VISUAL.md VD-n이 소유한다. evals 6번 기대값을 맞췄다.
  - `design-spec.md`: DSN의 ADR 승격 조건을 세 관문으로 맞췄다.
  - devoks-core: `agent-principles` 규칙 20. 상세는 `plugins/devoks-core/CHANGELOG.md` 2.10.0.
- 검증: `claude plugin validate --strict`(sdlc·core) 통과. 변경 SKILL 3개 frontmatter를 `ruby -ryaml`로 파싱했고(`argument-hint` String 유지), ADR 템플릿 frontmatter와 evals.json 2개 파싱도 통과했다. 앵커링 없는 서브에이전트에게 새 adr-guide만 주고 careerstack ADR 32개를 판정시켰다. 결과는 실질 유지 9건(001·003·008·014·024·025·028·030·032), 경계선 4건, 나머지는 묶음 또는 다른 문서로 이관이었다. 사용자가 지목한 022(브랜드 모티프)·014류 쪼개기·018(Storybook)·020/021(프로세스)·016(알림 채널)이 모두 의도대로 탈락하거나 묶였다. 판정이 갈린 지점 6개와 판정할 수 없던 지점 5개를 받아 가이드에 반영했다. 반영 내용은 B 평가 시점·평가 대상(실행 후 비용, 경계 구조 자체), C의 "구체적 제약" 요건, 언어·런타임 단독 ADR 금지, 묶음 판정 기준("독립적으로 되돌릴 수 있는가"), §1-2 예시 교체(대비 테스트 → 토큰 생성 파이프라인), §1-3 행 4개 추가(테스트·데이터 보존·계측·설정값), 골자와 실행 규칙의 구분, §5 분할·형식 미달·superseded 처리다. `claude --plugin-dir` 헤드리스 TRD 생성 eval은 실행하지 않았다(트리거 조건 불변 — 권장 항목).
- 의도적 미반영: careerstack의 기존 ADR 정리는 하지 않았다(대상 프로젝트 작업 — §5 정리 절차로 사용자 요청 시 진행). README·README.ko·marketplace는 바꾸지 않았다(스킬 이름·description·카탈로그 불변). `code-refactoring`·`feature-plan-executor`의 ADR 언급은 adr-guide를 가리키기만 해 그대로 두었다.

## **FEATURES.md 구역 레이블·작업 순서·상태 이모지 + feature 스킬의 백로그 상태 동기화** (2026-11-18, `devoks-sdlc` `3.22.0 → 3.23.0`)
- 배경: FEATURES 템플릿은 `backlog → frd → plan → in-progress → done` 상태를 정의했지만, FEATURES.md를 쓰는 스킬은 `product-prd-author`(F-n 생성·dropped)와 `product-trd-author`(B-n)뿐이었다. 그래서 FRD·PLAN을 쓰거나 구현을 시작·완료해도 상태 열이 `backlog`에 머물렀다. `post-implementation-checklist`의 "MVP 전부 done" 판정과 prd/trd/design 갱신 모드의 "상태 `frd` 이후 = 재검토 필요" 판정이 이 열을 읽는데, 그 값이 갱신되지 않고 있었다. 템플릿에서도 상태 설명이 표 위 인용 한 줄뿐이었고, F-n 표·기반 표·시드에 구역 레이블이 없었으며, 순차·병렬 작업 순서를 볼 곳이 없었다. 기반 구역 위치가 산출물마다 달라지던 ROADMAP 항목도 같은 원인이었다.
- 반영:
  - `FEATURES.template.md`: 상태 범례 표를 추가했다(이모지 📋📝🗂️🚧✅🚫, 의미, 바꾸는 스킬·시점, 칸 소유). 구역은 §1 사용자 기능 단위(F-n) / §2 공통 기반 작업 단위(B-n, `의존` 열 추가) / §3 작업 순서 / §4 기능 단위 상세(FRD 시드, `### F-n`·`### B-n`)로 나눴다. §3은 의존 열에서 계산한 보기로, 같은 단계는 `∥` 동시 진행, 다음 단계는 시작 조건 항목이 모두 done일 때 시작한다. 같은 공유 엔티티를 고치는 항목에는 `충돌 주의`를 단다. 시드의 "관련 문서"는 `FEATURES.md F-n`이다.
  - 동기화 키: FRD frontmatter에 `feature: <FEATURES.md 경로>#F-n|B-n`을 추가했다. `progress-tracking.md`에 "제품 백로그 상태 동기화" 절을 추가했다(시점별 전환, 그 행의 상태·FRD 칸만 수정, 앞으로만 진행, dropped는 수정하지 않고 보고, 키가 없으면 건너뛰고 보고, 구형식은 표기 유지).
  - `feature-frd-author` 1.10.0(시드 입력 시 `feature:` 기입 + `📝 frd` + FRD 경로), `feature-plan-author` 1.7.0(`🗂️ plan`), `feature-plan-executor` 1.9.0·`feature-workflow-runner` 1.12.0(`🚧 in-progress`·`✅ done`).
  - `product-prd-author` 1.2.0: §1/§3/§4 작성, 의존 변경 시 §3 재계산, 상태 열은 되돌리지 않음, 구형식은 요청 시에만 새 구조로 이전. `product-trd-author` 1.5.0: 기반 구역 = §2 표 + §4 B-n 시드, B-n을 기다리는 F-n의 의존 열에 B-n 기입(칸 소유 예외로 명시), §3 재계산.
- 결정: 사용자 예시의 `FR`/`MR` 접두어는 채택하지 않고 `F-n`/`B-n` ID를 유지했다. 레이블만 바꿨다. `FR-n`은 PRD 기능 요구 ID와 겹치고, `B-n`은 TRD §10·design·frd 스킬 전반에서 쓰이기 때문이다.
- 검증: `claude plugin validate ./plugins/devoks-sdlc --strict` 통과. 변경 SKILL 6개 frontmatter를 `ruby -ryaml`로 파싱했다(`argument-hint` String 유지).
- 의도적 미반영: README·README.ko·marketplace는 바꾸지 않았다(스킬 이름·description·카탈로그 불변). evals 고정 입력(`evals/files/*/FEATURES.md`)은 구형식 그대로 두었다 — 구형식 호환 경로를 검증하는 입력이기 때문이다. 동적 eval 실행은 하지 않았다(트리거 조건 불변).

## **스킬 frontmatter `name` 전수 명시 (= 디렉토리명)** (2026-11-18, `devoks-browser` `2.0.2 → 2.0.3`, `devoks-rn` `1.1.3 → 1.1.4`, `devoks-sdlc` `3.22.0`(같은 미배포 버전에 포함))
- 배경: 스킬 18개(browser 2·rn 1·sdlc 15)에 `name`이 없었다. 컨벤션은 "`name` 필수"인데 `validate --strict`는 SKILL frontmatter를 보지 않아 잡지 못했다. Claude Code는 `name`을 생략하면 디렉토리명을 쓰므로 동작에는 문제가 없었다(공식 문서 Skills › Frontmatter reference: "Defaults to the directory name").
- 결정(사용자, 2026-11-18): 커맨드는 `/<plugin>:<skill-dir>` 형식을 유지한다. 자동완성으로 접근하기 쉽고 다른 스킬과 구분되기 때문이다. 그래서 `name`은 디렉토리명과 같게 명시한다. command는 `name`을 지원하지 않아(공식 문서) 파일명이 커맨드 이름인 기존 관행을 유지한다.
- 반영: 18개 SKILL.md에 `name: <디렉토리명>`을 추가했다. 컨벤션 Frontmatter 규칙에 "디렉토리명과 동일" 규칙과 command의 `name` 미지원을 적었다. `docs/plugin-management.md` §4에 `name` 절과 전수 확인 스크립트를 넣었다.
- 검증: 전체 스킬 `name == 디렉토리명` 전수 파싱 통과(기존 `name`이 있던 스킬도 불일치 0). `validate --strict`(browser·rn·sdlc) 통과.

## **기존 디자인 역문서화 모드 + 디자인 파일 경로 규칙 + 착수 점검 분기 + 제품 문서 이관 안내** (2026-11-17, `devoks-sdlc` `3.21.0 → 3.22.0`, `devoks-core` `2.8.0 → 2.9.0`)
- 배경: careerstack(career-guide-init 세션) 사후 분석이다. F-4 FRD의 착수 점검에서 WIREFRAMES.md가 없다고 나왔다. 화면은 2026-11-02에 Pencil(`docs/design/wireframes.pen`)로 먼저 그렸고, 같은 날 도입된 `product-design-author`를 한 번도 거치지 않았다. `.pen`은 Pencil MCP·HITL 전용이라 에이전트·CI가 화면 근거를 못 읽고, FRD가 W-n을 인용할 수 없으며, 디자인 이후 결정을 기록할 곳이 없었다. 하네스 쪽 원인은 네 가지다. ① 디자인 → 문서 방향 절차가 없었다(`tool-pencil.md` §6은 역방향 수정을 금지만 함). ② 착수 점검이 "디자인 먼저"만 안내해 처음부터 다시 그리는 것처럼 읽혔다. ③ 새 제품 문서 단계를 진행 중 프로젝트에 알릴 경로가 없었다. ④ `<out>/design/` 고정이라 `out=docs/design`이면 경로가 이중으로 생기고, 기존 경로를 따를 규칙이 없었다.
- 결정(사용자, 2026-11-17): 제안 1·2·4는 반영한다. 3은 SessionStart 훅 대신 `setup-preset-manage` 일괄 점검의 1줄 안내로 줄인다 — "화면이 있는 제품인가"를 훅이 Bash로 판정하면 오탐 위험이 있다.
- 반영:
  - devoks-sdlc:
    - `product-design-author` 1.3.0: 역문서화 모드를 추가했다(문서 없음 + 디자인 파일에 프레임 있음). 캔버스를 1회 읽어 프레임 → W-n 매핑 초안을 만들고 한 메시지로 확인받는다. 이름 변경은 선택이고 기본은 매핑만 한다. 끝나면 문서가 SSOT다. visual 역문서화도 넣었다. 가이드 §9에 매핑·추적성(PRD 근거 없음은 `미확정`)·차수(그린 화면과 미작도 화면을 한 문서에서 한 실행으로)·디자인 이후 결정·금지 사항, `tool-pencil.md` §7에 읽기 절차와 §6 예외를 적었다. 디자인 파일 경로 규칙을 추가했다(기존 `design_file` → 저장소에 이미 있는 파일 → 기본값, `<out>` 이름이 `design`이면 한 번 더 붙이지 않음, 문서 기준 상대 경로). 템플릿 주석과 evals 8번(비-HITL 역문서화 보류·경로 유지)도 추가했다.
    - `feature-frd-author` 1.9.0: 착수 점검에서 WIREFRAMES.md가 없으면 디자인 파일(`*.pen`·Figma 링크)도 확인한다. 있으면 "디자인 먼저" 대신 "기존 디자인 역문서화"를 안내한다.
  - devoks-core: `setup-preset-manage` 제품 문서 이관 안내. 상세는 `plugins/devoks-core/CHANGELOG.md` 2.9.0.
- 검증: `claude plugin validate --strict`(core·sdlc) 통과. 변경 SKILL frontmatter를 `ruby -ryaml`로 파싱했고(`argument-hint` 문자열 유지) evals.json 파싱도 통과했다. evals 8번은 빈 스크래치 저장소에서 `claude --plugin-dir` 헤드리스로 실행해 assertion 4개를 모두 충족했다(역문서화로 판별 → 비-HITL이라 캔버스를 읽지 않고 멈춤 → WIREFRAMES.md 미생성 → `.pen` 미열람, 기존 `docs/design/` 경로 유지). 역문서화의 HITL 경로(Pencil로 실제 프레임 읽기)는 라이브로 검증하지 않았다 — 같은 날 careerstack이 수동으로 역문서화한 결과(b278a97, W-1~W-18 대조 불일치 0)가 절차의 근거다.
- 의도적 미반영: SessionStart 훅 감지(제안 3 원문)는 오탐 위험 때문에 넣지 않았다. README·README.ko·marketplace는 바꾸지 않았다(스킬 이름·description 범위·카탈로그 불변, 모드 추가만).

## **프레임워크 확정 시 앱 내부 아키텍처 단계(TRD §3.1) + setup "현행 vs 목표" 비교 + `nextjs` preset** (2026-11-17, `devoks-core` `2.7.1 → 2.8.0`, `devoks-sdlc` `3.20.0 → 3.21.0`)
- 배경: careerstack(career-guide-init 세션)의 제안이다. 2026-11-12 `setup-preset-manage`로 S1~S8을 채울 때 7단계가 코드베이스 실측을 1차 입력으로 삼아, 당시 구조가 그대로 규칙이 됐다. 그 구조에는 `src/server/`에 인프라와 도메인이 섞인 문제, 진입점 5곳이 DB에 직접 붙어 리소스 인가가 흩어진 문제(IDOR 위험)가 있었다. 이 문제는 Next.js 공식 권장(DAL·BFF·인증)을 검토하고 나서야 드러났고, ADR-030으로 리팩토링했다. 원인은 두 가지다. ① 프레임워크를 확정한 직후 앱 내부 구조(디렉터리 맵·계층·진입점별 데이터 접근)를 정하는 단계가 없었다. ② App Router 구조 결정이 react-web의 "SSR Variant" 몇 줄뿐이라 로컬 커스터마이징으로만 존재했다.
- 결정(사용자, 2026-11-17): A는 새 스킬 없이 TRD 확장 + setup 비교 단계로, B는 별도 `nextjs` preset으로 간다. 후속 검토에서 그린필드 순서도 정했다. setup-project-convention은 TRD 직후·첫 FRD/PLAN 전에 둔다 — 스택이 정해져야 고를 preset이 있고, PLAN `file:`과 구현이 구조 슬롯을 읽기 때문이다. "base만 먼저 적용" 모드 신설은 기각했다(PRD·TRD 단계는 base rules에 의존하지 않고, 커맨드·훅 판정 변경 비용만 든다). careerstack 이름(`services/`·`defineApiRoute` 등)은 규칙으로 쓰지 않는다 — 공식 권장만 원칙으로 두고 구체값은 슬롯이 정한다.
- 반영:
  - devoks-sdlc:
    - `product-trd-author` 1.4.0: TRD 템플릿 §3.1 "앱 내부 아키텍처"(근거 문서·디렉터리 맵과 두지 않는 것·계층·진입점별 데이터 접근과 인가 위치·배치 규칙·오류 전파·강제 수단·brownfield "현행 vs 목표" 표) 추가. 가이드 §3-8(공식 권장 먼저, 이름은 프로젝트가 고름, 슬롯 매핑 S1·S3·S4·S5), §4 brownfield(현행을 목표로 옮기지 않음), §7 체크리스트, preset 목록에 `nextjs`. description·절차·완료 기준·evals 케이스 1·2 기대값을 갱신했다.
    - `post-implementation-checklist.md`·`workflow-map`: 웹 전용 도구(visual-diff·acceptance) 분기에 `nextjs` 추가.
    - 그린필드 순서 보정(같은 날 후속 검토): `workflow-map` 1.7.2 표 A 0단계를 "setup-mcp(최초 1회) · setup-project-convention(기존 코드: 지금 / 그린필드: 2 직후·4 전)"으로 나누고, 그린필드 권장 경로를 `setup-mcp` → 1 → 2 → **convention** → 3 → 4로 바꿨다. `product-trd-author` 보고 다음 단계에 "첫 FRD 착수 전" 명시. `design-spec.md`(`feature-frd-author` 1.8.1·`feature-workflow-runner` 1.11.1)와 `feature-plan-author` 1.6.1에 "convention이 없는데 TRD에 `stack preset`이 있으면 setup 먼저 권장, 진행 시 TRD §3.1 + [Structure] + '미적용' 1줄"을 추가했다. `task-pr-splitting.md`는 convention이 없으면 TRD §3.1을 따른다. README 두 곳의 흐름도 0단계 라벨을 나누고 `TRD -.-> setup` 화살표를 넣었다.
  - devoks-core: `conventions/nextjs` 신설, react-web을 Vite CSR 전용으로 정리, refs `scope` 다중값(`web-security.md` 공유), setup 감지·추천·7단계 "현행 vs 목표" 비교, preset-manage 전환 안내. 파일 단위 상세는 `plugins/devoks-core/CHANGELOG.md` 2.8.0.
- 검증:
  - `claude plugin validate --strict`(core·sdlc) 통과.
  - 변경 SKILL·command·ref frontmatter를 `ruby -ryaml`로 파싱했다(`scope: "react-web, nextjs"` 문자열 확인). evals.json JSON 파싱 통과.
  - `scoped_ref_files()`를 macOS `/bin/bash` 3.2에서 스모크 테스트했다(react-web·nextjs → `web-security.md`, ios·react-native → 없음). 훅 `bash -n` 통과, nextjs provenance 스크래치 프로젝트에서 훅 전체 실행 exit 0.
  - nextjs·react-web preset의 ast-grep 절이 동일함을 diff로 확인했다.
  - Next.js 사실은 공식 문서로 확인했다: DAL 권장·Server Action 공개 POST·Origin/Host 비교·`allowedOrigins`, proxy 낙관적 검사·16.0.0 rename·Node 기본 런타임, React `cache` render pass 한정, SC → 자기 Route Handler fetch 금지, Vitest async SC 미지원, private folder·route group. `server-only` 패키지 exports(`react-server` → empty, default → throw)는 unpkg로 확인했다. Biome `noImportCycles`·`noBarrelFile`·`noReExportAll`·`noRestrictedImports`(patterns `group`)는 공식 문서로 확인했다.
- 의도적 미반영(제외 근거):
  - 별도 아키텍처 스킬 신설 — TRD가 이미 "여러 기능이 같이 바뀌는 결정"의 SSOT다. 경계 관리 비용만 는다.
  - 구조 슬롯 S9(진입점별 데이터 접근) 신설 — 스택마다 의미가 달라 base 슬롯으로 일반화하기 이르다. nextjs preset의 "Server Architecture" 결정 행과 TRD §3.1로 받는다.
  - Biome `noRestrictedImports` JSON 예시 — `patterns` 지원·그룹 위치가 버전마다 달라 규칙 이름과 의도만 적었다.
  - evals 동적 실행 — 트리거 문구는 한 개("디렉터리 구조·계층 정하기")만 늘었고 본문 절차가 보강된 것이라 권장 단계로 두고 생략했다. 기대값·assertion은 갱신했다.
  - careerstack 반영 — 대상 프로젝트 세션이 플러그인 갱신 후 `setup-preset-manage`로 진행한다. 미확정 슬롯 S2·S4·S5·S8 추천은 그 세션에 회신했다.
  - `marketplace.json`·`docs/plugin-management.md`·`docs/mcp-setup-guide.md` — 카탈로그 description·관리 규칙·MCP 불변.

## **형제 Task 간 지식 단절·과분할 리뷰 공백 보강 (careerstack B-7 사후 분석)** (2026-11-12, `devoks-core` `2.7.0 → 2.7.1`, `devoks-sdlc` `3.19.0 → 3.20.0`)
- 배경: careerstack B-7(AI 생성 파이프라인)은 설치본 devoks-sdlc 3.12.2로 `feature-workflow-runner`를 돌렸고, 구현 뒤 리팩토링 비용이 63파일(+925/−1,022)에 이르렀다. 과분할(P1), 같은 PR 형제 Task 간 헬퍼 중복(P2), 공유 타입·조립 코드 중복과 시그니처 불일치(P3·P5), 테스트 픽스처 운영 src 혼입(P4), 리뷰 미탐지가 보고됐다. 3.19.0(`49fc055`)과 대조해 P1의 `file:` 세그먼트화·[Structure]와 P4(S8)는 이미 반영됐음을 확인했다. careerstack은 아직 S1~S8 슬롯이 없는 구버전 상태였다. 남은 원인은 네 가지다.
  - (1) 순차 위임 원칙의 근거가 "파일 충돌"뿐이라, 파일이 겹치지 않는 병렬 위임을 합리화할 여지가 있었다(실제로 병렬 위임했다).
  - (2) 여러 Task가 쓰는 모듈 내부 개념의 정의 Task를 정하는 장치가 없었다.
  - (3) 리뷰 `reuse`는 기존 헬퍼 대비라서, diff 안에서 둘 다 새로 생긴 중복은 기준 밖이었다.
  - (4) 과분할 판정 기준이 없었고, 구조를 리뷰 범위에서 빼면 SSOT 중복 점검도 함께 빠졌다.
- 반영:
  - devoks-sdlc:
    - `task-delegation.md`: 순차 위임 근거에 지식 단절 추가, 인계 노트 `경로::심볼 — 용도` 형식과 윈도잉 후순위 보존, `context`로 파일 분할 지시 금지.
    - `code-implementer`: `context` 지시도 [Structure]에 양보한다.
    - `task-pr-splitting.md`: 여러 Task가 쓰는 개념의 정의 Task 지정 + 의존성 연결.
    - `design-spec.md` §4.4: 세그먼트 단위 기술 + `개념 → 정의 위치`.
    - `review-execution.md`: Lean `merge`에 diff 내부 새 정의끼리 대조·시그니처 불일치·과분할(소파일 군집·S4 밖 하위 barrel) 추가, `merge`·`reuse`는 제외 범위와 무관하게 항상 점검.
    - 스킬 버전: `code-review` 2.3.0, `feature-workflow-runner` 1.11.0, `feature-plan-author` 1.6.0, `feature-plan-executor` 1.8.0.
  - devoks-core: `engineering-principles` #12 해석 보강, `code-review` ref Level 1 판정 기준 연결, react-web preset S4 강제 수단 예시. 파일 단위 상세는 `plugins/devoks-core/CHANGELOG.md` 2.7.1.
- 검증: `claude plugin validate --strict`(core·sdlc), 변경 SKILL·agent frontmatter `ruby -ryaml` 파싱, Biome 규칙 이름은 공식 문서(biomejs/website `no-barrel-file`·`no-re-export-all`·configuration `overrides`)로 확인.
- 의도적 미반영(제외 근거):
  - `code-implementer` "30줄 미만 단일 함수 파일 사유 기록" — 수치 대리지표라 과통합을 부를 수 있다. [Structure]의 정성 허용 사유 4종이 이미 있다.
  - `owns:` 신규 PLAN 마커 — 검증 부담만 늘린다. Task 설명의 정의 위치와 기존 의존성 그래프로 대체했다.
  - "병렬 위임 시 공유 개념은 소유 Task에만" — 순차 위임 원칙과 충돌한다. 대신 그 원칙의 근거를 보강했다.
  - done 리포트 `new public API` 필드 신설 — 기존 인계 노트 필수 항목의 형식 강화로 흡수했다.
  - agent-principles 재사용 사다리 ①에 "같은 PR 형제 Task 산출물" 추가 — 순차 위임이면 워킹트리에 이미 있어 ①로 탐색된다. 원인은 오케스트레이션이므로 base rules는 바꾸지 않았다.
  - P4 테스트 픽스처 — preset S8로 이미 반영돼 있다.
  - `devoks-sdlc-orchestration` worktree 병렬(D3) — RUN 한정 정책이라 이번 범위 밖이다. 지식 단절 리스크는 같으므로 후속 검토 대상이다.
  - careerstack 적용 — 대상 프로젝트에서 플러그인 갱신 + `setup-preset-manage`로 별도 진행한다.
  - `README.md`·`docs/README.ko.md`·`marketplace.json`·`docs/plugin-management.md`·`docs/mcp-setup-guide.md` — 카탈로그 description·관리 규칙·MCP 불변.
  - evals 동적 실행 — 스킬 description·트리거 불변(본문 규칙 보강)이라 생략.

## **모듈 구조·공용 vs 분리 판정 기준(base) + preset 구조 슬롯 S1~S8 + setup 슬롯 확정 단계** (2026-11-11, `devoks-core` `2.6.0 → 2.7.0`, `devoks-sdlc` `3.18.0 → 3.19.0`)
- 배경: careerstack(react-web preset, Next.js 모노레포)에서 모듈 내부가 "함수 1개 = 파일 1개"로 쪼개지고(예: 37줄을 파일 2개로), 도메인 규칙이 앱 범용 유틸에 놓이며, 같은 헬퍼가 4곳에 반복되는 문제가 보고됐다. 원인은 세 가지였다.
  - (1) preset에 파일 묶음·하위 디렉터리·barrel·공용 위치 기준이 없었다(react-web은 `Directory Policy` 자리표시자 한 줄뿐).
  - (2) PLAN `file:`이 Task마다 새 경로를 지정하고, `code-implementer`가 `file:` 밖 변경을 최소화해 위임 단계에서 쪼개짐이 증폭됐다.
  - (3) DRY("2곳이면 추출")·재사용 사다리는 "어떻게 재사용"만 말하고 "어디에 두고, 언제 공용화하고, 어디부터 찾는지"가 없었다.
  - `engineering-principles.md`는 리뷰·검증 스킬만 읽고, 구현·설계 경로(`code-implementer`·`design-spec`)는 `.claude/rules/`만 읽는다는 점도 확인했다.
- 사용자 결정:
  - (A) 특정 프로젝트 구조를 규칙으로 하드픽스하지 않는다 — 3계층으로 나눈다: L1 구조 무관 기준은 base rule, L2 스택 고려사항과 슬롯은 preset, L3 구체값은 setup에서 확정.
  - (B) L1은 구현 경로가 읽는 `agent-principles.md`에 둔다.
  - (C) DRY는 횟수가 아니라 지식 기준이다 — 사실은 1곳, 동일 로직은 2번째, 유사 코드만 3번째 사례로 축 확인.
  - (D) 슬롯은 setup 때 제안·확인하고 `미확정`을 허용하며, 소비 측 fallback은 L1이다.
  - (E) 5개 preset에 동시 반영한다.
  - (F) placeholder 잔존 경고 훅은 보류한다.
- 반영:
  - devoks-core: `agent-principles` DRY 정정·사다리 탐색 순서·[Structure] 신설, `engineering-principles` 포인터, `code-review` ref 체크 3항목, preset 5종 Module Structure 절 + 구조 슬롯 S1~S8. `setup-project-convention` 7단계 "구조 슬롯 확정"(실측·TRD·ADR → 초안 + 관찰 목록 → 한 번에 확인), `setup-preset-manage` 연결. 파일 단위 상세는 `plugins/devoks-core/CHANGELOG.md` 2.7.0.
  - devoks-sdlc:
    - `code-implementer`: 탐색은 S3 단계 순서로 하고, 파일 배치는 [Structure]·슬롯을 따른다. `file:`과 충돌하면 규칙을 따르고 인계 노트에 남기며, 미확정 슬롯은 리포트한다.
    - `feature-plan-author` 1.5.0: `file:`은 세그먼트 파일 단위로 쓰고, 공용 신설·승격은 별도 Task로 나눈다.
    - `feature-workflow-runner` 1.10.0: `task-pr-splitting` `file:` 규칙과 `design-spec` 패턴 탐색 범위를 반영했다.
    - `code-review` 2.2.0: Lean `merge`에 중복 정의된 사실을 추가하고, `inline`(성급한 공용화)을 신설했다.
  - `README.md`·`docs/README.ko.md`: `setup-project-convention` 카탈로그 설명에 구조 슬롯 확정을 추가했다.
- 검증: `claude plugin validate --strict`(core·sdlc), 변경 skill·agent·command frontmatter `ruby -ryaml` 파싱. 에이전트 클린 환경 스모크 테스트 — 빈 git 디렉토리에서 `claude --plugin-dir <로컬 devoks-sdlc> -p`로 `code-implementer`를 띄웠다. 플러그인 경로 2종이 로컬 소스 절대 경로로 치환되고 Read에 성공했으며, 신규 프로젝트 경로 참조(`project-convention.md` S3, `agent-principles.md` [Structure])도 인식됐다. 근거 자료: FSD(segments·public API·layers), Next.js project structure(colocation·private folders), bulletproof-react(barrel 철회·cross-feature 금지·unidirectional), Biome `noImportCycles`(v2.0.0, 기본 비활성), Rule of Three(Fowler/Roberts), Sandi Metz "The Wrong Abstraction", Kent C. Dodds AHA, *The Pragmatic Programmer*의 DRY 정의.
- 의도적 미반영:
  - 새 base ref 파일 — base 7종 목록(`check-setup-state.sh` `BASE_FILES`·SSOT 문서)을 바꾸는 비용 대비 이득이 없어 기존 rules·refs를 확장했다.
  - placeholder 경고 훅 — 보류(D5).
  - 중복 탐지 도구(jscpd 등) — 외부 도구 채택 게이트(실측 효용) 전이라 도입하지 않았다.
  - careerstack 적용 — 대상 프로젝트에서 `setup-preset-manage`로 별도 진행한다.
  - `marketplace.json`·`docs/plugin-management.md`·`docs/mcp-setup-guide.md` — 카탈로그 description·관리 규칙·MCP 불변.
  - evals 동적 실행 — 스킬 description·트리거 불변(본문 규칙 보강)이라 생략.
  - MCP/prefix/permission — 해당 없음.

## **엔지니어링 결정 기록(ADR) 프로세스 도입 — `docs/decisions/` 결정당 파일 하나 + 스킬별 작성 지점 연결** (2026-11-06, `devoks-core` `2.5.0 → 2.6.0`, `devoks-sdlc` `3.17.1 → 3.18.0`)
- 배경: 결정 기록이 TRD §12 표(TRD를 쓸 때만), PRD §13, FRD `DSN`(기능 workspace 안이라 기능이 끝나면 다시 읽히지 않음), preset `Project Decisions`(이유 없음)에 흩어져 있었다. TRD 단계 밖의 결정(구현 중 라이브러리 교체, 리팩토링 구조 방향, 기능 밖으로 파급되는 DSN)은 남지 않았다. `memory-policy.md`가 "결정의 SSOT = Claude 파일 메모리"로 규정해, 팀 결정이 개인 로컬 메모리로 갈 수도 있었다. 사용자 결정:
  - (A) ADR 본문은 `docs/decisions/ADR-NNN-<slug>.md` 파일이 SSOT이고, TRD §12는 색인으로만 둔다.
  - (B) 대상은 "이후 코드 작성 방식을 구속하는 엔지니어링(How) 결정"이고, 정성 신호 4개로 판정한다. 제품·도메인(What)·버그 수정은 제외한다. 회색 지대(기술 구조를 고정하는 도메인 규칙, 규약을 낳는 버그 수정)는 ADR로 올린다. 에이전트는 제안하고, 기록은 사용자 확인 후에 한다.
- 반영:
  - devoks-sdlc: `feature-workflow-runner` 1.9.0
    - `references/adr-guide.md`(대상 판정·위치·형식·제안→확인→기록·비-HITL `proposed`·서브에이전트 기록 금지·불변성/supersede·스킬별 작성 지점)와 `assets/ADR.template.md`(MADR 축약형) 신설.
    - `output-location.md` 레이아웃에 `docs/decisions/` 추가.
    - `design-spec.md`·FRD 템플릿 §4.3에 DSN → ADR 승격 규칙 추가.
  - devoks-sdlc: `product-trd-author` 1.3.0 — §12를 색인(ID·결정·상태·파일)으로 바꾸고, 판단마다 ADR 파일을 쓴다. 구버전 TRD의 본문 표는 보존하고 신규 결정부터 파일로 쓴다.
  - devoks-sdlc: `code-refactoring` 1.2.0 — 구조 방향 전환이 있으면 승인 메시지에서 ADR을 제안한다.
  - devoks-sdlc: `feature-plan-executor` 1.7.0 — 구현 중 생긴 결정을 마무리 보고에 "ADR 후보"로 올린다.
  - devoks-core: `agent-principles` 19 범위 한정, 20 Record Engineering Decisions 신설(스킬 밖 트리거), `memory-policy` "저장소 문서" 계층 추가. 파일 단위 상세는 `plugins/devoks-core/CHANGELOG.md` 2.6.0.
- 검증: `claude plugin validate --strict`(core·sdlc), 변경 SKILL frontmatter `ruby -ryaml` 파싱, 신규 참조 경로 존재 확인.
- 의도적 미반영:
  - `README.md`·`docs/README.ko.md`·`marketplace.json` — 스킬 description·카탈로그 표기 불변.
  - 별도 ADR 스킬 — 결정은 기존 흐름 안에서 나오므로 작성 지점 연결 + base rule 트리거로 충분하다고 판단(YAGNI).
  - `docs/decisions/` 색인 파일 — 디렉토리 목록과 frontmatter가 색인이라 drift 방지 차원에서 두지 않음.
  - preset `Project Decisions` — 선택 결과만 적는 기존 구조 유지(이유가 필요한 선택은 ADR 대상).
  - evals 동적 실행 — description·트리거 불변이라 생략.
  - MCP/prefix/permission — 해당 없음.

## **에이전트 본문의 플러그인 파일 참조를 `${CLAUDE_PLUGIN_ROOT}` 절대 형태로 고정** (2026-11-05, `devoks-sdlc` `3.17.0 → 3.17.1`, `devoks-browser` `2.0.1 → 2.0.2`)
- 배경: 신규 프로젝트 세션에서 `devoks-sdlc:code-reviewer`가 `skills/code-review/references/` 아래 2개 파일(`review-execution.md`·`report-template.md`)을 찾지 못했다. 파일은 설치 캐시에 있었다. 원인은 에이전트 본문의 `../skills/...` 상대 경로다. 스킬과 달리 서브에이전트에는 기준 디렉토리가 주입되지 않아(공식 sub-agents 문서: "only this system prompt plus basic environment details like the working directory"), 상대 경로가 대상 프로젝트 cwd 기준으로 해석된다. 공식 plugins-reference에 따르면 `${CLAUDE_PLUGIN_ROOT}`는 "Skill, command, and agent content — Anywhere in the Markdown body"에서 치환된다.
- 반영:
  - devoks-sdlc 에이전트 6종(`code-reviewer`·`code-security-reviewer`·`test-writer`·`code-analyzer`·`acceptance-test-runner`·`code-implementer`)의 `../skills/...`·`skills/...`·`references/...` 참조를 `${CLAUDE_PLUGIN_ROOT}/skills/...`로 치환.
  - devoks-browser `browser-visual-diff-capture`의 `references/...` 5종을 `${CLAUDE_PLUGIN_ROOT}/skills/browser-visual-diff/references/...`로 치환.
  - `docs/plugin-management.md` §12에 "에이전트 본문 상대 경로 참조 금지" Pitfall 신설(스킬/에이전트 기준점 차이 표, 검사 grep, 사고 기록). maintenance 체크리스트 §7 축 5에 에이전트 규칙과 grep 기준 추가.
  - 재발 방지(사용자 결정): maintenance 체크리스트 §3에 「에이전트 클린 환경 스모크 테스트」 신설 — 에이전트 본문이 바뀌면 빈 디렉토리에서 `claude --plugin-dir` 헤드리스로 띄워 경로 치환·Read 성공을 확인(필수). §6 최종 확인 항목과 SKILL.md Step 4에도 연결. 놓친 원인: 규칙이 "루트 밖 `../`"만 금지해 `agents/ → ../skills/`(루트 안)가 통과, 스킬 품질 체크가 스킬 한정이라 에이전트 미적용, harness 저장소 안 실행 시 cwd 아래 `plugins/` 원본을 Glob으로 찾아 정상처럼 보이는 dogfooding 마스킹, push 전 라이브 검증 수단이 없다고 여겨 클린 환경 실행을 안 함.
- 검증: 치환된 경로 16종 전부 실제 파일 존재 확인, `plugins/*/agents/`에 미고정 경로(`../`·`skills/`·`references/`) 0건, `claude plugin validate --strict`(sdlc·browser). 라이브 확인 — 빈 git 디렉토리에서 `claude --plugin-dir <로컬 plugins/devoks-sdlc> -p`로 `code-reviewer`를 띄워 Glob·find 없이 보고하게 함: 시스템 프롬프트 1번 항목이 `/Users/.../plugins/devoks-sdlc/skills/code-review/references/review-execution.md`(로컬 소스 절대 경로)로 치환돼 있었고 Read 성공.
- 의도적 미반영: 스킬 본문의 `../<sibling-skill>/...` 참조 — 스킬은 로드 시 기준 디렉토리가 주입되어 정상 해석되므로 유지. `README.md`·`docs/README.ko.md`·`marketplace.json` — 버전·경로 표기 없음. MCP/prefix/permission·devoks-core sync — 해당 없음. 설치본(마켓플레이스 캐시) 반영은 push → marketplace update → 재설치 후.

## **디자인 시스템 범위·경계·멀티플랫폼 공유 전략 + 비주얼 단계 비텍스트 대비 점검** (2026-11-04, `devoks-sdlc` `3.16.1 → 3.17.0`)
- 배경: careerstack B-8 디자인 시스템 구현 회고(TRD ADR-23·24)에서 받은 제안 5건. (1) 디자인 시스템의 범위·패키지 경계, (2) 플랫폼별 변형 처리가 어떤 스킬에도 없었고, (3) Pencil 시안 색의 비텍스트 대비 미달(정보 fill 2.54:1, 테두리 1.23:1)이 B-n 구현 단계에서야 발견돼 토큰을 추가했다. 사용자 결정: 5건 모두 반영하되, "패키지 경계" 행은 따로 두지 않는다 — 대상 플랫폼 계획을 PRD 요구 단계에서 묻고 TRD에서 확정하면 패키지 분리를 그 값에서 도출할 수 있어 YAGNI가 막힌다.
- 반영:
  - `product-prd-author` 1.1.4 — PRD 양식 §7·입력 양식 §5 `플랫폼·기기`를 "MVP 대상 · 이후 계획 플랫폼과 릴리스"로, 착수 점검 5번의 "부분" 상태에 계획 누락 추가.
  - `product-trd-author` 1.2.0 — §2.1 대상 플랫폼을 확정 범위·계획으로 분리, `컴포넌트 층과 경계`(primitive·domain = 디자인 시스템 / feature = 밖, 기준은 업무 로직·데이터 결합) 행과 조건부 `공유 전략` 행(구현 기반이 다른 플랫폼이 확정 범위에 2개 이상일 때만 — RN 단일 iOS·Android는 해당 없음, 기본 "계약 공유·구현 플랫폼별") 추가. 가이드 §3-6 신설(패키지 분리는 확정 범위의 소비 앱 수에서 도출, 계획 플랫폼은 ADR 되돌리는 조건), §6 디자인 시스템 B-n 시드에 DESIGN.md "플랫폼 차이" 칸, §8 저장소 구조 안내, 체크리스트·완료 기준. description에 "디자인 시스템 범위·층 정하기" 트리거 추가.
  - `product-design-author` 1.2.0 — VISUAL §7 색을 용도(text/fill/surface/decorative)·대비 배경·대비율·판정 표로, visual-guide §7에 WCAG 1.4.3(4.5:1, 큰 글자 3:1)·1.4.11(정보 fill·조작 요소 경계 3:1) 판정과 미달 처리(decorative 재분류 / 대체값 제안), 체크리스트·완료 기준. WIREFRAMES §5에 층 태그 열(feature 제외)과 선택 열 "플랫폼별 차이 예상". description에서 "디자인 시스템 자체는 product-trd-author가 맡는다"를 라우팅 문장 앞으로(사용자가 이 스킬을 디자인 시스템 담당으로 오인한 사례).
  - evals: trd-author 1번 케이스에 층·공유 전략 해당 없음 assertion, 다중 플랫폼 케이스 신설(`evals/files/pilates-multiplatform/` — pilates PRD의 플랫폼 줄만 회원 앱 + 원장 웹 + 강사 앱 Next로 변경). design-author 1번(층 태그)·6번(대비 판정) assertion 추가.
- 검증: `claude plugin validate ./plugins/devoks-sdlc --strict` 통과, 변경 SKILL 3종 frontmatter `ruby -ryaml` 파싱, evals JSON 파싱, 동적 실행 2건(서브에이전트, 로컬 소스 기준) — trd 다중 플랫폼: §2.1 확정 범위(회원 RN 앱 + 원장 웹)·계획(강사 태블릿) 분리, 공유 전략 "계약 공유·구현 플랫폼별"과 대안 2개, 패키지 `design-tokens`·`domain`만 분리·태블릿 착수 시 `packages/ui` 검토를 ADR 되돌리는 조건으로, B-n 시드에 플랫폼 차이 칸 / design visual(비-HITL, tool=none): §7 후보 색마다 용도·대비율·판정, 미달 1.48:1 → 대체 테두리 3.51:1 제안·구분선 decorative 재분류(대비율 독립 재계산 일치).
- 의도적 미반영: `README.md`·`docs/README.ko.md`·`marketplace.json` — 스킬 내부 템플릿·가이드 변경이고 카탈로그 설명·버전 표기 영향 없음. MCP/prefix/permission·devoks-core sync — 해당 없음.

## **웹 접근성 자동검사(axe) 반영 + lint 도구 택1(Biome/ESLint) — react-web·react-native preset + TRD §2.1 검증 방법** (2026-11-04, `devoks-core` `2.4.0 → 2.5.0`, `devoks-sdlc` `3.16.0 → 3.16.1`)
- 배경: 접근성은 WCAG 기준값·수동 셀프체크·리뷰 체크리스트로만 다뤄졌고 자동검사 도구는 어느 흐름에도 없었다. react-web preset은 "Biome/Oxlint가 `jsx-a11y`를 커버하지 않는다"고 적고 있었으나 공식 문서 확인 결과 사실과 달랐다(Biome `a11y` 그룹 recommended 기본 활성, Oxlint `jsx-a11y` 플러그인 opt-in). 사용자 결정: preset(1)과 TRD(2)만 반영, 에이전트 라이브 스캔 단계(3)는 1·2가 CI에서 매 변경을 검사하므로 중복이라 보류 — greenfield·brownfield 모두 같은 결론.
- 반영: preset — 접근성 lint SSOT를 Biome `a11y`로 정정, 테스트 스택에 Playwright + `@axe-core/playwright`, Testing·Pitfalls·Project Decisions에 axe 규칙(파일 단위 상세는 `plugins/devoks-core/CHANGELOG.md` 2.5.0). `product-trd-author` 1.1.3 — TRD §2.1 접근성 보장의 검증 방법을 자동(a11y lint + 실제 브라우저 axe CI 게이트)·수동(키보드·포커스·스크린리더)으로 나눠 적도록 템플릿·가이드 보강, brownfield 신규 도입은 "변경" 결정 + 기준선 고정 게이트.
  - lint 도구(사용자 결정): `Biome + Oxlint` 병용 → **Biome 단독 기본 / ESLint + Prettier 대안 택1**, Oxlint 제거. 병용 근거는 도입 커밋(`70b4ab4`, "스택 최신화")에 기록이 없었고, Biome이 `linter.domains`(react·next·tanstackQuery·types)로 스택 규칙을 단독 커버해 병용 이득이 없다. ESLint 선택 조건 = 기존·사내 config, typescript-eslint type-aware 게이트, Biome에 없는 플러그인. Next.js 16 `next lint` 제거 반영.
  - react-native preset도 같은 구조로 전환(사용자 결정 — Expo 공식 경로는 ESLint지만 Biome으로도 사용 가능하므로 웹과 기본값 일치): Biome 단독 기본 / ESLint(`eslint-config-expo`) + Prettier 대안, Oxlint·`oxlint-config-universe` 제거. Biome엔 `eslint-plugin-expo`의 env 규칙이 없어 `EXPO_PUBLIC_*` 동적 접근·구조분해(런타임 `undefined`)를 Pitfalls와 ast-grep 규칙·리뷰 보완으로 명시.
- 검증: Biome 규칙 문서(`useAltText` "recommended… Sources: jsx-a11y/alt-text"), Oxlint 플러그인 표(`jsx-a11y`·`nextjs` 기본 비활성), axe-core README("`color-contrast` rule is known not to work with JSDOM"), happy-dom#978(axe-core 비호환, open), `@axe-core/playwright` 4.14.0 확인. Next.js 16 릴리스 노트("next lint command — Use Biome or ESLint directly; next build no longer runs linting"), Biome domains(`next`·`react`·`tanstackQuery`·`types`)·`noFloatingPromises`(nursery, types 도메인). Biome `reactNative` 도메인 규칙, Expo "Using ESLint and Prettier"(`npx expo lint`)·"Environment variables"(점 표기 정적 참조만 인라인), `eslint-config-expo`의 `expo/*` 규칙 설정, `oxlint-config-universe` README·npm 설명("internal Expo projects"). `validate --strict`(core·sdlc), frontmatter YAML 파싱.
- 의도적 미반영: 라이브 스캔 단계(`browser-devtools`·`verify-acceptance-test`) — 보류(필요성 실측 시 재검토). `vitest-axe` — 마지막 배포 2025-01·정식 0.1.0이고 happy-dom 비호환이라 채택하지 않음. `README.md`·`docs/README.ko.md`·`marketplace.json` — preset 테스트 스택·TRD 항목을 기술하지 않아 비대상. evals 동적 실행 — 스킬 description·트리거·단계 불변(가이드 문구 보강)이라 생략. ROADMAP "UI 품질 별도 패스" 항목은 접근성 외 범위가 남아 유지.
## **개발 문서 위치를 `docs/` 생애 단계별 레이아웃으로 정리 — 워크스페이스 `.claude/workspace` → `docs/workspace`** (2026-11-03, `devoks-sdlc` `3.15.0 → 3.16.0`, `devoks-browser` `2.0.0 → 2.0.1`, `devoks-rn` `1.1.2 → 1.1.3`)
- 배경: FRD·PLAN·검증 산출물이 `.claude/workspace/`에 생성돼 제품 문서(`docs/product`)와 위치가 갈렸다. 사용자 결정: 제품 설계·초기 구현 기준 문서는 `docs/product/`(디자인 원본은 `docs/product/design/`), 기능 구현 문서는 `docs/workspace/`, 운영 문서는 필요할 때 목적별 디렉토리를 추가.
- 반영:
  - `feature-workflow-runner/references/output-location.md`에 `docs/` 레이아웃 절 신설(SSOT) — product/·workspace/·운영 디렉토리 원칙. 이전 기본 경로 `.claude/workspace/` 발견 시 후보 제시·이동 여부 확인(자동 이동 금지).
  - 워크스페이스 기본 경로 일괄 치환: sdlc(runner·frd/plan-author·executor·verify-*·test-author·acceptance-test-runner·evals), browser(visual-diff·devtools·capture agent), rn(metro-devtools-attach 스크린샷 경로).
  - `product-design-author`의 `.pen` 경로를 `<out>/design/…`으로 명시(기본 `docs/product/design/`) — 기존에도 `<out>` 기준이었으나 SKILL 본문 표기가 `design/…`이라 루트 `design/`으로 오해될 여지가 있었다.
  - `verify-requirements` 자동 탐색 목록에 `docs/product/` 추가, 오기 `doc/workspace/` 정정.
- 검증: `claude plugin validate --strict` (sdlc·browser·rn), 변경 SKILL frontmatter YAML 파싱, evals JSON 파싱, `plugins/` 내 `.claude/workspace` 잔존 0(호환 안내 1곳 제외).
- 의도적 미반영: `README.md`·`docs/README.ko.md`·`marketplace.json` — 워크스페이스 경로·버전 표기 없음. `docs/ROADMAP.md`의 `.claude/workspace/tool-usage-audit-20260918/` — harness 저장소 자신의 과거 실측 자료 위치라 사실 그대로 둠.

## **그린필드 첫 프로젝트의 디자인 선행 경로 정비 — 착수 점검·반영 추적·첫 구현 완료 안내** (2026-11-02, `devoks-sdlc` `3.14.0 → 3.15.0`)
- 배경: 인터뷰 → PRD → TRD → 와이어프레임 → 비주얼이 단계별 "다음 단계" 안내로만 이어져, 구현 착수 직전에 디자인 결정이 끝났는지 확인하는 곳이 없었고, 디자인 단계가 보고한 PRD·TRD 갱신이 반영됐는지 추적할 방법도 없었다. 사용자 결정: 첫 구현 전에 디자인 컨셉·와이어프레임·TRD를 견고히 하는 것이 목적이며, 1차 구현 이후 UI/UX는 로드맵에 따라 별도로 계속 개선한다.
- 반영(사용자 결정별):
  - 착수 점검 — `feature-frd-author`에 **PRD로 시작한 제품의 초기 화면 기능(F-n 시드 입력)만** 대상으로 하는 권장 점검(W-n·플랫폼 전제·강조 화면 비주얼·미반영 PRD/TRD 영향). 막지 않고 HITL은 "디자인 먼저 / 이대로 진행" 선택, 비-HITL은 §10·보고. 유지보수·버그 수정·기능 변경·디자인 시스템 B-n·화면 없는 기능은 대상 아님(UI 변경은 받은 시안을 §6에).
  - 디자인 시스템 B-n 게이트는 두지 않음 — 와이어프레임·비주얼 뒤 자연스러운 순서로 진행(사용자 결정).
  - 반영 추적 — VISUAL §8에 출처 ID·반영 열, prd/trd-author 갱신 모드가 WIREFRAMES §6·VISUAL §8 영향을 후보로 읽고 이력 사유에 출처 ID를 기록, 디자인 단계는 그 이력으로 반영 여부를 판정.
  - 권장 경로 강조 — workflow-map·prd/trd-author 보고에서 그린필드 첫 프로젝트는 1→2→3(와이어프레임→비주얼)→PRD·TRD 갱신 반영→4가 **권장**, 그 밖은 선택 유지.
  - 검증(evals 비노출, HITL 첫 턴 2케이스): F-3 시드 입력 — 점검 대상으로 판정해 ①~④ 표와 "디자인 먼저 / 이대로 진행" 선택을 제시하고 멈춤 / 버그 수정 요청 — 점검 대상 아님으로 판정하고 기존 절차(제안 확인)로 진행. 드러난 모호점(WIREFRAMES 부재 시 ②~④ 표기, 점검을 첫 응답에 단독 제시, 권장의 의미, TRD 부재 시 ④) 반영. `validate --strict`.
  - 첫 구현 완료 안내 — post-implementation-checklist에 메뉴가 아닌 조건부 안내 블록(FEATURES MVP 소진으로 보일 때 버그 수정·테스트·UI/UX 개선·남은 작업 방향), runner Phase 4·executor 마무리가 함께 출력. 상시 진입 안내는 두지 않음(사용자 결정).

## **`product-design-author` 비주얼 단계(`phase=visual`) 추가** (2026-11-02, `devoks-sdlc` `3.13.1 → 3.14.0`)
- 배경: 다른 프로젝트에서 스킬 없이 디자인 단계를 진행해 보니 와이어프레임을 그대로 디자인 시스템·구현으로 넘기면 랜딩처럼 유입·첫인상을 맡는 화면이 "정돈됐지만 밋밋"해졌다. 레이아웃 변주·이미지 에셋·애니메이션·인터랙티브 요소를 정할 단계가 없었고, 그중 일부(랜딩 체험형 요소·실시간 지표)는 기능(FR)이라 늦게 발견하면 PRD·일정에 영향을 줬다. 그 프로젝트에서 실제로 쓴 진행(결정 → 방향 시안 비교 → 하이파이 → 디자인 시스템)을 스킬로 옮겼다.
- 반영: `phase=wireframe|visual` 슬롯. 와이어프레임 화면마다 **비주얼 비중**(표준/강조) 기록. 비주얼 단계는 강조 화면만 대상으로 ① 결정 라운드 한 메시지(대상 화면·브랜드 모티프와 적용 지점·이미지 에셋 출처와 되돌리는 조건·인터랙티브 요소 분류·방향 시안 콘셉트) → ② 같은 대표 화면으로 방향 시안 2~3개 비교·선택 → ③ 하이파이 → `VISUAL.md`(SSOT, 10섹션). 결정 시점 규칙(모티프·에셋·기능성 인터랙티브는 시안 전, 레이아웃 변주·색·타이포는 시안에서, 모션 명세는 디자인 시스템). 인터랙티브 요소는 기능(PRD FR 후보 보고)/디자인 영역/보류(출시 후 — 확장 지점 기록)로 분류. 모션 원칙(의미 있는 순간만·모션 줄이기·성능 NFR). §7 시안 기준값은 디자인 시스템 B-n 입력(토큰 이름·API는 DESIGN.md). 비-HITL은 방향 시안까지만, 선택·하이파이는 blocker 보고. Pencil 어댑터 §5(별도 `design/visual.pen`, 스타일 아키타입별 방향 시안, 에셋 결정 준수). TRD 가이드의 디자인 시스템 B-n 선행·관련 문서에 VISUAL §7, workflow-map 3단계·README 라벨.
- 검증(evals 비노출 서브에이전트 3건): HITL 결정 라운드 — 강조 화면 3개를 지표와 연결해 한정, 모티프 적용 지점·에셋 비교표와 되돌리는 조건·인터랙티브 분류·방향 시안 3개를 번호별 결정으로 제시하고 멈춤 / 비-HITL — VISUAL.md 10섹션, 결정 전부 proposed, 첫머리 '방향 선택 필요' blocker, 하이파이·다른 문서 수정 없음 / 와이어프레임 없음 — 중단·안내. 드러난 모호점 반영: 인터랙티브 요소를 분류(기능/디자인 영역)와 채택(채택/보류/기각) 두 축으로 분리, 입력 점검 표(와이어프레임·TRD 부재, 플랫폼 미확정, 미작도, 구버전 비주얼 비중), 강조 화면 없으면 단계 건너뛰기 제안, 결정 라운드에 브랜드 자산 사실 질문, 미작도 시 §3·§6·§7 표기, `visual.pen` 요청 위치. `validate --strict`, frontmatter·argument-hint == usage.

## **`product-design-author` — 플랫폼 전제를 디자인 착수 전 첫 확인 항목으로** (2026-11-02, `devoks-sdlc` `3.13.0 → 3.13.1`)
- 배경: 범위 확인 메시지의 항목이 "충실도·뷰포트"뿐이라 주 타깃 플랫폼·역할별 기기가 규칙상 논의 대상이 아니었다(이전 eval에서 원장 PC 여부를 짚은 것은 에이전트 재량). TRD §2.1이 `제안`이거나 TRD가 없을 때도 가정한 플랫폼 위에서 화면 인벤토리가 확정될 수 있었고, 논의 결과가 TRD와 달라져도 되돌리는 안내가 없었다.
- 반영: 범위 확인 메시지 맨 앞에 **플랫폼 전제**(주 타깃 플랫폼·역할별 기기·기준/보조 뷰포트) — TRD §2.1 확정이면 인용만, 제안·부재면 첫 확인 항목이며 확인 전 인벤토리 미확정. TRD와 다르면 "TRD §2.1 갱신 필요" 보고(TRD 직접 수정 금지). 비-HITL은 가정으로 쓰되 미확정 플랫폼 전제를 blocker로 보고. WIREFRAMES 템플릿 §1에 플랫폼 전제·출처 칸, 완료 기준·eval 케이스 3 갱신.
- 검증(evals 비노출 재실행): HITL 첫 턴 — 플랫폼 전제(주 타깃·원장 기기·뷰포트)가 첫 확인 항목, 인벤토리는 그 가정 위 초안으로 제시 / 비-HITL — 보고 첫머리에 플랫폼 전제 미확정 blocker, §1에 가정·미확인 출처 기록. 드러난 빈틈(플랫폼 변경 시 변경분 재확인, `.pen` 신규 생성 안내, lo-fi에서 브랜드 자산 질문 제외, TRD 부재 시 §5 비고·다음 단계, §7 관련 W-n 열, 비-HITL 출처 값) 반영. `validate --strict`.

## **화면 설계 단계 신설 — `product-design-author`(와이어프레임) + TRD UI 기반(디자인 시스템 방식)** (2026-11-02, `devoks-sdlc` `3.12.2 → 3.13.0`)
- 배경: 제품 체인(인터뷰 → PRD → TRD)이 "무엇을"·"어떤 구조로"는 고정했지만 디자인 시스템을 결정하는 곳과 "화면에 무엇을 어떤 순서로"를 정하는 곳이 없었다. `new-ui-draft`·`browser-visual-diff`는 `DESIGN.md`를 UI 계약으로 읽지만 이를 만드는 단계가 없었다. 다른 에이전트의 실제 제품 작업에서 와이어프레임이 킬러 흐름 검증·NFR(글자 크기 등) 확인·디자인 시스템 범위 결정·FRD 화면 상태 정확도에 기여한다는 조사가 나왔다.
- 반영(사용자 결정 — 구조: TRD 확장 + 신규 스킬, 명칭 `product-design-author`, 도구 독립 SSOT + Pencil 어댑터):
  - `product-trd-author` 1.1.0: TRD §2.1 "UI 기반(디자인 시스템 방식)" — 플랫폼·뷰포트·컴포넌트 기반·토큰 SSOT·테마·접근성 보장·아이콘/폰트·디자인 도구를 방식만 결정(화면·컴포넌트 목록·토큰 값 금지). 입력 양식 사실 7번 "디자인 자산" 추가. 화면 있는 제품은 디자인 시스템 B-n(산출물 `DESIGN.md`, 범위 출처 `WIREFRAMES.md` §5, 와이어프레임 선행)을 낸다.
  - `product-design-author` 1.0.0 신설(0d): `WIREFRAMES.md`(화면 인벤토리 W-n·핵심 흐름·화면별 우선순위 블록/주요 동작/상태/검증할 제약·컴포넌트 후보·검증 결과)를 SSOT로, Pencil `.pen`을 뷰로 작성. 범위는 인터뷰 없이 한 메시지 제안·확인. Pencil은 에디터에 `.pen`이 열려 있어야 동작해 HITL 전용 — 비-HITL은 문서만 완성하고 미작도 보고. Pencil API는 어댑터에 옮기지 않고 `read_skill`로 공식 가이드를 선행 로드. Figma는 `tool-figma.md` 어댑터 추가로 확장하는 구조.
  - 연결: `feature-frd-author`는 W-n 상태를 AC·EDGE 후보로 참조, `new-ui-draft`는 W-n을 누락 점검 기준으로 참조(양방향 라우팅), `product-prd-author` 다음 단계·경계, `workflow-map` 파이프라인 번호를 0~8로 재정렬(0 준비 · 1 제품 정의 · 2 기술 설계 · 3 화면 설계 · 4 요구 정의 · 5 작업 분해 · 6 구현 · 7 검증 · 8 마무리 — 끼워 넣을 때마다 붙던 `0b·0c·0d·1a` 접미사 제거, 요구 탐색은 4의 선택 선행으로 흡수, 통합 진입점은 4~6), README 2종 다이어그램·카탈로그, `marketplace.json`·`plugin.json` 설명, `mcp-setup-guide.md` 의존성 매트릭스(Pencil MCP — `setup-mcp` 비대상).
- 검증: `validate --strict`, frontmatter YAML·argument-hint == usage, references 존재·`../` 미사용, evals 4케이스 동적 실행(문서만·비-HITL Pencil 미오픈·HITL 첫 턴·PRD 없음) 전부 기대 충족 — 실행에서 드러난 모호점(차수 vs 커버리지, PRD 미결 Q-n 처리, 파일 열기 요청 횟수, 역할별 화면·OS 권한 요청 위치, §6 `결정 필요` 값, 비-HITL 정의)을 가이드·어댑터·템플릿에 반영. 2차 검증(evals 비노출 서브에이전트): TRD greenfield·brownfield 각 1회 + 그 TRD 산출물을 입력으로 design-author 연결 실행 1회 — §2.1이 방식만으로 채워지고 디자인 시스템 B-n이 와이어프레임 선행으로 나오며, design-author가 §2.1 값을 이어받아 §5를 B-n 범위로 연결함을 확인(연결 실행에서 PRD·TRD의 실제 공백 — 계정 없는 회원 대리 예약 — 도 검출). 드러난 모호점(brownfield에서 preset 기본값 제안 시 버전 호환, PRD 접근성 NFR 부재, 제안 상태 §2.1 사용, 비-키트 컴포넌트 기반의 §5 비고, 도구 값 비교 조건) 반영. 실제 Pencil 작도는 열린 `.pen`이 필요해 미검증(HITL 라이브 확인 대기 — ROADMAP).
- 의도적 미반영: Figma 어댑터(사용자 결정 — 추후), `setup-mcp`의 Pencil 설치 안내(앱/에디터 확장이 등록하는 서버라 devoks가 설치할 대상이 아님), `FEATURES.md` 기반 구역 수정 권한(trd-author 소유 유지 — design-author는 영향만 보고).

## **react-web preset을 TypeScript 기본으로 전환** (2026-11-02, `devoks-core` `2.3.0 → 2.4.0`)
- 배경: react-web preset만 `JavaScript + JSDoc (TypeScript 미사용)`로 남아 있었다(초기 구성 이후 미검토). react-native preset은 이미 TS였다.
- 반영: Language를 `TypeScript (strict)`로 바꾸고 TypeScript 규칙 절 신설, 전체 코드 예시·파일 확장자·Pitfalls·Project Decisions를 TS 기준으로 전환. 파일 단위 상세는 `plugins/devoks-core/CHANGELOG.md` 2.4.0.
- 검증: zustand `create<T>()(...)`·`zodResolver` 제네릭 규칙은 Context7 공식 문서로 확인. `validate --strict`, 잔여 `.js/.jsx`·`javascript` 코드펜스 grep.
- 의도적 미반영: react-native preset의 `create<CartState>((set, get) => …)`(curried 아님)는 이번 범위 밖 — 후속 정정 대상. README 2종·marketplace는 preset 언어를 기술하지 않아 비대상.

## **완료 이력을 `docs/CHANGELOG.md`로 분리 + `docs/ROADMAP.md`로 개명** (2026-10-29, `devoks-sdlc` `3.12.1 → 3.12.2`)
- 배경: `docs/roadmap.md`(현 `docs/ROADMAP.md`)는 "할 일" SSOT인데 577줄 중 약 390줄이 완료 이력이라 열린 항목이 묻혔다. 기존 `plugins/devoks-core/CHANGELOG.md`는 core 전용 기계용 기록(`setup-preset-manage`가 소비)이라 harness 전체 이력을 담을 자리가 아니었다.
- 반영(사용자 결정): `docs/CHANGELOG.md` 신설(루트에 둘 이유 — GitHub 특수 취급·릴리스 도구 — 가 없어 `docs/`에 둠), `docs/roadmap.md` → `docs/ROADMAP.md` 개명 — roadmap "완료 / 최근 반영" 45항목을 원문 그대로 이관하고 폐기·기각 중심 항목에 `[폐기]` 태그. roadmap에는 열린 항목과 "재제안 전 확인할 결정" 포인터만 남김. roadmap의 완료 이력을 가리키던 참조 4곳(`devoks-plugin-maintenance` checklist 2곳, `orchestration-design.md`의 줄 번호 참조, `test-quality-bar.md`)을 CHANGELOG로 갱신. `devoks-plugin-maintenance`·`project-convention.md`의 변경 절차에 "`docs/CHANGELOG.md` 기록 + 끝낸 항목은 ROADMAP에서 제거"를 추가. README 2종 디렉터리 트리·로드맵 안내 갱신.
- 의도적 미반영: devoks-core CHANGELOG 관례(파일 › 섹션 단위)는 참고만 했다 — 독자와 목적이 다르다. 이관 항목 본문 속 "roadmap N행" 같은 과거 참조는 당시 사실이라 그대로 둔다.

## **제품 문서 체인 종합 검증 후속 — 게이트 drift·문서 모순 정정** (2026-10-29, `devoks-sdlc` `3.12.0 → 3.12.1`)
- 배경: 오늘 신설한 PRD·TRD 체인을 하네스 관점으로 종합 검증(결정적 점검 + 독립 리뷰 12건)한 결과, `feature-workflow-runner` Phase 1이 frd-author 게이트 규칙을 **복제 서술**하고 있어 당일 두 차례 바뀐 게이트가 반영되지 않았다(통합 진입점으로 작은 기능을 넣으면 인터뷰가 열리고 TRD·입력 양식을 무시).
- 반영: runner는 규칙을 재서술하지 않고 frd-author를 SSOT로 참조. frd-author는 입력 양식·FEATURES 시드의 `미확정`·`제안` 값을 확정값으로 옮기지 않고 일괄 확인에 올림. ★ 칸 처리 문구 통일(의도 칸만 인터뷰, 나머지는 제안 확인), 미정→미확정 표기 통일, FRD 템플릿의 미사용 `owner`·담당 칸 제거, trd-author는 양식의 기준 PRD 경로 우선, eval `(HITL)` 표기 정정.
- 검증: 동적 재실행 2케이스(runner 소규모 기능, 제안값 포함 시드) 기대 충족, `validate --strict`, frontmatter·hint·evals JSON, 옛 규칙 잔재 grep 0건.

## **제품 단위 문서 체인 신설 — `product-interview` → `product-prd-author` → `product-trd-author`** (2026-10-29, `devoks-sdlc` `3.9.0 → 3.12.0`)
- 배경: 기존 체인(`feature-interview` → `feature-frd-author` → plan → execute)은 기능 단위라 장기 프로젝트의 "무엇을 왜, 무엇이 성공, 무엇을 안 하나"와 여러 기능이 공유하는 기술 구조를 고정할 자리가 없었다. 외부 PRD 가이드(ai-design.kr prd-writing)와 사용자 제공 "핵심 7요소·착수 점검 7문항"을 검토해 소프트웨어 개발·에이전트 구현에 필요한 요소만 채택.
- 반영(사용자 결정):
  - `product-prd-author`(3.10.0): PRD.md(13섹션) + FEATURES.md(항목별 FRD 시드), 갱신 모드(변경 목록 확인 후 버전 bump·이력). **에이전트 우선 경량화** — 담당·기한·일정 칸 없음, KPI는 지표·계측 FR/NFR까지(목표치는 출시 후), 빌드 검증 가능한 가드레일은 NFR 불변식으로 승격, 사실은 `미확정`·빌드 판단은 `미확정 (제안: …)`.
  - `product-interview`(3.11.0) + 입력 양식 SSOT `PRD.intake.md`·`FRD.intake.md` — 인터뷰 요약·직접 작성 양식·FEATURES 시드가 같은 형식, "PRD/FRD 양식 줘" 지원. 게이트를 **의도 칸(무엇·누구)만 인터뷰, 판단 칸(하지 않을 것·성공 기준)은 제안 후 일괄 확인**으로 분리.
  - `product-trd-author`(3.12.0): TRD.md(스택·구성·공유 도메인 모델·규약·NFR/불변식 보장·계측·개발 기반·리스크·ADR) + FEATURES 기반 구역 B-n, brownfield 모드(현행 스택은 사실, 변경만 ADR), stack preset 안내. 인터뷰 없이 사실 질문 + 판단 제안을 한 메시지로 확인.
  - 인접 스킬 양방향 라우팅, `workflow-map` 0b·0c 단계·입력 양식 표, frd-author가 TRD 준수·FEATURES 미등재 안내.
- 검증: skill-creator 반복 3회(with/without 비교 — 최종 with 100% / without 61%), 인터뷰·양식·게이트·greenfield·brownfield 케이스 동적 실행, `validate --strict`, frontmatter YAML·argument-hint 파싱. 실행 중 B-n 시드 헤더 누락 결함 발견 → 가이드 보강 → 재실행 확인.
- 의도적 미반영: TRD용 인터뷰 스킬(무엇을 만들지는 PRD가 이미 정함), 구형식 PRD 마이그레이션 규칙(실사례 없음 — YAGNI), 트리거 description 자동 최적화(비용이 커 별도 진행).

## [폐기] **`verify-visual-diff` 이전 폐기 + 구현 후 체크리스트 환경별 분기(안내 수준)** (2026-10-23, `devoks-sdlc` `3.8.0 → 3.9.0`)
- 배경: `browser-visual-diff` → `devoks-sdlc:verify-visual-diff` 이전은 "시각 diff는 검증이니 sdlc verify 계열"이라는 도메인 논리였으나, 이 스킬은 Figma·라이브 렌더 캡처와 Phase 5 코드 미세조정을 하는 브라우저 관심사이고 `devoks-browser`가 그 자리다. 이전하면 `devoks-browser`에는 `browser-devtools`만 남고, 직전에 풀어낸 sdlc↔browser 결합을 다시 만든다. 한편 `post-implementation-checklist`가 환경 구분 없이 웹 전용 도구(`browser-visual-diff`·`verify-acceptance-test`)를 RN·네이티브 프로젝트에도 권하고 있었고, `verify-acceptance-test` description의 `"실기기/에뮬레이터 확인"` 트리거는 Chrome 전용 구현과 어긋나는 오트리거였다.
- 반영(사용자 결정): **이전 항목 폐기**(우선순위 표·README/README.ko Highlights에서도 제거). 체크리스트에 「환경별 적용」 표를 추가해 활성 convention preset(`.claude/project-convention.json`)이 `react-web`/`react-native`/`android`/`ios`일 때 3·4·5번을 분기한다 — `react-web`만 `browser-visual-diff`·`verify-acceptance-test`를 제안하고, 나머지는 육안 확인·"수동 확인 필요: <AC 목록>" 리포트 한 줄(옵션으로 만들지 않음)로 안내. preset이 없거나 그 외 값이면 현행 유지. `workflow-map` 4·5행, `new-ui-draft` 안내에 react-web 한정 표기. `verify-acceptance-test`는 description에서 `"실기기/에뮬레이터 확인"` 트리거를 빼고 "웹앱 전용"을 명시했으며 「적용 범위」 절을 신설(네이티브 요청이면 실행하지 않고 수동 확인 체크리스트로 정리).
- 검증: `verify-acceptance-test` evals 3케이스(웹 시나리오 회귀·MCP 미등록·RN 요청 시 범위 밖 안내 — 신규 eval 3)와 체크리스트 분기 시뮬레이션 2종(`react-native`·preset 미설정)을 서브에이전트로 동적 실행해 전 assertion·기대 동작 충족. `validate --strict`(devoks-sdlc·marketplace), JSON·frontmatter YAML 확인. (체크리스트 시뮬레이션은 `feature-workflow-runner` evals가 FRD→PLAN 생성 전용이라 영구 케이스로 넣지 않고 일회성으로 실행.)
- **능력 구축은 후속 — 위 "Android·iOS 네이티브 확장" 항목이 SSOT**: 체크리스트 표의 "자동 도구 없음" 칸(RN·네이티브 실동작 검증, RN·네이티브 UI 시각 비교)은 P2(모바일 acceptance runner·기기 구동 드라이버)가 갖춰질 때 해당 칸을 채운다. RN 쪽은 별도 수요 확인 후 재검토 — 후보: `browser-visual-diff`의 캡처 단계를 `devoks-rn:metro-devtools-attach` 스크린샷으로 대체(비교 로직 `diff-checklist.md`·`figma-capture.md`는 웹 언급이 거의 없어 재사용 가능성이 있으나 코드 확인 전이며, 외부 도구 채택 게이트의 실측 효용성 근거가 필요).
- 의도적 미반영: preset 4종 외(`python-fastapi` 등)·미설정 환경의 분기(사용자 결정 — 현행 유지), `README` 워크플로우 다이어그램의 V4·V5 라벨(체크리스트·workflow-map에서 한정 표기).

## **`devoks-sdlc` → `devoks-browser` 의존 제거 + 인수 검증 전제를 "MCP 등록"으로 정정** (2026-10-23, `devoks-sdlc` `3.7.0 → 3.8.0`)
- 배경: 아래 항목(`devoks-browser` 2.0.0)에서 MCP 번들을 제거하자, sdlc가 `devoks-browser`를 `dependencies`로 둔 근거가 사라졌다. sdlc가 실제로 필요한 것은 플러그인이 아니라 `chrome-devtools-attach` MCP였다(`verify-acceptance-test`는 `acceptance-test-runner`의 `tools:`로 MCP를 직접 호출, `browser-visual-diff` 호출은 `new-ui-draft`·구현 후 체크리스트 4번에서 조건부이고 "또는 육안 확인" 폴백이 있음). 하드 의존은 `devoks-sdlc-orchestration`(비-HITL)에까지 browser를 전이시켰고, README는 `devoks-browser`를 "선택"으로 표시해 선언과 모순이었다.
- 반영(사용자 결정 — 의존성을 README 쪽에 맞춤): `dependencies`에서 `devoks-browser` 제거(`plugin.json`·`marketplace.json`). `verify-acceptance-test` description·전제 절·Phase 0 6번을 "devoks-browser 설치 확인" → "chrome-devtools-attach MCP 등록·연결 확인"으로 정정하고 미등록 시 `/devoks-core:setup-mcp` Step 6을 안내. 리포트 템플릿·`acceptance-test-runner`의 "devoks-browser 연결" → "chrome-devtools-attach 연결". `new-smoke-test-draft`(SKILL·템플릿)·`post-implementation-checklist.md`·README 의존 표·`orchestration-design.md`·로드맵 83행의 전제 문구 정리. `devoks-browser`의 `permissions.allow`는 sdlc 설치와 분리되므로, `devoks-browser`를 설치하지 않은 환경은 첫 MCP 호출에 승인 프롬프트가 뜰 수 있다(`setup-mcp` Step 8 베이스라인으로 처리).
- 검증: `verify-acceptance-test` evals 2케이스(AC 선별·시나리오 표, MCP 미등록 시 안내)를 서브에이전트로 동적 실행해 전 assertion 충족(eval 1은 EDGE-002도 대상에 포함 — 클릭+영속값 불변이 걸려 합리적). `validate --strict`(devoks-sdlc·marketplace), JSON·frontmatter YAML 파싱 확인.
- 의도적 미반영: `workflow-map`의 "타 플러그인 항목은 해당 플러그인이 설치돼 있어야 한다" 문구(visual-diff 행에 여전히 정확하며, 이제 sdlc가 browser를 자동 설치하지 않아 오히려 더 관련됨). `roadmap` 451행의 1.10.0 결정 기록(당시 사실이므로 이력으로 둠).
- 후속: `browser-visual-diff → devoks-sdlc:verify-visual-diff` 이전 항목은 "browser 관심사는 `devoks-browser`가 적합"이라는 이번 결론과 전제가 충돌해 **폐기**했다 — 바로 위 항목 참고.

## **`chrome-devtools-attach` 플러그인 번들 제거 → user scope 등록으로 통일** (2026-10-23, `devoks-browser` `1.2.6 → 2.0.0`, `devoks-core` `2.2.0 → 2.3.0`)
- 배경: 같은 이름의 서버가 `devoks-browser/plugin.json`과 user scope에 이중 정의돼 있었다(동작 이슈는 없고 유지보수성 문제). 또 Node 20.19에서 `chrome-devtools-mcp`의 `get_css_styles`가 `Set.prototype.intersection` 부재로 실패해(`engines`는 `^20.19.0` 허용 — 2026-10-23 실측, Node 22.22.2에서는 통과) Node·PATH를 정할 자리가 필요했는데, 플러그인 캐시 `plugin.json`은 업데이트 때 덮어써져 로컬 설정이 유지되지 않는다. 로드맵 폐기 ④가 정한 "공유 MCP는 `setup-mcp`가 user scope에 1회 설치" 모델에서 chrome-devtools만 예외였다.
- 반영(사용자 결정): `devoks-browser`에서 `mcpServers` 제거(`settings.permissions.allow`는 유지 — `devoks-rn`·`metro-devtools`와 같은 형태). `setup-mcp` Step 6을 `claude mcp add --scope user` 등록으로 전환하고 구버전 이중 등록 점검·Node 22 권장 안내 추가. `check-setup-state.sh`의 `have "devoks-browser"` 폴백 제거. `browser-devtools` SKILL 환경 셋업 절, `mcp-setup-guide.md` 설치 정책·3절, README/README.ko 정리.
- 의도적 미반영: `assets/chrome-debug.sh` 주석의 "devoks-browser 번들" 표현(복사 산출물이라 주석만 고쳐도 `setup-preset-manage`가 갱신 대상으로 판정함). `devoks-sdlc`의 "devoks-browser 플러그인 설치 전제" 문구(정확한 전제는 이제 "chrome-devtools-attach 등록" — 바로 아래 항목에서 정리).
- 영향: `devoks-browser` 번들에만 의존하던 설치자는 업데이트 후 서버가 사라져 `setup-mcp` Step 6(또는 `claude mcp add`)이 필요하다 — 그래서 major bump.

## **Define 앞단 재구성 — 두 스킬을 `feature-interview`로 통합하고 frd-author Phase 0 게이트로 연결** (2026-10-21, `devoks-sdlc` `3.6.0 → 3.7.0`)
- 배경: 바로 아래 항목(3.5.0)에서 만든 `feature-intent-interview`·`feature-idea-refine`이 실제로는 많이 겹쳤다. idea-refine의 첫 질문이 사실상 인터뷰였고, 둘 다 같은 `FRD.draft.md`를 거쳐 frd-author로 넘어갔다. 결과적으로 요구 정의 진입점이 3개가 되어, Build 단계에서 피하려던 "사용 시기가 혼동되는 분리"를 Define 단계에서 다시 만든 셈이었다(사용자 지적). 실제로 갈려야 할 차이는 **질문 단위** 하나였다 — 의도 공백은 1개씩, 슬롯·정책은 모아서.
- 반영(사용자 결정): 두 스킬을 삭제하고 **`feature-interview`** 하나로 통합했다. 의도 공백은 질문 1개+예상 답, 방향이 여러 갈래면 넓혔다 좁히기로 처리하며, 한 대화 안에서 두 방식을 오간다. 결과물은 **파일이 아니라 정련 요약**(원래 요청·Outcome·User·Why now·Success·Constraint·Out of scope·방향·논의 중 결정·가정·남은 질문)이다. **명시 승인되면 다시 묻지 않고 바로 frd-author로 이어진다**(사용자 결정 (a)) — `frd`를 생략해 기본값 "대화 초안"으로 넘기고, 보존은 frd-author 절차 0이 `FRD.draft.md`로 한다. FRD 정련을 미루면 그때만 interview가 `FRD.draft.md`를 남긴다. frd-author와 runner Phase 1에는 **Phase 0 의도·방향 게이트**를 두었다(의도 공백·방향 갈래 → interview 진입 → 승인 요약을 초안으로 복귀). frd-author만 불러도 필요하면 인터뷰가 먼저 돈다. 절차 7은 "슬롯·정책만 모아 묻는다"는 질문 단위 규칙으로 정리했다. 3.5.0의 `FRD.draft.md` 누적 규칙은 제거했다. 두 스킬은 push 전이라 호환성 영향이 없다.
- 검증: `feature-interview` evals 3케이스(의도 첫 턴·방향 탐색 첫 턴·승인 후 frd-author 연결)와 frd-author evals 2케이스(승인 요약 수용·게이트 진입)를 서브에이전트로 동적 실행해 전 assertion을 충족했다. 실행 중 드러난 모호점 4건(원래 요청 원문 보존, 남은 질문을 슬롯 확인에 재포함 가능, 근거 코드 없을 때 표기, 숨은 가정 시점)을 본문에 반영했다. `validate --strict`, frontmatter, argument-hint↔usage 일치, references 존재도 확인했다. 미반영 관찰(frd-author 기존 동작 — 빈 코드베이스의 §4 패턴 탐색, `interaction-integrity.md` 부재 시 폴백, 요구·설계 확인을 한 메시지에 묶는 방식)은 이번 범위 밖으로 남긴다.

## **agent-skills 2차 비교 후속 — PLAN·구현·리뷰 소규모 흡수** (2026-10-21, `devoks-sdlc` `3.5.0 → 3.6.0`)
- 배경: 2026-10-21 재비교(Define·Plan 신규 + Build·Review 재확인). Build 7개 스킬은 트리거가 전부 "구현할 때"라 별도 스킬로 들이면 사용 시점이 겹치므로 **필요한 규칙만 기존 파일에 흡수**(사용자 판단). 리뷰는 외부도 `/review`가 단일 스킬 1패스이고 보안·성능은 그 안의 축이라 로컬 `code-review → code-security-review` 구조와 같은 모양 — 새 리뷰 스킬 없이 **diff 신호로 켜지는 조건부 체크**만 추가. 2026-10-12에 채택하지 않은 항목(`NOTICED BUT NOT TOUCHING`·doubt-driven·mutation 리뷰·디버깅 스킬)은 그대로 제외.
- 반영: `task-pr-splitting.md` Risk-first 예외(불확실한 통합 지점을 첫 Task로). `feature-plan-author` 절차 7·runner Phase 2에 **진행 중 PLAN 보호**(미체크 Task가 남은 PLAN.md 덮어쓰기 금지 — 재계획은 제자리 수정, 그 외 확인). `code-implementer` 2단계·`task-delegation.md` 리포트에 **버전 의존 API 근거 확인**(설치 버전 + 공식 문서/타입 정의, 못 하면 `UNVERIFIED API`) — 플러그인 안에 근거 0건이던 공백. `new-ui-draft` 계획에 화면 상태 목록, 마무리에 접근성·상태 셀프체크. `design-spec.md` §4.4 계약 변경 추가형 우선·breaking 명시. `review-execution.md` 조건부 체크 4종(manifest·lockfile / 측정 없는 성능 지적 `[추정]` / 1000줄·기능+리팩토링 혼재 분할 권고 / 민감 경로 → security-review 권장). `refactoring-execution.md` Chesterton's Fence·변경 하나 검증 하나·대량 변경 도구화.
- 미채택: 파일 수 기반 태스크 크기(로컬은 정성 `size`를 의도적으로 채택), 태스크 2~3개마다 체크포인트(done 증거 계약이 더 촘촘), TDD 선-테스트 강제(`test-quality-bar.md` §7 기각 유지), 퍼포먼스 측정 스킬(수요 확인 시 devoks-browser에서 재검토).
- 검증: `validate --strict`.

## **Define 앞단 스킬 2종 신설 — `feature-intent-interview`·`feature-idea-refine` + FRD §1 확장·§10 신설** (2026-10-21, `devoks-sdlc` `3.4.0 → 3.5.0`)
- 배경: addyosmani/agent-skills Define 단계(`interview-me`·`idea-refine`·`spec-driven-development`) 비교 결과, `feature-frd-author`는 **방향이 정해진 초안의 정형화**(EARS·CTR·EDGE·traces)에서는 앞서지만 그 앞 단계가 비어 있었다. 슬롯을 한 번에 모아 묻는 방식은 의도 자체가 불명확할 때 맞지 않고, FRD 템플릿에 대상 사용자·측정 가능한 성공 기준·Non-goals·가정·Open Questions 자리가 없었다.
- 반영: **기능 정의 전용**(사용자 결정 — 범용 grill-me로 devoks-core에 두지 않음) 스킬 2개. `feature-intent-interview` — 가설+확신도, 질문 1개+예상 답, want vs should-want 탐침, Outcome/User/Why now/Success/Constraint/Out of scope 6줄 정리, 명시 승인 후 기록하고 턴 종료, HITL 전용. `feature-idea-refine` — HMW → 질문 3~5개 → 코드베이스 근거 변형안 5~8개 → 방향 2~3개·가치/실현성/차별성·숨은 가정 → 1-pager(Not Doing 필수). **둘 다 FRD를 직접 쓰지 않고 `FRD.draft.md`에 `## 확정 결정 — <스킬>` 섹션으로 누적**(사용자 결정 — FRD 작성 SSOT는 frd-author 유지), `output-location.md`에 누적·덮어쓰기 금지 규칙 추가. `FRD.template.md` §1에 대상 사용자·Why now·Success·Non-goals, §10 Assumptions & Open Questions(§4~§9 번호 참조 보존 위해 맨 뒤). `feature-frd-author`·runner Phase 1을 같이 수정(확정 결정 재질문 금지, 의도 수준 공백은 슬롯 질문에 섞지 않고 interview 제안, 완료 기준). 진입 라우팅은 입력 상태(의도 불명 → interview / 방향 미정 → idea-refine / 초안 있음 → frd-author)로 세 스킬 description·`workflow-map`(1a 행)·README 양본 다이어그램·스킬 표에 반영. `devoks-sdlc-orchestration`은 FRD 저작 스킬을 재사용하지 않아(자체 규약 적용) 영향 없음을 확인.
- 검증: 신규 2종 evals 2케이스씩 + `feature-frd-author` evals 신규 2케이스를 서브에이전트로 동적 실행 — 전 assertion 충족(frd-author 케이스 1은 단일 턴에서 요구 슬롯·§4 확인이 먼저 발동하는 것이 정상이라 기대치를 조정). 실행 중 드러난 모호점 5건(비대화형 정의, 명시 승인 표현, `out` 지정 시 이름 확인 생략, 1-pager heading 강등, 코드 근거 미확인 시 가정으로 기록)을 본문에 반영. `validate --strict`, frontmatter·argument-hint↔usage 일치, references 존재 확인.

## **web-security 가이드 복원·보강 + 스택 한정 refs 복사 체계 + 보안 심층 리뷰 신뢰 경계·조건부 카테고리** (2026-10-21, `devoks-core` `2.1.0 → 2.2.0`, `devoks-sdlc` `3.3.1 → 3.4.0`)
- 배경: 2026-07-13에 작성한 React 웹 보안 가이드(`a0c0e98`·`1f342ac`)가 `docs/react-web-security-by-claude` 브랜치에만 있고 main에 머지되지 않아, 이후 48개 커밋 동안 `refs/web-security.md`와 연동 지점 전부가 빠져 있었다(메모리에는 "적용됨"으로 남아 있어 발견이 늦었다). agent-skills `security-and-hardening` 비교 중 발견했다. main 구조가 그 사이 크게 바뀌어(conventions 경로 이전, 루트 `.claude/refs` 사본 금지, base 스냅샷·3-way 갱신) 브랜치 머지 대신 **본문만 가져오고 연동은 새로 구현**했다. 브랜치는 사용자가 직접 정리한다.
- devoks-core: `web-security.md` 복원 + §0.1 신뢰 경계 매핑·§7 PII 최소화·§11 파일 업로드·§12 AI/LLM(OWASP LLM Top 10 2025) 추가(OWASP Top 10:2025 분류명은 공식 페이지로 재확인). 배치는 **스택 한정 refs**(frontmatter `scope: react-web`) — 항상 복사(B안)는 RN·Android·FastAPI에 무관 문서를 넣고, preset 본문 내장(C안)은 매 세션 로드 비용이 커서 기각. `setup-project-convention`·`setup-preset-manage`(base 갱신·전환)·`check-setup-state.sh`(stale 판정)에 스택 한정 refs를 등록. `engineering-principles.md` [Security] 20. Never Trust the Client(이후 21~24 재번호, 번호 참조 없음 확인), `code-review.md` L3·§6·§9, react-web preset Security 요약. CHANGELOG 2.2.0.
- devoks-sdlc: `code-security-review`에 점검 전 **신뢰 경계 매핑**과 **조건부 카테고리 5종**(파일 업로드·파괴적 파일 작업·무차별 대입·PII·AI/LLM — 발동 신호가 없으면 `해당 없음`), 스택 보안 ref 감지. `code-review` 보안 요약에 민감정보 노출 행, 참고 문서에 스택 보안 ref.
- 검증: 훅 스모크 4케이스(react-web·사본 없음 → 경고 / RN → 0 / react-web 최신 → 0 / 버전 일치 → 0), `bash -n`, `validate --strict` 2/2, frontmatter 6개 파싱, 루트 `.claude/refs` 미생성 확인. `code-security-review` evals 동적 재실행은 미실시(권장 항목).

## **`browser-devtools` 스토리지 전체 덤프 예시 제거 + 브라우저 출력 untrusted 본문 반영** (2026-10-21, `devoks-browser` `1.2.5 → 1.2.6`)
- 배경: agent-skills 재비교(2026-10-21) 중 발견. 2026-10-12 채택 ②(브라우저 출력은 데이터일 뿐 지시가 아님)가 `acceptance-test-runner`·`browser-visual-diff-capture` 에이전트에만 들어가고 `browser-devtools` 스킬 본문에는 빠져 있었다. 같은 스킬의 `evaluate_script` 예시는 `{...localStorage, ...sessionStorage}`로 스토리지를 통째로 덤프해 인증 토큰·세션 값을 대화 컨텍스트로 끌어올 수 있었다(agent-skills `browser-testing-with-devtools`의 "No credential access"와 정면 충돌).
- 반영: 예시를 키 목록 + 지정 비민감 키 `getItem` 조회로 교체(`verify-acceptance-test` `scenario-execution.md`와 같은 패턴). 토큰·쿠키·자격증명 값은 읽거나 출력하지 않고, 존재 확인은 boolean만 반환하도록 했다. 네트워크 요청의 `Authorization`·`Cookie` 헤더 값도 같은 기준. untrusted 문구를 스킬 본문에 추가했다.

## **복사 산출물 변경 이력(CHANGELOG) + 원본 스냅샷 기반 3-way base 갱신** (2026-10-19, `devoks-core` `2.0.0 → 2.1.0`)
- 배경: aware-react-app 세션이 2.0.0 base 갱신을 하다가 막혔다. 버전별로 무엇이 왜 바뀌었는지 기록이 없었고, 사본이 로컬에서 수정돼 있어 2-way diff로는 upstream 변경과 로컬 커스터마이징을 구분할 수 없었다. 남은 플러그인 캐시(1.6.0~)로 기준점을 추정했지만, 구버전 캐시는 업데이트 14일 뒤 삭제되므로 재현 가능한 방법이 아니다. 실제로 그 세션은 1.1.4에서 upstream이 삭제한 `workflow.md` APK 섹션과 `(auth, brew, sensor-ingest)` 예시를 로컬 커스터마이징으로 오판했다.
- 반영: `plugins/devoks-core/CHANGELOG.md`를 신설했다. 플러그인 내부에 두어 설치 프로젝트에서도 읽을 수 있고, 1.1.4~2.1.0을 git 이력으로 소급 작성했다(복사 산출물은 파일 › 섹션 › 사유, 거부 가능 변경 표시). `setup-project-convention`은 적용 시 원본 스냅샷을 `.claude/.devoks-base/`에 기록한다. `setup-preset-manage` base 갱신은 상태 6분류 → CHANGELOG 사유 → `git merge-file` 3-way → 파일별 반영/거부/보류(거부도 스냅샷 전진) 순서로 바꿨고, 스냅샷 없는 프로젝트용 1회 이전 절차(캐시 기반 기준 추정 + CHANGELOG 대조)를 추가했다. preset 재적용도 스냅샷으로 upstream 변경 섹션만 식별한다. 훅은 스냅샷이 있으면 스냅샷 ↔ 번들로 판정한다. maintainer 절차에 CHANGELOG 기재를 필수로 넣었다.

## **`project-convention-manage` → `setup-preset-manage` 개명 + setup 산출물 4종 통합 관리** (2026-10-19, `devoks-core` `1.8.0 → 2.0.0`, `devoks-sdlc` `3.3.0 → 3.3.1`)
- 배경: 플러그인 스킬은 업데이트를 따라가지만, setup이 플러그인 밖으로 복사한 파일은 남는다. 조사 결과 base rules/refs 외에 `~/.devoks/bin/chrome-debug.sh`와 `~/.devoks/mcp/metro-mcp.js`도 업데이트 감지가 없었다. 자동 동기화(3-way 해시)는 구조 복잡도 때문에 **기각**하고(사용자 결정, `1ac291e`의 명시적 setup 원칙 유지), **수동 갱신 + 훅 감지**로 누락을 막는다. 근거: 공식 문서상 설치/업데이트 훅이 없고 SessionStart가 유일한 시점이다.
- 반영: 스킬을 `setup-preset-manage`로 개명했다(호출명 변경 → major). Overview에 산출물 4종 표를 두고, "~/.devoks 스크립트 갱신" 절과 "업데이트 후 일괄 점검" 작업 유형을 추가했다. `chrome-debug.sh`는 `setup-mcp` 본문 인라인에서 `assets/chrome-debug.sh` 번들 파일로 분리했고, 기본 URL을 `~/.devoks/chrome-debug.url`로 빼서 사본이 원본과 바이트 동일하게 유지되게 했다(구버전 URL 이전은 스킬 절차에 포함). 훅은 두 스크립트의 원본 대비 차이를 감지한다. devoks-rn 원본은 공식 캐시 구조상 형제 디렉토리에서 찾고(`installed_plugins.json`은 비공개 포맷이라 미사용), 저장소 직접 실행 폴백도 지원한다. maintainer 체크리스트에 "setup 산출물 등록" 항목을 추가했다.
- 검증: 훅 스모크 5케이스(사본 없음 → 0, 구버전 런처+stale metro → 2(`sort -V`로 1.10.0 선택), 갱신 후 → 0, 저장소 폴백 stale → 1, 폴백 동일 → 0), `bash -n`, `validate --strict` 2/2, frontmatter 파싱.

## **base rules/refs 갱신 경로 신설 — `project-convention-manage` "base 갱신"** (2026-10-19, `devoks-core` `1.7.0 → 1.8.0`)
- 배경: 1.7.0에서 `agent-principles.md`를 바꾼 뒤 대상 프로젝트에서 `project-convention-manage`를 돌렸지만 반영되지 않았다. 이 스킬은 `project-convention.md`(presetHash)만 관리했고, base 7종을 복사하는 경로는 `setup-project-convention` 재실행(preset 재선택·convention diff 질문 포함)뿐이었다.
- 반영: `project-convention-manage`에 "base 갱신" 작업 유형을 추가했다. 7종을 파일 단위 `cmp`로 비교하고, diff 요약 → 확인 → `command cp -f` → `devoksCoreVersion` 갱신 순으로 진행한다. 로컬 수정 흔적은 덮어쓰기 경고와 함께 `project-convention.md`로 옮기도록 제안한다. "점검" 요청에도 base 최신 여부를 포함한다. SessionStart 훅의 stale 안내와 `setup-project-convention` 후속 안내도 이 경로를 가리키도록 바꿨다.
- 검증: 훅 스모크 3케이스(버전 갭+파일 차이 → 경고 1건, 파일만 맞춤 → 0, 버전 갱신 후 → 0), `bash -n`, `validate --strict`. 스모크 중 `cp -i` 별칭이 덮어쓰기를 거부하는 함정을 발견해 절차에 `command cp -f`를 명시했다.

## **ponytail 비교 검토 후속 — 안전 하한·재사용 사다리·미확인/리스크 보고·리뷰 Lean·테스트 필요 판정** (2026-10-19, `devoks-core` `1.6.0 → 1.7.0`, `devoks-sdlc` `3.2.0 → 3.3.0`)
- 배경: `DietrichGebert/ponytail` v5.3.2(YAGNI·최소 코드 페르소나 플러그인)를 검토했다. 플러그인 자체는 병행 가능하지만 SubagentStart 주입이 devoks 에이전트의 리포트 스키마·테스트 설계 계약과 충돌하고, band·코드베이스 맵은 claude-hud·codegraph와 중복되어 채택하지 않았다. 규칙 문구만 흡수했다.
- 채택: `agent-principles.md` — YAGNI 문장에서 "error handling"을 제거하고 **Safety Floor**를 신설(ponytail 자체 벤치마크에서 맨 YAGNI 프롬프트가 안전 가드를 빠뜨림), **Reuse-First Ladder** 신설, #6에 테스트 필요 신호, #8에 미확인·리스크 1~2줄. `code-implementer` 2단계에 재사용 사다리 inline. `task-delegation.md` done 스키마에 **미확인·리스크(필수)** 필드를 추가하고, runner/executor 마무리 보고에서 수집. `task-pr-splitting.md`의 `test: required` 신호(반복·파싱·금액/보안·버그 수정·신규 스크립트)와 하한(깨지면 실패하는 테스트 1개). `code-review` 로컬 체크리스트 6항목(Lean)·가정한 부하·통번호·먼저 고칠 항목(공유 SSOT `refs/code-review.md`는 2026-07-20 결정대로 불변).
- 미채택: `shortcut:` 주석 규약·부채 장부(#8로 대부분 커버, #15와 예외 관계 비용), band/board/webhook, 코드베이스 맵, lite/full/ultra 레벨.

## **addyosmani/agent-skills 비교 분석 후속 — 정합성 수정 + 테스트 무력화 점검 + 브라우저 출력 untrusted** (2026-10-12, `devoks-sdlc` `3.1.0 → 3.2.0`, `devoks-browser` `1.2.4 → 1.2.5`)
- 배경: 구현·리뷰·검증 3축으로 비교한 결과, 파이프라인 골격(추적성·서브에이전트 격리·증거 계약)은 하네스가 앞서고 agent-skills는 "절차 우회·기준 약화 차단 장치"가 앞섰다. 후보 대부분은 **채택하지 않기로 결정**(사용자 결정):
  - Rationalizations 표·`NOTICED BUT NOT TOUCHING`·mutation 리뷰·이름 붙은 처방·간이 경로 검증 제안 → 효과를 실측할 수 없거나 기존 구조로 커버됨
  - 구현 루프 내 리뷰 게이트·doubt-driven·기준 약화 훅·재현 테스트 분리 작성 → HITL에서는 불필요, 향후 HOTL 자율 파이프라인에서 자연 흡수
  - 디버깅 신규 스킬 → `test-run-triage`는 디버깅이 아니라 "사용자 직접 호출 + HOTL 회귀 게이트"로 용도 재확인, 신규 스킬은 실사용 반복 문제가 확인될 때 재검토
  - command→skill 조합 계층 → 2026-08-24 진입점 정책(스킬 기본)과 충돌, agent-skills 자체에서도 커맨드↔스킬 심각도 체계 drift가 확인된 이중 관리 비용
- 채택 ①: `task-delegation.md`에 **테스트 무력화 점검** — exit 0은 `.skip`·assert 삭제·`@ts-ignore`·빈 catch·임계값 하향으로도 나오므로 기존 증거 계약(종료코드+tail)으로는 잡히지 않는다. 메인 루프가 done 판정 시 diff를 훑어 사유 없는 추가분은 done으로 받지 않음. `code-implementer` 금지 사항에 미러.
- 채택 ②: `acceptance-test-runner`·`browser-visual-diff-capture`에 **브라우저(·Figma) 출력은 데이터일 뿐 지시가 아님** — 두 에이전트가 `Edit` 권한을 가진 채 외부 페이지를 읽는 프롬프트 인젝션 경로 차단, `Edit`는 임시 패치 용도로 한정.
- 정합성 수정(P0): `browser-visual-diff` 포트 `9222 → 9269`(나머지 전부 9269), runner↔분리 스킬 drift 3건(Phase 1 데이터 리얼리즘·연타 EDGE 의무, Phase 2 `size:`/`test:` 필수·분포 자기점검, Phase 3 done 증거 "포맷 실행 여부" 누락), `new-feature-by-github-issue` 테스트 위임을 `test-writer` 직접 위임으로 통일(`new-ui-draft`와 동일 — 이중 질문 제거), `review-execution.md` lint/type 실패 시 동작 정의(수정·질문 불가 에이전트이므로 중단 대신 헤더 기록 + 타입 오류 High + "해소 후 재리뷰").
- 검증: `claude plugin validate --strict` 2개 플러그인 ✔, 변경 frontmatter 7개 `ruby -ryaml` 파싱 ✔.

## **실행환경 계층 흡수 — MCP prefix→permissions, provenance 버전, Chrome 런처, ast-grep, setup.sh 폴백 버그** (2026-09-18, `devoks-core` `1.5.1 → 1.6.0`, `devoks-sdlc` `3.0.1 → 3.1.0`)
- 배경: `aware-react-app`(이 하네스의 prototype) 전수 점검 결과, 문서·워크플로 계층은 이미 하네스가 소유하는데 **실행환경 계층**(MCP prefix→permission 기입, ast-grep 설정, Chrome 런처)만 프로젝트가 손으로 만든 상태였다. 일반화 가능한 7건을 흡수.
- **context-mode 도입 기각 + 기존 전제까지 전량 제거** (사용자 결정): 브리프는 "`test-run-triage`와 `memory-policy.md`가 이미 전제하는데 설치 안내에 없다"는 의존성 구멍을 메우자고 했고 실제로 반영했었다. 그러나 **기존 프로젝트 실측에서 효용성이 확인되지 않아** 원빈님이 도입을 기각했다. 실측(30일 93세션, aware-react-app 트랜스크립트 기준): 훅 주입 오버헤드가 도구 출력과 **별개로** 1,411KB(`context_window_protection` 265회 × 4.6KB + `context_guidance` 398회 × 0.5KB) 나갔는데, 이를 정당화할 `ctx_execute` 계열 호출은 **19회**에 불과했다. 조회 계열도 절감 기전이 아니었다 — `ctx_search` 10KB/회, `ctx_batch_execute` 18.6KB/회로 `Read` 평균 19.1KB와 비슷하거나 더 비싸다. 설치 안내만 되돌리면 "스킬이 전제하는데 하네스는 설치를 권하지 않는다"는 **역방향 불일치**가 남으므로, 전제 지점까지 함께 걷어냈다:
  - `test-run-triage` Step 1 "실행은 context-mode로" → **"실행과 출력 격리"**(출력을 파일로 리다이렉트 → `tail`로 러너 요약 형식 파악 → 해당 줄만 추출, 전체 Read 금지). 종료코드를 따로 받아 실패 종료가 스크립트를 죽이지 않게 한다. 의존성 0으로 같은 목적을 달성한다. description도 함께 수정(트리거 문구에 박혀 있었음).
  - `memory-policy.md` 계층 표에서 "context-mode 세션 메모리" 행 제거(3계층 → 2계층). 규칙 4 "승격 패턴"은 출처 계층이 사라져 성립하지 않으므로 삭제. 규칙 2는 **일반화**해 보존했다 — "회상 ≠ 진실원천(context-mode 회상은…)" → "기록 ≠ 현재 사실(메모리에 적힌 내용은 기록 당시의 사실…)". 도구와 무관하게 Claude 파일 메모리에도 그대로 적용되는 규칙이라 이름만 걷어내고 남겼다.
  - `shared/templates` 도구 라우팅의 "대용량 출력 → context-mode" 항목도 같은 파일 리다이렉트 방식으로 교체 (`test-run-triage`와 동일 지침으로 통일).
  - `docs/mcp-setup-guide.md` §8 절 전체 삭제 + 절 번호 재정렬(ast-grep 9→8, Context7 10→9, 본문 절 참조 동반 수정), 의존성 매트릭스 4행·풀 구성 블록·README 양본 카탈로그에서 제거.
- **permissions 베이스라인 산출 (`setup-mcp` Step 8 신설)** — setup-mcp가 "어떤 방식으로 설치했는지=prefix가 뭔지"를 아는 유일한 지점이라 그 자리에서 `.claude/settings.local.json`의 `permissions.allow`를 산출한다. **자동 기입 금지**(Step 2 패턴: 제시→확인→적용, 항목별 선택). stale prefix 제거 후보를 추가 항목과 **분리해** 제시 — 실측 사고 흔적 2건(`mcp__playwright__*`, `mcp__plugin_chrome-devtools-mcp_chrome-devtools__*`)이 근거.
- **provenance `devoksCoreVersion` + 훅 stale 판정** — `presetHash`가 커버하지 않는 base rules/refs 7종의 stale 여부 판정 기준. **브리프의 "버전 문자열 1개 비교" 설계는 채택하지 않았다**: `patch` bump 8건 중 4건이 실제로 base를 변경(1.4.1→`code-review.md`, 1.2.1→`git-convention.md`, 1.1.4→4건)했고 나머지 4건은 무변경이라, 버전 단독 비교는 `devoks-mcp-servers`(1.5.0, 실측 drift 0/7)를 오탐하고 minor-only 비교는 위 4건을 놓친다. → **버전 갭이 있을 때만 `cmp`로 확증**하는 하이브리드. 침묵 경로는 순수 파라미터 확장으로 프로세스 0개, 확증은 갭이 있을 때만 실행. 구버전 provenance는 `source` 경로의 `/devoks-core/<version>/`에서 버전을 회수하므로 재설정 불필요.
- **Chrome `:9269` 런처 승격** — 문서 안내 → `~/.devoks/bin/chrome-debug.sh` 생성(Step 5의 `metro-mcp.js`→`~/.devoks/mcp/` 패턴과 동일). 포트·`--user-data-dir` 고정, 시작 URL만 인자, 이미 떠 있으면 재실행 안 함(중복 attach 방지). macOS/Linux 바이너리 탐색 포함.
- **ast-grep — opt-in 스캐폴드로 결정** (사용자 결정): 기본은 설정 없는 애드혹(`run -p --lang`), 영속 규칙은 **지금 넣을 규칙이 있을 때만** `sgconfig.yml` 생성. 하네스는 스택별 deprecated API 시드 규칙을 소유하지 않는다(버전 주장 노후화). 5개 preset에 언어 id·예시 패턴만 달리해 동일 절 추가. **실측 함정 표**: `키: $V`는 오브젝트 속성이 아니라 `labeled_statement`로 파싱돼 **조용히 0건**(→ `--debug-query=pattern`, `context`+`selector: pair`) / 규칙 YAML 1개만 깨져도 scan 전체 중단(→ `context`는 큰따옴표) / `--lang` 미지정 시 `.md` 오탐 / `scan`은 `severity: error`일 때만 exit 1. **`ast-grep test`를 스캐폴드 생존 판정으로 채택** — 소스 0개에서도 규칙 정확성을 판정(올바른 규칙 PASS, 틀린 규칙 fail)하므로, `scan`이 0건일 때 "규칙이 죽었는지 코드가 깨끗한지"를 가른다. `testConfigs`는 `ruleDirs`와 달리 `- testDir:` 구조체이고, `ast-grep new project -y`는 세 경로 전부 **절대경로**로 박으므로 상대경로 교정이 필수.
- **CodeGraph/Serena 비용 기준** — 템플릿의 "도구→용도" 매핑에 "언제 순이득인가"를 추가. CodeGraph는 다중 파일·다중 홉일 때만(콜당 13~25KB), Serena는 심볼 편집 전용으로 좁힘(순수 조회는 내장 대비 이득 없고 세션당 활성화 고정비 추가). 기존 "과잉 라우팅 금지" 원칙 유지.
- **`setup.sh` 설치 중단 버그** — `plugins/devoks-sdlc/commands/*.md` glob이 매치되지 않아(devoks-sdlc는 `skills/`+`agents/`만 보유) `set -e` 하에서 `cp` 실패로 폴백 설치가 중간에 죽었다(실행 재현 확인). 디렉토리 존재를 `compgen -G`로 먼저 확인하는 헬퍼(`copy_flat`/`copy_skill_dirs`)로 교체하고, 플러그인 목록을 단일 `ALL_PLUGINS` 배열로 통합. **함께 수정**: `agents/`를 아예 복사하지 않아 devoks-sdlc 6개 + devoks-browser 1개 에이전트가 폴백 경로에서 누락되던 문제, `devoks-rn` 스킬 미복사, 내용 없는 "추가 MCP 안내" 빈 배너(공백만 제거해 개행이 남던 가드). **`devoks-sdlc-orchestration`은 폴백 대상에서 제외**(리뷰에서 교정) — 헬퍼가 `commands/`·`agents/`·`skills/`만 복사해 플러그인 루트의 `references/`가 따라오지 않는데 `orchestration-run`은 그 자리의 `orchestration-policy.md`(deny-list·격리 allowlist·한도)를 실행 전제로 읽고, 폴백에는 `${CLAUDE_PLUGIN_ROOT}`가 없어 경로도 해석되지 않는다. 비-HITL 파이프라인을 안전 가드 없이 반쪽 설치하느니 플러그인 설치 경로로만 쓴다.
- **브리프 범위 밖이나 함께 수정한 것**:
  - `refs_ready()`가 `interaction-integrity.md`를 체크하지 않아 base 7종 중 1개 누락을 통과시켰다(crema-service가 실제로 이 파일 MISSING인데 침묵). 새 stale 판정이 같은 파일을 보는데 `refs_ready()`만 안 보면 비일관이라 함께 보강.
  - **greenfield 오탐** — 하네스를 먼저 셋업하고 프로젝트를 나중에 만드는 순서에서는 설치 시점 소스가 0개인데, 훅이 serena/codegraph 인덱싱을 안내해 코드가 생길 때까지 매 세션 반복됐다("정상이면 침묵" 속성 위반). `has_source_files()` 가드 추가(`find -print -quit` 1회, 두 경고가 공유) — 소스가 생기면 다음 세션에 자동 복귀(자가치유). harness 저장소 자신(Markdown+Bash)은 `.sh` 포함으로 기존 동작 유지.
  - 템플릿에 "언제 채우나" 안내 — greenfield에서 Tech Stack/Architecture/Directory/Commands는 채울 사실이 아직 없으므로 추측 금지, 스택 확정·첫 구조 커밋 후 갱신.
  - 양 README의 `devoks-rn` 서술이 `~/.claude.json`에 `--wsEndpoint` **수동 등록**이라고 남아 있었으나, 실제로는 `setup-mcp` Step 5가 `metro-mcp.js`를 복사·등록하고 Metro URL을 자동 조회한다(재시작 수동 갱신 불필요) — 낡은 서술 정정.
- **제외(브리프 명시)**: lefthook pre-commit 부트스트랩(하네스가 실행환경 아티팩트를 소유하게 되는 경계 문제 — 순서상 먼저 결정할 사안. greenfield엔 `package.json`이 없어 설치 시점 불가라는 점도 확인), Figma PAT(YAGNI — 댓글 QA 스킬 없음), gws/UDP 에뮬레이터/excalidraw/AGENTS.md(일반화 불가), `project-harness-manage` 스킬 신설(기각 — presence·version은 훅, diff·판단은 스킬이라는 기존 분업에서 스킬 칸이 빔), `aware-react-app` 정상화(첫 설치 이후 점진 개선은 정상 동작).
- **`setup.sh`의 `~/.claude.json` 기입 — 스키마 정정 + 쉘 프롬프트 승인** (사용자 결정): `merge_mcp_required`/`print_mcp_optional`이 `mcpServers.required`/`optional`/`interactive` **중첩** 스키마를 읽는데 실제 `plugin.json`은 플랫 맵이라(중첩 키는 `Invalid input`으로 검증 실패 — 이 저장소 convention의 Pitfall 항목) **두 함수가 항상 no-op**이었고 `~/.claude.json`이 생성되지 않았다(샌드박스 실행으로 확인). 스키마 정정이 본 수정. 함수를 제거하지 않고 `collect_mcp_candidates`(계산만) + `apply_mcp_merge`(승인 후 기입)로 분리해, 작업 2의 "제시 → 승인 → 실행" 원칙을 폴백 경로에서도 지킨다 — 따라서 "자동 기입 금지"와 충돌하지 않는다.
  - 추가 후보를 **전 플러그인 합쳐 1회** 제시(플러그인별 반복 프롬프트 없음) → `y/N`, **기본 N**.
  - `[[ -t 0 ]]`로 tty를 확인해 비대화형(CI·파이프)에서는 기입을 건너뛰고 안내만 출력 — **무응답을 승인으로 해석하지 않는다.**
  - 병합만 하고 덮어쓰지 않으며, 임시파일 + `os.replace`로 원자적으로 쓴다. 기존 파일이 파싱 불가면 중단하고 원본을 보존한다.
  - 프로젝트 `.claude/settings.json` 권한 병합은 **항목 형태로 승인 여부를 가른다.** 무승인 병합은 "그 플러그인을 설치한 것 자체가 그 플러그인 도구에 대한 의사표시"라는 논리에 기대는데, 그 논리는 항목이 특정 MCP 서버 네임스페이스로 한정될 때만 성립한다. 현재 선언된 2건(`mcp__chrome-devtools-attach__*`, `mcp__metro-devtools__*`)이 narrow한 건 **플러그인 작성자의 자제일 뿐 구조가 강제하는 게 아니어서**, 나중에 어떤 플러그인이 `Bash(*)`를 선언하면 같은 무승인 경로로 통과한다 — 사후 출력은 이미 벌어진 일을 알리는 것뿐이다. 그래서 정규식 `^mcp__[A-Za-z0-9._-]+(__|$)`로 판정한다 — `mcp__` + 구체적 서버명 + (`__` 가 이어지거나 거기서 끝남):
    - 매치 → 무승인 병합 + 사후 출력 (현행 2건 해당, **동작 변화 없음**)
    - 비매치(`Bash(...)`/`Read(...)`/`Edit(...)`, 그리고 **서버명 없는 `mcp__*`·`mcp__**`·`mcp__<server>*`**) → `~/.claude.json`과 동일한 승인 게이트. 서버명 없는 와일드카드를 게이트에 넣은 건 그게 다른 서버의 도구까지 열기 때문이다.
    - `$` 종료를 허용하는 이유: `mcp__pencil`처럼 **서버명만 쓰는 표기**가 "그 서버 전체 허용"으로 실사용된다(원빈님 `~/.claude/settings.json`에 실재). 스코프가 `mcp__pencil__*`와 같은데 넓은 쪽만 통과시키고 좁아 보이는 쪽을 막으면 비일관이다 — `__` 종료만 강제했던 최초 구현의 오게이트를 교정했다.
- **반영**: `plugins/devoks-core/hooks/check-setup-state.sh`, `plugins/devoks-core/commands/setup-mcp.md`(Step 6 런처, Step 7 ast-grep, Step 8 permissions 신설 → 결과보고 Step 9, Step 4에 serena 참조추적 전제 추가 — JS/TS 프로젝트는 `jsconfig.json`/`tsconfig.json`이 없으면 language server가 파일별 inferred project로 떨어져 `find_referencing_symbols`가 **에러 없이 빈 결과**를 돌려준다. 2026-09-18 실측: 추가 전 0건 → 추가 후 37개 파일로 grep 결과와 일치), `plugins/devoks-core/commands/setup-project-convention.md`(Step 6), `plugins/devoks-core/conventions/*/project-convention.md`(5개), `plugins/devoks-core/conventions/README.md`, `plugin.json`, `setup.sh`, `shared/templates/CLAUDE.md.project.template`, `README.md`, `docs/README.ko.md`, `docs/mcp-setup-guide.md`(매트릭스·§3-3·context-mode 절 삭제 후 재정렬 → ast-grep §8·Context7 §9, 풀 구성), `.claude/rules/project-convention.md`(base 7종 정정), `plugins/devoks-core/rules/memory-policy.md`·`plugins/devoks-sdlc/skills/test-run-triage/SKILL.md`(context-mode 전제 제거, 후자는 `metadata.version` `1.1.1 → 1.2.0`), `docs/plugin-management.md`(§12 표 셀), `plugins/devoks-sdlc/agents/code-security-reviewer.md`·`plugins/devoks-sdlc/skills/code-security-review/references/security-scan-execution.md`·`plugins/devoks-sdlc/skills/verify-data-flow/references/collection-by-environment.md`(`ctx_*` 도구 이름으로만 참조해 1차 검색에서 누락됐던 3곳 — 특히 `code-security-reviewer`는 frontmatter `tools:`에 MCP가 없어 그 지시가 **애초에 차단된 죽은 코드**였다), `.claude/skills/devoks-plugin-maintenance/references/workflow-checklist.md`(§3에 "에이전트 `tools:` 화이트리스트 대조" 신설 — 1차 사고(2026-07-29 `acceptance-test-runner`) 후 재발 방지를 "reference와 frontmatter 대조"로만 적어둬서 **본문에 직접 박힌 경우**가 빠져나갔다. 점검 대상을 references + 에이전트 본문 양쪽으로 확대하고 §6 최종 확인에 체크박스 추가).
- **비대상**: `.claude-plugin/marketplace.json`(플러그인 버전을 핀하지 않고 소스 경로·description만 참조 — description 불변), 다른 4개 플러그인 `plugin.json`(번들 내용 불변 — `devoks-sdlc`는 `test-run-triage` 변경으로 bump 대상).
- **검증**: `claude plugin validate --strict` 6개 플러그인 전량 PASS. `bash -n` (`setup.sh`, 훅, 문서에 박은 런처 스크립트 추출). 훅 실측 — `devoks-mcp-servers`(1.5.0, drift 0/7) 변경 전 대비 **추가 출력 0줄**, `crema-service`(1.2.0, drift 5/7) 변경 전 **완전 침묵 → 버전 경고 + setup 안내**(`refs_ready()` 보강으로 MISSING인 `interaction-integrity.md`까지 잡히므로 두 블록이 함께 뜨는 게 정확한 동작 — 브리프의 "1줄" 기대치는 이 누락을 모르고 쓴 것), 빈 디렉토리 → serena/codegraph 침묵 후 소스 1개 추가 시 복귀, harness 저장소 자신 회귀 없음. `setup.sh` — `HOME`·`TARGET_DIR` 격리 실행으로 exit 0 + commands 5·agents 7·skills 21·refs 5 복사 확인(orchestration 제외 후 재실행). MCP 기입 6경로 전량 검증(python `pty`로 실제 tty 구동): 비대화형 → 미기입 / tty+N → 미기입 / tty+y → 병합 기입(`_comment` 제거 확인) / 재실행 → "추가할 서버 없음"(멱등) / 기존 최상위 키·기존 서버 보존 / 파싱 불가 파일 → 중단·원본 보존·임시파일 잔재 0. 권한 형태 가드는 분류 규칙 12케이스 단위검증 + 스크래치 저장소 복사본에 `Bash(*)`/`Read(/**)`/`mcp__*`를 주입해 4경로 확인(현행 2건 동작 변화 없음 / 비대화형 → 범용만 건너뜀 / tty+N → 미기입 / tty+y → 기입). 실제 `plugin.json`은 미변경. ast-grep — 5개 preset 예시 패턴 각 1건 매치, `severity: error`→exit 1, 소스 0개에서 `test` PASS/fail 판별. frontmatter YAML 파싱(`ruby -ryaml`) 2개 커맨드 OK.

## **컨벤션 preset 확장 — `python-fastapi` 신설** (2026-09-15, `devoks-core` `1.4.1 → 1.5.0`)
- 배경: 사용자가 컨벤션 preset 확장 작업 중 Python/FastAPI(Starlette+Pydantic) preset을 추천·구성해 달라고 요청. 기존 4개 preset(`react-web`/`react-native`/`android`/`ios`)은 전부 프론트엔드·모바일 UI 스택이라, 백엔드 preset을 추가하며 공통 골격("플랫폼·언어·UI·테스트·보안·프로젝트 결정")의 "UI" 자리를 백엔드 스택에 맞게 어떻게 치환할지가 관건이었다.
- **스택 확정(논의 후 결정, 근거)**: 패키지 매니저 `uv`(pyproject.toml+lock, FastAPI 커뮤니티에서 빠르게 표준화 중), ORM `SQLAlchemy 2.0(async)+Alembic`(Pydantic 스키마와 DB 모델을 분리해 보여주기 좋음 — `SQLModel`은 모델 중복은 적으나 복잡 쿼리 생태계 성숙도가 낮아 기각), 디렉토리 레이아웃 `Domain/module-first`(`app/<domain>/{router,schemas,models,service,dependencies}.py` — 커뮤니티에서 널리 인용되는 "fastapi-best-practices" 컨벤션과 일치하고, `android` preset의 feature-first 패키지 구조와도 결이 맞음. `react-web`의 layer-first와는 다른 결이나 스택별로 이미 갈려 있던 기존 상태를 그대로 반영), 타입체크 `mypy`(Pydantic mypy plugin 생태계 성숙도 우선, `pyright`는 기각).
- **기존 골격과의 매핑**: "UI and Styling" 자리에 "Data & Platform Integration"(DB/설정/백그라운드 작업)을 배치, "Component Pattern" 자리에 Schema/Model/DI/Validation을 담은 "Design Pattern"으로 통합(Android preset과 동일 구조). Comment Rules 3종(기본 주석/Rationale/Provider Header)·Pitfalls·Project Decisions 골격은 그대로 유지.
- **`interaction-integrity.md` 인용**: 단발 API(결제·주문 생성 등)의 중복 실행 방지는 서버 계약(Idempotency-Key)이 핵심이라 Android와 동일하게 Pitfalls 표 1행으로 결함 ID(C4)만 인용(메커니즘 설명 복사 금지 규칙 준수).
- **반영**: `plugins/devoks-core/conventions/python-fastapi/project-convention.md`(신설), `plugins/devoks-core/conventions/README.md`(Presets 목록에 추가, 공통 골격 문구를 "UI" 고정 표현에서 "핵심 계층(UI 또는 API/데이터 등)"으로 일반화), `plugins/devoks-core/commands/setup-project-convention.md`(Step 1 감지 시그널·Step 2 추천 목록에 Python FastAPI 추가), `plugin.json` 버전.
- **비대상**: `README.md`/`docs/README.ko.md`(preset 이름을 나열하지 않고 `plugins/devoks-core/conventions/*` 패턴으로만 서술 — 변경 불필요), `docs/plugin-management.md`(preset을 아예 참조하지 않음), `.claude-plugin/marketplace.json`(플러그인 버전을 핀하지 않고 소스 경로만 참조).
- **검증**: `claude plugin validate ./plugins/devoks-core --strict` ✔.

## **`devoks-plugin-maintenance` 축1 방법론에 `claude plugin eval` 온디맨드 옵션 추가** (2026-09-14, 로컬 skill `metadata.version` `0.3.0 → 0.3.1`)
- 배경: 사용자가 `code.claude.com/docs/ko/plugin-evals` 문서를 보고 도입 필요성·ROI 검토를 요청. 조사 결과 2026-08-21 폐기 ②(「evals 하니스 확대」)의 근거 ①("`claude plugin eval`이 early-access 게이트로 실행 불가")이 무효화된 사실을 발견 — 2026-09-11 GA(v2.1.269+), 이 세션에서 v2.1.270으로 `--help`/`init --bare` 정상 동작 실측 확인.
- **폐기 근거 재검토 — 부분 갱신, 전면 재개 아님**: 근거 ①(게이트)만 무효화됐다. 근거 ②(포맷이 `evals/evals.json`과 완전 무관 — 실측: `prompt.md`+`graders/*.md` 구조, 자동 변환 불가)와 근거 ③(커버리지 확대는 YAGNI)은 여전히 유효하다고 판단해 "모든 플러그인에 상시 evals 스위트 저작"으로는 재개하지 않는다.
- **채택한 좁은 용도**: `claude plugin eval <plugin 경로>`의 target 해석이 "installed and skills-dir plugins both resolve"라, `enabledPlugins` 활성화 여부와 무관하게 `plugins/<plugin>` 소스 경로를 직접 가리켜 독립 child 세션에서 검증할 수 있다. 이 도구는 발동 여부(`tool_used` grader) 확인에 그치지 않는다 — 기본 동작(`--ablation with-without`)이 플러그인 있음/없음 두 arm을 비교해 **효용성(Δ)을 자동 측정**하고, `llm`/`regex`/`baseline` grader로 **출력 품질**까지 판정한다. 이는 2026-09-02 항목("6축→8축 확장")에서 *"효용성을 축1에서 분리한 별도 축 후보 — 자동화된 판정 방법이 없어 보류"*로 기록해둔 공백을 부분적으로 메운다(사용자 지적으로 이 세션 내에서 1차 초안의 "발동 여부"로 좁힌 서술을 정정). 축 1이 지금까지 써온 "서브에이전트에 프롬프트를 그대로 전달해 roleplay로 대조"하는 방법보다 강한 증거이므로, 그 방법을 대체하지 않고 **발동·효용성·출력품질까지 의심스러울 때 단일 플러그인 대상으로 즉석 실행하는 선택적 심화 옵션**으로만 추가했다(필수 축 신설은 아님). 케이스는 상시 저작·커밋 대상이 아니며 1회성으로 만들고 지워도 된다.
- **명시적으로 하지 않은 것**: 여러 플러그인을 한 번에 스캔하는 배치 실행은 도입하지 않는다 — target이 단수(플러그인 1개)만 받고, 전체 스윕은 실행마다 실비용이 플러그인 수만큼 선형으로 늘어 "필요할 때 하나만" 원칙과 맞지 않는다(사용자 확인).
- **반영**: `.claude/skills/devoks-plugin-maintenance/references/workflow-checklist.md`(§"동적 검증(축 1·6) 실행 방법"에 "보조 옵션" 절 신설), `.claude/skills/devoks-plugin-maintenance/SKILL.md`(Step 4 축1 설명에 참고 문장 추가, `metadata.version`).
- **검증**: 두 파일 모두 이 저장소 전용 로컬 skill이라 `claude plugin validate`/`enabledPlugins` 제약 대상이 아님. frontmatter YAML 파싱(`ruby -ryaml`) 확인.

## **`devoks-plugin-maintenance` 스킬 품질 체크리스트 6축 → 8축 확장** (2026-09-02, 로컬 skill `metadata.version` `0.2.0 → 0.3.0`)
- 배경: 사용자가 "6축 외에 빠진 게 없는지, 특히 효용성·중복 관점에서 찾아보자"고 요청. `workflow-checklist.md §7`을 다시 훑은 결과 두 종류의 문제를 발견.
- **발견 1 (표기 결함, 재논의 없이 정정)**: `argument-hint 정합성` 절(§7 하위, "항상 필수·정적"로 명시)이 이미 존재하는데 "6축" 표(§7 상단)에 집계되지 않았다 — Step 8 리포트에서 "6축 다 확인" 체크가 이 항목 누락을 가려줄 수 있는 구조였다. **축 8로 표에 편입.**
- **발견 2 (신규 축 채택)**: "인접 스킬 경계 명확성(중복 방지)"이 6축 어디에도 없었다. 근거 — 이 저장소는 스킬을 만든 **뒤에** 경계를 다시 그은 이력이 실제로 여러 번 있다(`code-review`↔`code-security-review` 2026-07-20 보안 에스컬레이션+상호참조, `verify-acceptance-test`↔`verify-data-flow`, `browser-visual-diff`↔`verify-data-flow` 중복 구현 금지 명시). 전부 사후 재작업이었고 사전 체크리스트가 있었다면 줄일 수 있었던 패턴. **축 7로 신설**(트리거 문구 grep 겹침 확인 → 범위 섹션의 양방향 라우팅 확인 → 갭이면 보고).
- **검토했으나 채택하지 않은 후보**: "효용성"을 축 1에서 분리한 별도 축(2026-07-20에 이미 축1 흡수로 결정된 사안 — 재확인 결과 축1의 실제 메커니즘(evals `expected_output` 대조)은 "description이 사실을 기술하는가"만 검증하고 "존재할 가치가 있는가(ROI/YAGNI)"는 검증 못 해 흡수가 이름뿐이라는 지적은 타당했으나, 자동화된 판정 방법이 없어 이번엔 보류), Step 1의 사전 중복 검색 게이트, eval assertion의 판별력(discriminating power, 공식 `skill-creator` 플러그인의 `grader` 에이전트 설계 참고) 검증 — 셋 다 정성적 판단 의존도가 높아 정적/동적 검증으로 조작화하기 어렵고, 축을 늘릴수록 매 스킬 변경마다 체크 비용이 커지는 트레이드오프가 있어 사용자가 직접 보류 결정.
- **반영**: `.claude/skills/devoks-plugin-maintenance/references/workflow-checklist.md`(§7 표에 축 7·8 추가, "인접 스킬 경계 검사" 절 신설, §6 완료 전 최종 확인 문구 갱신), `.claude/skills/devoks-plugin-maintenance/SKILL.md`(Step 4 8축 목록·Step 8 리포트 템플릿·`metadata.version`), `docs/plugin-management.md`(로컬 skill 설명 8축 갱신), `.claude/skills/devoks-plugin-maintenance/evals/evals.json`(id 6 expected_output 8축 갱신).
- **의도적으로 갱신하지 않음**: `docs/roadmap.md`의 과거 "6축" 서술(2026-07-20/08-07 등 날짜 있는 완료 이력)은 그 시점엔 정확했던 기록이므로 그대로 둔다 — 히스토리를 현재 기준으로 소급 수정하지 않는다는 이 저장소의 기존 원칙을 따름.
- **검증**: `.claude/skills/devoks-plugin-maintenance/evals/evals.json` JSON 유효성 ✔, `.claude/skills/devoks-plugin-maintenance/SKILL.md` frontmatter YAML 파싱 ✔. 이 스킬은 배포되는 플러그인이 아니라 로컬 maintainers 전용이라 `claude plugin validate`/`enabledPlugins` 제약 대상이 아님 — 동적 검증(축1)은 다음 실제 유지보수 요청 때 자연 발생적으로 스모크됨.

## **`devoks-sdlc` 커맨드·스킬 통합 2차 — `code-analyze-module`·`code-refactoring`·`new-feature-by-github-issue`** (2026-09-02, `devoks-sdlc` `2.1.0 → 3.0.0`)
- 1차(2026-08-24)에서 남겨둔 마지막 커맨드 3개를 전부 스킬로 이전 — **`devoks-sdlc`의 `commands/` 디렉터리가 완전히 사라졌다**(커맨드 0개, 진입점 전부 스킬).
- **`code-analyze-module`**: 대량 파일 읽기·거대 리포트 작성의 컨텍스트 격리 이득이 커 신규 `code-analyzer` 에이전트(`model: sonnet`, researcher archetype)로 위임하는 구조로 전환. 거대 인라인 템플릿(Mermaid 규칙·DoD·산출 마크다운 템플릿·체크리스트)은 `skills/code-analyze-module/references/analysis-execution.md`로 분리. `docs/plugin-management.md` §12의 "researcher → 에이전트화는 향후 후보" 매핑을 실제 에이전트 매핑으로 갱신.
- **`code-refactoring`**: 계획→승인→실행 상호작용이 절차 본질이라(기존 `feature-frd-author` 등과 동일 근거) 에이전트로 위임하지 않고 **메인 루프 유지** — 스킬 전환 + `references/refactoring-execution.md` 분리만 수행. 기존 검증 체인 연계(`test-run-triage`/`test-author`)는 그대로 보존.
- **`new-feature-by-github-issue`**: **단순 전환**(`new-ui-draft`/`new-smoke-test-draft`와 동급의 형제 스킬로, `feature-plan-executor`/`code-implementer` 엔진과는 병합하지 않음)으로 확정. 이슈 파싱·갭 분석 알고리즘은 `references/issue-parsing-and-gap-analysis.md`로 분리.
- **부수적으로 발견·정정한 사실**: 로드맵과 `workflow-checklist.md` §4가 이 커맨드를 "조건 1(이슈 생성) 때문에 커맨드 유지(잠정)"로 서술해왔으나, 실제 커맨드 본문(Step 4)은 "이슈는 이미 SSOT로 주어짐 — 이슈 생성·연결 확인 단계는 스킵한다"고 명시하고 `git commit`/`push`도 하지 않는다 — 즉 저장소 밖 write 부작용이 애초에 없었다(이슈를 읽기만 하고 생성하지 않음). 이 낡은 근거 문구를 정정했다.
- **이름 정정(사용자 피드백)**: 위 정정 직후 사용자가 "오인이 스킬명 자체에서 온다"고 지적 — `new-feature-github-issue`가 "새 GitHub 이슈를 만든다"로 읽혀 위 오해와 같은 뿌리다. `new-feature-by-github-issue`로 리네임(디렉터리 이동 + 참조 8개 파일 문자열 치환). 이미 이슈를 "by"(수단)로 구현한다는 의미가 분명해짐. 커밋 전 상태에서 진행해 별도 버전 bump 없이 이번 `3.0.0`에 흡수.
- **major bump 근거**: 슬래시 커맨드 3개가 사라지는 파괴적 변경(1차와 동일 근거, deprecation shim 없음).
- **신규 산출물**: agent 1개(`code-analyzer`), skill 3개(`code-analyze-module`·`code-refactoring`·`new-feature-by-github-issue`, 각 `references/` 1개 + `evals/evals.json` 1개), `feature-workflow-runner/references/branch-issue-precheck.md` 문구 정정("해당 커맨드는" → "해당 스킬은", step 번호 갱신).
- **반영**: `workflow-map/SKILL.md`(표 B "(legacy)" 라벨 제거, "커맨드로 남아 있는 것" 문단 정정, `version` `1.1.0 → 1.1.1`), `README.md`/`docs/README.ko.md`(스킬·에이전트 표 갱신, devoks-sdlc 커맨드 섹션 제거), `docs/plugin-management.md` §12, `.claude/skills/devoks-plugin-maintenance/references/workflow-checklist.md` §4 판정표·devoks-sdlc agent-internal 경계, `plugin.json` 버전.
- **검증**: `claude plugin validate ./plugins/devoks-sdlc --strict` ✔ / 신규 skill 3개 frontmatter YAML 파싱(`ruby -ryaml`) ✔ / `references/` 참조 경로 실존·플러그인 루트 밖 상대경로(`../..`) 0건 ✔ / evals.json 3개 JSON 유효성 ✔. **축 1(동적 트리거 실행)은 1차와 동일한 구조적 제약**으로 이 세션에서 실행 불가 — push 이후 별도 세션 스모크로 이월(작성해 둔 `evals/evals.json` 각 2개 케이스를 그대로 입력으로 사용).

## `**devoks-sdlc` 커맨드·스킬 통합 1차 + 진입점 정책 확정** (2026-08-24, `devoks-sdlc` `1.17.1 → 2.0.0`)
- **확정된 진입점 정책(SSOT는 `.claude/skills/devoks-plugin-maintenance/references/workflow-checklist.md` §4)**: 진입점은 **스킬을 기본**으로 하고, 커맨드는 ① 저장소 밖으로 나가는 write 부작용이 있거나 ② 승인 게이트가 절차의 본질일 때만 남긴다. 이 정의는 2026-08-21에 확정된 `devoks-git` 커맨드-only 정책의 근거를 판정축으로 뒤집어 쓴 것이라 **기존 상태와 충돌하지 않는다**(로드맵이 요구한 "정책 한 번 확정"을 이 형태로 종결).
- **정책을 뒷받침한 조사 사실**: (1) 이 저장소 커맨드 8개 중 `argument-hint`/`allowed-tools`/`disable-model-invocation`을 쓰는 것이 **0개** — 커맨드가 스킬 대비 갖는 고유 기능이 전혀 없었다. (2) 이미 11개 스킬이 `## 호출 방법` + `$ARGUMENTS`로 슬래시 진입을 담당하고, `verify-acceptance-test`·`browser-visual-diff`는 **스킬(Phase 0 합의) → 에이전트(실행) → `references/`(엔진 SSOT)** 구조로 커맨드 없이 완결돼 있었다.
- **부수적으로 실제 결함 1건 수정**: `code-reviewer`/`code-security-reviewer`/`test-writer` 에이전트의 `description`이 자연어 트리거를 직접 물고 있어서, "코드리뷰 해줘" 같은 요청이 **커맨드의 Phase 0(범위 확정)을 건너뛰고** 에이전트로 직행할 수 있었다(에이전트는 사용자 질문이 금지돼 범위가 모호해도 받은 대로 진행). 트리거 문구를 진입 스킬 `description`으로 이관하면서 이 우회가 막혔다.
- **구조 전환** — 계층 수는 3단 그대로이나 역할이 바뀌었다: `command`(진입+Phase 0) → `agent`(Skill 도구 껍데기) → `skill`(agent-internal 엔진)  ⇒  `skill`(진입+Phase 0+위임+pass-through+후속조치) → `agent`(엔진 실행 주체, `Skill` 도구 제거) → `skill/references/*.md`(엔진 SSOT). 엔진을 `references/`로 내린 이유는 진입 SKILL.md가 **자연어 트리거마다 메인 루프에 로드**되므로 대용량 리포트 템플릿을 본문에 두면 에이전트 격리 이득이 상쇄되기 때문이다.
- **이전 완료(커맨드 → 스킬)**: `code-review-general` + `code-review-diff-branch` → `**code-review` 하나로 통합**(`mode=general|diff-branch` 인자 + Phase 0 추론·1줄 확인 — 인자로 확정되면 되묻지 않음), `code-security-review`, `test-author`. 신규 `references/` 5개(`review-execution.md`·`report-template.md`·`security-scan-execution.md`·`report-template.md`·`test-authoring-execution.md`)와 신규 `evals/evals.json` 3개 작성.
- **폐기**: `new-feature-draft`(미사용). 연쇄 정리 — `branch-issue-precheck.md`의 공유 대상 목록·`full` 모드 행, `new-feature-github-issue.md` Overview의 참조 문장(자기완결형으로 재작성), `workflow-map` 표 B·"진입점이 둘이다" 문단, maintenance 체크리스트 §8 적용 스킬 목록.
- `**commands/` 8개 → 3개**(`code-analyze-module`·`code-refactoring`·`new-feature-github-issue`). 스킬 14개·에이전트 5개는 개수 불변(역할만 전환).
- `**major` bump 근거**: 슬래시 진입점 5개가 사라지는 파괴적 변경. deprecation shim은 두지 않기로 결정(내부 팀 마켓플레이스 + 재설치 흐름이 명시돼 있음).
- `**devoks-sdlc-orchestration`은 무영향** — 에이전트 **이름·입력 계약이 불변**이고, `docs/orchestration-design.md`가 이미 "`직접 호출 금지` 마킹은 사용자용 소프트 가드일 뿐 스킬/오케스트레이터 위임은 허용"을 명시한다. 대신 각 에이전트의 입력 파라미터 표를 자기완결 상태로 유지하는 것이 제약으로 남는다(체크리스트에 기록).
- **미완 잔여** → 2차 항목 2개(`code-analyze-module`/`code-refactoring` 고도화 후 이전, `new-feature-by-github-issue` 흡수)는 2026-09-02에 완료(아래 완료 섹션 최신 항목 참고).
- **검증**: `claude plugin validate --strict` ✔ / 구 이름 잔존 0건 / 스킬 품질 정적 축(2 references 실존·3 evals 보유·5 경로 안전성·6 토큰효율성 105~112줄) ✔. **축 1(동적 트리거 실행)은 이 저장소에서 구조적으로 불가** — `.claude/settings.json`이 `enabledPlugins: {}`라 어떤 플러그인도 활성화되지 않고, 로컬 소스 수정은 push + `/plugin marketplace update` + 재설치 전까지 실행 세션에 반영되지 않는다. **push 이후 별도 세션 스모크로 이월**(작성해 둔 `evals/evals.json` 8개 케이스를 그대로 입력으로 사용).

## [폐기] **4개 항목 폐기 — 「카탈로그 자동 생성」·「evals 하니스 확대」·「`git-commit-msg` 스킬+haiku 위임 전환」·「`git-create-issue`/`git-pull-request` 스킬 전환」** (2026-08-21, `plugins/` 미변경 — 저장소 루트 문서만)
- ①~③은 착수 전 사실 조사를 먼저 수행했고, 그 결과 **투자 대비 효용이 낮거나 외부 요인으로 실행 불가**로 판정돼 추적을 중단했다. ④는 ③의 폐기 근거가 그대로 적용돼 같은 라운드에서 함께 정리했다. 아래는 같은 조사를 반복하지 않기 위한 근거 보존이다.
- **폐기 ①「카탈로그 자동 생성 (drift 방지)」**
  - **생성 가능한 표가 5개 중 1개뿐**이다. `Available Skills`(Skill/Invoke/Plugin)만 전부 파생 가능하고, `Available Agents`의 "Delegated by", `Available Commands`·`Plugin Overview`·`Dependency Summary`의 설명 컬럼은 **영·한 각각 손으로 쓴 큐레이션 문구**다. frontmatter `description`은 트리거 매칭용 장문 한국어라 카탈로그 표에 그대로 넣을 수 없다(예: README `Scoped code review` / README.ko `범위 지정 코드리뷰` ↔ frontmatter `사용자가 지정한 파일/폴더/모듈 범위의 코드를 리뷰한다.`).
  - **이 저장소에 CI가 없다**(`.github/` 부재). 생성기 대신 `--check` 드리프트 검증기를 두더라도 **사람이 호출해야만 동작**하므로, README 갱신을 빠뜨린 것과 정확히 같은 실패 모드가 남는다. 자동화로 해결되는 문제가 아니라 절차 이행 문제였다.
  - **절차는 이미 있다** — `.claude/skills/devoks-plugin-maintenance/references/workflow-checklist.md` §2가 "플러그인/skill/command 설명이 바뀔 때 README·README.ko 검토"를 규정한다.
  - **결정적 반례(2026-08-21 발견)**: 조사 시점에 `devoks-sdlc-orchestration`(플러그인)과 `orchestration-run`(스킬)이 `marketplace.json`에는 있으나 양 README 카탈로그에는 없어 drift로 보였으나, **이는 drift가 아니라 의도된 상태**다 — 해당 플러그인이 아직 작업 중(미완성)이라 사용자-facing 카탈로그에 일부러 넣지 않았다. **자동 생성기를 도입했다면 미완성 플러그인을 카탈로그에 강제 주입했을 것이다.** 카탈로그는 "존재하는 것의 기계적 목록"이 아니라 "팀에 공개할 준비가 된 것의 큐레이션"이므로 자동 생성과 성격이 맞지 않는다.
  - 구 항목이 담고 있던 `workflow-map` 관련 판단(단계 순서는 어떤 메타데이터에도 없어 생성 불가, 도입 시 이름 유효성 검증 대상으로만 편입)도 함께 종결.
- **폐기 ②「evals 하니스 확대」**
  - **러너 질문은 외부 요인으로 종결**: `claude plugin eval` / `claude plugin eval init`은 CLI에 실재하지만(v2.1.238 확인) 실행하면 ``plugin eval` is currently in early access` 를 출력하고 종료한다 — **조직 early-access 게이트 미개방**. 우리 쪽에서 할 수 있는 작업이 없다.
  - **포맷 흡수 불가**: CLI 포맷은 `evals/[[ORCA_RICH_MD:cebdf985fb4e1f8d51781f7c96ec2366:inline-html:%3Ccase%3E]]/prompt.md` + `graders/*.md`(또는 `case.yaml`, `schema_version "1.1"`; grader 타입 `regex|tool_order|tool_used|file_exists|llm|baseline`; 옵션으로 `.claude-plugin/plugin.json`의 `experimental.evals`로 디렉토리 이전 가능)다. CLI 내장 문서가 *"it is unrelated to the `evals/evals.json` format some skill-authoring tools use"* 라고 명시 — 자동 변환 경로가 없고 전량 수기 재작성이다. 게이트가 열리면 그때 이관 비용을 다시 산정할 것.
  - **커버리지 확대는 YAGNI**: 미보유 9개(`test-author`·`test-run-triage`·`code-security-review`·`verify-requirements`·`verify-data-flow`·`code-review`·`feature-frd-author`·`feature-plan-author`·`feature-plan-executor`)는 모두 안정화된 기존 스킬이다. evals의 실사용 시점은 유지보수 스킬 §7 축1(**스킬이 변경될 때**)인데 그 시점에 "기존 skill 변경 시 evals 작성 권장" 규칙이 다시 걸린다 → 지금 쓰면 비용은 즉시, 효용은 불확실한 미래다. 신규 스킬은 축3이 blocking으로 작동해 구멍이 생기지 않는다(최근 신설 스킬 전부 보유).
- **폐기 ③「`git-commit-msg` 커맨드 → 스킬 전환 + haiku 서브에이전트 위임」**
  - **저장소 자신의 SSOT가 반대 방향이다(결정적)**: `docs/plugin-management.md` §12 "서브에이전트 분리·티어링 판단 3기준" 중 **기준 2(인터랙션 필요성)** 는 *"승인 게이트·사용자 질문이 절차의 본질인 작업은 의도적으로 메인 루프·세션 모델에서 실행한다"* 고 규정한다. 커밋은 SSOT가 "반드시 사용자에게 커밋 메시지를 확인받은 후 커밋한다"로 정한 **승인 게이트가 본질인 작업**이고, 서브에이전트는 `workflow-checklist.md` §8에 따라 **질문 금지**라 게이트를 보유할 수 없다. 3기준 중 2개(기준 2 인터랙션, 기준 3 격리 이득)가 위임에 반대하고 1개(기준 1 스펙 완결성)만 찬성.
  - **비용 절감이 작다(실측)**: 이 저장소 최근 12커밋 diff 중앙값 24,572 chars(≈12k tok), SSOT+커맨드 8,227 chars(≈4k tok). Opus 5 `$5/$25` per MTok · Haiku 4.5 `$1/$5` · 캐시 read `0.1×`/write `2×`(1h TTL) 기준으로 **커밋당 메인 루프 ≈ **$0.19 vs 서브에이전트 ≈$**0.05 → 절감 ≈ $0.14(70%)**. 절감률은 크나 절대액이 작고(주 20커밋 → 월 ~~$11), 무엇보다 **커밋은 검증 체인의 마지막 액션이라 잔여 턴 수가 거의 0** → 서브에이전트 격리의 본래 이득(누적 캐시 재전송 회피)이 이 워크로드에서는 거의 발생하지 않는다. 이득이 커지는 경우는 **한 세션에서 PR 그룹 단위로 3~~4회 커밋하며 계속 작업하는 패턴**뿐이다(4커밋·각 30턴 잔존 시 $1.60 →$0.20).
  - **품질 리스크가 요구사항과 정면 충돌**: 커맨드 본문이 *"변경에 따른 결과·효과를 기재"* 를 요구하는데, 이는 **의도(why) 정보**라 cold diff만 본 haiku가 쓸 수 없다. 보정하려면 메인 루프가 의도 요약을 작성해 넘겨야 하는데 — 그러면 메시지 가치의 대부분을 메인이 만들고 haiku는 포맷팅만 하게 되어 위임의 근거 자체가 사라진다.
  - **스킬 전환은 순이익이 없다**: 커맨드를 우회한 즉흥 `git commit` 문제는 이미 `plugins/devoks-git/hooks/remind-commit-convention.sh`(PreToolUse, 2026-08-21 `bd9ce53`)가 커버한다. 스킬 전환으로 남는 건 git-write 액션의 자연어 auto-trigger 오발동 리스크뿐이다.
  - **재검토 트리거(추적은 하지 않음)**: 한 세션에서 3회 이상 커밋하는 PR-그룹 단위 워크플로가 일상화되면 누적 컨텍스트 비용이 위 계산과 달라지므로 그때 다시 판단한다.
  - 짝 항목 `git-create-issue`/`git-pull-request` 스킬 전환도 같은 라운드에서 함께 폐기 — 아래 폐기 ④.
- **폐기 ④「`git-create-issue`/`git-pull-request` 커맨드 → 스킬 전환」**
  - 구 배경(2026-07-29): 위 ③과 함께 나온 짝 항목으로, "커맨드→스킬 전환"(진입점 변경)과 "haiku 위임 여부"(모델 변경)를 분리 검토하기로 돼 있었다.
  - **진입점 전환 근거가 ③과 동일하게 무효**: 스킬은 자연어 description 매칭으로 auto-trigger되므로 **gh-write 액션(이슈 생성·PR 생성)의 오발동 리스크**를 커맨드보다 키운다. 반면 스킬 전환으로 얻으려던 "커맨드를 우회한 즉흥 실행 보정"은 커밋의 경우 이미 `remind-commit-convention.sh` PreToolUse 훅이 담당하고 있고, 이슈·PR은 애초에 즉흥 실행 빈도가 낮다(둘 다 명시적 산출물 생성 액션). 즉 **얻는 것 없이 리스크만 늘어난다.**
  - **haiku 위임은 커밋보다 근거가 더 약하다**: 이슈 생성은 label/assignee/issue-type MCP 검증 순서, `### Additional Context` 단일 블록 blockquote 연속 규칙 등 지침이 촘촘해 작은 모델의 실패(재시도) 비용이 커밋보다 크다. PR 본문은 추적성·테스트·리스크 요약이라 ③에서 지적한 **"why 정보는 cold diff에서 나오지 않는다"** 문제가 커밋보다 심하다(PR 본문은 커밋 메시지보다 의도 서술 비중이 더 높다).
  - **§12 기준 2도 동일 적용**: 이슈·PR 생성 역시 사용자 확인 게이트가 절차의 본질이라 `docs/plugin-management.md` §12 "승인 게이트형 작업은 의도적으로 메인 루프에서 실행" 기준에 걸린다.
  - 결론: `devoks-git`의 3개 커맨드(`git-commit-msg`·`git-create-issue`·`git-pull-request`)는 **모두 커맨드·메인 루프 실행을 유지**한다. 진입점 정책 자체를 다시 다룰 일이 생기면 위 "`devoks-sdlc` 커맨드·스킬 통합" 항목의 진입점 정책 절에서 일괄 판단할 것.

## [폐기] **로드맵 항목 정리 — 완료 항목 제거 + 4개 항목 폐기** (2026-08-21, `devoks-sdlc` `1.17.0 → 1.17.1`)
- **제거(완료됨)**: "`aware-react-app` 스모크테스트 스킬·에이전트 생성" — 이미 `[x]`로 종결돼 있었고 후속 과제도 아래 `new-smoke-test-draft` 항목에서 처리 완료. 실질 내용(프로젝트 소유 스모크 테스트가 왜 devoks-sdlc 밖에 있는지)은 `workflow-map` 표 A-1 "옵션" 행과 양 README §검증 체인에 이미 서술돼 있어 로드맵에서 빼도 유실 없음.
- **폐기 ①「구현자 세션 지속 — continuation 기반 PR그룹 단위 위임」**: 실효성이 낮다고 판단해 추적 중단. 현행 태스크 단위 cold-start + 인계 노트 방식을 유지한다. 이 항목을 가리키던 잔여 참조도 함께 제거 — `task-delegation.md` §윈도잉의 "roadmap의 continuation 도입 시 이 윈도잉은 상위 호환으로 완화된다" 1줄 삭제(윈도잉 규칙 자체는 불변, 폐기된 계획을 가리키는 forward-looking 주석만 제거 → `devoks-sdlc` patch bump). 로드맵 orchestration 항목의 Implement 절·파이프라인 다이어그램에 있던 continuation 언급도 `size` 라우팅으로 정리.
- **폐기 ②「진입점 일관화 검토(command vs skill)」**: 위 "`devoks-sdlc` 커맨드·스킬 통합" 항목과 정리 대상이 동일해 중복 → 그 항목의 "진입점 정책" 절로 흡수했다.
- **폐기 ③「plugin 버전 메타 정합」**: 플러그인별 개별 semver가 갈라지는 것을 문제로 보지 않기로 결정 — 플러그인마다 변경 빈도가 다른 것이 자연스럽고, 하네스 일괄 버전으로 묶으면 무변경 플러그인까지 재설치를 유발한다.
- **폐기 ④「MCP 서버 버전 고정 검토」·「MCP project-scope 표준화 검토」**: 공유 MCP는 `/devoks-core:setup-mcp`가 **user scope에 1회 설치**하는 현행 모델을 유지한다. 팀원 간 설치 시점 차이(`@latest` 드리프트)는 감수 가능한 수준으로 판단. 삭제해도 근거는 유실되지 않음 — 번들 방식을 쓰지 않는 이유(번들 MCP와 user-scope MCP는 병합되지 않고 별도 프로세스·다른 prefix로 공존해 중복·충돌)는 `plugins/devoks-core/commands/setup-mcp.md`(15~17행)와 `docs/mcp-setup-guide.md`(9·12행)에 이미 운영 문서로 남아 있다.

## **프로젝트 전용 검증 스킬 Draft 생성 스킬 신설 — `new-smoke-test-draft`(devoks-sdlc)** (2026-08-19, `devoks-sdlc` `1.16.1 → 1.17.0`)
- 배경: 프로젝트마다 라우트·화면 구조가 달라 devoks-sdlc가 범용 실행 스킬로 제공할 수 없다(`aware-react-app`이 프로젝트 자신의 `verify-app-smoke-test` 스킬을 직접 저작·관리하는 사례에서 확인 — 구 로드맵 항목은 2026-08-21 정리 시 제거). 그렇다고 매 프로젝트가 완전 백지에서 SKILL.md·체크리스트·리포트 템플릿 구조를 설계하게 두는 것도 비효율이라, 시작점만 생성해 주는 별도 스킬을 신설했다.
- **소유 플러그인 결정**: devoks-core(`setup-project-convention`의 preset 복사 인프라 재사용) 대신 **devoks-sdlc**로 결정 — preset 복사는 고정 템플릿을 그대로 옮기는 반면, 이 스킬은 검증 도메인 지식(스모크 테스트 모드·리포트 판정 체계)을 담은 산출물을 생성하므로 검증 스킬 계열(`verify-acceptance-test` 등)과 같은 플러그인에 있는 것이 SSOT 근접성이 높다고 판단.
- **이름 결정**: `new-ui-draft`/`new-feature-draft`와 같은 `new-<도메인>-draft` 계열로 `new-smoke-test-draft` 채택 — 이 저장소에서 "draft"는 "미완성 산출물"이 아니라 "한 번에 새 산출물을 직접 만든다"는 의미로 이미 쓰이고 있어 의미가 정확히 들어맞는다(`verify-*`는 검증을 실제로 수행한다는 뜻이라 이 스킬의 "생성만 하고 검증은 안 한다"는 성격과 어긋나 기각).
- **v1 스코프를 의도적으로 최소화**: (1) 코어(모드 1) 체크리스트는 실제 스캔 데이터로 채워 생성하고, 딥다이브(모드 2) 체크리스트도 **구조**(화면 목록·섹션 골격)는 함께 생성하되 실제 UX 시나리오 **본문**은 화면 이름·라우트만으로 지어낼 수 없어 TODO로 비워 둔다(2026-08-20 보강 — 최초엔 "표에 행을 추가하라"는 문장 하나로만 언급했으나, `aware-react-app`의 `verify-app-smoke-test`가 코어+딥다이브+리포트 3개 reference 파일로 구성된 실제 사례를 근거로 사용자가 "큰 구조를 갖추는 지시가 있어야 한다"고 지적해 딥다이브 체크리스트 파일 자체를 생성하도록 확장). (2) 전담 서브에이전트(`acceptance-test-runner`/`browser-visual-diff-capture`류 스크린샷·콘솔 바이트 격리 패턴)는 파일로 생성하지 않고, 대신 제안 경로·필수 frontmatter·**"tools: 화이트리스트에 실제 devoks-browser MCP 도구 이름을 빠뜨리면 에이전트가 조용히 차단된다"는 구체적 함정 경고**를 포함한 구조화된 지시로 대체한다(2026-08-20 보강 — 이 함정은 바로 위 "반복·동시 트리거 정합성 커버리지 신설" 항목에서 `acceptance-test-runner` 자신이 실제로 겪은 버그를 일반화한 것이라, 생성기가 대상 프로젝트의 실제 MCP tool 이름을 모른 채 frontmatter를 추측해 쓰면 같은 결함을 재현할 위험이 있어 파일 생성 대신 경고로 대체). (3) `project-convention-manage`류 provenance hash·drift 감지·재적용 관리 스킬은 만들지 않음 — 1회 생성 후 프로젝트가 전적으로 소유·유지보수하는 모델이라 동기화 의무 자체가 없다. 대신 생성된 SKILL.md의 `metadata.generatedBy`/`metadata.generatedFrom`에 생성기·소스 라우트 파일을 1회성 참고 정보로만 남긴다.
- **감지 원칙 재사용**: `setup-project-convention` Step 1의 "감지 결과는 추천 근거에만 사용, SSOT로 단정하지 않는다" 원칙을 그대로 적용 — React Router/Next.js/Expo Router·React Navigation 등 스택별 라우트 파일 후보를 스캔하되, 화면 목록은 반드시 사용자 확인을 거쳐 확정하고, 감지가 애매하면(후보 0개 또는 충돌하는 후보 2개 이상) 추측 대신 라우트 파일을 직접 지목하도록 요청한다.
- **템플릿 파일 배치**: 대상 프로젝트에 그대로 쓰이는 4개 템플릿(SKILL.md·코어 체크리스트·딥다이브 체크리스트·리포트)은 `feature-workflow-runner/assets/FRD.template.md`와 동일하게 `assets/`에 두고(`references/`는 생성기 자신의 절차 문서만), 플레이스홀더 표기도 FRD.template.md가 쓰는 꺾쇠괄호(`[[ORCA_RICH_MD:cebdf985fb4e1f8d51781f7c96ec2366:inline-html:%3Cfeature-slug%3E]]`류) 스타일을 그대로 따라 이 저장소에 없던 `{{...}}` 문법을 새로 들이지 않았다.
- **🟡 부수 발견·수정(2026-08-20, 실제 `aware-react-app`의 `verify-app-smoke-test` reference 4개 파일 전문 대조 감사에서 발견)**: 실제 파일은 화면마다 도메인 접두 ID(`WK-1`/`ST-1`/`PT-1`류)를 부여해 코어 체크리스트·딥다이브 체크리스트("기본 체크리스트 대응 ID" 컬럼)·리포트(화면별 결과 행) 3곳에서 동일 ID로 교차 참조하고, 리포트에는 도메인별 PASS/FAIL/BLOCKED 집계 표도 있었다 — 이 v1 생성기의 템플릿 3개(코어·딥다이브·리포트)에는 **ID 컬럼 자체가 없어** 교차 참조가 불가능했고 도메인 집계 표도 없었다. 이는 도메인 지식이 필요한 "내용 깊이" 문제(위 (1)번, 의도된 경계)와 달리 **라우트 경로 문자열만으로 기계적으로 채울 수 있는 정보**를 빠뜨린 생성기 자체 결함이라 수정 대상으로 판단. `references/screen-detection-heuristics.md`에 §4 "화면 ID 부여" 규칙을 신설(라우트의 첫 세그먼트를 도메인 키로 삼아 도메인이 2개 이상이면 `[[ORCA_RICH_MD:cebdf985fb4e1f8d51781f7c96ec2366:inline-html:%3CDOMAIN%3E]]-[[ORCA_RICH_MD:cebdf985fb4e1f8d51781f7c96ec2366:inline-html:%3CN%3E]]`, 1개면 `S-[[ORCA_RICH_MD:cebdf985fb4e1f8d51781f7c96ec2366:inline-html:%3CN%3E]]` — 업무 의미는 절대 추측하지 않는다)하고, 3개 템플릿 전부에 ID 컬럼과 도메인 집계 표를 추가했다.
- 반영: `plugins/devoks-sdlc/skills/new-smoke-test-draft/`(SKILL.md·`references/screen-detection-heuristics.md`(§4 ID 부여 규칙 신설로 §4~5 재배치)·`assets/`템플릿 4개(2026-08-20 `deep-dive-checklist.template.md` 추가 + 전체에 ID/도메인 집계 컬럼 보강)·`evals/evals.json` 신설/갱신), `plugins/devoks-sdlc/skills/workflow-map/SKILL.md`(표 A-1 "옵션" 행·표 B 재작성, `1.0.1 → 1.0.2`), `plugins/devoks-sdlc/.claude-plugin/plugin.json`(`1.16.1 → 1.17.0`), README.md·docs/README.ko.md(검증 체인 문단 재작성 + 스킬 카탈로그 표·단발 작업 목록에 행 추가).
- 후속 여지: 실제 설치 대상 프로젝트에서 1회 실행해 생성 결과가 `aware-react-app`의 `verify-app-smoke-test`와 실사용 관점에서 부합하는지 확인 필요(현재는 `evals/evals.json` 프롬프트 기반 동적 검증만 수행) — 6축 체크 동적 축(1·6)의 근본 한계(`enabledPlugins: {}`)는 `workflow-map` 신설 때와 동일.

## **반복·동시 트리거 정합성 커버리지 신설 — 심화 SSOT + SDLC 5단계 전개** (2026-08-19, `devoks-core` `1.2.3 → 1.3.0`, `devoks-sdlc` `1.15.1 → 1.16.0`, `devoks-git` `1.1.0 → 1.1.1`)
- 배경: 연타 시 수치 유실 버그의 근본원인 분석 결과, 전체 플러그인에서 관련 키워드 grep이 1건뿐이라 리뷰·테스트·검증 어디에서도 이 결함군을 잡지 못했다. 사건에서 관측된 3종(코얼레싱 부재·응답 역류·stale closure 갱신유실)에 더해, 같은 "연타" 행동에서 나오는 **중복 확정(C4)·응답 순서 뒤바뀜(C5)** 이 누락돼 있어 결함 클래스를 7종으로 확장했다.
- **아키텍처(4레이어)**: 심화 SSOT `refs/interaction-integrity.md` 신설(결함 7종·조작 의미 3분류 판별표·대응 패턴별 함정·검증 축 4개) → 소비처는 **판정 질문 + 결함 ID(C1~C7) 참조만**. 메커니즘 설명·패턴은 소비처에 복사 금지(§6에 인용 규칙 명문화) → 패턴이 바뀌어도 **고칠 파일은 L1 하나**.
- **과적용 방지**: §1을 AND 게이트(반복이 실제 사용 패턴인가 ∧ 상태 확정·I/O를 유발하는가) + **명시적 제외 예시**(표시만 바꾸는 조작·I/O 없는 단발 조작)로 설계. 대상이어도 §2 의미 분류로 해당 결함만 적용한다. 과다/과소 적용 비용이 대칭이라 정량 임계 대신 정성 판별 질문을 택했다.
- **전개 위치(SDLC 5단계)**: 스펙 `feature-frd-author`+`FRD.template.md` / 구현 `conventions/react-web`·`react-native`(+`android`·`ios`는 C4 1행) / 테스트 `test-quality-bar.md` §6 + `code-implementer` §6 인용 / 리뷰 `refs/code-review.md` 6곳 / 실동작검증 `verify-acceptance-test` 2곳 + `verify-data-flow`.
- **🔴 부수 발견·수정: `acceptance-test-runner` 에이전트의 MCP 도구 차단** — frontmatter `tools:`가 화이트리스트로 동작하는데 `Read, Bash, Edit, ToolSearch`만 있어, `scenario-execution.md`가 지시하는 `mcp__chrome-devtools-attach__*` 호출이 **에이전트 내부에서 전부 차단**돼 있었다(= verify-acceptance-test의 Phase 1~4 전체가 동작 불가). 형제 에이전트 `browser-visual-diff-capture`에서 **동일 결함을 `62a7d0a`(2026-07-29)로 이미 고쳤으나**, 그보다 먼저 추가돼 있던(`dcdb81e`, 2026-07-23) 이 에이전트에는 적용되지 않았다. `mcp__chrome-devtools-attach__*` 추가로 해소. permission은 `devoks-browser`의 `settings.permissions.allow`가 이미 커버(devoks-sdlc가 dependency로 보유). **재발 방지: 에이전트를 추가·수정할 때 그 에이전트가 읽는 스킬/reference의 `mcp__` 호출 지시와 frontmatter `tools:`를 항상 대조한다**(유지보수 스킬 Step 6에 해당하나, 에이전트-스킬 쌍 단위 대조는 명시돼 있지 않았다).
- 부수 수정 3건: (1) `code-implementer`가 `test-quality-bar.md`를 §7·§9만 인용해 **PLAN 인라인 테스트 경로로 케이스 설계 규칙이 전파되지 않던** 갭 — §6 인용 추가. (2) `verify-acceptance-test`가 최종값만 대조해 **코얼레싱 부재를 원리상 검출 못하던** 갭 — I/O 횟수 관측·대기 중 이탈 절차 추가(`list_network_requests` 도구 로드 포함). (3) react-web preset의 기존 pitfall "파생 가능한 값을 state로 중복 보관"과 신규 ref 원천 규칙의 표면적 충돌 — "단방향(ref → state)일 때만 허용" 경계 명시.
- **기각: `engineering-principles.md`에 원칙 추가(Coalesced Effects)** — 작업 중 추가했다가 철회했다. 사유 3가지: (1) 나머지 23개가 스택·도메인 무관 설계 원칙인데 이 항목만 "state에 즉시 반영하고 I/O는 코얼레싱하라"는 **구체 처방**이라 추상화 수준이 다르다(문장 길이도 2배). (2) 10번 `Idempotent Actions`와 부분 중복 — C4(중복 확정)는 사실상 그 원칙의 위반이다. (3) 이 문서는 frontmatter가 `alwaysApply: false` + "참조용 보관"이고 실제 소비도 `code-refactoring.md`가 이름으로 4개 인용하는 정도라, 한 줄 추가로 바뀌는 에이전트 동작이 없다. 반면 번호 삽입은 이후 전 항목 재번호를 강제한다 — **이득 0에 비용만 남는 변경**. 커버리지 손실은 없다(L1 SSOT + 5단계가 이미 담당). 재제안 시 위 3가지를 먼저 반박할 것.
- 상세 설계·근거: `~/.claude/plans/devoks-interaction-integrity-design.md`.

## **MCP 설치 명령 정합성 감사 — serena/playwright/codegraph 실제 동작과 불일치 3건 발견·수정** (2026-08-10, `devoks-core` `1.2.2 → 1.2.3`, `devoks-browser` `1.2.0 → 1.2.1`)
- 배경: 사용자가 "`setup-mcp.md`는 자체적으로 정상 동작하는 상태인가?"라고 물어 실제 `claude mcp list`/`claude plugin list` 등록 상태와 문서의 명령을 대조 검증했다. 이어서 사용자가 "이전엔 문제없던 가이드인데 변경한 기억이 없다"며 git 히스토리로 회귀 여부를 확인해 달라고 요청.
- **🔴 serena — 확정 버그(day 1부터)**: `claude mcp add serena --scope user -- uvx serena@latest --project ...`가 참조하는 PyPI `serena` 패키지는 이 도구(`oraios/serena` 코드 심볼탐색 에이전트)와 **무관한 별개 프로젝트**(AMQP 0-9-1 클라이언트, 작성자 Lura Skye)였다 — PyPI API로 직접 확인. 최초 커밋(`d194b65`, 2026-06-18)부터 한 번도 고쳐지지 않았다. 실제 동작 중인 serena는 공식 플러그인(`serena@claude-plugins-official`, 내부적으로 `uvx --from git+https://github.com/oraios/serena`)이었다.
- **🟠 playwright — 확정 버그(day 1부터)**: `/plugin install @playwright/playwright-mcp`는 존재하지 않는 참조 형식. `claude plugin list` 확인 결과 실제 등록은 `playwright@claude-plugins-official`(`<플러그인>@<마켓플레이스>` 형식, figma와 동일). 흥미롭게도 커밋 `58a1ad1`(2026-07-12)이 figma의 동일한 옛 형식(`@figma/figma-mcp`)을 `figma@claude-plugins-official`로 고치면서 **바로 옆 줄의 playwright는 그대로 두고 지나갔다** — 같은 파일 같은 라운드에서 형제 항목 하나만 놓친 사례.
- **🟡 codegraph — 부분 수정 후 전파 누락**: `setup-mcp.md`는 `58a1ad1`에서 `npm install -g colbymchenry/codegraph` + `codegraph serve --mcp`로 정정됐고 이는 실제 동작과 일치(로컬 확인: `@colbymchenry/codegraph@1.4.1`). 그러나 같은 플러그인의 `check-setup-state.sh`(SessionStart 훅 인라인 안내)와 `docs/mcp-setup-guide.md` §5는 갱신되지 않아, 각각 `npx -y codegraph-mcp@latest`·`npm install -g @codegraph/mcp-server`(플레이스홀더 주석 포함)라는 다른 명령을 안내하고 있었다.
- **파생 발견 — devoks-browser 자체에 동일 계열 버그**: `plugins/devoks-browser/skills/browser-devtools/SKILL.md`의 "환경 셋업" 절이 `/plugin install chrome-devtools-mcp@chrome-devtools-plugins`(존재하지 않는 마켓플레이스)로 수동 설치를 안내하고 있었는데, 이 안내는 커밋 `6d13a7a`(2026-06-16)에서 작성됐고 **바로 다음 날** `c026652`(2026-06-17)에서 `devoks-browser`가 `chrome-devtools-attach`를 `plugin.json`에 직접 번들하도록 바뀌면서 통째로 불필요해졌다 — 이후 약 2개월간 갱신 없이 방치. harness 문서가 아니라 **실제 설치되는 플러그인 산출물**이라 mcp-setup-guide.md 쪽 문제보다 영향이 크다.
- **결론(사용자 우려에 대한 답)**: 최근에 누가 실수로 고친 게 아니라, 이 4곳 모두 **애초에 검증 없이 작성됐거나(serena·playwright) 부분 수정이 다른 파일로 전파되지 않은(codegraph) 오래된 잠재 결함**이다 — git blame으로 각 라인의 최초/최종 수정 커밋을 확인해 회귀가 아님을 확정했다.
- 반영: `plugins/devoks-core/commands/setup-mcp.md`(serena를 Step 3→Step 4 플러그인 설치로 이동 + 사유 명시, playwright 참조 수정, `--project` 대신 런타임 `activate_project` 안내), `plugins/devoks-core/hooks/check-setup-state.sh`(serena·codegraph 인라인 안내 정정), `plugins/devoks-browser/skills/browser-devtools/SKILL.md`(수동 설치 절 전체 삭제 → "자동 번들, 별도 설치 불필요"로 교체), `docs/mcp-setup-guide.md`(§3-1 마켓플레이스명·§4 playwright·§5 codegraph·§6 serena·§8 context-mode 마켓플레이스명·하단 조합 예시 2곳 정정, 각 절에 SSOT 포인터 추가), `shared/setup/claude.json.template`(serena 블록 제거 → `_serena_note` 경고로 교체). `claude plugin validate --strict` 양 플러그인 통과, 전량 재검색으로 실제 안내문 중 잔존 오류 패턴 0건 확인(경고성 예시 텍스트만 남음).
- 의도적으로 변경하지 않음: context7 관련 명령(검증 결과 정확), figma 관련 명령(이미 정확), README/README.ko/marketplace.json/plugin-management.md(이 구체적 명령을 인용하지 않아 비대상 — grep 확인).

## **MCP 설치 가이드 이중 관리 재정의 — "SSOT-미러"가 아니라 "목적이 다른 별개 문서"로 재구성** (2026-08-10, `plugins/` 미변경 — 저장소 루트 문서만)
- 배경: `setup-mcp.md`(대상 프로젝트에 설치되는 실행형 지침) ↔ `mcp-setup-guide.md`(harness 저장소 자체의 유지보수자용 배경 설명)가 Chrome 디버그 명령을 inline 중복 보유하면서, "한쪽을 고치면 반드시 다른 쪽도 갱신한다"는 SSOT-미러 동기화 의무 주석을 달고 있었다.
- 사용자 지적으로 전제 자체를 재검토: 두 문서는 **목적이 다르다** — `plugins/*`는 설치·실행 대상 산출물(플러그인 루트 밖 참조 금지로 자기완결적이어야 함), `docs/*`는 harness 저장소 자신을 위한 유지보수자 참고 문서다. 우연히 같은 실행 명령을 담을 뿐, 하나가 다른 하나의 미러여서 동기화 의무를 지는 관계가 아니다 — 이 원칙은 `doc/*` ↔ `plugins/*` 전반에 적용된다.
- 실제로 이 원칙이 이미 지켜지던 곳도 확인: `setup-mcp.md` 11행은 이미 "`docs/mcp-setup-guide.md`는 harness 저장소 자체 전용, 대상 프로젝트엔 미설치 — 이 커맨드 실행에 필요한 내용을 그 문서에 미루지 않는다"고 명시하고 있었다. 위반은 `mcp-setup-guide.md` 쪽의 "동기화 의무" 주석 하나뿐이었다(`code-analyze-module.md`의 `docs/` 언급은 대상 프로젝트 자신의 문서를 가리키는 다른 맥락, `orchestration-run/SKILL.md`의 `docs/orchestration-design.md` 인용은 "(유지보수자용)" 라벨이 이미 붙어 있어 문제 없음 — grep으로 전량 확인).
- 반영: `docs/mcp-setup-guide.md` §3-3의 "한쪽을 고치면 반드시 다른 쪽도 갱신한다" 문구를 "목적이 달라 SSOT-미러 관계가 아니다 — 동기화 의무 없이 각자 독립적으로 고친다"로 교체. `setup-mcp.md`는 변경 없음(이미 정확한 서술 보유). `plugins/` 미변경이므로 버전 bump 비대상.
- 후속 여지: "`doc/*`와 `plugins/*`는 목적이 다르다"는 원칙을 이번엔 이 한 쌍에만 적용했다 — 다른 `doc/*` ↔ `plugins/*` 쌍에 유사한 오류가 있는지의 전면 감사는 이번 스코프 밖(요청 시 별도 진행).

## **FRD §4 복잡도 임계 신호 목록 SSOT 수렴** (2026-08-10, `devoks-sdlc` `1.15.0 → 1.15.1`)
- 미러 3곳(`feature-workflow-runner/SKILL.md` 핵심 원칙 절 · `feature-frd-author/SKILL.md` 절차 6 · `assets/FRD.template.md` §4 안내 주석)의 신호 인라인 나열을 제거하고 "복잡도 임계 초과 시(신호 목록·기준: `design-spec.md`)" 포인터로 축약 — 로드맵이 제시한 두 방향("전면 제거" vs "축약 표기 유지") 중 전면 제거를 채택했다. 3곳 모두 SSOT 링크가 이미 인접해 있어 정보 손실이 미미한 반면, 2026-07-30에 실제로 4곳 수동 동기화가 필요했던 drift 표면이 이번 개정으로 사라진다.
- SSOT(`design-spec.md`)는 무변경. `claude plugin validate --strict` 통과, grep으로 SSOT 외 잔존 나열 0건 확인.
- 반영: `skills/feature-workflow-runner/SKILL.md`(`1.6.0 → 1.6.1`), `skills/feature-frd-author/SKILL.md`(`1.2.0 → 1.2.1`), `skills/feature-workflow-runner/assets/FRD.template.md`, `plugin.json`. README/README.ko/marketplace.json은 스킬 이름·description 불변이라 비대상.

## **심각도 분류 SSOT 통합** (2026-08-10, `devoks-sdlc` `1.15.0 → 1.15.1`, 위 FRD §4 항목과 같은 라운드)
- 재조사 결과 `code-review`·`code-security-review`는 2026-07-20에 이미 `.claude/refs/code-review.md §8`을 SSOT로 참조 중이었음을 확인(로드맵 기록이 낡아 있었다) — 실제 미반영은 `verify-requirements`·`test-run-triage` 2곳.
- `verify-requirements`의 "V3. 심각도 판정 기준" 표는 일반 SSOT의 **도메인 특수화**(요구사항 커버리지 갭 맥락)라 내용 삭제는 부적절 — 표 삭제 대신 "SSOT는 §8, 아래는 그 맥락 특수화"임을 명시하는 1줄만 추가해 정의가 갈라진 게 아니라 좁혀진 것임을 밝혔다. `test-run-triage`는 정의 자체가 없이 이모지만 표에 있었으므로 참고 기준 문서 절에 SSOT 포인터 1줄만 추가.
- 반영: `skills/verify-requirements/SKILL.md`(`1.0.1 → 1.0.2`), `skills/test-run-triage/SKILL.md`(`1.1.0 → 1.1.1`), `plugin.json`.

## `**workflow-map` 스킬 신설 — SDLC 흐름·진입점 조회 맵 + README 파이프라인 차트** (2026-08-07, `devoks-sdlc` `1.13.0 → 1.14.0`)
- 배경: HITL 작업 중 "지금 어디쯤이고 다음에 뭘 부르나"를 즉시 답하는 진입점이 없었다. 흐름 정보가 세 곳에 흩어져 있었고 어느 것도 그 질문에 답하지 못했다 — README 카탈로그는 **평면 나열**이라 순서가 없고 harness 저장소 문서라 설치 대상 프로젝트에서 접근 불가, `post-implementation-checklist.md`는 **검증→커밋→PR 꼬리 부분만** 담으며 `feature-workflow-runner` 실행 중에만 로드, 각 SKILL.md의 "관련 스킬" 문구는 인접 1~2개만 가리킨다.
- 문서가 아니라 **스킬**로 만든 이유: 설치된 대상 프로젝트에서 동작하려면 플러그인 루트 안에 있어야 하고(루트 밖 참조 금지), 커맨드와 달리 스킬은 에이전트가 "다음 단계 제안" 근거로 스스로 참조할 수 있다. 팀의 스킬 우선 방향과도 일치.
- 설계 결정: (1) **정적 표만** — 진행 상태 판정은 `PLAN.md` 체크박스가 이미 SSOT라 중복 로직을 만들지 않는다. (2) **얕게 담고 링크** — 단계 순서·진입점만 SSOT로 갖고 조건·절차는 `post-implementation-checklist.md`에 위임(그 문서가 이긴다고 본문에 명시). 심각도 분류·FRD §4 임계 신호에서 겪은 인라인 복제 drift를 반복하지 않기 위함. (3) **실제 흐름 전체 범위** — devoks-core(0단계)·devoks-git(5단계)·devoks-browser(4-4)를 포함하되 prefix로 출처 표기, 미설치 시 생략 안내.
- 파생 발견: `new-feature-draft`/`new-feature-github-issue` 커맨드가 `feature-workflow-runner`를 **호출하지 않고**(`branch-issue-precheck.md` 참조만 공유) 기능 구현 진입 경로가 사실상 둘로 병존한다. workflow-map 표 B에 "산출물 없는 간이 구현"으로 성격을 명시해 당장의 혼란은 덮었으나, 통합/정리 여부는 위 "`devoks-sdlc` 커맨드·스킬 통합" 항목에서 결정해야 한다.
- 반영: README.md·docs/README.ko.md에 mermaid 파이프라인 차트 섹션 신설(스킬 카탈로그 **앞**에 배치 — 평면 나열을 읽기 전에 순서를 먼저 보게), 양 README 스킬 표에 `workflow-map` 추가, 위 "카탈로그 자동 생성" 항목에 표면 추가 기록.
- 미완: 6축 스킬 품질 체크의 **동적 축(1·6)** — 이 저장소는 `enabledPlugins: {}`라 어떤 플러그인도 활성화하지 않아 신규 스킬을 세션에서 트리거할 수 없다. publish + 재설치 후 `evals/evals.json` 2케이스로 스모크 필요.

## **harness 유지보수 체크표(`workflow-checklist.md`) §4 devoks-sdlc 절 사실 정정** (2026-07-30, 플러그인 번들 외부 — 버전 bump 비대상)
- 위 `size` 개정의 커밋 전 자체 재감사 중 발견. 이 문서는 devoks-sdlc 변경 시 "영향 범위가 가장 넓다"고 경고하는 근거인데 두 곳이 틀려 있었다.
- ⑴ **수치 drift**: "skill 10 + command 8 + agent 2"로 기재됐으나 실제는 skill 11 + command 9 + agent 5. 숫자를 갱신하는 대신 **하드코딩을 제거**하고 확인 명령(`ls skills/*/ commands/*.md agents/*.md`)을 남겼다 — 손으로 유지하는 개수는 반드시 다시 drift한다(당시엔 같은 이유로 "카탈로그 자동 생성(drift 방지)" 항목을 두고 있었으나, 그 항목은 2026-08-21 폐기됐다 — 위 폐기 ① 참고. 하드코딩 제거라는 이 조치 자체는 유효하다).
- ⑵ **사실 오류**: "`code-reviewer`/`code-security-reviewer` **agent**가 agent-internal only"라고 서술했으나 반대다 — 그 둘은 커맨드·사용자 요청의 **진입점**(직접 트리거 가능)이고, agent-internal인 agent는 `code-implementer`·`acceptance-test-runner`다. agent-internal인 것은 동명의 **skill**(`code-review`/`code-security-review`)이다. skill/agent 층을 혼동한 서술이라 감사자가 잘못된 기준으로 README를 점검하게 된다 → 세 갈래(agent-internal skill / agent-internal agent / 직접 트리거 가능 agent)로 분리 기재하고 확인 grep을 붙였다.
- 반영: `.claude/skills/devoks-plugin-maintenance/references/workflow-checklist.md`. `plugins/` 미변경이므로 어떤 플러그인도 버전 bump 비대상.

## `**size` 마커 부여 기준·위임 라우팅 개정 — 경계선을 `S`(직접) 대신 `M`(위임)으로 기울임 + `L` 라우팅 비단조성 해소** (2026-07-30, `devoks-sdlc` `1.12.0 → 1.13.0`)
- 배경(실사례): Aware 저장소 "추출 보정 3회화"(이슈 #43, PR #44)에서 구현 Task 5개가 전부 `size: S`로 부여돼 세션 모델(Fable 5, $10/$50 per MTok)이 직접 구현. TASK-002/003은 "구현 1파일 + colocated 테스트 1파일, FRD에 수식 단위로 스펙 확정"으로 `M` 기본값("파일 1~3개, 스펙 확정")에 해당했으나, `task-delegation.md` 손익분기의 **"잔여 Task ≤3개이거나 단일 모듈·단일 PR이면 `S`를 넉넉히 부여"** 조항이 `S` 판정 근거로 확대 적용된 것이 직접 원인.
- 확정 원칙: **스펙이 닫혀 있으면 위임(`M`), 판단·설계가 필요하면 직접** — 기존 공통 예외 ③("스펙 미완결 → 직접")과 대칭을 이루는 축. `code-implementer`는 `model: sonnet` 고정이라 스펙이 닫힌 기계적 구현을 상위 모델로 직접 해도 충실도 이득이 없는 반면 단가·rate limit 소모는 큼 — 상위 모델은 판단 레이어(분석·FRD 정련·설계 결정·리포트 판정)에 남긴다.
- `S` 정의를 **닫힌 열거**로 축소(순수 타입/상수 정의·설정값 변경·문구/주석 수정·단순 re-export, `test: skip`). "목록에 없으면 `M`" 구조가 경계선을 기본값으로 강제한다. 새 규칙 `**test: required` ⇒ 최소 `M`**(단방향 필요조건 — `skip`이어도 규모가 있으면 `M`).
- **열린 결정 4건의 판단**: ⑴ colocated 테스트 파일 수 산정은 논쟁 자체를 폐기 — 파일 수는 프록시일 뿐이고 위임 순이득의 실제 원천("검증 출력이 메인 컨텍스트에 적재되는가")은 `test` 마커가 직접 표현하므로 4번 규칙으로 흡수. ⑵ 정량 임계(diff ≤30줄 등) **미도입** — PLAN 작성 시점엔 추정치라 이번 오배정과 동일한 실패 모드(자의적 근거의 확대 적용)를 재생산하고, 대신 닫힌 열거 + "새 분기·상태·런타임 동작을 만들지 않는다"는 구조적 판별식을 채택. ⑶ 세션 모델 조건부 규칙 **미도입** — `size`는 PLAN 작성 시점에 고정되는데 실행 세션 모델은 그때 미확정이고 재개 시 바뀔 수 있어, 조건부화하면 마커 안정성(즉흥 판단 제거라는 존재 이유)이 깨짐. 모델 이득은 규범이 아닌 손익분기 서술로만 유지. ⑷ `test: required` ⇒ 최소 `M` **채택** — 새 `S` 정의가 기존 `test: skip` 기준 목록의 진부분집합이라 명문화 비용 0.
- **손익분기 조항의 우회로 2곳을 함께 축소**(제안 단계에서 발견, 사용자 승인): ⒜ `task-pr-splitting.md`·`task-delegation.md`의 ≤3개 조항을 "이미 `S` 요건을 충족한 Task끼리의 tie-breaker"로 격하하고 "`M` 기본값 Task를 `S`로 끌어내리는 근거로 쓰지 않는다"를 명시. ⒝ `progress-tracking.md` 재개 절차 5항의 **런타임 판본**("잔여 3개 이하면 남은 `M`도 직접 구현 우선 검토") — 마커를 고치지 않고 라우팅만 뒤집어 ⒜의 취지가 그대로 새는 지점이라, "잔여량은 `M`을 직접으로 뒤집는 근거가 아니다"로 반전. ⒞ `task-delegation.md` 손익분기 표의 모델 조건부 행("세션이 opus/fable이면 `S` 임계를 보수적으로")은 결정 ⑶과 충돌하고 구 `S` 정의(함수 1~2개)를 인용하고 있어 제거 — 유효 내용(cold-start 재독 오버헤드는 모델 무관 존재)은 서술 문단에 이미 있음.
- 안티패턴 노트 2개("애매하면 `M` 남용"/"귀찮아서 skip")는 **유지**(방향만 바꾸는 개정이지 균형 장치 제거가 아님). 단 노트 ①의 `S` 후보 예시는 구 정의("조건부 렌더링·단순 토글류")를 인용해 새 규칙과 충돌하므로 새 열거로 교체. 반영 중 `순수 타입/상수 정의`가 `S` 열거에서 빠지면 예시·템플릿에 유효한 `S`가 하나도 남지 않아 노트 ①이 무근거가 되는 문제를 발견해 명시적으로 포함(`test: skip` 기준 목록과의 정합).
- 예시·템플릿의 `S` + `test: required` 조합(새 규칙 위반) 정정: `example-walkthrough.md` TASK-005(조건부 토스트)·TASK-012(재시도 폴백), `PLAN.template.md` TASK-004(조건부 렌더링)·TASK-011(에러/재시도) → 모두 `M`. 각 예시에 `S`는 타입/상수 Task 1개만 남는다.
- **후속 발견 — `L` 라우팅 비단조성(같은 라운드에서 함께 개정)**: 라우팅이 규모에 대해 비단조였다(`S`→직접, `M`→위임, `L`→직접). 규모가 커질수록 위임 이득이 커지는데(cold-start 고정비 대비 본작업 비례 이득) 못 쪼개는 `L`은 정의상 본작업이 가장 크고 위임 이득이 최대인 지점인데도 가장 비싼 모델(세션 모델)로 갔다.
  - **진단(층 1)**: 원인은 "L이 크니까 직접"이 아니라 `**L` 부여 기준이 이질적인 두 축을 OR로 묶은 것** — ⑴ 규모 축(파일 3개 초과, 양적) ⑵ **판단 축**(설계 변경·인터페이스 파급, 질적). 두 축은 위 확정 원칙에서 정반대 결론을 요구한다(스펙이 닫혔으면 위임 / 판단이 필요하면 직접). 판단 축 `L`은 실은 공통 예외 ③과 같은 축이라 이미 커버되고 있었고 **다른 축만 잘못된 출구로 나가고 있었다.** 따라서 필요한 것은 새 규칙이 아니라 **기존 원칙의 누락된 적용**이었다.
  - **개정(A안)**: 라우팅 표 `L` 행을 사유별 2분기로 — 판단 축 → 메인 루프 직접 / 스펙 닫힘 축 → 위임(스코프 초과 시 런타임 보정의 blocked가 안전장치). 부여 측은 "쪼갤 수 없으면 §1에 사유 1줄"이라는 **기존 의무에 어느 축인지 밝히도록** 한 구절만 추가 — 라우팅은 그 기록을 읽을 뿐 새 판단을 하지 않으므로 `test: required ⇒ 최소 M`과 동일한 **"판단 비용 0 게이트"** 패턴이 된다. `PLAN.template.md` §1에 해당 슬롯이 없어 A안이 실제로 동작하지 않으므로 선택 bullet(`size: L` 잔존 사유)을 신설했다.
  - **기각**: ⒝ 못 쪼개는 `L`을 AskUserQuestion으로 확인 — "쪼갤 수 없는 `L`"은 정의상 사용자가 결정할 것이 없고(§1에 사유 기록됨) HITL 마찰만 늘어 실익 낮음. ⒞ `L` 마커 폐기 후 `M`+분해 플래그로 통합 — 비단조성 원천은 제거되나 템플릿·예시·각 SKILL.md 요약까지 파급되어 "문서 구조·SSOT 분담 유지" 제약 초과.
- **후속 발견 2 — `L` 부여 기준의 파일 수 지표 폐기(같은 라운드, 사용자 지적으로 발견)**: 층 1을 고친 뒤에도 규모 축의 **측정 지표**가 "파일 3개 초과"로 남아 있었다. 사용자 지적 — "수정될 파일 개수는 중요하지 않다. 실제로 중요한 것은 구현 시 판단이 필요한지, 로직·테스트·인터페이스 중 무엇이 변경되는지다. 파일 1개라도 그것들이 바뀌면 크다. 사이즈가 파일 수량에 비례하지 않는다."
  - **진단(층 2)**: 파일 수는 **신뢰성은 있고 타당성이 없는** 대리지표 — "세기 쉬워서" 쓰였을 뿐 `size`가 예측해야 하는 값(재독 범위·검증 출력 크기)과 상관이 약하다. 양방향 반례: ⑴ 파일 1개인데 공용 시그니처·상태 머신·데이터 계약 변경 → 전 호출부 재독/테스트 폭발/마이그레이션 판단 ⑵ 파일 5개인데 rename·import 경로 일괄 수정 → 판단 0·재독 얕음·위임 최적. 결정 ⑵가 diff 라인 수를 기각한 이유("작성 시점 추정치")가 파일 수에는 적용되지 않아 살아남았던 것이며, 신뢰성마저 완전하지 않다(`file:`은 디렉터리 표기를 허용하고 colocated 테스트는 보통 미기재 → **라우팅이 `file:` 기재 정확도에 종속**). 또한 결정 ⑴("colocated 테스트 파일 수 산정 논쟁 폐기")은 `S` 판정에서만 해소됐고 M/L 경계에서는 그대로 재발했다(컴포넌트+훅+스타일 3개 + 테스트 1개 = 4개 → `L`로 튐).
  - **핵심 관찰**: 정성적 의도는 **이미 산문에 있었다** — 표 바로 아래에 "`L`이 남아 있는 PLAN은 분해 3원칙 위반 가능성이 높다"고 적혀 있었고 표만 틀린 자로 재고 있었다. 따라서 개정은 새 기준 도입이 아니라 **표를 산문에 맞추는 일**이다. 그리고 사용자가 지목한 세 성질 중 테스트는 `test` 마커, 인터페이스는 `L` 판단 축에 이미 인코딩돼 있고 **빈 칸은 "로직" 하나뿐**이었는데 그 자리를 파일 수가 차지하고 있었다 — 산문이 말한 "관심사가 둘 이상 섞였는가"로 채웠다.
  - **개정**: `L` 부여 기준을 "**관심사가 둘 이상 섞였거나**(분해 3원칙 ①단일 위반) **설계 변경·인터페이스 파급**이 있는 Task"로 교체하고, 파일 수는 "판정 기준이 아니라 위반을 의심하게 하는 **참고 신호**"로 격하(권장 크기 문구에도 "`size` 판정 기준이 아니다" 명시). A안의 축 이름을 **규모 축 → 스펙 닫힘 축**(관심사가 얽혔지만 각각의 스펙은 확정됨)으로 정렬 — A안은 무효화되지 않고 **전제가 정확해졌다**("파일이 많다"는 위임 근거로 빈약했으나 "관심사가 얽혔지만 스펙은 닫혔다"는 정확한 근거).
  - **부수 효과**: 이 개정으로 **파일 수가 `size` 체계 전체에서 사라졌다**(`S`는 같은 라운드에 이미 정성화). 결정 ⑵의 논리가 S/M/L 세 마커에 일관 적용된 상태가 됐다 — 앞서 "남은 리스크: 정량 기준의 비대칭"으로 기록했던 항목이 이로써 해소됨.
  - **트레이드오프**: 파일 수는 기계적으로 셀 수 있어 `feature-plan-author` 완료 기준의 자동 점검이 쉬웠고, 정성 기준은 그것이 안 된다. 다만 애초에 잘못 재던 값이라 자동 점검의 정확도 자체가 낮았고, 실제 안전장치는 런타임 보정(blocked)이며, 파일 수를 "참고 신호"로 남겨 의심 트리거는 유지된다 — 순손실은 작다고 판단.
- **후속 발견 3 — FRD §4 복잡도 임계 보강(같은 라운드, "파일 3개도 같은 대리지표 문제 아닌가" 질문에서 R&amp;D)**: `size`에서 파일 수를 폐기한 논리를 §4 임계에 그대로 옮기면 **틀린다**는 결론. 반사적 적용을 기각한 근거를 남긴다.
  - **출처 확인**: `design-spec.md`의 임계 신호는 이 문서 고유값이 아니라 `**plugins/devoks-core/rules/agent-principles.md:21` "Ask Before Expanding Scope"의 미러**임을 문서가 스스로 선언하고 있었다(그 rule은 대상 프로젝트에 실제 복사되는 base rule 2개 중 하나). 임계를 건드리면 크로스 플러그인 변경이거나 선언된 미러 관계를 깨는 drift가 된다.
  - **진단**: 원본 게이트는 **"사용자에게 스코프 확인을 받아라"**(blast radius)용이고 §4는 **"설계를 문서로 고정하라"**(구조 결정 유무)용이다 — **다른 목적의 기준을 차용**한 것이며, 이번 세션에서 세 번째로 반복된 같은 패턴(손익분기 조항 확대 적용 → `L` 두 축 OR → 이번). 파일 수가 어긋나는 것도 맞다(파일 5개 rename = 구조 결정 0인데 초과 판정 / 훅 1개 안에서 상태 소유 위치 변경 = §4.2의 핵심인데 단순 판정).
  - **그런데 `size`와 결론이 다른 이유 — 오류 비용의 비대칭이 반대다**: `size`는 과다·과소 위임 모두 실비가 발생해 **대칭**이므로 정확도가 필요했고 정성 전환이 정당했다. §4 임계는 과다 트리거가 토큰+HITL 1회로 끝나는 반면 과소 트리거는 PLAN이 임의 구조로 분해되는 비용을 내므로 **비대칭** — **과다 트리거가 안전한 방향**이다. 게다가 §4는 사용자와 대화하는 FRD 저작 단계에서 작동해 오판을 즉시 교정할 수 있고, `size`처럼 실행 라우팅에 자동 집행되지 않는다. 따라서 느슨한 정량 임계는 해악이 아니라 **안전판**으로 작동한다. 남는 실질 문제는 false negative 하나뿐이었다.
  - **개정(안 A — 제거 대신 보강)**: ⑴ 임계 신호에 **"상태·데이터의 소유 위치가 새로 정해지거나 바뀜"** 추가 — §4.2가 스스로 핵심이라 밝힌 질문을 신호로 승격(`L` 개정과 같은 "문서 안에 이미 있는 것을 신호화" 패턴), 파일 1개짜리 false negative를 잡는다. ⑵ `파일 3개 초과`에 **"기계적 일괄 변경(rename·import 경로·동일 패턴 반복 추가)은 해당 없음"** 한정구 — false positive만 깎고 임계는 유지해 미러 선언을 깨지 않는다. ⑶ `단순` 행에 "위 신호가 하나라도 있으면 단순이 아니다"를 명시(기존 AND 조건이 암묵적이었음). ⑷ 원본과의 차이가 **의도된 것**임을 design-spec에 1줄로 박아 미래 유지보수자가 "동일하게" 되돌리지 못하게 했다.
  - **기각(안 B)**: `파일 3개 초과`를 참고 신호로 격하하고 미러 선언을 끊는 정성 전환 — 과다 트리거가 안전한 게이트에서 안전판을 제거하고 base rule과의 선언된 관계를 끊어 drift 관리 부담을 만든다. 비용 &gt; 이득.
  - `**devoks-core` 미변경**: `agent-principles.md`의 "more than 3 files"는 원래 목적(blast radius → 스코프 확인)에서 정량이 오히려 적합하고, base rule로 전 대상 프로젝트에 배포되는 SSOT라 파급이 크다 — 유지.
- **남은 리스크**: 위임한 스펙 닫힘 축 `L`이 blocked로 돌아오면 cold-start 1회 헛지불. `L`은 설계상 드물고 blocked 리포트가 부분 변경 파일 목록을 은폐 금지로 요구하므로 인수 비용은 낮다.
- 반영: `skills/feature-workflow-runner/references/task-pr-splitting.md`(부여 기준 SSOT — `size` 표·`S` 필요조건·손익분기 tie-breaker·`L` 정성 기준 전환·권장 크기 문구의 판정 기준 부인·`L` 사유 축 명시)·`references/task-delegation.md`(라우팅 SSOT — 원칙·단가 다운시프트·손익분기 표·`L` 행 2분기)·`references/progress-tracking.md`·`references/example-walkthrough.md`·`assets/PLAN.template.md`(`size` 설명·예시 마커·§1 `L` 잔존 사유 슬롯), `skills/feature-workflow-runner/SKILL.md`(Phase 3 요약의 `L` 문구, `metadata.version` `1.5.0 → 1.5.1`), `skills/feature-plan-author/SKILL.md`(`size` 분포 자기점검 양방향화 + `L` 축 명시 확인, `1.2.0 → 1.2.1`), `skills/feature-plan-executor/SKILL.md`(라우팅 절의 `L` 문구, `1.5.0 → 1.5.1`), `skills/feature-workflow-runner/references/design-spec.md`·`assets/FRD.template.md`·`skills/feature-frd-author/SKILL.md`(§4 복잡도 임계 보강 — 소유 위치 신호 추가·기계적 일괄 변경 한정구·단순 행 AND 조건 명시, `1.1.0 → 1.1.1`), `plugin.json`.
- 의도적으로 변경하지 않음: `feature-plan-author`/`feature-plan-executor`의 `references/` 사본 — 존재하지 않고 `../feature-workflow-runner/references/`를 상대 참조하므로 SSOT 1곳 수정으로 전파됨. 두 스킬의 `description`에 있는 size 요약("S 직접·M 위임·L 분해 재검토")은 개괄 표현이라 그대로 유효(트리거 조건 불변 — 동적 eval 생략 근거). `README.md`/`docs/README.ko.md`/`marketplace.json`은 스킬 목록·description 불변이라 비대상.
- 6축 스킬 품질 체크리스트: 정적 축만 적용 — 축2(참조 실존) 변경 4개 스킬의 `references/*.md` 언급 27건 전량 실존 확인, 축3(`evals/evals.json`)은 변경 4개 중 `feature-workflow-runner`만 보유하고 `feature-plan-author`/`feature-plan-executor`/`feature-frd-author` **3개가 기존 공백**(이번 변경으로 생긴 것 아님 — "evals 하니스 확대" 항목 범위), 축4(MCP 의존 없음), 축5(`../../` 플러그인 루트 탈출 0건 — 스킬 간 `../feature-workflow-runner/` 공유 참조는 루트 내부라 안전). 동적 축(1·6)은 description·트리거 조건 불변이라 생략.
- **커밋 전 자체 재감사에서 발견·수정(같은 라운드)**: ⑴ `feature-plan-author/SKILL.md` 완료 기준이 `S` 열거를 SSOT(`task-pr-splitting.md`) 밖에 **복제**하고 있어 참조로 축약(열거를 여기 복제하지 않는다는 문구를 함께 박음) — 이 저장소가 "심각도 분류 SSOT 통합"을 별도 항목으로 둘 만큼 경계하는 패턴과 충돌했다. ⑵ `task-pr-splitting.md`의 `S` 필요조건 bullet이 "`skip`이어도 **규모가 있으면** `M`"이라고 써서, 같은 파일에서 방금 폐기한 양적 지표를 되살리는 자기모순이었다 → "위 `S` 열거에 해당하지 않으면 `M`"으로 정정. ⑶ 첫 보고에서 `patch`로 판정했으나 **라우팅 결과가 실제로 뒤집히는 변경**이라 소비자에게 신호가 필요하다고 판단해 `minor`로 승격(`1.12.1 → 1.13.0`, 스킬 metadata도 minor). ⑷ 재감사 자체가 스킬이 지정한 상세 체크표(`references/workflow-checklist.md`)를 첫 라운드에 읽지 않고 진행했던 절차 누락을 드러냈다 — 축 2/3/5의 명시된 grep 절차와 §4 devoks-sdlc 특수 케이스는 재감사에서야 실행됐다.

## **실동작 인수 검증 스킬 신설 — `verify-acceptance-test`(+ `acceptance-test-runner` 에이전트), `devoks-browser` 의존성 추가** (2026-07-23, `devoks-sdlc` `1.9.0 → 1.10.0`)
- 배경: aware-react-app 세션에서 "추출설정 기계보정 완료 마크" 기능이 계획→구현→유닛테스트 39건→코드리뷰까지 전부 통과했는데도, 브라우저 실동작 검증 단계에서만 (a) 의존 DB 필드가 실환경에서 `null`이라 기능이 발동 자체를 안 하는 데이터 리얼리즘 문제와 (b) 에뮬레이터가 목표 상태를 재현 못해 임시 패치가 필요했던 인프라 갭이 드러남. lint/유닛테스트/코드리뷰가 잡지 못하는 "실데이터 정합"·"UI 조작→영속의 종단 동작" 갭을 메우는 스킬로 신설.
- 조사 결과 제안된 5개 항목(P1~P5) 중 상당수가 이미 커버돼 있었음: TEMP 패치 회수 규약(`verify-data-flow`의 `[[ORCA_RICH_MD:cebdf985fb4e1f8d51781f7c96ec2366:inline-html:%3CAuditMarker%3E]]`+grep 전량 회수)은 이미 완비돼 참조만 걸었고, "실행 단계 마지막 자동 게이트"화는 이 저장소가 이미 확정한 "제안이지 오케스트레이션이 아니다" 원칙(`post-implementation-checklist.md`, 자동 게이트는 `devoks-sdlc-orchestration` 로드맵 항목 소관)과 충돌해 게이트가 아니라 체크리스트 항목으로 편입. 데이터 리얼리즘 체크는 `verify-requirements`가 이미 "데이터 정합성 실측은 verify-data-flow 소관"이라 자기 범위를 그어둬 그 대신 `feature-frd-author`의 Edge Case 작성 단계에 배치.
- 신규 스킬 위치를 devoks-sdlc로 결정(사용자 확인) — 실제 앱을 구동해 검증하는 것은 SDLC 검증 영역이고 devoks-browser는 Chrome DevTools MCP 연동·디버깅 전용 역할로 분리 유지. `browser-visual-diff → devoks-sdlc:verify-visual-diff` 이전이 보류된 사유("기존 스킬+캡처 에이전트+references 통째 이전 비용")와는 다른 케이스임을 확인 — 새 스킬이 `dependencies`로 devoks-browser를 선언하는 것은 devoks-browser가 devoks-core에 의존하는 것과 동일한 이미 검증된 패턴이라 새 결합 문제를 만들지 않음(공식 문서 `plugin-dependencies`의 `deploy-kit`↔`secrets-vault` 예시로 MCP 도구가 의존성만으로 그대로 호출 가능함을 확인, 별도 permission 중복 선언 불필요).
- `verify-data-flow`(레이어별 계측·3중 대조)와 경계 분리: 이 스킬은 UI 조작 주도·1회성 최종 상태 확인 중심이며, 다층 계측이 필요하면 리포트에서 `verify-data-flow` 호출을 제안하고 중복 구현하지 않음. `browser-visual-diff`↔`browser-visual-diff-capture` 패턴(슬롯 합의는 메인 루프, 실행은 스크린샷/콘솔 바이트 격리용 서브에이전트)을 그대로 재사용.
- 6축 스킬 품질 체크리스트 전체 적용(신규 skill, blocking) — 정적 축(2·3·4·5·6) 확인 완료, 동적 축(1·6)은 서브에이전트 2건(AC 선별 케이스, devoks-browser 미설치 케이스)을 실제 실행해 description↔동작 일치 확인(둘 다 전 항목 PASS). 로컬 플러그인 소스 수정이 실행 세션에 반영되려면 push→marketplace update→재설치가 필요한 기존 갭(2026-07-20 기록) 때문에, 동적 검증은 설치된 스킬 트리거 대신 SKILL.md를 직접 따르게 하는 방식으로 수행.
- **체크리스트 내 순서 재검토(같은 날 후속)**: 처음엔 표 맨 끝(8번, PR 이후)에 붙였다가, 커밋 전 검증이어야 한다는 지적으로 "요구사항→데이터 흐름→UI→코드리뷰" 뒤(항목 2)로 옮김 → "코드 리뷰는 정적·저비용이라 구조적 문제를 먼저 걸러야 라이브 검증(데이터 흐름·UI·실동작) 낭비가 없다"는 지적으로 코드 리뷰를 항목 2로 앞당김 → "`browser-visual-diff`는 Phase 5에서 레이아웃 상수·토큰 코드를 실제로 고치므로, 그 변경까지 반영된 최종 코드를 실동작 검증이 봐야 한다"는 지적으로 최종 순서를 **요구사항→코드리뷰→데이터 흐름→UI 시각 품질→브라우저 실동작 검증(커밋 직전 최종 게이트)→테스트 회귀→커밋→PR**로 확정. 원칙: 코드 변경을 유발할 수 있는 정적/라이브 검증은 앞에, "지금 커밋될 코드가 실제로 동작하는가"를 묻는 최종 확인은 그 모든 변경이 반영된 뒤 가장 마지막(커밋 직전)에 둔다.
- 순서 재배치 과정에서 `feature-workflow-runner/SKILL.md`·`feature-plan-executor/SKILL.md`의 마무리 절 요약 문구("표준 메뉴" 나열)가 신규 항목을 빠뜨린 채 구 순서로 남아있던 실제 불일치를 발견해 수정. `verify-requirements`의 범위 선언("안 한다")에도 `verify-acceptance-test` 위임 문구를 대칭으로 추가(`1.0.0 → 1.0.1`) — `verify-data-flow`/`code-review-diff-branch`는 이미 있었는데 신규 항목만 빠져 있었음.
- 반영: `skills/verify-acceptance-test/SKILL.md`(신규)·`references/scenario-execution.md`·`references/report-template.md`·`evals/evals.json`(신규), `agents/acceptance-test-runner.md`(신규), `plugin.json`(`dependencies`에 `devoks-browser` 추가), `skills/feature-workflow-runner/references/post-implementation-checklist.md`(항목 신설 후 순서 재배치·비고 갱신, 최종 위치는 항목 5), `skills/feature-frd-author/SKILL.md`(데이터 리얼리즘 EDGE case 가이드, `1.0.0 → 1.1.0`), `skills/feature-workflow-runner/SKILL.md`·`skills/feature-plan-executor/SKILL.md`(참조 문서 갱신 반영 + 마무리 절 요약 문구 정합, patch `1.4.0 → 1.4.1`), `skills/verify-requirements/SKILL.md`(범위 선언 대칭 추가, `1.0.0 → 1.0.1`), `README.md`/`docs/README.ko.md`/`.claude-plugin/marketplace.json`(스킬·에이전트·dependencies 카탈로그 반영, marketplace.json 플러그인 배열 순서도 devoks-browser가 devoks-sdlc보다 먼저 오도록 정렬).
- 의도적으로 변경하지 않음: `verify-data-flow`(TEMP 규약·`env=browser` 이미 완비), `code-implementer.md`("dev server 실행 금지"와 정면 충돌 소지라 브라우저 검증을 그 안에 넣지 않고 별도 후속 단계로 유지).

## **테스트 품질 기준(FIRST·결정성·안티패턴 등) ROI 선별 도입 — `test-author/references/test-quality-bar.md` 신설** (2026-07-22, `devoks-sdlc` `1.8.1 → 1.9.0`)
- 배경: 사용자가 개인 테스트 규칙 문서(`docs/testing-rules.md`, 276줄 — FIRST/행위검증/결정성/AAA·GWT/테스트레벨/테스트더블/경계값분석/안티패턴/커버리지철학/사전체크리스트/JS·TS 도구부록)를 제공하고, "토큰비효율적이거나 실익 없는 룰은 배제, 전체 도입 금지"를 명시적으로 요구. Explore 조사 결과 `verify-requirements`/`code-review`/`code-security-review` 등 devoks-sdlc 어디에도 테스트 품질 관련 내용이 없어 클린 슬레이트였음.
- **채택**: FIRST 원칙, 행위(behavior) vs 구현(implementation) 검증, 결정성(flaky 원인 5가지 — 시간/난수/동시성/네트워크·FS·DB/순서), AAA/네이밍, 테스트 레벨 결정 휴리스틱(Unit/Integration/E2E·Trophy·"자명한 코드는 테스트 안 함"), 케이스 설계(3종+경계값분석), 테스트 더블 규칙(상태검증 우선·3rd-party 직접mock금지·과도한mock금지), 금지 안티패턴(assertion없음·over-mocking·허수 테스트 등), 커버리지 철학(floor·branch&gt;line). **제외**: Red-Green-Refactor를 기본 워크플로로 도입 — 직전 `test:` 마커 신설 라운드에서 이미 결정한 "TDD 순서 강제는 토큰비용 대비 품질개선 근거 약함"과 모순되므로 유지. **채택(유일한 순서 예외)**: 버그 수정 시 재현 실패 테스트 우선(Anthropic 공식 권장과 일치, 이미 승인된 예외). Property-based/Contract/Mutation testing은 "프로젝트에 이미 해당 도구가 있을 때만" MAY로 1줄 압축, JS/TS 도구 부록은 "참고용·비강제"로 대폭 압축, 사전 제출 체크리스트(§10)는 `test-author`의 기존 완료 기준과 중복이라 독립 섹션으로는 도입하지 않고 병합.
- SSOT는 신규 `skills/test-author/references/test-quality-bar.md`(116줄, 표·불릿 중심) 하나 — `code-implementer.md`·`test-run-triage/SKILL.md`·`PLAN.template.md`는 본문 복제 없이 포인터만 추가.
- 버그 수정 예외를 실제로 트리거하려면 `test-author` 경로에 신호 전달 채널이 필요했음 — `test-author/SKILL.md`에 이미 선언돼 있었지만 `commands/test-author.md`·`agents/test-writer.md`가 전달하지 않던(죽어있던) `context` 파라미터를 엔드투엔드로 배선. `code-implementer`는 PLAN Task 원문(이미 읽는 텍스트)에서 버그 수정 키워드를 직접 스캔 — 별도 마커 신설 없이 오버엔지니어링 방지.
- `test-run-triage`의 플래키 근본원인 추정 절에 결정성 원인표를 1차 체크리스트로 연결(포인터만, 중복 없음). `PLAN.template.md` §5 DoD의 "핵심 비즈니스 로직 테스트 통과"에 품질 기준 참조를 추가.
- 반영: `skills/test-author/references/test-quality-bar.md`(신규), `skills/test-author/SKILL.md`(`metadata.version` `2.0.1 → 2.1.0`), `commands/test-author.md`, `agents/test-writer.md`, `agents/code-implementer.md`, `skills/test-run-triage/SKILL.md`(`metadata.version` `1.0.0 → 1.1.0`), `skills/feature-workflow-runner/assets/PLAN.template.md`, `plugin.json`.
- 6축 스킬 품질 체크리스트: 정적 축 적용 — 축2(참조 실존) 확인 완료, 축3(`evals/evals.json`)은 `test-author`/`test-run-triage` 둘 다 기존 공백(이번 변경으로 새로 생긴 것 아님, 별도 로드맵 항목 "evals 하니스 확대" 범위), 축4(MCP 의존 없음), 축5(플러그인 루트 밖 참조 없음) 확인 완료. 동적 축(1·6)은 트리거 조건(description) 불변이라 권장 단계로 생략.

## **PLAN Task에 `test`(required/skip) 마커 신설 — `code-implementer`의 "로직 Task는 테스트 동반" 암묵 판단을 PLAN 저작 단계 명시 마커로 이관** (2026-07-22, `devoks-sdlc` `1.7.0 → 1.8.1`)
- 배경: 위 "경량 구현/리팩토링 커맨드 테스트 연동" 작업 직후, `code-implementer`(FRD/PLAN 정식 경로)가 테스트를 작성하는 조건이 "로직 Task"라는 미정의 개념 하나뿐이고 스킵 경로가 없다는 점을 재점검함. `new-feature-draft`에는 "규모가 작거나 순수 UI/설정 변경이면 사용자 확인 후 생략"이라는 명시적 조건을 넣었는데, PLAN 경로엔 `size`(S/M/L)처럼 PLAN 저작 시점에 고정되는 마커가 없어 `code-implementer`가 실행 중 매번 암묵적으로 재판단해야 했음 — `task-pr-splitting.md`엔 "테스트는 로직 Task에 동반 가능"이라는 느슨한 문장뿐, 판정 기준 자체가 문서화돼 있지 않았음.
- `code-implementer`는 금지 사항상 실행 중 사용자에게 질문할 수 없으므로, `new-feature-draft`와 동일한 "사용자 확인 후 스킵" 패턴은 이식 불가 — 대신 `size`와 같은 논리로, 사용자 승인이 있는 PLAN 저작 단계(`feature-plan-author`)에서 결정을 확정하고 `code-implementer`는 마커를 그대로 따르기만 하도록 결정.
- `size`와 나란히 `test`(required 기본값 / skip) 마커 신설 — 부여 기준 SSOT는 `task-pr-splitting.md`(비즈니스 로직·상태 전이·데이터 흐름·계약 검증·조건부 분기 포함 시 `required`, 순수 타입/상수·마크업/스타일링·설정값·문서만이면 `skip`). 애매하면 `size`(기본값 `M`)와 반대 방향으로 `required`를 기본값으로 둠 — 여기서는 테스트 과다 작성이 누락보다 안전.
- 반영 범위: `feature-plan-author/SKILL.md`(Task 필드·완료기준·`test` 분포 자기점검, `metadata.version` `1.1.0 → 1.2.0`), `task-pr-splitting.md`(Task 필드 형식·`test` 마커 부여 기준 절 신설), `task-delegation.md`(리포트 스키마의 "로직 Task 추가" → "`test: required` Task 추가"), `PLAN.template.md`·`example-walkthrough.md`(Task 예시에 `test:` 필드 반영), `code-implementer.md`(Step 4 — 마커 기계적 준수로 문구 교체), `feature-plan-executor/SKILL.md`·`feature-workflow-runner/SKILL.md`(리포트 처리 문구의 "로직 Task" → "`test: required` Task", `metadata.version` 각각 `1.3.0 → 1.4.0`).
- `devoks-sdlc` 전체에서 "로직 Task" 문구가 남아 있지 않은지 grep으로 교차 확인 완료(cross-reference 많은 플러그인이라 하나만 고치면 어긋나기 쉬워 — `workflow-checklist.md` devoks-sdlc 특수 케이스 참고).
- **재검증(같은 날 후속, `1.8.0 → 1.8.1`, patch)**: `/devoks-plugin-maintenance`로 재점검한 결과 두 가지 실제 갭을 발견해 수정.
  1. `test:` 마커 관련 지시가 `code-implementer.md`(위임 경로)에만 있고, `size: S`로 메인 루프가 **직접 구현**하는 경로에는 마커 준수 지시가 없었음(`size`의 "직접 구현 시에도 절차 동일" 문구를 test에도 확장하지 않은 채 남겨둠). → `task-delegation.md` "직접 구현 시에도 절차..." 문구에 `test:` 마커 준수를 포함해 해소.
  2. `size`의 "마커 없음(구버전 PLAN) → M으로 간주"와 대칭되는 `test` 쪽 fallback("마커 없음 → ?")이 누락돼 있었고, `test: skip`인데 구현 중 실제 로직이 드러나는 런타임 불일치 처리도 없었음 → `task-delegation.md`에 "런타임 보정(test)" 항목 신설(마커 없으면 `required` 간주, `skip`인데 로직 발견 시 차단 대신 최소 테스트 작성 + 인계 노트 flag), `code-implementer.md` Step 4에도 동일 지시 반영.
  3. `task-pr-splitting.md`의 `test` 마커 절에 "완료 후 코드 리뷰·`test-run-triage`에서 재확인 대상"이라는 문장이 있었으나, 실제로 `code-review`/`test-run-triage` 어느 스킬도 `test:` 마커를 참조하지 않아 **존재하지 않는 검증 안전망을 주장하는 과장**이었음(grep으로 확인) → 실제 안전망(`code-implementer` 자체의 런타임 보정)을 가리키도록 문구 수정, 외부 재검증은 "범위 밖"으로 명시.
    - field-position 의존 파싱 충돌 여부도 점검 — `traceability.md`의 커버리지 스크립트는 정규식으로 ID만 추출해 필드 순서 무관하므로 `test:` 필드 삽입과 충돌 없음 확인.
    - 반영: `task-delegation.md`, `code-implementer.md`, `task-pr-splitting.md`, `plugin.json`. `feature-plan-author`/`feature-plan-executor`/`feature-workflow-runner`의 `SKILL.md` 본문 자체는 이번 라운드에서 안 건드려 `metadata.version` 변경 없음.

## **경량 구현/리팩토링 커맨드에 테스트 작성·회귀검증 연동 — `new-feature-draft`·`code-refactoring`** (2026-07-22, `devoks-sdlc` `1.6.0 → 1.7.0`)
- 배경: `test-run-triage`(실행+triage 전용, 새 테스트 작성 안 함) 논의 중, 구현 계열 커맨드가 실제로 테스트를 어떻게 다루는지 점검한 결과 셋으로 갈렸음 — `code-implementer`(FRD/PLAN 정식 경로)는 이미 Step 4에서 인라인으로 테스트를 동반 작성하지만, `new-feature-draft`(경량 기능 구현)는 테스트를 "추후 작업" 안내 문구로만 흘려보내고 실제로 작성하지도 `test-author`로 위임하지도 않았고, `code-refactoring`은 "동작 불변"을 원칙으로 내세우면서 이를 검증할 테스트 실행/보강 연결이 없었음.
- `code-implementer`는 의도적으로 변경하지 않음 — `tools:` 프론트매터에 Agent/Task 도구 자체가 없어 `test-writer` 서브에이전트 위임이 구조적으로 불가능하고, 이미 subagent 내부라 컨텍스트 격리 이득도 없어 인라인 작성 유지가 더 저렴하다고 판단.
- `new-feature-draft.md`: Step 4(구현)와 Step 6(마무리, 기존 5) 사이에 Step 5 "테스트 작성(조건부)" 신설 — 로직 포함 시 `devoks-sdlc:test-author`(`test-writer` 에이전트)로 위임, 규모가 작거나 순수 UI/설정 변경이면 사용자 확인 후 생략 가능. 마무리 안내 문구도 "테스트 생략 시 사실·사유 명시"로 갱신(No Silent TODO 원칙).
- `code-refactoring.md`: Step 5(검증 및 마무리)에 "동작 불변 검증" 서브섹션 추가 — 기존 테스트 있으면 `devoks-sdlc:test-run-triage`로 회귀 확인, 커버리지 없으면 `devoks-sdlc:test-author` 보강을 제안(적용은 사용자 결정).
- 두 커맨드 모두 대상이 `commands/*.md`이지 `SKILL.md`가 아니라 `devoks-plugin-maintenance`의 6축 스킬 품질 체크리스트(§7) 적용 대상 아님 — 정적/동적 검증 생략은 공백이 아니라 적용 대상 자체가 아니기 때문.
- 반영: `commands/new-feature-draft.md`, `commands/code-refactoring.md`, `plugin.json` 버전. README/README.ko/marketplace.json은 두 커맨드의 이름·한 줄 설명이 불변이라 비대상.

## **구현 완료 후 다음 단계 체크리스트 신설 — `feature-workflow-runner`/`feature-plan-executor` 마무리 절에 표준 후속 메뉴 추가** (2026-07-21, `devoks-sdlc` `1.5.0 → 1.6.0`)
- 배경: 구현(Phase 3/태스크 실행) 이후 `verify-requirements`·`verify-data-flow`·`code-review-diff-branch`·`test-run-triage`·커밋·PR로 이어지는 표준 후속 흐름을 능동적으로 제시하는 장치가 없어, 에이전트가 그때그때 기억에 의존해 제안하거나 누락하는 문제가 있었음. `code-review`가 이미 갖춘 "Critical/High 보안 이슈 시 `code-security-review` 권장" 에스컬레이션 패턴(2026-07-20 반영)을 구현 완료 시점으로 확장.
- `feature-workflow-runner`/`feature-plan-executor` 공유 SSOT로 `feature-workflow-runner/references/post-implementation-checklist.md` 신설 — 요구사항 구현 충실도 재확인(항상)/데이터 흐름 검증(조건부)/UI 시각 품질 확인(조건부)/코드 리뷰(항상)/테스트 스위트 회귀(조건부)/커밋/PR 7항목 표준 메뉴 + `🚀 다음 단계 제안` 출력 형식.
- 요구사항 검증 항목은 `verify-requirements mode=verify spec=[[ORCA_RICH_MD:cebdf985fb4e1f8d51781f7c96ec2366:inline-html:%3Cout%3E]]/FRD.md`로 한정하고 `mode=checklist`(별도 체크리스트 파일 생성)는 생략 — FRD §3/§5/§8이 이미 F(기능)/B(비즈니스로직)/E(엣지케이스)/D(데이터계약) 카테고리에 ID로 대응돼 중복이기 때문. 단, U(UI/UX 세부)는 FRD §4가 아키텍처 구조 중심이라 대응이 약해 이 항목의 범위 밖으로 명시하고 위 "UI 작업 분리 검토" 항목으로 연결(근거 보강 참고).
- 두 스킬 모두 Phase 4 / "마무리" 절 끝에 이 체크리스트를 **출력만** 하도록 절차 문구 추가 — 실행은 여전히 사용자 확인 후(HITL 유지, 자동 실행은 `devoks-sdlc-orchestration` 로드맵 항목의 책임 범위와 역할 분리).
- 반영: `skills/feature-workflow-runner/SKILL.md`(references 표·Phase 4·`metadata.version` `1.2.0 → 1.3.0`), `skills/feature-plan-executor/SKILL.md`(마무리 절·`metadata.version` `1.2.0 → 1.3.0`), `plugin.json` 버전.
- 6축 스킬 품질 체크리스트는 "기존 skill 변경"(워크플로 단계 추가) 기준으로 적용 — 정적 축(2/3/4/5)만 확인, 동적 축(1/6)은 권장 단계라 이번 변경(마무리 절 안내 문구 추가, 트리거 조건 불변)에서는 생략. `feature-plan-executor`는 `evals/evals.json` 미보유 상태 유지(기존 공백, 이번 변경으로 새로 생긴 문제 아님 — "evals 하니스 확대" 항목 범위).

## **스킬 평가/검증 워크플로우 보강 — `devoks-plugin-maintenance`에 6축 스킬 품질 체크리스트 추가** (2026-07-20, 로컬 skill `metadata.version` `0.1.0 → 0.2.0`)
- 기존 유지보수 스킬(독립 스킬 신설 대신)에 신규/변경 스킬 한정 게이트로 통합 — Step 1에 신규 skill 생성·description/핵심 동작 변경 신호 추가, Step 4에 6축 체크리스트 서브섹션 신설, Step 8 리포트 항목 추가.
- 6축: ① description↔실제 동작 일치(효용성 포함, 신규 skill은 evals 프롬프트 서브에이전트 실행 기반 동적 검증 필수) ② `references/` 존재 ③ `evals/evals.json` 보유(신규 skill blocking) ④ 의존 MCP/도구 명시(기존 Step 6 재사용) ⑤ 설치 후 경로 참조 안전성 ⑥ 토큰효율성(정적 휴리스틱 + 동적 실행 시 토큰/턴수 관찰, 신규 축으로 신설).
- 설계 논의로 확정된 사항: "효용성"은 별도 축이 아니라 축 1(description-동작 일치)에 흡수(SSOT/DRY 위반 방지), "토큰효율성"은 axis 1과 판정 대상이 달라(정확성 vs 비용) 별도 6번 축으로 분리, 신규 스킬은 동적 검증(실제 서브에이전트 실행)을 생략 불가로 강제.
- 반영: `.claude/skills/devoks-plugin-maintenance/SKILL.md`(Step 1/4/8, `metadata.version`), `references/workflow-checklist.md`(§7 신설), `evals/evals.json`(id 6 케이스 추가), `docs/plugin-management.md`(maintainers 로컬 skill 설명 갱신).
- 적용 범위는 신규/변경 스킬로 한정 — 기존 12개 스킬의 `evals`/`references` 공백 소급 채우기는 별도 백로그("evals 하니스 확대" 항목)로 유지, 이번 스코프 밖.

## **code-review ↔ code-security-review 역할 경계 강화 — 보안 에스컬레이션 규칙 + 상호 참조 + finding 필드 정합** (2026-07-20, `devoks-sdlc` `1.4.0 → 1.5.0`)
- `code-review` 스킬에 "🔒 보안 점검 요약에서 Critical/High 발견 시 `🚀 다음 액션 제안`에 `/devoks-sdlc:code-security-review` 실행을 권장 문구로 명시" 에스컬레이션 규칙 추가 — 경량 스크리닝에서 걸린 문제를 심층 검증으로 안내하는 연결고리 신설.
- `code-review/SKILL.md` "참고 기준 문서"에 `code-security-review` 역참조 추가 — 기존엔 `code-security-review → code-review` 단방향 참조만 존재했음.
- `code-security-review`의 finding 템플릿(Critical~Low)에 `재현/검증 방법`·`후속 테스트 필요` 필드 추가 — 앞선 `code-review` 필드 확장과 정합.
- 반영 전 `code-reviewer`/`code-security-reviewer` 에이전트를 실제 대상(`plugins/devoks-core/hooks/check-setup-state.sh`, `plugins/devoks-core`)에 스모크 테스트해 두 스킬의 내부 로직 자체는 문제없이 동작함을 확인. 그 과정에서 **로컬 플러그인 소스 수정이 실행 중인 세션에 반영되려면 push → `claude plugin marketplace update` → 재설치가 필요**하다는 배포 구조를 발견함(플러그인 캐시는 `~/.claude/plugins/cache/devoks-plugins/devoks-sdlc/[[ORCA_RICH_MD:8472e27ef20562008f339ef2780b47db:inline-html:%3Cversion%3E]]/`에 버전 스냅샷으로 존재하고, marketplace clone(`~/.claude/plugins/marketplaces/devoks-plugins`)은 GitHub remote(`ridsync/devoks-team-harness`)를 추종할 뿐 로컬 워킹디렉토리를 직접 참조하지 않음) — 향후 플러그인 변경 후 "실제 실행으로 검증"을 계획할 때 이 갭을 먼저 감안할 것.
- 반영: `skills/code-review/SKILL.md`(`metadata.version` `1.1.0 → 1.2.0`), `skills/code-security-review/SKILL.md`(`metadata.version` `1.0.1 → 1.1.0`), `plugin.json` 버전.

## **코드 리뷰 워크플로우 개선 — 5항목 필수 체크리스트 + 체크리스트 커버리지 섹션 + finding 필드 확장** (2026-07-20, `devoks-sdlc` `1.3.2 → 1.4.0`)
- `code-review` 스킬(Step 3)에 "잠재적 버그 / 예외 처리 / 성능 / 보안 / 가독성" 5개 필수 체크리스트를 로컬로 추가 — 공유 SSOT(`devoks-core/refs/code-review.md`의 Layered Examination)는 변경하지 않고, 그 5단계를 빠뜨리지 않고 확인했는지 확정짓는 실행 게이트로 별도 배치(`code-security-review` 등 다른 SSOT 소비자에 영향 없음, core-sync 점검 불필요 — 논의 후 결정).
- 출력 템플릿에 `✅ 체크리스트 커버리지` 섹션을 신설(5축 확인 결과를 리포트 상단에 가시화), Critical/High/Medium/Low 4개 등급 finding 템플릿 전체에 `재현/검증 방법`·`후속 테스트 필요` 필드 추가.
- 반영: `skills/code-review/SKILL.md`(체크리스트·출력 템플릿·`metadata.version` `1.0.1 → 1.1.0`), `commands/code-review-general.md`·`code-review-diff-branch.md`(pass-through 금지 목록 필드 갱신), `plugin.json` 버전.
- 심각도 분류 SSOT를 4개 스킬(`code-review`·`code-security-review`·`verify-requirements`·`test-run-triage`)에 걸쳐 통합하는 일은 별도 "중" 우선순위 항목("심각도 분류 SSOT 통합")으로 분리 유지 — 이번 작업 범위 밖.

## **컨벤션 preset management 고도화 — hash 기반 stale 감지 + 플러그인 루트 번들링 버그 수정** (2026-07-14, `devoks-core` `1.1.4 → 1.2.0`)
- 선행 발견·수정: `shared/conventions/`가 `plugins/devoks-core/` **바깥**(저장소 루트)에 있어 이 저장소 자신의 "플러그인 루트 외부 참조 금지" 규칙을 위반 — 실제 설치된 대상 프로젝트에서는 `/devoks-core:setup-project-convention`이 참조하는 preset 원본에 접근할 방법이 전혀 없었다(harness 저장소 자신의 워킹디렉토리에서만 우연히 동작). `shared/conventions/*` → `plugins/devoks-core/conventions/`로 이전하고 `${CLAUDE_PLUGIN_ROOT}/conventions/[[ORCA_RICH_MD:8472e27ef20562008f339ef2780b47db:inline-html:%3Cpreset%3E]]/...`로 참조하도록 전환(공식 문서 확인: `${CLAUDE_PLUGIN_ROOT}`는 skill/command 본문·Bash 실행 컨텍스트에도 inline 치환됨). `shared/setup/`·`shared/templates/`는 `setup.sh`에서만 참조되어 같은 문제가 없어 이동 대상에서 제외.
- `.claude/project-convention.json` provenance에 `presetHash`(sha256) 필드 추가. `project-convention-manage` Step 1에 hash 사전 체크를 추가해, 매번 전체 diff·유사도 추론을 도는 대신 "업스트림 preset이 그 사이 바뀌었는지"를 값싸고 정확하게 먼저 판별한다 — 동일하면 즉시 "변경 없음" 보고(전체 diff 생략), 다르면 기존 diff/selective-apply 흐름을 그대로 진행 후 해시 갱신. `presetHash`가 없는 레거시 provenance는 기존 유사도 추론 체인으로 폴백(에러 없음).
- 반영: `setup-project-convention.md`(Step 6 해시 계산·저장), `project-convention-manage/SKILL.md`(SSOT·Step 1/5/6), `README.md`·`docs/README.ko.md`(디렉토리 구조·경로 표), `.claude/rules/project-convention.md`(SSOT 경로 갱신·Pitfall 항목 추가), `plugin.json` 버전.
- preset 확장(신규 stack 추가)은 별도 오픈 항목으로 분리 유지 — 위 "마이그레이션 / 구조" 참고.

## **컨벤션 preset 구조 + explicit setup 모델 도입** (2026-07-09, `devoks-core` `1.0.3 → 1.1.0`)
- `shared/conventions/` 아래에 `react-web`·`react-native`·`android`·`ios` starter preset SSOT를 분리하고, 프로젝트 active convention은 `.claude/rules/project-convention.md`로 선택 주입하는 구조로 재정의.
- legacy `sync-context.sh` 기반 SessionStart overwrite 모델을 종료하고, `setup-project-convention` 커맨드 + `project-convention-manage` 스킬 기반 explicit setup/apply 흐름으로 전환. SessionStart 훅은 `check-setup-state.sh` 상태 점검만 유지.
- 반영: README.md·docs/README.ko.md Quick Start/카탈로그/디렉토리 구조, `setup.sh` 폴백 부트스트랩 흐름, 관련 command/skill의 `project-convention.md` 해석 문구 정리.

## `**test-author` 승격 — 메인 루프 실행 skill → `test-writer`(`sonnet`) 위임형 에이전트** (2026-07-08, `devoks-sdlc` `1.2.2 → 1.3.0`)
- 근거: `code-implementer`와 동일한 3기준 재검증(스펙 완결성·인터랙션 필요성·컨텍스트 격리 이득) — target 명시 시 스펙 완결적, 승인 게이트 불필요, 소스·기존 테스트 다독+자기검증 로그로 격리 이득 큼. Opus급 추론 불필요(대상 코드에 이미 정의된 동작을 검증하는 실행형).
- 구조: `commands/test-author.md`(신규, target 모호성 확인 후 위임) → `agents/test-writer.md`(신규, `model: sonnet`, `Skill` 도구로 엔진 호출) → `skills/test-author/SKILL.md`(기존 skill을 agent-internal 엔진으로 재프레이밍, done/blocked 리포트 스키마 추가) — `code-security-review`(커맨드·에이전트·엔진 skill 3단 분리)와 동일 패턴.
- 반영: README.md·docs/README.ko.md 카탈로그(스킬/에이전트/커맨드 3개 표), `docs/plugin-management.md` §12 아키타입 매핑, `plugin.json` 버전.

## `**code-implementer` model: `inherit` → `sonnet` 고정 재조정** (2026-07-08)
- 근거: Anthropic 공식 Claude Code 가이드가 "plan with Opus, execute with Sonnet" 패턴을 명시 권장(`/model opusplan` 내장 지원)하며, Opus가 Sonnet 대비 Pro/Max 사용량 한도를 "meaningfully more" 소비한다고 밝힘. devoks-sdlc 구조상 FRD/PLAN 작성(plan, 메인 루프 유지)과 `code-implementer` 구현 실행(execute)이 이 패턴과 정확히 대응됨.
- 기존(2026-07-06~07) quality-first 원칙("구현 품질=세션 추론 깊이") 자체는 유지하되, "실행 단계는 계획 단계와 다른 추론 형태를 요구한다"는 근거로 예외를 적용. 스코프 초과 시 blocked→메인 루프 인수 안전장치가 품질 리스크를 흡수.
- 반영: `code-implementer.md` frontmatter, `docs/plugin-management.md` §12(모델 선택 기준·아키타입 매핑), `task-delegation.md`(위임 손익분기 — 세션이 opus/fable이면 위임이 시간·rate limit 절약도 제공하도록 갱신).

## **devoks-sdlc 모델 티어링 + `code-implementer` 태스크 위임 도입** (2026-07-06~07, `1.1.1 → 1.2.0`)
- `code-implementer` 에이전트 신설(최초 `model: inherit` — quality-first: 구현 품질은 세션 추론 깊이와 동일해야; 2026-07-08에 `sonnet` 고정으로 재조정, 위 항목 참고), `code-security-reviewer`는 `opus` + `effort: high`로 상향. 티어링 판단 3기준(스펙 완결성·인터랙션 필요성·격리 이득)과 역할 아키타입 매핑은 `docs/plugin-management.md` §12로 확장.
- Phase 3 실행 구조: PLAN Task `size: S/M/L` 마커 기반 규칙 라우팅(S 직접 / M 위임 / L 분해 재검토) + done 리포트 인계 노트 누적(크로스 태스크 지식 유지). SSOT: `task-delegation.md`(실행 측)·`task-pr-splitting.md`(부여 측).

## `**devoks-code`·`devoks-feature`·`devoks-test`·`devoks-verify` → `devoks-sdlc` 단일 플러그인 통합**
- 4개 모두 MCP/permission/hook이 없는 순수 스킬/커맨드/에이전트 팩이라 분리 설치의 격리 이득이 없고, 스킬 description 간 cross-reference(test-author↔verify-requirements, feature-plan-executor↔code-security-review 등)가 분리 설치 시 끊김.
- 컴포넌트 합산: commands 8 + skills 10 + agents 2, 이름 충돌 없음. prefix `devoks-{code,feature,test,verify}:` → `devoks-sdlc:` 일괄 변경.
- 카탈로그/문서 동기화: marketplace.json, settings.json, README/README.ko, mcp-setup-guide, plugin-management, setup.sh. 부수로 README 스킬표의 `frd-author`→`feature-frd-author` drift 정정.
- `devoks-core`·`devoks-git`·`devoks-browser`·`devoks-rn`은 분리 유지(core 의존 또는 MCP/permission 비용 실재).

## `**devoks-rn` 신설 (React Native 디버깅)**
- `metro-devtools-attach` 스킬: 에뮬레이터 스크린샷, Metro CDP JS 콘솔/상태 조회.
- `metro-devtools` MCP는 WebSocket URL 동적 변경으로 `~/.claude.json` 수동 등록 필요.
- 마켓플레이스 식별자 `devoks` → `devoks-plugins` 로 변경.
