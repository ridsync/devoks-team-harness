# Roadmap — 추후 개선 사항 (TODO)

DevOKs 하네스의 플러그인 구조·내용 개선 후보를 모아두는 단일 SSOT 문서.
양 언어 README는 이 문서를 링크만 한다(이중 관리 drift 방지). 완료 이력은 [`CHANGELOG.md`](CHANGELOG.md).

> 최종 갱신: 2026-12-02

---

## 우선순위 한눈에


| 우선순위   | 항목                                                                                                                                          |
| ------ | ------------------------------------------------------------------------------------------------------------------------------------------- |
| **높음** | UI 작업 분리 검토 · `devoks-sdlc-orchestration`(비-HITL SDLC — 단계 1·2 저작 완료, 단계 3 트리거·4 운영 남음) |
| **중**  | setup 커맨드·스킬 개명(병합 직후) · CLAUDE.md 유지 계기·기준 · 상시 로드 지침 크기(convention 분할 검토) · Android·iOS 네이티브 확장(`devoks-android`·`devoks-ios`) · 테스트 레벨 분리 후속 · 성능 지침 후속 · 제품 문서 체인 후속 · 코드 탐색 도구 효용 재점검 · `metro-devtools-attach` |
| **낮음** | 컨벤션 preset 확장(신규 stack) · `devoks-release` 신설 · Operate/Maintain 단계 · `code-security-review` 시크릿 패턴 카탈로그 |


---

## 마이그레이션 / 구조

- [ ] **setup 커맨드·스킬 이름 변경 — `setup-project-harness`·`maintain-project-harness`**
  - **배경(2026-12-02 점검)**: `setup-project-convention`은 이제 base rules/refs·preset·구조 슬롯·코드 탐색 도구·CLAUDE.md까지 다루는 "프로젝트 하네스 세팅"인데 이름은 convention만 가리키고, `setup-preset-manage`는 preset이 5개 산출물 중 1개인 "플러그인 업데이트 뒤 산출물 점검·갱신"인데 이름이 그 업무를 드러내지 못한다. 이름이 `setup-mcp`와 짝을 이루지 못하고, 세션 시작 안내("1. `setup-mcp` → 2. `setup-project-convention`")도 실제 범위와 어긋난다.
  - **확정 결정(2026-12-02, 사용자)**: 커맨드 `setup-project-convention` → **`setup-project-harness`**, 스킬 `setup-preset-manage` → **`maintain-project-harness`**. 검토 과정: `init-*`는 내장 `/init`과 혼동돼 배제, `setup-update`는 `/plugin update`와 혼동돼 배제, `sync`는 "자동 덮어쓰기"로 읽힐 수 있어 중립적인 `maintain`을 택했다(원칙은 diff → 확인 → 적용). 산출물 `project-convention.md`·`.claude/project-convention.json` 파일명은 그대로 둔다.
  - **영향 범위(실측)**: 두 이름이 박힌 곳이 약 19개 파일·74곳(CHANGELOG 71곳은 당시 이름의 이력이라 소급 수정하지 않고 새 항목에 개명 사실만 적는다) — 훅 메시지, README 양본, `docs/mcp-setup-guide.md`·`docs/ROADMAP.md`, `setup.sh`, `setup-mcp.md`, `conventions/README.md`, `devoks-sdlc` 스킬 7곳(`product-trd-author`·`workflow-map`·`new-smoke-test-draft`·`feature-plan-author`·`feature-workflow-runner` 등)과 `product-trd-author` evals, `/.claude/rules/project-convention.md`·`workflow-checklist.md`. 설치된 프로젝트의 provenance `managedBy` 값에 옛 이름이 남지만 소비하는 코드가 없는 정보성 값이라 기능 영향은 없다.
  - **호환·버전**: 호출 이름이 바뀌므로 devoks-core **major bump(3.0.0)** (`docs/plugin-management.md` 기준 호환성 깨짐). alias 스텁은 두지 않는 쪽이 단순하다고 보지만 착수 시 확정한다(스킬 스텁은 트리거 문구와 겹칠 위험).
  - **시기**: `feat/code-navigation-opt-in`·`feat/claude-md-setup-step` PR이 병합된 직후 **별도 PR**로 한다 — 같은 파일을 많이 건드려 지금 섞으면 rebase 충돌이 커진다.
  - 우선순위: 중 (두 PR 병합 직후).

