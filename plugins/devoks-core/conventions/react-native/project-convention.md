# Project Convention — React Native Preset

이 문서는 **React Native 프로젝트용 preset**입니다. bracket 선택형 메뉴가 아니라, 한 가지로 결정된 예시 스택과 실제 코드/테이블로 구성되어 있습니다.
최초 주입 후에는 아래 예시 스택·코드를 프로젝트의 실제 선택으로 즉시 교체하세요. 본문 코드 예시의 경로·디렉터리명은 설명용입니다 — 실제 위치와 이름은 Project Decisions 구조 슬롯(S1~S8)을 따르고, 예시와 슬롯이 다르면 슬롯이 우선합니다. 슬롯이 `미확정`이면 예시 경로를 근거로 구조를 만들지 않습니다.

---

## Stack

- **Runtime:** Expo SDK 55 (managed workflow), React Native 0.83, React 19.2
- **Architecture:** New Architecture 고정 — SDK 55부터 Legacy Architecture 옵트아웃 자체가 제거됨 (`newArchEnabled` 플래그 없음)
- **Bundler:** Metro (Expo 번들, 별도 버전 선택 불필요)
- **Language:** TypeScript
- **Navigation:** Expo Router v6 (내부적으로 React Navigation 기반, file-based routing)
- **State:** Zustand v5 (persist가 필요하면 MMKV 기반 storage adapter 사용, `AsyncStorage` 직접 사용 지양)
- **Server State / Data Fetching:** TanStack Query v5
- **Styling:** NativeWind v4 (Tailwind CSS v3.4 문법 기반) + 공용 디자인 토큰
- **Animation:** Reanimated v4 + `react-native-worklets` (New Architecture 필수 — SDK 55 기준 항상 충족)
- **Lint/Format:** Biome 단독(format + lint) 기본 / ESLint(`eslint-config-expo`) + Prettier 대안 — 둘 중 하나만 쓴다(아래 "Lint/Format 선택")
- **Test:** Jest + React Native Testing Library (단위·컴포넌트) / MSW (네트워크 mock) / Maestro 또는 Detox (E2E — TRD §2.2에서 선택)

### Lint/Format 선택 (Biome / ESLint)

lint 도구는 하나만 둔다. 둘을 겹치면 같은 위반이 중복 보고되고 설정·포맷 규칙이 두 벌이 된다.

| | Biome 단독 (기본) | ESLint + Prettier (대안) |
|---|---|---|
| 구성 | 도구 1개·설정 1파일(`biome.json`)로 format·lint·import 정렬 | `npx expo lint`가 `eslint-config-expo` 기반 설정 생성(Expo 공식 경로) + Prettier |
| RN·스택 규칙 | `linter.domains`로 `reactNative`(`<Text>` 밖 raw text·deep import 등)·`react`·`tanstackQuery`·`test` | `eslint-config-expo`(react·react-hooks·import·`expo/*`) |
| Expo 전용 규칙 | 없음 — env 접근은 아래 보완으로 막는다 | `expo/no-dynamic-env-var`·`expo/no-env-var-destructuring`·`expo/use-dom-exports` |
| 타입 인식 규칙 | `types` 도메인(자체 추론, 일부 nursery) — 범위가 좁다 | typescript-eslint type-aware 규칙 추가 가능 |

- **ESLint를 고르는 경우:** 기존 ESLint 설정·사내 공유 config가 있다 / Expo 문서·템플릿 흐름(`npx expo lint`)을 그대로 따른다 / 타입 인식 규칙을 CI 게이트로 쓴다.
- **그 외 greenfield는 Biome.** 단 Biome에는 Expo env 규칙이 없으므로 `process.env.EXPO_PUBLIC_*` 동적 접근(`process.env[key]`)·구조분해를 ast-grep 영속 규칙(아래 "구조 패턴 일괄 치환")이나 코드리뷰 체크 항목으로 막는다(Pitfalls 참고).
- **비동기 버그 클래스는 도구와 무관하게 게이트로 닫는다:** 미처리 Promise(`no-floating-promises`)와 Promise를 잘못 쓰는 위치(`no-misused-promises`) 검출을 CI에 둔다. ESLint는 typescript-eslint type-aware 규칙을 쓴다. Biome는 `nursery/noFloatingPromises`·`nursery/noMisusedPromises`(`types` 도메인, v2.0~)이며 nursery라 동작이 바뀔 수 있어 게이트로 올릴 때 Biome 버전을 고정한다. 어느 쪽도 쓸 수 없으면 그 갭을 Project Decisions Lint/Format에 적고 코드리뷰로 보완한다.
- Oxlint(`oxlint-config-universe` 포함)는 보조 linter로 두지 않는다 — 위 두 선택지 모두 단독으로 이 스택을 커버하고, `oxlint-config-universe`는 Expo 내부 프로젝트용 공유 config이며 `expo/*` 규칙도 없다.
- 선택 결과는 아래 Project Decisions에 적고, 고르지 않은 쪽 서술은 프로젝트 convention에서 지운다.

---

## Coding Style

### Naming

