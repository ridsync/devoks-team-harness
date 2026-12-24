# devoks-core CHANGELOG

플러그인 업데이트 시 **무엇이 왜 바뀌었는지**를 버전별로 기록한다. 특히 **복사 산출물**은 설치된 프로젝트·사용자 홈에 사본으로 남아 자동 갱신되지 않으므로, `devoks-core:maintain-project-harness`가 이 파일을 근거로 "upstream 변경분"과 "로컬 커스터마이징"을 구분한다.

- **복사 산출물** — 플러그인 밖으로 복사되는 파일. 항목 형식: `파일 › 섹션: 추가/변경/삭제 — 사유`
  - base: `rules/agent-principles.md`, `rules/memory-policy.md`, `refs/{code-review,code-navigation,engineering-principles,git-convention,interaction-integrity,workflow}.md`
  - preset: `conventions/<preset>/project-convention.md`
  - 스택 한정 refs: `refs/*.md` 중 frontmatter `scope`(쉼표로 구분한 preset id 목록)가 있는 파일(active preset이 목록에 있을 때만 복사) — `refs/web-security.md`(`react-web`, `nextjs`)
  - 스크립트: `assets/chrome-debug.sh` (→ `~/.devoks/bin/`)
- **스킬·커맨드·훅** — 플러그인과 함께 자동 갱신된다. 사용법이 바뀐 경우만 적는다.

변경이 없는 구역은 생략한다. 1.1.4 이전 기록은 없다.

---

## 3.5.0 — 2026-12-24

### 복사 산출물
- `conventions/*/project-convention.md`(6종) › Project Decisions › Code Navigation: 변경 — 첫 줄 placeholder에서 `lsp`·`codegraph`·`serena` 이름을 빼고 표기 SSOT를 ref §7로 옮겼다. "쓸 수 있는 상태라면 LSP·CodeGraph·Serena를 고려한다"는 가이드 줄은 "채택하지 않은 도구는 이름을 적지 않는다 + 빈 결과는 rg로 교차 확인"으로 바꿨다. 쓰지 않는 도구를 계속 권하고, 도구를 끈 뒤에도 지시가 남았다. "쓸 수 있는 다른 도구를 쓰는 것은 막지 않는다"도 조건부 도구 원칙과 어긋나 "맞지 않으면 다른 기본·내장 도구로 바꾼다"로 고쳤다
- `conventions/*/project-convention.md`(6종) › 구조 패턴 일괄 치환 (ast-grep): 변경 — "단건 심볼 편집은 Serena"를 내장 도구로 바꿨다. 채택 여부와 무관한 고정 지시였다
- `rules/memory-policy.md` › 계층별 역할: 변경 — Serena memory 행과 `codebase-memory-mcp` 주석을 "도구 자체 메모리 — 사용 안 함" 일반 규칙 한 행으로 합쳤다
- `refs/code-navigation.md` › 역할 경계·§7 기록: 추가 — 도구 지시는 슬롯 한 곳에만 둔다는 원칙, `adopted:` 표기 목록, 채택 철회 시 정리할 것
- `refs/code-navigation.md` › §2~§4·§6: 변경 — LSP와 context-mode를 **조건부 도구**로 두고 쓸 때·쓰지 않을 때를 표로 정했다(채택한 프로젝트에서만). context-mode는 훅 고정비 때문에 프로젝트 설정에서만 켠다
- `refs/code-navigation.md` › §8: 추가 — 폐기한 Serena·CodeGraph의 참고 기록. 실사용이 거의 없고 독립적으로 확인된 이득이 없다

### 스킬·커맨드·훅
- `setup-mcp`: Serena·CodeGraph 설치 단계와 권한 항목 삭제
- `setup-project-harness` 8단계: 후보를 LSP·context-mode로 바꾸고, 실측 없이 조건대로 채택하는 선택지(`measured: 미실측`) 추가
- SessionStart 훅: Serena·CodeGraph 점검 삭제, `adopted:`에 `context-mode`가 있으면 플러그인이 켜졌는지 점검

### 적용 방법
- `/devoks-core:maintain-project-harness`로 갱신한다. 이미 채운 슬롯의 `adopted:` 값은 그대로 두고, 채택하지 않은 도구를 언급하는 가이드 줄만 지운다. LSP를 채택한 프로젝트는 그 가이드 줄을 유지한다. `serena`·`codegraph`를 채택했다면 목록과 가이드 줄에서 지운다(훅은 더 이상 점검하지 않는다). `.serena/`·`.codegraph/` 폴더와 `settings.local.json`의 옛 권한 항목은 필요 없으면 지워도 된다.
- 예전 `memory-policy.md` 사본에 남은 context-mode 세션 메모리 행도 이때 함께 없어진다. 조건부 활용은 출력 가공용이며 메모리 용도가 아니다.

## 3.4.0 — 2026-12-24

### 복사 산출물
- `rules/agent-principles.md` › [Done] 6 Tests Pass: 추가 — 검증 반복 상한. 변경분 테스트는 한 번, 전체 스위트는 마지막에 최대 한 번 돌리고, 통과한 검사는 그 뒤 코드가 바뀌었거나 근거가 없거나 의심스럽거나 워크플로 게이트가 요구할 때만 다시 돌린다. 재현이 어려운 버그와 위험한 변경(마이그레이션·인증·결제)은 예외다. 하한만 있고 상한이 없었는데, Opus 5.6은 기본으로 검증을 더 많이 해서 공식 블로그가 상한 명시를 권한다

### 적용 방법
- `/devoks-core:maintain-project-harness`로 base rules를 갱신한다. 테스트를 더 자주 돌리는 정책이 있는 프로젝트는 거부해도 된다.

## 3.3.0 — 2026-12-21

### 복사 산출물
- `conventions/react-web/project-convention.md` › Coding Style › TypeScript: 변경 — "Props·state는 `type`, `interface`는 선언 병합·`extends` 확장이 필요할 때만"을 **`type`으로 통일**로 바꿨다. `interface`는 선언 병합(`ImportMetaEnv`·i18next `CustomTypeOptions`·`declare global { interface Window }`)과, 측정된 깊은 `&` 체인 성능 문제에만 쓴다. "`extends`가 필요할 때" 예외는 `&`로 대체 가능해 사실상 혼용을 허용했고, lint로 강제할 수 없었다. 강제 설정 추가 — ESLint `'@typescript-eslint/consistent-type-definitions': ['error', 'type']`(typescript-eslint `stylistic`이 기본값 `interface`로 켜므로 명시 필수), Biome `style.useConsistentTypeDefinitions`(`style: "type"`, recommended 아님). 병합 선언은 두 도구 모두 보고하므로 그 줄에서 사유와 함께 끈다(Biome 2.6.11·typescript-eslint 실측)
- `conventions/react-web/project-convention.md` › Pitfalls: 추가 — `stylistic`만 켜고 옵션을 두지 않으면 정반대(`interface`)로 강제됨, 병합 선언을 끄지 않고 Biome unsafe fix 일괄 실행 시 `Duplicate identifier`(실측)
- `conventions/nextjs/project-convention.md` › Coding Style › TypeScript·Pitfalls: 변경/추가 — react-web과 같은 내용. 병합 예시는 next-intl `AppConfig`·`Window`
- `conventions/react-native/project-convention.md` › Coding Style › TypeScript: 추가 — 절 자체가 없었다. ① 웹 preset과 같은 `type` 통일·병합 예외·성능 예외·lint 강제(RN 예시는 라이브러리 확장 지점 보강) ② `expo/tsconfig.base` extends + `strict: true`·`noUncheckedIndexedAccess` — base에 `strict`가 없다(`expo` 55.0.32 패키지 확인) ③ `any` 금지·`as`/`!` 제한·`import type`·공개 API 반환 타입 명시 — 웹 preset과 같되 좁히기 수단은 zod가 아니라 `*OrThrow` ④ 플랫폼 분리 파일이 있으면 `moduleSuffixes`로 플랫폼별 `tsc` 실행 — 기본 `tsc`는 `foo.android.ts` 시그니처 불일치를 놓치고 플랫폼 파일만 있으면 `TS2307`(TypeScript 5 실측), Metro는 타입체크를 하지 않는다
- `conventions/react-native/project-convention.md` › Testing: 변경 — 타입체크 줄에 플랫폼별 설정 실행 참조 추가
- `conventions/react-native/project-convention.md` › Pitfalls: 추가 — 웹 preset과 같은 두 행 + 플랫폼 분리 파일을 기본 `tsc` 한 번으로만 검사
- `conventions/react-native/project-convention.md` › Project Decisions: 추가 — **Typed Routes** 슬롯(Expo Router typed routes 사용 여부, `experiments.typedRoutes`, `expo-env.d.ts` 불변, CI 생성 단계). Expo 문서상 beta라 기본값으로 강제하지 않는다

### 적용 방법
- `/devoks-core:maintain-project-harness`로 preset diff를 보고 선택 적용한다. 프로젝트가 이미 `interface` 중심 컨벤션을 쓰고 있으면 거부해도 된다. 받아들이는 기존 코드베이스는 병합 선언에 끄는 주석을 먼저 단 뒤 lint 자동 수정(Biome은 `--unsafe`)을 돌리고 `tsc --noEmit`으로 확인한다.
- react-native: `strict: true`를 새로 켜는 기존 프로젝트는 오류가 한꺼번에 드러나므로 별도 작업으로 나눠도 된다. 플랫폼별 tsconfig는 플랫폼 분리 파일이 있는 프로젝트만 해당한다.

## 3.2.0 — 2026-12-14