- [ ] **CLAUDE.md 유지 계기·기준·drift 점검 (구성 단계 후속)**
  - **배경**: 생성 단계(`setup-project-convention` 9단계, 내장 `/init` 위임)는 2026-12-02 반영됐다. 남은 것은 **만든 뒤 유지**다. careerstack 보고(2.8.0~2.17.0 사용 관찰): CLAUDE.md가 셋업 때 에이전트가 직접 작성된 뒤 기능 커밋마다 덧붙이기만 했고(78커밋 중 23회, 정리만 한 커밋 0회), 300자 넘는 줄·convention과의 중복·지난 작업 순서가 남았으며, 팀이 알아야 할 함정이 개인 auto memory에만 있었다. 이 관찰은 1개 프로젝트 보고이므로 일반화하지 않는다.
  - **남은 일**:
    1. 담을/뺄 기준 — 공식 기준(보고 인용): "코드를 읽으면 알 수 있고 실제로 읽어 볼 것이면 뺀다", 아키텍처·구조는 제외, 두 번 지적받은 실수는 포함. 기준을 상단 HTML 주석으로 두면 토큰 비용이 0이라는 제안이 있다. `/init` 위임 구조에는 템플릿이 없으므로 기준을 어디에 둘지(9단계 계약 점검 안내 vs ref)를 먼저 정한다. 착수 시 공식 문서로 재확인한다.
    2. 유지 계기 — `feature-plan-executor` 마무리 단계에 CLAUDE.md 정리 단계 추가(`claude-md-management` 플러그인의 `/revise-claude-md` 또는 동등 단계 — 외부 플러그인이므로 외부 도구 채택 게이트 필요), 분기마다 `/doctor prompt-audit`. Stop hook으로 세션을 검토해 수정 제안하는 패턴은 careerstack이 잡음 때문에 채택하지 않았다.
    3. drift 점검 — CLAUDE.md에 적힌 스크립트·경로가 실제로 있는지 확인하는 스크립트를 preset 자산으로 제공할지. careerstack이 로컬 CI로 선행 중이므로 그 결과를 보고 판단한다. **careerstack 보고(2026-12-02, 하네스 미검증·브랜치 미병합)**: 코드 스팬 안의 `pnpm <script>`·`pnpm --filter <pkg> <script>`를 루트·`apps/*`·`packages/*`의 package.json scripts와 대조하고(pnpm 내장 명령은 제외), `apps/`·`packages/`·`docs/` 등으로 시작하는 경로가 실제로 있는지 본다(자리표시·HTML 주석은 건너뜀). 의존성 0개·약 130줄·테스트 6건이고 의미가 낡은 것은 못 잡고 존재 여부만 본다. CLAUDE.md 정리 결과는 300자 넘는 줄 9개 → 0개, Architecture 절은 convention·ARCHITECTURE.md를 가리키게 줄였고, 담을/뺄 기준은 맨 위 HTML 주석(토큰 비용 0)에 뒀다. 이 스크립트는 pnpm·monorepo 전제라 스택 중립 preset 자산으로 일반화할 수 있는지가 쟁점이다.
    4. 템플릿(`shared/templates/CLAUDE.md.project.template`) 존폐 — `/init` 위임으로 어떤 하네스도 참조하지 않는다(폴백 `setup.sh`는 setup 커맨드 안내로 교체함). 지울지, 계약 섹션 스니펫으로 줄일지 정한다.
    5. 탐색 가이드를 CLAUDE.md로 옮길지 재검토(지금은 preset 슬롯 — CHANGELOG 2026-12-02 ⑥).
  - 우선순위: 중.

- [ ] **상시 로드 지침 크기 — `project-convention.md`를 paths 한정 rule로 분할할지 검토**
  - **배경(careerstack 보고, 하네스 미검증)**: 매 세션 자동 로드되는 지침이 약 97KB — `.claude/rules/project-convention.md` 647줄·72KB, `agent-principles.md` 12KB, CLAUDE.md 10KB, `memory-policy.md` 2.5KB. 보고가 인용한 공식 가이드(code.claude.com/docs/en/memory): CLAUDE.md는 파일당 200줄 이하 목표, 일부 영역에만 쓰는 규칙은 `.claude/rules/*.md`의 `paths` frontmatter로 옮기면 매칭 파일을 읽거나 편집할 때만 로드, `@import`로 나눠도 컨텍스트 비용은 줄지 않는다. **착수 시 공식 문서로 재확인한다**(보고 내용을 그대로 근거로 쓰지 않는다).
  - **후보**: Testing(`**/*.test.*`·`e2e/**`), Payload, UI/Animation, AI 호출, ast-grep 같은 절. 이번 Code Navigation 슬롯 가이드 줄처럼 항상 로드분은 계속 늘 압력이 있다.
  - **충돌 지점**: `setup-preset-manage`가 단일 `project-convention.md`를 기준으로 diff·selective apply·3-way 스냅샷을 하고, `project-convention.json`의 `presetHash`도 단일 파일 해시다. 분할하면 이 흐름과 훅의 provenance 점검을 다시 설계해야 한다. 구조 슬롯(S1~S8)·Project Decisions처럼 항상 읽혀야 하는 절은 분할 대상이 아니다. paths 한정 rule은 **매칭 파일을 읽은 뒤에야** 로드되므로 첫 탐색·계획 단계에는 닿지 않는 점도 같이 본다.
  - **판정 기준(착수 전에 고정)**: 분할 이득은 "로드 바이트 감소"가 아니라 "지시 준수가 나빠지지 않으면서 상시 로드가 줄어드는가"다. 바이트 수는 대리지표이므로 careerstack 같은 실프로젝트에서 분할 전후 같은 작업의 준수 여부를 본다.
  - 우선순위: 중.

- [ ] **컨벤션 preset 확장 (신규 stack)**
  - management 고도화(provenance hash 기반 stale 감지, 플러그인 번들링 버그 수정)는 2026-07-14 완료 — 완료 섹션 참고.
  - `python-fastapi` preset 추가는 2026-09-15 완료 — 완료 섹션 참고.
  - `nextjs` preset 추가는 2026-11-17 완료 — CHANGELOG 참고.
  - 남은 범위: `react-web`·`nextjs`·`react-native`·`android`·`ios`·`python-fastapi` 6개 외 `node-backend`, `spring`, `swiftui-only`, `compose-only` 등 세분 preset 추가.
  - 우선순위: 낮음(management 인프라는 갖춰졌으니 실제 수요가 생길 때 진행 — blocking 이슈 없음).