| 대상 | 규칙 | 예시 |
|------|------|------|
| 화면 파일 | PascalCase + `Screen` suffix | `ProductListScreen.tsx` |
| 컴포넌트 파일 | PascalCase.tsx | `ItemCard.tsx`, `SafeModal.tsx` |
| 훅 파일 | camelCase.ts, `useXxx` | `useAppStateOrThrow.ts` |
| store 파일 | camelCase + `.store.ts` | `cart.store.ts` |
| query 파일 | camelCase + `.query.ts` | `product.query.ts` |
| 유틸·상수·타입·스타일 파일 | camelCase + 역할 접미사(세그먼트 표기, S2) | `cart.utils.ts`, `item.constants.ts`, `cart.types.ts` |
| 플랫폼 전용 파일 | RN 표준 suffix | `Header.ios.tsx`, `Header.android.tsx` |
| 상수 | UPPER_SNAKE_CASE | `ZINDEX.HEADER`, `ITEM_STATUS.CREATE` |
| Private 헬퍼 | # + prefix (class 내부) | `#requireBooleanOrThrow` |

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

- **프레임워크 단위는 파일당 1개:** 화면·컴포넌트·커스텀 훅은 파일당 공개 1개. 그 컴포넌트만 쓰는 하위 컴포넌트는 같은 파일에 export 없이 둔다.
- **그 밖의 코드는 세그먼트 파일로 묶는다:** 같은 데이터 소스·규칙·변경 이유를 공유하는 함수는 모듈의 세그먼트 파일 하나에 둔다(예: `product.query.ts`·`cart.store.ts`). 함수마다 파일을 만들지 않는다. 세그먼트 표기와 목록은 S2.
- **플랫폼 경계:** `*.ios.tsx`·`*.android.tsx` 플랫폼 분기 파일은 파일 단위로 갈리므로 단일 함수 파일을 허용하는 사유다.
- **라우트 디렉터리:** `app/`(Expo Router)에는 라우트 파일만 두고, 화면 구현·훅·store는 S1의 기능 모듈에 둔다.
- **barrel(`index.ts`):** re-export 파일은 순환 import의 통로가 되기 쉽다. 둘 위치는 S4에서 정하고, 모듈 안에서 자기 `index.ts`를 import하지 않는다. 순환 검출 규칙(Biome `noImportCycles` / ESLint `import/no-cycle`)은 S5에 적는다.
- **테스트·픽스처:** 테스트는 세그먼트 파일 단위로 colocated. 테스트 전용 픽스처·헬퍼는 운영 소스 디렉터리 밖(S8)에 두고 공개 API로 내보내지 않는다.

#### 모듈 내부 구성 (`features/<domain>/`)

모듈은 평평하게 시작하고, 커지면 **역할 단위**로 하위 디렉터리를 만든다. 역할 어휘(아래 표의 이름)는 S2에 미리 고정하되, 디렉터리는 전환 신호를 넘은 역할만 만든다 — 빈 디렉터리나 파일 1개짜리 디렉터리를 미리 만들지 않는다. 판정은 응집(함께 바뀌는 파일 묶음)이 우선이고 수치는 보조 신호다. 수치는 기본값이며 프로젝트는 S2에서 조정한다.

| 역할 | 평평할 때 | 디렉터리일 때 | 디렉터리 전환 신호 |
|------|----------|--------------|-------------------|
| 화면 | `<Name>Screen.tsx` | `screens/` | 같은 역할 파일 3개 이상 |
| 컴포넌트 | `<Name>.tsx` | `components/` | 같은 역할 파일 3개 이상 |
| 훅 | `use<Name>.ts` | `hooks/` | 같은 역할 파일 3개 이상 |
| 순수 함수 | `<domain>.utils.ts` | `utils/` | 변경 이유가 다른 파일 2개 이상으로 나뉘거나 500줄(Code Size target) 초과 |
| 타입 | `<domain>.types.ts` | `types/` | 위와 같음 |
| 상수 | `<domain>.constants.ts` | `constants/` | 위와 같음 |
| 스타일 | `<domain>.styles.ts` | `styles/` | 위와 같음 |

- **모듈 루트 상한:** 모듈 루트(`features/<domain>/` 바로 아래) 파일이 8개를 넘으면 파일이 가장 많은 역할부터 디렉터리로 옮긴다.
- **역할 단위로 통째 이동:** 디렉터리가 된 역할은 그 역할 파일을 전부 옮긴다 — 루트와 디렉터리에 섞어 두지 않는다. 디렉터리 안 파일은 담은 규칙 이름으로 짓는다(`utils/pricing.ts` — `helpers.ts`·`common.ts` 금지).
- **데이터 세그먼트는 단일 파일:** query·store 세그먼트는 디렉터리로 옮기지 않고, Code Size 한도에 걸릴 때만 같은 이름의 디렉터리로 나눈다.
- **역할 디렉터리 다음은 하위 기능 분할:** 역할 디렉터리 안 파일이 서로 다른 변경 이유의 묶음(예: 결제 흐름 / 요약 표시)으로 갈리면 역할 디렉터리를 더 쪼개지 않고 하위 기능 디렉터리(`features/cart/checkout/`)로 나누거나 독립 feature로 승격한다. 하위 기능 안에도 같은 규칙을 적용한다.
- **타입 배치:** 한 파일만 쓰는 타입은 그 파일 안에, 모듈 안 여러 파일이 공유하는 타입만 `<domain>.types.ts`에 둔다. 스키마에서 파생되는 타입은 스키마 파일의 추론 타입을 쓴다(중복 선언 금지).
- **스타일:** 기본은 컴포넌트 안 NativeWind `className`이다. `<domain>.styles.ts`에는 모듈 안 여러 컴포넌트가 공유하는 Reanimated 애니메이션 상수·스타일 정의만 둔다.

