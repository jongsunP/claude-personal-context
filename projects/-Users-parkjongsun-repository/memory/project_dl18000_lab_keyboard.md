---
name: 기공소앱 Android 필터 검색 키보드
description: DL-18001 12/28 조사 완료, 공통 규칙 2곳 제안·구현 승인 대기
type: project
---

## 2026-12-28 DL-18001 조사 결과 (구현 승인 대기)

- 워크트리 `/Users/parkjongsun/Repository/worktrees/dentlink-lab-app-dl-18001` (`feat/DL-18001`@be12c3b5, 변경 없음).
- 확인한 것: 제출(기본 blurAndSubmit)·스크롤(on-drag)·필터 열기(Keyboard.dismiss)는 내림. 상단 탭 전환도 react-native-tab-view 기본 keyboardDismissMode="auto"로 이미 내림(12/28 정정, 처음엔 없다고 잘못 봄). 두 목록의 항목 탭 후 이동(`keyboardShouldPersistTaps="handled"`), 모바일 `CustomBottomSheetModal` 닫힘에는 내림 처리가 없다. Android IME 잔류는 추정이라 기기 확인이 필요하다.
- 제안: ① RootNavigator `handleStateChange`에서 포커스 route key가 바뀌면 `KeyboardController.dismiss()` ② CustomBottomSheetModal 닫힘 시 내림. JS만 바꾼다. 상세는 codex-personal-context projects/dentlink-lab-app.md 12/28.

## 2026-12-17 DL-18000 · 기공소앱 Android 필터 검색 키보드 유지

- **착수 보류.** 사용자 요청으로 재개 정보만 저장했다. 주문 상세(DL-17718)와 분리한 전용 채팅 `01a28335-ada0-7933-820c-984933815567`에서 다음 지시까지 대기한다.
- [DL-18000 사용자 댓글 45849](https://innovaid.atlassian.net/browse/DL-18000?focusedCommentId=45849)과 [하위 DL-18001](https://innovaid.atlassian.net/browse/DL-18001)은 인계 당시 모두 Frankie 담당·해야 할 일. 이번에 Jira 조회·변경, 워크트리 생성, 앱 조사·수정·테스트는 하지 않았다.
- **실기기 제보.** 사용자가 기공소앱 주문 목록과 링크톡 목록의 필터 검색에서 Android 키보드가 남는 현상을 확인했다. 입력 포커스가 빠지면 키보드가 자연스럽게 닫히길 원한다. 공용 입력 문제인지 필터별 문제인지, 다른 화면에도 영향이 있는지는 미확정이다.
- **이전 모의 확인.** 사용자 댓글 전 기공소 DEV 셸(RN 0.87.1, Android 16 API 36, Gboard)에서 모의 주문과 기공소 `release/v1.1.1@1b27a0f`·치과 `origin/release/v2.2.7@cc236be8`의 JS를 각각 사용했다.
  - 주문 검색 입력 직후 필터를 열면 치과 JS에서만 키보드와 포커스가 남아 뒤 화면 검색어가 바뀌었다. 기공소의 같은 동작은 미재현, 링크톡은 미확인이다. 각 앱 배포본이나 실기기 검증이 아니므로 제보를 배제할 근거가 없다.
  - 당시 기공소 `src/features/orderList/components/OrderFilterBottomSheet.tsx`의 `syncAndPresent`에는 DL-17686의 `Keyboard.dismiss()`가 있었다. 당시 모의 자료는 `~/.codex/visualizations/2026/12/14/01a272c6-d15c-7913-9406-bf76d60c7c51/DL-18000/{lab,office}`에 남겼다.
- **재개 지시 후** 사용자 최신 댓글과 기공소앱 현행 코드를 대조하고 두 목록에서 필터를 여는 순간과 필터 안에서 입력 후 포커스가 빠지는 순간을 구분해 확인한다. 공용 입력까지 살펴볼 필요가 있는지 판단하고 입력 간 이동·여러 줄 입력 동작을 보존한다.
- **범위.** 치과앱은 별도 범위 확정 전 제외한다. 주문 상세의 기기 승인·작업 폴더·QA PR을 이어 쓰지 않는다. 준비 승인 시 기공소앱 작업 예정 경로는 `/Users/parkjongsun/Repository/worktrees/dentlink-lab-app-dl-18000`이다.

## 12/28 에뮬레이터 재현 결과
- 재현됨: 검색창 포커스 상태로 항목 탭 → 키보드가 남은 채 상세·채팅 이동, 헤더 뒤로 복귀 후에도 키보드가 남고 검색창은 포커스 없음(입력 안 됨). IME 대상은 `MainActivity`의 전체 화면 감싸개 `MillingMaterialReaderInputView`.
- 정상: 검색 제출·스크롤·상단 탭 전환·필터 열기·시트 X 닫기.
- DEV 주문 1000000151 치과 의사 시트 오탭 있음, 저장은 안 된 것으로 판단(서버 미조회).

## 12/28 구현 (커밋 14848a1d, origin/feat/DL-18001 push 완료)
- `RootNavigator.handleStateChange`에서 가장 안쪽 route key가 바뀌면 `KeyboardController.dismiss()`. `Keyboard.dismiss()`는 닫히는 화면(채팅→뒤로)에서 안 내려가 교체.
- 시트 닫힘 처리는 원본에서도 내려가 불필요 → 되돌림. Jira 진행 중. Android 에뮬 검증 완료, iOS 미확인. PR #100(→ release/v1.1.2) 리뷰 대기, Jira 댓글 45992.