- [ ] **Android·iOS 네이티브 확장 — `devoks-android`·`devoks-ios` 신설 + 스택 중립 계층 보강**
  - 배경(2026-10-23 검토): preset(`conventions/android|ios`)과 감지 규칙은 이미 있으나, 실행·검증 계층이 웹(Chrome 9269)·RN(Metro)·`package.json`에 결합돼 있다. 방향은 **sdlc/git/core는 스택 중립 유지 + 네이티브 도구는 별도 플러그인**(`devoks-rn`·`devoks-browser`와 같은 모델) — sdlc 스킬을 네이티브용으로 fork하지 않는다.
  - **확정 결정**: ① 플러그인은 `devoks-android`/`devoks-ios` **분리**(툴체인·MCP가 서로 겹치지 않고 iOS는 macOS 전제) ② 모바일 acceptance runner는 **`devoks-sdlc`에 위치**(스킬 계약 SSOT가 sdlc) ③ 기기 UI 구동 드라이버는 **mobile-mcp(`@mobilenext/mobile-mcp`)를 우선 후보로 선정**하되 외부 도구 채택 게이트(실측 효용성)를 통과한 뒤 최종 결정 — XcodeBuildMCP·Xcode 내장 MCP(`xcrun mcpbridge`, 26.3+)·Maestro(`maestro mcp`)는 재검토 대상으로 보류. MCP는 번들하지 않고 `setup-mcp`에서 user scope 등록(`devoks-browser` 2.0.0과 동일 원칙).
  - **P0 — 스택 중립 보강(저비용)**:
    - `setup-project-convention` 감지: RN 프로젝트에도 `android/`·`ios/`가 있어 네이티브로 오추천될 수 있음 → `package.json`에 `react-native`가 있으면 RN 우선 규칙 추가.
    - refs `scope` 다중값 지원은 2026-11-17 완료(쉼표 구분 목록 — `web-security.md`를 `react-web`·`nextjs`가 공유). 남은 일: `refs/mobile-security.md`(OWASP MASVS/MASTG 기반)를 `scope: android, ios, react-native`로 추가.
    - `refs/code-review.md` 파일 패턴 표(`*.jsx`/`*.tsx`만 존재)에 `*.kt`·`*.swift`·`AndroidManifest.xml`·`Info.plist`/`*.entitlements` 행 추가. lint/type 선행검증에 Android Lint·detekt·ktlint·SwiftLint·컴파일 검사.
    - `test-author`/`test-run-triage`: Gradle(JUnit4·JUnit5, `test/` vs `androidTest/`)·`xcodebuild test`/`swift test` 감지, JUnit XML·`.xcresult` 파싱, 플래키 "기기·에뮬레이터" 범주.
    - `code-security-review`: Gradle·SwiftPM 의존성 audit(도구 실측 후 선정).
    - `new-smoke-test-draft` 휴리스틱: Compose Navigation(`NavHost`·`composable(`)·iOS `NavigationStack`/`navigationDestination` 누락분 추가. `verify-data-flow` 계측 예시에 `Log.d`/Timber·`os.Logger` + `adb logcat`/`simctl … log stream` 수집.
    - `new-ui-draft`: iOS는 Figma 플러그인의 `figma:figma-swiftui` 라우팅, `DESIGN.md` 토큰 → Material3 Theme/Asset Catalog 매핑.
    - `devoks-git`: 민감파일 점검에 `local.properties`·`*.keystore`/`*.jks`·`GoogleService-Info.plist`·`xcuserdata/`.
  - **P1 — 플러그인 신설**: `devoks-android`(`android-device-debug`·`android-build-triage`), `devoks-ios`(`ios-simulator-debug`·`ios-build-triage`). build-triage는 대용량 빌드 로그 격리를 위해 skill→agent 승격 구조. `setup-mcp`에 mobile-mcp 선택 단계, 공식 `kotlin-lsp`/`swift-lsp` 플러그인 안내.
  - **P2 — 실동작 검증**: `verify-acceptance-test` Phase 0에 **검증 드라이버 슬롯**(browser | mobile) 추가 + 모바일 runner agent 신설(agent `tools` frontmatter가 정적이라 `acceptance-test-runner`와 분리, `model: sonnet`). 영속 상태 대조는 `adb shell run-as … sqlite3`·`simctl get_app_container`. 현재 description의 `"실기기/에뮬레이터 확인"` 트리거는 Chrome 전용 동작과 어긋나는 오트리거였다 — 2026-10-23 `devoks-sdlc` 3.9.0에서 트리거를 제거하고 "웹앱 전용"을 명시해 정리함(아래 완료 항목 참고). `devoks-sdlc-orchestration` 실동작 allowlist(`localhost`+`9269`)에 기기 감지 프로브 추가.
  - **P3 — 출시·운영**: `android-release-check`(서명·R8·`exported`·target API), `ios-release-check`(Info.plist 사용 목적 문구·`PrivacyInfo.xcprivacy`·entitlements·ATS), Crashlytics MCP 연동(선택), Maestro 기반 스모크(재검토 결과에 따름).
  - 관련 항목: `metro-devtools-attach` iOS 시뮬레이터 검증(품질/유지보수) — adb/simctl 캡처 로직이 네이티브 플러그인과 중복되므로 P1 착수 시 경계 정리.
  - 우선순위: 중(P0는 스택 중립 개선이라 선행 가능, P1~ 는 mobile-mcp 실측 후).

