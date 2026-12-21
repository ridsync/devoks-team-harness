# Project Convention — Next.js (App Router) Preset

이 문서는 **Next.js App Router 프로젝트용 preset**입니다. bracket 선택형 메뉴가 아니라, 한 가지로 결정된 예시 스택과 실제 코드/테이블로 구성되어 있습니다.
최초 주입 후에는 아래 예시 스택·코드를 프로젝트의 실제 선택으로 즉시 교체하세요. 본문 코드 예시의 경로·디렉터리명은 설명용입니다 — 실제 위치와 이름은 Project Decisions 구조 슬롯(S1~S8)을 따르고, 예시와 슬롯이 다르면 슬롯이 우선합니다. 슬롯이 `미확정`이면 예시 경로를 근거로 구조를 만들지 않습니다. Vite 기반 CSR SPA는 `react-web` preset을 씁니다.

---

## Stack

- **Language:** TypeScript (`strict: true`) — 규칙은 아래 "TypeScript" 절
- **Framework:** Next.js 16 (App Router) + React 19 — 라우팅·렌더링·서버 진입점(Server Component·Server Action·Route Handler)의 SSOT
- **Styling:** Tailwind CSS v4 + shadcn/ui
- **Animation:** motion (구 `framer-motion`, import는 `motion/react`)
- **State:** Zustand v5 (클라이언트 상호작용 상태 — 요청별 store, 아래 "Store") + Context API (Auth/Theme 등 provider 경계가 필요한 cross-cutting 값만)
- **Server Data:** Server Component에서 서버 계층 직접 호출(1차) / 클라이언트 상호작용 읽기·폴링만 TanStack Query v5 + Route Handler
- **Forms:** react-hook-form + zod(`zodResolver`) — 같은 zod 스키마를 Server Action에서 다시 파싱
- **i18n:** next-intl (App Router·Server Component 지원 라이브러리 — 다른 것을 고르면 Project Decisions에 적는다)
- **Lint/Format:** Biome 단독(format + lint, `linter.domains.next` 활성) 기본 / ESLint(flat config, `eslint-config-next`) + Prettier 대안 — 둘 중 하나만 쓴다(아래 "Lint/Format 선택"). 접근성 lint는 Biome `a11y` 그룹 또는 ESLint `eslint-plugin-jsx-a11y`
- **Test:** Vitest + @testing-library/react + happy-dom (단위·동기 컴포넌트) / MSW (네트워크 mock) / Playwright + `@axe-core/playwright` (E2E·async Server Component·접근성 자동검사)

- Next.js 16부터 `next lint`가 제거되고 `next build`가 lint를 돌리지 않는다 — 어느 lint 도구든 CI에 직접 넣는다.
- Next.js 16에서 `middleware` 파일 규약은 `proxy`로 이름이 바뀌었고 기본 런타임이 Node.js다(공식 문서 `file-conventions/proxy` Version history). 기존 `middleware.ts`는 codemod로 옮긴다.

### Lint/Format 선택 (Biome / ESLint)

lint 도구는 하나만 둔다. 둘을 겹치면 같은 위반이 중복 보고되고 설정·포맷 규칙이 두 벌이 된다.

| | Biome 단독 (기본) | ESLint + Prettier (대안) |
|---|---|---|
| 구성 | 도구 1개·설정 1파일(`biome.json`)로 format·lint·import 정렬 | ESLint(lint) + Prettier(format) 2개, 플러그인별 의존성 |
| 스택 규칙 | `linter.domains`로 `react`·`next`·`tanstackQuery`·`test` 규칙, `a11y` 그룹 | `eslint-plugin-react-hooks`·`eslint-config-next`·`@tanstack/eslint-plugin-query`·`eslint-plugin-jsx-a11y` 공식 플러그인 |
| 타입 인식 규칙 | `types` 도메인(자체 추론, 일부 nursery) — 범위가 좁다 | typescript-eslint type-aware 규칙(`no-floating-promises`·`no-misused-promises` 등) |
| 속도 | 빠름 | 상대적으로 느림(type-aware 시 더) |

- **ESLint를 고르는 경우:** 기존 ESLint 설정·사내 공유 config가 있다 / 타입 인식 규칙을 CI 게이트로 쓴다 / Biome에 없는 플러그인·커스텀 규칙이 필요하다.
- **그 외 greenfield는 Biome.**
- **비동기 버그 클래스는 도구와 무관하게 게이트로 닫는다:** 미처리 Promise(`no-floating-promises`)와 Promise를 잘못 쓰는 위치(`no-misused-promises`) 검출을 CI에 둔다. ESLint는 typescript-eslint type-aware 규칙을 쓴다. Biome는 `nursery/noFloatingPromises`·`nursery/noMisusedPromises`(`types` 도메인, v2.0~)이며 nursery라 동작이 바뀔 수 있어 게이트로 올릴 때 Biome 버전을 고정한다. 어느 쪽도 쓸 수 없으면 그 갭을 Project Decisions Lint/Format에 적고 코드리뷰로 보완한다.
- Oxlint는 보조 linter로 두지 않는다 — 위 두 선택지 모두 단독으로 이 스택의 규칙을 커버해, 겹쳐 쓸 때의 중복 보고·설정 비용만 남는다.
- 선택 결과는 아래 Project Decisions에 적고, 고르지 않은 쪽 서술은 프로젝트 convention에서 지운다.

---

## Coding Style

### Naming

| 대상 | 규칙 | 예시 |
|------|------|------|
| App Router 예약 파일 | 프레임워크 이름 그대로(소문자) | `page.tsx`, `layout.tsx`, `loading.tsx`, `error.tsx`, `not-found.tsx`, `route.ts`, 루트 `proxy.ts` |
| 컴포넌트 파일 | PascalCase.tsx | `AppHeader.tsx`, `SafeModal.tsx` |
| 훅 파일 | camelCase.ts | `useBootSplash.ts` |
| store 파일 | camelCase + `.store.ts` | `cart.store.ts`, `auth.store.ts` |
| 서버 계층 파일 | 도메인 + 역할 접미사(표기는 S2) | `product.service.ts`, `product.dal.ts`, `product.actions.ts` |
| 유틸·상수·스타일 파일 | camelCase + 역할 접미사(세그먼트 표기, S2) | `cart.utils.ts`, `item.constants.ts`, `cart.styles.ts` |
| 공유 타입 파일 | camelCase + `.types.ts` | `product.types.ts` |
| 타입 / 인터페이스 | PascalCase, `I`·`T` 접두어 금지 | `ProductDto`, `CartState` |
| Props 타입 | 컴포넌트명 + `Props` | `ProductActionBarProps` |
| 컴포넌트 | PascalCase | `export default AppHeader` |
| 커스텀 훅 | use + PascalCase | `useProductQuery`, `useInViewport` |
| Context 훅 | useXxxOrThrow | `useToolbarOrThrow()` |
| shadcn/ui 컴포넌트 | CLI 생성 그대로 `components/ui/` 하위 유지 | `components/ui/button.tsx` |
| Private 헬퍼 | # + prefix | `#requireBooleanOrThrow` |
| 상수 | UPPER_SNAKE_CASE | `ZINDEX.HEADER`, `ITEM_STATUS.CREATE` |
| 변수/함수 | camelCase | `showTimeText`, `loadConfig` |

- 이름은 **도메인 + 맥락 + 의도**를 담아 3단어 이상 권장. 제네릭 이름 회피.
- `components/ui/` 하위 shadcn/ui 생성 파일은 CLI가 관리하는 영역으로 간주하고 직접 리팩터링하지 않는다 — 커스터마이징은 `components/` 상위 래퍼에서 한다.

### Code Size

- **Functions:** ≤50 lines (target), **100 lines max** (hard limit).
- **Files:** ≤500 lines (target), **1000 lines max** (hard limit).

### Complexity Gate

`.claude/rules/agent-principles.md` [Code Smells]와 위 Code Size 중 기계로 잴 수 있는 것만 lint로 막는다. 숫자는 대리지표라 경계에서 오탐이 나므로 **hard limit와 극단값만 `error`**로 두고, target(≤50줄)과 책임 분리 판단은 리뷰에 남긴다. 실제 규칙과 값은 Project Decisions의 **Complexity Gate**에 확정한다.

| 대상 | Biome | ESLint | 기본 제안 |
|------|-------|--------|----------|
| 함수 길이 | `complexity/noExcessiveLinesPerFunction` (`maxLines`) | `max-lines-per-function` | 100 (Code Size hard limit) |
| 인지 복잡도 | `complexity/noExcessiveCognitiveComplexity` | `sonarjs/cognitive-complexity` (`eslint-plugin-sonarjs`) | 15 (Biome 기본값) |
| 매개변수 수 | `complexity/useMaxParams` | `max-params` | 4 (Biome 기본값) — 넘으면 options 객체 하나로 받는다 |
| 매개변수 재할당 | `style/noParameterAssign` | `no-param-reassign` | 켬 |

- **피할 수 없는 위반은 그 줄에서만, 사유와 함께 끈다** — `// biome-ignore lint/complexity/useMaxParams: <사유>` / `// eslint-disable-next-line max-params -- <사유>`. 파일·디렉터리 단위로 끄지 않는다.
- **기존 코드베이스는 기준선을 고정한다** — 도입 시점의 위반은 별도 리팩터링 작업으로 남기고, 게이트는 새 위반만 실패시킨다(도구의 기준선 기능이나 변경 파일 한정 실행).
- **분기 망라성은 타입으로 강제한다** — 판별값별 상수 맵은 `satisfies Record<Union, ...>`로, `switch`는 `default`에서 `const unreachable: never = value`로 새 케이스를 컴파일 에러로 만든다. ESLint를 쓰면 typescript-eslint `switch-exhaustiveness-check`를 켤 수 있다. Biome `useExhaustiveSwitchCases`는 nursery 규칙이라 게이트로 쓰지 않는다.

### Module Structure & Shared Placement

파일 묶음·하위 디렉터리·배치 단계·공개면·승격/강등의 판정 기준은 `.claude/rules/agent-principles.md`의 [Structure]와 DRY가 SSOT다. 이 절은 그 기준을 이 스택에 적용할 때의 고려사항만 적고, 실제 디렉터리·세그먼트·경로는 **Project Decisions의 구조 슬롯(S1~S8)**에 확정한다.

