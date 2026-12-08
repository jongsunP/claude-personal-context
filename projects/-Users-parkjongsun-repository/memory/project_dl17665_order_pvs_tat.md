---
name: DL-17665 / DL-17671 주문 PVS·픽업 납기 재선택
description: 웹 1.95.0·치과앱 2.2.6 병합, Jira 두 건 완료. 11/27 설치 빌드 대기 종료
type: project
---

11/30 최종 상태는 개인 정본 projects/dentlink-order-pvs-tat-dl-17665.md를 따른다. 아래는 당시 기록이다.

## 현재 — 2026-11-27 스테이징 2.2.7 설치 빌드 미등록 확인

- 최종 사용자: 상황 이해, 정리·메모리 후 대기 지시. 추가 조회/자동 추적/네이티브 업로드/CodePush 재배포 없이 마감, 다음 지시 시 이 상태에서 재개.
- 사용자 확인 요청으로 공식 API 읽기 전용 조회. iOS Dentlink-Stg(6749357071) 최신 **2.2.6(1),11/24 14:34:41 KST**, VALID·내부테스트 중. 앱/버전2.2.7 조회0건(18:32). Android staging 앱 Firebase releases 전체4건·추가페이지없음, 최신 **2.2.6(135),11/24 14:28:58 KST**, release21m2t55bf84h0,2.2.7없음(18:33).
- iOS v364/Android v363 CodePush는 정상 발행·활성 상태였지만 targetBinaryVersion이 정확히2.2.7이라 현재2.2.6 설치 앱은 받을 수 없다. 배포 전 실제 대상 TestFlight/App Tester 빌드 존재를 확인하지 않은 누락을 사용자에게 설명. OTA 발행 성공과 설치가능/수신을 분리한다.
- 다음은 별도 승인 후 release/v2.2.7로 양OS 네이티브 빌드 및 TestFlight/App Tester 업로드·등록 확인. 이번은 조사만, 제품/설정/Jira·업로드 변경 없음. 임의target확대/재배포하지 않는다. 웹완료 사용자보고와 기존 검증한계 유지, 상세는 Git 정본.

## 이전 — 2026-11-27 웹 배포 사용자 확인·치과앱 스테이징 CodePush 완료

- 웹은 사용자 직접 스테이징 배포 완료 보고. 앱은 명시 승인으로 `release/v2.2.7@d6f0079eddcf6966c5c866f94aa3ebe91cc9e517`(PR368 병합18:14 KST)을 배포했다. 기존 main checkout `/Users/parkjongsun/Repository/dentlink-app` clean release를0317f39c→d6f0079e fast-forward, 기능 worktree/branch/cwd 유지. 새 작업 폴더/브랜치·제품 코드 수정 없음.
- 직전 스테이징 소스 대비 납기1파일만 변경, DEV 기기 검증한 e563e7ee와 파일 동일·lock 무변경·버전2.2.7 세 곳 일치. 기존 스크립트 `staging all --mute`, 독립 TMPDIR에서 iOS→Android 순차 번들/Hermes/업로드 성공. 기존1.48MiB isv.mp4 경고 외 실패 없음, Slack 전송 없음.
- Revopush 배포 후 각1회 history 확인: Office Staging target2.2.7 **iOS v364(18:18:14) / Android v363(18:20:14 KST)**, 둘 다 disabled=false·mandatory=true·rollout100·설명d6f0079e. 실제 OTA 수신/스테이징 화면 QA·최종 저장은 미확인. 기존 DEV 실행 증거 재사용, 이번 네이티브 변경 없음·새 크래시 징후 없음. 보류 주문 수정 진입과 신규Retry UI 보류 한계 보존.
- Jira 웹댓글45388/앱댓글45387에 배포 현황만 갱신, 기존 검증 보존·상태/부모/새댓글 변경 없음. 사용자 확인: 2.2.7 스테이징 업데이트 후 주문4단계 PVS 추가/해제·픽업일 변경→납기 미선택→가능일 재선택. 기록 후 대기, 자동 기기수신 추적·Lab/Production/스토어 배포 없음. 상세 hash와 검증은 Git 정본 현재 체크포인트.

## 이전 — 2026-11-27 사용자 머지·스테이징 배포 진행 보고