---

## SDLC 커버리지 확장

- [ ] **UI 작업 분리 검토 (기능 구현 전/후 집중 처리)**
  - 현재 기능 구현 흐름 안에서 UI까지 함께 처리하면 화면 충실도가 낮아지는 경향이 있음.
  - 검토 방향: 기능 구현 전 UI 요구사항/상태/빈 화면을 별도 정리하고, 기능 구현 후 시각 품질·반응형·접근성·visual diff를 별도 패스로 검증.
    - 피그마 리소스의 체계화 사전 작업이 필수, 태스크 요청시 피그마 UI시안의 링크정보의 정확도,구조등 UI작업시 필요한 리소스 정련 중요
  - 결정 필요: UI컴포넌트, 구조설계 및 기능구현작업 이후 UI CSS스타일링과 다듬기(polish)를 별도 단계로 추가할지, 아니면 기능구현시 병행 구현이 가능하도록 스킬을 고도화 할지. / 이외 추가적으로 `new-ui-draft`를 선행/후행 UI 패스로 분리할지, `feature-workflow-runner` Phase 안에 UI 다듬기(polish)를 명시할지.
  - 근거 보강(2026-07-22): `FRD.template.md` §4 Design Spec은 컴포넌트/아키텍처 구조 중심이라 i18n 키·색상 인디케이터·버튼 활성 조건 같은 UI 세부 사양을 ID로 강제 추적하지 않음(`verify-requirements`의 F/B/E/D 카테고리는 FRD §3/§5/§8에 대응되지만 U는 대응 섹션이 약함) — `post-implementation-checklist.md` 항목 1이 U를 범위 밖으로 명시하며 이 항목을 참조.
  - 부분 반영(2026-11-20, careerstack F-4 회고): `code-implementer`가 Pencil `.pen`을 읽고(위임 입력 `design`), 구현 후 체크리스트 4번이 W-n 화면 기능에 디자인 대조를 권장 기본값으로 제시하며, 미루면 PLAN §1에 사유·담당 Task를 남긴다. Polish 단계 분리 결정 자체는 미결.
  - 남은 하위 작업: `devoks-browser:browser-visual-diff`의 Pencil(`.pen`) 소스 지원 — 지금은 Figma 전용이라 Pencil 소스는 스크린샷을 나란히 놓고 육안으로 대조한다. Pencil MCP `execute`의 스크린샷·내보내기로 캡처하고, Pencil이 에디터에 파일이 열려 있어야 동작하는 제약(HITL 한정)을 Phase 0 사전 조건에 반영해야 한다.
  - 우선순위: 높음(UI 품질 안정화).

