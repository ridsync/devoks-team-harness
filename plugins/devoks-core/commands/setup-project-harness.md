---
description: 프로젝트 하네스(base rules/refs, 스택 preset 기반 project convention, 코드 탐색 도구, CLAUDE.md)를 명시적으로 구성한다.
---

# Project Harness Setup

## Overview

이 커맨드는 **최초 설치/구성 시점** 또는 사용자가 명시적으로 재구성하고 싶을 때,
base rules/refs 와 선택한 stack preset을 프로젝트에 적용한다.

---

## SSOT

- base rules: `${CLAUDE_PLUGIN_ROOT}/rules/agent-principles.md`, `${CLAUDE_PLUGIN_ROOT}/rules/memory-policy.md`
- stack preset: `${CLAUDE_PLUGIN_ROOT}/conventions/<preset>/project-convention.md`
- 참조 문서: `${CLAUDE_PLUGIN_ROOT}/refs/*.md` — frontmatter에 `scope`가 **없는** 파일은 base refs(항상 복사, 목록 SSOT는 `hooks/check-setup-state.sh`의 `BASE_FILES`), `scope`가 있는 파일은 **스택 한정 refs**(`scope`는 쉼표로 구분한 preset id 목록 — 선택한 preset이 들어 있을 때만 복사, 예: `web-security.md` → `react-web`·`nextjs`)
- 프로젝트 active convention: `.claude/rules/project-convention.md`
- provenance metadata: `.claude/project-convention.json`
- 프로젝트 사실 SSOT: `.claude/CLAUDE.md`(정본). 루트 `CLAUDE.md`도 읽는다(공식 문서상 둘 다 로드된다)

---

## Steps

### 0. 대상 루트 확정

이 문서의 `.claude/...` 경로는 모두 **프로젝트 루트 기준**이다. 첫 점검 전에 루트를 하나로 정하고, 이후 읽기·쓰기는 모두 `<루트>/.claude/...` 절대 경로로 한다.

- 루트 = `${CLAUDE_PROJECT_DIR:-$PWD}` (SessionStart 훅 `check-setup-state.sh`와 같은 기준)
- 루트가 `$HOME`과 같거나(`[ "$(cd "$ROOT" && pwd -P)" = "$(cd "$HOME" && pwd -P)" ]`) 그 밖에 프로젝트로 볼 시그널(`.git`, 1단계 코드베이스 시그널)이 하나도 없으면 **중단**하고 사용자에게 대상 경로를 확인받는다. 홈에서 적용하면 `~/.claude/rules/`·`~/.claude/refs/`에 쓰게 되어 **모든 프로젝트에 적용되는 user scope 설정**을 오염시킨다(레거시 `sync-context.sh`가 `${CLAUDE_PROJECT_DIR:-.}/.claude`로 써서 `~/.claude/refs/`에 사본을 남긴 사례)
- 사용자가 다른 경로를 지정하면 그 경로가 프로젝트 루트인지 같은 기준으로 다시 확인한다

### 1. 현재 상태 점검

다음을 먼저 확인한다.

- 프로젝트 `CLAUDE.md` 존재 여부 (`.claude/CLAUDE.md`와 루트 `CLAUDE.md` 둘 다)
- `.claude/rules/project-convention.md` 존재 여부
- `.claude/project-convention.json` 존재 여부
- 코드베이스 시그널
  - Web/RN: `package.json`, `tsconfig`, `vite.config`, `next.config`, `react-native`, `expo`
  - Next.js: `package.json` 의존성의 `next`, `next.config.*`, `app/`(또는 `src/app/`) 디렉터리 — 모노레포면 앱 패키지(`apps/*/package.json`)까지 본다
  - Android: `android/`, `build.gradle*`, `settings.gradle*`
  - iOS: `ios/`, `Package.swift`, `*.xcodeproj`, `*.xcworkspace`
  - Python FastAPI: `pyproject.toml`(`fastapi`/`uvicorn` 의존성), `requirements.txt`, `alembic.ini`