- 사용자 “머지 및 스테이징 배포중” 보고를 기록. 웹·치과앱 각각의 병합/배포 revision·Actions·CodePush 발행/활성화·화면 반영은 독립 확인하지 않았으며, 배포 완료/스테이징 QA 통과로 확대하지 않는다.
- 기존 구현·PR·리뷰·Jira 정리와 검증 한계는 보존. 제품 코드/PR/Jira 변경·배포 실행·자동 추적 없이 기록 후 대기. 사용자 결과 공유 또는 별도 검증 요청 시 이어간다.

## 이전 — 2026-11-27 코드·PR·리뷰 정리 완료, 머지·배포 지시 대기

- 사용자 최종 요청으로 정리·메모리 후 대기. 의도한 범위의 구현·푸시·웹 PR4987(4파일)/치과앱 PR368(1파일)·기존 CR 의견 정리까지 완료. 마지막 PR 확인에서 둘 다 Open/미병합, 웹53edcdc86·앱e563e7ee 유지. **머지·배포는 사용자가 다시 지시할 때만 진행.** 자동 리뷰/CI/배포 추적·실행 재시작 없음. 기존 worktree/branch/cwd 유지, Lab앱 제외. 앱 기존 주문 수정 진입·최종저장·통합QA 미검증 및 신규Retry UI 보류 한계 보존.
- Jira도 사용자 요청으로 최종 정리(18:12): DL-17665 댓글45388/치과앱 DL-17671 댓글45387의 기존검증·한계는 보존하고 PR미생성 문구를 실제 PR4987→v1.95.0/PR368→v2.2.7·리뷰정리·머지배포지시대기로 갱신, 앱 신규Retry 보류도 기록. 앱 설명의 오래된 배포일정/버전 문장만 제거, 정의 유지. 둘 다 Ready for Deploy 유지, 부모/점수/fixVersion/상태전이/새댓글 없음. 반영 확인 후 대기.