- [ ] `**devoks-sdlc-orchestration` 신설 — 비-HITL(전체 위임) SDLC 오케스트레이션 플러그인**
  - **배경**: 현재 `devoks-sdlc`(`feature-workflow-runner` 중심)는 HITL(Human-in-the-Loop) 전제다. FRD 누락 슬롯·설계 스펙·브랜치/이슈 사전체크마다 사용자 확인이 필요하고, Phase 경계 중간 리포트·단계적 구현/리팩토링을 사람이 리뷰하며 진행한다. 커밋/PR도 사용자 명시 요청 시에만(`feature-workflow-runner` 범위 밖).
  - **목표**: 이슈 수신 → 작업 분해·실행 → 리뷰/평가/테스트 → PR·최종 리포트까지 **중간 승인 없이** 오케스트레이션하는 대규모 자동화 프레임워크. `devoks-sdlc`와 **공존**하되, 진입 조건·권한·에스컬레이션 정책을 분리한다.
  - **우선순위**: 높음(아키텍처·외부 연동 범위가 커서 **단계적 도입** — MVP부터 착수).
  - **확정 설계 결정(SSOT)**: 자율성 다이얼·대체 게이트·실행 모델·트리거·에스컬레이션·조건부 실동작 게이트(D1~D6)는 `docs/orchestration-design.md`가 SSOT. 아래 대비표·파이프라인·오픈 결정은 그 문서의 확정 내용으로 갱신됨(2026-07-23).
  #### 현재(HITL) vs 목표(비-HITL) 대비
  
  | 축         | `devoks-sdlc` (HITL)     | `devoks-sdlc-orchestration` (목표)      |
  | --------- | ------------------------ | ------------------------------------- |
  | **진입**    | FRD 초안·대화                | 이슈/티켓/웹훅/스케줄 트리거                      |
  | **스펙 확정** | 누락·설계 매 단계 사용자 확인        | 합리적 기본값·정책 SSOT로 자동 확정(불확실 시 에스컬레이션만) |
  | **실행**    | 태스크 단위 위임 + 메인 루프 판정     | 파이프라인 전 구간 에이전트 체인·병렬 실행              |
  | **중간 산출** | FRD/PLAN/태스크 리포트(사람 검토용) | 머신 가독 상태 파일 + 이벤트 로그(사람은 예외 시만)       |
  | **검증**    | DoD 수동 점검·사용자 재개         | 테스트·리뷰·보안·요구사항 검증 자동 게이트              |
  | **딜리버리**  | 커밋/PR 사용자 요청 시           | 브랜치·커밋·PR·CI 트리거까지 파이프라인 포함           |
  | **실패 처리** | `blocked` → 사용자 확인       | 재시도·롤백·이슈 코멘트·담당자 알림                  |
  
  #### 파이프라인 개요 (목표 아키텍처)
  ```
  [트리거] → [Intake/정규화] → [Plan/분해] → [Implement] → [Verify] → [Review] → [Deliver] → [Report]
       ↑            │                │              │            │           │            │
   Linear/GitHub   이슈→RUN         PLAN SSOT    code-implementer  test/req/   code-review/  PR+CI    Slack/이슈
   Slack/webhook   스펙 자동보완    병렬 라우팅   size 라우팅       data-flow   security      merge?   최종 요약
  ```
  - **트리거(Intake)**: 외부 이슈·라벨·assignee·우선순위를 RUN(실행 단위)으로 매핑. 입력이 빈약하면 템플릿·과거 유사 이슈·코드베이스 스캔으로 스펙 보완(추측 상한·에스컬레이션 규칙 필수).
  - **Plan**: `devoks-sdlc`의 FRD/PLAN·`traces`·PR 분리 규칙을 **재사용**하되, 승인 게이트 제거·`status` 전환 자동화. RUN 메타(`run-id`, `issue-ref`, `policy-version`)를 frontmatter에 고정.
  - **Implement**: `code-implementer` + `size` 라우팅. 브랜치 생성·이슈 링크는 사전체크 확인 없이 **정책 기본값** 적용(`devoks-git` 연동).
  - **Verify**: 검증 체인 순서는 `post-implementation-checklist.md`가 SSOT(요구사항→코드리뷰→데이터흐름→UI 시각품질→브라우저 실동작 검증→테스트 회귀). `verify-acceptance-test`(실동작)는 dev server+Chrome(9269) 감지 시 커밋 직전 직렬 게이트, 미감지 시 draft PR 플래그로 위임(D6). 실패 시 자동 수정 루프 상한 N회 후 에스컬레이션.
  - **Review**: `code-review`, `code-security-review` — 심각도 임계 초과 시 PR draft 유지·머지 차단.
  - **Deliver**: Conventional Commits 커밋, PR 본문(추적성·테스트·리스크), CI 워크플로 트리거. `devoks-release`와 경계 협의(릴리스 vs 기능 PR).
  - **Report**: RUN 종료 리포트(성공/부분/실패), 이슈·Slack에 요약·아티팩트 링크. 중간 Phase 리포트는 생략·이벤트 스트림으로 대체.
  #### `devoks-sdlc`와의 관계
  - **공유**: 에이전트(`code-implementer`, `code-reviewer`, `code-security-reviewer`), 스킬 자산(PLAN/FRD 템플릿, `task-delegation`, `traceability`, 검증·리뷰 스킬), 심각도 SSOT.
  - **분리**: 오케스트레이터 스킬/커맨드(`orchestration-workflow-runner` 등), RUN 상태 스키마, 트리거·웹훅·권한(쓰기·PR·머지), 에스컬레이션·재시도 정책, 외부 MCP/CLI 어댑터.
  - **의존성 후보**: `devoks-core`, `devoks-git`, `devoks-sdlc`(스킬 참조 또는 soft dependency). `devoks-browser`는 더 이상 transitive 의존이 아니다(devoks-sdlc 3.8.0에서 `dependencies` 제거 — `verify-acceptance-test`가 필요한 것은 플러그인이 아니라 `chrome-devtools-attach` MCP이고 visual diff 호출은 조건부이기 때문). 필요한 MCP는 `/devoks-core:setup-mcp`가 설치한다.
  #### 단계적 도입 (제안)
  
  | 단계            | 범위                                                                    | 산출                                                                                                                                                                     |
  | ------------- | --------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
  | **0 — 정책**    | 자동화 허용 범위·금지 경로(시크릿·인프라·DB 마이그레이션)·에스컬레이션 연락처                         | 정책 SSOT `plugins/devoks-sdlc-orchestration/references/orchestration-policy.md` (`policy-version 0.3.0`, 번들 단일본)                                                        |
  | **1 — MVP**   | 수동 트리거 1건: 이슈 URL → 브랜치·구현·테스트·draft PR·요약 리포트                        | `devoks-sdlc-orchestration` 저작 완료(2026-07-23 `0.2.0`, 현재 번들 `**0.3.0**`): `orchestration-run` 스킬 + `pipeline.md` + 정책 번들. validate ✔. 크로스-플러그인 호출은 post-publish 스모크 대기 |
  | **2 — 검증 강화** | 리뷰/보안/요구사항 게이트·재시도(2회)·`blocked` 자동 분류 **저작 완료**(pipeline.md Stage 4) | 이슈 코멘트/Slack 어댑터 배선은 단계 3(MVP 콘솔 fallback)                                                                                                                             |
  | **3 — 트리거**   | Linear/GitHub 이슈 라벨·웹훅·(선택) Slack 명령                                  | 이벤트 기반 RUN 큐                                                                                                                                                           |
  | **4 — 운영**    | RUN 큐·동시성·비용 상한·감사 로그·evals                                           | 팀 운영 가이드                                                                                                                                                               |
  
  #### 외부 솔루션 연동 키워드 (조사·선정 TODO)

  플러그인 **밖**에서 제공될 수 있는 영역 — 구현 시 어댑터(thin-wrapper 스킬/MCP/CLI)로 연결.
  
  | 영역                 | 키워드 / 후보                                                          |
  | ------------------ | ----------------------------------------------------------------- |
  | **이슈·프로젝트 관리**     | Linear, GitHub Issues, Jira, Asana, Shortcut                      |
  | **알림·HITL 에스컬레이션** | Slack, Microsoft Teams, Discord, PagerDuty                        |
  | **코드·PR**          | GitHub Actions, GitLab CI, CircleCI, `gh` CLI, Graphite, Mergify  |
  | **리뷰 에이전트**        | Cursor Bugbot, CodeRabbit, Greptile, SonarQube, Semgrep           |
  | **테스트**            | Jest, Vitest, Playwright, Cypress, pytest, `test-run-triage` 연동   |
  | **스펙·문서**          | Notion, Confluence, Figma(시안 링크), OpenAPI/Swagger                 |
  | **관측·품질**          | Datadog, Sentry, codecov, bundle-size CI                          |
  | **오케스트레이션**        | Temporal, Inngest, GitHub Actions workflow_dispatch, queue worker |
  | **정책·시크릿**         | OPA, vault, repository rulesets, branch protection                |
  
  #### 리스크·전제
  - **권한**: 자동 커밋/PR은 repo write·토큰 범위 최소화, draft PR 기본, main 직접 푸시 금지.
  - **품질**: HITL 제거만큼 게이트·샌드박스 실행이 필수 — 스킬 품질 검증은 `.claude/skills/devoks-plugin-maintenance/references/workflow-checklist.md` §7(8축)을 그대로 쓴다. 공용 evals 러너는 없다(구 "evals 하니스 확대" 항목은 2026-08-21 폐기 — 아래 폐기 ② 참고: `claude plugin eval`이 early-access 게이트로 실행 불가, `evals.json`과 포맷 비호환). 게이트가 열리면 이 항목의 전제도 함께 재검토할 것.
  - **비용·동시성**: RUN당 토큰·서브에이전트 상한, 큐 백프레셔 정책.
  - **법·컴플라이언스**: 고객 데이터·라이선스가 걸린 변경은 자동화 제외 목록에 명시.
  #### 네이밍 결정
  - **채택**: `devoks-sdlc-orchestration` — `devoks-agentic-sdlc` 대비 **역할(파이프라인 오케스트레이션)** 이 명확하고, `devoks-sdlc`와 형제 네이밍·prefix(`devoks-sdlc-orchestration:`)가 자연스럽다. `agentic`은 하네스 전반이 에이전트 기반이라 구분력이 약함.
  - **별도 플러그인** 유지(격리·권한 분리 유리) — `devoks-sdlc`에 모드 플래그로 합치지 않음.
  #### 확정된 결정 (구 오픈 결정, 2026-07-23 종결 — 상세 `docs/orchestration-design.md`)
  - 머지 자동화: **draft PR only**(auto-merge 제외, main 직접 푸시 금지) — D1.
  - 1차 트리거 SSOT: **Linear**. 단 MVP는 수동 트리거(이슈 URL/식별자 입력), 웹훅·스케줄은 단계 3 — D4.
  - 자율성 수준: **human-on-the-loop**(예외 시만 개입, draft PR 아티팩트 리뷰) — D1.
  - HITL 대체 게이트: EARS 실행가능 스펙 게이트 + 격리·복구(네트워크 차단 샌드박스+worktree+롤백) + 한도·안전(재시도상한·deny-list·에스컬레이션). LLM-judge 리뷰어는 MVP 제외 — D2.
  - 실행 모델: Workflow 툴 + worktree 병렬, 단 브라우저 실동작 검증은 Chrome 9269 싱글턴이라 병합 후 직렬 barrier — D3·D6.
  #### 남은 오픈 결정
  - dial 상향(out-of-the-loop/auto-merge) 시점·LLM-judge 도입, Linear↔RUN 메타 매핑·웹훅 설계, Slack/Linear 어댑터 형태, D6 환경 감지·Chrome 싱글턴 큐잉 정책.