- **프레임워크 단위는 파일당 1개:** 컴포넌트·커스텀 훅은 파일당 공개 1개(default export 규칙 유지). 그 컴포넌트만 쓰는 하위 컴포넌트는 같은 파일에 export 없이 둔다.
- **그 밖의 코드는 세그먼트 파일로 묶는다:** 같은 데이터 소스·규칙·변경 이유를 공유하는 함수는 모듈의 세그먼트 파일 하나에 둔다(예: `product.api.ts`·`product.store.ts`·`product.schema.ts`). 함수마다 파일을 만들지 않는다. 세그먼트 표기와 목록은 S2.
- **실행 경계는 파일 단위다:** `"use client"`·`"use server"`·`import "server-only"`·`import "client-only"`는 파일에 걸린다. 경계가 갈리면 같은 기능이라도 파일을 나눈다 — 단일 함수 파일을 허용하는 사유다. 서버 전용 계층(DAL·서비스·인프라)은 파일 첫 줄에 `import "server-only"`를 둔다.
- **`app/`은 라우팅 진입점만:** `app/` 안 폴더는 `page`·`route` 파일이 생겨야 공개 라우트가 되므로 파일을 colocate해도 안전하지만, 데이터 접근·도메인 규칙은 `app/` 밖 서버 계층에 둔다. 라우트 전용 비공개 파일은 private folder(`_components`·`_lib`)로 묶는다. 라우트 그룹(`(group)`)은 URL을 바꾸지 않고 레이아웃·영역(공개/인증/관리)을 나눈다.
- **인프라와 도메인을 섞지 않는다:** 도메인을 모르는 인프라(DB 클라이언트·세션·외부 API 래퍼·계측)와 도메인 코드(서비스·DAL)는 다른 디렉터리에 둔다. 인프라는 실행 환경으로 한 번 더 나눈다 — 서버 전용 / 클라이언트 전용 / 공용 순수 유틸. 실제 경로는 S1·S3.
- 계층·진입점별 데이터 접근 규칙은 아래 "Server Architecture" 절이 SSOT다.
- **barrel(`index.ts`):** re-export 파일은 tree-shaking·개발 서버 성능을 떨어뜨리고 순환 import의 통로가 되기 쉽다. 둘 위치는 S4에서 정하고, 모듈 안에서 자기 `index.ts`를 import하지 않는다. 순환 검출 규칙(Biome `noImportCycles` / ESLint `import/no-cycle`)은 S5에 적는다.
- **테스트·픽스처:** 테스트는 세그먼트 파일 단위로 colocated. 테스트 전용 픽스처·헬퍼는 운영 소스 디렉터리 밖(S8)에 두고 공개 API로 내보내지 않는다.

#### 모듈 내부 구성 (`features/<domain>/`)

모듈은 평평하게 시작하고, 커지면 **역할 단위**로 하위 디렉터리를 만든다. 역할 어휘(아래 표의 이름)는 S2에 미리 고정하되, 디렉터리는 전환 신호를 넘은 역할만 만든다 — 빈 디렉터리나 파일 1개짜리 디렉터리를 미리 만들지 않는다. 판정은 응집(함께 바뀌는 파일 묶음)이 우선이고 수치는 보조 신호다. 수치는 기본값이며 프로젝트는 S2에서 조정한다.

| 역할 | 평평할 때 | 디렉터리일 때 | 디렉터리 전환 신호 |
|------|----------|--------------|-------------------|
| 컴포넌트 | `<Name>.tsx` | `components/` | 같은 역할 파일 3개 이상 |
| 훅 | `use<Name>.ts` | `hooks/` | 같은 역할 파일 3개 이상 |
| 순수 함수 | `<domain>.utils.ts` | `utils/` | 변경 이유가 다른 파일 2개 이상으로 나뉘거나 500줄(Code Size target) 초과 |
| 타입 | `<domain>.types.ts` | `types/` | 위와 같음 |
| 상수 | `<domain>.constants.ts` | `constants/` | 위와 같음 |
| 스타일 | `<domain>.styles.ts` | `styles/` | 위와 같음 |

- **모듈 루트 상한:** 모듈 루트(`features/<domain>/` 바로 아래) 파일이 8개를 넘으면 파일이 가장 많은 역할부터 디렉터리로 옮긴다.
- **역할 단위로 통째 이동:** 디렉터리가 된 역할은 그 역할 파일을 전부 옮긴다 — 루트와 디렉터리에 섞어 두지 않는다. 디렉터리 안 파일은 담은 규칙 이름으로 짓는다(`utils/pricing.ts` — `helpers.ts`·`common.ts` 금지).
- **데이터 세그먼트는 단일 파일:** api·store·schema·actions 세그먼트는 디렉터리로 옮기지 않고, Code Size 한도에 걸릴 때만 같은 이름의 디렉터리로 나눈다.
- **역할 디렉터리 다음은 하위 기능 분할:** 역할 디렉터리 안 파일이 서로 다른 변경 이유의 묶음(예: 결제 흐름 / 요약 표시)으로 갈리면 역할 디렉터리를 더 쪼개지 않고 하위 기능 디렉터리(`features/cart/checkout/`)로 나누거나 독립 feature로 승격한다. 하위 기능 안에도 같은 규칙을 적용한다.
- **타입 배치:** 스키마에서 파생되는 타입은 `<domain>.schema.ts`(`z.infer`)에, 한 파일만 쓰는 타입은 그 파일 안에, 모듈 안 여러 파일이 공유하는 타입만 `<domain>.types.ts`에 둔다.
- **스타일:** 기본은 컴포넌트 안 Tailwind 클래스와 `cva`다. `<domain>.styles.ts`에는 모듈 안 여러 컴포넌트가 공유하는 `cva` variant만 둔다.

### Import Order

```typescript
// 0. 실행 환경 마커 / 디렉티브 (해당 파일만 — 디렉티브는 파일 최상단)
"use client";

// 1. React / Next / 외부 라이브러리
import { useEffect, useMemo, useState } from "react";
import type { ReactNode } from "react";
import Link from "next/link";
import { useForm } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";

// 2. 유틸 / 상수 (`@/` 별칭)
import { createDebugger } from "@/lib/debug.utils";
import { ZINDEX } from "@/lib/zIndex.constants";

// 3. 스토어 / 쿼리 / 스키마
import { useCartStore } from "@/features/cart/cart.store";
import { useProductQuery } from "@/features/product/hooks/useProductQuery";
import { productFormSchema } from "@/features/product/product.schema";

// 4. 컴포넌트 / 스타일
import { Button } from "@/components/ui/button";
import UserCard from "./_components/UserCard";
```

- `"use client"`·`"use server"` 디렉티브는 import보다 먼저, 파일 첫 줄에 둔다. `import "server-only"`는 첫 import로 둔다.
- 앱 내부 import는 `tsconfig` `paths`의 `@/*` 별칭을 쓴다 — 세 단계 이상 `../`를 만들지 않는다.

### Constants

- 매직 넘버/문자열 금지 → named constant 추출
- 파일 상단 (import 직후, 함수 전)
- `Object.freeze()` 적용 (런타임 불변) + `as const` (리터럴 타입 보존)
- 도메인별 그룹화
- `enum` 대신 `as const` 객체 + 파생 유니온 타입을 쓴다 — `enum`은 런타임 코드를 생성하고 `erasableSyntaxOnly`·타입 제거 기반 트랜스파일러와 충돌한다

```typescript
export const ITEM_QUANTITY_RULE = Object.freeze({
    key: "itemQuantity",
    min: 0,
    max: 999,
    precision: 0,
    defaultValue: 1,
} as const);

export const ITEM_STATUS = Object.freeze({
    CREATE: "create",
    UPDATE: "update",
} as const);
export type ItemStatus = (typeof ITEM_STATUS)[keyof typeof ITEM_STATUS]; // "create" | "update"
```

### TypeScript

- `tsconfig`는 `strict: true`를 끄지 않는다. 신규 프로젝트는 `noUncheckedIndexedAccess`도 켠다(인덱스 접근 결과에 `undefined` 포함).
- **`any` 금지** — 형태를 모르는 외부 값은 `unknown`으로 받고 zod 파싱 또는 타입 가드로 좁힌다. 불가피한 `any`는 `// [WHY]` 주석과 함께 그 줄에만 둔다.
- **타입 단언(`as`)·non-null 단언(`!`)은 계약 경계 밖에서 쓰지 않는다** — 컴파일러를 침묵시킬 뿐 런타임 보장이 없다. 대신 `*OrThrow` 헬퍼나 zod 파싱으로 좁힌다. 예외: `as const`, 테스트 fixture.
- **API 응답은 신뢰 경계다** — 서버 응답 타입은 제네릭(`apiGet<ProductDto>`)·`as` 단언만으로 보장되지 않는다. DB·외부 API 응답도 같다. 형태가 틀리면 치명적인 응답(결제·권한 등)은 zod 스키마로 파싱하고 `z.infer`로 타입을 얻는다(스키마가 SSOT, 타입 중복 선언 금지).
- **객체 형태도 `type`으로 선언한다** — Props·state·DTO·도메인 모델 모두 `type`이고, 확장은 `&`로 한다. 선언 방식이 하나라 "객체냐 유니온이냐"를 매번 판단하지 않고, 형태가 나중에 유니온으로 바뀌어도 선언을 갈아엎지 않으며, `z.infer` 같은 파생 타입과도 섞이지 않는다. 또 `type`은 `Record<string, unknown>` 같은 인덱스 시그니처 타입에 대입되지만 `interface`는 암묵적 인덱스 시그니처가 없어 대입되지 않는다(제네릭 유틸에서 걸린다).
- **`interface`는 선언 병합이 필요한 곳에만 쓴다** — `declare module 'next-intl' { interface AppConfig }`(next-intl 4+) 같은 라이브러리 타입 보강, `declare global { interface Window }`. `type`은 같은 이름으로 다시 선언할 수 없어 병합이 안 된다. 두 lint 규칙 모두 이 선언도 보고하므로(`declare global` 안 포함 — 실측) 선언 바로 윗줄에서만 사유와 함께 끈다: `// biome-ignore lint/style/useConsistentTypeDefinitions: <사유>` / `// eslint-disable-next-line @typescript-eslint/consistent-type-definitions -- <사유>`.
- **깊은 `&` 체인이 타입체크를 실제로 느리게 할 때만** 그 타입을 `interface ... extends`로 바꾸고 `// [WHY]`를 남긴다(TypeScript 성능 가이드: interface 사이의 타입 관계는 캐시되지만 교차 타입은 전체 단위로는 캐시되지 않는다). 측정 없이 미리 바꾸지 않는다.
- **lint로 강제한다** — ESLint는 `'@typescript-eslint/consistent-type-definitions': ['error', 'type']`을 명시한다(typescript-eslint `stylistic` 설정이 이 규칙을 기본값 `interface`로 켜므로, 명시하지 않으면 정반대로 강제된다). Biome은 `linter.rules.style.useConsistentTypeDefinitions`를 `{ "level": "error", "options": { "style": "type" } }`로 켠다(recommended에 포함되지 않아 직접 켜야 하며, 자동 수정은 unsafe fix다).
- 컴포넌트는 `React.FC` 대신 함수 시그니처에 Props 타입을 직접 붙인다. `children`은 `ReactNode`로 명시한다.
- 타입 전용 import는 `import type`으로 분리한다(`verbatimModuleSyntax` 대응).
- 함수 반환 타입은 추론에 맡기되, **공개 API(모듈 export되는 api/query/유틸 함수)는 반환 타입을 명시**해 계약을 고정한다.
- **타입체크는 테스트와 별개다** — `next build`는 타입 검사를 수행하지만 Vitest는 하지 않는다. 빌드를 돌리지 않는 검증 단계(PR 게이트·로컬 검증)에는 `tsc --noEmit`을 따로 넣는다. `typescript.ignoreBuildErrors`는 켜지 않는다.