- 기술 설계 시그널 — `docs/product/TRD.md`(없으면 저장소의 `TRD.md`)의 §2 `stack preset:` 줄과 §3.1 앱 내부 아키텍처 유무

감지 결과는 **preset 추천 근거**에만 사용한다. 감지값을 SSOT로 단정하지 않는다.

근거 우선순위:
- **코드가 없음(그린필드)** — TRD §2 `stack preset`이 1순위다. TRD도 없으면 고를 근거가 없으므로 "스택이 정해지지 않았다면 `/devoks-sdlc:product-trd-author`로 TRD를 먼저 쓰고 돌아오는 것"을 권하고, 사용자가 이미 스택을 정했으면 질문으로 고른다. 그린필드에서 이 커맨드는 **TRD 직후, 첫 FRD/PLAN 전**이 제자리다 — PLAN의 `file:`과 구현이 구조 슬롯을 읽기 때문이다.
- **코드가 있음(브라운필드)** — 코드 시그널이 1순위다. TRD `stack preset`과 다르면 추천하지 말고 차이를 보여 주고 묻는다(TRD가 낡았거나 스택 전환 중일 수 있다).

### 2. 추천 preset 제안

다음 중 하나를 추천하거나, 확신이 낮으면 추천 없이 질문한다.

- React Web (Vite CSR)
- Next.js (App Router)
- React Native
- Android
- iOS
- Python FastAPI
- Custom

추천 시에는 반드시 근거를 함께 말한다.

예:
- `package.json`에 `react-native`와 `expo`가 있어 React Native 추천
- `package.json`에 `next`가 있고 `app/` 디렉터리가 있어 Next.js 추천 — `next`가 있으면 React Web보다 우선한다(react-web의 SSR Variant는 레거시 경로)
- `android/`만 있고 Gradle 설정이 보여 Android 추천
- `ios/`와 Xcode project가 있어 iOS 추천
- `pyproject.toml`에 `fastapi`/`uvicorn` 의존성이 있어 Python FastAPI 추천
- 코드는 없고 `docs/product/TRD.md` §2에 `stack preset: nextjs`가 있어 Next.js 추천

### 3. 적용 범위 설명

사용자에게 아래 적용 범위를 설명하고 확인받는다.

1. `.claude/rules/agent-principles.md` 복사/갱신
2. `.claude/rules/memory-policy.md` 복사/갱신
3. `.claude/refs/` base refs 복사/갱신 + 선택한 preset의 스택 한정 refs 복사(있을 때만 — 어떤 파일인지 이름을 밝힌다)
4. 선택한 preset을 `.claude/rules/project-convention.md`로 생성 또는 교체
5. `.claude/project-convention.json` 생성/갱신
6. Project Decisions 구조 슬롯(S1~S8) 확정 — 코드베이스 실측·TRD 기반 초안과 "현행 vs 목표" 비교를 한 번에 확인 (7단계)
7. Project Decisions **Code Navigation** 슬롯 확정 — 기본은 rg·ast-grep, 조건부 도구(LSP·context-mode)는 사용자가 채택할 때만 (8단계)
8. 프로젝트 `CLAUDE.md` 확인·구성 — 정본은 `.claude/CLAUDE.md`. 없으면 내장 `/init`에 위임(그린필드는 TRD 초안)하고 루트에 만들어지면 이동을 제안, 하네스가 읽는 실행 명령·민감 파일이 있는지 점검 (9단계)

적용 모드는 아래 중 하나로 제안한다.

- **fresh apply** — 파일이 없을 때 바로 생성
- **diff first** — 기존 파일이 있으면 차이 요약 후 결정
- **cancel** — 적용하지 않음

### 4. 기존 convention이 있을 때의 처리

기존 `.claude/rules/project-convention.md`가 있으면 바로 덮어쓰지 않는다.

반드시 아래 순서로 진행한다.

1. 기존 파일 존재 사실 알림
2. provenance metadata 존재 여부 확인
3. 아래 중 하나를 질문
   - `새로 적용`
   - `diff 먼저 보기`
   - `취소`