- [ ] `**devoks-release` 신설 (Deploy/Release 단계 — 현재 0% 커버)**
  - Conventional Commits → CHANGELOG 생성 + semver bump + tag (devoks-git의 자연스러운 확장).
  - 릴리스 준비도 게이트: lint + type + test + review + verify 결과를 집계해 머지/릴리스 가능 여부 리포트.
  - CI 워크플로(예: GitHub Actions) 작성·유지 스킬.
  - 우선순위: 낮음(딜리버리 빈칸 — `devoks-sdlc-orchestration` Deliver 단계와 경계 협의 후 순서 조정 가능).

- [ ] **Operate/Monitor · Maintain 단계 (장기)**
  - 의존성 업그레이드 제안, 보안 패치/CVE 추적, 회귀 감지 등.
  - 환경 종속이 커서 대부분 thin-wrapper 또는 외부 도구 연동으로 설계 필요.
  - 우선순위: 낮음(장기).

---

## 품질 / 유지보수

- [ ] **테스트 레벨 분리 후속 (2026-11-27 `devoks-sdlc` 3.31.0에서 발견)**
  - `devoks-sdlc-orchestration` pipeline에 `test: e2e` 라우팅이 없음 — 지금은 모든 Task를 `code-implementer`에 위임하므로, E2E Task가 들어오면 `test-writer` 위임과 E2E 실행 환경(allowlist·서버 기동)을 정책에 추가해야 한다. 기준은 `task-delegation.md` 「E2E Task 위임」.
  - `feature-plan-author`의 E2E Task 생성(조건·위치·자기점검)을 실제 FRD·convention 입력으로 라이브 검증(동적 eval 미실행).
  - 우선순위: 중(orchestration 실사용 시 높음).