---

## Core Rules

- **Functional 컴포넌트만** 사용(class 컴포넌트 금지), **default export** — `page`·`layout` 등 예약 파일은 프레임워크가 default export를 요구한다
- **Server Component가 기본** — `"use client"`는 상태·이벤트·브라우저 API가 필요한 가장 작은 leaf 컴포넌트에만 붙인다. 클라이언트 컴포넌트에 서버 데이터는 props(직렬화 가능한 DTO)로 내려준다
- Props는 함수 시그니처에서 **destructuring**
- Hooks: `useXxx` prefix, 커스텀 훅 배치는 "모듈 내부 구성"·S2를 따른다
- **i18n:** 하드코딩 텍스트 금지 → next-intl(`useTranslations()` / 서버는 `getTranslations()`) 사용, 번역 키는 화면/도메인 단위 네임스페이스로 분리(예: `common.save`, `productList.title`)
- **서버 상태와 클라이언트 상태를 분리**: 서버 데이터는 Server Component(필요 시 TanStack Query), 화면 상호작용 상태는 Zustand, cross-cutting 값(Auth/Theme)만 Context

---

## Component Pattern

### Context / Provider (cross-cutting 값 전용)

```tsx
// Context 파일 (XxxContext.ts)
export type ToolbarContextValue = {
    items: ToolbarItem[];
    setActive: (id: string) => void;
};

export const ToolbarContext = createContext<ToolbarContextValue | null>(null);
export function useToolbarOrThrow(): ToolbarContextValue {
    const ctx = useContext(ToolbarContext);
    if (!ctx) throw new Error("useToolbar must be used within a ToolbarProvider");
    return ctx;
}

// Provider 파일 (XxxProvider.tsx)
export const ToolbarProvider = ({ children }: { children: ReactNode }) => {
    const value = useMemo<ToolbarContextValue>(() => ({ ... }), [deps]);
    return <ToolbarContext.Provider value={value}>{children}</ToolbarContext.Provider>;
};
export const useToolbar = () => useToolbarOrThrow();
```

- Provider 파일은 `"use client"` 컴포넌트다. 루트 `layout.tsx`가 직접 감싸지 말고 `Providers.tsx` 하나로 묶어 순서를 SSOT로 둔다.
- Context는 Auth/Theme처럼 provider 경계가 실제로 필요한 cross-cutting 값에만 사용한다. 화면/도메인 상태를 Context로 끌어올리지 않는다.
- `createContext<T | null>(null)` + `useXxxOrThrow()` 패턴 (Contract: missing provider → throw). `null` 체크가 타입을 `T`로 좁혀 주므로 사용부에 `!` 단언이 필요 없다.
- context value가 객체·배열·함수면 `useMemo`로 감싼다 — Provider가 리렌더될 때마다 새 참조가 되어 모든 소비자가 리렌더된다. 원시값 하나면 불필요하다(기준: Performance "메모이제이션").

### Store (Zustand)

```typescript
// cart.store.ts
type CartState = {
    items: CartItem[];
    addItem: (item: CartItem) => void;
    removeItem: (id: string) => void;
};

export const useCartStore = create<CartState>()((set) => ({
    items: [],
    addItem: (item) => set((state) => ({ items: [...state.items, item] })),
    removeItem: (id) => set((state) => ({ items: state.items.filter((i) => i.id !== id) })),
}));
```

- TypeScript에서는 `create<T>()(...)` curried 형태로 쓴다(빈 괄호 `()` 필수 — middleware 타입 추론용).
- **요청별 데이터를 담는 store는 모듈 전역 `create()`로 만들지 않는다** — 서버는 여러 요청을 동시에 처리하므로 모듈 전역 store가 요청 간에 공유된다. `zustand/vanilla`의 `createStore` 팩토리 + Context Provider로 요청마다 인스턴스를 만든다(Zustand 공식 Next.js 가이드). 브라우저에서만 쓰는 순수 UI 상태(모달 열림 등)는 `create()`도 된다.
- store는 도메인별로 분리한다 (`cart.store.ts`, `ui.store.ts`).
- selector 단위로 구독해 불필요한 re-render를 막는다: `useCartStore((state) => state.items)`.
- 서버에서 가져온 데이터를 store에 복제해 보관하지 않는다 — 서버 상태는 TanStack Query 캐시가 SSOT.

---

## UI and Styling

- Tailwind CSS v4 유틸리티 클래스가 기본 스타일링 수단이다. v4는 CSS-first 설정(`@theme` 디렉티브)이므로 `tailwind.config.js`에 디자인 토큰을 재정의하지 않는다 — 토큰 SSOT는 CSS의 `@theme` 블록.
- shadcn/ui 컴포넌트를 CLI로 생성해 `components/ui/`에 두고, `cva`(class-variance-authority)로 variant를 관리한다. Ant Design류 런타임 테마 토큰 API는 사용하지 않는다.
- 동적 클래스 조합은 `cn()`(clsx + tailwind-merge) 헬퍼로 처리하고, 인라인 스타일 객체는 Tailwind로 표현 불가능한 값(motion 애니메이션 중간값 등)에만 예외적으로 사용한다.
- z-index는 Tailwind 임의값 대신 `ZINDEX` 상수를 CSS 변수/`@theme` 토큰으로 노출해 사용한다 (SSOT는 `zIndex.constants.ts` 파일 하나 — 위치는 S3 앱 범용 단계, 예: `src/lib/`).

```tsx
import { cn } from "../../lib/cn";
import { Button } from "../../components/ui/button";

type ProductActionBarProps = {
    isPending: boolean;
    className?: string;
};

function ProductActionBar({ isPending, className }: ProductActionBarProps) {
    return (
        <div className={cn("flex items-center gap-2", className)}>
            <Button variant="default" disabled={isPending}>
                주문하기
            </Button>
        </div>
    );
}
```

### Animation (motion)

- 화면 전환/등장 애니메이션은 `motion/react`의 `motion.div` 등으로 선언형으로 작성한다. 커스텀 CSS keyframe은 motion으로 표현 불가능한 경우에만 예외적으로 둔다.
- 레이아웃 애니메이션에는 `layout` prop을, 목록 추가/삭제에는 `AnimatePresence`를 사용한다.

```tsx
import { motion, AnimatePresence } from "motion/react";

<AnimatePresence>
    {isVisible && (
        <motion.div initial={{ opacity: 0 }} animate={{ opacity: 1 }} exit={{ opacity: 0 }}>
            {children}
        </motion.div>
    )}
</AnimatePresence>
```

---

## Design Pattern

### Model Class

```typescript
type ProductInit = { name: string; sku: string; price: number };

export default class Product {
    readonly #name: string; // private field
    constructor({ name, sku, price }: ProductInit) {
        this.#name = Product.#validateText(name, "name");
        this.validate();
    }
    static #validateText(value: unknown, field: string): string { /* ... */ }
    static from(obj: unknown): Product { return new Product(parseProductInitOrThrow(obj)); }
    toJSON(): ProductInit { this.validate(); return { ... }; }
}
```

- ES class + `#private` fields (TS `private` 키워드는 컴파일 타임만 막으므로 런타임 은닉이 필요하면 `#`)
- `from()`의 입력은 `unknown`으로 받고 계약 경계에서 좁힌다 — 생성자 타입만 믿고 외부 값을 그대로 넘기지 않는다
- `from()` static factory method
- `toJSON()` for serialization
- `validate()` on construction

### Validation (Contract)

- `*OrThrow` 헬퍼 함수: 계약 경계에서 입력 검증, 실패 시 throw
- context message 포함: `throw new Error(\`\${module}: \${field} is required\`)`

---

## Data & Platform Integration

### State Management

- **Zustand** — 클라이언트 상호작용 상태의 기본 저장소. 도메인별 store 분리, selector 구독, 요청별 데이터는 store 팩토리.
- **Context API** — Auth/Theme/Notification처럼 provider 순서가 의미를 갖는 cross-cutting 값만. `Providers.tsx`가 Provider 순서 SSOT.
- **Provider 순서 = 의존관계 순서** → 변경 금지 (변경 시 하위 훅 undefined)

### Server Architecture (계층·진입점별 데이터 접근)

Next.js 공식 권장(가이드 `data-security`·`authentication`·`backend-for-frontend`)을 이 스택의 기본 원칙으로 둔다. 경로·폴더 이름은 예시이며 실제 값은 TRD §3.1과 구조 슬롯(S1·S3·S5)이 정한다.

- **계층:** 진입점(Server Component·Server Action·Route Handler) → 서비스(도메인 규칙, 진입점이 둘 이상 공유할 때) → **DAL**(Data Access Layer) → 인프라(DB 클라이언트·외부 API). 역방향·건너뛰기 금지 — 진입점이 DB 클라이언트를 직접 import하지 않는다.
- **DAL은 서버에서만 돌고, 리소스 인가를 하고, 최소 DTO를 돌려준다** — `import "server-only"`, 세션 확인 + "이 사용자가 이 리소스를 볼/바꿀 수 있는가" 검사, DB 행 전체 대신 필요한 필드만. 인가가 진입점마다 흩어지면 한 곳이 빠졌을 때 다른 사용자의 리소스가 열린다(IDOR).
- **진입점별 경로:**

| 상황 | 경로 | 금지 |
|---|---|---|
| Server Component 읽기 | 서비스/DAL 직접 호출 | 자기 앱의 Route Handler를 `fetch` — 빌드 시 서버가 없어 정적 렌더가 실패하고, 런타임엔 HTTP 왕복이 하나 더 생긴다(공식 BFF 가이드 Caveats) |
| 화면에서 데이터 변경 | Server Action(얇게: 입력 파싱 → 서비스 → `revalidatePath`/`revalidateTag`) | Action 안에 DB 쿼리·인가 로직 직접 작성 |
| 클라이언트 상호작용 읽기·폴링 | Route Handler → 같은 서비스, 클라이언트는 TanStack Query | 클라이언트 컴포넌트에서 서버 계층 import |
| 외부·모바일·웹훅 | Route Handler(`app/api/...`) → 같은 서비스 | Server Action을 외부 API처럼 노출 |