### 복사 산출물
- `rules/agent-principles.md` › 20. Record Engineering Decisions: 변경 — ADR 경로 `docs/decisions/ADR-NNN-<slug>.md`와 "devoks-sdlc가 `adr-guide.md`에서 형식을 정한다"는 문장을 지웠다. 대신 "저장소에 이미 ADR이 있는 위치를 따르고, 없으면 제안할 때 위치도 함께 확인한다", "기존 ADR 또는 ADR을 쓰는 워크플로 도구의 형식을 따른다"로 바꿨다. 위치·형식의 SSOT는 devoks-sdlc `adr-guide.md`(기본 `docs/decisions/`)인데 base가 같은 값을 다시 적어 SSOT가 둘이었고, 의존 방향(sdlc → core)과 반대로 core가 sdlc 내부 파일을 가리키고 있었다
- `rules/agent-principles.md` › 10. No Dev Server Start: 변경 — 예시 `pnpm dev`를 "프로젝트의 dev server 명령"으로 바꿨다. 스택에 종속된 예시였다
- `rules/memory-policy.md` › 계층별 역할 › 저장소 문서: 변경 — 위치 칸의 `docs/decisions/`·`docs/product/`·`docs/workspace/`를 "ADR·PRD·TRD·FRD 등 프로젝트가 정한 저장소 내 위치"로 바꿨다. 같은 이유(devoks-sdlc 문서 배치를 base가 단정)

### 적용 방법
- `/devoks-core:maintain-project-harness`로 base rules를 갱신한다. 로컬에서 고치지 않은 사본이면 그대로 교체하면 된다. 동작 차이는 devoks-sdlc가 없는 프로젝트에서 첫 ADR을 쓸 때 위치를 확인받는다는 것뿐이다. devoks-sdlc가 있으면 그 스킬이 기본 위치를 제안한다.

## 3.1.1 — 2026-12-03

### 복사 산출물
- 변경 없음 — base·preset·스크립트는 그대로다.

### 동작 변경 (자동 갱신)
- `skills/maintain-project-harness` "제품 문서 이관 안내": 안내 항목을 둘로 늘렸다 — `FEATURES.md`가 있는데 `## 3.` 마일스톤 표가 없으면(현재 템플릿 구조가 아니면) `/devoks-sdlc:product-prd-author`의 "구조 이전"을 요청하라는 1줄을 안내한다(읽기 전용, 이전은 사용자가 요청할 때만 실행).

### 적용 방법
- 영향 없음. 업데이트 후 점검 때 안내만 추가로 나올 수 있다.

## 3.1.0 — 2026-12-02

### 복사 산출물
- 변경 없음 — base·preset·스크립트는 그대로다.

### 동작 변경 (자동 갱신)
- `commands/setup-project-harness.md` 9단계: **프로젝트 CLAUDE.md의 정본 위치를 `.claude/CLAUDE.md`로 정했다.** 내장 `/init`이 새 파일을 **루트**에 만든다는 것을 실측으로 확인했고(CLI 2.1.334, 2회), 그에 맞춰 ① `/init`이 루트에 만든 파일은 사용자 확인 뒤 `.claude/CLAUDE.md`로 이동(`mv`, 추적 중이면 `git mv`) ② 이미 루트에만 있는 파일은 이동을 **제안만**(거부 가능, 거부해도 두 위치를 계속 읽음) ③ 둘 다 있으면 병합하지 않고 보고만 한다. 이동 후에도 `/init`은 `.claude/CLAUDE.md`를 기존 파일로 인식해 덮어쓰지 않고 개선안만 낸다(실측). 하네스 문서의 `.claude/CLAUDE.md` 참조(32곳)는 고치지 않아도 되게 됐다.
- 같은 단계: `.claude/`는 Claude Code가 보호하는 경로라 이동에 도구 권한 승인이 필요하며, 비대화형 실행에서는 거부된다(실측) — 막히면 우회하지 말고 `mv` 명령을 안내하도록 명시했다.
- `skills/maintain-project-harness`: Overview 표·SSOT·"CLAUDE.md 점검·구성"에 정본 위치와 루트 파일 이동 제안을 반영했다.
- 심볼릭링크(루트 → `.claude/`)는 중복 로드가 없음을 확인했지만(컨텍스트에 1회) 이점이 이동보다 작고 Windows·도구별 처리 차이가 있어 채택하지 않았다.

### 적용 방법
- 영향 없음. 이미 루트에 CLAUDE.md가 있는 프로젝트는 `/devoks-core:setup-project-harness` 9단계나 `/devoks-core:maintain-project-harness`에서 이동을 제안받을 뿐이며 거부해도 된다.

## 3.0.0 — 2026-12-02

### 호환성 깨짐 — 커맨드·스킬 이름 변경 (alias 없음)
- 커맨드 `setup-project-convention` → **`setup-project-harness`**, 스킬 `setup-preset-manage` → **`maintain-project-harness`**. 호출 이름이 바뀌므로 옛 이름으로 호출하던 지침·문서는 새 이름으로 바꾼다. 이유: 앞의 것은 base rules/refs·preset·구조 슬롯·코드 탐색 도구·CLAUDE.md까지 다루는 "프로젝트 하네스 세팅"이 됐고, 뒤의 것은 preset이 5개 산출물 중 1개인 "업데이트 뒤 산출물 점검·갱신"이라 옛 이름이 범위를 담지 못했다. `init-*`는 내장 `/init`과, `setup-update`는 `/plugin update`와 혼동돼 배제했고, `sync`는 "자동 덮어쓰기"로 읽혀 중립적인 `maintain`을 택했다(원칙은 diff → 확인 → 적용 그대로).
- `.claude/rules/project-convention.md`·`.claude/project-convention.json` 파일명과 구조는 **변하지 않는다.** provenance `managedBy`의 신규 값은 새 이름이지만 기존 값은 그대로 두며, 이 값을 읽는 코드는 없다(정보성).

### 동작 변경 — 훅 LSP 점검 오탐 수정 (2.18.0 점검의 정정)
- `hooks/check-setup-state.sh`: **LSP 서버 `--version` 실행 점검을 제거**하고 PATH 존재 확인만 남겼다. `--version`을 지원하지 않는 서버가 있어(`sourcekit-lsp`는 `Unknown option '--version'`, exit 64) 정상 서버를 매 세션 "실행 실패"로 오탐했다. 이 점검이 노린 Node 버전 함정은 `refs/code-navigation.md` §6이 안내한다. 부수 효과로 LSP마다 최대 2초씩 세션 시작을 지연시키던 문제도 사라졌다.
- 같은 훅: 슬롯 첫 줄 인식을 완화했다(들여쓰기와 `-`·`*` 글머리 허용 — 형식이 조금 달라 점검이 조용히 꺼지는 경우를 줄임). `adopted:` 값은 첫 ` / `(앞뒤 공백 포함)까지로 자른다 — 이전에는 첫 `/`에서 잘라 `lsp:/opt/bin/x` 같은 경로형 토큰이 깨졌다.

### 복사 산출물
- `conventions/*/project-convention.md`(6종) › Project Decisions › Code Navigation 슬롯: 변경 — 값 구분자 설명을 "`/`로 구분, 목록 안에서는 `/` 금지"에서 "` / `(앞뒤 공백 포함)로 구분, 경로형 토큰의 `/`는 허용"으로 바꿨다(위 훅 변경과 짝). 슬롯을 `미확정`으로 둔 프로젝트는 영향이 없고, 이미 채운 프로젝트는 값 형식(` / `)이 그대로여서 고칠 필요가 없다.
- `refs/code-navigation.md` › §6: 변경 — "`--version`을 직접 실행해 본다"를 서버마다 지원이 다르다는 설명으로 바로잡았다.
- `assets/chrome-debug.sh` › 헤더 주석: 변경 — 참조하는 스킬 이름만 `devoks-core:maintain-project-harness`로 바꿨다(동작 불변). 바이트가 달라지므로 SessionStart 훅이 `~/.devoks/bin/chrome-debug.sh` 갱신을 안내한다 — 주석만 바뀐 것이라 거부해도 된다.
- `conventions/react-web/project-convention.md` › 서문(Next.js 전환 안내): 변경 — 참조하는 스킬 이름만 바꿨다(동작·슬롯 불변). react-web preset을 쓰는 프로젝트만 해당하며 거부해도 된다.

### 동작 변경 (자동 갱신)
- 훅 안내문, setup·maintain 본문의 상호 참조, description 트리거(`CLAUDE.md 점검` 추가), 커맨드 description을 새 이름·범위에 맞췄다. 기능 변경은 없다.

### 적용 방법
- 이미 setup한 프로젝트는 provenance 재설정이 필요 없다. 옛 이름을 적어 둔 팀 문서·메모가 있으면 새 이름으로 바꾼다. 위 복사 산출물 두 건은 `/devoks-core:maintain-project-harness`의 "base 갱신"·스크립트 갱신에서 반영한다.

## 2.19.0 — 2026-12-02

### 복사 산출물
- 변경 없음 — base·preset·스크립트는 그대로다.

### 동작 변경 (자동 갱신)
- `commands/setup-project-convention.md`: **9단계 "프로젝트 CLAUDE.md 확인·구성"** 추가. 위치는 `.claude/CLAUDE.md`와 루트 `CLAUDE.md`를 둘 다 본다(둘 다 로드된다). 파일이 없으면 코드가 있는 프로젝트는 내장 `/init` 실행을 제안(위임)하고, 그린필드는 TRD 초안(없으면 건너뜀)으로 사실 칸을 만든다. 만든 뒤·기존 파일에는 하네스가 읽는 계약 항목(실행 명령·민감 파일)이 내용 있게 있는지 점검해 누락분만 섹션 단위로 추가 제안하고, project-convention과의 충돌을 알린다. 기존 9단계 후속 안내는 10단계가 됐다. 일반 설치 경로에는 CLAUDE.md를 만드는 절차가 없었다(템플릿은 폴백 `setup.sh`가 `cp` 명령을 출력만 했다).
- `skills/setup-preset-manage`: **"CLAUDE.md 점검·구성" 절**과 Overview 표 행 추가 — 절차는 위 9단계를 SSOT로 참조하고, 그린필드에서 건너뛴 뒤 코드가 생긴 경우·스택 전환 뒤·점검 요청의 재진입만 정한다.
- `hooks/check-setup-state.sh`: setup을 거친 프로젝트에 소스가 있는데 CLAUDE.md가 두 위치 어디에도 없으면 한 줄 안내한다(코드가 없는 그린필드는 안내하지 않는다).