#### diff 요약 형식

전체 raw diff를 길게 던지지 말고 아래 관점으로 요약한다.

- 추가되는 섹션
- 제거되는 섹션
- placeholder로 남는 항목
- 기존 로컬 커스터마이징이 사라질 가능성이 있는 항목
- `.claude/CLAUDE.md`와 충돌하는 stack 사실

### 5. Custom 흐름

`Custom` 선택 시에는 가장 가까운 preset을 출발점으로 삼되, 부족한 항목을 짧게 질의한다.

필수 확인 슬롯:
- Language / Type system
- Framework / Runtime
- UI / Styling
- State / DI / Architecture
- Test stack
- 민감 파일 / 보안 저장소

그 결과를 반영해 `.claude/rules/project-convention.md` 초안을 만든다.

### 6. 파일 적용

승인되면 아래를 수행한다.

- `.claude/rules/` 및 `.claude/refs/`가 없으면 생성
- base rules/refs 를 명시적으로 복사
- 스택 한정 refs 복사 — `${CLAUDE_PLUGIN_ROOT}/refs/*.md` 중 frontmatter `scope` 목록에 선택한 preset id(`react-web`·`nextjs` 등, provenance `preset` 값과 같은 표기)가 들어 있는 파일만. `Custom`은 출발점으로 삼은 preset 기준
- 선택한 preset 원본을 `.claude/rules/project-convention.md`로 복사
- 필요 시 `Custom` 보정 내용을 같은 파일에 반영
- **원본 스냅샷 기록** — 복사한 base 원본 8종·스택 한정 refs와 preset 원본을 `.claude/.devoks-base/`에 그대로 둔다(`rules/`·`refs/`는 같은 이름, preset은 `preset/project-convention.md`). 다음 업데이트 때 `devoks-core:maintain-project-harness`가 이 스냅샷을 merge base로 써서 upstream 변경과 로컬 커스터마이징을 구분한다(구버전 플러그인 캐시는 업데이트 14일 뒤 삭제되므로 캐시에 의존하지 않는다). 복사는 `command cp -f`로 한다(셸 프로필의 `cp -i` 별칭 회피)
- preset 원본 파일의 `sha256` 해시를 계산(예: `shasum -a 256 "${CLAUDE_PLUGIN_ROOT}/conventions/<preset>/project-convention.md"`)
- 적용에 사용한 devoks-core 버전을 확인한다 — 플러그인 캐시 경로가 `.../devoks-core/<version>/` 구조이므로
  `basename "${CLAUDE_PLUGIN_ROOT}"`가 곧 설치 버전이다. 경로가 버전 형태가 아니면(폴백 설치)
  `${CLAUDE_PLUGIN_ROOT}/.claude-plugin/plugin.json`의 `version`을 읽는다. 이 경로가 없으면
  `${CLAUDE_PLUGIN_ROOT}/plugin.json`도 시도한다 — 매니페스트 배치가 마켓플레이스마다 갈린다
  (devoks-plugins는 `.claude-plugin/` 하위지만 flat 배치를 쓰는 마켓플레이스도 있다).
- `.claude/project-convention.json`에 provenance 저장 — 해시를 `presetHash`, 버전을 `devoksCoreVersion`으로 함께 기록

metadata 예시:

```json
{
  "preset": "react-web",
  "source": "${CLAUDE_PLUGIN_ROOT}/conventions/react-web/project-convention.md",
  "presetHash": "<sha256>",
  "devoksCoreVersion": "<설치된 devoks-core 버전, 예: 1.6.0>",
  "managedBy": "devoks-core:setup-project-harness",
  "mode": "fresh-apply"
}
```

`presetHash`는 이후 `devoks-core:maintain-project-harness`가 "업스트림 preset이 그 사이 바뀌었는지"를
값싸고 정확하게 판단하는 사전 필터로 쓴다 — preset 원본 내용이 변경될 때만 값이 달라진다.

