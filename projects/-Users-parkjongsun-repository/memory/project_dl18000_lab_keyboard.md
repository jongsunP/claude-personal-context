---
name: android
description: "DL-18001 12/31 개발 마감. PR #100(release/v1.1.2) 미병합·배포 예정, 로컬 워크트리·브랜치 정리 완료"
metadata:
  node_type: memory
  type: project
  originSessionId: 910f16ee-1eb7-4709-bc03-941b6c481ba3
  modified: 2026-12-28T08:05:33.099Z
---

## 2026-12-31 마감

- 사용자 확인: 아직 배포 전이지만 문제없고 배포 예정이므로 마감. PR #100(→ `release/v1.1.2`)은 OPEN·미병합, 원격 `feat/DL-18001`@14848a1d 유지.
- 로컬 워크트리 `worktrees/dentlink-lab-app-dl-18001`과 로컬 브랜치 `feat/DL-18001` 삭제(원격과 동일했음). 스크래치 정리. 리뷰·QA 요청이 오면 원격 브랜치로 새 워크트리를 만들어 재개한다. CodePush 미실행.

## 2026-12-29 DL-18000 · 중복 대기 채팅 보관 결정

- [하위 DL-18001의 작업 기록](https://innovaid.atlassian.net/browse/DL-18001?focusedCommentId=45992)과 [기공소앱 PR #100](https://github.com/Innvoaid/dentlink-lab-app/pull/100)을 대조했다. 주문·링크톡 검색 후 화면 이동과 복귀 시 키보드가 남는 현상을 다른 세션에서 수정했다. DL-18001은 Ready for Deploy, PR은 `release/v1.1.2` 대상 미병합이다.
- 사용자 요청으로 12/17 인계용 Codex 채팅 `01a28335-ada0-7933-820c-984933815567`만 보관 대상으로 확정했다. 이 채팅의 대기는 종료한다. (12/31 워크트리 정리로 대체) 별도 DL-18000 작업본은 만들지 않는다.

## 2026-12-28 마감 당시 상태

- PR https://github.com/Innvoaid/dentlink-lab-app/pull/100 (→ `release/v1.1.2`), CI 3개 통과, 리뷰 대기. Jira DL-18001 "진행 중", 작업 기록 댓글 45992.
- 에뮬레이터·Metro·Reactotron 종료. 워크트리는 12/31 정리.

## 원인과 수정

- 증상(Android 에뮬레이터 재현): 검색창 포커스 상태로 주문·링크톡 항목을 누르면 키보드가 남은 채 상세·채팅으로 이동한다. 뒤로 돌아와도 키보드가 남고 검색창은 포커스가 없어 입력이 안 된다.
- iOS는 화면 이동 시 OS가 키보드를 자동으로 내려 증상이 안 보였다(실기기 미확인). Android는 자동으로 내리지 않고, `MainActivity`의 전체 화면 감싸개 `MillingMaterialReaderInputView`(밀링 리더기용 focusable 뷰)가 키보드를 붙잡는다.
- 수정: `src/navigations/RootNavigator.tsx` `handleStateChange`에서 가장 안쪽 route key가 바뀌면 `KeyboardController.dismiss()`를 호출한다. JS만 바꿔 CodePush로 반영할 수 있다(keyboard-controller 1.24.0은 v1.1.1 바이너리에 포함).
- `Keyboard.dismiss()`는 닫히는 화면(채팅 입력 중 뒤로)의 키보드를 못 내려서 교체했다. 바텀시트 닫힘 처리는 원래 코드에서도 내려가 넣지 않았다.
- 상단 탭 전환은 react-native-tab-view 기본 `keyboardDismissMode="auto"`로 원래 내려간다.

## 주의

- 테스트 중 DEV 주문 1000000151의 치과 의사 변경 시트에 오탭이 있었다. 토스트가 없었고 표시명이 그대로라 저장은 안 된 것으로 판단했다(서버 직접 조회는 안 함).
- 치과앱은 범위 밖이다. 같은 감싸개가 없어 같은 증상 가능성은 낮지만 재현은 안 했다.
- 상세 이력: codex-personal-context `projects/dentlink-lab-app.md` 12/28 항목.