### 적용 방법
- 이미 setup한 프로젝트는 CLAUDE.md가 있으면 영향이 없다. 없으면 SessionStart 훅이 안내하므로 `/devoks-core:setup-project-convention` 9단계 또는 `setup-preset-manage`의 "CLAUDE.md 점검·구성"으로 만든다.

## 2.18.0 — 2026-12-02

### 복사 산출물
- `refs/code-navigation.md`: **추가(신규 base)** — 코드 탐색 가이드. 문체는 규칙이 아니라 **가이드**다(환경에서 쓸 수 있는 도구를 에이전트가 판단, 도구 설명과 충돌하면 도구 설명, 실패·지연 시 fallback). 권장 기본 세트(rg·ast-grep·Read), 쓸 수 있는 상태일 때 고려할 도구(LSP·CodeGraph·Serena)와 주의, 쓰기 전 확인(설치·초기화·빈 결과 교차 확인), 프로젝트 판정 단서, 도입 전 실측 절차(같은 질문 3~5개를 rg 대 후보 도구로 비교), 설치·환경 함정(서버 PATH와 Node 버전, `/reload-plugins`, tsconfig 없으면 빈 결과, 프로젝트별 초기화), 기록 위치. 탐색 도구 기준이 대상 프로젝트에 전달되는 경로가 없었다(저장소 `shared/templates`는 설치본에 도달하지 않는다). 프로젝트에 영향 없는 문서라 거부해도 된다.
- `conventions/*/project-convention.md`(6종) › Project Decisions: 추가 — **Code Navigation** 슬롯. 첫 줄은 `adopted: <쉼표 목록> / measured: <날짜> / 근거: <한 줄>`이고(템플릿을 고치지 않았으면 `미확정` = rg·ast-grep만), 하위에 **가이드 줄**을 둔다 — 기본 두 줄(rg·ast-grep 먼저 고려, 쓸 수 있는 도구 고려·초기화 안 된 도구는 쓰지 않음·빈 결과는 rg로 교차 확인, 다른 도구를 판단해 쓰는 것은 막지 않음)과 채택 도구별 "이득이 확인된 작업" 줄. 항상 로드되는 `project-convention.md`에 있어야 도구를 고르는 시점에 닿는다(ref는 필요할 때만 읽힌다). 6개 preset이 같은 문구다(ast-grep 절과 같은 동기화 선례). SessionStart 훅은 첫 줄 `adopted:`만 읽으므로 형식을 지킨다. LSP는 `lsp:<서버 바이너리>`로 적는다.
- `conventions/README.md`는 플러그인 내부 문서라 복사 산출물이 아니다(공통 골격에 슬롯 추가 명시).

### 동작 변경 (자동 갱신)
- `hooks/check-setup-state.sh`: **serena·codegraph를 opt-in으로 전환** — 미설치·미초기화 경고를 슬롯 `adopted:`에 채택된 프로젝트에서만 낸다(이전에는 소스가 있는 모든 프로젝트에 매 세션 초기화를 안내했다). 채택 도구에 한해 헬스 체크를 추가했다: rg·ast-grep 바이너리와 `lsp:<바이너리>`의 PATH 존재(실행 가능 여부까지 보는 점검은 3.0.0에서 제거 — 아래 참고). 미채택·미확정이면 침묵한다. `BASE_FILES`에 `refs/code-navigation.md`를 추가했다(`refs_ready()`는 "설치 완료" 최소 집합이라 그대로 — 넣으면 이미 setup한 모든 프로젝트가 "setup 필요"로 오탐된다. 신규 base는 "base 갱신 권장" 경로가 맡는다).
- `commands/setup-project-convention.md`: **8단계 "코드 탐색 도구 확정"** 추가(기본 rg·ast-grep, 후보마다 지금 실측/나중에/미도입, serena·codegraph는 실측 뒤에만 채택, 슬롯 가이드 줄 작성). 판정 단서·실측 절차·환경 함정은 ref를 가리킨다. 기존 8단계 후속 안내는 9단계가 됐다. base 7종 표기를 8종으로 바꿨다.
- `commands/setup-mcp.md`: serena·codegraph를 "권장/선택"에서 **채택 시에만**으로 낮췄다(user scope 설치는 미채택 프로젝트에도 도구를 노출한다). ast-grep 단계 설명에 rg 기본과 탐색 기준 참조를 추가했다.
- `skills/setup-preset-manage`: base 7종 표기를 8종으로, 목록에 `code-navigation.md`를 추가했다.

### 적용 방법
- 이미 setup한 프로젝트는 SessionStart 훅이 "base 갱신 권장"을 안내한다 — `devoks-core:setup-preset-manage`의 "base 갱신"으로 `refs/code-navigation.md`(신규)를 받고, preset diff에서 Code Navigation 슬롯을 선택 적용한다. 슬롯을 채우지 않으면 `미확정`이라 serena·codegraph 안내는 더 이상 나오지 않는다. 지금까지 쓰던 serena·codegraph를 계속 쓰려면 슬롯 `adopted:`에 적어야 훅이 점검한다.

## 2.17.0 — 2026-12-01

### 복사 산출물
- `conventions/{react-web,nextjs}/project-convention.md` › Performance › Web Vitals (LCP·CLS·INP): 추가 — 지표 기준 SSOT(web.dev)와 field 75백분위 판정 원칙, 프레임워크가 강제하지 않는 원인 규칙(CLS 자리 확보·`transform` 애니메이션, LCP 후보 지연 로딩 금지·우선 로드, INP 핸들러의 보이지 않는 작업 분리), field 계측 수단(nextjs `useReportWebVitals`, react-web `web-vitals`), 프로덕션 빌드 측정. 성능 지침이 리렌더 최적화뿐이고 Web Vitals 원인·측정 기준이 없었다. nextjs는 `next/image`가 크기를 강제하므로 그 밖의 요소만 적었고, LCP 이미지는 Next.js 16 Image 문서대로 기본 `loading="eager"` + `fetchPriority="high"`, `preload`는 LCP가 하나로 확정될 때만(`priority`는 deprecated)으로 적었다. react-web은 JSX `fetchPriority`(camelCase)와 HTML `fetchpriority`를 구분하고, SPA가 `index.html`을 공유하므로 HTML preload는 전 진입 공통 LCP일 때만, 라우트별이면 `react-dom` `preload()`로 적었다.
- `conventions/{react-web,nextjs}/project-convention.md` › Project Decisions › Performance: field 값의 라우트 귀속(하드 내비게이션 단위, soft navigation은 옵트인) 확인 단서 포함.
- `conventions/{react-web,nextjs}/project-convention.md` › Testing: 추가 — 성능 측정(선택) 한 줄(프로덕션 빌드, 반복 측정 중앙값, LCP 확정 뒤 값, INP 미측정은 통과 아님, Lighthouse CI 중앙값 집계).
- `conventions/{react-web,nextjs}/project-convention.md` › Project Decisions: 추가 — **Performance** 슬롯(측정 대상 라우트·목표 참조·field 계측·lab 측정·게이트, 기본은 리포트만). 템플릿 그대로면 `미확정`. 성능을 쓰지 않는 프로젝트는 `미확정`으로 두면 된다.

### 적용 방법
- 이미 setup한 프로젝트는 `devoks-core:setup-preset-manage`로 diff를 보고 선택 적용한다. Performance 슬롯은 새 슬롯이다 — 성능 NFR이 없으면 `미확정`으로 두어도 된다.

## 2.16.0 — 2026-12-01

### 복사 산출물
- `refs/workflow.md` › Testing: 변경 — 테스트 기준 SSOT(`test-quality-bar.md`)와 Project Decisions Test/E2E·Coverage 슬롯을 가리키는 줄을 추가했다. 기준이 문서마다 흩어져 있었다.
- `refs/workflow.md` › 검증 파이프라인: 추가 — format·lint → 타입체크 → 단위·통합 → E2E → 요구·실동작 순서와 층별로 잡는 것·못 잡는 것·실패 시 처리. 게이트가 층별로 어디서 막는지 한 곳에 정의된 표가 없었다.
- `refs/workflow.md` › 자체 검증과 사람 검증: 추가 — 보고 상태 3종(검증됨·미검증·사람 확인 필요), 사람 확인으로 넘길 대상, 에이전트가 하지 않는 것(테스트 삭제·스킵·단언 약화, 임계값 하향, 미실행 검증을 확인했다고 쓰기), 구현자와 검증 주체 분리.
- `refs/workflow.md` › Pre-commit: 변경 — "Lefthook: ESLint·Prettier"를 프로젝트가 채택한 lint·format 도구 참조로 바꿨다. Biome 단독이 기본인 preset과 충돌해 두 도구를 겹치게 지시하고 있었다.
- `conventions/{react-web,nextjs,react-native}/project-convention.md` › Lint/Format 선택: 추가 — 비동기 버그 클래스(미처리 Promise·Promise 오용) 검출을 도구와 무관하게 CI 게이트로 닫는 기준. Biome 규칙은 공식 문서상 nursery(v2.0~)라 버전 고정을 적었다.
- `conventions/*/project-convention.md`(6종) › Testing: 추가 — 커버리지 한 줄(수치는 바닥, Project Decisions Coverage를 따름). › Project Decisions: 추가 — **Coverage** 슬롯(측정 도구·브랜치 우선·신규/변경 코드 하한·기존 코드 기준선·제외 대상·게이트 위치). 하한은 기본 권장값(신규·변경 코드 브랜치 75%, 핵심 도메인 로직 90%, 근거 Google Testing Blog 2020)을 출발점으로 제시하되 팀이 바꾸거나 `미확정`으로 둘 수 있다.
- `conventions/react-native/project-convention.md` › Testing: 추가 — 타입체크 분리, 시간·비동기(순서 역전·unmount 후 응답), E2E 런타임 오류 실패 처리, 접근성(`getByRole` 한계와 사람 확인), 에이전트가 실행 못 하는 영역은 사람 확인으로 남기기. 웹 preset에는 있고 RN에만 없던 항목이다.

