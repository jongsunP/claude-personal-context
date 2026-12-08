---
name: 관리자 피드백 상세의 빈 답변
description: 기존 /feedbacks 사이드패널의 FILE·COMMENT 표시 및 입력 힌트 용도
type: project
---

## 2026-12-07 · 클리닉 입력 안내를 FE에서 관리

- 서버가 피드백 문항의 `placeholder`를 제거할 계획이라고 사용자가 확인했다. 제공된 응답에는 COMMENT와 FILE 모두 해당 필드가 있었다. 클리닉 웹의 빈 코멘트 입력란에는 제공된 기존 예시를 그대로 표시하고, 화면용 모델과 변환에서 서버 필드를 제거했다. 파일 업로드 안내는 기존 FE 문구를 쓰며 어드민은 빈 답변·첨부에 계속 `-`를 표시한다.
- 기존 조사 워크트리에서 `feat/feedback-comment-placeholder@8f0fd51be` 커밋·푸시, [웹 PR #5033](https://github.com/Innvoaid/dentlink-client/pull/5033)을 `master` 대상으로 열고 3개 파일 diff를 확인했다. 클리닉·어드민·랩 타입 검사, 클리닉·어드민 패널 모의 응답 렌더링 5건 통과. E2E 가드는 NO_IMPACT, 실제 서버 E2E는 미실행.
- **완료.** PR #5033의 최종 병합 대상은 `release/v1.96.0`이며 2026-12-07 15:40 KST에 병합됐다(`1483e5bc0`). 사용자가 이 작업을 완료 처리했다. 전용 로컬 브랜치·워크트리·채팅 워크트리 연결과 임시 검증 파일을 정리했다.

- 치과앱 피드백 상세의 빈 코멘트 입력란에 웹과 같은 예시를 표시하도록 수정했다. 서버 `placeholder`가 없는 경우를 포함해 Jest 39건 통과, 변경 파일 ESLint 오류 0개. 기기 육안 검증은 생략했다.
- [치과앱 PR #377](https://github.com/Innvoaid/dentlink-app/pull/377)은 12월 7일 16:09 KST `release/v2.2.6`에 병합됐다(`f70e0fb4`). 로컬 `feat/feedback-comment-placeholder`를 삭제했고 전용 워크트리는 없었다. CodePush는 사용자가 별도 진행한다.

## 2026-12-07 · 관리자 피드백 상세의 빈 답변

- 기존 `/feedbacks` 읽기 조사. `origin/master@63be5b99e`에서 패널은 상세 응답을 우선하고 응답 데이터가 없으면 선택한 목록 항목을 쓴다. `questions`에 문항이 있어야 해당 영역이 보인다. `FILE` 답변의 `files`가 없거나 비면 `-`, `COMMENT`의 `textValue`가 누락되거나 공백뿐이면 `-`를 표시한다. `question.placeholder`는 치과 작성 화면의 입력 힌트다. 운영 API 실응답은 미확인이다.
- Jira 없이 읽기 전용으로 조사했으며 제품 수정은 없다. 채팅 `01a24f0f-1903-73d3-8ee7-bf023d6da008`에 `/Users/parkjongsun/Repository/worktrees/dentlink-client-admin-feedback-empty-state`를 연결했다. Git 루트·detached HEAD·env 6개 상속을 확인했다. 저장된 채팅 기본 경로는 `/Users/parkjongsun/Repository`로 남았고, 현재 채팅 경로를 바꾸는 도구와 실행 중인 CLI 제어 소켓은 확인되지 않았다.

Git 정본은 codex-personal-context/projects/dentlink-client-order-feedback.md이다.