- [ ] **성능 지침 후속 (2026-12-01 웹 Web Vitals 지침 도입 시 보류)**
  - 네이티브 플랫폼 별도 검토 — Web Vitals는 브라우저 전용이라 그대로 옮기지 않는다. RN·Android·iOS는 웹과 같은 골격(preset 원인 규칙 + Performance 슬롯 + TRD §6 field/lab 매핑)에 플랫폼 지표(앱 시작 시간·프레임 드롭·응답 없음 등)와 측정 도구를 공식 문서로 확인해 끼운다.
  - 웹 지침 라이브 검증 — 대상 프로젝트에서 TRD §6 매핑 → FRD AC → PLAN `test: e2e`·`출시 후 계측` 흐름과 `browser-devtools` `references/web-vitals.md` 진단 절차(특히 INP 상호작용 trace에 INP가 나오는지)를 실제로 확인. 이 저장소에는 대상 앱이 없어 미실행.
  - `setup-mcp` Step 6의 `chrome-devtools-attach` 등록 명령에 `--no-performance-crux`를 기본으로 둘지 결정 — trace URL이 CrUX API로 나갈 수 있다. 지금은 진단 절차에서 사용자 확인으로만 다룬다.
  - 우선순위: 중(네이티브) · 중(라이브 검증) · 낮음(CrUX 플래그).

- [ ] **제품 문서 체인 후속 (2026-11-02 화면 설계 단계 검증에서 발견)**
  - `product-design-author` Pencil 실작도 라이브 검증 — 에디터에 `.pen`을 연 HITL 세션에서 `read_skill` → 프레임 작성 → §2 대조까지. `execute`의 `filePath`로 열린 파일 없이 작성 가능한지도 확인(가능하면 비-HITL 작도 경로가 생긴다).
  - Figma 어댑터 `references/tool-figma.md` — 사용자 결정으로 보류(Pencil 우선). 추가 시 `tool` 슬롯 값만 늘리고 SSOT 형식은 유지.
  - TRD 오픈 이슈 ID가 PRD `Q-n`과 겹침(실행마다 `Q-T`n 등 임의 접두어) — TRD·WIREFRAMES ID 접두어 규칙 통일.
  - `react-native` preset: Zustand 예시가 TS curried 형태(`create<T>()(...)`)가 아님, Expo SDK 표기(55)가 공식 최신과 어긋날 수 있음(2026-11-02 Context7 기준 58) — 재확인 후 갱신.
  - 우선순위: 중(라이브 검증) · 낮음(나머지).