- `conventions/*/project-convention.md`(6종) › Coverage 슬롯: 변경 — 템플릿을 고치지 않으면 `미확정`으로 읽는다고 명시하고, 도구 임계값이 전체·glob·파일 단위라 신규·변경 코드 기준에는 diff 커버리지 도구가 필요하다는 주의를 추가했다. `refs/workflow.md`·preset의 `test-quality-bar` 참조에 "devoks-sdlc 설치 시"를 붙였다(core는 sdlc에 의존하지 않는다).

### 적용 방법
- 이미 setup한 프로젝트는 `devoks-core:setup-preset-manage`로 diff를 보고 선택 적용한다. **Coverage 슬롯은 새 슬롯이라 값을 채워야 한다** — `미확정`으로 두면 수치 게이트가 없는 상태이며 완료 보고에 "커버리지 하한 미정"이 남는다.

## 2.15.0 — 2026-11-30

### 복사 산출물
- `conventions/{react-web,nextjs,react-native}/project-convention.md` › Module Structure & Shared Placement: 추가 — 「모듈 내부 구성 (`features/<domain>/`)」. 역할 어휘(`components/`·`hooks/`·`utils/`·`types/`·`constants/`·`styles/`, RN은 `screens/` 추가)를 미리 고정하고, 디렉터리는 전환 신호를 넘은 역할만 만든다(빈·1파일 디렉터리 금지). 기본 신호: 컴포넌트·훅(·화면) 3개 이상 / 세그먼트 파일이 변경 이유별 2개 이상으로 나뉘거나 500줄 초과 / 모듈 루트 8개 초과. 디렉터리가 된 역할은 통째 이동, 데이터 세그먼트(api·store·schema·actions·query)는 단일 파일 유지, 역할 디렉터리 안이 변경 이유별로 갈리면 하위 기능 분할, 타입·스타일 배치 기준. 기존 preset엔 base [Structure] "응집 전까지 평평" 원칙만 있고 feature 모듈이 커질 때의 분류 기준이 없었다. 수치는 기본값이며 S2에서 조정 가능하다
- 같은 파일 › Project Decisions S2: 변경 — 예시를 세그먼트·역할 디렉터리 어휘·전환 기준으로 바꿨다. react-web·react-native의 "모듈 파일이 8개를 넘으면 하위 디렉터리"(무엇을 기준으로 나눌지 없음)와 nextjs의 응집 기준이 어긋나 있던 것을 정렬했다
- 같은 파일 › Naming: 변경 — 상수 파일 PascalCase(`SchemaNames.ts`)와 유틸 `debug.util.ts`를 세그먼트 표기(`<domain>.constants.ts`·`<domain>.utils.ts`·`<domain>.styles.ts`)로 통일했다. 기존 프로젝트가 PascalCase 상수 파일을 이미 쓰고 있으면 거부해도 된다(S2에 실측 표기 기록)
- `conventions/{react-web,nextjs}/project-convention.md` › Core Rules: 변경 — "커스텀 훅은 `hooks/` 디렉토리"(조건 없는 역할 디렉터리 강제 — base [Structure]와 충돌)를 "모듈 내부 구성·S2를 따른다"로 바꿨다
- `conventions/{react-web,nextjs,react-native}/project-convention.md` › Import Order: 변경 — layer-first 경로 예시(`../../common/`·`../../constants/`·`../../store/`·`../../model/`)를 feature 모듈 기준 경로로 바꿨다(에이전트가 예시 경로를 모방해 S1과 다른 구조를 만드는 위험)
- `conventions/*/project-convention.md`(6종) › 머리말: 추가 — 본문 코드 예시의 경로·디렉터리명은 설명용이고 구조 슬롯(S1~S8)이 우선하며, 슬롯이 `미확정`이면 예시 경로로 구조를 만들지 않는다는 우선순위 문장. setup은 슬롯만 채우고 본문 예시는 남으므로 에이전트가 예시 경로를 모방할 수 있었다(본문 예시를 슬롯 값으로 치환하는 안은 upstream diff가 로컬 커스터마이징으로 잡혀 기각)
- `conventions/{react-web,nextjs}/project-convention.md` › Styling: 변경 — z-index SSOT를 고정 경로 `constants/ZIndexHelper.ts`에서 "`zIndex.constants.ts` 파일 하나, 위치는 S3 앱 범용 단계"로 바꿨다(Naming 통일 + 위치는 프로젝트 슬롯이 결정 — 고정 경로로 읽히던 문제 해소). 기존 경로를 쓰는 프로젝트는 거부해도 된다

## 2.14.0 — 2026-11-27

### 복사 산출물
- `conventions/nextjs/project-convention.md` › Testing: 추가 — 하이드레이션(조작 유실 원인과 공식 해법: 하이드레이션 전 컨트롤 disabled → Playwright auto-wait, 고정 대기 금지), Route Handler 테스트(`new Request`로 직접 호출 — 입력 파싱·인가·오류 변환 검증, 요청 범위 API 의존 핸들러는 동작 확인 후 우회). `devoks-sdlc` test-quality-bar에 "API는 in-process 호출"·"상호작용 가능 상태 대기" 공통 원칙을 넣으면서 Next.js 구체 방법을 preset에 두었다
- `conventions/{react-web,nextjs}/project-convention.md` › Testing: 추가 — E2E 런타임 오류(`pageerror`·console `error` 수집 → 실패 처리), 시각 회귀 선택 항목(도입은 TRD §2.2, 기준 이미지 검토 후 갱신)

## 2.13.0 — 2026-11-27

### 복사 산출물
- `conventions/{react-web,nextjs}/project-convention.md` › Stack·Testing: 추가 — MSW(네트워크 경계 mock: `onUnhandledRequest: 'error'`·테스트마다 `resetHandlers`, 핸들러는 S8 위치), Playwright E2E 역할(핵심 사용자 흐름 — 대상·시점·게이트는 `Test/E2E` 슬롯), Vitest Browser Mode 선택 항목(happy-dom으로 믿을 수 없는 레이아웃·observer 의존 컴포넌트 — 도입은 TRD §2.2). 기존엔 Playwright가 접근성 검사·async Server Component 용도로만 있었고 네트워크 mock 기준이 없었다
- `conventions/react-native/project-convention.md` › Stack·Testing: 추가 — MSW(`msw/node`) 네트워크 mock, E2E(Maestro 기본 제안 / gray-box 동기화가 필요하면 Detox — 선택은 TRD §2.2). 기존엔 E2E 항목이 없었다
- `conventions/android/project-convention.md` › Stack·Testing: 변경 — `JUnit5`를 `JUnit4`로 정정했다. Compose 테스트 규칙(`ui-test-junit4`)과 Robolectric runner가 JUnit4 기반이고 JUnit5는 서드파티 `android-junit5` 플러그인이 필요하다. Robolectric(로컬 JVM)·대역(fake 우선, MockK, `MockWebServer`)·E2E(Compose UI Test / Maestro) 항목을 추가했다
- `conventions/ios/project-convention.md` › Stack·Testing: 변경 — XCTest 단독을 "신규 단위 테스트는 Swift Testing, UI(XCUITest)·성능은 XCTest, 공존·일괄 이관 금지"로 바꿨다(Apple 마이그레이션 가이드). `URLProtocol` stub 대역과 E2E(XCUITest / Maestro) 항목을 추가했다
- `conventions/*/project-convention.md`(6종) › Project Decisions: 추가 — `Test/E2E` 슬롯(TRD §2.2 도구 준수·E2E 대상 흐름·실행 환경·실행 시점·게이트 또는 미강제 사유). 강제 여부는 하네스가 정하지 않고 프로젝트 초기화 때 이 슬롯에서 확정한다

## 2.12.0 — 2026-11-25

### 복사 산출물
- `conventions/{react-web,nextjs}/project-convention.md` › Performance › 메모이제이션: 추가 — `useMemo`·`useCallback`·`memo`의 목적(비싼 재계산 방지 / 참조 동일성이 의미 있는 곳의 리렌더·effect 재실행 방지)과 도구별 쓰는/쓰지 않는 경우 표, 규칙(측정 먼저·구조로 먼저·`memo`는 props 안정화와 한 묶음·deps 검사 비활성 금지·메모이제이션에 의미를 기대지 않음·Zustand selector 우선과 `useShallow`)을 넣었다. 기존 문구가 "context value는 무조건 useMemo", "이벤트 핸들러는 useCallback"처럼 습관적 사용을 유도했고 `memo`·사용하지 않는 기준이 없었다. DOM 요소에 직접 주는 핸들러의 `useCallback`은 효과가 없다
- `conventions/{react-web,nextjs}/project-convention.md` › Performance › React Compiler: 추가 — 선택 도입(기본 미사용), 켠 프로젝트의 수동 메모이제이션 축소 기준, 빌드 비용(Babel 경유), bail-out 검출 수단(ESLint `eslint-plugin-react-hooks` compiler 규칙 `recommended-latest` / Biome `nursery/useReactCompiler` v2.5.8+ — nursery라 게이트 금지), 시범 → 전체 도입 순서
- `conventions/{react-web,nextjs}/project-convention.md` › Performance 목록: 변경 — `useMemo: context value, 비용 높은 계산`·`useCallback: 이벤트 핸들러` 두 줄을 "메모이제이션 기준을 통과할 때만" 참조로 바꿨다
- `conventions/{react-web,nextjs}/project-convention.md` › Component Pattern › Context / Provider: 변경 — "`useMemo`로 context value 감싸기"를 value가 객체·배열·함수일 때만으로 좁혔다(원시값 하나면 불필요)
- `conventions/{react-web,nextjs}/project-convention.md` › Pitfalls: 변경·추가 — "파생 값 → 계산 또는 `useMemo`"를 "렌더 중 계산, 비용이 측정되면 그때 `useMemo`"로 바꾸고, 습관적 메모이제이션 행을 추가했다
- `conventions/{react-web,nextjs}/project-convention.md` › Project Decisions: 추가 — `React Compiler` 슬롯(사용 여부·범위·사유·bail-out 검출 수단)
- `conventions/{react-web,nextjs}/project-convention.md` › Performance › 메모이제이션: 변경 — "deps 검사를 끄지 않는다"를 "hooks 규칙을 켜고 끄지 않는다"로 바꿨다. ESLint는 `eslint-plugin-react-hooks`를 `plugins`에 등록만 하면 켜지는 규칙이 0개라 recommended spread가 필요하고, Biome은 react 도메인 recommended로 기본 활성이다. 설치 프로젝트에서 플러그인 등록만 된 채 hooks 규칙이 전부 꺼져 있던 사례가 있었다
- `conventions/{react-web,nextjs}/project-convention.md` › Project Decisions: 추가 — `Hooks lint` 슬롯(rules-of-hooks·exhaustive-deps 레벨, compiler 계열 규칙 사용 여부, 기존 위반 기준선 방식)