### Import Order

```typescript
// src/features/cart/CartScreen.tsx — 경로는 S1·S3 예시 기준

// 1. React / React Native / 외부 라이브러리
import { useEffect, useMemo, useState } from "react";
import { View, Text } from "react-native";
import { useRouter } from "expo-router";

// 2. 유틸 / 상수 (앱 범용 → 모듈)
import { createDebugger } from "../../shared/lib/debug.utils";
import { ZINDEX } from "../../shared/lib/zIndex.constants";
import { ITEM_QUANTITY_RULE } from "./item.constants";

// 3. 스토어 / 쿼리 / 타입
import { useCartStore } from "./cart.store";
import { useProductQuery } from "./product.query";
import type { Item } from "./item.types";

// 4. 컴포넌트 / 스타일
import ItemCard from "./components/ItemCard";
```

### Constants

```typescript
export const ITEM_QUANTITY_RULE = Object.freeze({
    key: "itemQuantity",
    min: 0,
    max: 999,
    precision: 0,
    defaultValue: 1,
});
```

- 매직 넘버/문자열 금지 → named constant 추출, 파일 상단에 `Object.freeze()`로 선언

### TypeScript

- `tsconfig`는 `expo/tsconfig.base`를 extends하고 `strict: true`를 켠다 — 이 base에는 `strict`가 없어(`expo` 55.0.32 패키지 확인) 켜지 않으면 엄격 검사가 꺼진 채 시작한다. 신규 프로젝트는 `noUncheckedIndexedAccess`도 켠다(인덱스 접근 결과에 `undefined` 포함).
- **`any` 금지** — 형태를 모르는 외부 값(네이티브 브리지 결과·deeplink param·storage decode)은 `unknown`으로 받고 `*OrThrow` 검증이나 타입 가드로 좁힌다. 불가피한 `any`는 `// [WHY]` 주석과 함께 그 줄에만 둔다.
- **타입 단언(`as`)·non-null 단언(`!`)은 계약 경계 밖에서 쓰지 않는다** — 컴파일러를 침묵시킬 뿐 런타임 보장이 없다. 대신 `*OrThrow` 헬퍼로 좁힌다. 예외: `as const`, 테스트 fixture.
- 타입 전용 import는 `import type`으로 분리한다.
- 함수 반환 타입은 추론에 맡기되, **공개 API(모듈 export되는 query·store·유틸 함수)는 반환 타입을 명시**해 계약을 고정한다.
- **플랫폼 분리 파일(`*.ios.ts(x)`·`*.android.ts(x)`)이 있으면 플랫폼별로 타입체크한다.** 없으면 기본 `tsc --noEmit` 하나로 충분하다.
  - 이유: Metro는 번들할 때 플랫폼 파일을 고르지만 타입체크는 하지 않고, `tsc`는 `moduleSuffixes`가 없으면 플랫폼 suffix를 모른다(`expo/tsconfig.base`에도 없다). 그래서 기본 `tsc` 한 번으로는 `foo.ts`와 `foo.android.ts`의 export 시그니처가 달라도 통과하고, 플랫폼 파일만 있으면 `TS2307 Cannot find module`이 난다(실측, TypeScript 5).
  - 설정: `tsconfig.json`에 `"moduleSuffixes": [".ios", ".native", ""]`를 둔다(에디터도 이 설정을 쓴다). 이를 extends한 `tsconfig.android.json`에서 `[".android", ".native", ""]`로 덮는다.
  - 실행: 검증 단계에서 `tsc --noEmit`과 `tsc --noEmit -p tsconfig.android.json`을 둘 다 돌린다.
- **객체 형태도 `type`으로 선언한다** — Props·state·DTO·도메인 모델 모두 `type`이고, 확장은 `&`로 한다. 선언 방식이 하나라 "객체냐 유니온이냐"를 매번 판단하지 않고, 형태가 나중에 유니온으로 바뀌어도 선언을 갈아엎지 않으며, 스키마·쿼리 응답에서 파생한 타입과도 섞이지 않는다. 또 `type`은 `Record<string, unknown>` 같은 인덱스 시그니처 타입에 대입되지만 `interface`는 암묵적 인덱스 시그니처가 없어 대입되지 않는다(제네릭 유틸에서 걸린다).
- **`interface`는 선언 병합이 필요한 곳에만 쓴다** — `declare global`·`declare module '<라이브러리>'` 보강(라이브러리가 확장 지점으로 내보낸 interface에 필드를 더할 때 — 예: 테마·i18n 리소스 타입). `type`은 같은 이름으로 다시 선언할 수 없어 병합이 안 된다. 두 lint 규칙 모두 이 선언도 보고하므로(`declare global` 안 포함 — 실측) 선언 바로 윗줄에서만 사유와 함께 끈다: `// biome-ignore lint/style/useConsistentTypeDefinitions: <사유>` / `// eslint-disable-next-line @typescript-eslint/consistent-type-definitions -- <사유>`.
- **깊은 `&` 체인이 타입체크를 실제로 느리게 할 때만** 그 타입을 `interface ... extends`로 바꾸고 `// [WHY]`를 남긴다(TypeScript 성능 가이드: interface 사이의 타입 관계는 캐시되지만 교차 타입은 전체 단위로는 캐시되지 않는다). 측정 없이 미리 바꾸지 않는다.
- **lint로 강제한다** — ESLint(`eslint-config-expo`)는 `'@typescript-eslint/consistent-type-definitions': ['error', 'type']`을 명시한다(typescript-eslint `stylistic` 설정을 함께 켜면 그 설정이 이 규칙을 기본값 `interface`로 켜므로, 명시하지 않으면 정반대로 강제된다). Biome은 `linter.rules.style.useConsistentTypeDefinitions`를 `{ "level": "error", "options": { "style": "type" } }`로 켠다(recommended에 포함되지 않아 직접 켜야 하며, 자동 수정은 unsafe fix다).