`devoksCoreVersion`은 **base rules/refs**(`presetHash`가 커버하지 않는 8개 파일 + 스택 한정 refs)의 stale 여부를
SessionStart 훅이 판정하는 기준이다. 훅은 이 값이 설치 버전과 다르고 **또한** base 파일 내용이 실제로
다를 때만 1줄 경고한다 — 버전만 비교하면 base를 건드리지 않은 patch bump에서 오탐이 난다.
필드가 없는 구버전 provenance는 훅이 `source` 경로의 `/devoks-core/<version>/`에서 회수하므로,
이 필드를 추가하려고 기존 프로젝트를 재설정할 필요는 없다. 경고가 나오면 이 커맨드를 다시 돌리지 않고
`devoks-core:maintain-project-harness`의 "base 갱신"으로 base 8종만 교체한다(preset 재선택 불필요).

### 7. 구조 슬롯 확정

파일 적용 직후 `.claude/rules/project-convention.md` Project Decisions의 **구조 슬롯(S1~S8)**을 프로젝트 구조에 맞게 채운다. 판정 기준은 `.claude/rules/agent-principles.md` [Structure]·DRY이고, 슬롯 값은 프로젝트가 고른다 — preset의 슬롯 예시나 다른 프로젝트의 구조를 그대로 옮겨 적지 않는다.

1. **입력 수집**
   - 기존 코드가 있으면 실측한다: 최상위 디렉터리 맵, 모듈 안 파일 표기 관례(접미사·하위 디렉터리)와 그 빈도, `index`·`__init__` re-export 유무, 공용 디렉터리 후보와 그쪽으로 향하는 import 방향, 테스트·픽스처 위치, lint 도구의 순환 import 규칙 설정 여부.
   - TRD가 있으면 §3.1 앱 내부 아키텍처(목표 디렉터리 맵·계층·진입점별 데이터 접근·강제 수단), §8 개발 기반(저장소 구조)과 구조 관련 ADR(`docs/decisions/`)을 읽는다. §3.1이 있으면 그것이 **목표 구조**이고 S1~S5의 1차 근거다.
   - 신규 프로젝트면 TRD §3.1을 1순위로 쓰고, TRD §3.1에 없는 항목만 preset 슬롯 예시를 **제안**으로 보여 준다(확정은 사용자). TRD §3.1이 아예 없으면 S1·S3·S5(디렉터리 맵·배치·의존 방향)는 여러 기능에 걸친 결정이므로 `/devoks-sdlc:product-trd-author`로 §3.1을 먼저 정하길 권하고, 사용자가 지금 정하지 않으면 `미확정`으로 둔다.
2. **슬롯별 초안** — 기존 코드는 현행을 사실로 적되 감지값은 제안일 뿐 SSOT로 단정하지 않는다. 기준과 어긋나는 곳(예: 도메인 규칙이 앱 범용 유틸에 있음, 함수마다 파일)은 슬롯 값에 섞지 말고 **관찰 목록**으로 따로 적는다. 이 단계에서 코드를 옮기지 않는다.
3. **현행 vs 목표 비교 (기존 코드가 있을 때)** — 실측 초안을 그대로 확정하면 지금 구조가 맞는지 묻지 않은 채 규칙으로 굳는다. 슬롯마다 목표를 하나 정해 현행과 나란히 둔다.
   - TRD §3.1이 있으면 그 값이 목표다. 현행과 다른 슬롯은 "현행 / 목표 / 차이"로 적는다.
   - TRD §3.1이 없으면 목표 후보를 preset의 구조 고려사항(Module Structure 절 — 프레임워크 공식 권장 근거 포함)으로 만들어 제안하고, 각 슬롯을 **현행 유지 / 목표로 전환 / 미확정** 중 하나로 고르게 한다. 진입점·계층·실행 환경 경계처럼 여러 기능에 걸친 차이가 보이면 슬롯에서 바로 결정하지 말고 `/devoks-sdlc:product-trd-author`(§3.1 앱 내부 아키텍처)로 먼저 목표를 정하도록 안내한다.
   - **슬롯 값은 목표 구조로 적는다.** 목표와 다른 현행 코드는 관찰 목록에 "목표와 다름 — 리팩토링 후보"로 남긴다(코드는 옮기지 않는다). "현행 유지"를 고른 슬롯만 현행 값이 곧 슬롯 값이다.