## 2.11.0 — 2026-11-23

### 복사 산출물
- `rules/agent-principles.md` › [Code Smells] Avoid While Writing: 추가 — 생성 단계에서 만들지 않을 코드 냄새 6개 원칙을 넣었다(Fowler 『리팩터링』 2판 24종 중 기존 규칙이 다루지 않는 9종을 6개로 묶음). 이름은 의도를 드러냄 / 매개변수는 적게, 동작 플래그 인자 금지 / 섞이면 사고 나는 값만 도메인 타입으로 / 같은 판별값 분기는 한 곳에서 망라성까지 / 변이는 지정 state SSOT 안에서만 / 동작은 데이터 곁에. 이미 다른 규칙이 판정하는 냄새(DRY·YAGNI·Code Size·[Structure]·Comment Rules)는 그 규칙으로 넘기고, 각 항목은 지표가 아닌 판단이라고 명시했다. 원칙에 "생기지 않게"가 없어서 구현 단계에 냄새를 막을 근거가 없었다. 불변성은 참조용 `engineering-principles.md`에만 있어 실질적으로 적용되지 않았다
- `refs/code-review.md` › §5 Code Quality: 변경 — "Code smells나 anti-patterns가 있는가?"를 Code Smells 신호표 참조로 바꿨다. 복잡도 항목에는 "lint 게이트가 있으면 그 결과 우선·중복 기재 금지, 수동 리뷰는 책임 기준"을 덧붙였다. 기준 없는 한 줄이라 판정이 실행마다 달랐다
- `refs/code-review.md` › §5 Code Smells: 추가 — 냄새 7행(탐지 신호·권장 리팩터링 기법명·기본 심각도)을 넣었다. 다른 기준이 판정하는 냄새를 어디로 보내는지, 지적하지 않는 냄새(반복문·데이터 클래스·상속 포기)와 그 이유, 고치는 쪽이 구조를 더 늘리면 지적하지 않는다는 오탐 가드를 함께 적었다
- `refs/engineering-principles.md` › 9. Immutability First: 변경 — 에이전트에게 실제로 적용되는 형태는 agent-principles [Code Smells] "Contain mutation"이라는 참조 1문장을 추가했다
- `conventions/{react-web,nextjs,react-native,python-fastapi,android,ios}/project-convention.md` › Coding Style › Complexity Gate: 추가 — [Code Smells]와 Code Size 중 기계로 잴 수 있는 것(함수 길이·인지/순환 복잡도·매개변수 수·매개변수 재할당/전역 재할당)을 스택별 lint 규칙으로 막는 장치를 넣었다. Biome·ESLint / Ruff / detekt / SwiftLint 규칙명과 기본값은 공식 문서로 확인했다. 숫자는 대리지표라 hard limit와 극단값만 실패시키고, target과 책임 분리 판단은 리뷰에 남긴다. suppress는 그 줄에서만 사유와 함께 허용하고, 기존 코드베이스는 기준선을 고정해 새 위반만 실패시킨다. 분기 망라성(TS `satisfies Record`·`never`, Python `assert_never`, Kotlin `when` 식, Swift `switch` 무 `default`)을 함께 적었다. Biome `useExhaustiveSwitchCases`는 nursery라 게이트에서 뺐다. Android·iOS는 lint 도구가 스택에 없어 "도입하면" 조건으로 적었고, 도입하지 않는 프로젝트는 슬롯에 이유를 남긴다
- `conventions/*/project-convention.md` › Project Decisions: 추가 — `Complexity Gate` 슬롯(규칙·값·기준선 방식). 장치는 preset에 두고 값은 setup에서 확정한다는 원칙을 따랐다

## 2.10.3 — 2026-11-20

### 스킬·커맨드·훅
- `setup-preset-manage` › 다음 단계 안내: 디자인 파일이 있고 WIREFRAMES가 없을 때 안내 문구를 "기존 디자인 역문서화"에서 "기존 디자인으로 WIREFRAMES 작성"으로 바꿨다. devoks-sdlc `product-design-author`가 역문서화 모드를 없애고 일반 작성의 입력 규칙으로 흡수했다. 호출 명령은 같다

## 2.10.2 — 2026-11-20

### 복사 산출물
- `conventions/nextjs/project-convention.md` › Pitfalls: 추가 — 라우트 segment config(`maxDuration`·`revalidate`·`runtime` 등)에 import한 상수나 식을 쓰는 실수. 값은 정적 분석이 가능해야 하므로(Next.js 문서 "must be statically analyzable") 리터럴로 쓰고, 공유 상수와 같은 값인지는 테스트로 고정한다. careerstack F-4에서 데드라인 예산 상수를 `maxDuration`에 import하려다 발견했다

## 2.10.1 — 2026-11-19

### 스킬·커맨드·훅
- `commands/setup-project-convention` › 0. 대상 루트 확정·Rules: 추가 — 대상 루트를 `${CLAUDE_PROJECT_DIR:-$PWD}`로 고정하고 이후 경로를 `<루트>/.claude/...` 절대 경로로 다룬다. 루트가 `$HOME`이거나 프로젝트 시그널이 없으면 중단하고 확인받는다. `~/.claude/`에 쓰지 않는다는 규칙을 추가했다. 지금까지는 `.claude/...` 상대 경로만 적혀 있어서, 홈에서 연 세션에서 실행하면 user scope `~/.claude/rules·refs/`에 쓸 수 있었다. 레거시 `sync-context.sh`(`${CLAUDE_PROJECT_DIR:-.}/.claude`)가 실제로 `~/.claude/refs/`에 사본 4개를 남겼다
- `skills/setup-preset-manage` › 1. 현황 파악: 추가 — 같은 대상 루트 확정 가드를 넣었다. provenance가 없을 때 타는 "스냅샷 없는 프로젝트" 경로는 사본을 갱신하고 provenance를 새로 만든다. 그래서 홈에서 실행하면 `~/.claude/refs/` 잔재를 갱신 대상으로 잡을 수 있었다

## 2.10.0 — 2026-11-19

### 복사 산출물
- `rules/agent-principles.md` › 20. Record Engineering Decisions: 변경 — ADR 대상 판정을 "신호 하나 이상(OR)"에서 "세 관문 모두(AND)"로 좁혔다: (A) 아키텍처 범위 (B) 되돌리기 비용 큼 (C) 실재한 대안 대비 이유가 커밋·PR에 남지 않음. 제안 시 통과 관문을 밝히고, 스택 기준선을 언어·라이브러리마다 ADR로 쪼개지 않으며, 브랜드·비주얼·모션·개발 도구·작업 프로세스는 ADR이 아니고, 본문은 이유 중심으로 짧게 쓴다는 문장을 추가했다. OR 판정 때문에 초기 설정에서 빈약한 ADR이 대량으로 쌓이고 아키텍처와 무관한 결정(브랜드 모티프 등)까지 기록됐다(careerstack ADR-001~027)

## 2.9.0 — 2026-11-17

### 스킬·커맨드·훅
- `skills/setup-preset-manage` › 2단계: 추가 — "제품 문서 이관 안내(읽기 전용)". 업데이트 후 일괄 점검에서 PRD는 있는데 같은 디렉터리에 `WIREFRAMES.md`가 없으면 1줄 안내(`*.pen`이 있으면 `devoks-sdlc:product-design-author` 역문서화, 없으면 와이어프레임 단계). 판정·작성은 하지 않는다. 플러그인이 새 제품 문서 단계를 추가해도 이미 진행 중인 프로젝트에 알려 줄 경로가 없었다(careerstack 2026-11-17 — 디자인을 문서 단계 도입 전에 `.pen`으로 먼저 그려 WIREFRAMES.md가 생긴 적이 없음)

## 2.8.0 — 2026-11-17