- **Server Action은 공개 엔드포인트다** — export된 Action은 UI 밖에서 직접 POST로 호출할 수 있다. Action마다 인증·인가를 DAL에서 다시 확인한다(공식 `data-security`). Action은 POST만 받고 Origin과 Host를 비교하지만, 리버스 프록시 뒤면 `serverActions.allowedOrigins`를 설정한다.
- **`proxy.ts`는 낙관적 검사만** — 모든 라우트(prefetch 포함)에서 돌기 때문에 쿠키 세션만 읽어 리다이렉트하고 DB 조회는 하지 않는다. 인가의 최종 판단은 DAL이다.
- **React `cache`는 render pass 안에서만 중복을 없앤다** — Server Action·Route Handler는 render pass가 아니라 `cache`로 감싼 세션 조회가 호출마다 다시 실행된다. 요청 단위 메모이제이션을 가정하지 않는다.
- **오류 전파:** 서비스·DAL은 HTTP를 모르는 도메인 오류(코드)를 던진다. Route Handler는 표준 오류 응답(예: `application/problem+json`)으로, Server Action은 화면용 결과 객체로 바꾼다. 내부 메시지·스택을 응답에 싣지 않는다.
- **경계 강제:** `server-only`/`client-only` 마커는 잘못된 환경에서 import하면 빌드를 깨뜨린다. 계층 방향은 lint import 제한으로 건다 — Biome `noRestrictedImports`(`patterns`의 gitignore 형식 `group`, 버전별 지원·그룹 위치는 설치 버전 문서로 확인) 또는 ESLint `no-restricted-imports`를 `overrides`(파일 glob별)로 둔다. 걸 규칙 예: 진입점(`app`·feature) ↛ DB 클라이언트 / 인프라 ↛ 도메인·진입점 / 클라이언트 인프라 ↔ 서버 인프라.

```typescript
// src/data/product/product.dal.ts
import "server-only";
import { db } from "@/lib/server/db";
import { verifySession } from "@/lib/server/session";
import { DomainError } from "@/lib/errors";

export type ProductDto = { id: string; name: string; price: number };

export async function getProductForViewer(productId: string): Promise<ProductDto> {
    const session = await verifySession(); // 인증
    const row = await db.product.findUnique({ where: { id: productId } });
    if (!row) throw new DomainError("PRODUCT_NOT_FOUND");
    if (row.ownerId !== session.userId) throw new DomainError("FORBIDDEN"); // 리소스 인가
    return { id: row.id, name: row.name, price: row.price }; // 최소 DTO
}

// src/features/product/product.actions.ts
"use server";
import { revalidatePath } from "next/cache";
import { updateProductPrice } from "@/data/product/product.service";
import { productPriceSchema } from "./product.schema";

export async function updateProductPriceAction(input: unknown) {
    const parsed = productPriceSchema.safeParse(input); // 클라이언트 검증과 같은 스키마로 재검증
    if (!parsed.success) return { ok: false as const, code: "INVALID_INPUT" };
    const result = await updateProductPrice(parsed.data); // 인가는 서비스→DAL 안에서
    revalidatePath(`/products/${parsed.data.id}`);
    return result;
}

// src/app/(app)/products/[id]/page.tsx — Server Component는 서버 계층을 직접 호출
export default async function ProductPage({ params }: { params: Promise<{ id: string }> }) {
    const { id } = await params;
    const product = await getProductForViewer(id);
    return <ProductDetail product={product} />;
}
```

### Client Data Fetching (TanStack Query — 상호작용 읽기만)

- 클라이언트에서 서버 데이터가 필요한 경우(폴링·무한 스크롤·클라이언트 전용 Web API 의존)만 TanStack Query를 쓰고, 대상은 자기 앱의 Route Handler다. 그 외 읽기는 Server Component.
- 클라이언트 fetch 래퍼는 클라이언트 인프라 한 곳에 두고(오류 변환·공통 헤더), 컴포넌트에서 `fetch`를 직접 부르지 않는다.
- 서버 상태를 Zustand store에 복제하지 않는다. Server Component가 내려준 초기값과 Query 캐시가 겹치면 `initialData`/`HydrationBoundary` 중 하나로만 연결한다.
- 응답 파싱 수준(전 응답 zod 파싱 / 치명 응답만 / 타입만)과 Route Handler의 요청·응답 스키마 규칙은 프로젝트 결정이다 — Project Decisions에 기록한다.

```typescript
// src/app/api/products/[id]/route.ts — Route Handler는 같은 서비스를 호출
export async function GET(_req: Request, { params }: { params: Promise<{ id: string }> }) {
    const { id } = await params;
    try {
        return Response.json(await getProductForViewer(id), { headers: { "Cache-Control": "no-store" } });
    } catch (error) {
        return toProblemResponse(error); // 도메인 오류 → problem+json, 그 밖은 500
    }
}

// src/features/product/useProductQuery.ts
"use client";
export function useProductQuery(id: string) {
    return useQuery({ queryKey: ["product", id], queryFn: () => apiGet(`/api/products/${id}`, productDtoSchema) });
}
```

### Forms (react-hook-form + zod)

- 폼 상태는 `useForm` + `zodResolver`로 관리하고, 검증 스키마는 zod로 정의해 `*OrThrow` 계약과 동일하게 실패 시 명시적 에러 메시지를 노출한다.
- 폼 스키마는 컴포넌트 파일이 아닌 별도 모듈에 SSOT로 두고, 클라이언트(`zodResolver`)와 Server Action이 **같은 스키마**를 import한다 — 클라이언트 검증은 UX일 뿐이며 서버가 다시 파싱한다. 스키마 모듈은 서버·클라이언트 공용이므로 `server-only`·`client-only` 마커를 붙이지 않는다.

```typescript
// src/features/product/product.schema.ts
export const productFormSchema = z.object({
    name: z.string().min(1, "name is required"),
    price: z.number().min(0),
});
export type ProductFormValues = z.infer<typeof productFormSchema>; // 폼 타입 SSOT = 스키마

// 사용부 — 제네릭 생략, resolver에서 입력/출력 타입을 추론
const form = useForm({ resolver: zodResolver(productFormSchema), defaultValues: { name: "", price: 0 } });
```

- `useForm<T>`에 단일 제네릭을 넘기지 않는다 — 스키마에 `.default()`·transform이 있으면 입력/출력 타입이 달라 `zodResolver`와 충돌한다. 생략해 추론시키거나 `useForm<z.input<typeof s>, unknown, z.output<typeof s>>`로 셋 다 명시한다.

### Routing

- App Router의 파일 기반 라우팅이 SSOT — `app/` 디렉터리 구조 자체가 라우트 정의다. 링크 경로는 문자열을 흩뿌리지 말고 경로 헬퍼(예: `routes.ts`의 함수) 한 곳에서 만든다.
- **라우트 그룹 `(group)`** 으로 영역(공개 / 로그인 후 / 관리 / API)을 나누고 영역별 `layout.tsx`를 둔다. URL에는 나타나지 않는다.
- **private folder `_folder`** 는 라우팅에서 빠진다 — 라우트 전용 컴포넌트·헬퍼를 colocate할 때 쓴다.
- Route Handler(`route.ts`)와 `page.tsx`는 같은 세그먼트에 둘 수 없다 — API는 `app/api/` 아래(버전이 필요하면 `app/api/v1/`)로 모은다.
- 대형 클라이언트 컴포넌트는 `next/dynamic`으로 지연 로딩하고, 라우트 단위 분할은 프레임워크에 맡긴다.
- 테스트/디버그 전용 라우트는 프로덕션 빌드에서 제외 (Pitfalls 참고)

---

## Performance

- Zustand selector 구독으로 불필요한 리렌더 차단
- `useMemo`·`useCallback`·`memo`는 아래 "메모이제이션" 기준을 통과할 때만 쓴다
- Viewport-based lazy rendering (`useInViewport` 훅)
- 클라이언트 번들 최소화: `"use client"` 경계를 leaf로 내리고, 대형 클라이언트 컴포넌트는 `next/dynamic`
- 독립적인 서버 데이터 요청은 `Promise.all`로 병렬화하고, 느린 영역은 `<Suspense>`로 스트리밍한다
- motion 애니메이션은 `layout`/`AnimatePresence` 남용 시 리렌더 비용이 커질 수 있어 목록 규모에 따라 사용 범위를 제한한다

### Web Vitals (LCP·CLS·INP)

지표 정의와 good/poor 기준은 web.dev "Web Vitals"가 SSOT다. 판정은 실사용자(field) 75백분위라 로컬 1회 측정으로 합격·불합격을 말하지 않는다. 프로젝트 목표치는 PRD NFR → TRD §6이, 측정 수단·게이트는 Project Decisions **Performance**가 정한다. 아래는 프레임워크가 강제하지 않는 원인만 적는다.

- **CLS — 자리 먼저 확보:** `next/image`는 `width`·`height`(또는 `fill`·정적 import)를 요구해 자리 확보가 강제된다. 이 강제 밖에 있는 raw `<img>`·`<video>`·`<iframe>`·임베드에는 크기 속성이나 CSS `aspect-ratio`를 준다. 움직임은 레이아웃 속성(`top`·`left`·`width`·`height`)이 아니라 `transform`으로 만든다.
- **LCP — 첫 화면 핵심 이미지는 늦추지 않는다:** LCP 후보(첫 화면의 히어로 이미지 등)는 지연 로딩·viewport 기반 지연 렌더 대상에서 뺀다. `next/image` 기본은 `loading="eager"`(지연 로딩 해제) + `fetchPriority="high"`(우선순위)다 — `fetchPriority`만으로는 지연 로딩이 풀리지 않는다. `preload`(`<head>`에 `<link>` 삽입)는 LCP 이미지가 하나로 확정되고 `<body>`보다 먼저 받아야 할 때만 쓰고, `loading`·`fetchPriority`와 함께 쓰지 않으며, 화면 크기마다 LCP 후보가 달라지면 쓰지 않는다. `priority`는 Next.js 16부터 deprecated다(Next.js Image 문서).
- **INP — 핸들러가 메인 스레드를 오래 붙잡지 않는다:** 이벤트 핸들러에서는 사용자에게 보이는 갱신을 먼저 하고, 보이지 않는 작업(저장·분석 전송·대량 계산)은 뒤로 미루거나 나눈다. web.dev는 50ms를 넘는 작업을 long task로 본다. 양보(yield) 수단은 대상 브라우저 지원을 확인해 고른다.
- **field 계측:** `useReportWebVitals`(`next/web-vitals`)는 `'use client'` 컴포넌트에 두고 root layout에서 import한다. 콜백은 안정된 참조로 넘긴다(매 렌더 새 함수면 중복 보고). 도입 여부와 전송처는 Project Decisions **Performance**에서 정한다.
- **측정은 프로덕션 빌드에서:** `next dev` 수치는 개발 오버헤드가 섞여 쓰지 않는다. `next build` 후 `next start`로 측정한다(Next.js production checklist).

