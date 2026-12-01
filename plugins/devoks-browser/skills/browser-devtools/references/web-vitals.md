# Web Vitals 진단 (LCP·CLS·INP)

> **진단 전용이다.** 이 절차는 "왜 느린가"의 원인 후보를 찾는다. 합격·불합격 판정이나 회귀 방지는 하지 않는다 —
> 공식 판정은 실사용자(field) 75백분위이고(web.dev "Web Vitals"), 1회성 확인은 다음 변경에서 다시 깨져도 잡지 못한다.
> 회귀를 지키려면 FRD 검증 방법 `테스트 코드`(lab 예산 E2E)나 `출시 후 계측`(field)으로 잡는다 — 기준은 대상 프로젝트
> convention Performance "Web Vitals"와 Project Decisions **Performance**.

## 0. 전제 — 프로덕션 빌드

- dev 서버 수치는 개발 오버헤드(온디맨드 컴파일·HMR)가 섞여 진단 근거로 쓰지 않는다. Next.js는 `next build` 후 `next start`로 측정하라고 안내한다(Next.js production checklist).
- 프로덕션 빌드 서버가 떠 있지 않으면 **임의로 기동하지 않는다** — 빌드·실행 명령과 포트는 대상 프로젝트 `.claude/CLAUDE.md` Commands를 확인해 사용자에게 제안하고 확인을 받는다. dev 서버로만 진행하기로 했으면 리포트 맨 위에 "dev 서버 측정 — 수치 신뢰 불가, 원인 후보만 참고"를 적는다.

## 1. 로드 지표 (LCP·CLS)

1. `navigate_page`로 **§0에서 확인한 프로덕션 서버 URL**에 먼저 이동한다(SKILL.md의 기본 앱 URL은 dev 서버다 — 프로덕션 서버는 포트가 다르다). `performance_start_trace`의 `reload`나 `autoStop`(둘 다 기본 `true`) 중 하나라도 `true`면 trace는 현재 페이지를 대상으로 하므로 이동이 먼저다.
2. (선택) 조건 고정 — `emulate`로 `cpuThrottlingRate`·`networkConditions`·`viewport`(모바일이면 `<w>x<h>x<dpr>,mobile,touch`)를 **한 번의 호출에 모두** 준다(호출마다 이전 설정을 통째로 바꾼다). 적용한 조건은 리포트에 직접 적는다. MCP의 throttling이 DevTools UI보다 약하게 걸리고 trace 메타데이터에 "none"으로 기록됐다는 보고가 있었다(chrome-devtools-mcp issue #1955 — closed, 사용 중인 버전에서 재확인 필요). 그래서 throttling을 건 값도 절대값 비교에 쓰지 않는다.
3. `performance_start_trace` — `{ "pageId": <id>, "reload": true, "autoStop": true, "ignoreCache": true }`(콜드 로드 기준. 재방문을 보려면 `ignoreCache` 생략).
4. 결과의 LCP·CLS lab 값과 "Available insight sets"를 확인하고, 원인을 볼 insight만 `performance_analyze_insight`로 연다 — `insightSetId`는 결과 목록에 있는 id만 쓴다(예: `insightName`: `LCPBreakdown`, `DocumentLatency`).
5. 비교는 같은 조건끼리만 한다. 한 번 측정한 값을 다른 조건·다른 날의 값과 나란히 놓지 않는다.

## 2. 상호작용 지표 (INP)

- 페이지 로드만 기록한 trace에는 상호작용이 없어 INP가 나오지 않는다.
- 원인을 보려면 `performance_start_trace`를 `{ "pageId": <id>, "reload": false, "autoStop": false }`로 시작 → 문제 조작을 `click`·`fill`로 재현 → `performance_stop_trace`.
- 결과에 INP가 없으면 **"측정 안 됨"**으로 적는다. lab 대리지표 TBT가 좋아도 INP가 좋다는 뜻이 아니다(web.dev "TBT").

## 3. 마무리

- `emulate`를 `pageId`만 넣어 다시 호출해 에뮬레이션을 해제한다(다른 작업이 throttling 상태로 이어지지 않게). 단 `extraHttpHeaders`는 재호출로 초기화되지 않는다 — 이 절차는 쓰지 않지만, 설정했다면 빈 문자열로 따로 지운다.
- trace 파일(`filePath`)은 사용자가 원할 때만 저장한다. 저장하면 작업공간 캡처 경로를 쓰고 저장소 루트에 두지 않는다.

## 주의

| 항목 | 내용 |
|------|------|
| `lighthouse_audit` | 접근성·SEO·best practices만 본다. **성능은 제외**되므로 성능 진단에 쓰지 않는다(도구 설명) |
| CrUX 조회 | 성능 도구는 trace URL을 Google CrUX API로 보내 field 데이터를 붙일 수 있다(서버 플래그 `--no-performance-crux`로 끔). `localhost`는 field 데이터가 없다. 사내·스테이징 URL을 외부로 보내도 되는지 불확실하면 사용자에게 먼저 확인한다 |
| field 데이터가 비어 있음 | CrUX에 해당 URL 데이터가 없으면 비어 온다. "field 문제 없음"이 아니라 "field 데이터 없음"이다 |
| 브라우저 환경 | attach한 Chrome의 확장 프로그램·캐시·다른 탭이 수치에 영향을 준다. 디버그 전용 프로필(`--user-data-dir`)로 실행된 Chrome을 쓴다 |

## 리포트 형식

```md
## Web Vitals 진단 — <URL>
- 조건: <프로덕션 빌드 | dev 서버(신뢰 불가)> · CPU <n>x · 네트워크 <프로필|없음> · viewport <값> · 캐시 <cold|warm>
- lab 값: LCP <ms> · CLS <값> · INP <ms | 측정 안 됨>
- field(CrUX): <값 | 데이터 없음 | 조회 안 함>
- 원인 후보: <insight 이름 — 근거 한 줄> …
- 다음 조치: <원인별 수정 방향 — convention Performance "Web Vitals" 규칙 참조>
- 판정 아님: 이 값은 진단용 lab 1회 측정이다
```
