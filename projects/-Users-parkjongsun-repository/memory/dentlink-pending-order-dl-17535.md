## 2026-12-18 · DL-17535 치과앱 릴리즈 노트 전달 완료

- [치과앱 2.2.7](https://innovaid.atlassian.net/projects/DL/versions/15348/tab/release-report-all-issues) 설명은 Jira 관리자 권한이 필요해 직접 수정하지 못했다. 사용자가 [Daniel의 요청](https://innovaidhq.slack.com/archives/C09613TBE5A/p1797561370217299)에 맞춰 ‘기존 주문 수정 및 보류 주문 옵션 변경·재제출 기능 지원’ 추가를 요청하고 종결했다. 실제 반영 여부는 미확인이며 추가 추적하지 않는다. 기공소앱은 주문 상세 개편이 이미 기재돼 있었다.

## 2026-12-17 · DL-17535 완료 확인

- Jira에서 [DL-17535](https://innovaid.atlassian.net/browse/DL-17535)와 상위 [DL-17527](https://innovaid.atlassian.net/browse/DL-17527) 모두 17:45 KST 완료 확인. 16:49 하위 카드 안내 이후 두 카드에 추가 댓글 없음. 아래 PM 답변 대기 기록은 종료한다.
- 사용자가 머지 후 개발·스테이징 배포와 전달을 마쳤다고 알렸다. 재검증 여부는 별도로 추정하지 않는다. 사용자 기준에 따라 완료로 종결하며 추가 확인·연락·예약 작업은 없다. 새 이슈가 접수되면 그때 재개한다.

## 2026-12-17 · DL-17535 릴리즈 반영 확인 및 대기

- 19:30 KST 사용자 머지 완료 안내 후 GitHub와 원격 릴리즈를 대조했다. DL-17535는 [치과앱 #385](https://github.com/Innvoaid/dentlink-app/pull/385) 6c5ec5d3와 [치과웹 #5056](https://github.com/Innvoaid/dentlink-client/pull/5056) e142f008a가 각 release/v2.2.7과 release/v1.97.0에 포함돼 있다. 보류 상단 Edit를 추가하는 #389는 미머지 종료 상태다.
- 직전까지 열려 있던 Joy의 [치과앱 #383](https://github.com/Innvoaid/dentlink-app/pull/383)은 18:15 KST에 release/v2.2.7로 머지됐다(4c937a10). 이번 스테이징에서 임시 처리했던 Android worklets-core 빌드 참조 제거 및 Media3 1.9.0 호환용 react-native-video 6.20.0 적용을 릴리즈에서 확인했다. 앞서 배포한 9c0ff8c4 스테이징과 구분한다. 이번에 새로 빌드·배포하거나 실기기 검증하지 않았다.
- [DL-17535](https://innovaid.atlassian.net/browse/DL-17535)는 17:16에 READY FOR QA 전환 확인. 이후 Jira 변경 없음. 사용자 요청대로 자동 확인 없이 대기한다. PM 답변이 오면 사용자가 공유한 주문·권한·설치본으로 본문 Review Order 제보를 이어서 확인한다.

## 2026-12-17 · DL-17535 웹·앱 및 PM 제보 재검토

- [Yoonie의 13:57 Slack 답글](https://innovaidhq.slack.com/archives/C0C651ZAX2A/p1797483459302769?thread_ts=1797482081.911899&cid=C0C651ZAX2A)은 **본문 Review Order가 보이지 않는다**고 명시했다. 상단 Edit로 해석했던 판단을 정정한다. 상단 버튼을 추가하는 #389는 이 제보를 해결하지 않으며 미머지 종료를 유지한다. [16:49 Frankie의 하위 Jira 답글](https://innovaid.atlassian.net/browse/DL-17535?focusedCommentId=45837)에서 Yoonie에게 일반 주문 조건과 앱 리메이크 제외를 설명하고 주문번호나 화면을 요청했다. 상위 45829와 하위 45830은 당시 상단 Edit 추가를 전제로 한 과거 기록이다. 이후 PM의 제보 주문·기기·권한·설치본 확인은 남았다.
- [Frankie가 Yoonie·Leo·Oli에게 공유한 iOS 영상](https://innovaidhq.slack.com/archives/C0C651ZAX2A/p1797482081911899)은 일반 보류 주문 7000013060의 목록 진입 → 11초 Review Order → 옵션 → Save Changes → 17초대 In Review를 보여 준다. PM과 동일 주문인지, 실제 알림 탭, 옵션 값 변화, 저장 뒤 주문 번호, 첨부 보존 및 Android 실기기까지 입증하지는 않는다. 이전 DEV 단일 크라운 교차 확인과 별개다. 새 QA 카드는 확인되지 않았다.
- [치과앱 #385](https://github.com/Innvoaid/dentlink-app/pull/385) 스테이징 9c0ff8c4 및 [웹 #5056](https://github.com/Innvoaid/dentlink-client/pull/5056) 기준 관련 Jest 앱 112건·웹 108건 통과. 앱 로컬 작업 폴더에 남은 #389의 버튼과 테스트는 배포본 파일로 대체해 검사했다. 스테이징 서명본 iOS 2.2.7(2)·Android 2.2.7(137, 12/17 13:24) 양쪽 번들에서 Review Order 확인. 웹 [스테이징 #739](https://github.com/Innvoaid/dentlink-client/actions/runs/49778356431) 성공본에 포함됐고 이후 #740은 별개 배포다. 기능 자체의 추가 머지·CodePush 근거는 없다. 앱은 리메이크·ISV·권한 제한 시 수정 버튼과 안내를 숨긴다. 웹은 권한 제한 시에도 보류 안내 문구는 보일 수 있다.
- [FE 재빌드 예고](https://innovaidhq.slack.com/archives/C09613TBE5A/p1797480225191669)는 확인했다. 스테이징 빌드에서만 처리한 Android 문제 두 건은 Joy의 [#383](https://github.com/Innvoaid/dentlink-app/pull/383)에도 각각 수정이 있다(eee8f96e 영상 라이브러리 6.20.0, 7304f9e1 worklets-core 참조 제거). [Daniel에게 리뷰 요청](https://innovaidhq.slack.com/archives/C09613TBE5A/p1797399457606159)했고 현재 release/v2.2.7에는 미머지다. 이번 임시 빌드와 차이를 따로 인계했다는 근거는 확인하지 못했다. 다음 정식 빌드 전에 반영 여부와 영상·카메라 동작을 확인한다. 이번 검토에서 제품·PR·배포 변경이나 Slack 발송은 없다.
- 17:16 KST 사용자 요청으로 DL-17527 하위 Frankie 담당 [DL-17535](https://innovaid.atlassian.net/browse/DL-17535)만 Ready for Deploy → READY FOR QA로 전환하고 재조회했다. 댓글 추가와 상위 카드 변경은 없었다. PM 답변이 오면 사용자가 다시 알려 주기로 했다. 자동 확인 없이 대기한다.

## 2026-12-17 · DL-17535 PM 전달 확인 및 사용자 재개 대기

- 16:49 KST [Frankie의 Jira 답글 45837](https://innovaid.atlassian.net/browse/DL-17535?focusedCommentId=45837)을 확인했다. 일반 주문의 수정 조건, 앱 리메이크 생성·수정 미지원과 버튼 숨김을 설명하고 Yoonie에게 주문번호 또는 상세 화면을 요청했다. **이 답글이 현재 기준이다.** 이전 45830의 보류 상단 Edit 추가는 채택하지 않았다. 16:51 확인 당시 추가 답변은 없었고 하위 카드는 Ready for Deploy였다. Jira·Slack은 조회만 했다.
- 사용자가 치과웹 배포 완료를 확인했다. 환경은 따로 명시하지 않았다. 치과웹 #5056(e142f008a)은 기존 주문 수정 시 납기 시각 보존 및 전용 WebView 정리다. 치과앱은 #385(6c5ec5d3)를 포함한 12/17 스테이징 iOS 2.2.7(2)·Android 2.2.7(137, 13:24) 배포본을 유지한다. 사용자가 별도 CodePush를 하지 않았고 이 건의 추가 CodePush는 필요 없다. #389는 미머지 종료했다.
- **대기** · PM 답변이 오면 사용자가 알려준다. 자동 조회·후속 배포는 하지 않는다. 재개 시 실제 주문 상태·권한·유형과 설치 빌드를 먼저 확인한다. 지원되는 일반 주문은 Draft·In Review에서 상단 Edit, Pending Order에서 본문 Review Order만 제공한다. In Progress는 수정할 수 없다. 앱에서 리메이크의 수정 버튼과 수정 안내는 숨기고 사유 조회는 유지한다. 제보 주문의 기기 재현은 미확인이다.
- 현재 두 전용 작업 폴더 모두 미커밋 변경 없음. 웹은 feat/DL-17535@93c99531d, 앱은 종료된 제안 feat/DL-17535-hold-edit@a6916856에 있다. 앱 동작을 다시 볼 때는 닫힌 제안 대신 배포본 9c0ff8c4 또는 최신 release/v2.2.7을 기준으로 삼는다.

## 2026-12-17 · DL-17535 치과웹 기준 유지 · 치과앱 #389 미머지 종료

- **16:42 KST** · 웹과 앱의 수정 경로를 맞추라는 사용자 의도에 따라 [치과앱 #389](https://github.com/Innvoaid/dentlink-app/pull/389)의 단일 변경을 다시 확인하고 닫았다. GitHub closed, merged=false 확인. 2.2.7에 이미 반영한 #385는 유지하며 추가 배포·CodePush는 없다. 작업 폴더에 남은 feat/DL-17535-hold-edit@a6916856은 종료된 제안이며 릴리즈 기준으로 쓰지 않는다.
- [기존 Jira 댓글 45830](https://innovaid.atlassian.net/browse/DL-17535?focusedCommentId=45830)은 채택하지 않은 보류 상단 Edit 변경을 설명하므로 실제 배포 동작과 다르다. 사용자에게 정정과 주문 상태 확인을 담은 PM 전달용 문안을 제공했다. Jira·Slack에 게시하거나 사용자 답글을 바꾸지 않았다. 일반 보류는 Review Order만, 리메이크는 앱에서 생성·수정과 수정 안내를 숨긴다. 사용자 재개 요청 전까지 대기한다.


- 사용자 기준은 치과웹의 상단 Edit와 본문 Review Order를 각각 같은 조건으로 구현하는 것이다. 앞서 상위 카드의 상단 수정 언급을 보류에도 적용해 앱에 추가 버튼을 넣은 판단과 #389 머지를 다음 단계로 안내한 내용을 정정한다.
- 치과웹 stage 06a8b5ae0·release/v1.97.0 c7fb74e46의 OrderDetailBoxTitleDesktop, OrderDetailBoxRequest, useOrderDetail과 치과앱 배포본 9c0ff8c4·릴리즈 cc236be8을 대조했다. 수정 권한이 있고 앱에서 지원하는 일반 주문 기준, 초안은 상단 Edit로 저장 단계(스캐너는 프로필), NEW는 Edit로 4단계, PENDING_ORDER는 본문 Review Order만 3단계로 연다. #385까지 반영한 현 배포본이 이 기준에 맞는다. 기존 모바일 미지원 유형은 별도다.
- 리메이크 추가 확인. 웹은 Edit Remake 및 보류 Review Order가 현재 차수의 리메이크 정보로 연결된다. 앱 주문 상세는 리메이크 생성·수정 미지원이며 isRemake 또는 remakeCount > 0이면 상단 수정과 본문 Review Order 및 클릭 안내를 숨기고 보류 사유는 유지한다. 이 경로에서는 미지원 팝업 함수를 호출하지 않는다. 2.2.7 배포 코드에 모의 데이터를 넣어 일반 진입과 알림 진입 각 34건(총 68건)을 검증했다. 리메이크 플래그·차수·둘 다, 인스타스마일 비전, 신규·초안·보류 및 권한 조건을 포함한다. 실기기 확인과 구분한다.
- 이전의 보류 주문 상단 Edit 추가 판단을 철회했다. 초안·신규의 Edit나 일반 보류의 Review Order까지 보이지 않는 경우에는 실제 주문 상태·권한과 확인한 빌드를 파악한다. 자동 조사는 중지 상태다.

## 2026-12-17 · DL-17535 보류 주문 상단 Edit 추가 · Ready for Deploy

- **16:30 세션 정리** · 사용자 지시로 기존 조사 시각은 모두 무효다. Codex 로컬 및 ChatGPT 예약을 확인했으며 해제할 항목이 없었다. 별도 재개 요청 전까지 자동 조사나 추적을 하지 않는다. 오늘 요청한 FE 구현·검증과 PR까지 완료했다. #389는 미머지, CodeRabbit 추가 지적 없음, Jira는 Ready for Deploy다. 13시대에 배포한 두 설치본에 보류 상단 Edit는 포함되지 않았다. 이후 승인 시 머지·스테이징 반영·실기기 QA를 구분한다. Android 재빌드 시 아래 임시 보완 이력을 먼저 확인한다.
- 2.2.7 스테이징 등록 후 [상위 카드의 QA 제보와 답글](https://innovaid.atlassian.net/browse/DL-17527?focusedCommentId=45829)을 확인했다. 배포본은 초안·신규에만 상단 Edit를 표시하고 일반 보류 주문은 본문 Review Order만 열었다. 치과웹도 같은 조건이다. 제보한 실주문의 ID와 권한은 확인하지 못했다.
- 치과앱 전용 경로 `~/Repository/dentlink-app-dl-17535/dentlink-app`의 `feat/DL-17535@a1d1f3f9`에서 OrderDetailActionButtons, OrderDetailApprovalRequestBox 테스트와 docs/migration/order-detail.md만 수정했다. 일반 보류 주문은 두 버튼 모두 동일 orderId와 reviewOrder로 3단계 옵션 → 4단계 재제출에 진입한다. 초안·신규와 권한·리메이크·InstaSmile Vision 제한을 유지했다. 웹·기공소는 변경하지 않았다.
- 기존 코드에서 보류 Edit 누락을 테스트로 재현했다. 수정 후 관련 Jest 5개 묶음 110건, ESLint, diff 검사 통과. 확장 검사에서 기존 화면 테스트의 linear-gradient 로딩 실패와 환자 메모·리메이크 표시 기대값 불일치, 타입 오류 21건은 변경 전과 동일하다.
- [담당 하위 카드 기록](https://innovaid.atlassian.net/browse/DL-17535?focusedCommentId=45830)과 Ready for Deploy 상태를 확인했다. 상위 댓글은 유지했다. 일반 주문 상단 Edit는 네이티브 전환 전 제공되던 기능이다. 보류 주문은 웹에서 Review Order로 수정했고, 네이티브 전환 당시 앱은 해당 버튼에 미지원 안내를 연결했다. 이번에는 같은 상단 버튼을 재사용했다.
- 사용자 승인 범위는 PR까지다. 앞선 #385가 스쿼시 머지되어 이전 커밋 12개가 다시 표시되는 것을 피하려고 기존 폴더에서 `origin/release/v2.2.7@9c0ff8c4` 기반 `feat/DL-17535-hold-edit`로 QA 변경만 분리했다. 원래 브랜치는 보존했다. `a6916856` 커밋·푸시 후 [치과앱 #389](https://github.com/Innvoaid/dentlink-app/pull/389)을 Ready for review로 열었다. 자동화 후 대상 2.2.7, 커밋 1개, 위 3개 파일(+29/−11)과 로컬 diff 일치 확인. Jira 제목이 웹을 포함하나 이번 PR은 치과앱만이다. 릴리즈 기준 110건과 린트 통과, 타입 진단 21건 동일.
- 12/17 15:02 [QA 추가 멘션](https://innovaid.atlassian.net/browse/DL-17535?focusedCommentId=45832)은 앱에서 여전히 버튼이 보이지 않는다는 확인 요청이다. 16:23 기준 상위 카드 후속 댓글이나 같은 내용의 신규 작업은 찾지 못했다. #389는 열려 있고 CodeRabbit의 수정 요청이 없다. 최신 릴리즈 `cc236be8`의 #390은 리메이크 디자인 보기 관련이다. 보류 주문 상단 Edit는 아직 릴리즈에 없어 제보와 맞는다. 주문 상태·권한이 적혀 있지 않아 초안·신규 주문의 문제로 단정하지 않는다. 제보가 초안·신규라면 주문 번호와 권한을 구분해 재확인한다.
- 12/17 16:29 추가 조사. 사용자 요청대로 새 QA 제보가 있으면 승인 범위 내에서 원인과 처리 가능 여부까지 확인하고, 별도 이상이나 필요한 정보만 보고한다. 15:02 제보의 두 Jira 카드·첨부와 연결된 Slack 논의에 주문 번호·상태·직원 권한·실제 설치 빌드는 없다. 오늘 업로드한 iOS 2.2.7(2) IPA와 Android 2.2.7(137) APK의 Hermes 번들에서 상단은 edit만 허용하고 본문은 reviewOrder를 사용하는 것을 각각 확인했다. 실제 주문 상세·헤더·본문·권한 코드에 모의 주문/계정/탐색을 연결해 배포 코드와 #389를 기본 진입 및 알림의 치과 활성화 경로로 각각 14조건씩 비교했다(총 56건 통과). 지원되는 일반 보류 주문은 본문만 → 상단과 본문 모두 같은 주문 옵션 진입, 초안·신규 Edit는 양쪽에서 노출, 미지원·담당 제한 유지. 제보 기기에서의 재현은 아니다. 추가 결함은 발견되지 않았다. 하위 카드 45830에 해당 FE 변경이 이미 기록되어 댓글을 중복하지 않았다. 초안·신규의 Edit나 보류 본문 Review Order까지 누락되었다면 별도 확인 대상이다.
- 머지·배포·CodePush는 하지 않았다. 아래 12/17 스테이징 두 빌드에는 이번 수정이 없다. 이후 별도 요청 시 리뷰·릴리즈 반영·배포 및 양 OS 실기기에서 두 진입점과 재제출 확인이 남았다.

## 2026-12-17 · DL-17535 치과앱 2.2.7 스테이징 재빌드 및 READY FOR QA

- 최종 요청은 치과앱 스테이징 양 OS만이다. 개발은 다른 작업이 진행 중이라 제외했다. [치과앱 #385](https://github.com/Innvoaid/dentlink-app/pull/385) `6c5ec5d3`와 네이티브 변경 #378을 모두 포함한 `origin/release/v2.2.7@9c0ff8c4`에서 빌드했다. 12/2 설치본은 네이티브 변경 전이다. 같은 2.2.7을 쓰는 구형 설치본과 호환되지 않을 수 있으므로 이후 CodePush도 수신 범위를 다시 확인한다.
- **iOS** · `yarn fastlane-ios:staging`으로 TestFlight 2.2.7(2) 등록. 13:12 KST Apple 접수 후 VALID·IN_BETA_TESTING 확인. 자동 서명이 개발 프로필을 요구해 이번에 한해 승인받은 임시 xcconfig로 DentlinkStaging 타깃에 기존 Match App Store 배포 프로필을 지정했다. 팀·앱 ID·서명 인증서와 권한을 대조했고 Pods는 기존 설정을 유지했다.
- **Android** · `yarn fastlane-android:staging`으로 Firebase 2.2.7(137) 등록. **12/17 13:24 KST** 빌드다. 12/2 빌드와 번호가 같다. 서명 검증 및 Firebase에서 받은 95,108,250바이트 APK의 SHA-256이 로컬 서명본과 일치함을 확인했다.
- **Android 한정 임시 보완** · 릴리즈 단독 빌드는 삭제된 react-native-worklets-core의 prefab 작업을 참조하고, react-native-video 6.19.2가 Media3 1.9.0과 맞지 않아 실패했다. 승인 범위에서 격리한 Gradle 설정으로 해당 작업 의존성만 제외했다. Media3 1.8.0은 CameraX가 쓰는 MediaMuxerCompat가 없어 배포하지 않았다. 최종 런타임은 1.9.0을 유지하고 이번 빌드의 ReactExoplayerView.java에 로컬 재생용 버퍼 인수, LoadControl.Parameters와 playerId를 적용했다. 두 문제는 원본 코드에 남아 있어 다음 릴리즈 빌드 전에 정식 수정·영상 재생 및 카메라 검증이 필요하다.
- **확인** · 버전 일치, 주문 수정·CodePush 관련 Jest 5묶음 92건 통과. 양쪽 서명 설치 파일에서 스테이징 ID, Hermes 98과 DL-17535에서 추가된 reviewOrder·editingSavedOrder 확인. [DL-17535](https://innovaid.atlassian.net/browse/DL-17535)는 Frankie 담당 DL-17527 하위 작업 확인 후 CHECK REQUEST → 진행 중 → Ready for Deploy → READY FOR QA 전환 및 재조회 완료. 댓글·상위 변경 없음.
- **재개** · 스테이징 최신 설치 후 일반 보류 주문 Review Order → 3단계 옵션 변경 → 4단계 재제출, 동일 주문 번호와 기존 첨부·납기 유지 여부를 실제 QA에서 확인한다. 이번 기기 수신·실행·주문 변경은 미검증이다. 개발·상용·CodePush·웹·기공소앱 배포와 Slack 발송은 없었다. 제품 커밋·푸시 없이 전용 폴더 `~/Repository/dentlink-app-dl-17535/dentlink-app`을 `feat/DL-17535@a1d1f3f9`로 복귀했다. 임시 서명 설정·키 연결·Gradle 및 영상 라이브러리 보완은 제거했다. Xcode가 생성한 이 폴더의 ignored .env는 스테이징 상태다. 다음 실행 전 대상 환경을 확인한다.

## 2026-12-15 · DL-17535 치과앱 2.2.7 환경별 CodePush 호환성

- **최종 결정은 배포 보류다.** 사용자는 재빌드를 제외하고 다른 사용자의 앱에 영향이 없을 때만 반영하기를 원했다. 현재 치과앱 스크립트는 같은 환경·OS의 2.2.7에 필수 업데이트를 보내므로 본인 기기나 최신 빌드만 선택할 수 없다. 오늘 Android 개발용 빌드에는 이미 수정 코드가 있다. 개발·스테이징 모두 CodePush와 재빌드를 실행하지 않았고 추가 요청까지 대기한다.
- 치과앱 Staging과 Development는 별도 배포 대상이다. 배포 스크립트는 환경별로 iOS와 Android에 현재 앱 버전을 지정한다. #385 자체는 JS 변경이지만, [#378](https://github.com/Innvoaid/dentlink-app/pull/378)에서 RN 0.82.1 → 0.87.1, Hermes 및 Nitro 등 네이티브 의존성이 바뀌었다. 같은 2.2.7로 구분되는 이전 설치본에도 최신 번들을 보내면 실행 오류 위험이 있다.
- **스테이징**은 12/2 iOS TestFlight 2.2.7(1)·Android Firebase 2.2.7(137)이다. Android APK의 기존 번들은 0.82.1, Hermes 바이트코드 96이며 Nitro 라이브러리와 DL-17535 수정 코드가 없다. iOS는 업로드 일자와 릴리즈 의존성 차이를 확인했으며 설치 파일 내부는 확인하지 않았다. 양 OS 모두 최신 릴리즈를 포함해 다시 빌드·배포하는 것을 권장한다.
- **개발**은 12/15 Android 16:02 KST Firebase 2.2.7(137) APK에서 0.87.1·Hermes 바이트코드 98·Nitro 라이브러리와 DL-17535의 reviewOrder, editingSavedOrder 및 보류 해제 문구를 확인했다. 같은 137인 12/2 빌드와 구분한다. iOS 16:04 KST TestFlight 2.2.7(2)는 등록만 확인했고 변경 포함 여부는 미확인이다. 개발용 최신 CodePush는 양 OS 12/7의 2.2.6 대상 v164다.
- 등록된 빌드와 사용자 설치 여부는 별개다. 배포나 설정 변경은 하지 않았다. 재개 시 개발 iOS 빌드 출처와 기존 동버전 설치본 호환성을 먼저 확인한다.

## 2026-12-15 · DL-17535 치과앱 스테이징 미배포 확인

- [치과앱 #385](https://github.com/Innvoaid/dentlink-app/pull/385)는 12/14 17:36 KST에 `release/v2.2.7`에 머지됐다. `6c5ec5d3`은 조회 시점 릴리즈 최신 커밋 `199beeec`에 포함된다.
- Office Staging의 최신 Revopush는 12/7의 2.2.6 대상 iOS v367·Android v366이다. 최신 설치 빌드는 두 OS 모두 12/2의 2.2.7로 iOS TestFlight 빌드 1, Android Firebase 빌드 137이다. 양쪽 경로 모두 DL-17535 반영 전이다.
- 치과앱만 조회했다. 배포·기기 확인은 하지 않았다. 별도 요청 시 최신 릴리즈와 스테이징 이력, 설치 빌드 호환성을 다시 확인한다.

## 2026-12-14 · DL-17535 웹·치과앱 릴리즈 머지 완료 후 대기

- 사용자가 두 PR을 직접 머지했고 GitHub에서 모두 MERGED로 확인했다. [치과웹 #5056](https://github.com/Innvoaid/dentlink-client/pull/5056)은 `release/v1.97.0`에 `e142f008`, [치과앱 #385](https://github.com/Innvoaid/dentlink-app/pull/385)는 `release/v2.2.7`에 `6c5ec5d3`으로 반영됐다.
- 앱 최종 변경 `a1d1f3f9`까지 CodeRabbit 검토 완료. 기존 4건 모두 해결, 추가 지적 0건. 기공소앱은 별도 작업이다.
- 사용자의 대기 지시로 종료한다. 이번 머지로 실기기 QA 완료나 배포를 판단하지 않는다. QA 이슈나 배포 요청이 오면 해당 제품의 릴리즈 반영분부터 재개한다. 그전까지 추가 작업이나 모니터링은 하지 않는다.

## 2026-12-14 · DL-17535 치과앱 주문 수정 전 상태·담당자 확인

- [치과앱 #385](https://github.com/Innvoaid/dentlink-app/pull/385)에서 `f651c033` 리뷰의 [보류 상태 재조회](https://github.com/Innvoaid/dentlink-app/pull/385#discussion_r4909885123)와 [담당자 변경 시 조기 종료](https://github.com/Innvoaid/dentlink-app/pull/385#discussion_r4909885138)를 재현하고 `a1d1f3f9`로 수정·푸시했다. 주문 번호로 직접 연 보류 주문도 최신 응답을 기다리고, 보류 해제·미지원·조회 실패 시 편집을 막는다. 진입 후 권한 회수 시 종료와 링크에서 미리 조회한 초안 재사용은 유지한다.
- 실제 TanStack Query와 지연된 모의 응답으로 수정 전 4건 실패를 확인했다. 수정 후 관련 Jest 7개 묶음 140건, 변경 파일 ESLint 통과. 전체 타입 오류 21건은 수정 전과 동일하다. 실서버·기기 재검증은 하지 않았다.
- 기존 2건과 이번 2건 모두 답변·해결, 미해결 0건. 마감 시 `release/v2.2.7` 대상 OPEN, 최신 커밋 재리뷰 진행 중이며 동료 승인이 필요하다. 웹은 사용자가 머지했고 앱도 사용자가 직접 머지할 계획이다. 다음 요청 시 앱 최신 커밋 리뷰와 승인 상태부터 확인한다. 머지·배포는 실행하지 않았다.

## 2026-12-14 · DL-17535 CodeRabbit 후속 리뷰

- [치과웹 #5056](https://github.com/Innvoaid/dentlink-client/pull/5056)은 동료 승인 후 `release/v1.97.0`에 머지된 것을 GitHub에서 확인했다. CodeRabbit 지적 0건. 이번 작업에서 웹 코드 변경이나 머지·배포는 하지 않았다.
- [치과앱 #385](https://github.com/Innvoaid/dentlink-app/pull/385)에서 [후속 지적](https://github.com/Innvoaid/dentlink-app/pull/385#discussion_r4909651060)을 재현하고 `f651c033`으로 수정·푸시했다. 주문 번호만 전달된 보류 주문도 Review Order처럼 옵션(3단계)에서 열리고 추가정보(4단계)에서 뒤로 가면 옵션으로 돌아간다. 편집 중 보류 해제 시 종료하며 직접 진입 후 제출하면 같은 주문 상세로 이동한다. 기존 Edit·유형·권한 제한을 유지했다.
- 변경 전 직접 진입 테스트 3건 실패, 수정 후 관련 Jest 7개 묶음 133건 및 변경 파일 ESLint 통과. 전체 타입 오류 21건은 수정 전과 동일하다. 기기 재검증은 하지 않았다.
- 마감 시 두 PR 미해결 스레드 0건. 앱은 `release/v2.2.7` 대상 OPEN 상태로 기존 지적 2건 모두 해결했으며, CodeRabbit 검토 확인 범위는 `17c7280a`까지다. 다음 요청 시 앱 최신 커밋 리뷰와 동료 승인을 확인한다. 실기기 QA·앱 머지·배포는 별도다.

## 2026-12-14 · DL-17535 CodeRabbit 리뷰 처리

- [치과웹 #5056](https://github.com/Innvoaid/dentlink-client/pull/5056) → `release/v1.97.0`. `93c99531d`에서 CodeRabbit 수정 요청 0건, 동료 승인 확인. 웹 저장소의 기존 `reviews.guidelines` 설정 경고는 PR 변경 범위 밖이다.
- [치과앱 #385](https://github.com/Innvoaid/dentlink-app/pull/385) → `release/v2.2.7`. 주문 번호만 전달된 보류 주문도 상세와 같은 수정 유형·권한 검사를 거치도록 `OrderScreen`과 회귀 테스트를 수정해 `17c7280a`로 푸시했다. InstaSmile Vision 분류·상품명과 리메이크 여부·횟수 4건을 재현하고 수정 후 검증했다. 기존 정상 진입과 권한·탐색 포함 7개 묶음 131건 및 변경 파일 ESLint 통과. 전체 타입 오류 21건은 수정 전과 동일하다. 이번 확인은 자동 테스트와 코드 검토로 진행했다.
- [기존 앱 지적 1건](https://github.com/Innvoaid/dentlink-app/pull/385#discussion_r4909401965)은 CodeRabbit의 수정 반영 표시와 답변·해결을 확인했다. 마감 시 두 PR 모두 미해결 스레드 0건, OPEN·MERGEABLE. 앱 새 커밋의 재리뷰는 진행 중이었고 동료 승인이 필요했다. 실기기 QA와 머지·배포는 별도다. 사용자 후속 요청 시 해당 PR에서 재개한다.

## 2026-12-14 · DL-17535 릴리즈 PR 두 건 리뷰 대기

- 12/10에 기록한 릴리즈 머지 완료를 정정한다. GitHub에서 확인한 이전 Draft #5012·#375는 12/8 미병합 종료됐고 후속 구현은 로컬에 남아 있었다. 12/14 두 제품의 기존 `feat/DL-17535`에 커밋·푸시하고 아래 PR을 열었다. 자동 설정 이후에도 두 건 모두 일반 PR, OPEN·MERGEABLE이며 자동 머지는 꺼져 있다. [Jira 정정 댓글 45646](https://innovaid.atlassian.net/browse/DL-17535?focusedCommentId=45646) · Ready for Deploy.
- [치과웹 #5056](https://github.com/Innvoaid/dentlink-client/pull/5056) → `release/v1.97.0`. `0cc32e66b`에서 기존 납기 보존과 주문 전용 WebView 정리, `93c99531d`에서 린트가 지적한 모달 닫기 함수 초기값 수정. PR 20개 파일. 주문 관련 Jest 22개 묶음 257개 통과, 타입 및 푸시 훅 통과(린트 경고 있음). E2E 가드 NO_IMPACT, 실서버 E2E 미실행.
- [치과앱 #385](https://github.com/Innvoaid/dentlink-app/pull/385) → `release/v2.2.7`. 이 릴리즈에는 이미 네이티브 주문 상세가 있다. `70f13121`에서 Edit와 일반 보류 주문의 Review Order → 3단계 옵션 → 4단계 재제출을 복원했다. `1341dfd3`에서 릴리즈를 작업 브랜치에 통합하고 결제·도움말의 공통 WebView 타입을 보존했다. PR 15개 파일. 릴리즈 의존성으로 테스트 77개 통과, 변경 파일 ESLint 오류 0·경고 5. 전체 타입 오류 21건은 동일 의존성으로 릴리즈 원본을 대조해 진단 전문 일치를 확인했다.
- 원격과 로컬 HEAD 및 PR 파일 목록이 일치하고 두 작업본 모두 깨끗하다. 리뷰·실기기 QA, 각 릴리즈 머지와 배포는 남아 있다. QA에서는 iOS·Android 교차 재제출, 첨부·납기·PVS 픽업 및 복수 상품을 확인한다. 사용자 요청 시 해당 PR에서 재개한다.

## 2026-12-10 · DL-17535 FE 구현 종료, QA·배포 대기 (머지 기록은 12/14 정정)

- 치과앱과 치과웹은 합의한 수정 범위의 구현을 마쳤다. 사용자가 릴리즈 머지를 완료했고 개발 서버에서 직접 테스트 중이다. 현재 확인된 추가 FE 구현 항목은 없다.
- 치과앱은 수정 권한이 있는 일반 보류 주문에서만 지원 유형에 따라 Review Order를 표시한다. 리메이크 주문은 생성·수정을 지원하지 않으며 상세·이력은 조회할 수 있다. DEV iOS 보류 주문에서 수정 권한이 있고 리메이크 3회인 경우 버튼이 숨겨지는 것을 확인했다. 별도 개발 중인 기공소앱도 리메이크 생성·수정을 제공하지 않으며 보류 해제는 상태 변경에서 처리한다. [최종 Jira 댓글](https://innovaid.atlassian.net/browse/DL-17535?focusedCommentId=45582) · [Slack 원문](https://innovaidhq.slack.com/archives/C09613TBE5A/p1796871418820169)
- 전용 iPhone 17 Pro Max, Android Medium_Phone(5564), Metro 8135, 치과웹 3535 및 외부 Terminal 창 3개를 종료했다. 다른 세션의 기기·Terminal·Metro 8082는 계속 실행 중임을 확인했다.
- 재개는 사용자가 QA 이슈나 운영 배포를 요청할 때다. 최종 iOS·Android 실기기 교차 검증, PVS 픽업·복수 상품 케이스의 결과는 아직 보고되지 않았다.

## 2026-12-10 · DL-17535 릴리즈 머지 후 개발 서버 QA 진행 중

사용자가 릴리즈 머지를 완료했고, 개발 서버에 올라간 버전으로 직접 테스트 중이라고 공유했다. QA 결과는 확인 중이며 배포는 추후 사용자 결정에 따른다. 아래 로컬 브랜치·PR 상태는 머지 소식 이전 인계 시점의 기록이다.

## 2026-12-10 · DL-17535 치과앱·치과웹 구현 완료, 실기기 QA 대기

- **치과앱** — 기존 네이티브 주문폼을 재사용한다. 상단 Edit는 일반 초안의 저장 단계 또는 NEW의 추가정보(4단계)를 열고, 일반 보류 주문의 Review Order는 같은 주문의 옵션(3단계) → 추가정보(4단계) → 재제출로 연결한다. 최신 주문과 담당 권한을 확인하며 리메이크·InstaSmile Vision은 기존 모바일 제한을 적용한다.
- **치과웹** — 기존 웹 수정 경로를 유지하고, 일반 NEW·보류 주문에서 납기를 바꾸지 않았을 때 기존 치과 현지 시각을 보존한다. 앱·웹 모두 옛 주문 상세/폼 전용 WebView 처리를 정리했다. 결제·도움말의 공통 WebView와 기공소 제품은 별도다. 앱 팀 문서 `docs/migration/order-detail.md`의 OD-014·OD-060·Q9에 후속 동작을 반영했다.
- **확인한 범위** — 최종 핵심 Jest 치과앱 77개, 치과웹 101개 통과. 웹 타입 검사 통과. 앱 확대 검사에서 15/17개 묶음 통과. 헤더의 환자 메모·리메이크 표시 기대값과 상세 화면 테스트의 네이티브 의존성 로드 실패는 기준 main에도 동일했다. 앱 타입 진단 20건도 기준 main과 동일했다. 이전 DEV 교차 검증에서는 단일 디지털 크라운 9000010198·9000010199에서 웹·앱 재조회 시 기존 주문 번호, 변경 색상, 비교한 옵션·첨부·메모·납기 및 `NEW / REVISION_COMPLETED`를 확인했다. 이 결과는 최종 코드의 실기기 검증과 구별한다.
- **소스와 PR** — 기존 `feat/DL-17535` 두 워크트리에 후속 변경이 로컬로 있다. 앱 `/Users/parkjongsun/Repository/dentlink-app-dl-17535/dentlink-app`는 HEAD `0358e1ab`, 병합 중인 main `a29d84bc`다. 웹 `/Users/parkjongsun/Repository/dentlink-client-dl-17535/dentlink-client`는 HEAD `2fdc52167`, 병합 중인 master `d77c0b80d`다. 미해결 Git 충돌은 없다. 앱의 새 WebView 회귀 테스트는 아직 untracked다. 이전 [치과앱 #375](https://github.com/Innvoaid/dentlink-app/pull/375)·[치과웹 #5012](https://github.com/Innvoaid/dentlink-client/pull/5012)는 12/8 미병합 종료됐고 후속 변경을 담지 않는다.
- **Jira** — Frankie의 [DL-17535](https://innovaid.atlassian.net/browse/DL-17535)는 치과앱·치과웹 수정 범위로 제목·본문을 보완하고 개발 완료 전이 `Ready for Deploy`를 적용했다. 검증 범위와 남은 작업은 [댓글 45580](https://innovaid.atlassian.net/browse/DL-17535?focusedCommentId=45580)에 기록했다. 상위 DL-17527은 참고용이며 릴리즈 번호는 미지정이다.
- **직접 확인 환경** — 12/10 인계 시점에 macOS Terminal에서 치과앱 Metro 8135, Android Medium_Phone(5564), 치과웹 3535를 각각 실행했다. iPhone 17 Pro Max와 Android의 Metro 연결, Android의 기존 주문 9000010105 상세(In Review) 복귀를 확인했다. 외부 Terminal 소유를 확인했고 Codex 종료 시험은 수행하지 않았다. 사용자가 직접 확인한 뒤 재개를 요청할 때까지 대기한다.
- **재개 지점** — 최종 코드로 iOS·Android 실기기에서 Edit, 보류 알림 → Review Order → 옵션 한 개 수정 → 재제출 → 웹·앱 재조회를 확인한다. 같은 주문 번호·상태와 기존 옵션·첨부·메모·납기, PVS 픽업 유지/변경, 복수 상품·케이스를 대조한다. 이번 변경의 제품 커밋·푸시·PR과 다음 릴리즈 통합·배포는 사용자 결정 후 진행한다.

## 2026-12-04 · DL-17535 CodeRabbit 리뷰 처리 후 대기

- 12/4 최종 확인. 웹 `2fdc52167`과 치과앱 `0358e1ab` 모두 CodeRabbit의 검토 완료 커밋이 현재 PR head와 일치했다. 신규 수정 요청 및 미해결 의견은 양쪽 모두 0건이다. 치과앱의 기존 세 스레드는 모두 해결됐다. [웹 리뷰](https://github.com/Innvoaid/dentlink-client/pull/5012#issuecomment-7371911405) · [치과앱 재리뷰](https://github.com/Innvoaid/dentlink-app/pull/375#issuecomment-7399738938)
- 웹 [#5012](https://github.com/Innvoaid/dentlink-client/pull/5012)은 수정 지적 0건, master 기준 Draft이며 head는 `2fdc52167`이다.
- 치과앱 [#375](https://github.com/Innvoaid/dentlink-app/pull/375)은 지적 3건을 수정해 같은 브랜치에 푸시했다. `9d95f1d2`에서 선택된 분기의 누락된 필수 옵션만 복원한다. `0358e1ab`에서 옵션 편집 중 보류가 풀리면 상세로 복귀하고, 픽업 예약 변경·취소 후 추가정보로 재진입하면 납기를 다시 선택하게 했다. 각 스레드에 근거를 답변했고 최종 조회 시 미해결 0건, main 기준 Draft다.
- 주문 화면·옵션·권한 관련 Jest 62개 통과. 별도 컴포넌트 검사에서 API 응답을 모의해 픽업 유지·변경·취소 3개 시나리오를 통과했다. 변경 파일 ESLint 오류 0건, 앱 전체 타입 검사는 기존 7건으로 실패했다.
- 다음 릴리즈 전 iOS·Android 실기기에서 핵심 경로와 PVS 픽업·복수 상품/케이스 QA를 진행할 예정이다. 이번 리뷰에서 실기기나 DEV 주문 재제출은 실행하지 않았다. 두 PR은 코드 확인용으로 열어 두고 사용자 재개 지시를 기다린다.

## 2026-12-03 · DL-17535 보류 주문 수정 구현·DEV 검증

- **대기 결정(12/3)** 사용자가 재개를 요청할 때까지 코드 확인용 Draft PR을 유지한다. 현시점에 추가 코드 재검토·전수조사는 계획하지 않는다. 기공소는 DEV에서 주문을 보류하는 테스트 역할이다.
- **재개 지점** 단일 디지털 크라운 주문의 옵션 수정·재제출과 웹↔치과앱 재조회는 DEV에서 확인했다. 다음 릴리즈 전 iOS·Android 실기기로 핵심 경로를 확인하고, PVS 픽업과 복수 상품·케이스 주문에서 변경한 옵션과 기존 값 보존을 검증한다.

- 작업 채팅 `01a23a50-f4eb-7850-a2eb-8e9bbf7ba980`, 사무실 Mac. 다음 릴리즈 대상. 현재 PR은 코드 확인용 Draft이며 릴리즈 통합과 배포는 별도 결정.
- 양쪽 브랜치는 `feat/DL-17535`. 웹 `/Users/parkjongsun/Repository/dentlink-client-dl-17535/dentlink-client` (master `63be5b99e`), 치과앱 `/Users/parkjongsun/Repository/dentlink-app-dl-17535/dentlink-app` (main `1a5e6b46`). 두 checkout 연결, 채팅 기본 경로는 치과앱. 허용된 로컬 env 계승 확인.
- Frankie 하위 DL-17535 진행 중. 상위 DL-17527에는 변경 없음. 양쪽 제품 변경은 각 원격 작업 브랜치에 보관.
- 신버전 치과앱의 일반 보류 주문 Review Order는 기존 ID의 네이티브 옵션 단계로 진입한다. 최초 진입 때 최신 상세·담당 권한을 확인하고, 옵션 저장 후 상세를 재조회해 메모·파일 등 저장 응답에서 생략되는 값을 복원한다. 기존 치과 현지 납기와 저장 옵션을 유지한다. 일반 웹·구버전 앱의 기존 경로, 상단 Edit·리메이크와 미지원 정책을 보존.
- 실제 DEV에서 WEB 최초 제출 주문 9000010198(테스트 API 생성·첨부·제출) → 기공소 보류 → iPhone 17 Pro의 주문 상세 딥링크 → Review Order → 색상 A2→A3 → 재제출. 웹 계정 재조회에서 같은 ID, NEW / REVISION_COMPLETED, 재료·스테이닝·치아·첨부 22722·메모·치과 현지 납기(2027-01-11 21:00) 일치. 1차 QA에서 옵션 저장 응답의 메모 누락 발견, 수정 후 같은 데이터로 재검증.
- DEV Android Dentlink_API_36에서 9000010199(API로 작성한 초안)를 네이티브로 처음 제출 → 기공소 보류 → 홈 알림 → Review Order → 색상 A2→A3 → 재제출. 동일 ID, NEW / REVISION_COMPLETED, 기타 확인 필드 일치. 최초 환자·상품 입력은 API, 기공소 보류는 기공소 DEV 역할 API. 실물 기기 및 운영 배포 없이 시뮬레이터·에뮬레이터 검증. 웹 localhost:3535, 앱 Metro 8135, QA WebView 주소 임시 설정은 제품 소스에서 제거.
- 백엔드 develop 33de7dc9에서 orderClient는 DRAFT 최초 제출 시 설정하며 수정 제출에서 최초 채널 유지. DEV 조회 DTO에 해당 필드가 없어 채널 보존은 코드로 확인. 보류 재제출 상태 전환은 양 OS 모두 DEV 조회로 확인.
- 웹 관련 테스트 54개, 앱 70개 통과. 웹 타입 검사 통과. 앱 타입 검사는 기준 main 1a5e6b46과 같은 오류 7개(5개 파일). 권한·리메이크·ISV·상단 Edit·구버전 경로는 자동 테스트 범위. 테스트용 E.max 정산가 미설정으로 DEV 오류가 있어 기존 Zirconia에서 색상만 변경해 검증했다.
- 웹 교차 검증 완료. 9000010198의 일반 웹 상세에서 In Review, A3, Zirconia, Light, 치아 #4, 메모, 01/11/2027, Medit Link와 Files 탭의 DL17535-QA.png(68 B) 확인.
- 9000010199에서 일반 웹 Review Order → A3를 A1로 변경 → Save Changes → 웹 상세 및 Android 상세에서 A1 확인. 옵션만 바꿔도 기존 웹 저장이 치과 현지 납기를 12/23 정오에서 자정으로 바꾸는 문제를 발견했다. 일반 보류 주문의 기존 날짜·시각을 그대로 제출하도록 수정했다. 같은 DEV 주문을 정오 납기·보류 상태로 다시 준비하고 웹에서 A1을 A2로만 변경해 재제출했다. 웹과 Android(Dentlink_API_36) 상세에서 동일 ID, In Review, A2·Zirconia·Light·Carestream·12/23 확인. DEV 앱 계정 재조회에서 NEW / REVISION_COMPLETED, 치과 현지 2026-12-23 12:00 등 대조한 필드 모두 기대값과 일치. 테스트 코드는 기존 보류 납기와 변경한 날짜 및 초안의 저장 동작을 구분한다.
- 치과·기공소 DEV 테스트 계정은 기존 로컬 보안 저장소를 사용했다. 전용 브라우저는 사용자 로그인 후 같은 인증 세션에서 두 주문을 확인했다.
- Jira DL-17535에 DEV 검증 댓글 45474 기록. 사용자 요청으로 웹 2fdc52167(4파일, 보류 주문의 치과앱 수정 연결과 기존 납기 보존), 치과앱 ffc90f142(8파일, 치과앱 보류 주문 옵션 수정 및 재제출)을 각각 origin/feat/DL-17535에 푸시했다. 원격 SHA 일치와 양쪽 clean 확인. 웹 훅의 Next.js 타입 선언을 생성하고 같은 저장소의 기존 커버리지 기준을 재사용해 커밋·푸시 검사를 통과했다. 이후 사용자 요청으로 같은 브랜치에서 코드 확인용 Draft PR을 생성했다.
- 웹 [#5012](https://github.com/Innvoaid/dentlink-client/pull/5012/files)는 master 기준 1커밋·4파일, 치과앱 [#375](https://github.com/Innvoaid/dentlink-app/pull/375/files)는 main 기준 1커밋·8파일이다. 두 PR의 GitHub Draft 상태, [WIP] 제목, DRAFT 라벨, 원격 head SHA와 변경 파일 일치를 확인했다. 웹 E2E 가드는 기존 일반 웹 경로·저장 요청·상태 검증과 대조해 NO_IMPACT로 통과했다. 이번 PR 생성 때 추가 E2E 실행은 없었다.
- Frankie 하위 Jira DL-17535에 두 PR과 검증 근거를 댓글 45478로 연결했다. 코드 확인을 위해 열어 둔 상태로 다음 릴리즈 지시까지 대기. 릴리즈 버전·머지·배포는 별도 결정.