- 사용자 각각 PR 생성 요청으로 [웹 #4987](https://github.com/Innvoaid/dentlink-client/pull/4987) `feat/DL-17665@53edcdc86` → `release/v1.95.0@a320e1358`, [치과앱 #368](https://github.com/Innvoaid/dentlink-app/pull/368) `feat/DL-17665@e563e7ee` → `release/v2.2.7@0317f39c` 생성. 앱 PR 제목/Issue는 DL-17671, 기존 브랜치는 유지. 양쪽 Open/일반PR/미병합/mergeable=true 및 실제 base/head/SHA·파일 목록 확인.
- 후속 Files changed 정리 요청으로 같은 웹 worktree/branch/PR에 최신 release 이력을 병합해 merge commit `53edcdc8663e27d9fe833e9104dddd969de46e22` 일반 push. GitHub Files changed12→4파일 확인. 기존 작업 patch와 바이트단위동일(53추가/2삭제), 이력보존6커밋. 강제push/이력재작성/새branch·worktree/대상release머지 없음. 앱 기존1커밋/1파일(41추가/10삭제) 유지.
- 웹 github-pr/e2e-guard 완료: 읽기 전용 전담 판정 NO_IMPACT. 기존 helper가 픽업 POST→납기 GET 완료 후 날짜를 직접 선택하고 visible/enabled 대기함. ISV/스캐너/보류 주문·Lab 소비자 계약 유지. 전용 PVS 해제·픽업일 재변경 자동 시나리오 부재는 별도 한계. mark/check exit0, E2E 코드변경/실행 없음. PR 본문에 검증과 기존 제한·가드 결과 기록.
- 릴리즈 이력 반영 후 E2E NO_IMPACT 재확인, 새 diff로 mark/check exit0(hash9ec4e8fc...). 필수 commit/push hook도 완료: 릴리즈 jszip 로컬 미설치는 frozen offline install로 해결, Clinic/Lab/Admin 타입 통과, lint 오류0(경고226/203/395), Admin DLOS guard·shared86+92=178테스트·coverage 검사 통과. tracked 추가 변경/훅우회 없음. PR 본문12파일 설명을4파일과 최신 검증으로 갱신. 서버/기기/E2E 재실행·Jira 변경 없음. 리뷰/CI 자동 추적·대상 release 머지·배포 없이 대기. 상세는 Git 정본 현재 체크포인트.
- 사용자 후속 요청으로 원격 PR4/1파일의 전체 patch가 각각 원작업 b536b24fa/e563e7ee와 바이트 단위 동일함 재확인. 추가/누락 없음. PM 댓글45380/45383 재조회: 웹+치과앱 승인, Lab 앱·별도 픽업 자동 납기/팝업 제외. 사용자 댓글45390은 v1.95.0 준비 중 공유이며 머지·배포 근거 아님.
- 앱 CR1건(Minor): 실패 안내/Retry 제안. 공통 QueryCache 오류 토스트는 이미 있으나 이 납기 화면에는 Retry 버튼 없음. 사용자 “요구사항도 아니고 없던 UI면 보류” 결정으로 코드 미변경, 댓글4717438980에 사유/복구 한계 답변 후 thread PRRT_kwDOLCkD4868tM7q resolve. PR 본문에 같은 화면 재시도 미제공·재진입/픽업 변경 필요 한계 기록. 보류한 개선이며 구현 완료 아님. 앱 HEAD e563e7ee·1파일 유지, 새 테스트/실행 없음. 웹 CR은 요청대로 이번에 다루지 않음. 새 지시 대기.
- 이후 사용자 웹 리뷰 요청도 처리: CR1건(Minor, thread PRRT_kwDOJnA7-868tVMD)은 스캐너초안 픽업변경 후 재선택 범위 지적. DL-17665 원문에 스캐너 제외 없음, 치과 PVS·픽업 직접 변경 시 재선택은 요구 범위. 픽업 미변경 최초 진입 자동보정과 ADMIN 처리는 유지. 넓었던 PR의 스캐너 유지 표현을 이 조건으로 정정하고 댓글4717483453 답변·resolve. 제품코드 무변경, 웹53edcdc86/4파일·앱e563e7ee/1파일 유지.
- 실제 날짜 effect/유틸의 작업 전후7조건·14결과 assertion 통과(스캐너 초기·변경·재선택, 일반주문, ADMIN/LAB). React렌더/실제스캐너UI·서버검증 아님. bot리뷰는 이전b536 기반이지만 해당코드는 현재동일; Verify outdated0/5는 QA통과아님. 공용 bot설정/ESLint 환경경고 수정으로 확대하지 않음. 양쪽 기존 의견 각1건 정리, 자동추적·머지배포 없이 대기.
- 마감1회 재확인에서 웹 CodeRabbit도 댓글4717489704로 스캐너 범위를 넓게 해석했다며 지적 철회·resolved 확인. 추가 코드 변경 없음.

## 이전 — 2026-11-27 웹·앱 릴리즈 병합 가능성 확인 후 대기

- 사용자 요청대로 웹/앱 각각 커밋·푸시하고 실행·문서/Jira 정리 완료. PR 미생성, merge/배포 없음. 배포 일정·대상 버전 미정이며1.95.0 반영 결정 없음. 새 지시까지 대기, 자동 추적 없음.
- 웹 feat/DL-17665 @b536b24fa3e2b02baa23c7db7ef64d61efd560c1, 앱 feat/DL-17665 @e563e7ee5d4f41793646194af293b38e7e1510ff. 각각 origin 같은 브랜치 SHA 일치/clean 확인. 제목 모두 `fix: 픽업 조건 변경 시 납기 재선택 처리`, 웹4파일·앱1파일. 기존 master/main 기반·worktree·앱 cwd 유지, 후속PR용 보존.
- 웹 commit hook 타입 Clinic/Lab/Admin 모두 통과, push hook 세 서비스 lint 오류0(경고226/186/396), Admin DLOS guard/테스트·shared77+92테스트·coverage delta0 통과. ignored Next 타입 파일은 next typegen으로 준비. coverage baseline은 검사범위 원본과 무변경 확인 후 프로젝트 명령으로 로컬 생성. 훅 우회/제품설정 수정 없음. GitHub 전송 정체는 일회성 HTTP/1.1·timeout 재시도로 성공, 영구설정 무변경.
- 웹 DL-17665 제목에 [웹] 명시·원문 보존, 같은 부모DL-17654 아래 치과앱 DL-17671 신규 생성(중복없음 확인, Frankie). 댓글45388/45387에 검증·한계·commit·PR미생성·배포미정 기록. 둘 다 Ready for Deploy(개발완료), 부모댓글/점수/배포버전 변경 없음. 앱 브랜치 이름은 같은 작업 연속성 때문에 feat/DL-17665 유지.
- 웹3000/Metro8081/Reactotron9090 종료·listener0, iOS17Pro shutdown/Android5554 종료·booted/devices0, 작업 DeviceHub/adb server도 종료. 사용자 다른 작업 보존. 테스트 픽업 취소, DRAFT9000010141 재검증용 유지. 실제 최종 주문 접수/저장 미실행.
- 웹 신규·수정/iOS·Android 신규 검증 완료 근거는 아래 이력 유지. 앱 보류 주문 Review Order의 Mobile Not Supported 진입 제한은 앱 Jira에 명시. 이후PR 준비 시 웹 E2E가드 및 target release 확인; 별도픽업화면·Lab앱 제외. 정본 상세 문서와 동기화, 메인 자동보고/폴링 없음.
- 11/27 후속 확인만: 웹 release/v1.95.0@55086c9a1 ← feat/DL-17665@b536b24fa는 merge-tree 충돌0, 최종 릴리즈 대비 diff는 이번4파일·53추가/2삭제와 정확히 동일. PR비교5커밋/12파일은 master 과거이력 포함 때문이며 추가8파일의 내용은 이미 release에 있어 실제 병합차이 없음. 수정4파일 release원본=작업부모, 이번커밋만 임시 index 적용검사도 통과. 코드/브랜치/PR/Jira 무변경, PR가드/CI/병합후실행 미검증. 배포일정·release포함 승인 아님, 앱은 별도.

- 앱 최신 release 확인(11/27): 원격 목록의 Office 최신 `release/v2.2.7@0317f39c` ← `feat/DL-17665@e563e7ee` fetch 후 merge-tree 충돌0, tree `ee3f4946b1082bee016b84bf0d09338f920e5291`. release만3/작업만1커밋. PR 비교·최종 병합 모두 OrderAdditionalInfoSection.tsx 1파일·41추가/10삭제이며 이번 커밋 patch와 정확히 동일, 해당 파일 release 원본=작업 부모. 웹 v1.95.0도 앞선 검사 충돌0·최종4파일. 제품 코드/브랜치/PR/Jira/배포 변경 없이 비교 결과를 사용자 채팅에 보고, 개인 기록 저장 후 대기. 병합 후 CI·통합 실행 검증 아님, 릴리즈 반영 승인/일정 확정 아님.

## DEV 화면 검증 이력 — 2026-11-27

- 사용자 화면 승인과 Android Maestro·ADB 사용 승인을 받아 DEV `frankieDevOffice`로 검증. **배포 일정 미정,1.95.0 포함 결정 없음**을 사용자 확인. 웹 origin/master·앱 origin/main에서 각각 만든 `feat/DL-17665`와 기존 worktree 그대로, 제품 추가 수정/commit/push/PR/릴리즈 반영/배포 없음.
- 웹 신규 DRAFT9000010141(케이스 `DL-17665 TAT QA`)와 기존 보류 테스트 주문9000010099에서 PVS 추가/해제 후 납기 미선택·예전 저장값 복원 없음 확인. 신규에서는 픽업11/30→12/1 변경 후 미선택도 확인. 기존 주문은 저장12/17, 픽업12/15 시 새 최소2027/1/6, 재선택1/8 후 해제로 미선택. 픽업 취소·미저장 종료 후 원래12/17/PVS없음/보류상태 유지 확인.
- iOS26.5·Android16에서 같은 DRAFT를 순차 검증: Scan12/10 → PVS추가/픽업11/30 → 미선택/최소12/11, 선택12/18→픽업12/1 → 미선택/최소12/14, 재선택 후 PVS해제 → 미선택. 모두 홈 복귀, 테스트 픽업 취소, DRAFT만 재검증용 유지. 최종 접수/Save Changes 미실행.
- 제한: Android 보류 주문 `Review Order`가 DEV 웹 option 페이지→Mobile Not Supported로 열려 해당 기존 주문의 앱 수정 진입은 검증 불가. 현재 웹 handlerReviewOrder도 직접 option 경로로 이동하며 이번 변경 파일 아님. 다른 수정 진입까지 불가하다고 단정하지 않는다. 별도 진입 문제로 기록, 이번 TAT diff에 확대하지 않음.
- 웹3000/Metro8081 실제 cwd가 각각 작업 worktree임을 확인, Reactotron9090 iOS+Android2개 연결. 기존 DEV debug binary(iOS2.2.5/151, Android2.2.4/134)에 현재 JS 실행, 네이티브 빌드 없음. 확인 중 종료/오류화면 없음, Android crash buffer/당일 Dentlink report0. 전체 앱 무충돌 보장 아님. 서버/기기는 실행 유지, iOS keyboard capture off 복구. Codex 재시작 생존 시험 없음.
- 다음은 사용자 지시 시 제품 commit/PR 준비(앱 제품 카드·릴리즈 대상 경계 확인). 요구 범위 때문에 PM 재질문 불필요. 상세는 정본 문서 최신 체크포인트. 아래는 과거 이력이다.

## 구현 이력 — 2026-11-27 PM 답변 반영

- 사용자 구현 진행 승인 후 [상위 댓글45383](https://innovaid.atlassian.net/browse/DL-17654?focusedCommentId=45383) 확인: Yoonie가 웹+치과앱 적용 승인, 별도 픽업 화면 자동 납기 변경·팝업은 다른 분 배정 예정. 범위 질문 해소. 주문 작성/수정4단계의 PVS 추가·해제/픽업일 변경 시 기존 납기 초기화·서버 날짜 재선택만 구현.
- 웹 worktree `/Users/parkjongsun/Repository/dentlink-client-dl-17665/dentlink-client`, `feat/DL-17665` @023057ab6,4파일 미커밋. 일반 납기 유지 분기는 살리고 픽업 변경 주문만 저장값 복원 방지; 조회중/오류 달력 차단. 앱 worktree `/Users/parkjongsun/Repository/dentlink-app-dl-17665/dentlink-app`, `feat/DL-17665` @dd9fc9a2(origin/main),1파일 미커밋. PVS/픽업 변경 후 초기화·자동 최소일 확정 방지·재조회중/실패 진입 차단. 앱 main/타 작업 보존. create_worktree 첨부/Git/실제경로/persisted cwd 확인, env1개 opaque 상속, lock 변경 없이 설치.
- 실제 웹 컴포넌트/RHF/jsdom23개, 실제 앱 컴포넌트/React Query 훅/React Test Renderer22개 assertion 통과. API/주변 UI stub, 실제 서버·기기 검증과 구분. 새 테스트 파일 미추가. 웹 HEAD/현재 타입검사(Next image ambient 메모리 추가) 모두0. 앱 기존7개 타입오류 동일/새0. 앱 파일lint 통과, clinic 오류0/기존 경고2, shared/ui lint는 Storybook plugin 중복 설정으로 불가. diff check 통과.
- 실제 화면 DEV 웹/iOS/Android 검증 전 화면 사용 승인 질문 상태. 서버/브라우저/기기 실행·업무 API 쓰기 없음. 제품 commit/push/PR/Jira 쓰기/배포 미수행. 다음: 승인 여부 반영해 실화면 검증, 전달 지시 시 앱 제품 카드/release 경계 확인. 정본 상세는 아래 링크 문서. 아래 조사전용/미승인 문구는 이전 이력이다.

## 최초 조사 이력

- 2026-11-27 조사 시작. 사용자도 카드의 뜻을 이해하지 못해 먼저 설명하는 요청이다. 제품 구현/브랜치·commit/push/PR·Jira 쓰기·실행·배포는 미승인.
- Codex 채팅 `01a21b8e-7123-75b0-9688-08e7c882c406`, 실제 gpt-6-astra/xhigh. worktree `/Users/parkjongsun/Repository/dentlink-client-dl-17665/dentlink-client`, detached `023057ab6` 최신 origin/master. persisted cwd/Git 등록 일치, env6개 opaque 상속. 주 checkout/타 작업 무변경.
- DL-17665 본문은 주문4단계 PVS 추가·해제 시 TAT 초기화/서버 날짜 선택 UI. 상위 DL-17654의 주문 수정 시 재선택과 별도 픽업 추가 시 자동지연/+3/+5/팝업을 구분해 조사한다. 회귀는 작성자 기억으로 미확인.
- 정본: `/Users/parkjongsun/Repository/codex-personal-context/projects/dentlink-order-pvs-tat-dl-17665.md`. 메인 공통 파일 동시편집/자동 보고·폴링 없음.

## 조사 결과 — 2026-11-27

- 요청 의미: PVS(실물 픽업)를 추가/해제하면 기존 납기를 비우고 서버 최소일 이후 날짜를 사용자가 다시 선택한다. 예시12/10→픽업 추가→최소12/17에서 자동저장이 아니라 재선택. 상위의 별도 픽업 추가 자동지연/+3/+5/팝업과 분리.
- 웹 신규/수정은 동일 Additional 폼. PVS 체크 handler는 이미 납기를 비우지만, `OrderAdditionalInfoForm.tsx:411` non-DRAFT effect가 서버 최소일 변경 뒤 `order.officeDeliveryRequestAt`을 다시 넣는다. 픽업일만 바꾸는 handler는 납기를 직접 초기화하지 않는다.
- 보존 분기는 DL-16239의 명시 정책(수정만으로 납기 초기화 금지)에 따라 2026-08-31 `1113de8b84` PR4551에서 추가됐다. 단순 코드 삭제/실제 회귀시점 확정은 아님. 일반 수정 보존 + PVS 변경 예외로 최소안 제안.
- 기존 픽업 POST/DELETE 후 GET `/office/calendars/orders/{id}/turnaround-date` 재조회와 최소일 달력/Not selected UI가 있다. 11/27 DEV Swagger HTTP200 계약 확인: turnaroundDate, affectedScopes. 실주문 응답·STG/운영·실화면 미검증. FE 새 +3/+5 계산 근거 없음.
- 모바일웹 폼은 Mobile Not Supported. Office 앱은 WebView 공통이 아닌 별도 네이티브 OrderScreen4단계다. 기존 checkout release/v2.2.7@0317f39c, fetch한 main dd9fc9a2와 조사한 주문 두 파일 동일. 앱은 이전 납기가 최소일보다 빠르면 자동 최소일로 대체하고 삭제 시 비운다. 웹과 동일 버그로 단정하지 않음. 앱 변경/worktree/실행 없음. Lab 웹은 PVS disabled, 관리자 공통 폼 특례 보존 필요.
- 최초 남은 질문(아래 후속으로 갱신): 픽업일 변경과 앱 적용 범위를 제시했으나, 이후 픽업일 변경은 제목상 포함으로 이해하고 앱/상위 별도 픽업 작업 경계를 질문하기로 정리했다. 구현/제품 Git/Jira 쓰기/테스트·실행/배포 없이 조사 마감 후 대기. 초기 개인 정본 기록 c64a5b5, 상세 조사 de5f381 push 완료.

## 재조사·최종 공유 범위 — 2026-11-27

- 사용자 “8/31 작업이 진짜 영향이 맞는지만 한 번 더 조사” 요청. 실제 제품 수정·테스트·서버·브라우저 없이 Git/문서 읽기만 수행. 최신 origin/master=023057ab6 유지.
- 직전2cb1af80c →8/31 1113de8b84 →현재 대조. 해당 폼에서8/31 diff는 non-DRAFT 기존날짜 보존7줄 추가. 기존 납기12/10, PVS 저장 후 새 최소12/17 조건에서 직전은 납기를 비우고, 이후/현재는12/10을 다시 넣고 날짜 비교 전 종료한다. 픽업 저장/삭제 후 재조회·최소일 전달·effect 연결은 직전부터 있었다. **접수 주문에서 너무 이른 기존 납기가 남는 현상의 직접 코드 영향은 확인.** 실제 서버 응답/운영 재현·문제 시작일은 미확인.
- 중요 한계: 이전에도 최소일이 같거나 앞당겨지거나 기존 선택일이 충분히 늦으면 비운 날짜에 저장값이 다시 들어갈 수 있었다. 따라서 PVS 추가·해제/픽업일 변경의 모든 재선택이 예전부터 완성돼 있었다고 단정하지 않는다.8/31 분기 삭제만으로 전체 요구 해결 아님.
- PR4551 metadata 작성자 chajju, release/v1.85.0에8/31 15:29 KST 병합, merge1113de8b84. Jira 실제 하위 DL-16240도 Joy 담당/완료 확인. PM에게는 사람 책임이 아니라 당시 납기 유지 요구가 PVS 변경에도 영향을 준 것으로 설명.
- PM 질문은 **웹+치과앱 포함 여부**, **상위의 별도 픽업 화면 자동 납기 변경·팝업까지 이번 카드 범위인지** 두 가지. 픽업일 변경은 제목상 포함으로 읽고 별도 필수 질문으로 다시 늘리지 않는다. “PM에게 질문 불필요”라는 이전 답은 제품/작업 경계를 누락한 과도한 단정으로 정정했다.
- 상세 근거는 Git-backed 개인 정본의 후속 재조사 결론을 따른다. 코드 변경/추가 실행 없이 다음 지시 대기. 타 세션 개인 문서 변경도 보존.
