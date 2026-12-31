---
name: 기공소 주문 상세 당일 표시 DL-18197
description: 2026-12-31 배포 전 개발 마감. 웹 #5169 병합, 앱 #103 미병합 인계. 전용 워크트리와 로컬 브랜치 정리, 원격 유지.
type: project
---

# DL-18197 기공소 주문 상세 당일 표시 통일

2026-12-31 · [상위 요청](https://innovaid.atlassian.net/browse/DL-18197) · [전담 채팅](codex://threads/01a2c9b2-88e5-7bb3-b424-2eb3c0dcf349) · 작업 폴더 유지. [초기 인계](/Users/parkjongsun/Repository/codex-personal-context/projects/dentlink-fe.md#2026-12-31-dl-18197-기공소-주문-상세-당일-표시-통일)

## 2026-12-31 · 배포 전 작업 마감

- 사용자 확인으로 추가 FE 문제 없이 개발을 마감했다. 웹·앱 모두 미배포다. 웹 [#5169](https://github.com/Innvoaid/dentlink-client/pull/5169)는 `release/v1.98.0@ad48d944b`에 반영됐고 사용자가 추후 배포한다. 앱 [#103](https://github.com/Innvoaid/dentlink-lab-app/pull/103)은 `release/v1.1.2` 대상 미머지 상태다. Daniel님께 1.1.2 배포 시 포함 요청을 전달했다. 자동 추적 없이 대기한다.
- 미커밋·미추적 파일, 사용 중인 프로세스, 환경 파일 7개의 원본 일치를 확인하고 전용 워크트리 두 곳과 웹 전용 E2E 검사 기록을 제거했다. 아래 경로는 당시 작업 이력이다.
- 사용자 추가 요청으로 두 PR의 head와 원격·로컬 커밋 일치를 확인한 뒤 로컬 브랜치 2개도 삭제했다. 원격 `feat/DL-18198@17b31443f` 및 `feat/DL-18199@fc641874`는 유지했다. 웹 릴리즈 `3c7e197ff`에 #5169 병합 커밋이 포함됐다. 두 PR과 Jira 상태는 변경하지 않았다. 전담 채팅 보관 요청으로 작업을 종료한다.
- 후속 QA는 웹 최신 1.98.0과 #5169를 확인한 뒤 릴리즈 기준으로 재개한다. 앱은 #103의 병합 여부를 확인하고, 미병합 상태의 수정은 `origin/feat/DL-18199`에서 기존 이름으로 복원한다.

## 2026-12-31 10:46 KST · 웹 머지와 앱 인계 확인

- [DL-18197](https://innovaid.atlassian.net/browse/DL-18197)은 진행 중, 수정 버전 v1.98.0이다. 하위 두 건은 모두 Frankie 담당이다.
- [웹 DL-18198](https://innovaid.atlassian.net/browse/DL-18198)은 READY FOR QA. 사용자가 [#5169](https://github.com/Innvoaid/dentlink-client/pull/5169)를 10:38에 머지했다. `origin/release/v1.98.0@ad48d944b`에서 PR의 세 파일과 일치하고 ‘오늘/Today’가 포함된 것을 확인했다. 배포는 사용자가 추후 진행하며 배포 결과·QA는 확인하지 않았다.
- [앱 DL-18199](https://innovaid.atlassian.net/browse/DL-18199)는 Ready for Deploy. [#103](https://github.com/Innvoaid/dentlink-lab-app/pull/103)은 `feat/DL-18199@fc641874` → `release/v1.1.2@dee1c6fb`로 열려 있고 충돌과 자동 머지 설정은 없다. 릴리즈에 기존 문구가 남아 있다. 사용자가 [#part-fe 답글](https://innovaidhq.slack.com/archives/C09613TBE5A/p1798681341084489)에 1.1.2 배포 시 포함하도록 Daniel님께 전달했다. 답글 이후 별도 수락·일정 확정은 확인되지 않았다.
- 이번에는 상태만 조회했다. Jira·Slack·PR 변경, 머지·배포·CodePush나 자동 추적 없이 별도 요청을 기다린다.

## 최초 PR 생성 시점

실물 출고 예정일과 디지털 제작 완료 예정일이 당일이면 날짜 왼쪽에 ‘오늘’ 또는 ‘Today’를 표시한다. 상위 첨부 32305·32306은 변경 전 화면이다. 웹과 앱 각각 `fix: 기공소 주문 상세 출고·제작 완료 예정일 당일 문구 통일` 한 커밋을 푸시했다. GitHub에서 아래 PR의 제목, 실제 head와 base, 커밋, 변경 파일, 열린 일반 PR 상태와 충돌 없음을 확인했다. 머지·배포·CodePush·환경 브랜치 변경은 하지 않았다.

| 제품 | 정리한 워크트리 | 시작점 | 작업 브랜치 및 커밋 | PR과 대상 |
| --- | --- | --- | --- | --- |
| [웹 DL-18198](https://innovaid.atlassian.net/browse/DL-18198?focusedCommentId=46036) | `/Users/parkjongsun/Repository/worktrees/dentlink-client-dl-18198` | `origin/master@a45b4ec83` | `feat/DL-18198@17b31443f` | [#5169](https://github.com/Innvoaid/dentlink-client/pull/5169) → `release/v1.98.0@44222b98e` |
| [앱 DL-18199](https://innovaid.atlassian.net/browse/DL-18199?focusedCommentId=46035) | `/Users/parkjongsun/Repository/worktrees/dentlink-lab-app-dl-18199` | `origin/main@d8168eba` | `feat/DL-18199@fc641874` | [#103](https://github.com/Innvoaid/dentlink-lab-app/pull/103) → `release/v1.1.2@dee1c6fb` |

- 두 Git 루트와 등록 경로·브랜치·시작 HEAD를 확인했다. 무시된 로컬 환경 파일은 웹 6개, 앱 1개를 값 노출 없이 복사하고 일치 및 추적 제외를 확인했다. 원본 checkout과 DL-18001은 유지했다.
- 웹 3파일. `OrderDelivery.tsx`에서 당일은 `orders.detail.workspace.shipToday`를 사용한다. ko/en `orders.json`에서 이 값을 통일하고 미사용 `productionToday`를 제거했다. 기존 DLOS 색상과 `Countdown`의 지연 조건·날짜 순서를 유지했다.
- 앱 5파일. `OrderDetailDeliverySection.tsx`와 `orderDetailDeliveryDisplay.ts`에서 당일 문구용 상품 구분 인자를 없애고 `translateLabText("오늘")`로 기존 `orderList.texts.filterToday`를 재사용했다. ko/en과 `textRegistry.ts`의 미사용 `shipsToday`·`productionCompletesToday`만 제거했다. 기존 Typography body2 bold, primary600·dlosRed600 및 날짜 순서를 유지했다. 릴리즈의 별도 번역 변경과 병합 예상 결과를 대조했고 홈 ‘오늘 출고 예정’은 그대로다.
- Frankie 담당 두 하위만 진행 중 → Ready for Deploy. 댓글 각 1건의 저장 원문은 `-기록용- `로 시작하며 멘션이 없다. Jira의 별도 renderedBody에서는 두 하이픈이 취소선으로 변환됐다. 앱 댓글은 HTML로 같은 원문을 다시 저장해도 동일했다. 실제 Jira 화면 표시는 미확인이다. 상위 수정 없음.

## 구현 당시 검증

- 웹·앱 각 38가지 모의 입력에서 변경 전과 변경 후 요약을 비교했다. 날짜 계산과 한·영 리소스는 실제 코드를 사용했고 UI 하위 요소와 데이터는 대체했다. 각 12건의 당일 문구만 바뀌었다. 전일·다음 날, 미정·임시, 배송 조회, 출고·배송·제작 완료는 동일했다. 당일의 지연 배지와 대체 예정일도 확인했다. 실제 브라우저·기기, 실서버 통합, 시각 QA는 미실시다.
- 웹 Jest 4개 묶음 66건, 변경 파일 린트·포맷, 세 서비스 타입과 푸시 훅 통과. 전체 린트는 기존 경고가 있었다. 새 워크트리의 누락된 Next.js 타입 선언을 로컬로 생성했다. master와 동일한 shared/configs·hooks에서 측정한 값으로 로컬 커버리지 기준을 만든 후 공용 테스트 187+146건과 비교를 통과했다. E2E 가드 NO_IMPACT. 배송·주문 상태·피드백 시나리오는 당일 문구를 참조하지 않아 실서버 E2E를 실행하지 않았다.
- 앱 Jest 4개 묶음 77건과 변경 파일 ESLint 통과. 전체 `yarn typecheck` 오류 20건은 기준 커밋과 진단 내용이 동일했다. 기존 중복 키 등은 범위 밖으로 유지했다. `yarn lint` 오류 43건·경고 123건은 모두 변경 파일 밖이다.