### 복사 산출물
- `conventions/nextjs/project-convention.md`: 추가 — Next.js App Router 전용 preset. react-web을 골격으로 하되 Stack(Next 16·`proxy`·next-intl), Module Structure(파일 단위 실행 경계·`app/`은 진입점만·인프라 vs 도메인), **Server Architecture**(진입점 → 서비스 → DAL → 인프라, 진입점별 데이터 접근 표, Server Action = 공개 엔드포인트, `proxy`는 낙관적 검사만, React `cache`는 render pass 한정, 오류 전파, lint import 제한), Client Data Fetching(상호작용 읽기만 TanStack Query + Route Handler), Store(요청별 `createStore` 팩토리), Routing(라우트 그룹·private folder), Testing(async Server Component는 E2E, `server-only` mock), Security·Pitfalls·Project Decisions·S1~S8 Next 예시를 새로 썼다. 근거는 Next.js 공식 가이드(`data-security`·`authentication`·`backend-for-frontend`·`project-structure`·`file-conventions/proxy`·`testing/vitest`)와 Zustand Next.js 가이드. App Router의 구조 결정이 react-web의 "SSR Variant" 몇 줄로는 담기지 않아, 프로젝트마다 로컬 커스터마이징으로 흩어지고 재사용되지 않았다(careerstack ADR-030)
- `conventions/react-web/project-convention.md` › Stack·SSR Variant·Module Structure·TypeScript·Routing·Security·Project Decisions: 변경/삭제 — Vite CSR SPA 전용으로 좁혔다. SSR Variant 절을 "Next.js는 `nextjs` preset" 안내로 바꾸고, Framework(SSR) 줄·SSR 실행 경계 항목·Routing SSR 줄·`Rendering Mode` 슬롯·`NEXT_PUBLIC_`·`next` 도메인 언급을 지웠다. 한 문서에 CSR/SSR 두 갈래를 두면 결정 뒤 반대쪽을 지우는 수작업이 남고, SSR 쪽은 구조 결정을 담을 자리가 없었다
- `refs/web-security.md` › frontmatter `scope`: 변경 — `react-web` → `react-web, nextjs`. 같은 웹 보안 가이드를 두 preset이 공유한다
- `conventions/README.md` › Presets: 추가 — `nextjs/`, ast-grep 절 동일 유지 대상 6개로

### 스킬·커맨드·훅
- `hooks/check-setup-state.sh` › `scoped_ref_files()`: 변경 — refs `scope`를 쉼표 구분 preset id 목록으로 해석(단일값과 호환). base stale 판정이 nextjs 프로젝트의 `web-security.md`도 보게 한다
- `commands/setup-project-convention.md` › 1·2단계: 추가 — Next.js 감지 시그널(`next` 의존성·`next.config.*`·`app/`, 모노레포 앱 패키지)과 추천 규칙(`next`가 있으면 React Web보다 우선). › 6단계: 스택 한정 refs를 scope 목록 기준으로 복사. › 7단계: 추가 — "현행 vs 목표 비교" 하위 단계. TRD §3.1(앱 내부 아키텍처)이 있으면 그것이 목표, 없으면 preset 구조 고려사항으로 목표 후보를 제안해 슬롯마다 현행 유지/목표로 전환/미확정을 고르게 하고, 슬롯 값은 목표 구조로 적고 다른 현행 코드는 관찰 목록(리팩토링 후보)으로 남긴다. 실측만으로 슬롯을 채우면 지금 구조가 맞는지 묻지 않은 채 규칙으로 굳었다(careerstack 2026-11-12 → ADR-030 리팩토링)
- `commands/setup-project-convention.md` › 1·7·8단계: 추가 — 기술 설계 시그널(TRD §2 `stack preset`·§3.1)과 근거 우선순위(그린필드는 TRD가 1순위 — TRD도 없으면 TRD 먼저 권장, 브라운필드는 코드가 1순위 — TRD와 다르면 차이를 보여 주고 질문), 그린필드에서 이 커맨드의 제자리(TRD 직후·첫 FRD/PLAN 전), 그린필드 슬롯 입력 우선순위(TRD §3.1 → preset 예시는 제안만, §3.1이 없으면 S1·S3·S5는 TRD 먼저 권장 또는 미확정), 골격 B-n 구현 직후 실제 디렉터리와 S1~S3 대조 안내. 코드가 없는 그린필드에서는 코드 시그널이 비어 preset이 근거 없이 질문으로만 골라졌고, 커맨드가 0단계(최초 1회)에만 묶여 스택이 정해지기 전에 돌거나 첫 PLAN 뒤로 밀렸다
- `skills/setup-preset-manage`: 변경 — 전환 대상에 Next.js·Python FastAPI 추가, react-web(SSR Variant) → nextjs 전환 안내(슬롯 값 보존), 두 preset이 공유하는 scoped ref는 전환 시 삭제 확인 대상에서 제외, 슬롯 확정 시 "현행 vs 목표" 비교를 거치도록 연결

> 이미 setup한 Next.js 프로젝트(react-web SSR Variant 기반): `devoks-core:setup-preset-manage`로 `nextjs` 전환을 진행한다. 구조 슬롯 값과 로컬 SSR 커스터마이징은 유지·이관 대상으로 먼저 보여 준다. 슬롯을 현행 실측으로만 채웠다면 같은 흐름에서 "현행 vs 목표" 비교를 다시 돌린다.

## 2.7.1 — 2026-11-12

### 복사 산출물
- `refs/engineering-principles.md` › [Structure & Design] #12 Separation of Concerns: 변경 — "책임 = 변경 이유이며 파일 경계가 아니다, 같은 이유로 바뀌는 함수는 같은 파일"을 덧붙이고 [Structure]를 가리킴. "function마다 책임 하나"가 "함수 1개 = 파일 1개"로 읽혀 과분할 근거가 됐다(careerstack B-7)
- `refs/code-review.md` › Layered Examination Level 1: 변경 — "구조가 일관적인가?"에 판정 기준([Structure]·구조 슬롯 S1~S8)과 신호(함수별 소파일 군집, S4 밖 하위 barrel, 슬롯과 다른 위치)를 연결. 기준 없는 질문이라 리뷰가 과분할을 놓쳤다
- `conventions/react-web/project-convention.md` › Project Decisions S4 Public API: 변경 — 강제 수단 예시 추가(Biome `performance.noBarrelFile`·`performance.noReExportAll` + 공개면 경로만 `overrides`로 해제)

## 2.7.0 — 2026-11-11

### 복사 산출물
- `rules/agent-principles.md` › [Philosophy] DRY: 변경 — "2곳 이상이면 추출"을 **지식 기준**으로 정정. 사실·규칙(도메인 값·분류·스키마·계산 규칙·문구·토큰·경로)은 첫 사용부터 1곳, 함께 바뀌어야 하는 동일 로직은 2번째에 추출, 차이를 플래그로 흡수해야 하는 유사 코드는 3번째 사례로 변하는 축이 보일 때까지 복제 유지, 호출처별 분기가 늘면 인라인으로 되돌림. 기존 문구는 비슷한 코드까지 즉시 추출하게 해 잘못된 추상화를 부를 수 있었다
- `rules/agent-principles.md` › [Philosophy] Reuse-First Ladder (2): 변경 — 기존 자산 탐색을 project convention의 Shared Placement 슬롯 단계 순서(가까운 단계부터)로 하도록 추가. "기존 것을 써라"만 있고 어디를 찾을지가 없어 근처만 찾고 새로 만드는 일이 있었다
- `rules/agent-principles.md` › [Structure] Module Structure & Shared Placement: 추가 — 스택·구조 무관 판정 기준 6개(파일 = 함께 바뀌는 것·단일 함수 파일 허용 사유, 응집 기준 하위 디렉터리, 사용처의 가장 가까운 공통 조상 배치, 범용 공용 계층의 업무 무지·단방향 의존, 모듈 경계당 공개면 1개·순환 0, 공용화 = 계약·강등). 구체값은 Project Decisions 구조 슬롯(S1~S8)이 갖고, 미확정이면 기준만 적용하고 구조를 지어내지 않는다. 구현·설계 경로(code-implementer·design-spec)가 읽는 곳이 `.claude/rules/`라 refs가 아닌 rules에 둔다
- `refs/engineering-principles.md` › [Structure & Design]: 추가 — 배치·공용화 기준은 agent-principles [Structure]·DRY와 구조 슬롯을 따른다는 포인터 1줄(내용 중복 없음)
- `refs/code-review.md` › Code Quality: 변경 — "DRY를 따르고 있는가?"를 지식 기준 DRY 판정으로 바꾸고, 성급한 공용화(사용처 1곳·호출처별 플래그)와 구조 슬롯 위치·기존 공용 자산 중복 신설 체크 2항목 추가. 기존 체크는 중복 신설 방향만 봤다
- `conventions/{react-web,react-native,android,ios,python-fastapi}/project-convention.md` › Coding Style › Module Structure & Shared Placement: 추가 — 판정 기준 SSOT(agent-principles) 포인터 + 스택별 적용 고려사항만(web: 프레임워크 단위·세그먼트 파일·SSR 지시어 경계·barrel·테스트 픽스처 / RN: 플랫폼 파일·`app/` 라우트 / android: Gradle 모듈·`internal`·Kotlin 파일 묶음 / ios: target·access control / python: 역할 파일·`__init__.py` re-export·순환 `ImportError`). android·ios·python의 기존 구조 절은 "제네릭 예시"로 명시. 특정 프로젝트 구조를 규칙으로 고정하지 않기 위해 구체값은 슬롯으로 넘긴다
- `conventions/{5종}/project-convention.md` › Project Decisions: 추가 — 구조 슬롯 S1~S8(Directory Policy·Module Segment·Shared Placement·Public API·Dependency Direction·Promotion·Shared Catalog·Test-only Code), 스택별 예시 placeholder. `미확정` 허용
- `conventions/react-web/project-convention.md` › Project Decisions: 삭제 — `Directory Policy` 한 줄(S1로 대체)

### 스킬·커맨드
- `commands/setup-project-convention.md` › 7. 구조 슬롯 확정: 추가 — 파일 적용 직후 코드베이스 실측(기존)·TRD §8·ADR·preset 예시(신규)로 S1~S8 초안 + 관찰 목록을 만들어 한 메시지로 확인, 미확정 허용, 구조 결정(S1·S4·S5)은 ADR 여부 함께 질문. 기존 7단계(후속 안내)는 8로 이동. 3단계 적용 범위에 6번 항목 추가
- `skills/setup-preset-manage` › 지원 작업·5·6단계: 추가 — 반영 결과 구조 슬롯이 새로 생기거나 비어 있으면 setup 7단계를 이어서 수행(기존 convention의 Directory Policy·SSOT 경로는 슬롯으로 옮기고 중복으로 남기지 않음), 리포트에 미확정 슬롯·관찰 목록