---

## Core Rules

- Functional component와 hook 중심으로 구현한다.
- `Platform.OS` 분기와 `.ios.*`/`.android.*` 파일 분리는 꼭 필요한 경우에만 사용하고, 분기 이유를 Rationale Comment로 남긴다.
- 네이티브 모듈/권한/딥링크/foreground-background 전환처럼 플랫폼 경계가 있는 로직은 화면 코드와 분리한다.
- Bridge 호출 실패는 silent ignore 하지 않고 사용자 영향 범위를 명시적으로 처리한다.
- 서버 상태(TanStack Query)와 로컬 UI 상태(Zustand)를 섞지 않는다 — 서버 응답을 store에 복제 저장하지 않는다.

---

## Component Pattern

### Navigation (Expo Router)

- 라우트는 `app/` 디렉토리 구조 자체가 SSOT — 별도 라우트 정의 파일을 두지 않는다.
- 화면 간 이동은 `useRouter()`/`<Link>`를 사용하고, 문자열 경로를 컴포넌트 곳곳에 하드코딩하지 않고 라우트 상수 모듈로 모은다.

### Store (Zustand)

```typescript
// cart.store.ts
export const useCartStore = create<CartState>((set, get) => ({
    items: [],
    addItem: (item) => set((state) => ({ items: [...state.items, item] })),
    removeItem: (id) => set((state) => ({ items: state.items.filter((i) => i.id !== id) })),
}));
```

- store는 도메인별로 분리한다 (`cart.store.ts`, `auth.store.ts`).
- selector 단위로 구독해 불필요한 re-render를 막는다.
- persist가 필요한 store는 `zustand/middleware`의 `persist` + MMKV 기반 `StateStorage` adapter를 사용한다 (`AsyncStorage`는 비동기·저성능이라 지양).
- 앱 전역 환경값(테마, locale 등)처럼 provider 경계가 필요한 것만 Context로 두고, 나머지는 store로 관리한다.

---

## UI & UX

- NativeWind `className`으로 spacing/color/typography를 표현하고, 디자인 토큰은 Tailwind 설정(v3.4 문법)에 둔다 — 하드코딩 금지.
- Reanimated `useAnimatedStyle`이 반환하는 애니메이션 스타일은 NativeWind `className`과 직접 병합할 수 없다 — 정적/조건부 스타일은 NativeWind, 애니메이션 값은 `style` prop으로 분리한다 (Pitfalls 참고).
- 터치 영역, safe area (`SafeAreaView`/`useSafeAreaInsets`), keyboard avoidance, loading/error/empty state 처리를 기본 고려사항으로 둔다.
- 기기 크기·platform별 미세 차이는 토큰/유틸/컴포넌트 추상화로 흡수한다.
- animation은 사용자 경험상 필요한 경우에만 Reanimated로 넣고, 성능 비용이 큰 레이아웃 thrash를 피한다.

---

## Design Pattern

### Model Class / Value Object

```typescript
export default class Item {
    #name: string;
    constructor({ name, sku, price }: ItemInput) {
        this.name = Item.#validateText(name, "name");
        this.validate();
    }
    static #validateText(value: string, field: string): string { /* ... */ }
    static from(payload: unknown): Item { return new Item(payload as ItemInput); }
    toJSON(): ItemPayload { this.validate(); return { ... }; }
}
```

- API payload, local storage snapshot, native bridge payload처럼 검증 경계가 있으면 model class/value object를 둔다.
- `from()` factory + `validate()` invariant check + `toJSON()` serializer 패턴을 기본으로 한다.
- 단순 화면 전용 UI state까지 class로 만들 필요는 없다.

### `*OrThrow` Contract Pattern

- permission result, deeplink param, storage decode, native bridge result는 `require*OrThrow` / `assert*OrThrow`류 검증으로 Fail Fast 처리한다.
- 잘못된 payload를 조용히 무시하지 않는다.
- correctness-critical flow(결제, 인증)와 degraded flow(추천, 배너)를 분리한다.

---

## State, Data Flow, Device Integration

### Data Fetching (TanStack Query)

- 서버 상태는 TanStack Query의 `useQuery`/`useMutation`으로만 다루고, `query/` 아래 도메인별 모듈로 분리한다.
- 웹과 달리 RN에는 `window` focus/online 이벤트가 없다 — `focusManager`는 `AppState`, `onlineManager`는 `@react-native-community/netinfo`(또는 `expo-network`)로 수동 연결해야 자동 refetch가 동작한다.

