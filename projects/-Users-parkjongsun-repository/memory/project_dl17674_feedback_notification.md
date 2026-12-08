---
name: DL-17674 치과 피드백 알림 설정
description: 치과 웹·네이티브 앱의 기존 설정 표시와 저장, 시트·디자인, BE 확인 대기
type: project
---

2026-12-03 CodeRabbit 리뷰 결과. [웹 #5003 리뷰](https://github.com/Innvoaid/dentlink-client/pull/5003#issuecomment-7366371720)와 [치과앱 #374 리뷰](https://github.com/Innvoaid/dentlink-app/pull/374#issuecomment-7366379452) 모두 수정 요청과 미해결 스레드가 0건이었다. 웹에는 기존 master의 .coderabbit.yml에서 reviews.guidelines 키가 무시된다는 저장소 설정 경고가 있었다. 두 제품의 추가 커밋 없이 리뷰 확인을 마치고 대기한다.

DL-17674 FE 검증 마무리 · 대기 (2026-12-03). 치과 웹·치과앱의 기존 알림 설정은 서버가 내려준 employee/user 목록과 순서를 따라 항목을 표시한다. 토글 변경 시 최신 설정에서 해당 영역의 값을 바꿔 저장 요청을 만든다. 기존 형식의 항목 이동·순서 변경에는 FE 추가 작업이 필요 없다. 새 표시명이나 조작 UI가 필요하면 별도 FE 작업이다. 제품 코드 변경 없이 테스트만 추가했다. 웹 58개·앱 44개 통과, 치과 웹 PC·모바일과 iOS·Android에서 모의 설정 조회·저장을 검증했다. [웹 Draft PR #5003](https://github.com/Innvoaid/dentlink-client/pull/5003)은 master, [치과앱 일반 PR #374](https://github.com/Innvoaid/dentlink-app/pull/374)는 release/v2.2.7 대상으로 열려 있다. DL-17674는 Ready for Deploy이며 검증 결과는 [하위 카드 댓글](https://innovaid.atlassian.net/browse/DL-17674?focusedCommentId=45461)에 있다. BE 반영 후 기존 수신 거부의 이관, 같은 사용자의 치과 전환 후 설정 유지, 실제 주간 발송을 확인한다. 전용 Metro와 iOS 시뮬레이터를 종료했고 Android 에뮬레이터도 종료 상태였다. PR 후속 작업을 위해 두 워크트리를 보존하고 사용자 요청까지 대기한다.

2026-12-03 PR 생성 및 리뷰 요청. 웹은 `master` 대상 [Draft PR #5003](https://github.com/Innvoaid/dentlink-client/pull/5003), 치과앱은 최신 `release/v2.2.7` 대상 [일반 PR #374](https://github.com/Innvoaid/dentlink-app/pull/374)를 열었다. 양쪽 모두 기존 피드백 알림 회귀 테스트 파일 한 개만 포함한다. 웹 E2E 가드는 영향 없음으로 통과했다. 웹은 수동 요청, 앱은 자동으로 CodeRabbit 리뷰 시작을 확인했다.

Frankie 담당 하위 카드 DL-17674를 개발 완료 단계인 Ready for Deploy로 옮기고, 두 PR과 모의 검증 결과 및 실제 연동 확인 항목을 [Jira 댓글 45461](https://innovaid.atlassian.net/browse/DL-17674?focusedCommentId=45461)에 기록했다.

최종 결과. PC·모바일 웹과 Android에 이어 iPhone 17 Pro(iOS 26.5)에서도 User 탭의 Feedback 표시, App Push만 OFF 및 전체 OFF의 모의 PUT·GET 값을 확인했다. 양 제품 모두 `feat/DL-17674`로 푸시했다(웹 8ce02f4, 앱 68c3666). 테스트 변경만 있고 PR·배포는 없다. 실제 BE 반영 후 연동 검증이 남았다.

12/3 FE 진행. 치과 웹과 치과앱에 사용자 Feedback 회귀 테스트를 각각 추가했다. DEV에는 기존 직원 FEEDBACK이 남아 있다. 설정 응답과 저장만 모의 처리해 PC·모바일 웹 및 Android 에뮬레이터에서 User 탭의 표시·토글·저장 재조회를 검증했다. 웹 테스트 58개, 앱 44개 통과. 앱은 `feat/DL-17674`의 `68c3666`을 푸시했다. BE 반영 후 실제 계정 이관·치과 전환 확인이 남았다. 아래는 최초 조사 이력이다.

2026-12-03 사무실 Codex 전용 채팅 01a239a1-158c-79b3-8e99-0c2579548312. 치과 웹과 앱은 GET/PUT /office/notifications/settings를 사용한다. USERS / FEEDBACK 모의 응답으로 웹 master, 앱 main·release/v2.2.7의 User 단독 행·전체 설정 저장을 확인했다. 앱은 App Push를 추가로 표시한다. 기공소 수신 알림은 별개다. BE develop은 ORDERS / EMPLOYEE를 사용 중이며 새 계약·기존 OFF 이관·복수 병원 실계정 QA와 실제 주간 발송 확인이 남았다. 앱 릴리스 대상 미정. 제품 코드·Jira·PR 변경 없음.

개인 Git 정본은 /Users/parkjongsun/Repository/codex-personal-context/projects/dentlink-feedback-notification-dl-17674.md. 웹 워크트리는 `/Users/parkjongsun/Repository/dentlink-client-dl-17674/dentlink-client`다. env 6개를 상속했고 채팅의 작업 경로와 일치한다.

실시간 시연(12/3). iPhone 17 Pro(iOS 26.5, Device Hub)와 Dentlink_API_36(Android Emulator)에서 ON/ON → ON/OFF → OFF/OFF와 탭 재진입을 확인했다. 종료 시 두 기기와 외부 Terminal의 치과앱 DEV Metro 8081을 열어 두었다. 설정 저장은 모의 처리했다.