> 이미 setup한 프로젝트: base rules는 `devoks-core:setup-preset-manage`의 "base 갱신"으로, preset 절·슬롯은 같은 스킬의 선택 반영(Coding Style·Project Decisions)으로 가져온 뒤 슬롯 확정 절차를 진행한다. 이미 프로젝트 고유 모듈 규칙을 적어 둔 convention은 그 내용을 슬롯 값으로 옮기면 되고, 새 절을 거부해도 base rule의 기준은 적용된다.

## 2.6.0 — 2026-11-06

### 복사 산출물
- `rules/agent-principles.md` › [State & Context] 19 Persist Decisions: 변경 — 메모리 대상을 작업 선호·피드백·맥락으로 한정하고, 팀 엔지니어링 결정은 저장소 문서로 보낸다. 파일 메모리는 사용자 로컬에만 있어 팀원·CI가 읽지 못하는데, 기존 문구대로면 에이전트가 팀 결정을 개인 메모리에 적을 수 있었다
- `rules/agent-principles.md` › [State & Context] 20 Record Engineering Decisions: 추가 — 이후 코드 작성 방식을 구속하는 엔지니어링 결정(라이브러리·아키텍처·모듈/디렉토리 구조·API 규약·인증·저장/캐싱·테스트 전략)이 되돌리기 비용·모듈 파급·대안 비교·"왜?" 신호 중 하나를 가지면 ADR을 제안하고 사용자 확인 후 `docs/decisions/ADR-NNN-<slug>.md`에 기록. 제품·도메인 정책·버그 수정·기존 패턴 적용은 제외. 스킬 밖 대화에서 내린 결정도 남기기 위한 트리거(형식 SSOT는 devoks-sdlc `adr-guide.md`). 기존 20 Apply Past Feedback은 21로 번호 이동
- `rules/memory-policy.md` › 머리말·계층별 역할·규칙 1·3: 변경 — "저장소 문서"(ADR·PRD·TRD·FRD) 계층을 팀 공유 결정의 SSOT로 추가하고, 파일 메모리는 작업 선호·피드백·맥락의 SSOT로 한정. 충돌 시 팀 결정은 저장소 문서 우선

> 이미 setup한 프로젝트는 `devoks-core:setup-preset-manage`로 base rules를 갱신한다. 로컬에서 규칙 번호(20)를 인용한 문서가 있으면 21로 맞춘다.

## 2.5.0 — 2026-11-04