### 메모이제이션 (`useMemo`·`useCallback`·`memo`)

**기본은 쓰지 않는다.** 목적은 두 가지뿐이다 — (A) 비싼 재계산 방지, (B) 참조 동일성이 의미 있는 곳(`memo` 자식 props·effect/훅 deps·Context value)의 리렌더·effect 재실행 방지. 둘 다 아니면 deps 관리 비용과 가독성 저하만 남는다.

| 도구 | 쓰는 경우 | 쓰지 않는 경우 |
|------|----------|---------------|
| `useMemo` | (A) 큰 배열 정렬·필터·변환처럼 측정상 비싼 계산 / (B) Context value 객체, `memo` 자식·effect·훅 deps로 들어가는 객체·배열 | 문자열 조합·단순 산술·작은 배열 `map`, 원시값 |
| `useCallback` | `memo` 자식에 넘기는 핸들러, effect·훅 deps에 들어가는 함수, Context value에 담는 함수 | DOM 요소에 직접 주는 핸들러(`<button onClick>`) — 참조가 바뀌어도 막을 리렌더가 없다 |
| `memo` | 같은 props로 자주 리렌더되는 무거운 자식(긴 목록 행·차트·모션 블록) | 부모와 함께 props가 바뀌는 컴포넌트, 가벼운 컴포넌트, `children`·인라인 객체 props를 받는 컴포넌트(매번 새 참조라 무력) |

- **측정이 먼저:** React DevTools Profiler·브라우저 성능 트레이스로 비용을 확인한 뒤 넣는다. "혹시 몰라서"는 근거가 아니다.
- **구조로 먼저 푼다:** state를 쓰는 곳 가까이 내리기, `children` 합성으로 리렌더 범위 좁히기, 상호작용 없는 부분은 서버 컴포넌트로 남기기(`"use client"` 경계를 leaf로).
- **`memo`는 props 안정화와 한 묶음:** 객체·배열·함수 props를 `useMemo`/`useCallback`으로 안정화하지 않으면 `memo`는 아무것도 막지 못한다.
- **hooks 규칙을 켜고 끄지 않는다:** Biome은 React 의존성이 있으면 react 도메인 recommended(`useHookAtTopLevel`·`useExhaustiveDependencies`)가 기본으로 켜진다. ESLint는 `eslint-plugin-react-hooks`를 `plugins`에 등록만 하면 켜지는 규칙이 없으므로 recommended 설정을 spread한다. 레벨은 Project Decisions **Hooks lint**에 적고, 위반을 suppress해 캐시를 고정하지 않는다.
- **메모이제이션에 의미를 기대지 않는다:** `useMemo`는 성능 최적화일 뿐 의미 보장이 아니어서 React가 특정 사유로 캐시를 버릴 수 있다(공식 문서: "performance optimization, not a semantic guarantee"). "한 번만 실행"이 필요하면 ref·서버 멱등성으로 보장한다.
- **Zustand는 selector가 첫 수단:** 필요한 조각만 구독하고, 객체·배열을 새로 만들어 반환하는 selector는 `useShallow`로 감싼다.

#### React Compiler (선택 — 기본 미사용)

켜면 컴파일러가 컴포넌트·훅을 자동 메모이제이션한다. 사용 여부와 사유는 Project Decisions **React Compiler** 슬롯에 적는다.

- **켠 프로젝트의 수동 메모이제이션:** 위 표의 수동 `useMemo`·`useCallback`·`memo`를 새로 쓰지 않는다. 컴파일러가 다루지 못하는 경우(컴파일을 포기한 컴포넌트, effect deps의 참조 동일성을 명시적으로 고정해야 하는 경우)에만 둔다.
- **빌드:** `next.config`의 `reactCompiler` + `babel-plugin-react-compiler`. Babel을 경유하므로 개발·빌드 컴파일 시간이 늘어난다. `compilationMode: 'annotation'`이면 `"use memo"` 지시어를 단 함수만 컴파일해 시범 적용할 수 있다.
- **컴파일 포기(bail-out) 검출:** Rules of React 위반이 있으면 컴파일러는 그 컴포넌트를 조용히 건너뛰므로 lint로 드러낸다. ESLint는 `eslint-plugin-react-hooks`의 compiler 규칙(`recommended-latest` preset), Biome은 `nursery/useReactCompiler`(v2.5.8+)다. Biome 규칙은 nursery(실험적, 동작이 바뀔 수 있음)라 CI 게이트로 쓰지 않는다 — Biome 단독 프로젝트에서 컴파일러를 켜면 bail-out 검출이 실험 규칙에만 기댄다는 점을 결정 사유에 함께 적는다.
- **도입 순서:** 메모이제이션 대상 코드·상호작용 화면이 적으면 이득이 작다. 켤 때는 일부 범위 시범 → 전체 순으로 넓힌다.

### 반복 입력 대응 (적용 대상일 때만)

먼저 `.claude/refs/interaction-integrity.md` **§1 적용 대상 판정**을 통과하는지 확인한다 — 통과하지 못하면 아래를 적용하지 않는다.
라우트 이동·모달 토글처럼 표시만 바꾸는 조작, I/O 없는 단발 조작은 대상이 아니다(단발 조작은 `disabled` 한 줄로 충분).

대상이면 §2 의미 분류에 따라 **필요한 것만** 적용한다.

| 조작 의미 | 적용 |
|---|---|
| 누적 (스테퍼·수량) | 이벤트 핸들러는 `useRef` 버퍼 또는 `setState(prev => …)` 함수형 갱신으로 다음 값을 계산한다. I/O만 debounce로 코얼레싱 |
| 최종값 (슬라이더·검색어) | state는 입력 즉시 반영하고, I/O는 debounce. 진행 중 요청은 `AbortController`로 취소하거나 요청 순번을 대조해 최신 응답만 반영 |
| 단발 (제출·결제) | 진행 중 플래그로 재진입 차단 + 서버 멱등성 키. 클라이언트 가드만으로는 부족하다 |

I/O를 코얼레싱하는 경우 공통으로 지킨다.

- 응답을 기다렸다 state를 반영하지 않는다 — 늦게 도착한 과거 응답이 더 새로운 입력을 덮어쓴다.
- 저장 실패 시 마지막 확정값으로 롤백하고 사용자에게 알린다(silent catch 금지 — Error Handling 절과 동일 규칙).
- 대기 중 unmount·라우트 이탈 시 `useEffect` cleanup에서 즉시 flush한다.

---

## Testing

- **Framework:** Vitest + @testing-library/react + happy-dom (서비스·DAL·동기 컴포넌트) / MSW (네트워크 mock) / Playwright (async Server Component·라우트 흐름·E2E)
- **async Server Component는 Vitest로 렌더 테스트하지 않는다** — Next.js 공식 Vitest 가이드가 미지원을 명시하고 E2E를 권장한다. 데이터 로직은 서비스·DAL 단위 테스트로, 화면은 Playwright로 나눈다
- `server-only` 패키지는 `react-server` 조건 밖에서 import되면 오류를 던진다(Vitest는 이 조건으로 해석하지 않는다) — 서버 계층을 Vitest로 테스트할 때는 test setup에서 `server-only`를 빈 모듈로 mock한다
- **위치:** 소스 파일과 같은 디렉토리 (colocated, `*.test.ts` / 컴포넌트는 `*.test.tsx`)
- **타입체크:** 테스트 실행(Vitest)은 타입 오류를 잡지 않는다 — 검증 단계에서 `tsc --noEmit`을 테스트와 별도로 돌린다
- **구조:** `describe(단위)` → `it(동작)` → `expect(결과)`
- Provider 의존 컴포넌트 테스트 시: 최소 mock, 실 Provider 우선
- shadcn/ui(Radix 기반) 컴포넌트 테스트 시 `ResizeObserver`/`matchMedia` 등 happy-dom 미구현 API를 test setup에서 mock 처리 (Pitfalls 참고)
- TanStack Query 사용 컴포넌트는 테스트마다 새 `QueryClient`를 주입해 캐시 격리
- **네트워크 mock:** 외부 API를 호출하는 서비스·클라이언트 컴포넌트·훅은 `fetch`·api 모듈을 함수 단위로 mock하지 않고 MSW로 네트워크 경계에서 가로챈다 — 실제 요청 경로(직렬화·헤더·에러 응답 처리)가 함께 검증된다. 핸들러는 S8 위치에 두고, `server.listen({ onUnhandledRequest: 'error' })`로 정의하지 않은 요청을 실패시키며, 테스트마다 `server.resetHandlers()`로 격리한다
- **실제 브라우저 컴포넌트 테스트(선택):** 레이아웃·`ResizeObserver`·실제 이벤트에 의존해 happy-dom 결과를 믿을 수 없는 컴포넌트는 Vitest Browser Mode(Playwright provider)로 돌릴 수 있다 — 도입 여부는 TRD §2.2 테스트 도구에서 정한다
- **E2E:** Playwright로 핵심 사용자 흐름을 실제 브라우저에서 검증한다 — 대상 흐름·실행 시점·게이트는 Project Decisions **Test/E2E**를 따른다. 단위·컴포넌트 테스트로 검증되는 분기를 E2E에서 반복하지 않는다
- **하이드레이션:** 서버 렌더 HTML이 보인 뒤 이벤트 리스너가 붙기 전에 조작하면 클릭이 무시되고 입력이 지워진다(Playwright 공식 Navigations › Hydration). 해법은 제품 코드에서 **하이드레이션이 끝날 때까지 상호작용 컨트롤을 비활성(disabled)으로 두는 것**이다 — 그러면 Playwright의 auto-wait(enabled 대기)가 자연히 기다린다. 테스트에 고정 대기(`waitForTimeout`)를 넣어 덮지 않는다. 하이드레이션 불일치 경고도 아래 런타임 오류로 실패 처리한다
- **E2E 런타임 오류:** 시나리오 중 `page.on('pageerror')`(미처리 예외)와 `page.on('console')`의 `error` 타입 메시지를 수집해, 기대값이 맞아도 실패로 처리한다 — 화면은 맞는데 콘솔에 오류가 쌓이는 회귀를 놓치지 않는다
- **성능 측정(선택):** lab 측정을 테스트에 넣을 때는 Project Decisions **Performance**의 수단을 따른다. 대상은 프로덕션 빌드이고(Performance "Web Vitals"), 반복 측정의 중앙값으로 판정한다(단일 측정 단언 금지). LCP는 확정 뒤(사용자 입력이나 페이지 숨김 이후) 값을 읽는다. INP는 상호작용을 재현하지 않으면 측정되지 않으므로 "측정 안 됨"으로 기록하고 통과로 처리하지 않는다. TBT는 INP를 대신하지 못한다. Lighthouse CI를 쓰면 반복 횟수(`numberOfRuns`)와 중앙값 집계를 지정한다 — 기본 집계(optimistic)는 가장 좋은 회차를 써서 회귀를 가린다
- **시각 회귀(선택):** UI 외형 변화를 기준 이미지와 비교하려면 Playwright 스크린샷 비교 또는 Chromatic류를 쓴다 — 도입 여부는 TRD §2.2에서 정하고, 기준 이미지는 검토 후에만 갱신한다(일괄 `--update` 금지)
- **Route Handler:** `route.ts`의 핸들러는 Web `Request`를 받아 `Response`를 반환하는 함수다 — 서버를 띄우지 않고 `new Request(url, init)`로 직접 호출해 상태 코드·본문·오류 형식(problem+json 등)을 검증한다. 도메인 규칙은 서비스·DAL 단위 테스트가 맡고, 핸들러 테스트는 입력 파싱·인가·오류 변환에 집중한다. `next/headers`의 `cookies()`·`headers()` 같은 요청 범위 API에 의존하는 핸들러는 직접 호출이 단위 러너에서 동작하는지 먼저 확인하고, 안 되면 요청 데이터를 `request` 인자에서 읽게 하거나 E2E로 넘긴다
- **접근성 자동검사:** axe는 실제 브라우저(Playwright)에서만 돌린다 — 주요 라우트마다 `new AxeBuilder({ page }).withTags([...]).analyze()`의 `violations`가 0건임을 단언한다. 태그는 TRD §2.1 접근성 보장의 WCAG 수준을 따른다(예: 2.1 AA → `wcag2a`·`wcag2aa`·`wcag21a`·`wcag21aa`). 모달·드롭다운처럼 열린 상태가 따로 있는 UI는 그 상태로 만든 뒤 스캔한다
- axe 자동검사는 일부 기준만 잡는다 — 키보드 조작·포커스 순서·스크린리더 낭독은 코드리뷰 체크리스트와 UI 셀프체크로 보완한다
- **커버리지:** 측정 방법·하한·게이트는 Project Decisions **Coverage**를 따른다. 수치는 바닥이지 목표가 아니다 — 하한을 채우려고 단언 없는 테스트를 쓰지 않으며, 커버됐다는 검증됐다가 아니다(devoks-sdlc 설치 시 test-quality-bar §10).