4. **한 메시지로 확인** — S1~S8 초안 표(비교 결과 포함)와 관찰 목록을 보여주고 한 번에 확인받는다. 답이 없거나 아직 정할 수 없는 슬롯은 `미확정`으로 적는다. 에이전트는 미확정 슬롯에 대해 기준만 적용하고 구조를 지어내지 않으며, 첫 기능 구현 때 다시 확정을 제안한다.
5. **반영** — 확인된 값으로 Project Decisions의 슬롯 placeholder를 교체한다. 되돌리기 비용이 큰 구조 결정(S1·S4·S5)은 `agent-principles.md` 규칙 20에 따라 ADR 기록 여부를 같은 메시지에서 묻는다. 관찰 목록은 convention에 넣지 않고 후속 리팩토링 후보로 리포트에만 남긴다.

### 8. 코드 탐색 도구 확정

구조 슬롯 직후 Project Decisions **Code Navigation** 슬롯을 채운다. 선택 가이드·판정 단서·실측 절차·환경 함정의 SSOT는 방금 복사한 `.claude/refs/code-navigation.md`이고, 여기서는 setup에서 할 일만 정한다. **기본값은 "rg + ast-grep, 나머지는 미도입"이다** — 효용이 프로젝트마다 달라 사용자가 고를 때만 채택하고, 가능하면 실측으로 확인한다. 슬롯은 이 프로젝트가 채택한 도구의 기록이고, 조건부 도구는 여기 있을 때만 쓴다. 슬롯 하위의 **가이드 줄**이 평소 선택용 우선 고려 기준이다(항상 로드되는 `project-convention.md`에 있어야 도구를 고르는 시점에 닿는다). SessionStart 훅은 `adopted:`에 채택된 도구만 점검한다.

1. **입력 수집** — 기존 코드가 있으면 규모(소스 파일 수·모노레포 여부)와 식별자 중복 단서(같은 이름의 다른 심볼이 많은지, 리네임이 잦은지)를 본다(ref §4). 그린필드는 실측할 코드가 없으므로 기본값으로 확정하고 코드가 쌓인 뒤 재판정을 안내한다.
2. **설치 상태 확인** — `command -v rg ast-grep`, 후보 LSP 서버 바이너리. 없는 것은 설치 방법만 안내하고 임의로 설치하지 않는다(환경 함정은 ref §6 — LSP는 Claude 프로세스 PATH와 Node 버전).
3. **한 메시지로 제안** — 기본 채택(rg·ast-grep)과 ref §4 단서로 좁힌 후보(조건부 도구 LSP·context-mode, 조건은 ref §2)를 보여 주고 후보마다 **지금 실측 / 조건대로 채택(`measured: 미실측`) / 나중에 / 미도입** 중 하나를 고르게 한다. 실측은 사용자가 원할 때만 ref §5 절차(같은 질문 3~5개를 rg 대 후보 도구로 서브에이전트에 각각 맡겨 토큰·호출 수·시간·정확도 비교)로 진행한다 — 자동 실행하지 않는다.
4. **반영** — 슬롯 첫 줄을 `adopted: <쉼표 목록> / measured: <YYYY-MM-DD 또는 미실측> / 근거: <도입한 작업 유형과 실측 요약 한 줄, 미도입이면 사유>` 형식으로 채운다. LSP는 `lsp:<서버 바이너리>`(예: `lsp:typescript-language-server`)로 적는다 — 훅이 이 값을 읽어 바이너리가 PATH에 있는지 점검한다. context-mode는 `context-mode`로 적고 이 프로젝트의 `.claude/settings.json`에서만 켠다(훅이 켜졌는지 점검). **조건부 도구는 사용자가 채택을 고른 뒤에만** 목록에 넣고, 정하지 못했으면 `미확정`(= 기본 도구만, 훅은 침묵)으로 둔다. 가이드 줄은 기본 두 줄(rg·ast-grep 먼저 고려, 빈 결과 교차 확인)을 그대로 두고, 채택하지 않은 도구 이름은 넣지 않으며, 채택한 도구마다 **쓸 작업 유형**(ref §2 조건, 실측했으면 그 결과로 좁혀) 한 줄을 추가한다(채택 도구가 없으면 추가 없음).
5. **기록 위치** — 채택 결정은 슬롯 한 곳에만 적는다. 되돌리기 비용이 크거나 팀 합의가 필요하면 `agent-principles.md` 규칙 20에 따라 ADR 기록 여부를 같은 메시지에서 묻는다. 개인 선호는 파일 메모리에 두고 슬롯과 중복 기재하지 않는다(`memory-policy.md`).