### 복사 산출물
- `conventions/react-web/project-convention.md` › Stack › Lint/Format: 변경 — `Biome + Oxlint` 병용을 **Biome 단독(기본) / ESLint + Prettier(대안) 택1**로 전환하고 Oxlint 제거. 병용 채택 근거가 기록된 적 없고(2026-07-10 스택 최신화 때 도입), 두 선택지 모두 단독으로 스택 규칙(react·next·tanstackQuery·a11y)을 커버해 병용은 중복 보고·설정 비용만 남는다. 함께 "Biome/Oxlint가 `jsx-a11y`를 커버하지 않는다"는 사실과 다른 서술 정정(Biome `a11y` 그룹 recommended 기본 활성)
- `conventions/react-web/project-convention.md` › Stack › Lint/Format 선택: 추가 — Biome/ESLint 비교표(구성·스택 규칙·타입 인식 규칙·속도)와 ESLint를 고르는 조건(기존 설정·사내 config, type-aware 게이트, Biome에 없는 플러그인)
- `conventions/react-web/project-convention.md` › Stack › SSR Variant: 추가 — Next.js 16 `next lint` 제거·`next build` lint 미실행 → CI에 직접, Biome이면 `next` 도메인
- `conventions/react-web/project-convention.md` › Pitfalls·Project Decisions: 추가 — lint 도구 병용 금지, Lint/Format 택1 기록
- `conventions/react-native/project-convention.md` › Stack › Lint/Format: 변경 — `Biome + Oxlint(+oxlint-config-universe)` → **Biome 단독(기본) / ESLint(`eslint-config-expo`) + Prettier(대안) 택1**, Oxlint 제거. "Biome에 RN 전용 규칙이 없다"는 서술이 사실과 달라 정정(Biome `reactNative` 도메인 존재). Expo 공식 경로는 ESLint(`npx expo lint`)지만 웹 preset과 기본값을 맞추는 사용자 결정 — Biome으로도 lint·format은 동작한다. `oxlint-config-universe`는 Expo 내부 프로젝트용이며 `expo/*` 규칙이 없다
- `conventions/react-native/project-convention.md` › Stack › Lint/Format 선택: 추가 — Biome/ESLint 비교표, ESLint를 고르는 조건, Biome일 때 Expo env 규칙 부재 보완(ast-grep 규칙·리뷰)
- `conventions/react-native/project-convention.md` › Pitfalls: 추가 — `EXPO_PUBLIC_*` 동적 접근·구조분해 시 인라인 안 됨(런타임 `undefined`), lint 도구 병용 금지
- `conventions/react-native/project-convention.md` › Project Decisions: 추가 — Lint/Format 택1과 Biome일 때 env 접근 보완 방식
- `conventions/react-web/project-convention.md` › Stack › Test: 변경 — E2E·접근성 자동검사로 Playwright + `@axe-core/playwright` 추가
- `conventions/react-web/project-convention.md` › Testing: 추가 — 실제 브라우저에서 라우트별 axe 스캔·`violations` 0건 단언, 태그는 TRD §2.1 WCAG 수준을 따름, 자동검사의 한계(키보드·포커스·스크린리더는 수동 보완)
- `conventions/react-web/project-convention.md` › Pitfalls: 추가 — happy-dom에서 axe-core 실행 실패(happy-dom#978)·jsdom의 `color-contrast` 판정 불가, 기존 코드베이스에 0건 게이트를 바로 켜는 문제(기준선 고정 후 신규 위반만 실패)
- `conventions/react-web/project-convention.md` › Project Decisions: 추가 — 접근성 기준·게이트

> 이미 setup한 프로젝트는 `devoks-core:setup-preset-manage`의 diff에서 선택 반영한다 — 기존 코드베이스라면 Pitfalls의 기준선 방식으로 도입한다. Biome+Oxlint를 이미 쓰는 프로젝트는 Oxlint 제거 여부를 프로젝트 결정으로 판단한다(강제 아님).

## 2.4.0 — 2026-11-02

### 복사 산출물
- `conventions/react-web/project-convention.md` › Stack: 변경 — Language를 `JavaScript + JSDoc`에서 `TypeScript (strict: true)`로 전환. 신규 웹 프로젝트의 기본 선택이 TS이고, 에이전트 구현에서 타입체커가 계약 위반을 컴파일 타임에 잡아 주는 이득이 커서다(react-native preset은 이미 TS)
- `conventions/react-web/project-convention.md` › Coding Style › Naming: 변경 — 확장자 `.jsx/.js` → `.tsx/.ts`, 공유 타입 파일(`*.types.ts`)·타입/Props 네이밍 행 추가
- `conventions/react-web/project-convention.md` › Coding Style › Constants: 변경 — `Object.freeze({...} as const)` + 파생 유니온 타입, `enum` 금지와 사유
- `conventions/react-web/project-convention.md` › Coding Style › TypeScript: 추가 — strict·`any` 금지(`unknown`+좁히기)·`as`/`!` 제한·API 응답은 신뢰 경계(zod 파싱+`z.infer`)·`type` 우선·`import type`·공개 API 반환 타입 명시·타입체크는 빌드와 별개(Vite는 타입 검사 안 함)
- `conventions/react-web/project-convention.md` › Component Pattern·UI and Styling·Design Pattern·Data & Platform Integration: 변경 — 모든 코드 예시를 TS로 전환(Context `createContext<T | null>`, Zustand `create<T>()(...)` curried, Props 타입, Model class 타입, axios 응답 zod 파싱, `useForm` 제네릭 규칙), `ImportMetaEnv` 선언 안내
- `conventions/react-web/project-convention.md` › Testing: 변경 — `*.test.ts(x)`, `tsc --noEmit`을 테스트와 별도로 실행
- `conventions/react-web/project-convention.md` › Comment Rules: 변경 — TSDoc 기준, 주석에 타입 재기재 금지
- `conventions/react-web/project-convention.md` › Pitfalls: 추가 — Vite 빌드≠타입체크, 응답 제네릭 오해, `as`/`!` 침묵, `useForm` 단일 제네릭 충돌
- `conventions/react-web/project-convention.md` › Project Decisions: 추가 — API 응답 검증 수준, tsconfig 추가 엄격도. 경로 예시를 `.tsx/.ts`로 변경

> 이미 JS로 setup한 프로젝트는 `devoks-core:setup-preset-manage`의 diff에서 이 변경을 **선택적으로** 반영한다 — JS 코드베이스에 그대로 적용하면 규칙과 코드가 어긋난다.

---

## 2.3.0 — 2026-10-23

복사 산출물 변경 없음(`assets/chrome-debug.sh` 주석의 "번들" 표현은 의도적으로 두었다 — 주석만 고쳐도 `setup-preset-manage`가 갱신 대상으로 판정한다).

### 스킬·커맨드·훅
- `setup-mcp` › Step 6: 변경 — chrome-devtools-attach를 플러그인 번들 안내(`/plugin install devoks-browser`)에서 `claude mcp add --scope user` 등록으로 전환. `devoks-browser` 2.0.0이 번들을 제거한 것과 짝이다. 구버전 번들과의 이중 등록 점검, Node 22 이상 권장(`get_css_styles`가 Node 20에서 `Set.prototype.intersection` 부재로 실패 — 2026-10-23 실측)을 추가
- `setup-mcp` › Overview·Step 8 대조표: 변경 — chrome-devtools-attach 설치 방식을 `claude mcp add`로 정정(prefix `mcp__chrome-devtools-attach__*`는 불변)
- `check-setup-state.sh` › chrome-devtools 감지: 변경 — `have "devoks-browser"` 폴백 제거. 번들이 사라져 플러그인 활성화가 서버 존재를 보장하지 않는다. 경고 문구도 `setup-mcp` Step 6·`claude mcp add` 안내로 교체

---

## 2.2.0 — 2026-10-21

### 복사 산출물
- `refs/web-security.md`: 추가(스택 한정, `scope: react-web`) — React 웹 보안 심화 SSOT(규칙·근거·탐지 시그널, OWASP Top 10:2025 매핑). 2026-07-13 작성분(`a0c0e98`·`1f342ac`)이 브랜치에서 main에 머지되지 않아 누락돼 있던 것을 복원했다. 복원과 함께 §0.1 신뢰 경계 매핑, §7 개인정보 최소화(분석·리플레이·에러 트래킹 payload), §11 파일 업로드, §12 AI/LLM 기능(OWASP LLM Top 10 2025 매핑)을 추가했다. react-web preset이 아니면 복사되지 않는다
- `refs/engineering-principles.md` › [Security]: 추가 — 20. Never Trust the Client. 이후 [Operations & Improvement] 항목 번호가 20~23 → 21~24로 밀렸다(내용 불변)
- `refs/code-review.md` › §4 Level 3: 추가 — 위험 싱크·토큰 저장/로그 노출·LLM 출력 신뢰 금지 체크, 스택 한정 보안 ref 참조 포인터
- `refs/code-review.md` › §6 UI Component: 변경 — XSS 항목에 sanitize 명시, URL 스킴 검증·DOM 직접 조작 금지 2항목 추가
- `refs/code-review.md` › §9: 변경 — `**/*.tsx` 포함, 보안(XSS·URL 인젝션·위험 싱크) 초점 추가
- `conventions/react-web/project-convention.md` › Security: 추가 — 클라이언트 검증은 UX뿐·sanitize·URL 스킴·토큰 저장·공개 env·lockfile·postMessage·업로드/LLM 출력·PII 요약과 `web-security.md` 링크(전문은 ref가 소유)

### 스킬·커맨드·훅
- `setup-project-convention` › refs를 base(frontmatter `scope` 없음)와 스택 한정(`scope: <preset>`)으로 구분, 스택 한정 refs는 선택한 preset과 같을 때만 복사하고 스냅샷에도 기록
- `setup-preset-manage` › base 갱신 대상에 active preset의 스택 한정 refs 포함(목록은 새 원본 frontmatter에서 매번 구함 — 새로 생긴 스택 한정 ref는 `신규`), preset 전환 시 새 preset의 스택 한정 refs 복사·이전 preset 전용 ref는 삭제 여부 확인
- `check-setup-state.sh` › base stale 판정에 active preset의 스택 한정 refs 포함(2.2.0 이전에 setup한 react-web 프로젝트는 `web-security.md` 사본이 없어 base 갱신이 안내된다)

## 2.1.0 — 2026-10-19

### 스킬·커맨드·훅
- `setup-project-convention` › 적용 시 base 7종·preset 원본 스냅샷을 `.claude/.devoks-base/`에 기록 — 다음 갱신의 3-way merge base(구버전 플러그인 캐시는 업데이트 14일 후 삭제되므로 캐시에 의존하지 않는다)
- `setup-preset-manage` › base 갱신을 3-way(스냅샷·사본·새 원본)로 전환, 이 CHANGELOG의 사유를 함께 제시, 스냅샷 없는 프로젝트용 이전 절차 추가
- `check-setup-state.sh` › 스냅샷이 있으면 "스냅샷 ≠ 번들"일 때만 base 갱신을 안내(로컬 커스터마이징만으로는 경고하지 않음)
- 이 `CHANGELOG.md` 신설

## 2.0.0 — 2026-10-19

### 복사 산출물
- `assets/chrome-debug.sh`: 추가 — 기존 `setup-mcp` 본문 인라인 런처를 번들 파일로 분리. 기본 시작 URL은 본문이 아니라 `~/.devoks/chrome-debug.url`에서 읽는다(사본이 원본과 바이트 동일해야 갱신 판정 가능). 구버전 런처의 `START_URL="${1:-<URL>}"` 값은 갱신 시 url 파일로 이전한다

### 스킬·커맨드·훅
- **BREAKING** `project-convention-manage` → `setup-preset-manage` 개명. 관리 대상을 setup 산출물 4종(convention·base 7종·`chrome-debug.sh`·`metro-mcp.js`)으로 확장
- `check-setup-state.sh` › `~/.devoks` 스크립트 2종의 원본 대비 차이 감지

## 1.8.0 — 2026-10-19

### 스킬·커맨드·훅
- `project-convention-manage` › "base 갱신" 작업 유형 추가(이전에는 base 7종 갱신 경로가 `setup-project-convention` 재실행뿐이었다)

## 1.7.0 — 2026-10-19

### 복사 산출물
- `rules/agent-principles.md` › [Philosophy] YAGNI: 변경 — 미구현 대상 목록에서 "error handling" 제거, Safety Floor 참조 추가(맨 YAGNI 지시가 안전 가드를 빠뜨린다는 외부 벤치마크 근거)
- `rules/agent-principles.md` › [Philosophy] Safety Floor (Never Cut): 추가 — 신뢰 경계 검증·데이터 손실 방지 에러 처리·보안·접근성·명시 요청은 단순화 대상이 아님
- `rules/agent-principles.md` › [Philosophy] Reuse-First Ladder: 추가 — 필요성 → 코드베이스 재사용 → 표준 라이브러리 → 설치된 의존성 → 최소 코드, 버그 수정 시 호출부 전수 확인
- `rules/agent-principles.md` › [Done] 6 Tests Pass: 변경 — 테스트 필요 신호(분기·루프·파서·상태 전이·금액/보안·버그 수정·새 스크립트)와 "깨지면 실패하는 테스트 1개" 하한
- `rules/agent-principles.md` › [Done] 8: 변경 — "No Silent TODOs or Gaps"로 개명, 완료 보고에 미확인 범위·잔여 리스크 1~2줄

## 1.6.0 — 2026-09-18

### 복사 산출물
- `rules/memory-policy.md` › 3계층 표: 삭제 — context-mode 세션 메모리 행(context-mode 도입 기각). 규칙 2 "회상 ≠ 진실원천" → "기록 ≠ 현재 사실"로 도구 무관 일반화, 규칙 4 "승격 패턴" 삭제. **context-mode를 실제로 쓰는 환경이면 이 삭제는 거부해도 된다**
- `conventions/*/project-convention.md` (5종) › 구조 패턴 일괄 치환(ast-grep): 추가

## 1.5.0 — 2026-09-15

### 복사 산출물
- `conventions/python-fastapi/project-convention.md`: 추가 — Python FastAPI preset 신설

## 1.4.1 — 2026-08-26

### 복사 산출물
- `refs/code-review.md` › Level 5·Code Quality·§8 Low: 변경 — "주석" 일반 항목을 "자명한 코드에 붙은 불필요한 주석(JSDoc 포함)" 판정으로 구체화, 기준을 프로젝트 Comment Rules로 연결

## 1.4.0 — 2026-08-25

### 복사 산출물
- `refs/code-review.md` › Level 1: 추가 — 기존 호출자 계약(반환 의미·에러 계약·페이로드 스키마·옵셔널→필수) 위반 검증, 타입이 통과해도 깨지는 것에 집중

## 1.3.0 — 2026-08-19

### 복사 산출물
- `refs/interaction-integrity.md`: 추가 — 반복·동시 트리거 정합성(C1~C4) 심화 SSOT
- `refs/code-review.md` › Level 2(C1·C2)·Level 4(C3)·§5 Performance(C3·C4 멱등성·C1/C2)·§10 "개발 머신 기준 판정": 추가 — 위 SSOT를 참조하는 리뷰 체크
- `conventions/{react-web,react-native,android,ios}/project-convention.md` › 반복 입력 관련 스택별 구체 문법: 추가

## 1.2.2 — 2026-07-27

### 복사 산출물
- `conventions/react-web/project-convention.md` › 주석·에러 처리·Provider Header 가이드: 보강

## 1.2.1 — 2026-07-27

### 복사 산출물
- `refs/git-convention.md` › revert 예시: 변경 — 특정 도메인 예시를 범용 예시로 교체(내용 변화 없음)

## 1.2.0 — 2026-07-14

### 복사 산출물
- `conventions/{react-web,react-native,android,ios}/project-convention.md`, `conventions/README.md`: 추가 — preset 원본을 플러그인 내부로 이전(이전에는 플러그인 루트 밖에 있어 설치 프로젝트에서 접근 불가)

## 1.1.4 — 2026-07-13

### 복사 산출물
- `refs/code-review.md` › Pre-Review Gate·Performance·Best Practices·Build 검증: 변경 — eslint/prettier/vitest/React 등 스택 고유명을 "프로젝트의 lint/타입/테스트 도구"로 일반화
- `refs/git-convention.md` › 예시 전반: 변경 — 특정 도메인(brew·mqtt) 예시를 범용 예시로 교체, lefthook 미설정 안내 줄 삭제
- `refs/workflow.md` › SSOT 링크: 변경 — `.claude/code-review.md`·`.claude/git-convention.md` → `.claude/refs/...`(경로 버그 수정)
- `refs/workflow.md` › 배포: 삭제 — APK 빌드(`app.deploy.sh`·Gradle) 명령. 배포 파이프라인은 프로젝트별이라 `.claude/CLAUDE.md` 또는 `project-convention.md`에 두도록 안내로 교체. **로컬 사본에 APK 섹션이 남아 있다면 upstream 원본의 잔재이지 로컬 커스터마이징이 아니다**
- `rules/agent-principles.md` › Graceful Degradation: 변경 — core flows 예시 `(auth, brew, sensor-ingest)` → `(auth, checkout, payment)`(특정 도메인 하드코딩 제거). **로컬 사본에 `brew, sensor-ingest`가 남아 있다면 upstream 원본의 잔재다**
