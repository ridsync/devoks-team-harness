---
doc_type: plan
id: PLAN-<feature-slug>
title: <기능 이름> 작업 계획
status: draft        # draft | approved | in-progress | done
frd: ./FRD.md
updated: <YYYY-MM-DD>
base_commit:        # 첫 Task 착수 시 자동 기록 — 이 PLAN 이전의 마지막 커밋(리뷰 범위 시작점)
issue:              # 선택 — 연결 GitHub 이슈 URL 또는 번호 (없으면 생략)
---

# Plan — <기능 이름>

> `FRD.md`의 요구사항을 실행 가능한 Task로 분해.
> 규칙: 단일·검증가능·증분적 / 파일 경로 명시 / 의존성 없으면 `[P]` / `traces`로 역추적 / 테스트 먼저.
> (Coverage Matrix는 생략하고, 각 Task의 `traces`로 대체 — 검증법은 `references/traceability.md`)

## 1. Approach
- **요약:** <구현 방식 1~2문장>
- **GitHub PR:** <1개 (기본) | N개 — `<나누는 이유>` (아래에 `- [ ] PR 1: 커밋 1~2 (<내용>)` 형식으로 나열) | 나중에 — `<브랜치>`에 커밋, `<시점>`에 `<대상 브랜치>`로 병합. 기준: `references/task-pr-splitting.md`>
- **`size: L` 잔존 사유:** <`L` Task가 남았을 때만 작성. **스펙 닫힘 축**(관심사가 얽혔지만 각각의 스펙은 확정됨)인지 **판단 축**(설계 변경·인터페이스 파급으로 판단이 필요)인지 밝힌다 — 실행 라우팅이 이 기록으로 위임/직접을 가른다(`references/task-delegation.md`). `L`이 없으면 이 줄을 삭제한다>

## 2. Resource Check (착수 전)
> FRD §6에서 가져옴. 미완료 시 시작 금지.
- [ ] 참고 코드 접근 (`<훅/유틸>`)
- [ ] 외부 워크플로 문서 확인 (`<doc>`)
- [ ] 시안 export / 세팅 키 확인

## 3. Tasks
> 형식: `- [ ] TASK-ID [P?] 설명 — size: <S|M|L> — test: <required|skip|e2e> — file: <경로> — traces: <REQ/AC/CTR/EDGE>`
> `traces`에 `DSN-xxx`(설계 결정)도 인용 가능 — 참조용이며 커버리지 누락 0 강제 대상은 아니다(`references/traceability.md`).
> `### 커밋 N` = 함께 커밋할 Task 모음. 제목은 커밋 메시지 초안이고, "PR"은 GitHub PR만 뜻한다.
> `[P]` = 선행 Task에 의존하지 않아 병렬 착수 가능. 상태 추적: `references/progress-tracking.md`
> `size` = 실행 라우팅 신호(S 직접 / M 위임 / L 분해 재검토) — 부여 기준: `references/task-pr-splitting.md`, 라우팅: `references/task-delegation.md`. `S`는 판단이 개입하지 않는 초소형(`test: skip`)만 — 경계선이면 `M`.
> `test` = 테스트 필요 여부(required 기본값 / skip / e2e — 신규 E2E만 쓰는 별도 Task, `test-writer` 위임) — 부여 기준: `references/task-pr-splitting.md`. `code-implementer`는 사용자 확인 없이 이 마커를 그대로 따른다.

### 커밋 1 — <타입>: <커밋 메시지 초안>
- [ ] `TASK-001` 공유 타입/상수 정의 — size: S — test: skip — file: `<경로>` — traces: CTR-001
- [ ] `TASK-002` [P] 계산 로직 훅/유틸 — size: M — test: required — file: `<경로>` — traces: CTR-001, REQ-001
- [ ] `TASK-003` 화면/라우트 + 상태 처리 — size: M — test: required — file: `<경로>` — traces: REQ-001, AC-001-1
- [ ] `TASK-004` 결과/조건부 렌더링 — size: M — test: required — file: `<경로>` — traces: AC-001-2

<!-- 메시지 한 줄로 설명되지 않거나 따로 되돌려야 할 때만 커밋 2 이상을 추가한다 — 기준: `references/task-pr-splitting.md` 「커밋 단위 기준」.
### 커밋 2 — <타입>: <커밋 메시지 초안>
- [ ] `TASK-010` <...> — size: M — test: required — file: `<경로>` — traces: REQ-002
- [ ] `TASK-011` 에러/재시도 처리 — size: M — test: required — file: `<경로>` — traces: EDGE-002
-->

## 4. Dependencies
```mermaid
flowchart TD
  T001[TASK-001 types] --> T002[TASK-002 logic]
  T002 --> T003[TASK-003 screen]
  T003 --> T004[TASK-004 result]
```

## 5. Definition of Done
- [ ] 모든 Task 완료
- [ ] 모든 `REQ`/`AC`/`CTR`/`EDGE` 가 Task `traces`로 커버됨 (누락 0)
- [ ] 핵심 비즈니스 로직 테스트 통과(정상/경계/실패, 안티패턴 없음 — 기준: `skills/test-author/references/test-quality-bar.md`)
- [ ] FRD §9 `단위·통합`·`E2E` AC가 테스트에 AC ID로 연결됨(미연결 0 또는 사유 기록 — `references/traceability.md`)
- [ ] Edge case 처리 확인