- [ ] **코드 탐색 도구 효용 재점검 (rg · ast-grep · LSP · CodeGraph · Serena) — 계측 선행 + 월간 점검**
  - **정책 (2026-09-18 확정)**: 하네스가 권하는 외부 도구는 **실측된 효용성**이 있을 때만 유지한다. 유명하거나
    기능이 그럴듯한 것은 근거가 아니다. 주기적으로 실제 프로젝트에서 재점검해 **유지/제거를 명시적으로 결정**하고,
    제거로 결정되면 설치 안내뿐 아니라 **그 도구를 전제하는 스킬·규칙·템플릿까지 함께** 걷어낸다.
  - **반영 완료(2026-12-02, CHANGELOG 참고)**: 탐색 도구를 opt-in으로 전환했다 — `devoks-core/refs/code-navigation.md`(기준·실측 절차),
    Project Decisions **Code Navigation** 슬롯, SessionStart 훅의 채택 도구 한정 점검·헬스 체크, setup 8단계. 남은 일은 아래 둘이다.
  - **남은 일 1 — 계측 선행(고도화)**: 채택 도구별 사용 빈도·결과 바이트·고정비(훅·MCP 스키마 주입)를 계측하는 수단이 없으면
    점검은 의견 수준에 그친다. 하네스로 흡수할지, 어디에 둘지 먼저 결정한다.
  - **남은 일 2 — 월간 점검 트리거(계측 뒤)**: SessionStart 훅이 마지막 점검일을 보고 30일이 지나면 1줄 안내하는 안. 점검일 저장 위치는
    슬롯의 `measured:`를 재사용할 수 있는지 먼저 본다(상태 파일 신설 지양). 계측 데이터가 없으면 안내하지 않는다 — 근거 없는 알림은 잔소리가 된다.
    CodeGraph·Serena는 아직 실측 전이므로(2026-12-02 careerstack 실측은 LSP·ast-grep 한정) 채택한 프로젝트가 생기면 이 항목으로 판정한다.
  - **왜 전제까지 걷어내야 하나**: 안내만 지우면 "스킬이 전제하는데 하네스는 설치를 권하지 않는다"는 역방향
    불일치가 남는다. 2026-09-18 기각 결정에서 실제로 `test-run-triage` 실행 전략과 `memory-policy.md`
    계층 표가 여기에 걸렸다(CHANGELOG 참고).
  - **제거 시 체크 지점**: `setup-mcp.md` · `check-setup-state.sh` · 스택 preset · `refs/code-navigation.md`·Code Navigation 슬롯 ·
    `shared/templates` · `rules/*` · 해당 스킬 `description`과 절차 · `docs/mcp-setup-guide.md`(절 번호 재정렬 포함) · README 양본
    카탈로그·의존성 표 · `docs/plugin-management.md`.
  - **판정은 원빈님이 직접 수행** — 하네스는 결정을 반영하는 쪽만 담당한다.
  - **측정 수단**: 트랜스크립트에서 도구별 tool_use/tool_result 바이트를 귀속시키고(Bash 명령 본문으로 CLI
    사용도 포함), 훅 주입 구간을 따로 집계하는 스크립트가 `aware-react-app`의
    `.claude/workspace/tool-usage-audit-20260918/`(`measure.py` + `baseline-20260918.md`)에 있다.
    **하네스 저장소 밖 + 그 프로젝트 `.claude/`가 gitignore**이므로 런타임 의존으로 삼지 않는다 —
    유지보수자용 재현 자산 포인터일 뿐이다. 하네스로 흡수할지는 별건(남은 일 1과 같은 결정).
  - **판정 시 볼 것**: 도구 출력 바이트만 보지 말고 **훅·지침 주입 고정비**를 함께 센다 — 과거 기각의 결정적 근거가
    "도구를 거의 안 쓰는데 훅 오버헤드는 매 세션 나갔다"였다.
  - 우선순위: 중 (계측 수단 결정이 선행).

- [ ] `**metro-devtools-attach` — iOS 시뮬레이터 디버깅 환경 검증 및 테스트**
  - 대상: `plugins/devoks-rn/skills/metro-devtools-attach/SKILL.md`
  - 현재 `metro-devtools` MCP 검증 완료 기록은 Metro CDP 연결(`get_metro_status`·`evaluate_script`·`list_console_messages`) 동작 확인 위주이며, iOS 시뮬레이터(`xcrun simctl`) 경로는 스크린샷 캡처 외 실기 검증 근거가 명확하지 않음.
  - 검증 범위: iOS 시뮬레이터 부팅 상태에서 `xcrun simctl io booted screenshot` 스크린샷 캡처 + Metro CDP(`evaluate_script`, `list_console_messages`, `list_network_requests`) 정상 동작 확인, SKILL.md 트러블슈팅 표·전제 조건에 iOS 특이사항 반영.
  - 우선순위: 중.

- [ ] `**code-security-review` 시크릿 패턴 카탈로그 (선택)**
  - `**references/` 분리 자체는 2026-08-24 완료** — 스킬 진입 이전 과정에서 `references/security-scan-execution.md`(절차)·`references/report-template.md`(출력)로 분리됐다.
  - **남은 범위**: 시크릿 탐지 **패턴 카탈로그**(정규식·파일 확장자·엔트로피 기준 등)를 별도 `references/`로 추가. 현재는 "범용 패턴 전수 스캔"이라고만 서술돼 실제 패턴이 에이전트 판단에 맡겨져 있다.
  - 우선순위: 낮음.

---

## 완료 이력 · 결정 기록

완료된 항목과 폐기·기각 결정은 [`CHANGELOG.md`](CHANGELOG.md)로 옮겼다(2026-10-29). 이 문서에는 **열린 항목만** 둔다 — 항목을 끝내면 여기서 지우고 CHANGELOG에 배경·반영·검증·의도적 미반영과 함께 기록한다.

**재제안 전 확인할 결정** (상세는 CHANGELOG의 해당 날짜 항목):
- 2026-12-01 · 성능 측정을 구현 후 메뉴 항목·orchestration 게이트로 넣는 안 철회 — 성능 AC가 생기면 기존 체인(`테스트 코드`→회귀 확인, `출시 후 계측`→요구 재확인)이 이미 처리하고, 1회성 trace는 회귀를 지키지 못하며 lab 단일 측정은 flaky 게이트가 된다. 입구는 TRD §6 매핑
- 2026-10-23 · `verify-visual-diff` 이전 폐기 — 시각 diff는 브라우저 관심사라 `devoks-browser`에 둔다
- 2026-08-21 · 4개 항목 폐기 — 카탈로그 자동 생성 · evals 하니스 확대 · `git-commit-msg` 스킬+haiku 위임 전환 · `git-create-issue`/`git-pull-request` 스킬 전환
- 2026-08-19 · `engineering-principles.md`에 Coalesced Effects 원칙 추가 기각 — 「반복·동시 트리거 정합성 커버리지 신설」 항목