---

## Security & Reliability

### Error Handling

| 상황 | 처리 |
|------|------|
| Contract boundary | `*OrThrow` → `throw Error` with context message |
| 서비스·DAL | HTTP를 모르는 도메인 오류(코드)를 throw |
| Route Handler | 도메인 오류 → 표준 오류 응답(problem+json 등), 그 밖은 500 + 서버 로그 |
| Server Action | 도메인 오류 → 화면용 결과 객체(`{ ok: false, code }`), 예상 못 한 오류는 throw해 `error.tsx`로 |
| 클라이언트 fetch | 래퍼에서 공통 변환 → 호출자(TanStack Query)에서 catch/handle |
| I/O (DB, 파일) | try-catch + `console.error` + rethrow or explicit handle |
| Provider 초기화 | catch + `console.error` + rethrow |

**금지:**
- silent catch (빈 catch 블록)
- implicit fallback (에러 삼키고 기본값 반환)
- `typeof` 가드로 조용히 넘기기

→ `*OrThrow` 사용

### Logging

| 레벨 | 용도 |
|------|------|
| `console.error(msg, err)` | caught error — 모듈명 + 맥락 포함 |
| `console.warn(msg)` | fallback/degraded path |
| `createDebugger(namespace)` | 도메인별 디버그 (개발 전용) |

### Security

- API key, token, credential 하드코딩 금지
- Sensitive files 목록 참조 (CLAUDE.md → Sensitive Files)
- 인가는 DAL에서 리소스 단위로 — `proxy.ts`·레이아웃·클라이언트 검사는 UX용 낙관적 검사일 뿐이다(레이아웃은 내비게이션 때 다시 렌더되지 않을 수 있다)
- Server Action·Route Handler는 공개 엔드포인트로 취급 — 각자 인증·인가·입력 파싱
- 쿠키 인증을 쓰는 변경 Route Handler는 CSRF 방어를 둔다(예: 커스텀 헤더 필수 + Origin 검사, SameSite 쿠키). Server Action은 프레임워크가 Origin을 검사한다
- 인증이 걸린 Route Handler 응답에 `Cache-Control: public`을 주지 않는다 — CDN이 캐시하면 인증 검사 없이 다른 사람에게 응답된다
- 클라이언트 컴포넌트로 넘기는 props는 DTO만 — DB 행·세션 객체를 그대로 넘기지 않는다(선택적 2차 방어: React Taint API, `experimental.taint`)
- `dangerouslySetInnerHTML`은 sanitize(DOMPurify 등) 없이 금지, React 밖 DOM 직접 조작(innerHTML 대입 등)으로 이스케이프 우회 금지
- 사용자 입력이 `href`/`src`로 흐르면 URL 스킴 검증 (`javascript:`/`data:` 차단)
- 인증 토큰은 `localStorage`/`sessionStorage` 저장 금지 → HttpOnly+Secure+SameSite 쿠키
- 공개 prefix env(`NEXT_PUBLIC_`)에 시크릿 배치 금지, 프로덕션 소스맵 비공개
- lockfile 커밋 필수, 의존성 audit 정기 실행 (Critical/High 미해결 금지)
- `postMessage`는 targetOrigin 명시(`'*'` 금지) + 수신 origin 검증
- 업로드 파일(SVG·HTML 포함)은 앱 origin에서 인라인 렌더 금지, LLM 응답은 사용자 입력과 같은 등급으로 sanitize·스킴 검증
- 분석·세션 리플레이·에러 트래킹 payload에 PII 미포함
- 심화 기준·탐지 시그널: `.claude/refs/web-security.md`

---

## 구조 패턴 일괄 치환 (ast-grep)

동일 AST 패턴이 **N건** 있고 그걸 한 번에 바꿔야 할 때만 쓴다. 단건 심볼 편집은 Serena,
경로를 이미 아는 단순 확인은 내장 Read/Grep이 싸다. 이 스택의 언어 id: `tsx`(TS+JSX) · `ts` · `jsx`/`js`.

**기본은 애드혹 — 설정 파일이 필요 없다.**

```bash
# 조회
ast-grep run -p '<Menu $$$PROPS>$$$CHILDREN</Menu>' --lang tsx src/
# (deprecated 컴포넌트 API를 쓰는 지점 전수 조회)

# 치환 (-r 추가, --dry-run 으로 먼저 확인)
ast-grep run -p '<pattern>' -r '<rewrite>' --lang <lang> --dry-run <경로>
```

**영속 규칙(`sgconfig.yml` + `ruleDirs`)은 지금 넣을 규칙이 있을 때만 만든다.**
설정만 만들고 규칙을 비워두면 `ast-grep scan`이 영원히 0줄을 출력하며 아무도 이상을 눈치채지
못한다 — 설정 없는 상태보다 나쁘다.

만들 때는:

1. `ast-grep new project -y` — `sgconfig.yml` + `rules/` + `rule-tests/` + `utils/`를 만든다.
2. **`sgconfig.yml`의 절대경로를 상대경로로 반드시 교정한다** — 스캐폴드가 절대경로를 박아서
   팀 공유·CI에서 깨진다. `ruleDirs`·`utilDirs`는 경로 나열이지만 `testConfigs`는
   `- testDir: <경로>` **구조체**라 형식이 다르다:
   ```yaml
   ruleDirs:
     - rules
   testConfigs:
     - testDir: rule-tests
   utilDirs:
     - utils
   ```
3. `ast-grep new rule <id> -l <lang> -y`로 규칙과 테스트를 함께 만들고, `rule-tests/<id>-test.yml`의
   `valid:`/`invalid:` 인라인 샘플을 채운다.
4. **`ast-grep test`가 PASS하는 것을 스캐폴드 완료 판정으로 삼는다.**

4번이 중요하다 — `ast-grep test`는 **프로젝트 소스가 0개여도** 규칙의 정확성을 판정한다
(인라인 샘플로 검증하므로). 반대로 `ast-grep scan`은 소스가 없거나 패턴이 틀려도 똑같이 0줄을
출력해 둘을 구분할 수 없다. 규칙을 넣었는데 `scan`이 0건이면 **규칙이 죽었는지 우리 코드가
깨끗한지를 `test`로 먼저 가른다.**

monorepo면 저장소 루트가 아니라 실제 소스 패키지 루트에 두고, `ast-grep scan`·`test`도
**`sgconfig.yml`이 있는 그 디렉토리에서** 실행한다.

### 어떤 규칙을 쓸 수 있나

| 종류 | 필요한 전제 | 언제 쓸 수 있나 |
|------|------------|----------------|
| **스택 일반** — 프레임워크·라이브러리 deprecated API | 스택·버전 사실만 | 소스가 없어도 작성 가능 |
| **프로젝트 고유** — 자체 SSOT·컨벤션 위반 검출 | 그 SSOT가 실재하고 합의돼야 함 | 코드가 쌓인 뒤 |

프로젝트 고유 규칙을 SSOT가 확정되기 전에 넣으면 규칙이 곧 거짓이 된다 — 순서를 지킨다.

### 함정 (실측 확인)

| 증상 | 원인 | 대응 |
|------|------|------|
| 패턴이 조용히 0건 | `키: $V` 형태는 오브젝트 속성이 아니라 `labeled_statement`로 파싱된다 | `--debug-query=pattern`으로 파싱 형태를 먼저 확인하고, 속성 매칭은 `pattern.context` + `selector: pair`로 쓴다 |
| `scan`이 전부 안 돌고 에러 | 규칙 YAML **1개**만 깨져도 스캔 전체가 중단된다 | `context` 등 `:`가 들어가는 값은 **큰따옴표로 감싼다** |
| `.md` 같은 비코드 파일이 매치 | `--lang` 미지정 | `--lang`을 항상 명시한다 |
| CI에서 통과해버림 | `scan`은 `severity: error` 항목이 있을 때만 exit 1 | 게이트로 쓸 규칙은 `severity: error`로 둔다 |