```typescript
// query/queryClientSetup.ts
focusManager.setEventListener((handleFocus) => {
    const subscription = AppState.addEventListener("change", (state) => handleFocus(state === "active"));
    return () => subscription.remove();
});
onlineManager.setEventListener((setOnline) =>
    NetInfo.addEventListener((state) => setOnline(!!state.isConnected)),
);
```

### State / Device Integration

- 앱 lifecycle(`AppState`), network reachability, permission status, deep link state는 명시적으로 관리한다.
- 네이티브 API 사용 시 iOS/Android 계약 차이를 문서화한다.
- background task, push notification, storage sync는 실패 범위를 core flow와 분리한다.

---

## Performance

- `FlatList`/`SectionList` 사용 시 `keyExtractor`, `renderItem` 안정성, memoization 필요 여부를 점검한다.
- 큰 이미지는 lazy loading / caching 전략을 검토한다.
- 불필요한 re-render를 피하도록 store selector, `useCallback`, `useMemo` 분리를 검토한다.
- JS thread를 막는 무거운 연산은 분리하거나 배치 처리한다.
- Reanimated 애니메이션은 worklet(UI thread) 안에서 실행되도록 작성하고, JS thread로 값을 넘길 때만 `runOnJS`를 사용한다.

### 반복 입력 대응 (적용 대상일 때만)

먼저 `.claude/refs/interaction-integrity.md` **§1 적용 대상 판정**을 통과하는지 확인한다 — 통과하지 못하면 아래를 적용하지 않는다.
화면 전환·모달 토글처럼 표시만 바꾸는 조작, I/O 없는 단발 조작은 대상이 아니다(단발 조작은 `disabled` 한 줄로 충분).

대상이면 §2 의미 분류에 따라 **필요한 것만** 적용한다.

| 조작 의미 | 적용 |
|---|---|
| 누적 (스테퍼·수량) | 이벤트 핸들러는 `useRef` 버퍼 또는 `setState(prev => …)` 함수형 갱신으로 다음 값을 계산한다. I/O만 debounce로 코얼레싱 |
| 최종값 (슬라이더·검색어) | state는 입력 즉시 반영하고, I/O는 debounce. 진행 중 요청은 `AbortController`로 취소하거나 요청 순번을 대조해 최신 응답만 반영 |
| 단발 (제출·결제) | 진행 중 플래그로 재진입 차단 + 서버 멱등성 키. 클라이언트 가드만으로는 부족하다 |

I/O를 코얼레싱하는 경우 공통으로 지킨다.

- 응답을 기다렸다 state를 반영하지 않는다 — 늦게 도착한 과거 응답이 더 새로운 입력을 덮어쓴다.
- 저장 실패 시 마지막 확정값으로 롤백하고 사용자에게 알린다(silent catch 금지).
- 대기 중인 저장은 `useEffect` cleanup(화면 해제·네비게이션 이탈)과 **`AppState`의 background 전환**에서 즉시 flush한다 — 모바일은 앱이 백그라운드로 내려가며 대기분이 통째로 유실될 수 있어 웹보다 경계가 하나 더 많다.

---

## Testing

- **Framework:** Jest + React Native Testing Library
- **위치:** 소스 파일과 같은 디렉토리 (colocated, `*.test.tsx`)
- **구조:** `describe(단위)` → `it(동작)` → `expect(결과)`
- hook, store, permission flow, navigation guard, offline/online 전환 같은 모바일 특화 시나리오를 포함한다.
- TanStack Query 사용 컴포넌트는 테스트마다 새 `QueryClient`를 주입해 캐시 격리
- 네이티브 모듈 mock은 최소화하되, 플랫폼 경계 contract는 테스트로 드러낸다.
- **네트워크 mock:** API를 호출하는 화면·훅은 api 모듈을 함수 단위로 mock하지 않고 MSW(`msw/node`)로 네트워크 경계에서 가로챈다. 정의하지 않은 요청은 `onUnhandledRequest: 'error'`로 실패시키고, 테스트마다 `server.resetHandlers()`로 격리한다
- **E2E:** 실제 앱 바이너리(시뮬레이터·에뮬레이터·기기)에서 핵심 사용자 흐름을 검증한다. 도구는 TRD §2.2에서 고른다 — Maestro(YAML 흐름, Expo 빌드에 별도 네이티브 설정 없이 붙음)가 기본 제안이고, 애니메이션·네트워크·브리지 동기화(gray-box)가 필요하면 Detox. 대상 흐름·실행 시점·게이트는 Project Decisions **Test/E2E**를 따른다
- **타입체크:** Jest 실행은 타입 오류를 잡지 않는다 — 검증 단계에서 `tsc --noEmit`을 테스트와 별도로 돌린다. 플랫폼 분리 파일이 있으면 플랫폼별 설정도 돌린다(Coding Style "TypeScript").
- **시간·비동기:** 타이머·재시도·디바운스는 fake timer로 결정적으로 만든다. 화면 이탈(unmount) 뒤 도착하는 응답, 늦게 도착한 과거 응답이 최신 입력을 덮는 순서 역전은 테스트 케이스로 드러낸다(test-quality-bar §6).
- **E2E 런타임 오류:** 시나리오 중 미처리 JS 예외, LogBox error(빨간 화면), 네이티브 크래시를 기대값이 맞아도 실패로 처리한다. 도구가 직접 수집하지 못하면 앱·기기 로그를 흐름 끝에서 대조하는 단계를 두며, 수집 방법은 도구별로 TRD §2.2에서 확정한다.
- **접근성:** 요소는 `getByRole`·접근 가능한 이름(`accessibilityLabel`)으로 찾아 테스트가 접근성 정보를 함께 검증하게 한다. 이것은 일부만 잡는다 — 스크린리더(VoiceOver·TalkBack) 낭독과 포커스 순서는 자동 검사 대상이 아니므로 FRD §9에서 `사람 확인`으로 둔다.
- 실제 기기/시뮬레이터 검증이 필요한 항목은 PR 설명에 명시한다. 에이전트가 직접 실행할 수 없는 영역(실기기·네이티브 동작)은 "사람 확인 필요" 목록으로 남기고 "검증됨"으로 쓰지 않는다.
- **커버리지:** 측정 방법·하한·게이트는 Project Decisions **Coverage**를 따른다. 수치는 바닥이지 목표가 아니다 — 하한을 채우려고 단언 없는 테스트를 쓰지 않으며, 커버됐다는 검증됐다가 아니다(devoks-sdlc 설치 시 test-quality-bar §10).

