---
name: android
description: "DL-18001 12/28 마감 — PR #100(→ release/v1.1.2) 리뷰 대기, JS만(CodePush), iOS 미확인"
metadata:
  node_type: memory
  type: project
  originSessionId: 910f16ee-1eb7-4709-bc03-941b6c481ba3
  modified: 2026-12-28T08:05:33.099Z
---

## 현재 상태 (2026-12-28 마감)

- PR https://github.com/Innvoaid/dentlink-lab-app/pull/100 (→ `release/v1.1.2`), CI 3개 통과, 리뷰 대기. Jira DL-18001 "진행 중", 작업 기록 댓글 45992.
- 워크트리 `/Users/parkjongsun/Repository/worktrees/dentlink-lab-app-dl-18001` (`feat/DL-18001`@14848a1d, origin 동일, clean)는 PR이 열려 있어 유지한다. 에뮬레이터·Metro·Reactotron은 종료했다.
- 리뷰 대응이나 QA 요청이 오면 같은 워크트리·브랜치에서 이어간다.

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