`node_modules`·`dist`·빌드 산출물은 gitignore를 따라 자동 제외되므로 별도 ignore 설정은 불필요하다.

---

## Comment Rules

- **한국어** 사용, 자명한 코드에는 금지, 타겟 독자는 5년차 미드레벨 엔지니어
- 아래 3종은 독립 판단 — 한 대상이 여러 개 해당하면 나란히 작성(순서 무관)

### 프로젝트 기본 주석

- 재사용되는 공개 API로 파라미터·반환값 의미가 이름만으로 드러나지 않을 때
- 사이드이펙트가 있는 훅/유틸 (구독·타이머·이벤트 리스너 등록 등)
- 특정 조합·범위만 허용되는 상수/설정 객체
- Description은 필수, `@param`/`@returns`/`@throws`는 의미가 자명하지 않을 때만 추가
- TSDoc 문법을 쓴다 — 타입은 시그니처가 SSOT이므로 `@param {number}`처럼 주석에 타입을 다시 적지 않는다(중복은 drift가 된다)

```typescript
/**
 * 재고 수량이 재주문 임계값 이하인지 판단한다.
 * @param remainingQty - 현재 재고 수량
 * @param thresholdQty - 재주문 트리거 임계값
 * @returns 임계값 이하면 true
 * @throws remainingQty가 음수일 때
 */
function shouldReorderStock(remainingQty: number, thresholdQty: number): boolean {
    if (remainingQty < 0) throw new Error("remainingQty는 음수일 수 없습니다");
    return remainingQty <= thresholdQty;
}
```

### Rationale Comment

자명한 코드에는 주석을 달지 않는다. 이름만으로 의도가 드러나면 주석 대신 네이밍으로 해결한다.
**"왜"가 코드 문법만으로는 전혀 드러나지 않을 때만** 추가하며, 모든 변수·함수에 기계적으로 붙이지 않는다.

- **Workaround/Hack** — 외부 라이브러리·특정 브라우저·레거시 시스템의 버그·특이 동작 우회
- **Business Rule** — 코드만으로 유추 불가능한 도메인 규칙(오프라인 정책, 비직관적 제품 스펙 등)
- **Non-obvious Trade-off** — 가독성보다 성능·보안을 택한 경우 (비트 연산, 복잡한 정규식, 캐싱 레이어 등)
- `[WHY]`(필수)/`[CONTEXT]`/`[TRADE-OFF]` 태그로 1~2줄만, 무거운 템플릿 금지

```typescript
// [WHY] 외부 결제 SDK가 iOS Safari에서 blur 이벤트를 중복 발생시키는 버그 우회
// [CONTEXT] 오프라인 매장은 재고 음수를 허용하는 정책(온라인과 다른 룰)
// [TRADE-OFF] O(1) 조회를 위해 메모리 캐시 사용, 최대 10MB 제한
```

### Provider Header

- 적용 대상: Context/Provider 파일(`XxxContext.ts`/`XxxProvider.tsx`), Zustand store 파일(`*.store.ts`) 최상단, 항상 붙인다
- `Domain` — 이 컨텍스트/store가 담당하는 책임 경계 (SSOT 여부 등). 코드만으로는 알 수 없는
  아키텍처 정보가 있으면 그것을 적고, 없으면 책임 범위를 한 줄로 요약한다 (필수)
- `Contract` — Provider 배치 순서 등 코드로 드러나지 않는 전제조건 (선택)

```typescript
// Domain: Toolbar context SSOT boundary
// Contract: AuthProvider보다 하위에 위치해야 함 — 로그인 상태로 노출 항목을 계산하므로 순서가 바뀌면 툴바가 항상 비어 보임
export const ToolbarContext = createContext<ToolbarContextValue | null>(null);
export function useToolbarOrThrow(): ToolbarContextValue {
    const ctx = useContext(ToolbarContext);
    if (!ctx) throw new Error("useToolbar must be used within a ToolbarProvider");
    return ctx;
}
```

---

## Pitfalls