### 9. 프로젝트 CLAUDE.md 확인·구성

하네스 소비자가 읽는 프로젝트 사실(실행 명령, 민감 파일 등)은 `CLAUDE.md`에 있어야 하는데, 이 단계 전에는 일반 설치 경로에 그 파일을 만드는 절차가 없었다. **파일 생성은 Claude Code 내장 `/init`에 위임**하고, 이 단계는 위치·계약·그린필드만 다룬다. CLAUDE.md는 **프로젝트 소유 파일**이다 — 덮어쓰지 않고, 수정은 항상 사용자 확인 뒤에 한다. **정본 위치는 `.claude/CLAUDE.md`다** — 하네스가 만드는 파일(rules·refs·convention)이 한곳에 모이고 하네스 문서의 참조가 이 경로를 가리킨다. 루트 `CLAUDE.md`도 로드되므로 허용하되 이동을 제안한다. 같은 절차를 `devoks-core:maintain-project-harness`가 재진입 때 참조하므로 이 단계가 SSOT다.

1. **위치 확인** — `.claude/CLAUDE.md`(정본)와 루트 `CLAUDE.md`를 **둘 다** 본다(공식 문서상 둘 다 세션 시작 때 로드된다). 있는 쪽을 대상으로 삼는다. **루트에만 있으면** `.claude/CLAUDE.md`로 이동을 **제안**한다 — 프로젝트 소유 파일이라 거부할 수 있고, 거부해도 하네스는 두 위치를 계속 읽는다(이동 뒤에도 `/init`은 `.claude/CLAUDE.md`를 기존 파일로 인식한다 — 실측). 둘 다 있으면 병합하지 않고 중복 가능성만 알린다. 둘 다 없으면 2단계로 간다.
2. **생성 (없을 때)**
   - **코드가 있음(브라운필드):** 내장 `init` 스킬 실행을 제안하고, 사용자가 동의하면 실행한다. `/init`은 기존 CLAUDE.md를 덮어쓰지 않고, 코드베이스에서 빌드·테스트 명령과 컨벤션을 뽑아 만든다. **신규 생성 위치는 공식 문서에 명시돼 있지 않다** — 실측(CLI 2.1.334)에서는 루트 `CLAUDE.md`에 만들었지만 버전에 따라 달라질 수 있으므로 가정하지 않고, 실행 뒤 두 위치를 다시 확인해 만들어진 파일을 대상으로 삼는다. **루트에 만들어졌으면** 사용자 확인 뒤 `.claude/CLAUDE.md`로 이동한다(`mv`, 이미 추적 중이면 `git mv`). `.claude/`는 Claude Code가 보호하는 경로라 이 이동에는 도구 권한 승인이 필요하다 — 비대화형(헤드리스) 실행에서는 자동 수락 모드여도 거부된다(실측). 막히면 우회하지 말고 사용자에게 `mv` 명령을 그대로 안내한다. 루트 파일은 그대로 두어도 하네스가 읽는다. 대화형 흐름(`CLAUDE_CODE_NEW_INIT=1`)은 사용자가 원할 때만 안내한다.
   - **코드가 없음(그린필드):** TRD(`docs/product/TRD.md`, 없으면 저장소의 `TRD.md`)가 있으면 §2 기술스택·§8 개발 기반으로 사실 칸(스택·실행 명령·구조 요약) 초안을 만들어 한 번에 확인받는다. 없으면 **건너뛴다** — 추측으로 채우지 않는다. 코드가 생긴 뒤에는 `devoks-core:maintain-project-harness`의 "CLAUDE.md 점검·구성"에서 다시 다룬다.