---

## Security & Reliability

- token, secure storage(`expo-secure-store`/Keychain), deep link, webview boundary를 우선 점검한다.
- 권한 요청은 필요한 시점에만 수행하고, 거부 시 fallback UI를 명시한다.
- 민감 데이터는 `AsyncStorage`/평문 MMKV 같은 비보안 저장소에 임의 저장하지 않는다.
- crash를 삼키지 말고, 사용자 영향/재시도 정책을 분리한다.

---

## 구조 패턴 일괄 치환 (ast-grep)

동일 AST 패턴이 **N건** 있고 그걸 한 번에 바꿔야 할 때만 쓴다. 단건 심볼 편집은 Serena,
경로를 이미 아는 단순 확인은 내장 Read/Grep이 싸다. 이 스택의 언어 id: `tsx`(TS+JSX) · `ts`.

**기본은 애드혹 — 설정 파일이 필요 없다.**

```bash
# 조회
ast-grep run -p 'StyleSheet.create($OBJ)' --lang tsx src/
# (스타일 정의 지점 전수 조회(토큰 전환 등 일괄 치환 대상 식별))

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

### 프로젝트 기본 주석
- 재사용 hook/store/util, side effect helper, 제한된 config 객체만 주석을 단다.
- Description 1줄 + 필요한 경우 `@param`, `@returns`, `@throws`를 사용한다.
- 자명한 component render code에는 주석을 남발하지 않는다.

```typescript
/**
 * 재고 수량이 재주문 임계값 이하인지 판단한다.
 * @param remainingQty - 현재 재고 수량
 * @param thresholdQty - 재주문 트리거 임계값
 * @throws {Error} remainingQty가 음수일 때
 */
