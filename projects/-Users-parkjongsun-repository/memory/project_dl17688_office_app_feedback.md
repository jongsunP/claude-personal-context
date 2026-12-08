---
name: DL-17688 타 치과 담당 주문 피드백 로그아웃
description: 치과앱 교차 소속 담당 주문 피드백 수정 및 DEV 검증, 2.2.6 스테이징·개발 배포와 QA 대기
type: project
---

2026-12-04 피드백 목록 푸시 검토 완료. 치과앱은 `${scheme}://feedback`에서 병원을 전환하지 않고 로그인 상태로 `FeedbackListScreen`을 연다. 치과 웹은 `/my/feedback`을 사용한다. 서버의 `appLandingUrl`에서 병원 ID를 생략할 수 있고 FE 수정은 필요 없다고 사용자가 백엔드에 전달했다. 관련 테스트 80개 통과. 서버 반영과 변경 후 실기기 푸시는 미확인이다. 정본은 `projects/dentlink-client-order-feedback.md`다.

2026-11-30 초기 소스 조사. 앱은 미작성 피드백 상세 진입·최초 저장에서 일반 주문을 추가 조회한다. B치과 소속도 있는 A치과 사용자에게 일반 주문 API는 403/2131을 줄 수 있고 앱은 이 응답에서 토큰을 삭제한다. 웹 및 기작성 앱 경로는 피드백 전용 API를 사용한다. 원 QA의 요청 로그는 미확인이다. 제안은 앱의 두 일반 주문 조회를 없애고 피드백 서버 권한과 계정 변경 보호를 유지하는 것이다.

세션·워크트리·검증 근거는 Git 정본 `/Users/parkjongsun/Repository/codex-personal-context/projects/dentlink-client-order-feedback.md`의 DL-17688 절에 있다.

WebView와 네이티브 피드백 연결은 9/11 PR #286부터 있었다. 일반 주문 재조회 두 곳은 10/19 앱 Member 권한 PR #329에서 추가됐고, 11/27 BE PR #2776에서 피드백 권한이 사용자 단위로 확장됐다. 수정은 네이티브 피드백 흐름에 한정하고 주문 상세 배너 기준과 전용 API 권한 거절 처리를 보존한다.

2026-11-30 수정·DEV 검증 완료. 기존 치과앱 워크트리의 `feat/DL-17688` 로컬 변경으로 2개 일반 조회를 제거했다. Android에서 타 소속 주문 Good 실제 POST, iOS에서 작성 목록·상세 확인. 첨부 후 단일 네트워크 오류를 모의하고 동일 파일 재시도·실제 PUT·iOS 서버 조회를 확인했다. 작성 중 권한 거절은 403/2005 모의로 검증, 실제 계정 권한 변경 없음. Jest 43개·변경 ESLint 통과, 타입 오류 7개는 원본과 동일. 치과앱 커밋 `5420c882` 푸시 및 [PR #371](https://github.com/Innvoaid/dentlink-app/pull/371) 생성 완료. `feat/DL-17688` → `release/v2.2.6`, 피드백 로직·테스트 4파일, 병합 커밋 `7dcfcaf1`. 치과앱 2.2.6 스테이징(iOS v366, Android v365) 후 개발(모두 v163) 필수 100% 활성화를 확인했다. [Jira](https://innovaid.atlassian.net/browse/DL-17688?focusedCommentId=45419) 본문·결과 댓글 정리, READY FOR QA. 업데이트를 받은 스테이징 앱에서의 QA가 남았다.