3. **계약 점검 (있을 때, 생성 직후 포함)** — 하네스가 읽는 항목이 **내용 있게** 있는지 본다. 제목은 달라도 된다(`/init`이 만든 제목을 바꾸지 않는다).

   | 항목 | 읽는 곳 |
   |---|---|
   | 실행 명령 — 개발·빌드·린트·테스트 명령과 실행 디렉터리 | `refs/workflow.md`, `devoks-sdlc-orchestration` 파이프라인, `devoks-browser` Web Vitals 진단 |
   | 민감 파일 — 수정·커밋 금지 대상 | `refs/web-security.md`, 보안 리뷰 |
   | (참고) 스택·구조 요약 | `devoks-core:maintain-project-harness` stack drift 점검, `devoks-sdlc:verify-requirements` |

   없거나 placeholder·빈 값이면 **누락 항목만 섹션 단위로 추가 제안**한다(기존 내용은 수정·삭제하지 않는다). 실행 명령은 `package.json` scripts·Makefile 등 실제 정의에서 뽑고, 실행으로 확인하지 못한 값은 그렇게 표시한다.
4. **충돌 점검** — CLAUDE.md의 스택·민감 파일이 project-convention(Stack·Sensitive Files 슬롯)과 다르면 알린다. 두 곳에 같은 내용을 두는 현행은 유지하고, 어느 쪽이 맞는지는 사용자가 정한다(자동으로 한쪽을 고치지 않는다).
5. **반영** — 확인된 변경만 적용한다. 이동했으면 새 경로를 알린다. 건너뛴 항목(그린필드, 사용자 거부)은 10단계 후속 안내에 남긴다.

### 10. 후속 안내

적용 후 아래를 짧게 안내한다.

- `.claude/rules/project-convention.md`는 이제 **프로젝트 active convention**이며 자동 overwrite 되지 않음
- preset 전환 / diff / selective apply, devoks-core 업데이트 후 base rules/refs 갱신은 `devoks-core:maintain-project-harness` 흐름으로 수행
- 9단계에서 건너뛴 CLAUDE.md(그린필드·TRD 없음)는 코드가 생긴 뒤 `devoks-core:maintain-project-harness`의 "CLAUDE.md 점검·구성"으로 다시 다룬다
- preset은 starter이므로 placeholder와 pitfall 섹션을 프로젝트 실정에 맞게 채워야 함
- `미확정`으로 남긴 구조 슬롯과 7단계 관찰 목록(후속 리팩토링 후보), 8단계에서 실측을 미룬 탐색 도구 후보
- **그린필드:** 프로젝트 골격 B-n(스캐폴드 생성 포함)을 구현한 직후 실제 디렉터리와 S1~S3 슬롯을 한 번 대조한다 — 스캐폴드 도구가 고르는 차이(예: `src/` 사용 여부, 별칭 경로)가 슬롯과 어긋나면 그때 슬롯이나 골격 중 하나를 맞춘다(`devoks-core:maintain-project-harness`)

---

## Rules

- 자동 덮어쓰기 금지
- 사용자 홈(`~/.claude/`)에 쓰지 않는다 — 대상은 항상 0단계에서 확정한 프로젝트 루트의 `.claude/`
- 감지 결과를 SSOT로 단정하지 말고, preset 추천 근거로만 사용
- 기존 프로젝트 커스터마이징이 있으면 요약 diff + 재확인 후 적용
- `Custom` 선택 시 가장 가까운 preset을 기반으로 하되, 부족한 항목은 사용자 질의로 채운다
- `CLAUDE.md`의 사실 정보와 새 convention 초안이 충돌하면 적용 전 먼저 정리한다