function shouldReorderStock(remainingQty: number, thresholdQty: number): boolean {
    if (remainingQty < 0) throw new Error("remainingQty는 음수일 수 없습니다");
    return remainingQty <= thresholdQty;
}
```

### Rationale Comment
- 플랫폼 분기, native workaround, device-specific business rule에만 남긴다.

```typescript
// [WHY] Android 13 이하에서 알림 권한 요청 시점이 다르므로 OS 버전별 분기 필요
// [CONTEXT] iOS는 최초 실행 시, Android 13+는 알림 발생 시점에 요청하는 정책
```

### Provider Header
- Context/Provider, store provider, environment provider 파일에는 boundary header를 둔다.

```typescript
// Domain: Cart store SSOT boundary
// Contract: AuthProvider보다 하위에 위치해야 함 — 로그인 상태로 항목을 필터링하므로 순서가 바뀌면 장바구니가 항상 비어 보임
export const useCartStore = create<CartState>(...);
```

---

## Pitfalls

| 실수 | 결과 | 방지 |
|------|------|------|
| 플랫폼 분기를 화면 곳곳에 흩뿌림 | 유지보수 악화 | bridge/service 경계로 격리 |
| `process.env['EXPO_PUBLIC_X']`·`const { EXPO_PUBLIC_X } = process.env`로 env 접근 | 빌드 시 인라인되지 않아 런타임에 `undefined` | `process.env.EXPO_PUBLIC_X` 점 표기로만 정적 참조. Biome이면 ast-grep 규칙·리뷰로, ESLint면 `expo/no-dynamic-env-var`·`expo/no-env-var-destructuring`로 막는다 |
| Biome과 ESLint(또는 Oxlint)를 함께 켬 | 같은 위반 중복 보고, 포맷 규칙 충돌로 저장할 때마다 diff 발생 | lint/format 도구는 Project Decisions에서 고른 하나만 설치·실행 |
| typescript-eslint `stylistic`을 켜고 `consistent-type-definitions` 옵션을 두지 않음 | 규칙 기본값 `interface`가 적용돼 이 convention(`type` 통일)과 정반대로 강제됨 | `['error', 'type']`을 명시해 덮는다(TypeScript 절) |
| 병합용 `interface`를 끄지 않은 채 Biome unsafe fix(`biome lint --write --unsafe`) 일괄 실행 | 병합 선언이 `type`으로 바뀌어 `Duplicate identifier` 컴파일 에러(실측, Biome 2.6.11). ESLint fixer는 `declare global` 안 선언을 고치지 않는다 | 병합 선언에 끄는 주석을 먼저 단 뒤 일괄 수정, 수정 후 `tsc --noEmit` |
| permission/deeplink payload를 느슨하게 처리 | 재현 어려운 런타임 오류 | `*OrThrow` 검증 |
| 플랫폼 분리 파일이 있는데 기본 `tsc` 한 번만 실행 | `foo.android.ts`의 시그니처가 `foo.ts`와 달라도 통과해 Android 빌드에서만 런타임 오류(Metro는 타입체크 안 함) | `moduleSuffixes` 플랫폼별 설정으로 `tsc`를 각각 실행(Coding Style "TypeScript") |
| `AsyncStorage`에 민감 데이터 저장 | 보안 취약점 | secure storage SSOT 준수 |
| Zustand store에 서버 응답을 그대로 복제 저장 | TanStack Query 캐시와 이중 관리, drift | 서버 상태는 TanStack Query만 SSOT |
| Reanimated `useAnimatedStyle` 결과를 NativeWind `className`과 병합 시도 | 스타일 미적용/워크릿 오류 | 애니메이션 값은 `style` prop, 정적 스타일은 `className`으로 분리 |
| TanStack Query에서 RN의 focus/online 이벤트 미연결 | 앱 포그라운드 복귀 시 자동 refetch 안 됨 | `focusManager`/`onlineManager`를 `AppState`/`NetInfo`로 수동 연결 |
| `FlatList` 최적화 미흡 | 스크롤 성능 저하 | `keyExtractor`/memoization/render 분리 |
| store/provider 순서 문서화 누락 | 특정 상태가 항상 비정상 | Provider Header + active convention 명시 |
| 반복 트리거 조작에서 입력마다 즉시 저장/요청 | 저사양 기기에서 I/O 큐 적체 → 터치 반응 지연 | state는 즉시 반영, I/O는 debounce로 코얼레싱 |
| 이벤트 핸들러가 클로저에 캡처된 state로 다음 값 계산 | 이벤트가 한 배치로 몰릴 때 갱신 유실(N번 눌러도 1번 반영) | 이벤트 경로는 `useRef` 버퍼 또는 함수형 갱신에서 읽는다. **ref는 "이벤트 경로의 누적 원천", state는 그 파생 렌더값 — 단방향(ref → state)일 때만 허용** |
| 대기 중인 debounce 저장을 백그라운드 전환에서 flush하지 않음 | 앱이 내려가며 마지막 입력 유실 | `AppState` background 전환에서 즉시 flush |

---

## Project Decisions

아래는 preset 주입 후 반드시 프로젝트 실정에 맞게 채운다.

- **Navigation SSOT:** [예: `app/` (Expo Router file-based routing)]
- **Typed Routes:** [Expo Router typed routes — 사용 / 미사용(사유). Expo 문서상 beta라 기본값으로 강제하지 않는다]
  - 켜는 법: `app.json`의 `experiments.typedRoutes: true` → `npx expo customize tsconfig.json`.
  - 생성 파일: `expo-env.d.ts`는 git 무시 대상이고 지우거나 고치지 않는다.
  - CI: 타입은 Expo CLI(`npx expo start`)가 생성하므로 CI 타입체크 전에 `npx expo customize tsconfig.json`으로 생성한다(Expo 문서 안내).
- **Lint/Format:** [Biome 단독 / ESLint(`eslint-config-expo`) + Prettier 중 택1 — 고른 이유("Lint/Format 선택" 기준) 한 줄. Biome이면 env 접근 보완 방식(ast-grep 규칙/리뷰)도 적는다]
- **State SSOT:** [예: `src/store/`]
- **Data Fetching SSOT:** [예: `src/query/`]
- **Native Modules:** [예: `android/app/...`, `ios/...`]
- **Design Guideline SSOT:** [예: `docs/DESIGN.md`, NativeWind 토큰 설정]
- **Complexity Gate:** [예: Biome `noExcessiveLinesPerFunction`(maxLines 100)·`noExcessiveCognitiveComplexity`(15)·`useMaxParams`(4)·`noParameterAssign` 모두 error / 기존 코드는 기준선 고정 후 신규 위반만 실패 — 기준: Coding Style "Complexity Gate"]
- **Test/E2E:** [도구는 TRD §2.2를 따른다(다르면 이유) — E2E: Maestro / Detox / 미도입 / E2E 대상 흐름(예: 온보딩·로그인 등 핵심 흐름 N개)과 실행 환경(시뮬레이터·에뮬레이터·실기기·클라우드) / 실행 시점(예: 단위는 PR마다, E2E는 릴리스 빌드 전) / 게이트(예: 단위 실패 시 머지 차단 / 미강제 — 사유)]
- **Coverage:** [측정(예: `jest --coverage`, 브랜치 지표 확인 — 네이티브 모듈 경계는 수치에 잡히지 않으므로 E2E·사람 확인이 맡는다) / 지표는 브랜치 우선 / 하한(기본 권장 — 출발점이며 팀이 바꿀 수 있다): 신규·변경 코드의 브랜치 75%, 핵심 도메인 로직(금액·권한·파서·상태 전이)은 90%, 그 아래 60% 미만은 게이트 대상이 아니라 리뷰 사유 / 정하지 않으면(템플릿 그대로면) `미확정` / ※ 도구 임계값은 대개 전체·glob·파일 단위라 신규·변경 코드(diff) 기준은 diff 커버리지 도구나 CI의 patch 지표가 필요하다 — 없으면 기준선 고정·`perFile` 등으로 근사하고 한계를 적는다 / 기존 코드는 도입 시점 기준선을 고정하고 새로 떨어뜨리는 변경만 실패 / 제외 대상(생성 코드·타입 선언·테스트 헬퍼) / 게이트 위치(PR 차단 또는 리포트만) — 기준: devoks-sdlc 설치 시 test-quality-bar §10]
- **Sensitive Files:** [예: `.env*`, `GoogleService-Info.plist`, `google-services.json`]
- **Code Navigation:** [adopted: <채택 도구 쉼표 목록 — 기본은 `rg, ast-grep`. 실측으로 이득이 확인된 도구만 추가: `lsp:<서버 바이너리>`(예: `lsp:typescript-language-server`)·`codegraph`·`serena`> / measured: <YYYY-MM-DD 또는 미실측> / 근거: <도입한 작업 유형과 실측 요약 한 줄, 미도입이면 사유>. 항목은 ` / `(앞뒤 공백 포함)로 구분한다 — 목록 안의 경로형 토큰(`lsp:/opt/bin/x`)은 공백 없는 `/`를 써도 된다 — SessionStart 훅이 `adopted:` 값을 읽어 채택 도구만 점검한다. 템플릿을 고치지 않았으면 `미확정`으로 읽는다(= rg·ast-grep만) — 기준: `.claude/refs/code-navigation.md`]
  - 가이드(강제 아님 — 환경에서 쓸 수 있는 다른 도구를 판단해 쓰는 것은 막지 않는다): 이름·문자열 전수 조사는 rg, 호출 인자·멀티라인 구조 검사와 같은 패턴 N건 치환은 ast-grep을 먼저 고려한다. 경로를 알면 Read.
  - 쓸 수 있는 상태(설치·초기화됨)라면 LSP(리네임·삭제 영향 범위·호출자 추적)·CodeGraph(다중 파일·다중 홉 호출 관계)·Serena(심볼 단위 편집)를 고려한다. 초기화 안 된 도구는 빈 결과를 주므로 쓰지 않고, 빈 결과는 "없다"고 결론내기 전에 rg로 교차 확인한다.
  - [채택한 도구마다 실측으로 이득이 확인된 작업 한 줄 — 예: `lsp`는 리네임·삭제 영향 범위·호출자 추적에만, 문자열·목 참조는 rg로 교차 확인. 채택 도구가 없으면 이 줄을 삭제]

**구조 슬롯 (S1~S8)** — 판정 기준은 `.claude/rules/agent-principles.md` [Structure]·DRY. setup에서 코드베이스 실측(기존 프로젝트)이나 아래 예시(신규 프로젝트)로 제안·확인해 채운다. 정하지 못한 슬롯은 `미확정`으로 두면 에이전트는 기준만 적용하고 구조를 지어내지 않는다.

- **S1 Directory Policy:** [분할 방식(feature-first / layer-first / 혼합) + 최상위 디렉터리 맵. 예: `app/`(라우트) · `src/features/<domain>/` · `src/shared/`]
- **S2 Module Segment:** [역할 표기(파일 접미사 / 하위 디렉터리 / 이름만) + 세그먼트 목록 + 역할 디렉터리 전환 기준. 예: 세그먼트 `<domain>.query.ts`·`<domain>.store.ts`·`<domain>.utils.ts`·`<domain>.types.ts`·`<domain>.constants.ts`·`<domain>.styles.ts`·`<Name>Screen.tsx`·`<Name>.tsx`·`use<Name>.ts` / 역할 디렉터리 `screens/`·`components/`·`hooks/`·`utils/`·`types/`·`constants/`·`styles/` / 전환 기준은 Coding Style "모듈 내부 구성" 기본값(화면·컴포넌트·훅 3개 이상 · 세그먼트 2개 분할 또는 500줄 초과 · 모듈 루트 8개 초과) 또는 조정값과 이유]
- **S3 Shared Placement:** [배치 단계별 실제 경로 — 이 순서가 기존 자산 탐색 순서. 예: 모듈 `src/features/<domain>/` → 앱 범용 `src/shared/ui`·`src/shared/lib` → 앱 도메인 `src/entities/<domain>/` → 워크스페이스 `packages/shared`(멀티 패키지일 때만)]
- **S4 Public API:** [모듈 공개면. 예: 패키지 루트 `index.ts`만 / 모듈별 `index.ts` / barrel 없이 파일 직접 import]
- **S5 Dependency Direction:** [허용 방향 + 강제 도구. 예: shared → features → app, features 간 import 금지, 순환 검출 lint 규칙 활성화]
- **S6 Promotion:** [`기본`(agent-principles DRY) 또는 다르게 정한 기준과 이유]
- **S7 Shared Catalog:** [공용 자산을 찾는 장치. 예: Storybook / 개발용 컴포넌트 확인 화면 / 없음]
- **S8 Test-only Code:** [테스트 전용 픽스처·헬퍼 위치. 예: `src/test/`]