| 실수 | 결과 | 방지 |
|------|------|------|
| Provider 순서 변경 | 하위 훅 undefined | `Providers.tsx` 순서 = 의존관계 SSOT |
| 페이지·Action·Route Handler가 DB 클라이언트를 직접 import | 리소스 인가가 진입점마다 흩어져 하나가 빠지면 IDOR | 진입점 → 서비스 → DAL 단방향, lint import 제한으로 강제 |
| Server Component가 자기 앱의 Route Handler를 `fetch` | 빌드 시 서버가 없어 정적 렌더 실패, 런타임 HTTP 왕복 추가 | 서비스/DAL을 직접 호출 |
| `proxy.ts`에서 DB 조회·최종 인가 | 모든 라우트(prefetch 포함)마다 실행돼 느려지고, 우회 경로가 생기면 보호가 사라짐 | proxy는 쿠키 기반 낙관적 검사만, 인가는 DAL |
| `cache()`로 감싼 세션 조회가 Action·Route Handler에서도 한 번만 돈다고 가정 | render pass 밖이라 호출마다 실행 — 비용·일관성 가정이 깨짐 | 요청 단위 메모이제이션을 가정하지 않는다 |
| 모듈 전역 Zustand `create()`에 사용자별 데이터 | 서버에서 요청 간 상태 공유 → 다른 사용자 데이터 노출 | `createStore` 팩토리 + Provider로 요청별 인스턴스 |
| 서버 전용 모듈에 `server-only` 누락 | 클라이언트 번들에 서버 코드·비밀 경로가 섞여도 빌드가 통과 | 서버 계층 파일 첫 줄에 `import "server-only"` |
| async Server Component를 Vitest로 렌더 테스트 | 미지원으로 실패하거나 의미 없는 통과 | 서비스·DAL 단위 테스트 + Playwright E2E |
| `fetch<Dto>()` 제네릭을 런타임 보장으로 오해 | 서버 응답 형태가 바뀌어도 컴파일은 통과, 런타임에 `undefined` 접근 | 치명 응답은 zod로 파싱, 타입은 `z.infer`로 얻음 |
| `as`·`!`로 타입 오류 침묵 | 컴파일러가 잡던 버그가 런타임으로 이동 | `*OrThrow`·타입 가드·zod로 좁힘 |
| typescript-eslint `stylistic`을 켜고 `consistent-type-definitions` 옵션을 두지 않음 | 규칙 기본값 `interface`가 적용돼 이 convention(`type` 통일)과 정반대로 강제됨 | `['error', 'type']`을 명시해 덮는다(TypeScript 절) |
| 병합용 `interface`를 끄지 않은 채 Biome unsafe fix(`biome lint --write --unsafe`) 일괄 실행 | 병합 선언이 `type`으로 바뀌어 `Duplicate identifier` 컴파일 에러(실측, Biome 2.6.11). ESLint fixer는 `declare global` 안 선언을 고치지 않는다 | 병합 선언에 끄는 주석을 먼저 단 뒤 일괄 수정, 수정 후 `tsc --noEmit` |
| `useForm<T>` 단일 제네릭 + `.default()` 스키마 | `zodResolver` 입력/출력 타입 충돌 | 제네릭 생략 또는 input/context/output 3개 명시 |
| 파생 가능한 값을 state로 중복 보관 | 동기화 drift, stale UI | 렌더 중 계산으로 유지한다(계산 비용이 측정되면 그때 `useMemo` — Performance "메모이제이션") |
| `useMemo`·`useCallback`·`memo`를 습관적으로 추가 | deps 관리 비용·가독성 저하. 안정화되지 않은 props 때문에 `memo`가 무력하고, DOM 핸들러의 `useCallback`은 효과가 없다 | Performance "메모이제이션" 표의 쓰는 경우에 해당할 때만 추가 |
| 서버 응답을 Zustand store에 그대로 복제 | TanStack Query 캐시와 store가 따로 놀아 stale drift | 서버 상태는 TanStack Query만 SSOT로 사용 |
| shadcn/ui(Radix) 컴포넌트를 happy-dom에서 그대로 테스트 | `ResizeObserver is not defined` 등으로 실패 | test setup에서 `ResizeObserver`/`matchMedia` mock 등록 |
| Vitest(happy-dom)에서 axe-core 실행 | `TypeError: Cannot set property isConnected ... which has only a getter`로 실패(happy-dom#978 미해결). jsdom으로 바꿔도 레이아웃이 없어 `color-contrast`는 판정 불가 | axe는 Playwright(실제 브라우저)에서만 실행 |
| 기존 코드베이스에 axe 게이트를 처음부터 "위반 0건"으로 켬 | 누적 위반이 한꺼번에 터져 CI가 막히고 결국 게이트를 끄게 됨 | 기존 위반은 화면별 기준선(허용 rule id 목록)으로 고정하고 신규 위반만 실패 처리, 손대는 화면부터 기준선을 줄인다 |
| Biome과 ESLint(또는 Oxlint)를 함께 켬 | 같은 위반 중복 보고, 포맷 규칙 충돌로 저장할 때마다 diff 발생 | lint/format 도구는 Project Decisions에서 고른 하나만 설치·실행 |
| Tailwind v4 토큰을 `tailwind.config.js`와 `@theme` 양쪽에 중복 정의 | 토큰 drift | v4는 `@theme` CSS 블록이 SSOT, config 파일에 재정의 금지 |
| 라우트 segment config(`export const maxDuration`·`revalidate`·`runtime` 등)에 import한 상수나 식(`60 * 10`)을 씀 | 빌드가 정적 분석으로 값을 읽지 못해 설정이 무시되거나 오류("must be statically analyzable") | 숫자·문자열 리터럴로 쓰고, 코드의 공유 상수(예: 전체 데드라인 예산)와 같은 값인지는 테스트로 고정 |
| 테스트 전용 라우트를 프로덕션 빌드에 노출 | 예기치 못한 진입점 노출 | 라우트 가드 또는 빌드 분기로 제외 |
| Contract 위반 시 `typeof` 가드로 조용히 처리 | 에러 은폐 | `*OrThrow` 헬퍼 사용 |
| 반복 트리거 조작에서 입력마다 즉시 저장/요청 | 저사양 기기에서 I/O 큐 적체 → 터치 반응 지연 | state는 즉시 반영, I/O는 debounce로 코얼레싱 |
| 이벤트 핸들러가 클로저에 캡처된 state로 다음 값 계산 | 이벤트가 한 배치로 몰릴 때 갱신 유실(N번 눌러도 1번 반영) | 이벤트 경로는 `useRef` 버퍼 또는 함수형 갱신에서 읽는다. **ref는 "이벤트 경로의 누적 원천", state는 그 파생 렌더값 — 단방향(ref → state)일 때만 허용한다. 양방향으로 동기화하면 위의 "파생 가능한 값을 state로 중복 보관"에 해당한다** |

---

## Project Decisions

아래는 preset 주입 후 반드시 프로젝트 실정에 맞게 채운다.

- **Lint/Format:** [Biome 단독 / ESLint + Prettier 중 택1 — 고른 이유("Lint/Format 선택" 기준) 한 줄]
- **React Compiler:** [미사용 / 사용(annotation 시범 / 전체) — 사유 한 줄. 사용 시 bail-out 검출 수단(ESLint `react-hooks` compiler 규칙 / Biome `nursery/useReactCompiler`) — 기준: Performance "React Compiler"]
- **Hooks lint:** [예: `rules-of-hooks`(Biome `useHookAtTopLevel`) error · `exhaustive-deps`(Biome `useExhaustiveDependencies`) 최소 warn / compiler 계열 규칙(ESLint `recommended-latest`) 사용 여부·레벨 / 기존 위반이 있는 규칙은 기준선 고정 후 신규 위반만 실패 — 기준: Performance "메모이제이션"]
- **Server Architecture:** [TRD §3.1 경로. 예: 진입점 → 서비스 → DAL → 인프라, 진입점별 데이터 접근 표는 위 "Server Architecture" 그대로 / 달리 정한 행과 이유]
- **API 규약:** [Route Handler 경로·버전, 요청/응답 스키마 규칙(예: 요청 strict·응답 strip), 오류 형식(예: problem+json), 인증 방식(쿠키/토큰)과 CSRF 방어]
- **State SSOT:** [예: 요청별 store 팩토리는 `src/features/<domain>/*.store.ts`, Provider 순서는 `src/app/Providers.tsx`]
- **API 응답 검증 수준:** [예: 결제·권한 응답만 zod 파싱, 나머지는 DTO 타입만]
- **tsconfig 추가 엄격도:** [예: `strict` + `noUncheckedIndexedAccess` / `exactOptionalPropertyTypes` 여부]
- **Design System SSOT:** [예: `components/ui/`(shadcn/ui) + `@theme` 토큰]
- **접근성 기준·게이트:** [예: WCAG 2.1 AA — 신규 화면은 axe 위반 0건 / 기존 화면은 기준선 고정 후 신규 위반만 실패. TRD §2.1 접근성 보장과 일치시킨다]
- **Complexity Gate:** [예: Biome `noExcessiveLinesPerFunction`(maxLines 100)·`noExcessiveCognitiveComplexity`(15)·`useMaxParams`(4)·`noParameterAssign` 모두 error / 기존 코드는 기준선 고정 후 신규 위반만 실패 — 기준: Coding Style "Complexity Gate"]
- **Test/E2E:** [도구는 TRD §2.2를 따른다(다르면 이유) / E2E 대상 흐름(예: 로그인·결제 등 핵심 흐름 N개 + async Server Component 화면) / 실행 시점(예: 단위는 PR마다, E2E는 PR 또는 배포 전) / 게이트(예: 단위 실패 시 머지 차단·E2E는 배포 차단 / 미강제 — 사유). 접근성 게이트는 위 "접근성 기준·게이트"]
- **Coverage:** [측정(예: `vitest run --coverage`, v8 provider, 브랜치 지표 확인 — async Server Component는 Vitest 범위 밖이라 E2E가 맡고 수치에 포함하지 않는다) / 지표는 브랜치 우선 / 하한(기본 권장 — 출발점이며 팀이 바꿀 수 있다): 신규·변경 코드의 브랜치 75%, 핵심 도메인 로직(금액·권한·파서·상태 전이)은 90%, 그 아래 60% 미만은 게이트 대상이 아니라 리뷰 사유 / 정하지 않으면(템플릿 그대로면) `미확정` / ※ 도구 임계값은 대개 전체·glob·파일 단위라 신규·변경 코드(diff) 기준은 diff 커버리지 도구나 CI의 patch 지표가 필요하다 — 없으면 기준선 고정·`perFile` 등으로 근사하고 한계를 적는다 / 기존 코드는 도입 시점 기준선을 고정하고 새로 떨어뜨리는 변경만 실패 / 제외 대상(생성 코드·타입 선언·테스트 헬퍼) / 게이트 위치(PR 차단 또는 리포트만) — 기준: devoks-sdlc 설치 시 test-quality-bar §10]
- **Performance:** [측정 대상 라우트(예: 랜딩·상세 등 N개) / 목표(PRD NFR-n·TRD §6 참조 — 없으면 `미확정`) / field 계측(예: `useReportWebVitals` → 분석 도구 / 미도입) / lab 측정(예: Playwright 반복 측정·Lighthouse CI / 미도입) / 게이트(기본: 리포트만 — 차단은 반복 측정의 편차를 확인한 뒤 opt-in). field 값을 라우트별로 나누려면 클라이언트 내비게이션 뒤 지표가 어느 URL에 귀속되는지 먼저 확인한다(web-vitals 기본은 하드 내비게이션 단위, soft navigation 보고는 옵트인·브라우저 지원 필요). 템플릿을 고치지 않았으면 `미확정`으로 읽는다 — 기준: Performance "Web Vitals"]
- **Sensitive Files:** [예: `.env*`, `*.pem`]
- **Code Navigation:** [adopted: <채택 도구 쉼표 목록 — 기본은 `rg, ast-grep`. 실측으로 이득이 확인된 도구만 추가: `lsp:<서버 바이너리>`(예: `lsp:typescript-language-server`)·`codegraph`·`serena`> / measured: <YYYY-MM-DD 또는 미실측> / 근거: <도입한 작업 유형과 실측 요약 한 줄, 미도입이면 사유>. 항목은 ` / `(앞뒤 공백 포함)로 구분한다 — 목록 안의 경로형 토큰(`lsp:/opt/bin/x`)은 공백 없는 `/`를 써도 된다 — SessionStart 훅이 `adopted:` 값을 읽어 채택 도구만 점검한다. 템플릿을 고치지 않았으면 `미확정`으로 읽는다(= rg·ast-grep만) — 기준: `.claude/refs/code-navigation.md`]
  - 가이드(강제 아님 — 환경에서 쓸 수 있는 다른 도구를 판단해 쓰는 것은 막지 않는다): 이름·문자열 전수 조사는 rg, 호출 인자·멀티라인 구조 검사와 같은 패턴 N건 치환은 ast-grep을 먼저 고려한다. 경로를 알면 Read.
  - 쓸 수 있는 상태(설치·초기화됨)라면 LSP(리네임·삭제 영향 범위·호출자 추적)·CodeGraph(다중 파일·다중 홉 호출 관계)·Serena(심볼 단위 편집)를 고려한다. 초기화 안 된 도구는 빈 결과를 주므로 쓰지 않고, 빈 결과는 "없다"고 결론내기 전에 rg로 교차 확인한다.
  - [채택한 도구마다 실측으로 이득이 확인된 작업 한 줄 — 예: `lsp`는 리네임·삭제 영향 범위·호출자 추적에만, 문자열·목 참조는 rg로 교차 확인. 채택 도구가 없으면 이 줄을 삭제]

**구조 슬롯 (S1~S8)** — 판정 기준은 `.claude/rules/agent-principles.md` [Structure]·DRY. setup에서 코드베이스 실측(기존 프로젝트)이나 아래 예시(신규 프로젝트)로 제안·확인해 채운다. 정하지 못한 슬롯은 `미확정`으로 두면 에이전트는 기준만 적용하고 구조를 지어내지 않는다.

- **S1 Directory Policy:** [분할 방식(feature-first / layer-first / route-first / 혼합) + 최상위 디렉터리 맵(역할 + 두지 않는 것). 예: `src/app/`(라우트 진입점만 — DB 접근 없음) · `src/features/<domain>/`(UI + 얇은 Server Action) · `src/data/<domain>/`(서비스·DAL, `server-only`) · `src/lib/server/`(서버 인프라) · `src/lib/client/`(클라이언트 인프라) · `src/lib/`(공용 순수 유틸)]
- **S2 Module Segment:** [역할 표기(파일 접미사 / 하위 디렉터리 / 이름만) + 세그먼트 목록 + 역할 디렉터리 전환 기준. 예: 서버 계층 `<domain>.service.ts`·`<domain>.dal.ts` / 기능 모듈 `<domain>.actions.ts`·`<domain>.schema.ts`·`<domain>.utils.ts`·`<domain>.types.ts`·`<domain>.constants.ts`·`<domain>.styles.ts`·`<Name>.tsx`·`use<Name>.ts` / 역할 디렉터리 `components/`·`hooks/`·`utils/`·`types/`·`constants/`·`styles/` / 전환 기준은 Coding Style "모듈 내부 구성" 기본값(컴포넌트·훅 3개 이상 · 세그먼트 2개 분할 또는 500줄 초과 · 모듈 루트 8개 초과) 또는 조정값과 이유]
- **S3 Shared Placement:** [배치 단계별 실제 경로 — 이 순서가 기존 자산 탐색 순서. 라우트 전용은 `app/**/_components`. 예: 모듈 `src/features/<domain>/` → 앱 범용 `src/components/`·`src/lib/`(실행 환경별 `lib/server`·`lib/client`) → 앱 도메인 `src/data/<domain>/` → 워크스페이스 `packages/<name>`(멀티 패키지일 때만)]
- **S4 Public API:** [모듈 공개면 + 강제 수단. 예: 패키지 루트 `index.ts`만 / 모듈별 `index.ts` / barrel 없이 파일 직접 import. 강제 예: Biome `performance.noBarrelFile`·`performance.noReExportAll`을 켜고 허용할 공개면 경로만 `overrides`로 끈다]
- **S5 Dependency Direction:** [허용 방향 + 강제 도구. 예: `app` → `features` → `data` → `lib/server`, `app`·`features` ↛ DB 클라이언트, `lib` ↛ `data`·`features`·`app`, `lib/client` ↔ `lib/server` 금지 — Biome `noRestrictedImports` overrides + `noImportCycles`, `server-only`·`client-only` 마커]
- **S6 Promotion:** [`기본`(agent-principles DRY) 또는 다르게 정한 기준과 이유]
- **S7 Shared Catalog:** [공용 자산을 찾는 장치. 예: Storybook / 개발용 컴포넌트 확인 화면 / 없음]
- **S8 Test-only Code:** [테스트 전용 픽스처·헬퍼 위치. 예: `src/test/`(앱) · 패키지는 `exports`의 `./testing` subpath로만 노출하고 main entry에서 import 금지]
