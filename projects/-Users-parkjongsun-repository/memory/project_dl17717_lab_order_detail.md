---
name: 기공소 전용 주문 상세
description: 12/18 기공소 주문 상세 웹 #5107·앱 #83 병합. 앱 STG·DEV CodePush 활성. 웹 stage #5108·develop #5109 일반 병합과 배포 시작 확인. 3건 READY FOR QA.
type: project
---

## 12/21 최종 마감

- 사용자가 웹 1.97.0·치과앱 2.2.7·기공소앱 1.1.1의 상용 외 배포를 마쳤다고 확인했다. 상용은 아직 미배포이며 사용자 담당이다. 이 QA 업무는 종료한다. 새 QA가 들어오면 실제 대상 릴리스와 최신 원격을 확인해 새 브랜치로 재개한다. 자동 추적 없음.
- [#5117](https://github.com/Innvoaid/dentlink-client/pull/5117) 튜토리얼과 [#5118](https://github.com/Innvoaid/dentlink-client/pull/5118) E2E·피드백·픽업·홈 호버가 `release/v1.97.0`에 각각 `85a127334`, `1deff5d84`로 병합됐다. 두 PR 모두 마지막 작업 트리와 병합 트리가 일치했다. #5118 리뷰 미해결 0개. 마지막 수정본 전체를 봇이 재검토했다는 의미는 아니다.
- [DL-18048](https://innovaid.atlassian.net/browse/DL-18048)은 기존 완료 상태 유지. [DL-18043](https://innovaid.atlassian.net/browse/DL-18043)은 본인 담당 DL-17321 하위 카드만 제목과 [구현 기록](https://innovaid.atlassian.net/browse/DL-18043?focusedCommentId=45908)을 정리하고 사용자 배포 확인에 따라 READY FOR QA로 이동했다. 기존 설명·첨부와 사람 댓글은 유지했다.
- DEV와 당시 STG 각 104건 통과는 초기 PR 기준이다. 리뷰 보완 후 DEV 22건, 홈 변경 후 17개 테스트와 한·영 5개 폭 검증을 따로 마쳤다. 최종 배포본의 전체 E2E·상용 동작은 별도로 확인하지 않았다.
- 세 전용 워크트리와 로컬 QA 브랜치 4개(웹 `feat/v1.97.0-qa-7`·`feat/v1.97.0-qa-8`, 앱 `feat/v2.2.7-qa`·`feat/v1.1.1-qa-6`)를 제거하고 경로·Git 등록·브랜치 부재를 확인했다. 앱은 고유 커밋이 없었으며 정리 시 원격 릴리스는 각각 `8d203e53e3`, `976ac318a4`였다. 이는 배포 SHA 확인값이 아니다.
- 원본과 환경 파일 8개가 같은지 확인 후 작업본의 실행기·테스트 결과·인증 산출물·가드 기록도 정리했다. 아래 경로와 과거 대기 상태는 작업 당시 이력이다. 원본 체크아웃과 원격 브랜치, 타 세션, 별도 보류 DL-18000·18001은 유지했다.

## 12/21 · [DL-18048](https://innovaid.atlassian.net/browse/DL-18048) 기공소 웹 주문 상세 튜토리얼

- 12/21 KST 생성자 또는 보고자가 본인인 DL 이슈는 한 건이다. DL-17321 하위로 생성자·보고자·담당자 모두 본인, 해야 할 일, 수정 버전 없음. 제목 외 본문·댓글·첨부에 세부 조건 없음. 세 제품의 전용 Git 루트·등록·브랜치·HEAD·원격 릴리즈와 clean 상태를 대조했다. 현재 웹에서 DLOS Tutorial을 사용하는 곳은 기공소 주문 상세뿐이다. 보류한 앱 키보드 이슈와 별개다.
- 웹 `60fa529d3e` 기준 첫 방문은 안내 모달과 말풍선 모두 X·Esc 종료를 막고 재방문부터 허용한다. [DL-17920](https://innovaid.atlassian.net/browse/DL-17920)은 첫 방문 닫기 버튼 숨김 요청이다. `OrderDetailTutorial.tsx`의 방문 조건과 DLOS `Tutorial.tsx`의 cancel·잠금 코드를 분리해 Node에서 네 조건을 모의 확인했다. 첫 방문에 [취소할 수 없는 닫기 요청](https://html.spec.whatwg.org/multipage/interaction.html#close-watcher-request-close)이 오면 네이티브 dialog만 닫히고 React의 안내 상태와 body 잠금 1개가 남는다. 재방문은 두 경우 모두 해제된다. 기존 테스트는 취소 가능한 cancel만 전달한다. 제보 환경의 실제 키 입력과 화면은 미검증이다.
- 사용자 확인. 직접 만든 카드만 의도를 사용자에게 다시 묻고 그 외는 담당 세션이 확인한다. 클릭, 상하좌우 방향키, Enter, Esc는 입력 방법만 다르며 이전·다음·단계 이탈 후 동작은 같아야 한다. 현행 첫 모달의 Enter는 다음을 보장하지 않고 말풍선의 상하는 긴 대상 스크롤용이다. 좌우 단계 단축키는 없다.
- [개별 시안](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=1377-25492)과 [DL-17920](https://innovaid.atlassian.net/browse/DL-17920) 대조. 첫 모달은 다음만, 첫 말풍선 6개 모두 X 없이 이전·다음(끝은 완료), 재방문 예시는 모달·말풍선 모두 X가 있다. 공용 설명의 상시 X보다 이 조건이 우선한다. [첫 말풍선의 이전](https://www.figma.com/file/ym8uOJWIJevDHW3D2FhNNt#2043610301)은 모달로 돌아간다. 배경 클릭·Esc로 종료하라는 디자인 명시는 찾지 못했다. 현행은 배경 클릭을 항상 무시하고 재방문에만 Esc를 X와 같은 종료로 처리한다. X는 이번만 종료하며 다시 보지 않기만 즉시 종료 후 다음 안내도 숨긴다.

### DL-18048 구현 및 검증 · 12/21

- 사용자 승인으로 기공소 웹 `feat/v1.97.0-qa-7@60fa529d3e`에 로컬 수정했다. 화면 모양과 관계없이 방문과 현재 단계로 액션을 정한다. ←·↑ 이전, →·↓·Enter 다음 또는 마지막 완료. Tab으로 고른 버튼은 Enter로 실행한다. 첫 단계는 이전 없음, 첫 방문은 중도 종료 차단, 재방문부터 X·Esc 종료. 배경 클릭은 유지, 다시 보지 않기만 다음 노출까지 숨긴다. 실제로 닫혔다면 원인과 무관하게 안내를 종료한다.
- 수정 전 Chromium에서 모의 주문의 4/7단계에 다른 조작 없이 Esc 연속 입력 시 취소할 수 없는 cancel 이후 창만 닫혔다. 안내 활성과 body 잠금 1개가 남았다. 브라우저 dialog를 강제로 닫는 경우도 양 엔진에서 휠로 이동하지 못했다. 제보가 정확히 이 순서였는지는 모른다. 재방문 Esc 1회는 정상 종료였다.
- Lab OrderDetailTutorial·FeedbackTutorialPopup과 DLOS Tutorial·useTutorialLayout·index 및 양쪽 테스트 7개 파일이다. 첫 단계의 다음 포커스, 배경 클릭 후 입력 유지, 공통 키 처리, 브라우저 close에 따른 상태·잠금 해제를 반영했다. 긴 카드는 휠·터치·Page Up/Down을 남긴다. 기본 smooth 상단 복귀 중 첫 휠 무시도 양쪽에서 확인했다. 기존 DLOS createTutorialScroll을 재사용해 직접 스크롤 시 자동 이동을 멈추고 동작 줄이기·피드백 알림의 기존 이동 방식은 유지했다.
- 실제 소스와 모의 대상의 격리 브라우저 테스트. Chromium·WebKit에서 첫 방문 Esc 연타 차단, 이전·다음·완료·건너뛴 담당자·배경·X·Esc·다시 보지 않기·강제 close·긴 내용·상단 이동 중 첫 휠·모의 피드백 위치 이동을 확인했다. WebKit은 이전 버튼에 직접 포커스 후 Enter, Chromium은 Shift+Tab으로 이전을 선택했다. Firefox는 로컬 실행 권한 오류로 미검증. 실제 DEV 계정·배포본 미확인.
- Lab Jest 19건과 DLOS Vitest 64건 통과. DLOS 타입 정상. Lab 기본 tsc는 새 폴더의 next-env.d.ts 부재로 기존 PNG 타입이 누락돼 설치된 next/image-types/global.d.ts를 검사에만 추가해 5,189파일 진단 0건. ESLint 오류 0·기존 경고 4, Prettier·git diff --check 통과. 제품 커밋·푸시·PR·배포·Jira 변경은 하지 않았다. 다음은 사용자 지시 후 이 웹 작업본에서 계속한다.

### DL-18048 키보드 공통화 · 12/21

- 사용자가 단계·방문별 액션과 입력 방식의 분리 방향을 확인하고, 동작을 유지한 공통화를 요청했다. 웹 `feat/v1.97.0-qa-7@60fa529d3e`의 위 수정에 이어 DLOS `tutorialKeyboard.utils.ts`에 키와 액션 연결, 반복·조합 입력 처리, 첫 모달의 배경 클릭·포커스와 Esc 처리를 모았다. `Tutorial keyboardNavigation`과 `getTutorialModalProps`는 같은 매핑을 쓴다. 다른 화면에서는 단계와 허용할 함수만 지정한다. 옵션을 끈 기존 사용처의 위아래 스크롤은 유지한다. DLOS README 사용 예시 추가.
- 최종 Lab Jest 19건, DLOS Vitest 66건, DLOS와 기공소 웹 일반 타입 검사 통과. 이번에는 next-env.d.ts가 존재해 별도 타입 보완 없이 통과했다. ESLint 기존 경고 4건 외 오류 없음, Prettier·diff 검사 통과. 모의 주문·실제 컴포넌트로 Chromium과 WebKit 각각 11개 시나리오 통과. Firefox·실제 DEV·상용 검증은 별도다.
- 제품 변경은 새 유틸리티 1개 포함 로컬 9파일이다. 향후 커밋할 때 추적 전인 `shared/dlos/src/utils/tutorialKeyboard.utils.ts`도 포함한다. 제품 커밋·푸시·PR·배포·Jira 변경 없음.

### DL-18048 웹 PR 및 Jira 정리 · 12/21

- 사용자 승인으로 `feat/v1.97.0-qa-7`에 `6f2a604c9`를 커밋·푸시하고 [PR #5117](https://github.com/Innvoaid/dentlink-client/pull/5117)을 열었다. `release/v1.97.0@60fa529d3` 대상, 리뷰 가능한 상태, 1커밋·9파일 및 원격과 로컬 일치, 작업본 clean 확인. 앱 변경 없음.
- 이 워크트리에서 Husky와 누락된 치과·어드민 Next 타입을 로컬로 준비했다. 커버리지 기준 파일도 없어 릴리스와 트리가 같은 shared/configs·hooks의 측정값으로 생성했다. 훅 재실행 시 웹 3개 타입, 린트(경고만), 어드민 DLOS 검사, 공통 커버리지 통과. E2E 가드는 주문 안내를 클릭하는 배송·상태·피드백 흐름에 영향 없음. DEV·STG E2E 미실행.
- [DL-18048](https://innovaid.atlassian.net/browse/DL-18048) 본인 담당 하위 카드만 제목·요구사항·구현 댓글 45899를 정리하고 Ready for Deploy를 확인했다. 병합·배포 전이며 별도 지시를 기다린다. 병합 후 이 브랜치를 재사용하지 않는다.

### DL-18048 PR #5117 CodeRabbit · 12/21

- `6f2a604c9` 리뷰의 Major 1건은 첫 진입·이전 복귀 중 창 정리로 안내가 종료될 수 있다는 지적이다. 실제 컴포넌트와 모의 주문, Chromium·WebKit에서 스크롤 600px부터 첫 방문과 재방문을 확인했다. 두 창의 정리 이벤트는 DOM에서 분리된 뒤 도착했고 Strict Mode 재개 시에는 열린 상태였다. 잘못된 종료가 재현되지 않아 제품 동작은 유지했다. 브라우저가 실제로 닫은 안내는 첫 방문도 잠금을 풀어야 한다.
- 테스트 2파일만 `4a2b753e6`으로 푸시했다. 지연된 close 뒤 종료 0회·완료 1회, 실제 FeedbackTutorialPopup의 다음 버튼 Enter 1회, scrollY를 반영한 상단 복귀·직접 스크롤 중단을 검증했다. Lab 20·DLOS 66건과 웹 3개·DLOS 타입, 훅 통과. 린트 경고만 있고 E2E 영향 없음. PR 본문 갱신 및 [답변](https://github.com/Innvoaid/dentlink-client/pull/5117#discussion_r4997302636)·해결 확인. 미해결 스레드 0개, 새 커밋은 마지막 확인 시 봇 검토 중이며 사람 승인 전이다. 병합·배포·추가 Jira 변경 없이 대기한다.

### STG 치과 주문 E2E 3건 · 12/21

- 사용자 병합 및 GitHub 확인. #5117은 `release/v1.97.0@85a127334`에 병합됐다. 사용자 승인으로 같은 웹 QA 워크트리에서 이 커밋 기준 새 로컬 `feat/v1.97.0-qa-8`을 만들었다. 이전 -7은 재사용하지 않는다.
- [Slack 알림](https://innovaidhq.slack.com/archives/C09613TBE5A/p1797818416380159)과 [STG 실행 50708617894](https://github.com/Innvoaid/dentlink-client/actions/runs/50708617894) 확인. #5117 이전 `b2dd00f4d`였고 등록 109, 통과 89, 실패 3, 후속 미실행 6, 허용 제외 11(배송 4010 등), flaky 0이다. 세 번씩 같은 지점에서 실패했다. 주문 FE 회귀 근거 없음.
- [DL-17928](https://innovaid.atlassian.net/browse/DL-17928) 이후 ISV는 치과 웹에서 Product에 앱 안내만 표시한다. 배너 HTTP 200과 화면까지 확인했다. 기존 주문·Step4 검사 둘 다 선택 상품을 기다리다 실패했다. 틀니의 동일한 STG 2929 상품 옵션 응답은 [12/14](https://github.com/Innvoaid/dentlink-client/actions/runs/49272235059)에는 DENTURE_SHADE_GUIDE가 있었지만 12/21에는 없다. 1-6 teeth 선택·가격·다음 버튼은 정상이다. [상품 구성 변경](https://innovaid.atlassian.net/browse/DL-17681)은 확인했지만 색상 제거 주체는 미확인.
- E2E 6파일 변경. instasmile.spec에서 앱 안내 이미지 로드와 선택 상품·Next 미노출, Product 유지 확인. step4-ui-state.spec에서 웹 신규 주문으로 도달하지 않는 ISV 검사 제거, 일반 스캐너 검사는 유지. 기존 ISV 설정 파일 삭제. denture.ts는 DEV 재료·A2와 STG 1-6 teeth를 분리했다. README 및 scripts/e2e-lifecycle.test.js 갱신. 기존 ISV 7개 대신 2개로 DEV·STG 수집 109→104. 새 skip·재시도·판정 변경 없음.
- E2E 타입, 포맷, diff, pnpm e2e:check 252건 통과. 모의 STG 틀니 저장 200 진행·400 오류 유지 확인. 승인받은 실제 DEV 연동 3파일 실행은 첫 로그 필터 오류로 서버 준비 때 중단 후 공식 명령으로 새로 실행했다. `e2e-runs/qa-20261221-order-dev-02/summary.md`와 plan/report/verdict 대조. 13건 중 틀니 4·ISV 3·기본 스캐너 3 통과, 미설정 계정 3 기존 허용 제외, 실패·미실행·flaky 0. 별도 QA 위젯 /api/qa-users 500과 DEV 빈 이름 매핑 경고 관찰. 제품 변경·커밋·푸시·PR·Jira 수정·STG 실행 없음. 다음은 사용자 지시 후 반영하고 STG 전체 결과를 따로 확인한다.

### 12/21 사용자 STG UI 실행 및 허용 제외 개선 조사

- 15:08에 끝난 UI 선택 실행(세션 `2026-12-21T06-01-43-738Z-88e8fd9c`)의 run.json·report.json을 대조했다. 104건 중 93건 통과(ISV 3, 틀니 4 포함), 허용 제외 11건, 실패·flaky·추가 미실행 0건. 공식 STG 전체 검증 판정은 별도다.
- 추천 가입은 기존 `?recommender`와 $250 문구가 현재 경로와 다르다. STG 테스트 계정의 사용자 조회 응답에서 추천 코드 존재·활성 상태를 확인했다. 실제 `/referral/{code}` 진입 후 가입 첫 화면의 초대와 250 크레딧을 확인하는 방안을 제안한다. BP는 현재 일반 가입도 통과하는 검사다. 가입 1단계 진입과 파트너 키 유지까지 검증할 수 있고 실제 BP 귀속 검증에는 유효한 키가 필요하다.
- 배송 첫 주문 7000013623의 옵션 저장은 HTTP 400, 4010이다. Night Guards 2402 옵션 4쌍이 허용 조건과 일치한다. 어드민 상품 가격 변동 내역과 적용 가격표에서 CASE인 Durasoft (Hybrid) 4705·ondo° Standard 7005부터 확인하고 가격이 유효하면 BE 조회 조건을 대조한다. 원인 미확정. 정상화 시 6건 자동 실행 대상이다.
- 스캐너 3건은 미설정 전용 계정·인증·팀 분리와 명시적 제외 해제가 필요하다. 기존 계정 수정·모킹은 피한다. 이번 확인은 저장된 결과와 코드로만 진행했으며 추가 실행·코드·설정 변경은 없다.

### 12/21 STG 우선 E2E 조건부 제외 개선과 실서버 검증

- 사용자는 허용 제외 11건의 개선과 STG 전체·DEV 관련 실서버 검증을 승인했다. 실제 FE 결함은 실행자·재실행과 관계없이 실패해야 한다. 임의 입력·모킹·실패 후 다른 상품 재시도로 성공을 만들지 않는다. `dentlink-client-v1.97.0-qa`의 `feat/v1.97.0-qa-8`에서 E2E·판정기·관련 가이드만 로컬 수정했다. 사용자 UI는 신호 전송 전에 종료돼 선택 결과와 별개로 수정 중 종료 상태가 source_changed로 기록됐다.
- 기본 테스트 계정의 실제 추천 경로·초대 문구·250 크레딧, 실재하는 활성 BP 키의 가입 1단계 URL·세션 유지 검증. 최종 가입·BP 귀속은 범위 밖이다. 기존 추천 그룹 코드 의존성과 불필요한 CI 주입을 제거했다. 기본 스캐너 미설정 3건은 실행별 전용 온보딩 치과에서 결제수단 없이 가능한 Sample case Crown으로 검증하고 정리한다. 설정 3건은 기본 치과의 일반 Crown으로 서버 플랫폼과 표시명을 대조한다.
- 배송은 STG Night Guards 2402의 실제 판매가가 있는 Astron Clear(5630)와 Normal(6890), ondo° Standard(7005), 체크박스(7013) 조합으로 고정했다. 기존 Durasoft 조합도 4010이었고 다른 재료의 가격 유무만으로 원인을 단정하지 않았다. 첫 주문 첫 시도의 정확한 조합과 주문 ID, 응답 400/4010, 치과 2158·기공소 2178을 대조한다. 어드민과 동일하게 optionValueId로 USD 기본가·치과별 판매가 모두 미등록임을 확인한 경우만 배송 6건 제외한다. 등록된 0원은 유효하다. 상품 ID 조회만으로 옵션 두 개 모두 미등록으로 본 초기 결과를 폐기했고 최종 실행은 7005만 미등록이었다. 가격 복구 시 다음 실행에서 배송까지 진행한다.
- Slack에 전달하는 판정은 정상 API 응답의 추천 비활성·활성 BP 없음·위 배송 조건 등 허용한 설정 사유만 경고한다. 미검증 항목이 있으면 staging_full_verified는 false다. 실패·미실행·flaky·확인 불가 응답은 실패로 남긴다. 타입·포맷·git diff --check와 pnpm e2e:check 257건 통과.
- DEV 초기 실패로 빈 치과의 결제수단 제한, 검색창과 신규 입력란의 동일 레이블, DEV 전용 필수 Case Preference와 마지막 입력값의 늦은 폼 반영을 확인했다. 제출 전 주문 요약과 입력 4개 일치를 확인한다. `e2e-runs/qa-1221-dev-3` 가입 6·배송 6 통과, 미설정 진행 1건 실패·후속 2건 미실행. 수정 후 `qa-1221-dev-scanner` 스캐너 6건 통과. DEV 별도 QA 위젯 /api/qa-users 500 로그가 남았다.
- 이전 STG 전체 `qa-1221-stg-full`에서 피드백 7번의 실제 이상 1건, 후속 3건 미실행. 15:41:16 KST 주문 7000013636 PUT에 RATING·KEYWORD·COMMENT·FILE 전송, 200 응답. 직후 동시 GET /office/orders/feedbacks/own에서 size=10은 RATING만, size=1은 RATING과 FILE만 반환했다. 화면 목록은 size=10 응답과 일치해 Tell Us Why가 Edit로 바뀌지 않았다. 이전 사용자 실행 7000013625에서는 양쪽 모두 네 항목이었다. 상세 저장 성공 후 FE가 목록을 다시 읽는 경로와 서버 응답의 일시적 불일치가 확인됐다. 서버 내부 원인은 미확인이다. 재조회·대기·skip으로 가리지 않았다.
- 최종 STG 전체 `qa-1221-stg-final`도 104건 중 94 통과, 1 실패, 후속 3 미실행, 배송 6 허용 제외, flaky 0. 등록 범위·소스·배포 버전 변동 없음. 15:47:21 주문 7000013645의 PUT 200 직후 목록 두 응답 모두 RATING만 있어 Edit 전환에 실패했다. 6분 전 실패했던 7000013636은 이때 같은 목록에 상세 항목까지 내려왔다. 저장 직후 API 응답 불일치는 재현됐으나 서버 내부 원인과 최종 조회 시점은 별도 확인이 필요하다. 같은 배포의 Clinic BUILD_ID는 VtGWKDAp0gJoF4uxI2meR이다.
- 마지막으로 실패와 설정 제외가 동시에 있을 때 Slack 전달용 문구에 둘 다 남도록 변경하고 해당 실측 report·plan·verdict를 재판정해 집계와 실패 유지 확인. 실제 메시지 발송·어드민 변경·제품 소스 수정·공유 저장소 커밋/푸시/PR·Jira 변경 없음. 다음은 STG 7005 판매가 등록과 피드백 직후 서버 응답 및 FE 표시 처리 검토다.

### 12/21 피드백 저장 직후 목록 불일치와 STG 배송 6건 복구

- STG 웹 피드백에서 사용자가 제출하면 FE가 목록·건수를 즉시 다시 조회한다. 주문 7000013636·7000013645는 상세 PUT 200 후 약 2ms 뒤 size=10에 평점만 반환돼 화면에 Tell Us Why가 남았다. 7000013646은 Good으로 수정한 직후 목록이 Bad를 반환해 90초 내내 Bad였다. 이후 다른 실행의 같은 API에서 앞 두 주문은 상세 4항목, 마지막 주문은 Good으로 확인했다. 우선 BE의 저장 직후 조회 일관성을 점검할 사안이다. FE는 이전 응답을 그대로 표시한다. 저장소·캐시 등 내부 원인은 미확인이다.
- 실제 STG에서 입력과 클릭에 사용자 수준의 간격을 둔 주문 7000013646·7000013650·7000013653의 상세 저장은 정상이다. 7000013650은 진단 스크립트의 텍스트 커서 위치 오류로 수정 전 중단 후 같은 주문에 다시 입력해 확인했다. 같은 창에서 평가→Reviewed→상세→수정한 7000013653도 정상이다. 사람이 직접 쓴 환경에서 발생했다고 단정할 근거는 없고 자동 재조회는 동일해 사용자 영향 가능성이 있다. 임시 진단 코드는 모두 복원했고 피드백 테스트의 실패 기준도 그대로다.
- 사용자가 실제 STG 대체 상품 확인 후 반영 승인. 웹 `feat/v1.97.0-qa-8`에서 STG 배송만 Restorations의 배송 가능 Crown(수정금지,회귀테스트용) 2707, #3·Zirconia·A2로 고정했다. DEV 카테고리·상품은 유지한다. STG의 기존 카테고리·상품 env 의존과 Night Guards 4010 허용 제외를 제거했다. 추천과 BP의 확인된 비활성 조건만 허용한다. 어드민 가격·설정은 변경하지 않았다.
- 같은 배송에서 실제 치과 검색, 주문 2건, DHL 송장 발급, 해당 배송의 픽업 요청·취소, 두 번째 주문 추가를 검증한다. 첫 진단은 치과 화면 전용 다중 치아 영문 Pontic 선택과 송장 발급 전 픽업 진입에서 막혔다. 단일 치아와 송장 발급 응답으로 맞췄다. 한국어 취소 버튼과 상태가 같은 문구여서 버튼 노출로 통과하던 위험을 제거했다. 픽업 PATCH 완료 및 해당 ID의 CANCELED와 화면을 확인한다. 실제 진단 배송 7000131954·7000131955의 픽업 3172·3173 취소 확인.
- 최종 `e2e-runs/qa-1221-stg-shipment-final`과 `qa-1221-dev-shipment-final` 각 6/6 통과, 재시도·제외·미실행 0. DEV QA 위젯 /api/qa-users 500 별도. pnpm e2e:check 255건, E2E 타입·포맷·diff 통과. 이전 실패 리포트 재판정도 실패 유지. 배송 반영 후 STG 전체 재실행은 하지 않았다. 제품 코드·커밋·푸시·PR·CI 반영 없음. 피드백에 대한 BE 확인 및 FE 보완 결정은 남아 있다.

### 12/21 웹 FE 보완과 피드백 지연 분류

- 사용자는 변동성 있는 항목도 실제로 실행하고 불확실한 결과를 FE 실패로 알리지 않되, FE에서 처리할 수 있는 문제는 고치도록 요청했다. 치과·기공소 웹 코드 수정까지 승인했다. 서버·어드민 설정은 변경하지 않았다.
- `feat/v1.97.0-qa-8` 치과 웹은 상세 저장 성공 후 서버의 건수·정렬을 유지하고 현재 소속과 같은 주문의 답변을 Reviewed PC·모바일 목록에 반영한다. 다음 조회는 서버가 기준이다. 평가만 저장할 때의 To Review 유지 정책은 그대로다. 기공소 웹은 픽업 취소 성공을 확인하고 이동과 캐시 갱신을 처리한다. 실패 시 성공 이벤트를 발행하던 동작을 없애고 상세에서 재시도하도록 했다. 처리 중 중복 요청을 막는다.
- `08_orderFeedback` 7·8번은 실제 PUT 답변과 직전 상세, 목록, 화면을 대조한다. 같은 주문의 이전 답변과 UI가 함께 남고 상세 재진입에서 수정값을 확인한 경우만 `feedback_list_delayed`로 집계한다. 테스트는 계속 실행하고 통과·실패·skip 집계와 분리한다. 다른 실패가 없으면 경고만 표시하고 전체 검증 완료는 보류한다. 재시도 성공, 응답과 다른 UI, 저장·재조회 오류와 미실행은 계속 실패한다. 이전 STG 웹 `qa-1221-stg-feedback-verify`에서 7번 지연 1건, 나머지 9건 통과, 8~10번 실행 확인.
- 로컬 변경 코드와 DEV 서버를 연동한 `qa-1221-dev-web-feedback-pickup`은 배송 6건 통과 후 피드백 준비 주문에서 DEV Only Design의 필수 수량 Test1 누락으로 1건 실패·9건 미실행이었다. 실제 카탈로그에 해당 필수 수량이 있으면 1개 선택하도록 고쳐 `qa-1221-dev-feedback-catalog` 피드백 10건 통과. DEV QA 위젯의 /api/qa-users 500은 Jira 서버 설정 누락 응답이며 별개다. 웹 Jest 18건(이전 응답·저장 실패·소속 전환·픽업 취소 재시도 등), E2E 검사 257건, 양쪽 웹과 E2E 타입·변경 웹 lint·포맷·diff 검사 통과.
- 마지막 `e2e-runs/qa-1221-stg-web-final`로 배포된 STG 웹의 수집·실행 104건이 모두 일치했다. 배송 6·피드백 10 포함 104통과, 실패·재시도·제외·미실행·반영 지연 0, staging_full_verified=true. 실행 중 소스·버전 동일. Clinic VtGWKDAp0gJoF4uxI2meR, Lab HlmzNC2xFbZfJMFVblImS, Admin 8Ce2ozo5ZOTcwJAaxVChR. 아직 새 웹 코드는 배포되지 않아 이 결과는 기존 STG 웹과 새 E2E 기준이다. 제품 변경은 웹 QA 워크트리에만 있고 공유 저장소 커밋·푸시·PR, 배포, Jira·Slack 변경은 하지 않았다. 이후 커밋·PR 승인 시 웹 코드가 포함되므로 E2E 영향 가드를 확인하고 배포 후 별도 검증한다.

### 12/21 DEV 전체 검증과 웹 PR #5118

- 사용자 요청에 따라 `dentlink-client-v1.97.0-qa`의 변경 웹 코드로 실제 DEV 전체를 한 번 실행했다. `e2e-runs/qa-1221-dev-web-full`의 plan·report·verdict·요약 일치. 수집·실행·통과 104건(배송 6·피드백 10 포함), 실패·재시도·제외·미실행·목록 반영 지연 0. 실행 전후 소스 동일. 별도 QA 위젯 /api/qa-users 500은 기존 Jira 서버 설정 누락으로 남아 있다. 웹 Jest 18건과 E2E 검사 257건, E2E 타입·포맷, 웹 3종 타입·lint(경고만), DLOS·공유 커버리지·E2E 영향 가드 IMPACT_FIXED 통과.
- `feat/v1.97.0-qa-8` 커밋 `91cc4a0ca` 푸시, [PR #5118](https://github.com/Innvoaid/dentlink-client/pull/5118) → `release/v1.97.0`(`85a127334`) 리뷰 가능 상태. 원격 파일 35개·커밋 1개 일치. STG 전체 104건 통과는 기존 배포 웹 + 변경 E2E 기준이다. 병합·배포·Slack/Jira 변경은 하지 않았다. 변경 웹의 STG 검증은 배포 후 별도 진행한다.

### 12/21 웹 PR #5118 CodeRabbit

- [#5118](https://github.com/Innvoaid/dentlink-client/pull/5118) 원본 `91cc4a0ca`의 CodeRabbit 지적 5건(스레드 4개)을 모두 반영해 `f2ecc9bf1`로 푸시했다. 일반 Scan 체크와 선택·드롭다운 검증을 유지한다. 피드백 저장·수정 후 Edit 또는 Tell Us Why 클릭 전 같은 주문의 상세 GET 대기를 등록하고 서버의 평점·키워드·댓글·첨부 ID와 화면까지 확인한 뒤에만 지연을 판정한다. 픽업 취소 성공 후 목록 이동 중 잠금이 풀리는 문제를 수정 전 재현했다. 이동 완료까지 잠금을 유지하고 이동 실패·중단 시 상세를 재조회하며 같은 취소 요청 없이 이동만 재시도한다. SSE 업데이트 내역 변경 없음.
- `e2e-runs/qa-1221-pr5118-review-dev` 로컬 웹 + DEV 연동 22/22 통과(스캐너 6·기공소 배송 6·피드백 10). 수집·실행 일치, 실패·재시도·제외·미실행·목록 지연 0. Lab 픽업·업데이트 내역 단위 28건, E2E 검사 258건, 타입·lint·포맷·DLOS·커버리지·영향 가드 통과. 기존 QA 위젯 /api/qa-users 500과 공용 .coderabbit.yml의 reviews.guidelines 인식 경고는 별도다.
- 원격 PR head·base 확인, 4개 답변과 해결 상태 확인. 마지막 조회 시 미해결 0개, 새 커밋 CodeRabbit 검토 pending. PR 열림, 새 STG 전체 실행·병합·배포 없음. 별도 요청 전 추가 추적하지 않는다.

### 12/21 기공소 홈 주문 현황 [DL-18043](https://innovaid.atlassian.net/browse/DL-18043) · [#5118](https://github.com/Innvoaid/dentlink-client/pull/5118)

- DL-17321의 사용자 담당 하위 QA. 사용자는 난이도·영향이 작으면 진행 중인 #5118에 별도 커밋으로 함께 반영하고 디자인을 따르도록 승인했다. 연결된 Figma ym8uOJWIJevDHW3D2FhNNt 206:32027 두 유형의 Default→Hover, icon/chevron_right Regular 34:2432 도형과 색·간격을 확인했다. 실제 화면은 배경만 바뀌었다. 기공소 웹 DashboardOrderStatus에서 기존 공용 SvgChevronRight 16px, DLOS neutral.cool[200] 배경, mono[900] 화살표를 적용했다. 새로운 주문 6px·범례 6개 8px 간격. 긴 영문 범례는 아이콘 폭과 간격을 먼저 확보했다. 기존 상태명 색·조회·이동·막대 툴팁은 유지했다.
- 실제 컴포넌트와 Pretendard, 예시 건수를 사용한 격리 Chromium에서 1024·1240·1440·1441·1920 폭 한국어/영어의 hover 전후, 7개 버튼별 아이콘·색·간격·높이·클릭 결과 확인. 1441 영문 줄바꿈으로 높이가 바뀌던 경계를 수정 후 재확인. 관련 Jest 17건과 타입·lint·포맷·영향 가드·푸시 훅 통과. 이번 변경은 홈 UI와 테스트 두 파일이고 기존 E2E 대상에 변화 없음. 전체 서비스와 STG에서 재실행하지 않았다.
- `feat/v1.97.0-qa-8`의 `78888bc67` 푸시, 원격 #5118 제목·본문에 DL-18043 반영. release/v1.97.0 대상, 3커밋·37파일, 열림·병합 가능 확인. PR까지 진행했고 병합·배포·Jira 변경은 하지 않았다.

12/21 전담 QA는 종료했다. 최종 기록은 `projects/dentlink-release-qa-20261221.md`에 있다.

## 2026-12-18 · 15:08 KST 웹 스테이징·개발 배포 시작 및 QA 인계

- 사용자가 명시한 배포 순서는 본인 [#5105](https://github.com/Innvoaid/dentlink-client/pull/5105)·[#5106](https://github.com/Innvoaid/dentlink-client/pull/5106)과 동일하다. QA → 릴리즈는 스쿼시, 원격 stage·develop은 삭제 후 최신 master 기준 재생성, release/v1.97.0 → 각 환경은 일반 병합. 기존 치과 E2E 영향과 이번 기공소 QA의 영향을 구분한다. 해당 영향을 알린 뒤 사용자가 기존 방식대로 진행하도록 정정하여 릴리즈 전체 가드는 IMPACT_ACCEPTED로 기록했다. 검토된 기존 장애의 재확인 때문에 이번 웹 배포를 다시 보류하지 않는다. 새 코드 회귀·다른 작업 혼입·미승인 E2E 변경은 별개다.
- 단독 변경·보호·연결 PR 없음 확인. 기존 stage 455dc48a7, develop 9d8cbc674를 각각 로컬 refs/recovery/{stage,develop}-before-v1.97.0-dl17717-20261218에 보존했다. 원격 SHA 일치 조건으로 두 브랜치를 삭제하고 미존재 조건으로 최신 master d77c0b80d에서 재생성했다.
- [stage #5108](https://github.com/Innvoaid/dentlink-client/pull/5108) 0caeda15a, [develop #5109](https://github.com/Innvoaid/dentlink-client/pull/5109) a8fe3d32a 순서로 일반 병합. 각 PR 569개 파일 일치. 최초 300개에 기공소 206·치과 18·관리자 61개 경로 포함. 두 커밋 모두 부모는 master d77c0b80d 및 release/v1.97.0 b76f3a5d5이고 릴리즈와 트리가 같다.
- GitHub Actions 최초 확인. STG [기공소](https://github.com/Innvoaid/dentlink-client/actions/runs/50237516250)·치과 50237516217·관리자 50237516289 실행 중. DEV [기공소](https://github.com/Innvoaid/dentlink-client/actions/runs/50237526025)와 관리자 50237526087 대기열, 치과 50237526110 실행 중. 모두 실제 병합 SHA의 push 실행이다. 최종 성공, 서비스 반영 및 별도 E2E 결과는 미확인. 추가 자동 모니터링 없음.
- 기공소앱 STG·DEV CodePush 활성화 완료. 치과앱 대상 없음. DL-18026·18027·18029 담당 하위 세 건만 READY FOR QA 전환 재확인. 기록용 댓글 45868~45870 유지. 키보드 DL-18000·18001은 별도 보류. 다음 사용자 지시나 신규 QA 때 재개한다.

## 2026-12-18 · 14:55 KST 양쪽 QA 병합과 웹 배포 전 영향 검토

- [웹 #5107](https://github.com/Innvoaid/dentlink-client/pull/5107) 및 [앱 #83](https://github.com/Innvoaid/dentlink-lab-app/pull/83)은 각각 직전 릴리즈 `92a8d8a16`, `0cd38b3`에서 분기. 14:28:20 웹 최종 푸시 20분 후 14:48:28 재확인. 웹은 CodeRabbit 최신 커밋 검토 완료, 2건 해결. 앱은 검토 실행 근거 없음, 미해결 리뷰 없음. 신규 Jira·Figma 추가 요청 없음. 보류 키보드 제외. 명시 승인으로 두 PR 관리자 스쿼시 병합. 웹 `63ee8a92c` → `release/v1.97.0@b76f3a5d5`, 앱 `3fbcd1f` → `release/v1.1.1@0c64eae`, 각각 단일 부모와 트리 동일 확인.
- DL-18027 웹·앱 검토 중 리메이크의 희망 배송일이 다르면 일정 → 리메이크 요청 → 현재 회차 이력 → 주문 공통 날짜 순으로 표시. 모의 응답에서 수정 전 불일치 재현 후 요약·달력 및 이전 회차 제외 확인. 웹 110건, 타입 검사 3서비스와 push 훅 통과(기존 경고 있음), 앱 128건. CAD의 나머지 아이콘은 기존 앱 WebView 분기에만 해당해 유지. Jira 45869 기록용 댓글에 우선순위 반영.
- 기공소앱 1.1.1 스테이징 iOS v97·Android v96 → 개발 iOS v63·Android v62 필수 활성화 100%. 개발에는 #82 포함. 실제 단말 수신·실주문 미확인. 치과앱 배포 대상 없음.
- 웹 증분 8개 파일 E2E NO_IMPACT. master부터 릴리즈 전체 569개 파일은 IMPACT. [12/17 STG 실행](https://github.com/Innvoaid/dentlink-client/actions/runs/50033885794) 89 passed·3 failed. 치과 ISV가 [#5081](https://github.com/Innvoaid/dentlink-client/pull/5081)에서 앱 안내로 바뀌어 instasmile·step4-ui-state가 .selected-products를 찾지 못함. denture 색상 드롭다운도 대기 실패, 원인 미확정. 이전 stage/develop 모두 `92a8d8a16`와 같은 트리. 이번 QA와 별개다.
- 사용자는 원격 stage·develop을 최신 master로 재생성 후 릴리즈 배포 승인. e2e-guard 4단계에 따라 ISV 영향 처리 선택을 사용자에게 질문한 상태. 웹 원격 두 브랜치는 변경하지 않음. 수락 시 기존 E2E 영향만 명시해 IMPACT_ACCEPTED 기록 후 진행. 원격·동시 PR·rules·보호·diff 재검사 및 이전 SHA 복구점, 기대 SHA 삭제와 미존재 조건 재생성, 릴리즈 → stage와 develop 일반 병합, 최종 푸시 SHA 기준 각 배포 시작만 확인. 이전 stage `455dc48a7`, develop `9d8cbc674`, master `d77c0b80d`. 세 카드 모두 웹 포함이므로 DL-18026·18027·18029는 Ready for Deploy 유지, 웹 반영 뒤 하위 담당 여부 재검증 후 READY FOR QA 전환. 별도 추가 모니터링 없음.

## 2026-12-18 · 14:54 KST 기공소앱 5차 QA #83 병합 및 CodePush 완료

- [앱 #83](https://github.com/Innvoaid/dentlink-lab-app/pull/83) 스쿼시 병합 후 기존 앱 작업 폴더의 `release/v1.1.1`을 `0c64eaeb94734d8fa6e4dc6a753ab71a381686b9`로 fast-forward했다. QA 최종 `3fbcd1f`와 트리 동일, 배포 후 로컬·원격 일치 및 clean 확인. DL-18026 상단 배너 및 DL-18027 리메이크 일정·이력, 동일 회차 희망일 우선 반영. 개발 이전 활성본 `ed4ccbc` 대비 [#82 홈 제목·링크톡 서포트](https://github.com/Innvoaid/dentlink-lab-app/pull/82)도 포함된다.
- `yarn codepush-force:staging --mute` iOS v97·Android v96 활성 확인 후 `yarn codepush-force:dev --mute` iOS v63·Android v62 완료. 각 스크립트 iOS → Android 순차 실행, 종료 코드 0. 네 건 모두 Revopush 대상 1.1.1, 설명 `release/v1.1.1@0c64eae`, 필수·활성·100% 확인. Slack 발송·네이티브 빌드·상용·스토어 없음.
- 병합 전 관련 Jest 128건·React 모의 렌더 10건 통과. 네이티브·의존성 변경 없음. 실기기 OTA 수신과 실주문·운송사 응답은 미확인. 필요 시 취소 사유와 배너, 검토 중 리메이크 희망일·PVS와 이전 배송, 제작 중 선발급 조회를 구분한다. Jira와 최종 통합은 웹 담당. 다음 앱 QA는 사용자 요청 시 최신 릴리즈 기준 새 브랜치로 진행한다.

## 2026-12-18 · 신규 QA 3건 · [웹 #5107](https://github.com/Innvoaid/dentlink-client/pull/5107) / [앱 #83](https://github.com/Innvoaid/dentlink-lab-app/pull/83)

- 14:03 KST 기준 웹 `feat/v1.97.0-qa-6@3facd59f8` → `release/v1.97.0@92a8d8a16`(기존 DL-17717 워크트리), 앱 `feat/v1.1.1-qa-5@c9bd202` → `release/v1.1.1@0cd38b3`. 두 PR 모두 Ready for review, 충돌 없음. 사용자가 병합·배포할 때까지 대기한다.
- [DL-18026](https://innovaid.atlassian.net/browse/DL-18026) 웹 `80bf4b6a3`, 앱 `16430b2`. 취소 주문에서는 상단 디자인·시술 승인 배너만 숨긴다. 취소 사유, 리메이크 승인 이력 및 CAD 조회 유지.
- [DL-18027](https://innovaid.atlassian.net/browse/DL-18027) 웹 `99ba09a84`·`5301d2b7b`, 앱 `c9bd202`. 실물 리메이크 NEW는 기존 요약이 별도로 빼던 최근 조회 가능 출고 운송장도 이력에 포함한다. 요약·달력은 희망 배송일과 현재 리메이크 픽업일만 사용한다. 원주문 PVS 날짜를 대신 쓰지 않으며 날짜로 배송 회차를 추정하지 않는다. 제작 중 운송장 선발급 경로 유지. 해당 STG 주문 7000004653은 로그인 필요로 실제 응답·운송장 ID·1/12 귀속 미확인.
- [DL-18029](https://innovaid.atlassian.net/browse/DL-18029) 웹 전용 `3facd59f8`. 접힌 피드백 DLOS Primary/100 hover, 추가금 안내는 이전 시안 12px보다 최근 Jira 우선으로 body3 13px, 주문상세 CAD와 피드백은 20px ChevronDown 공유. 레거시 CAD는 그대로 둔다.
- 웹 Jest 109건, 3서비스 타입 검사, 변경 파일 ESLint·Prettier 및 push 훅 통과(전체 lint 경고 있음). E2E 영향 NO_IMPACT, 실데이터 E2E 미실행. 로컬 모의 화면에서 이력 4건과 선택 운송장 연결, PVS 유무, 펼침·접힘·아이콘·색·크기 확인 후 종료. 앱 Jest 127건 및 모의 렌더 8건. 실제 기기와 운송사 조회 미실행.
- 담당 하위 3건만 Ready for Deploy 및 기록용 댓글 45868·45869·45870 저장 확인. Jira 알림함·신규 카드·댓글과 웹·앱 Figma 최신 댓글 대조. DL-17978은 디자이너 확인 후 완료, 새 관리자·기타 담당 요청 없음. 사용자 지시로 키보드 DL-18000·18001 보류 유지. 이후 요청 시 병합·배포 여부부터 재확인한다.

## 2026-12-18 · DL-17718 기공소앱 주문 상세 5차 QA [PR #83](https://github.com/Innvoaid/dentlink-lab-app/pull/83)

- **DL-18027 후속 `3fbcd1f`** — 웹 리뷰의 날짜 우선순위 문제를 앱에서도 재현했다. 실물 리메이크 NEW 희망일은 turnaroundDate → officeRemakeDeliveryRequestAt → 같은 회차 deliveryRequestAt → officeDeliveryRequestAt 순이다. 앱 #83 본문·HEAD 갱신, Jest 128건·모의 렌더 10건(배송 요약·달력 포함) 통과. 앱 자체 리뷰·댓글은 당시 0건이며 CodeRabbit 완료 근거 없음. 후속 통합 확인은 웹에서 담당한다.
- #81 병합 후 기존 `worktrees/dentlink-lab-app-dl-17718`에서 최신 `origin/release/v1.1.1@0cd38b3` 기준으로 `feat/v1.1.1-qa-5` 생성. 두 건 각각 커밋·푸시, 같은 릴리즈 대상 Ready PR #83. 로컬·원격·PR head `c9bd202` 일치, 변경 4파일. 후속 앱 QA는 열려 있는 동안 같은 PR에 누적한다.
- [DL-18026](https://innovaid.atlassian.net/browse/DL-18026) `16430b2` — 취소 후 승인 데이터가 남아도 상단 디자인·시술 승인 요청 상태 배너는 숨긴다. 취소 사유, 보류, 리메이크 이력과 CAD 조회는 유지한다.
- [DL-18027](https://innovaid.atlassian.net/browse/DL-18027) `c9bd202` — 실물 리메이크 검토 중(NEW, isRemake 또는 remakeCount 양수)에는 희망 배송일, 리메이크 픽업일만 기존 일정 상자와 달력에 표시한다. 원주문 additional.pickUpDate·officePickUpAt은 제외하고 remakePickUpAt 또는 회차가 일치하는 이력의 pickUpAt을 쓴다. 출고 목록은 회차가 없어 날짜로 추정하지 않는다. 기존 요약으로 빠졌던 발급 운송장도 이전 배송에 남긴다. 승인 대기 예정일·제작 중 선발급·출고 후·디지털은 유지한다.
- 변경 전 두 건에서 각 2개 회귀 검사가 실패했다. 수정 후 관련 Jest 127건, 변경 파일 타입·ESLint·Prettier·diff 검사 통과. 임시 React 모의 렌더 8건에서 취소/보류와 이력, 배송 지연 응답·이력 열기/접기·상세 ID/외부 링크 연결·제작 중 선발급을 확인했다. 배송 대상 192개 조합 확인, 비대상 4,128개 조합은 릴리즈와 동일했다. 실기기·운송사 실조회 및 제보 STG 주문 7000004653 실제 응답은 미확인. Jira는 웹 담당, DL-18029 웹 전용. 앱 병합·배포 없음.

## 2026-12-17 · 19:27 KST 기공소 주문 상세 웹·앱 FE 작업 마감

- Jira DL-17321·DL-17290 직속 본인 담당 전체 54건은 완료 45건, READY FOR QA 9건이다. 전체 집계에는 별도 업무도 포함된다. 주문 상세 웹·앱과 연관 피드백 범위에서 미처리 요청, 결정 대기, 추가 개발 또는 배포 대기는 없다. QA 대기 9건의 마지막 댓글을 확인했다. QA 통과 여부는 별도다.
- QA 대기 9건은 DL-17935·17959 피드백 배치, DL-17973 리메이크 추가금, DL-17978 피드백 기본 펼침, DL-17988 Android 글자 잘림, DL-18012 디자인 건너뜀, DL-18013 다시 보지 않기, DL-18014 앱 피드백 위치, DL-18016 공휴일 크기다. [DL-17978](https://innovaid.atlassian.net/browse/DL-17978?focusedCommentId=45823) 정책은 반영되어 답변 대기에서 해제했다.
- [DL-17959](https://innovaid.atlassian.net/browse/DL-17959?focusedCommentId=45738)와 [DL-17935](https://innovaid.atlassian.net/browse/DL-17935?focusedCommentId=45854)를 Jira에서 상호 연결하고 양쪽 기록을 보완했다. 웹·앱 최종 배치는 DL-17935 기준이다. DL-17988이 재발하면 아래 분리 원칙을 적용한다.
- [웹 #5104](https://github.com/Innvoaid/dentlink-client/pull/5104) 5차 `92a8d8a16` 병합·사용자 배포, [앱 #81](https://github.com/Innvoaid/dentlink-lab-app/pull/81) 4차 `ed4ccbc` 병합·스테이징/개발 CodePush 활성화까지 완료. 양쪽 병합 및 작업 폴더 미커밋 변경 없음 확인. 이번 마감에서는 배포·기기 검증을 다시 실행하지 않았다.
- 정기 조회 없이 사용자 추가 QA 요청까지 대기한다. 다음 수정은 대상 제품의 최신 릴리즈에서 기존 작업 폴더에 새 QA 브랜치와 PR을 만들어 누적한다. 링크톡 스티키 실험은 기존 보관 상태 유지.

## 2026-12-17 · DL-17988 재발 시 별도 이슈로 분리

- [DL-17988 기록 45819](https://innovaid.atlassian.net/browse/DL-17988?focusedCommentId=45819)에 사용자 결정 추가. READY FOR QA 유지. Android 공용 Typography 보정(`a66aedb`) 이후에도 기공소앱에서 끝 글자 잘림·예기치 않은 줄바꿈이 남거나 재발했다는 피드백이 오면 주문 상세 QA에서 계속 추적하거나 보정을 누적하지 않는다. 주문 상세 외 알림 설정·밀링 목록에도 발생한 이력이 있어 기기·화면·문구 등 재현 정보를 별도 이슈로 분리해 DL-17988과 연결한다. 같은 현상을 다루는 기존 별건이 있으면 재사용한다. 현재 재발 보고나 신규 카드 생성은 없다.

## 2026-12-17 · 기공소 웹 주문 상세 5차 QA 병합·배포 마감

- [웹 #5104](https://github.com/Innvoaid/dentlink-client/pull/5104) 19:13 KST 병합 확인. `origin/release/v1.97.0@562588e25`에서 시작한 `feat/v1.97.0-qa-5@35322154c`와 병합 커밋 `92a8d8a16`의 전체 파일 차이 없음. 웹 배포 완료는 사용자 확인 기준. 배포 환경 별도 점검은 하지 않았다.
- DL-17973·DL-18016 두 건 모두 Ready for Deploy에서 READY FOR QA로 전환 후 재확인. 기존 기록용 댓글 45858·45859 유지. 이번 두 건은 웹만 변경해 앱 추가 배포 없음. 4차 앱 배포 이력은 그대로다.
- 현 차수 종료. 추가 QA 요청 시 같은 워크트리에서 그때의 최신 `origin/release/v1.97.0`을 기준으로 새 QA 브랜치와 PR을 만든다. 예약 조회 없이 대기.
- [DL-17973](https://innovaid.atlassian.net/browse/DL-17973?focusedCommentId=45858) d767917ad. [변경 시안](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=1826-32264)과 45856에 따라 이전 회차만 있어도 목록이 먼저다. 현재 건 → 접힌 이력 → 추가금 등록. 이전만 회차명, 취소·만료는 비활성 아이콘, 등록 시 폼 단독. 웹 본문 시안에 없는 상단 뒤로가기는 기존 앱 동작에서 가져왔다. 입력 전 요청 비활성 유지, 입력 중 취소 가능, 목록 복귀 시 이력 펼침 유지. 데이터가 전혀 없으면 자동 폼. 시안의 예시 요청 건수와 실제 행 수가 달라 실제 배열 길이 유지. 앱은 기존 구현.
- [DL-18016](https://innovaid.atlassian.net/browse/DL-18016?focusedCommentId=45859) 35322154c. 2차 QA에서 주문 상세만 기존 DLDS 달력에 14px을 지정해 공휴일이 일반 16px보다 작아졌다. 지정 및 공용 크기 분기를 제거했다. 공휴일 색상·비활성 및 다른 화면 기본값 유지. DLOS 달력은 자체 크기를 날짜 모두에 사용. 앱은 body1 공통. 유사 수정 시 색상을 맞춰도 크기는 해당 달력의 일반 날짜와 나란히 비교한다.
- 모의 웹 컴포넌트 확인. 패널 400폭 목록 242·764, 폼 약 463(시안 462, 헤더 제외). 뒤로·취소·수량/금액·모의 등록 성공 확인. 12/25·1/1 휴일 숫자 수정 전 14→16px, 색과 선택 불가 유지, 대조군은 계속 16px. 실제 서버 주문 변경·전체 E2E 미실행. 관련 Lab 37·DLDS 28건, 타입 및 푸시 훅 통과(기존 lint 경고). E2E 가드 NO_IMPACT. 임시 서버 종료.

## 2026-12-17 · 18:45 주문 상세 4차 QA 병합과 기공소앱 CodePush

- 사용자가 [앱 #81](https://github.com/Innvoaid/dentlink-lab-app/pull/81)·[웹 #5101](https://github.com/Innvoaid/dentlink-client/pull/5101)을 병합했다. 앱 `release/v1.1.1@ed4ccbc`와 검증한 `87404ef`의 Git 트리가 같다. 이전 배포 이후 DL-17935 피드백 제목·평가·일시 배치와 DL-18014 피드백·리메이크 이력 순서에 관한 TSX 4개 및 테스트만 변경됐다. 네이티브·의존성 변경 없음.
- 기공소앱 1.1.1 스테이징 iOS v95·Android v94 확인 후 개발 iOS v62·Android v61 배포. Revopush에서 네 건 모두 `ed4ccbc`, 필수 업데이트 100% 활성 확인. 사전 양 OS 모의 검증에서 해당 흐름의 새 종료 문제 없음. 실기기 OTA 수신은 미확인. 운영·스토어 제외.
- 웹 `release/v1.97.0@562588e25` 병합 확인. 웹 배포는 사용자 담당, 이번에는 앱 CodePush만 수행했다. Jira 상태 유지. 다음 QA는 요청 시 최신 병합 릴리즈에서 시작한다.

## 2026-12-17 · 18:39 DL-17935 앱 제목 한 줄 보완

- 사용자 확정으로 [앱 #81](https://github.com/Innvoaid/dentlink-lab-app/pull/81)에 `87404ef` 추가. `feat/v1.1.1-qa-4` → `release/v1.1.1`, PR 본문 및 원격 일치, clean. 병합·배포 전. 앞서 제외했던 Android 320 폭의 마지막 글자 줄바꿈을 해결했다.
- `OrderDetailFeedbackSection.tsx`만 변경. 주문·연관 제목과 N은 한 줄로 유지한다. 기본 글꼴과 배지 크기를 유지하고 두 묶음의 최소 간격을 4로 조정해 Android 320에서도 한글 연관 제목·N·Good 3·Bad 2·화살표까지 한 줄에 들어간다. 영문 등으로 더 좁으면 개수 묶음만 아래로 보낸다. 본문은 아래 18:37 정정대로 유지했다.
- [양 OS 모의 캡처](/Users/parkjongsun/.codex/visualizations/2026/12/14/01a272c6-d15c-7913-9406-bf76d60c7c51/DL-17718-QA4/DL-17935/header)에서 한·영 320·375·기본 폭, N·개수 조합 및 접기와 재펼침 확인. 관련 Jest 55건과 파일 ESLint·Prettier, diff 검사 통과. 기기와 Metro 종료. Jira는 웹 세션에서 담당한다.

## 2026-12-17 · 18:37 DL-17935 키워드 줄바꿈 최종 정정

- 앱 세션을 통해 사용자가 웹·앱 모두 피드백 사유를 **키워드 한 항목씩** 이어 배치하는 것으로 재확정했다. 앞줄에 들어가는 만큼 채우고 `Proximal Contact` 같은 항목은 통째로 다음 줄로 이동한다. 일시 묶음은 공간이 부족하면 평가 전체 다음 줄 왼쪽에 둔다. 일반 본문처럼 키워드 안의 공백에서 분리하는 중간 요청은 철회됐다.
- 웹은 [#5101](https://github.com/Innvoaid/dentlink-client/pull/5101) `e0e317a02`가 최종 기준과 같아 이번에 시도한 로컬 변경 두 파일만 되돌렸다. 추가 커밋·PR·Jira 변경 없음. 작업 트리 깨끗함. 관련 Jest 22건 통과. 내장 브라우저에서 실제 웹 피드백 섹션에 모의 한영 데이터로 320·375·420·1112px 확인. 주문번호 유무, 짧은·긴 사유와 일시 배치 확인.
- 웹 제목 글자는 위 네 폭에서 한 줄이다. 320px 한국어 연관 주문에서 화살표가 아래로 가고, 영어는 폭에 따라 건수나 화살표가 아래로 이동한다. 웹은 본문만 요청되어 헤더는 그대로다. 앱의 제목 한 줄 변경은 앱 담당 세션에서 별도로 처리한다.

## 2026-12-17 · 18:29 주문 상세 4차 QA · 웹과 앱 통합

- [DL-17935 기록 45854](https://innovaid.atlassian.net/browse/DL-17935?focusedCommentId=45854) — 사용자 확인과 디자이너 댓글 45852·45853으로 18:06의 시안 차이 해소. 웹·앱 모두 [일반 폭](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=704-15079)과 [좁은 폭](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=1139-30268)이 기준이다. DL-17959 당시 ‘최종안’보다 이번 합의가 우선이다. 카드 글자 배치만 변경. 주문번호가 있을 때만 맨 위 왼쪽, 다음 줄에 평가·키워드와 일시·수정됨·NEW를 양끝으로 정렬한다. 두 그룹이 들어가지 않을 때만 일시 묶음 전체가 다음 줄 왼쪽으로 간다. 고정 기준 너비 없이 실제 폭으로 결정한다.
- [웹 #5101](https://github.com/Innvoaid/dentlink-client/pull/5101) `feat/v1.97.0-qa-4@e0e317a02` → `release/v1.97.0` (기준 ba12b0039). OrderFeedbackItem과 기존 배치 테스트만 수정. DLOS body3 주문번호·일시, body2 키워드와 14px 링크 아이콘. 읽음·정렬·더보기·첨부 로직 유지. Jest 22건·타입·변경 파일 린트·푸시 검사 통과, 전체 린트 기존 경고. 내장 브라우저에서 실제 웹 컴포넌트와 모의 데이터로 한국어·영어 각 12개 사례, 300~1112px 및 줄바꿈 경계·더보기·접기 확인. E2E 가드 NO_IMPACT, 실서버 E2E 생략. 검증 서버 종료.
- [앱 #81](https://github.com/Innvoaid/dentlink-lab-app/pull/81) 피드백 배치와 [DL-18014 기록 45855](https://innovaid.atlassian.net/browse/DL-18014?focusedCommentId=45855) 리메이크 주문 순서 반영. 앱 검증 상세는 아래 항목. 웹은 이미 피드백이 리메이크 이력보다 위에 있다. 두 건 모두 기록용 댓글과 Ready for Deploy 확인. DL-17321·DL-17290 본인 하위 53건 중 진행 중·확인 요청·미착수 없음. 두 PR 원격과 일치, 리뷰 가능, 미병합·미배포. 사용자 요청 시 4차 PR에 추가 QA를 누적한다. 사용자가 병합한다.

## 2026-12-17 · 18:29 기공소앱 4차 QA 피드백

- 기존 앱 전용 `worktrees/dentlink-lab-app-dl-17718`에서 #80 병합 직후의 `origin/release/v1.1.1@4c9cb3c`를 기준으로 `feat/v1.1.1-qa-4` 생성. [앱 #81](https://github.com/Innvoaid/dentlink-lab-app/pull/81) → `release/v1.1.1` 리뷰 가능 상태, 2커밋 4파일과 PR 본문 확인. 로컬·원격 `72a592d` 일치, clean. 병합·배포 전. Jira 기록은 웹 세션에서 통합한다. 후속은 이 PR이 열려 있으면 이어서 처리한다.
- [DL-17935 댓글 45853](https://innovaid.atlassian.net/browse/DL-17935?focusedCommentId=45853) `cd4441d` — 피드백 카드만 수정. 주문번호가 있으면 맨 위에 두고, 평가와 키워드 왼쪽·일시와 수정됨 및 NEW 오른쪽으로 묶었다. 실제 폭이 부족할 때만 일시 묶음을 다음 줄 왼쪽에 배치한다. 키워드별로 구분점까지 묶어 줄바꿈한다. 앱 글꼴과 공용 UI 유지.
- [DL-18014](https://innovaid.atlassian.net/browse/DL-18014) `72a592d` — 본문과 탭을 배송 정보 → 피드백 → 리메이크 이력으로 통일. 주문 상태별 기본 펼침·조회·읽음·노출 조건 유지. 리메이크 이력 및 피드백 유무별 탭 순서 검사 보강.
- 관련 Jest 6개 스위트 110건, 변경 파일 ESLint·Prettier, diff 검사 통과. [양 OS 모의 화면과 기록](/Users/parkjongsun/.codex/visualizations/2026/12/14/01a272c6-d15c-7913-9406-bf76d60c7c51/DL-17718-QA4)은 iPhone 17 Pro DEV 1.1.0·Android API 36 DEV 1.1.1, RN 0.87.1. 실제 카드·화면·탭·리메이크 이력, 배송 등 주변 영역과 통신은 모의. 320·375·기본 폭, 긴 값과 누락, 번호 콜백·더보기·접기 후 NEW 해제, 고정 탭 왕복, 알림 진입 지연·연관만·없음·타 기공소 확인. 실발송·실주문 제외. Android 320 폭에서 N과 건수가 함께 있을 때 카드 밖 연관 제목의 마지막 글자가 다음 줄로 내려가는 것은 변경 전후 동일해 제외. 초기 Android 1.0.5는 RN 0.82.1 불일치와 개발 재로드 시 HostTarget 중복 등록으로 1회 종료되어 결과에서 제외했다. 임시 기기에 1.1.1 재설치 후 위 검증 중 종료 없음. 기기·Metro와 임시 앱 검증 파일 정리.

## 2026-12-17 · 18:06 주문 상세 3차 QA 병합과 앱 CodePush, 웹 피드백 재확인

- [앱 #80](https://github.com/Innvoaid/dentlink-lab-app/pull/80) 사용자 병합. `release/v1.1.1@4c9cb3c`와 검증한 `5cf5280`의 트리 일치. DL-18008·18012 주문 자동 진행 안내와 디자인 단계 건너뜀 관련 문구·번역 7개 파일만 바뀌었다. 기존 검증 107건과 한·영 모의 렌더 결과를 사용했다.
- 기공소앱 1.1.1 스테이징 iOS v94·Android v93 양쪽 확인 후 개발 iOS v61·Android v60 실행. Revopush 이력에서 네 건 모두 4c9cb3c 필수 100% 활성 확인. 네이티브·의존성 변경 없음. 실기기 수신 및 실서버 주문은 미확인. 운영·스토어 제외.
- [웹 #5099](https://github.com/Innvoaid/dentlink-client/pull/5099) 사용자 병합 `release/v1.97.0@f2c8ab13a`. 웹 배포는 사용자 담당. DL-18008·18012·18013의 Jira 전환은 이번 요청에 포함되지 않았다.
- [DL-17935 댓글 45852](https://innovaid.atlassian.net/browse/DL-17935?focusedCommentId=45852) CHECK REQUEST. 웹 주문·연관 피드백 디자인 재확인 요청. [카드 지정 시안](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=706-15363)은 연관 주문번호 왼쪽 위, 평가 행 오른쪽에 일시·NEW. [좁은 폭](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=1139-30268)은 일시가 평가 아래로 이동한다. 같은 화면에서도 주문번호가 없는 예시의 일시 위치가 혼재한다.
- [DL-17959](https://innovaid.atlassian.net/browse/DL-17959) 반영 당시 [최종안](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=1768-36419)은 왼쪽 NEW·일시, 오른쪽 주문번호, 다음 줄 평가다. 릴리즈 `ba12b0039`의 OrderFeedbackItem과 일치하는 배치다. 두 시안 중 우선 기준 확인이 필요하다. 실제 배포 화면 미확인. 조회만 진행해 웹 코드·Jira 변경 없음. 웹 후속 작업 시 최신 `origin/release/v1.97.0`에서 새 QA 브랜치로 시작한다.

## 2026-12-17 · 17:51 주문 상세 3차 QA 추가 반영

- [DL-18012 · 기록 45851](https://innovaid.atlassian.net/browse/DL-18012?focusedCommentId=45851) 웹 `5909e26e9`·앱 `5cf5280` — DESIGN + SKIP만 ‘디자인 단계 건너뜀’으로 변경. 같은 회차 데이터를 쓰는 리메이크 이력에서도 제목 ‘디자인 단계’와 상태 ‘건너뜀’을 한 번씩 표시한다. 일반 디자인 승인과 시술 승인, 클릭 제한은 유지한다.
- [DL-18013 · 기록 45850](https://innovaid.atlassian.net/browse/DL-18013?focusedCommentId=45850) 웹 `1e1b16489` — 재방문 안내에서 ‘다시 보지 않기’를 누르면 즉시 직원별 hidden 저장 후 종료. 기존 다음·닫기 시 저장과 이전으로 돌아가 선택 해제하는 흐름을 대체한다. 일반 닫기는 현재 진입만, 저장 실패 시 이번 안내만 닫는다. 첫 안내, 스크롤 복귀, 12/29 00시 KST 종료 유지.
- 두 카드 Ready for Deploy와 기록 확인. [웹 #5099](https://github.com/Innvoaid/dentlink-client/pull/5099) `feat/v1.97.0-qa-3@1e1b16489` 및 [앱 #80](https://github.com/Innvoaid/dentlink-lab-app/pull/80) `feat/v1.1.1-qa-3@5cf5280` 푸시·본문 갱신, 원격 일치. 둘 다 열림, 병합·배포 전. 추가 QA는 요청 시 기존 PR에 누적한다.
- 웹 관련 Jest 50건, 앱 107건, 한·영 모의 렌더와 변경 파일 린트 확인. 웹 타입·푸시 훅 통과(기존 린트 경고). 앱 타입 오류 22건은 릴리즈 원본과 동일. E2E 가드 NO_IMPACT. 실서버 E2E·기기 검증은 생략했다.

## 2026-12-17 · 17:39 기공소 주문 상세 3차 QA 시작

- [DL-18008](https://innovaid.atlassian.net/browse/DL-18008) · 웹·앱 디자인 업로드 팝업 한·영 안내를 업로드 24시간 후 자동 진행으로 통일했다. 웹의 상태명 삽입과 강조를 제거하고 앱 번역 등록을 갱신했다. Jira 변경 요청은 업로드 안내 문구로 한정했다. 승인·업로드 동작, 남은 시간 배너, 기존 링크톡 메시지와 버튼 조건은 유지했다. [기록용 댓글 45847](https://innovaid.atlassian.net/browse/DL-18008?focusedCommentId=45847) 및 Ready for Deploy 확인.
- 기존 작업 폴더에서 새 누적 브랜치를 만들었다. [웹 #5099](https://github.com/Innvoaid/dentlink-client/pull/5099) `feat/v1.97.0-qa-3@b5cfbc367` → `release/v1.97.0@eb1ee463b`, [앱 #80](https://github.com/Innvoaid/dentlink-lab-app/pull/80) `feat/v1.1.1-qa-3@c551448` → `release/v1.1.1@1b27a0f`. 두 PR 모두 리뷰 가능, 원격과 로컬 일치, 미병합·미배포. 추가 주문 상세 QA는 요청 시 열린 3차 PR에 누적한다. 다른 담당 DL-18007·18009는 제외했다.
- 웹 Jest 33건과 타입 검사·푸시 훅 통과(기존 경고), ESLint 플러그인 충돌로 루트·패키지 설정별 검사, E2E 가드 NO_IMPACT. 앱 Jest 70건, 변경 파일 린트 통과. 앱 타입 오류 22건은 원본 릴리즈와 동일. 한·영 모의 입력으로 팝업 문구와 수동 승인 분기 확인. 실제 기기·실서버 업로드·E2E 미실행.

## 2026-12-17 · 16:51 웹·앱 2차 QA 배포 후 Jira 정리 완료

- [웹 #5089](https://github.com/Innvoaid/dentlink-client/pull/5089) `release/v1.97.0@68a1d4e04`, [기공소앱 #74](https://github.com/Innvoaid/dentlink-lab-app/pull/74) `release/v1.1.1@1b27a0f` 병합 확인. 웹 배포는 사용자가 완료를 알려줬다. 앱은 1.1.1 스테이징 iOS v93·Android v92, 개발 iOS v60·Android v59 활성화 확인. 실기기 수신 여부는 별도다.
- 본인 담당 기공소 주문 상세 하위 카드 5건만 Ready for Deploy에서 READY FOR QA로 전환하고 각 카드 원문과 목록에서 재확인했다. 웹·앱 공통 [DL-17978](https://innovaid.atlassian.net/browse/DL-17978) 피드백 펼침과 [DL-17993](https://innovaid.atlassian.net/browse/DL-17993) 공휴일, 앱 [DL-17988](https://innovaid.atlassian.net/browse/DL-17988) 글자 잘림과 [DL-17989](https://innovaid.atlassian.net/browse/DL-17989) 치과 의사 선택, 웹 [DL-17994](https://innovaid.atlassian.net/browse/DL-17994) 레일 기본 접힘이다.
- DL-17955·17961·17962·17968은 완료 유지. 별도 세션 관리자 카드, 상위 카드, 댓글은 변경하지 않았다. 이번 주문 상세 2차 QA의 Ready for Deploy 잔여 0건. 예약은 종료했다. 새 QA 요청이 오면 두 제품의 기존 작업 폴더를 재사용하고 병합된 PR에 추가 푸시하지 않는다.

## 2026-12-17 · 16:48 기공소앱 2차 QA CodePush 완료

- 사용자 병합 [기공소앱 #74](https://github.com/Innvoaid/dentlink-lab-app/pull/74) `5f65f4a` → `release/v1.1.1@1b27a0f`. 병합 트리 `d1cc940`은 앞서 검토한 결과와 동일하다. 기존 앱 작업 폴더를 릴리즈로 전환해 fast-forward했고 작업 트리는 깨끗하다. 어제 배포한 `f385e20` 이후 네이티브·의존성 변경 없음. 릴리즈에 포함된 링크톡 문의·리메이크 디자인 조회·주문 목록과 대시보드 QA도 함께 반영된다.
- `yarn codepush-force:staging --mute` iOS v93, Android v92 활성 확인 후 `yarn codepush-force:dev --mute` iOS v60, Android v59 활성 확인. 네 건 모두 Revopush 1.1.1 대상, 필수 100%, 설명의 릴리즈와 커밋 일치. 운영·스토어·웹 배포, Jira 변경, Slack 알림 없음.
- 주문 상세 변경은 병합 전 양 OS 모의 화면과 회귀 검사에서 신규 크래시 미발견. 실기기 OTA 수신은 별도다. 실물 확인 시 Android 태블릿의 축소되는 글자 끝과 스크롤 후 고정 탭 터치가 우선이다. 예약 점검은 종료된 채로 두고 추가 QA 요청 시 재개한다.

## 2026-12-17 · 16:30 웹·앱 정기 점검 종료

- 사용자 요청으로 웹·앱 통합 예약을 삭제했다. 앱 전용 예약도 없다. 17시 확인을 포함해 종전 일정은 무효다. 다음에는 사용자 요청 때만 확인한다.
- 16:30 Jira와 PR 기준, 관리자 제외 기공소 주문 상세 FE 미처리 없음. 16:21 웹·앱 Figma와 Jira 활동에도 추가 대상이 없었다.
- **Ready for Deploy 5건** — 웹·앱 DL-17978 상태별 피드백 기본 펼침과 알림 진입, DL-17993 공휴일 표시. 웹 DL-17994 우측 레일 접힌 상태로 시작. 앱 DL-17988 Android 공용 글자 잘림 보정, DL-17989 의사 변경 시 현재 의사 기본 선택.
- **Jira 완료 4건** — DL-17962 웹 CDN 안내 이미지 교체 확인과 캐시 버전 갱신, DL-17961 Android 고정 탭 터치 보정, DL-17955 앱 피드백 알림 이동, DL-17968 피드백 최신순·긴 내용 QA 확인. 기존 스테이징 확인과 오늘 PR에 쌓인 후속 수정의 배포를 구분한다.
- [웹 #5089](https://github.com/Innvoaid/dentlink-client/pull/5089) 4커밋 03b4ab078, [앱 #74](https://github.com/Innvoaid/dentlink-lab-app/pull/74) 7커밋 5f65f4a까지 원격·PR 일치, 작업 폴더 깨끗함. 당시 최신 웹 release/v1.97.0@c7fb74e46과 앱 release/v1.1.1@76e5e12 기준 각각 merge-tree 충돌 없음. 미해결 리뷰 0건. 두 PR 모두 열려 있으며 병합·배포는 사용자 담당이다.

## 2026-12-17 · 13:00 정기 점검 완료

- 11:50부터 13:00까지 DL-17321·DL-17290 하위 본인 담당 48건과 신규 배정·변경·멘션 등 Jira 활동, 관련 알림 메일, 웹·앱 Figma 댓글·답글을 확인했다. Jira 전체 알림함은 커넥터에서 지원하지 않는다. DL-17961·17968은 기획자 완료 확인, DL-17988 기록 외에 추가 조치 없음. DL-17952·17998은 별도 관리자 세션에서 진행 중이며 이 세션에서는 건드리지 않았다.
- 이번 범위의 유일한 변경은 11:57에 답변이 온 DL-17978이다. 사용자 수동 요청과 같은 건으로 한 번만 처리했다. 웹·앱 Figma 신규 댓글 없음. 13:30에는 12:59부터 겹쳐서 확인한다. 17:00 마지막 회차 유지.

## 2026-12-17 · DL-17978 웹·앱 기본 펼침 및 알림 진입

- 웹·앱 모두 [Jira 작업 이력 45823](https://innovaid.atlassian.net/browse/DL-17978?focusedCommentId=45823)과 Ready for Deploy 확인. 두 PR은 열려 있고 병합·배포는 사용자 담당이다.
- [웹 #5089](https://github.com/Innvoaid/dentlink-client/pull/5089) `feat/v1.97.0-qa-2@03b4ab078` → `release/v1.97.0`. 커밋·푸시·본문 확인. 기존 코드에서 취소·진행 중 자동 펼침과 읽음 요청을 재현하고 변경 후 관련 Jest 5개 묶음 40건, 타입·변경 파일 린트와 푸시 검사 통과. 저장소 기존 lint 경고 있음. E2E 가드 NO_IMPACT, 실데이터 E2E 미실행.
- [기준 45815](https://innovaid.atlassian.net/browse/DL-17978?focusedCommentId=45815) · [기공소앱 PR #74](https://github.com/Innvoaid/dentlink-lab-app/pull/74) `feat/v1.1.1-qa-2@384fd96` → `release/v1.1.1` 커밋·푸시·본문 반영. 이전 12/10 기준을 대체한다. 완료(COMPLETED)는 현재 주문 피드백만, 검토 중(NEW)은 연관 주문 피드백만 기본 펼침. 취소 리메이크 포함 그 외 상태는 둘 다 접는다. 기본 펼침 대상이 비어 있어도 다른 영역은 접어 둔다.
- [DL-17955](https://innovaid.atlassian.net/browse/DL-17955) 알림 예외 · `5f65f4a`로 #74 추가 푸시 및 본문 갱신. [PRD 169행](https://github.com/Innvoaid/dentlink-studio/blob/main/workspaces/DL-17290/prd.md#L169)에 따라 푸시·인박스에서 `section=feedback`으로 진입하면 현재 피드백을 한 번 펼친다. 연관만 있으면 기본 조건을 따르고 모두 없으면 이동하지 않는다. 같은 직원·주문의 현재 피드백이 늦게 도착해도 먼저 직접 조작·이탈한 경우에는 열지 않는다.
- [양 OS 모의 검증](/Users/parkjongsun/.codex/visualizations/2026/12/14/01a272c6-d15c-7913-9406-bf76d60c7c51/DL-17718-QA2/DL-17978) — iPhone·Android에서 동일 취소 주문 일반 진입과 알림 재진입, 현재 피드백 지연, 연관만 있는 검토 중·취소, 빈 응답을 대조했다. Android 직접 스크롤 후 자동 펼침·읽음 취소 확인. 실제 주문 상세·피드백 컴포넌트에 모의 라우트·응답·주변 영역을 사용했다. 실제 푸시·인박스 수신과 실서버는 미실행. 관련 Jest 23개 묶음 356건과 변경 코드 ESLint·Prettier 통과, 기존 타입 오류 24건 동일. 웹·앱 알림 진입을 일반 진입과 구분해 검증했다.

## 2026-12-17 · 11:51 추가 QA 확인 및 12:14 후속 정리

- [DL-17961 사용자 재현 댓글 45813](https://innovaid.atlassian.net/browse/DL-17961?focusedCommentId=45813) 확인. 동일 스테이징 주문에서 Android는 스크롤 후 탭이 작동하지 않고 iOS는 정상이다. CHECK REQUEST에서 진행 중으로 전환한 뒤 [기획자가 12:03에 기존 스테이징 동작을 확인하고 완료](https://innovaid.atlassian.net/browse/DL-17961?focusedCommentId=45816)했다. 12:11에 커밋한 미세 이동 시 클릭 취소 수정의 배포 증거는 아니다. 완료를 유지하고 [작업 기록 45818](https://innovaid.atlassian.net/browse/DL-17961?focusedCommentId=45818)만 추가했다. DL-17988은 사용자가 앱에 별도로 요청한 공용 보정 [기록 45819](https://innovaid.atlassian.net/browse/DL-17988?focusedCommentId=45819) 추가, Ready for Deploy 유지. 공통 지침 DEVELOPMENT_STYLE.md의 Existing UI First에 특정 플랫폼 재현 시 원인을 분리하고 범위가 크게 넓어질 때 사용자 결정 후 진행하도록 기록했다.
- 11:51 기준 새 담당 건과 대기 답변 없음. DL-17955·17962·17968은 QA 완료. [DL-17962 45812](https://innovaid.atlassian.net/browse/DL-17962?focusedCommentId=45812) CDN 이미지 교체와 스테이징 캐시 숫자는 구분한다. #5089에 갱신이 포함된다. DL-17952는 관리자 작업이므로 이 세션에서 수정하지 않는다. DL-17978은 기존 기획 답변 대기.
- 예약에 날마다 반복하는 일정은 없다. 12/17 13~17시 한국시간 30분 간격 9회만 실행한다. 첫 회는 11:50부터 조회하고 이후엔 직전 회차와 조금 겹쳐 읽는다. 매회 웹·앱 Figma의 새 댓글·답글, Jira 신규 작업·재배정·멘션 활동·상태 및 기존 완료 건의 변경·사용자 재현 댓글 등을 카드 목록과 별도로 확인한다. 현재 커넥터는 Jira 알림함 전체 조회를 제공하지 않으므로 활동·관련 Jira 알림 메일·원문으로 교차 확인한다. 사용자 브라우저와 읽음 상태는 그대로 둔다. 작업·댓글은 기존 담당 범위에 한정한다.

## 2026-12-17 · 앱 2차 QA 공용 글자 잘림과 Android 고정 탭

- [앱 PR #74](https://github.com/Innvoaid/dentlink-lab-app/pull/74) `feat/v1.1.1-qa-2@fc27b82` → `release/v1.1.1` 열린 상태. 커밋·푸시·본문 반영, 로컬과 원격 일치. 앱에서 Jira 수정, 병합, 배포 없음.
- [DL-17988](https://innovaid.atlassian.net/browse/DL-17988) · `a66aedb` — 사용자가 다른 태블릿 화면에서도 발생했다고 알려 공용 원인과 영향을 대조했다. 800×1340 Android 모의 검증에서 알림 설정 ‘주문 업데이트’(160dpi), 밀링 목록 ‘서울덴탈코리아’·‘지르코니아’(220dpi)도 재진입 시 끝 글자가 잘렸다. RN Text 대조군에도 발생해 DLOS 고유 오류로 단정할 수 없다. Android 휴대폰·iPhone·iPad 표본에서는 같은 증상 미재현.
- 공용 Typography에서 Android `flexShrink={1}`인 글자에 물리 픽셀 1/4의 측정 여유, 오른쪽 정렬은 1px 이동을 상쇄하는 여백을 적용했다. 별도 flex·numberOfLines·maxWidth·좌우 마진·밑줄을 지정한 경우는 제외한다. `fe28c1c`의 주문 상세 중복 보정은 제거하고 첫 주문 안내의 남은 폭 사용은 유지. [모의 화면과 정렬 실측](/Users/parkjongsun/.codex/visualizations/2026/12/14/01a272c6-d15c-7913-9406-bf76d60c7c51/DL-17718-QA2/DL-17988/typography)에서 160·200·213·220dpi의 끝 글자·우측 정렬과 홈·알림·밀링 대표 사용처를 비교했다. JS 보완이며 Lenovo 실기기, 미측정 밀도·문자열·줄바꿈 경계와 공용을 쓰지 않는 화면까지 보장하지 않는다.
- [DL-17961 재오픈](https://innovaid.atlassian.net/browse/DL-17961?focusedCommentId=45813) · `fc27b82` — Android에서 제품 요약 이동 후 의사 정보 탭의 y=124dp 터치를 고정 전 영역 −777~−731dp와 대조해 미세 이동 시 취소했다. 정지 탭만으로 놓치는 증상이다. 앱 내 본문 고정 가로 탭은 주문 상세에 한정되어 기존 제스처 라이브러리의 Pressable을 해당 Android 탭에만 적용했다. iOS·공용 터치·다른 시트·앵커 위치와 기존 짧은 주문 임시 여백은 유지.
- [탭 전후 화면과 모의 이벤트](/Users/parkjongsun/.codex/visualizations/2026/12/14/01a272c6-d15c-7913-9406-bf76d60c7c51/DL-17718-QA2/DL-17961) — 실제 주문 상세 컴포넌트에 모의 주문·인증·API와 미사용 시트 대역을 사용했다. Android에서 1~3px 이동하는 터치와 정지 탭, 짧은 주문과 가로로 넘치는 리메이크 탭, 드래그 미집계를 확인했다. 양 OS에서 본문 스와이프 후 탭 선택과 제품 요약 → 의사 정보 → 피드백 → 배송 정보 이동 확인. STG 실주문·실물 기기 미검증. 주문 상세 Jest 20개 묶음 278건 통과, 기본 Jest 44개 묶음 522건 통과. 기존 App.test.tsx의 RNGestureHandlerModule 초기화 실패와 기존 타입 오류 24건 유지. 변경 파일 ESLint·Prettier·diff 검사 통과.

## 2026-12-17 · 11:28 수동 추가 확인

- [DL-17962 · 45809](https://innovaid.atlassian.net/browse/DL-17962?focusedCommentId=45809) 사용자가 교체된 이미지 표시를 직접 확인하고 READY FOR QA로 전환했다. CDN 원본 교체 이력만 추가했다. 45800은 캐시 버전 변경 기록이다. 기존 상태와 사용자 댓글 유지.

- DL-17321·DL-17290 하위 본인 담당 47건 중 새 QA는 웹 [DL-17994](https://innovaid.atlassian.net/browse/DL-17994?focusedCommentId=45808) 한 건. [웹 Figma 댓글 2050552992](https://www.figma.com/file/ym8uOJWIJevDHW3D2FhNNt#2050552992)과 [레이아웃 안내](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=1154-32748) 대조. 앱 Figma 신규 없음. DL-17978 기획 답변은 아직 없다. 다음 예약은 13시로 유지한다.
- **현재 레일 정책** — 모든 폭에서 패널을 접고 시작한다. 탭 쿼리는 선택만 유지한다. 메뉴·화살표·리메이크 첨부 클릭으로 열며 가용 폭이 1,670px 미만으로 줄 때의 기존 자동 접힘만 유지한다. 창을 다시 넓혀도 자동으로 열지 않는다. 메모 초안, 패널을 옆에 두거나 본문 위에 띄우는 조건은 유지. 공용 DLOS RailLayout의 autoExpand 기본은 그대로이고 주문 상세만 끈다. 과거 1,670px 이상 자동 펼침 기록을 대체한다.
- [웹 PR #5089](https://github.com/Innvoaid/dentlink-client/pull/5089) `feat/v1.97.0-qa-2@17cb883fc` 푸시·본문 반영, Jira 기록 45808·Ready for Deploy 확인. 기존 코드에서 1,920px 최초 열림 재현 후 Jest 37·DLOS Vitest 1·타입·푸시 검사 통과, 기존 린트 경고 있음. 로컬 Chromium의 DLOS 모의 레일 1,190·1,669·1,670·1,920px에서 열기·접힘·초안·본문 폭·첨부 확인. E2E 가드 NO_IMPACT, 실데이터 E2E 미실행. 앱 #74는 추가 변경 없이 DL-17988 iPad까지 모의 대조했다. 아래 기기 비교 기록 참조.

## 2026-12-17 · 웹·앱 2차 QA 첫 점검

- **진행 방식** — 기존 작업 폴더와 각 릴리즈에서 분기한 2차 QA PR에 카드별 커밋을 푸시하고 목록을 갱신한다. 웹에서 앱 담당 세션 `01a272c6-d15c-7913-9406-bf76d60c7c51`과 조율하고 Jira·최종 보고를 합친다. 이번 주문 상세 QA에 필요한 앱 모의 기기 검증은 사용자 재확인 없이 진행한다. 소규모 수정마다 전체·실데이터 E2E는 반복하지 않는다. 병합·배포는 사용자 담당이다.
- **점검 일정** — 즉시 한 차례 확인 후 한국시간 12/17 13:00~17:00에 30분마다 총 9회, 17시가 마지막이다. 웹 대화 예약 `d4059f74-891a-40af-bcb8-21c90578528f`만 사용한다. 그 외에는 사용자 요청 때만 확인한다. DL-17321·DL-17290 직속 중 Frankie 담당 기공소 주문 상세·피드백만 처리한다. 최초 검색 46건에서 신규 3건, 관리자·다른 업무 제외. Jira 알림함 직접 조회는 지원되지 않아 배정과 활동, 카드 댓글을 대조했다. 웹·앱 Figma 모두 12/16 18:40 이후 새 댓글·답글이 없었다.
- **[웹 #5089](https://github.com/Innvoaid/dentlink-client/pull/5089)** — `feat/v1.97.0-qa-2@d2841c551` → `release/v1.97.0`. DL-17962 `a0c0d85e6` 포함. [DL-17993](https://innovaid.atlassian.net/browse/DL-17993?focusedCommentId=45806) 출고일 등록·편집과 배송·제작 일정의 공휴일을 DLOS Red/300으로 표시한다. 기존 선택 제한·희망일·다른 주문 일정 표시 유지. 기공소 국가·지역 휴일을 재사용하고 범위 밖 월은 해당 월만 조회한다. DLDS 기본값과 타 화면 유지. 웹 Jest 51건, DLOS Vitest 21건, 타입·푸시 검사 통과. 기존 린트 경고 있음. E2E 가드 NO_IMPACT, 실데이터 E2E 미실행.
- **[앱 #74](https://github.com/Innvoaid/dentlink-lab-app/pull/74)** — `feat/v1.1.1-qa-2@fe28c1c` → `release/v1.1.1`. [DL-17989](https://innovaid.atlassian.net/browse/DL-17989?focusedCommentId=45804) `d1ba1fc` 치과 의사 변경창에서 현재 의사 선택, 다른 사람을 선택해야 완료 활성화. 웹은 기존 동작 확인. DL-17993 `8687776` 공휴일 구분과 조회 범위 보완. 양 OS 모의 확인.
- **[DL-17988](https://innovaid.atlassian.net/browse/DL-17988?focusedCommentId=45807)** — 앱 `fe28c1c` 안드로이드에서 축소되는 제목·이름의 폭 반올림 보정, 첫 주문 안내는 남은 행 너비 사용. Android API 36 모의 800×1340, 160·200·213·220dpi와 글꼴 배율 100%·130%, iOS 모의 비교. Lenovo 실기기 및 실서버 미확인. 앱 Jest 130건 통과, 기존 타입 오류 24건 그대로. [웹 모의 렌더링](/Users/parkjongsun/.codex/visualizations/2026/12/03/01a23b6d-e06a-78f3-8fb3-203cb52d1506/qa-1217) 800×1340 및 가로 방향의 제목·치과 의사·피드백 등 확인 범위에서는 글자 잘림이 재현되지 않아 웹 전용 보정은 하지 않았다.
- **[앱 모의 화면과 전후 비교](/Users/parkjongsun/.codex/visualizations/2026/12/14/01a272c6-d15c-7913-9406-bf76d60c7c51/DL-17718-QA2)** — DL-17988은 160·200·220dpi에서 100%, 213dpi에서 130%로 비교했다. 축소 가능한 Android 주문 상세 글자에만 물리 0.25px의 폭을 더하고 바깥 여백으로 상쇄했다. DL-17989는 원복·재진입·미지정 및 다른 의사로 변경 시 모의 요청 1회를 확인했다. DL-17993은 등록·편집의 기존 공휴일과 조회 중인 달의 기공소 국가·지역 공휴일에 DLOS Red/300을 적용하고 양 OS에서 선택 차단·영업일·일정 점 겹침·12월과 1월 왕복을 확인했다. 기기 설정 복원 및 테스트용 기기·Metro 종료.
- **[DL-17988 iOS 추가 대조](/Users/parkjongsun/.codex/visualizations/2026/12/14/01a272c6-d15c-7913-9406-bf76d60c7c51/DL-17718-QA2/DL-17988/iOS)** — iOS 26.5 기본 배율에서 기존 iPhone 17 Pro(402pt) 캡처와 새 iPad A16(820pt) 모의 주문으로 수정 전후를 비교했다. 제목·첫 주문 안내·짧고 긴 의사명이 온전히 표시됐고 각 4쌍의 본문 픽셀 차이는 0이었다. 재현은 Android 800×1340 일부 밀도에서만 확인했다. Android 폰(411dp)은 수정 후 상단 정상만 확인해 수정 전 발생 여부는 미확인이다. 공용 Typography는 시스템 폰트 자동 확대를 끈 상태다. 제품 추가 변경 없이 임시 기기와 Metro를 정리했다.
- **남은 건** — 위 4건은 Jira에 FE 처리 이력과 Ready for Deploy 확인. [DL-17978](https://innovaid.atlassian.net/browse/DL-17978?focusedCommentId=45766)은 완료 주문만 기본 펼침으로 할지와 취소 리메이크 예외에 대한 기획 답변 대기. 기존 댓글 보존. 연관 주문 피드백 펼침과 읽음은 별개다.

## 2026-12-17 · 웹 2차 QA 누적 시작

- [DL-17962 · 기록 45800](https://innovaid.atlassian.net/browse/DL-17962?focusedCommentId=45800) — 사용자가 CDN 이미지 교체를 확인했다. 기존 웹 작업 폴더에서 최신 `origin/release/v1.97.0@9a0f6731d` 기준으로 새 `feat/v1.97.0-qa-2` 생성. 첫 로컬 커밋 `a0c0d85e6`에서 FeedbackTutorialPopup.tsx의 기존 PNG 경로와 표시 크기는 유지하고 `?v=20261211`을 `?v=20261217`로 갱신했다.
- 튜토리얼 Jest 14건, 치과·기공소·관리자 웹 타입 검사와 단일 변경 대조 통과. Jira Ready for Deploy와 태그 없는 기록 확인. 원본 전파와 캐시 무효화는 인프라 담당으로 화면 반영 여부는 판단하지 않았다.
- 최초 체크포인트는 로컬 첫 커밋까지였다. 이후 같은 브랜치를 웹 #5089에 푸시했다.

## 2026-12-16 · 주문 상세 QA 배포와 다음 재개 조건

- **웹** — 사용자 병합 [#5084](https://github.com/Innvoaid/dentlink-client/pull/5084) `866d84036` → `release/v1.97.0@798badd11f`. [튜토리얼 #5082](https://github.com/Innvoaid/dentlink-client/pull/5082)도 포함한다. 사용자가 웹 배포까지 완료했다고 알렸다. 별도 배포 실행이나 서버 결과 조회는 하지 않았다. 링크톡 스티키는 로컬 stash `3191cb83d`에 유지한다.
- **기공소앱** — 사용자 병합 [#72](https://github.com/Innvoaid/dentlink-lab-app/pull/72) `a373fa6` → `release/v1.1.1@f385e20`. 앞서 합쳐진 대시보드 #73도 포함한다. 같은 앱 작업 폴더의 릴리즈 병합본에서 스테이징 iOS v90·Android v89 활성화를 먼저 확인한 뒤 개발 iOS v59·Android v58 게시 및 활성화를 확인했다. 각 1.1.1 필수 업데이트, 100%, Slack 알림 생략. 운영 배포와 실기기 수신 확인은 하지 않았다.
- **검증** — 이전 개발 배포본 `df2cdf3` 이후 네이티브·의존성 변경 없음. 앱 병합본의 주문 상세·딥링크 Jest 22개 묶음 297건과 diff 검사 통과. 새 QA에서는 희망일이 지난 실물 주문의 제작 시작과 출고일 재선택, 피드백 알림 진입을 우선 확인한다.
- **Jira** — 본인 담당 주문 상세 27건만 Ready for Deploy에서 READY FOR QA로 전환 후 재조회했다. DL-17321 하위 24건, DL-17290 하위 3건(DL-17955·17961·17968)이다. 튜토리얼 DL-17920·17924와 앱 DL-17982 포함. 댓글, 상위, 관리자, 기존 완료 및 진행 중 항목은 변경하지 않았다.
- **진행 중 2건** — [DL-17962](https://innovaid.atlassian.net/browse/DL-17962?focusedCommentId=45778)는 사용자 개발·운영 CDN 안내 이미지 교체 확인 후에만 웹 FeedbackTutorialPopup.tsx의 기존 `?v=20261211` 숫자를 갱신·검증한다. [DL-17978](https://innovaid.atlassian.net/browse/DL-17978?focusedCommentId=45766)은 현재 주문 피드백을 완료 주문에만 기본으로 펼칠지, 취소 리메이크는 계속 펼칠지 기획 답변 대기. 그전까지 웹·앱은 현재 주문 피드백이 있으면 펼친다. 연관 주문의 NEW·CANCELED 조건과 읽음 처리는 별개다. 기존 본인 태그·댓글 유지.
- **다음 시작점** — 추가 QA 요청까지 대기한다. 자동 점검 없음. 두 누적 PR 모두 병합됐으므로 기존 작업 폴더에서 각 최신 릴리즈와 열려 있는 QA PR을 확인하고 후속 QA 브랜치를 준비한다. 병합된 브랜치에는 누적하지 않는다.

## 기공소앱 QA 재개 지점

- **12/16 마감** — [병합·배포 내역과 진행 중인 두 건](#2026-12-16--주문-상세-qa-배포와-다음-재개-조건) 참조. 아래는 PR 병합 전 이력이다.

- **이전 작업 경로** — `~/Repository/worktrees/dentlink-lab-app-dl-17718`에서 `feat/v1.1.1-qa@a373fa6`로 #72를 준비했다. 배포 후 같은 작업 폴더는 `release/v1.1.1@f385e20`이다.
- **이 프로젝트의 기기 검증 지침 (2026-12-16 사용자 확정)** — DL-17718 기공소앱 주문 상세와 연관 피드백 QA에서는 앞으로 iOS 시뮬레이터와 Android 에뮬레이터의 백그라운드 모의 검증을 매번 재승인받지 않고 진행한다. 사용자 화면·포커스와 기기 설정을 유지한다. 실제 알림 발송·서버 저장·읽음·사용자 화면 제어는 이번 승인에 포함되지 않는다. 다른 프로젝트에는 적용하지 않는다.
- **이번 누적 QA의 단위 검사** — 사용자가 이번 주문 상세 QA에 필요한 단위 테스트를 명시적으로 허용했다. 관련 검사 추가·수정은 이 범위에서 재질문 없이 진행한다. 검사를 삭제하거나 약화하지 않는다. 작은 QA마다 전체·E2E를 반복하지 말고 위험도에 맞춰 검증하며 필요한 종합 검증은 모인 뒤 검토한다.
- **[DL-17982 · 45789](https://innovaid.atlassian.net/browse/DL-17982?focusedCommentId=45789) 실물 제작 대기 → 제작 중 · `3c69239`** — 사용자 승인으로 현재 웹에 맞췄다. 과거 기존 출고 예정일(progressEndDate) 월까지 표시 범위를 넓혔다. 이전에는 목록이 이번 달부터라 8/26이 있어도 12월을 열었다. 과거일은 잠금과 오류 즉시 표시, 월 이동 및 미래 영업일 선택은 유지한다. 지연 확인에서 ‘출고 예정일 변경’으로 돌아오면 기존 날짜뿐 아니라 다른 늦은 날짜도 진행·재조회·클릭 집계를 막는다. 재진입 시 날짜는 유지하고 이전 희망일 경고를 지운다. 직접 늦은 날짜를 고르면 기존 13px 경고를 스크롤 밖 버튼 위에 표시한다. 최초 선택과 ‘현재 날짜로 계속’, 기존 휴무·날짜 비교·저장 정책은 유지했다. [기존 달력](https://www.figma.com/design/Fq4EuqKyvylml1zHEancrn/?node-id=178-16853)·[지연창](https://www.figma.com/design/Fq4EuqKyvylml1zHEancrn/?node-id=382-25326) 대조. 경고 고정 위치는 사용자 요청을 반영한 앱 배치다. 기존 사용자 답변 [45783](https://innovaid.atlassian.net/browse/DL-17982?focusedCommentId=45783)은 그대로 두고, 사용자가 삭제한 45777 복원·중복 태그 금지.
- **[DL-17982 앱 모의 확인](/Users/parkjongsun/.codex/visualizations/2026/12/14/01a272c6-d15c-7913-9406-bf76d60c7c51/DL-17982-followup)** — iOS 26.5·Android API 36에서 수정 전에는 8/31 희망일 기준 지연 안내 후 12/17→12/18 진행 가능 및 경고 가림을 재현했다. 수정 후 8월 과거일 잠금, 다음 달 4회로 12월 진입, 17일 경고+진행 → 지연창 → 변경 직후 17일 경고 없이 비활성, 18일 다시 선택하면 경고+비활성. 중복 조회와 상태 변경 요청 없음. 계속·이른 날짜 재선택·정상 배송은 각각 모의 상태 변경 1회 확인. 경고 시점 최종 보완 뒤 해당 재선택 흐름은 양 OS에서 다시 검증했다. 실주문 전체 차단 정책은 추가하지 않았다. 원 제보 실주문 재현 여부는 미확인이다.
- **[DL-17982 · 45792](https://innovaid.atlassian.net/browse/DL-17982?focusedCommentId=45792) 앱 회귀 검사 · `a373fa6`** — 사용자가 직접 회신한 뒤 후속 요청에 따라 웹 세션에서 Ready for Deploy로 상태만 갱신했다. 12/16 기준 출고 예정 8/26·희망 배송 8/31이 모두 지난 실물 주문으로 상태 변경 시트와 지연 안내 버튼을 검사했다. 과거일은 진행 불가, 12/17 첫 선택은 경고 후 진행 가능. 계속하면 17일로 제작 시작 요청 1회, 변경 후 18일을 선택하면 경고와 함께 추가 조회·저장·클릭 집계를 차단한다. 기존 희망일 전 정상 재선택 검사 유지. 앱 동작 추가 변경 없이 검사 2건만 PR #72에 누적했다. 서울 기준 관련 Jest 81건, 미국 서부 기준 해당 파일 8건과 ESLint·Prettier 통과. 기존 타입 오류 24건 동일. 양 OS 모의 화면 근거를 재사용했고 실서버 호출·병합·배포는 하지 않았다.
- **[DL-17984 · 45784](https://innovaid.atlassian.net/browse/DL-17984?focusedCommentId=45784) 배송·제작 정보 조회 달력 · `855789b` → `434892f`** — 기존 실물 한정을 해제했다. 배송은 희망 배송일, 디지털은 희망 완료일의 기존 wanted 마커와 동일한 월부터 열며 유효한 날짜가 없을 때만 이번 달을 쓴다. [양 OS 모의 화면](/Users/parkjongsun/.codex/visualizations/2026/12/14/01a272c6-d15c-7913-9406-bf76d60c7c51/DL-17984-digital)에서 모두 8월 31일 점, 9월 이동 후 재진입 시 8월 복귀. 디지털에도 기존 시트 제목 ‘배송 정보’는 그대로다. 서울·미국 서부 각각 기존 배송 Jest 29건과 임시 React 검사 12건 통과. 실제 배송 조회 응답은 사용하지 않았다.
- **12/16 후속 검증** — 상태 변경·배송 관련 Jest 79건(배송 29건 중복 포함), 변경 파일 ESLint·Prettier·diff 통과. 기존 타입 오류 24건 동일. 전용 Metro 모의 응답으로 검증하고 종료했다. 실서버·실기기·네이티브 재빌드·전체 E2E 미실행. PR #72 본문 갱신, 병합·배포 전. Jira·통합 보고는 웹 담당. 추가 예약과 점검 없음.
- **[DL-17981](https://innovaid.atlassian.net/browse/DL-17981) 상단 책임자 없음 · `a263431`** — [상단](https://www.figma.com/design/Fq4EuqKyvylml1zHEancrn/?node-id=520-3984)과 [선택 목록](https://www.figma.com/design/Fq4EuqKyvylml1zHEancrn/?node-id=512-2672)이 공통으로 쓰던 미지정 프로필의 안쪽 사람 아이콘 16px를 외곽 22px일 때만 12px로 변경했다. 상단 기본 프로필은 이미 12px. [양 OS 픽셀 비교](/Users/parkjongsun/.codex/visualizations/2026/12/14/01a272c6-d15c-7913-9406-bf76d60c7c51/DL-17981)에서 상단 아이콘 외 영역과 32px/16px 선택 목록은 동일했다. 모의 데이터에 실제 사진 없음. 관련 Jest 41건 통과.
- **[DL-17980](https://innovaid.atlassian.net/browse/DL-17980) 치과 의사 변경 · `14c9c0c`** — 영상 32204처럼 검색 포커스만으로는 재현되지 않았다. 완료 버튼을 누르는 중 주문을 다시 조회하면 푸터가 재생성돼 터치가 끊기고, 저장 오류 안내가 시트 뒤로 가려지는 현상을 별도로 재현했다. OrderDetailDentistBottomSheet 안에서 완료 버튼을 목록 뒤에 고정하고 오류 안내를 시트 내부에 표시했다. iOS 키보드가 닫힐 때 시트 높이와 버튼 위치도 복구한다. [양 OS 모의 화면](/Users/parkjongsun/.codex/visualizations/2026/12/14/01a272c6-d15c-7913-9406-bf76d60c7c51/DL-17980)에서 미입력 선택·재조회 중 단일 저장 요청·실패 안내 후 재시도·재진입·긴 목록 확인. 관련 Jest 66건 통과. 제보 실기기 원인은 미확정이다. 수정 전 모의 화면 재로딩 중 iOS 개발 앱이 1회 종료됐고 최종 코드 재실행 후 재발하지 않았다.
- **[DL-17956 시안 보완](https://innovaid.atlassian.net/browse/DL-17956?focusedCommentId=45764) · `3e24f33`** — [598:28111](https://www.figma.com/design/Fq4EuqKyvylml1zHEancrn/?node-id=598-28111)에 맞춰 상태 변경 달력의 다른 주문 출고 예정일을 상단 주황 안내와 날짜·점으로 표시했다. CalendarDateCell의 기본 표시는 유지했다. 희망일과 겹치면 파란 날짜와 주황 점을 함께 쓰고 선택일·비활성일은 기존 숫자색을 유지한다. [양 OS 모의 확인](/Users/parkjongsun/.codex/visualizations/2026/12/14/01a272c6-d15c-7913-9406-bf76d60c7c51/DL-17956-followup)에서 겹침·일정 없음·지연 응답·미국 날짜·월 이동·휴일과 연필 편집의 기존 표시 확인. 관련 Jest 78건 통과.
- **18시 회차** — iOS 26.5 시뮬레이터와 Android API 36 에뮬레이터에서 모의 응답을 사용했다. 실서버 변경·실기기·전체 E2E 없음. 건별 Jest는 중복 포함. 변경 파일 ESLint·Prettier·diff 검사 통과, 기존 타입 오류 24건 동일. #72 본문 갱신, 병합·배포 전.
- **[DL-17977](https://innovaid.atlassian.net/browse/DL-17977) 상단 현재 상태만 표시 · `de31505`** — 12/11 Figma 댓글과 [기존 카드](https://www.figma.com/design/Fq4EuqKyvylml1zHEancrn/?node-id=194-18574)에는 이전 단계가 있으나 신규 앱 QA 첨부 32203을 우선했다. OrderDetailHeaderSection에서 지난 단계 호출·체크·문구·구분 화살표만 제거했다. 현재 상태 매핑·점·색·상태 변경·다른 화면과 이력 계산 함수 및 기존 검사는 보존했다.
- **검증** — [모의 주문 전후](/Users/parkjongsun/.codex/visualizations/2026/12/14/01a272c6-d15c-7913-9406-bf76d60c7c51/DL-17977) iOS 26.5·Android API 36에 375·320 폭 실제 상단 카드로 검토·디자인·제작 대기·제작·승인 대기·출고·실물 및 디지털 완료·보류·취소를 확인했다. 출고·완료 카드 높이 유지, 사유 노출, 승인 배너 콜백 확인. 관련 Jest 89건, 변경 파일 ESLint·Prettier·diff 통과, 타입 오류 기존 24건 동일. 실제 주문 변경·전체 E2E 없음. PR #72 본문 갱신, 병합·배포 대기. Jira는 웹 세션 담당.
- **[DL-17970 재확인](https://innovaid.atlassian.net/browse/DL-17970?focusedCommentId=45760)** — `f8f4dd3` 이후 승인 요청 입력부 변경 없음. 승인 대기 전환도 StatusChangeDesignUploadStep에서 CAD 입력 제거. 자동·수동은 기존 양 OS 캡처와 코드, 시술은 동일 입력부와 기존 테스트로 확인했다. 일반 파일·URL만 전송하며 새 코드 변경 없이 PR 설명 보완.
- **[DL-17974](https://innovaid.atlassian.net/browse/DL-17974) 추가금 선택 시트 · `cb8dec4`** — [앱 시안](https://www.figma.com/design/Fq4EuqKyvylml1zHEancrn/?node-id=595-27592) 및 [댓글](https://www.figma.com/design/Fq4EuqKyvylml1zHEancrn/?node-id=595-27592#2049081310)을 반영해 카테고리 선택·항목 선택을 분리했다. 선택 시 즉시 닫히고, 기존값은 보라색과 체크로 표시한다. 등록 폼을 유지하도록 CustomBottomSheetModal에 stackBehavior를 선택적으로 전달하고 추가금에서만 push 사용. 같은 카테고리는 입력 보존, 다른 카테고리 선택 시 기존 초기화 처리 유지. 항목 가격은 기존 보조 정보로 유지했다.
- **[DL-17975](https://innovaid.atlassian.net/browse/DL-17975) 직원 목록 · `c52a5ab`** — [시안](https://www.figma.com/design/Fq4EuqKyvylml1zHEancrn/?node-id=151-19344) 및 32198. 두 역할 모두 이름·책임자 없음은 16px Bold, 진행 중 건수는 13px Medium으로 맞췄다. 미선택 책임자 없음은 Mono/700. 책임자 없음 최상단과 직원 중 본인 우선, 실제 지정자 체크·저장 처리 유지.
- **[DL-17976](https://innovaid.atlassian.net/browse/DL-17976) 배송 조회 밑줄 · 기존 `59aeea3`** — 첨부 32199·32200과 DL-17947에서 이미 맞춘 코드를 대조했다. 두 OS에서 접힘·펼침 각각 캡처의 글자와 밑줄을 실측해 출고 완료 #8D6EFF, 배송 완료 #777777 일치 확인. 중복 변경하지 않았다.
- **세 건 검증** — [모의 화면과 첨부](/Users/parkjongsun/.codex/visualizations/2026/12/14/01a272c6-d15c-7913-9406-bf76d60c7c51/DL-17974-76). iOS 26.5·Android API 36에서 선택·재선택·X·배경·아래 스와이프, 긴 이름·빈 목록·기타 직접 입력, 22개 목록 스크롤(높이 79.98%·79.92%), 담당자·책임자 선택 표시 확인. Android는 키보드 전환 후 사유 유지와 뒤로 가기도 확인했다. AVD 기본 1.0.5 Worklets 불일치로 읽기 전용 인스턴스에만 이 워크트리 1.1.1(12) 디버그 APK 사용. 모의 진입점과 기기·Metro 정리. 관련 Jest 50건, 변경 TSX ESLint·Prettier, diff 검사 통과. 타입 오류 기존 24건 동일. 실서버 요청·저장 및 전체 E2E 없음. PR #72 본문 갱신. Jira는 웹 담당, 병합·배포 대기.
- **[DL-17973](https://innovaid.atlassian.net/browse/DL-17973) 앱 추가금 이력 · `b2098ab`** — [이력](https://www.figma.com/design/Fq4EuqKyvylml1zHEancrn/?node-id=593-26701)과 [전체 패널](https://www.figma.com/design/Fq4EuqKyvylml1zHEancrn/?node-id=592-27322)에 맞춰 등록 버튼 위에 기본 접힘 카드 배치. 이전 회차만 회차명을 붙이고 승인·요청별 최근 리메이크부터 원주문 순으로 표시한다. 같은 회차는 서버 순서. 요청 수·거절 사유를 표시하며 이력은 읽기 전용이다. PVS 제외와 현재 회차 등록·삭제 정책 유지. 현재 미승인액은 [기존 카드](https://www.figma.com/design/Fq4EuqKyvylml1zHEancrn/?node-id=302-17164)와 전체 패널의 예시가 달라 기존 진한 색을 유지하고 이력에 회색 굵은 글씨 적용.
- **[DL-17970](https://innovaid.atlassian.net/browse/DL-17970) 앱 CAD 원본 · `f8f4dd3`** — [CAD 원본](https://www.figma.com/design/Fq4EuqKyvylml1zHEancrn/?node-id=412-45803)과 [파일 보기](https://www.figma.com/design/Fq4EuqKyvylml1zHEancrn/?node-id=324-52289) 대조. 주문 상세·리메이크 이력·승인 요청에서 CAD 원본 업로드 진입과 전용 쓰기 경로 제거. 기존 원본이 있는 경우만 파일명·치식·다운로드 제공. 일반 첨부와 디자인·시술 승인 요청의 파일·URL, 분석 이벤트는 유지.
- **두 건 검증** — iOS 26.5·Android API 36 모의 주문으로 [CAD](/Users/parkjongsun/.codex/visualizations/2026/12/14/01a272c6-d15c-7913-9406-bf76d60c7c51/DL-17970) 파일 유무, 접기·펼치기, 다운로드 대상, 수동·자동 승인 입력 화면과 [이력](/Users/parkjongsun/.codex/visualizations/2026/12/14/01a272c6-d15c-7913-9406-bf76d60c7c51/DL-17973) 유무·접기·펼치기, 현재 회차 동시 표시, 완료 상태, 긴 항목명·금액 및 스크롤 확인. 이력 접힘 높이 시안 51에 iOS 51pt, Android 약 51dp. 펼침은 4건 예시 시안 591에 각 약 589·594로 네이티브 렌더 차이를 기록하고 높이를 고정하지 않았다. Jest 6개 모음 110건, 변경 소스·테스트 ESLint·Prettier 및 diff 검사 통과. 전체 타입 검사 기존 오류 24건 유지. 실서버 승인·등록·삭제·파일 전송과 전체 E2E 미실행. 모의 진입점 제거 및 기기·Metro 종료. PR #72 두 건 본문과 head 확인. Jira 처리는 웹 세션 담당. 병합·배포 없음.
- **[DL-17968](https://innovaid.atlassian.net/browse/DL-17968) 피드백 최신순 · `0897bdd`** — Jira 첨부 32195에서 16:08 수정이 15:38 아래에 나왔다. 기존 응답 순서 유지에서 이번 QA에 따라 두 영역의 표시 순서만 변경했다. `getOrderDetailFeedbackView`에서 수정 시각 우선, 없거나 유효하지 않으면 작성 시각으로 최신순 표시. 같은 시각은 서버 순서, 둘 다 없으면 맨 뒤에 기존 순서. 서버 원본·연관 5건 선정·동일 주문 다건·집계·신규/읽음 정책은 유지한다. [앱 시안](https://www.figma.com/design/Fq4EuqKyvylml1zHEancrn/?node-id=373-21118)의 긴 사유와 일시 배치는 DL-17959 반영분을 확인했다. 추가 디자인 변경 없음.
- **DL-17968 검증** — [모의 화면 전후](/Users/parkjongsun/.codex/visualizations/2026/12/14/01a272c6-d15c-7913-9406-bf76d60c7c51/DL-17968)에서 iOS 26.5·Android API 36 양쪽의 피드백 변환 함수와 실제 영역으로 재현 후 16:08 수정 → 15:50 작성 → 15:38 수정 확인. 현재 375와 연관 320 폭의 긴 키워드·본문, 연관 더보기와 접기 후 재펼침, N·NEW 해제와 일시 유지, 영역당 모의 읽음 1회 확인. 에뮬레이터 기본 1.0.5의 worklets 버전 불일치는 읽기 전용 실행에 이 워크트리의 1.1.1(12) 개발 APK를 임시 설치해 해결했다. 실기기·실제 주문·서버 미검증. Jest 3묶음 38건, ESLint·Prettier·diff 통과, 기존 타입 오류 24건 동일. 모의 파일·두 기기·Metro 정리. [누적 PR #72](https://github.com/Innvoaid/dentlink-lab-app/pull/72) 본문·head 확인, Jira는 웹 담당, 병합·배포 전.
- **[DL-17961](https://innovaid.atlassian.net/browse/DL-17961) 탭 이동 · `579a83d`** — [앱 고정 탭 시안](https://www.figma.com/design/Fq4EuqKyvylml1zHEancrn/?node-id=406-35884)대로 영역 제목을 탭 아래에 놓는다. 짧은 주문은 제품 요약과 의사 정보의 이동 한도가 같았다. 12/16 사용자 선택으로 직접 누를 때 부족한 높이만 임시로 채우고 위로 돌아오면 제거한다. 임시 여백 안에서 수동으로 움직일 때 추가 정보가 먼저 선택되는 현상도 보완했다. 기본 하단 간격과 알림 자동 이동은 유지한다.
- **DL-17961 검증** — iOS 26.5·Android API 36에서 실제 주문 상세 화면·고정 탭·스크롤에 모의 주문과 일부 대체 영역을 연결했다. [전후 화면](/Users/parkjongsun/.codex/visualizations/2026/12/14/01a272c6-d15c-7913-9406-bf76d60c7c51/DL-17961)에서 제품 → 의사 → 피드백 → 배송 연속 이동, 추가 정보 자동 펼침·접기, 위로 복귀 후 기존 스크롤 끝(iOS 444, Android 407) 복구, 모의 알림 진입 시 탭 클릭 미집계를 확인했다. 관련 Jest 7묶음 75건, 변경 파일 ESLint·Prettier·diff 통과. 기존 타입 오류 24건 동일. 실제 푸시·실서버·실기기 미검증. 임시 파일, 기기와 Metro 정리. 이번 QA는 최신 앱 시안 기준으로 보며 단순 참고는 Jira에만 기록하고 사용자 판단이나 영향이 있는 차이는 별도로 공유한다.
- **[DL-17959](https://innovaid.atlassian.net/browse/DL-17959) 피드백 · `748145c`** — [앱 시안 373:21118](https://www.figma.com/design/Fq4EuqKyvylml1zHEancrn/?node-id=373-21118)의 6개 상태를 대조했다. 연관 주문번호가 있으면 첫 줄, 다음 평가·사유, 그 아래 일시·수정됨·NEW 순서다. 카드 간격 14, 헤더 간격 6, 사유 14, 안내 13, 주문번호와 링크 Neutral Cool 600. Good 요약·카드 배경과 사진 +n 테두리는 각각 시안대로 분리했다. 설명은 3줄이지만 그림·기존 정책의 2줄 더보기와 서버 기준 배지를 유지한다.
- **[DL-17960](https://innovaid.atlassian.net/browse/DL-17960) 메모 · `3650a72`** — iOS 작성·수정에서 입력 중 값을 매번 덮어쓰지 않고 초안을 초기값으로 받는다. 한글 자판에서 ‘ㅁㅔㅁㅗ’ 4자 재현 후 ‘메모’ 2자와 모의 등록값 일치를 확인했다. Android는 기존 입력 방식 유지.
- **검증** — iOS 26.5·Android API 36의 [모의 피드백](/Users/parkjongsun/.codex/visualizations/2026/12/14/01a272c6-d15c-7913-9406-bf76d60c7c51/DL-17959) 폭 375/320에서 평가·주문번호·본문 유무, 사진, 긴 사유, 더보기, 접은 뒤 N·NEW 해제와 일시 유지를 확인했다. Android 375에서 안내가 두 줄로 감길 수 있다. [모의 메모](/Users/parkjongsun/.codex/visualizations/2026/12/14/01a272c6-d15c-7913-9406-bf76d60c7c51/DL-17960)는 iOS 기존 글 수정, 줄바꿈, 지우기, 저장 성공·취소 초기화와 양쪽의 저장 실패 후 유지까지 확인했다. 관련 Jest 55건 통과. 실서버 저장·읽음 및 실기기 미실행.
- **[DL-17958](https://innovaid.atlassian.net/browse/DL-17958) 제작 완료일 · 263497c** — [앱 디지털 제작 완료](https://www.figma.com/design/Fq4EuqKyvylml1zHEancrn/?node-id=293-17222) 예시의 두 회색 점보다 Jira 첨부 32188과 요청을 우선했다. orderDetailDelivery.ts에서 디지털 완료 행(completed)도 [현재 단계](https://www.figma.com/design/Fq4EuqKyvylml1zHEancrn/?node-id=291-16863)를 사용한다. 요약과 같은 deliverySchedule.completedAt → order.completedAt을 진한 채운 점(mono800)과 굵은 글자(mono900)로 표시한다. 예정일 지남, 희망일 기준, 실제 날짜 미제공 시 행 생략 유지. orderDetailDeliveryDisplay.test.ts의 기존 1건 설명과 완료일 기대값만 변경했다.
- **DL-17958 검증** — 모의 주문을 실제 제작 정보 섹션에 연결해 iPhone 17 Pro·Android API 36에서 375 너비의 접기·펼치기·재펼침, 완료일 우선순위와 누락, 제작 전·실물 배송 완료를 확인했다. [화면 근거](/Users/parkjongsun/.codex/visualizations/2026/12/14/01a272c6-d15c-7913-9406-bf76d60c7c51/DL-17958). 상태 계산 2,688건을 전후 비교해 96건은 해당 행만 변경, 나머지 2,592건은 동일했다. 배송 Jest 29건·변경 파일 ESLint·Prettier·diff 통과, 기존 타입 오류 24건 동일. 실제 주문·서버 접근 없음. 두 기기·Metro 종료 및 임시 파일 정리. 원격·PR 본문과 head 확인, 병합·배포 전. Jira는 웹 세션이 정리한다.
- **[DL-17956](https://innovaid.atlassian.net/browse/DL-17956) 달력 · 42830aa** — [상태 변경](https://www.figma.com/design/Fq4EuqKyvylml1zHEancrn/?node-id=178-16750)·[재입력](https://www.figma.com/design/Fq4EuqKyvylml1zHEancrn/?node-id=178-16853)·오류 180:17196, 340:17120 및 첨부 32187 대조. 주문 상세 상태 변경과 출고일 수정의 희망 배송일을 파란 굵은 글자(dlosBlue600, 16/24, 자간 -0.1)로 맞추고 상태 변경 선택 원은 기존 34 크기 SVG를 사용했다. 희망일이 선택·비활성과 겹치는 예시가 없어 해당 글자색과 기존 희망일 점을 유지했다. 동일 치과 타 주문의 출고 예정일은 기존 office-estimated-ship-dates 조회를 유지하고 상태 변경은 범례의 점, 수정은 별표를 유지했다. 비활성일에 점이 사라지던 문제를 고쳤다. 합배송 확정 판단 없음.
- **표시와 저장 구분** — 두 경로의 상단과 날짜 칸은 officeDeliveryRequestAt 우선, 없거나 해석되지 않으면 배송 일정의 turnaroundDate를 치과 국가 형식까지 해석해 표시한다. 선택·검증·저장은 기존 기준을 유지했다. 한국 시간대에 officeDeliveryRequestAt이 날짜만 ‘2026-12-22’로 오면 당일 상태 변경(검토 중 → 디자인 진행 중)은 UTC 해석으로 버튼 활성, 연필 수정은 비활성을 두 기기에서 확인했다. 기존 동작 차이를 웹 담당에 알렸다. 정책 변경 승인 전에는 표시 수정에 포함하지 않는다.
- **DL-17956 검증** — iPhone 17 Pro·Android API 36의 동일 Metro 8082에서 실제 시트·쿼리·서비스에 모의 주문·HTTP 응답을 연결했다. 두 경로의 선택/휴무일 겹침, 빈 응답, 미국식 대체 날짜, 9초 늦은 타 주문 표시, 상태 변경의 주말·휴일 터치 차단 및 희망일 초과 오류, Android 다음 달 전환을 확인했다. [모의 화면](/Users/parkjongsun/.codex/visualizations/2026/12/14/01a272c6-d15c-7913-9406-bf76d60c7c51/DL-17956). 한국·미국 동서부 날짜 24개, 홈·밀링 등 공용 날짜 셀 기존 속성 768조합 비교, Jest 5묶음 79건, 변경 7파일 ESLint·Prettier 및 diff 통과. 기존 타입 오류 24건 동일. 전체 lint는 변경 밖 파일에서 오류 30,039건(ios·android 29,996건). 실제 저장·실서버 검증 없음. 모의 환경과 기기를 정리하고 원격·PR 본문 일치 확인, Jira는 웹 담당. 병합·배포 전.
- **[DL-17955](https://innovaid.atlassian.net/browse/DL-17955)** — [확정 기획](https://github.com/Innvoaid/dentlink-studio/pull/157)에 따라 `bf65f84`에서 인박스의 원본 `category=FEEDBACK`과 주문 링크의 `section=feedback`을 같은 진입으로 처리했다. 기존 tab 레일은 보존한다. 현재·연관 중 표시할 첫 내용과 본문 위치가 준비되면 고정 탭 아래에 한 번만 이동한다. 연관만 있어도 펼침·읽음 정책은 유지한다. 빈 응답·양쪽 실패·권한 없음이면 기본 화면, 직접 조작·이탈 시 자동 이동 중지. 자동 탭 클릭 집계 없음. 같은 주문의 일반/피드백 진입을 구분하고 쿼리 없는 Airbridge 재전달로 덮지 않는다.
- **발송 측 확인** — [12/16 백엔드 답변 45726](https://innovaid.atlassian.net/browse/DL-17955?focusedCommentId=45726)에서 푸시만 `?section=feedback` 추가, 인박스 링크 유지가 확인됐다. 기존 `bf65f84`가 양쪽을 구분한다. 개발·스테이징·운영 스킴의 일반/피드백 주문 경로 6건과 인박스 분기 코드를 대조했다. 실제 푸시 수신은 별도 QA다.
- **DL-17955 검증** — 관련 Jest 9묶음 101건 통과. 모의 인박스와 FCM·Notifee 5개 처리 경로 × 구분값 유무, 중복·소속·로그인 대기 점검. iPhone 17 Pro 및 Android Dentlink_API_36에서 동일 Metro 8082의 실제 주문 상세·탭·피드백에 모의 응답과 주변 영역을 연결해 재진입·지연·리메이크·연관만·일반·빈 응답·오류·타 기공소를 확인했다. Android에서 직접 스크롤·탭 우선까지 확인했다. [모의 화면 캡처](/Users/parkjongsun/.codex/visualizations/2026/12/14/01a272c6-d15c-7913-9406-bf76d60c7c51/DL-17955). 실제 OS 푸시 발송·서버 쓰기 없음. 기기와 Metro 종료, 작업 폴더에서 임시 파일 제거. 타입 오류 24건은 전후 출력 동일, ESLint 오류 0·기존 경고 3건. 앱 PR #72 본문과 원격 SHA 확인. 병합·배포 전.
- **[DL-17947](https://innovaid.atlassian.net/browse/DL-17947)** — `59aeea3`에서 OrderDetailDeliverySection만 변경. 첨부 32176에는 트럭이 있으나 앱 [출고 완료](https://www.figma.com/design/Fq4EuqKyvylml1zHEancrn/?node-id=234-28534)·[배송 완료](https://www.figma.com/design/Fq4EuqKyvylml1zHEancrn/?node-id=234-28587)의 접힘·펼침 네 시안은 글자 링크만 사용한다. 출고 완료는 Primary/600, 배송 완료는 Mono/700으로 글자·밑줄을 맞췄다. [일정 행](https://www.figma.com/design/Fq4EuqKyvylml1zHEancrn/?node-id=291-16863)의 지난 날짜와 예정 날짜 점을 배송·제작 공통으로 Mono/500에 맞췄다. 날짜·노출·탭 처리 유지.
- **DL-17947 검증** — 배송 Jest 29건 및 ESLint·Prettier·diff 검사 통과. 모의 렌더로 완료 상태 2종의 접힘·펼침과 운송장 선택, 실적일 및 누락 시 대시, 조회 대상 없는 12개 조합, 이전 배송·선발급·리메이크 승인 대기·PVS·디지털을 확인했다. 실제 기기, 운송사 연동 미실행. 앱 세션은 Jira를 변경하지 않으며 웹 세션이 정리한다.
- **[DL-17936](https://innovaid.atlassian.net/browse/DL-17936?focusedCommentId=45708)** — 디자이너 답변과 첨부 32175에 따라 `12c5bae`에서 실물 리메이크(`isRemake` 또는 `remakeCount > 0`) 승인 대기 중에만 주문의 출고 예정일·남은/지난 일수·날짜 또는 미정을 표시한다. 원주문 출고·배송 완료 정보가 요약·일정·달력 마커를 덮지 않는다. 회차를 추정하지 않고 발급된 운송장은 이전 배송 조회에 유지한다.
- **DL-17936 검증** — 배송 Jest 29건 통과. 대상 72개 조합을 확인했고 그 외 1,656개 조합은 수정 전과 결과가 일치했다. 모의 렌더에서 접기·펼치기, 운송장 로딩 후 일정 유지, 이전 배송 선택과 조회 링크 호출, 제작 중 선발급·배송 완료·PVS를 확인했다. ESLint·Prettier·diff 검사 통과. 기기와 실제 운송사 조회는 미실행. Jira는 웹 세션에서 양쪽 결과를 정리했다.
- **[DL-17944](https://innovaid.atlassian.net/browse/DL-17944)** — [앱 기본 카드](https://www.figma.com/design/Fq4EuqKyvylml1zHEancrn/?node-id=376-21391)의 본문은 회색이며 별도 거절 예시가 없다. 디자이너의 웹·앱 공통 요청과 첨부 32171에 따라 OrderDetailTimelineEntryItem의 `REJECT_RESULT` 카드 본문에만 DLOS Red/100(`#FFF2ED`)을 적용했다. 나머지는 Mono/200(`#F5F5F5`) 그대로다.
- **DL-17944 검증** — 타임라인 설명 파서 Jest 4건 통과. 임시 인메모리 렌더로 상태 5종(미지정 포함) × 연결선 유무 × 첨부 유무 20건의 변경 전후 결과와 첨부 콜백을 비교했다. 거절 본문 배경만 바뀌었다. 변경 파일 ESLint·Prettier 및 diff 검사 통과. 별도 테스트 파일을 추가하지 않았고, 시뮬레이터·에뮬레이터·실기기·전체 회귀는 실행하지 않았다. 앱 PR 생성 시 공통 카드에 웹 댓글이 없어 Jira 정리는 웹 담당 세션에 맡겼다.

## 2026-12-15 · DL-17718 기공소앱 배정 문구 후속 수정 및 CodePush

- 사용자가 기공소앱만 수정·병합하고 스테이징 → 개발 순으로 양 OS에 배포하도록 승인했다. [PR #71](https://github.com/Innvoaid/dentlink-lab-app/pull/71)은 기존 작업 폴더에서 #70 병합본 `fa2ee49` 기준으로 만든 `feat/DL-17718-assignee-copy@423821c` 한 커밋이다. `release/v1.1.1@df2cdf3` 스쿼시 병합 후 검증본과 파일 일치, 원격·로컬 릴리즈 일치 확인.
- 기공소앱 주문 상세에서 일반·리메이크 모두 ‘담당자 변경’ 또는 ‘책임자 변경’과 ‘변경된 ○○는 해당 주문에만 적용됩니다.’를 표시한다. OrderDetailAssigneeBottomSheet와 한·영 번역 및 레지스트리 4개 파일만 변경했다. 현재 회차 선택과 저장, 권한은 그대로다. 웹과 치과앱은 변경하지 않았다.
- Jest 21묶음 267건, 변경 파일 ESLint, 한·영 번역 결과, diff 확인 통과. 타입 검사는 삭제한 번역 4줄의 위치 차이를 보정하면 기준과 같은 오류 24건이다. 기기에서 변경 문구나 실제 주문 배정은 새로 검증하지 않았다.
- 1.1.1 필수 CodePush를 알림 없이 순차 배포했다. Staging iOS v88·Android v87, Development iOS v58·Android v57 모두 Revopush 설명의 df2cdf3 일치와 활성 100% 확인. 새 바이너리·상용 배포는 없다. [DL-17718 댓글](https://innovaid.atlassian.net/browse/DL-17718?focusedCommentId=45673)에 결과를 남기고 완료 상태는 유지했다.
- 재개 위치는 `~/Repository/worktrees/dentlink-lab-app-dl-17718`의 `release/v1.1.1`. 사용자가 이번 문구 수정 반영을 확인했다. 확인한 환경·OS는 특정하지 않았다. 정식 QA는 별도이며 사용자가 결과를 알려줄 때까지 추가 작업·모니터링 없이 대기한다. 다음 QA 수정도 이 폴더에서 해당 릴리즈의 최신 원격 커밋을 기준으로 별도 브랜치를 만든다.

## 2026-12-15 · 기공소 주문 상세 리메이크 담당자·책임자 문구 조사

- 사용자가 같은 주문을 비교해 발견했다. Figma 웹 [담당자](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=593-39940)·[책임자](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=1627-8362), 앱 [담당자](https://www.figma.com/design/Fq4EuqKyvylml1zHEancrn/?node-id=428-49028)·[책임자](https://www.figma.com/design/Fq4EuqKyvylml1zHEancrn/?node-id=512-2690)의 제목은 역할명 + 변경, 하단은 ‘변경된 ○○는 해당 주문에만 적용됩니다.’이다. 두 주문 페이지의 텍스트와 관련 댓글·Jira에서 앱에만 회차·원주문 안내를 넣는 결정은 확인되지 않았다.
- 웹 `c84ea0453`의 OrderAssigneeBar → MemberPicker(DLOS ActionMenu)는 일반 제목·안내를 쓴다. 기공소앱 `fa2ee49`의 OrderDetailAssigneeBottomSheet → OrderDetailHeaderSheetTitle은 현재 회차와 일치하는 리메이크 이력이 있으면 역할별로 회차 제목과 원주문 불변 안내를 쓴다. 양쪽은 같은 주문 ID 및 역할별 직원 변경 API를 쓴다. 이력에서 선택한 과거 회차와 구분한다.
- 담당자 회차 제목·안내는 개편 전 웹 `63be5b99e`의 공통 모달에서 앱 `3f03a14`로 이어졌다. 책임자 전용 회차 문구는 개편 중 웹 `7da30f26d`의 확인 모달에서 앱 `5608dc3`으로 옮겼다. 웹은 `eff2ee0a7`에서 새 화면의 확인 모달을 빼면서 일반 드롭다운만 남았다. 기존 WebView용 모달은 별도다.
- 시안 기준 권고는 앱의 두 역할 제목·안내를 웹과 맞추고 배정 동작은 유지하는 것이다. 변경 승인 전이다. 시안과 소스 이력을 대조했고 실주문 변경·제품 코드 수정·배포는 하지 않았다.

## 2026-12-15 · DL-17718 기공소앱 PR #70 병합 및 스테이징·개발 CodePush 완료

- **배포 기준** — [PR #70](https://github.com/Innvoaid/dentlink-lab-app/pull/70)이 16:59 KST에 `release/v1.1.1@fa2ee49`로 스쿼시 병합됐다. 기존 `~/Repository/worktrees/dentlink-lab-app-dl-17718`을 해당 릴리즈로 전환해 원격과 일치시켰다. 검증한 `feat/DL-17718@12f9f6b`와 파일 내용이 같고 작업 트리는 깨끗하다. 지난 배포 `64c1108` 이후 [홈 개편 #69](https://github.com/Innvoaid/dentlink-lab-app/pull/69)와 주문 상세 후속 #70을 포함하며 변경 125개 파일은 모두 src 아래다. 앱 패키지와 양쪽 네이티브 버전은 1.1.1이다.
- **실행과 검증** — 사용자 요청 순서대로 `yarn codepush-force:staging --mute` 완료 및 확인 후 `yarn codepush-force:dev --mute`를 실행했다. 두 명령 모두 iOS 다음 Android 순으로 성공했다. Revopush에서 네 건 모두 1.1.1 대상 필수 업데이트, 활성 100%, 설명의 릴리즈와 커밋 일치를 확인했다. Slack 발송, 상용 배포, 신규 바이너리 배포는 없었다.

| 환경 | iOS 배포 시각(KST)·라벨 | Android 배포 시각(KST)·라벨 |
| --- | --- | --- |
| Staging | 17:01 v87 | 17:02 v86 |
| Development | 17:03 v57 | 17:04 v56 |

- **검증 범위** — 관련 Jest 267건과 앞선 두 기기 모의 주문 화면 검증을 재사용했다. 릴리즈 통합 검증에서 전체 Jest 중 기존 앱 초기화 실패 1묶음과 기준 타입 오류 24건이 남아 있다. 오늘 배포한 번들의 실기기 수신이나 서버 데이터 변경은 확인하지 않았다. 12/14 사용자 실행 확인은 이전 배포분이다.
- **남은 일** — 사용자 QA 대기. 프로필 버전, 홈에서 주문 상세 진입·복귀, 현재·연관 피드백의 읽음과 더보기, 리메이크 배정 변경 및 원주문 표시 원복, 이전 회차 추가금 이력을 우선 확인한다. 후속 수정 시에는 기존 워크트리에서 최신 `origin/release/v1.1.1`을 기점으로 새 QA 작업 브랜치를 만들고 같은 릴리즈로 PR을 보낸다. 승인 전 추가 배포·모니터링은 하지 않는다.

## 기공소 웹 QA 재개 지점

- **12/16 마감** — #5082·#5084 병합, 웹 배포는 사용자 완료 확인. [진행 중인 두 건](#2026-12-16--주문-상세-qa-배포와-다음-재개-조건)부터 확인한다.

### 사용자 직접 처리 · 완료

- 12/17 [DL-17962](https://innovaid.atlassian.net/browse/DL-17962?focusedCommentId=45800) CDN 교체 및 FE 캐시 버전 갱신 완료. 배포 준비 브랜치는 `feat/v1.97.0-qa-2`다. 재태그하지 않는다.

### 2026-12-16 · 19:39 웹·앱 누적 QA 병합 전 점검

- **[웹 #5084](https://github.com/Innvoaid/dentlink-client/pull/5084)** — `feat/v1.97.0-qa@866d84036` → `release/v1.97.0`. GitHub verify 성공, 충돌 없음. 필수 리뷰 승인 전이라 REVIEW_REQUIRED·BLOCKED. 세미콜론 지적 2건은 해당 유틸 변경 제거와 Prettier semi=true 확인 후 근거를 남기고 해결했다. 미해결 0건. CodeRabbit은 84a43a326 이후 10커밋 자동 일시정지 상태이며 사용자 지시로 재개하지 않았다.
- **[앱 #72](https://github.com/Innvoaid/dentlink-lab-app/pull/72)** — `feat/v1.1.1-qa@a373fa6` → `release/v1.1.1`. GitHub CLEAN, 충돌·미해결 리뷰 없음. CodeRabbit 실행 기록은 없다. 양쪽 모두 최종 푸시·본문 확인, 사용자가 병합 및 배포한다. 자동 리뷰 진행 중인 PR이 없어 추가 모니터링하지 않는다.
- **검증 범위** — 두 PR에서 바뀐 테스트 파일을 모아 최종 실행했다. 웹 Lab Jest 105건·공용 달력 Vitest 6건, 앱 Jest 101건 통과. 앱 별도 타입 검사 기존 오류 24건은 이전 기록 참조. 이번에 통합 E2E나 실주문 저장은 실행하지 않았다.
- **최종 상태** — 사용자 후속 요청으로 [DL-17982](https://innovaid.atlassian.net/browse/DL-17982?focusedCommentId=45792)의 앱 수정·회귀 검사 반영을 확인하고 Ready for Deploy로 변경했다. 사용자 답글 포함 기존 댓글 4건 유지. 두 상위 직속 본인 담당 43건 중 진행 중은 2건이다. [DL-17978](https://innovaid.atlassian.net/browse/DL-17978?focusedCommentId=45766)은 완료 주문만 기본 펼침과 취소 리메이크 예외에 대한 기획 답변 대기, [DL-17962](https://innovaid.atlassian.net/browse/DL-17962?focusedCommentId=45778)는 사용자 CDN 교체 후 캐시 버전 반영 대기다. [DL-17956](https://innovaid.atlassian.net/browse/DL-17956?focusedCommentId=45788) 휴일 표시 추가 여부는 사용자가 이미 답변했다.
- **재발 방지** — DL-17982는 최초 날짜 선택만 비교해 첫 화면 및 재선택 차이를 놓쳤고, 수정 후에도 별도 정책을 질문 대상으로 남겨 지연됐다. 공통 지침 7636c01에 기존 기능을 먼저 확인하고 제보와 같은 날짜 관계·경고·재선택·요청을 대조하는 기준을 반영했다. 정책 변경이 필요하지 않으면 같은 질문을 반복하지 않는다.

### 2026-12-16 · 19시 이후 일정 조회와 제작 시작 달력 후속

- **[DL-17982 · 45789](https://innovaid.atlassian.net/browse/DL-17982?focusedCommentId=45789)** — 사용자 답변 45783에 대한 미미님의 추가 설명은 희망 배송일이 지난 주문에서 제작 대기 → 제작 중으로 바꿀 때 웹은 날짜 선택이 불가능해 보이고 앱은 가능하다는 제보다. 첨부 32206은 출고 예정일 8/26, 희망 배송일 8/31, 표시 월 8월이다. 첫 달을 정하는 값은 기존 출고 예정일이다. 개편 전부터 웹은 지난 날짜를 막고, 최초 제작 시작에서는 희망일을 경과해도 이후 영업일로 바꿔서 진행할 수 있다. 주문 전체의 상태 변경을 막는 규칙은 없다. 앱에 새 차단 정책을 넣지 않는다. 추가 정책 요청 시 사용자와 양쪽 공통 기준을 먼저 확인한다.
- **웹 확인** — 실제 상태 변경 모달과 모의 응답으로 일시 구성한 4개 검사 통과. 12/16 기준 8월 전체 비활성, 4번 월 이동해 12/17 선택, 경고 및 변경 가능, 지연 시 두 선택지 표시, 현재 날짜로 계속하면 제작 시작 요청. 출고 예정일 변경으로 돌아오면 경고를 지우고 같은 날짜 및 재선택한 12/18도 차단한다. 정상·조회 실패 경로도 모의 요청 확인. 개편 전 코드와 과거 날짜 제한·월 전환·최초 진행 조건도 대조했다. 웹의 해당 로직은 변경하지 않았다. 영구 테스트 파일 추가, 실주문 변경, 실서버 저장 없음.
- **[앱 #72](https://github.com/Innvoaid/dentlink-lab-app/pull/72) · `3c69239`** — iOS·Android 모의 주문에서 과거 월로 열기, 미래 월 이동, 첫 선택, 지연 후 계속·재선택까지 확인했다. 앱의 경고는 스크롤 아래에 가리지 않도록 버튼 위에 고정했다. 위 앱 QA 기록에 검증 범위와 차이를 남겼다. [작업 기록 45791](https://innovaid.atlassian.net/browse/DL-17982?focusedCommentId=45791)만 남겼고 [45789](https://innovaid.atlassian.net/browse/DL-17982?focusedCommentId=45789)의 사용자 태그와 본인 댓글을 유지했다. 제보 범위는 기존 웹을 기준으로 신규 앱 동작을 맞추는 것이다. 확인된 차이를 수정하고 Ready for Deploy로 전환한 뒤 사용자가 직접 진행 중으로 바꾸고 [45792](https://innovaid.atlassian.net/browse/DL-17982?focusedCommentId=45792)를 남겼다. FE 조치는 완료했고 정책 결정을 기다리지 않는다. 사용자 상태·댓글 유지, 대리 회신·추가 댓글·멘션 금지. 두 누적 PR의 브랜치·본문·원격 커밋 및 충돌 없음 확인. 사용자 병합·배포 전.
- **같은 주문 조건 검증** — 웹 임시 모의 검사 4건에서 제보의 8/26 출고 예정일, 8/31 희망 배송일을 유지하고 12/17 선택 후 현재 날짜로 계속 시 해당 출고일로 제작 시작 요청이 한 번만 발생함을 확인했다. 기존 과거 날짜로는 요청이 없고, 지연 후 12/18 재선택 시에도 추가 조회·제작 요청 없음. 앱 PR #72에 동일 조건의 회귀 검사도 추가했다. 실주문 저장은 하지 않았다.
- **[DL-17982 기존 웹 기준 재확인](https://innovaid.atlassian.net/browse/DL-17125)** — 당시 웹 요청은 기존 과거 출고일을 그대로 쓰지 못하게 하고 오늘부터 유효한 영업일로 바꾸면 진행하게 한다. [스테이징 웹 af6dbab77](https://github.com/Innvoaid/dentlink-client/actions/runs/49676904067)은 8월을 열지만 앱 릴리즈 df2cdf3·b8af563은 지난 달이 목록에 없어 이번 달로 대체한다. 디자이너 기기의 실제 버전은 미확인이다. 앱 #72 수정 전 제보와 수정 후 동작을 구분한다. 최초 경고의 ‘이전으로 설정해야 합니다’ 문구는 양쪽 모두 진행 가능 동작과 어긋나 보일 수 있다. 신규 앱은 기존 웹의 확정 동작을 따르고, 차이가 설명되지 않으면 화면·문구와 실제 요청을 먼저 비교한다.
- **반대 방향의 예외** — 별도 임시 웹 모달 검사 5건으로 과거 8월에서 당일 12/16로 이동해 지연 안내를 확인했다. 출고 예정일이 비었거나 저장된 주말·휴일이 기본값이거나 휴일 응답 전에도 웹은 조건에 따라 진행할 수 있다. 배송 예상일 조회 성공을 모의하면 제작 시작 요청까지 나갔다. 앱은 해당 조건을 막는다. 새 날짜를 고르는 동작과 구분한다. 실제 서버 허용 여부 미확인. 기존 웹 검증 누락을 앱에 복제하지 않고 웹 보완은 이 카드와 별도로 둔다.
- **[DL-17984 · 45790](https://innovaid.atlassian.net/browse/DL-17984?focusedCommentId=45790)** — [웹 #5084](https://github.com/Innvoaid/dentlink-client/pull/5084) `866d84036`, [앱 #72](https://github.com/Innvoaid/dentlink-lab-app/pull/72) `434892f`. 조회 전용 달력은 실물 희망 배송일과 디지털 희망 완료일 모두 기존 희망일 표시와 같은 달부터 연다. 유효한 희망일이 없으면 이번 달. 웹의 디지털 주문 검사 2건은 수정 전 실패 확인 후 포함 28건 통과. 변경 파일 lint·형식·타입·E2E 영향 가드 통과, 실제 E2E 미실행. 사용자 댓글 보존, Jira Ready for Deploy 유지.
- **[DL-17956 · 45786](https://innovaid.atlassian.net/browse/DL-17956?focusedCommentId=45786)** — 앱 상태 변경 달력의 휴일 비활성 색상에 대한 검토와 사용자 회신 초안만 전달했다. 웹 DLDS는 휴일 빨강, 앱 DLOS는 선택 불가 날짜가 회색이다. 웹·앱 휴일 요청은 기공소 소재지 PUBLIC·REGIONAL이며 LAB은 명시적으로 요청하지 않는다. 실제 응답에 개별 기공소 휴무일이 포함되는지는 확인되지 않았다. 신규 정책·시안 확정 전 댓글·코드를 추가하지 않는다.
- **재사용 기준** — 화면 이름으로 실물·디지털의 적용 범위를 단정하지 않는다. 달력은 첫 달을 정하는 값, 이동 가능 범위, 날짜별 선택, 최초 진행, 지연 안내에서 돌아온 뒤 경고와 버튼, 재시도 요청을 독립적으로 비교한다. 최초 제보가 보인 이유와 정책 변경 필요성을 분리한다.

### 2026-12-16 · DL-17984 디지털 희망일 후속 검토 당시

- [디자이너 댓글 45784](https://innovaid.atlassian.net/browse/DL-17984?focusedCommentId=45784)와 [사용자 답변 45785](https://innovaid.atlassian.net/browse/DL-17984?focusedCommentId=45785) 확인. 본문에 실물 한정 근거가 없었는데 배송 정보라는 이름만 보고 실물에만 첫 달을 적용했다. 웹과 앱 모두 디지털 희망 완료일에도 실물 희망 배송일과 동일한 turnaroundDate 또는 officeDeliveryRequestAt을 사용하고 마커를 그린다. 첫 달만 디지털에서 기본값인 이번 달로 남는다. 기존 45782는 당시 구현 설명이며 디지털 예외에 대한 정책 합의가 아니다.
- **검토 의견** — 양쪽 모두 조회 달력의 희망일 마커가 속한 월로 열고 유효한 희망일이 없을 때만 이번 달을 쓴다. 상태 변경·편집 달력은 제외한다. 승인되면 웹 OrderDelivery의 digital 분기와 해당 테스트, 앱 OrderDetailDeliverySection의 isShippable 분기와 검증을 함께 갱신한다. 현재는 검토만 요청받아 코드·기존 PR·Jira(Ready for Deploy) 유지, 사용자 회신 중복 금지.

### 2026-12-16 · DL-17982 비교 범위 정정 당시

- **재선택 차이** — 지연 응답 시 양쪽에 출고 예정일 변경·현재 날짜로 계속 선택지가 있다. 웹은 날짜 입력란 아래, 앱은 펼쳐진 달력 아래에 경고가 있어 스크롤 영역에서 가려질 수 있다. 사용자 요청으로 버튼·안내·재선택 경로도 비교했다. 8/31 희망일, 12/16 기준 12/17 첫 선택은 양쪽 진행 가능. 지연 창에서 출고 예정일 변경 후 12/17 그대로면 양쪽 비활성. 12/18로 변경 시 웹은 IN_PROGRESS 검증으로 비활성, 앱은 제작 전환을 유지해 활성이다. 기존 코드에서 버튼 조건을 추출한 모의 검사로 확인했으며 실제 서버 응답으로 양쪽 팝업·저장을 확인하지 않았다. 최초 제보와 동일 원인인지는 미확정이다.
- **다음 검토** — 앱에서 경고를 쉽게 인지하도록 표시 위치를 검토하고, 재선택 버튼은 기존 웹과 비교해 별도로 검토한다. 미승인 변경 없음. 제품·Jira를 변경하지 않았다. 당시 확정한 QA 코드 웹 #5084와 앱 #72는 양쪽 원격·PR head와 일치, 튜토리얼 #5082 병합 확인.

### 2026-12-16 · 18:40 최종 점검 및 웹·앱 통합 마감

- **종료** — 사용자 최종 지시로 18:40이 마지막 회차다. 19시 예약은 삭제 확인했다. 앱 담당도 추가 점검 없이 대기한다. 다음 요청이 있을 때만 재개한다. 웹 세션이 앱 담당에게 작업을 전달하고 앱 결과와 PR을 확인해 Jira와 최종 보고를 한 번에 정리한다. 사용자에게 앱 세션을 다시 확인하도록 요청하지 않는다.
- **범위와 기준** — 상위 DL-17290·DL-17321의 직속 하위 94건 중 사용자 담당 43건. 18:40 신규 17984 마무리 후 Ready for Deploy 29, READY FOR QA 2, 완료 9이며 FE 기준 40건 처리다. 배포 여부와 구분한다. 진행 중 3건만 아래에 정리한다. 웹·앱 Figma 신규 댓글 없음. 임의로 웹 정렬 정책을 넓히지 않았다. 17968은 앱 제보와 구현 기준으로 처리 완료.
- **공통 Jira 지침** — 7fc8c66. QA와 개발 모두 에이전트의 첫 문장은 정확히 `-기록용- `과 코드 이력 또는 해결에 결정을 요하는 제약과 사용자 본인만의 실제 멘션으로 구분한다. 기존 이력은 완료된 개발 카드 포함 38개 카드의 71개 댓글에 접두사를 한 번씩 붙였다. 오늘 관리자 QA 기록 6건의 검증·배포 표현도 코드 이력으로 정리했다. 기존 멘션·사용자 수정·직접 작성한 45362를 보존했다. 45781·45782를 포함한 기록은 총 73건이고 중복 접두사나 멘션 혼용 없음.
- **남은 본인 태그** — [DL-17978 · 45766](https://innovaid.atlassian.net/browse/DL-17978?focusedCommentId=45766) 웹·앱에서 완료 주문만 피드백을 기본으로 열 때 취소 리메이크 예외 여부. DL-17982의 당시 태그는 사용자가 삭제하고 [45783](https://innovaid.atlassian.net/browse/DL-17982?focusedCommentId=45783)으로 회신했다. [DL-17962 · 45778](https://innovaid.atlassian.net/browse/DL-17962?focusedCommentId=45778) 사용자 개발·운영 CDN 교체 후 웹의 기존 캐시 버전 갱신. 재멘션하지 않는다.
- **반영 확인** — [DL-17981 · 45781](https://innovaid.atlassian.net/browse/DL-17981?focusedCommentId=45781) 앱 상단 미지정 아이콘 a263431. [DL-17984 · 45782](https://innovaid.atlassian.net/browse/DL-17984?focusedCommentId=45782) 실물 배송 일정 조회 첫 달은 희망 배송일 마커 기준이며 재진입 시에도 동일하다. 희망일 누락·무효 및 디지털 제작 정보는 이번 달 유지, 출고일 선택·편집 불변. [웹 #5084](https://github.com/Innvoaid/dentlink-client/pull/5084) feat/v1.97.0-qa@dd4329383 → release/v1.97.0, [앱 #72](https://github.com/Innvoaid/dentlink-lab-app/pull/72) feat/v1.1.1-qa@855789b → release/v1.1.1. 양쪽 푸시와 본문, Jira Ready for Deploy 확인. 병합·배포는 사용자 담당.
- **검증** — 웹에서 수정 전 지난 주문의 두 날짜 경로가 실패했고 수정 후 배송 컴포넌트 Jest 21건, 변경 파일 검사, 전체 타입·푸시 훅 통과. 기존 lint 경고 있음. E2E 정적 영향 NO_IMPACT, 실서버 E2E 미실행. 앱 배송 Jest 29건과 서울·미국 서부 시간대 모의 검사 8가지, 기존 타입 오류 24건 유지. 이번 달력의 실기기·실주문 검증은 하지 않았다.

### 2026-12-16 · 18:20 QA 회차 및 오늘 Jira 이력 정리

- **공통 지침 최종본** — 4402333 및 남은 자동 점검에 반영했다. 이전 시각의 댓글·태그 지침은 이 기준으로 대체한다. 웹·앱 모두 승인된 범위의 사용자 담당 직속 하위만 쓴다. 코드를 어떻게 처리했는지 한두 문장으로만 기록한다. PR·배포 상태와 테스트 경과는 Jira에 쓰지 않는다. 결정 또는 직접 조치가 필요한 미해결 건만 Frankie 본인을 실제로 태그하고 마지막에 해당 링크만 모은다. 다른 사람의 멘션, 사용자의 회신·수정, 과거 논의는 건드리지 않는다.
- **직접 대조** — 당일 담당 웹·앱 하위 30건(18:27 앱 17981 재배정 포함). 완료 17717·17947도 누락된 코드 이력만 보완하고 완료 유지. 17920·17924 튜토리얼과 집계된 웹·앱 PR의 실제 코드에 맞춰 일반 이력을 정리했다. 17955 기존 사용자 검토 답변과 17956 사용자가 태그한 내용은 유지하고 각각 FE 구현 내용만 별도로 남겼다. 17956 앱 추가 시안은 #72 3e24f33 및 45776으로 확인했다. 두 파일의 Figma 새 댓글·답글은 없었다.
- **본인 태그 확인** — [DL-17978 · 45766](https://innovaid.atlassian.net/browse/DL-17978?focusedCommentId=45766) 웹·앱 현재 주문의 완료 한정 기본 펼침과 취소 리메이크 예외에 대한 기획 결정, [DL-17962 · 45778](https://innovaid.atlassian.net/browse/DL-17962?focusedCommentId=45778) 웹 이미지 CDN 업로드 대기. 둘 다 진행 중, 본인 계정만 멘션됨을 재조회했다. 직접 쓴 멘션은 새 요청이 아니다. 반복 태그 금지.
- **앱 후속 완료** — [DL-17980](https://innovaid.atlassian.net/browse/DL-17980?focusedCommentId=45780) 앱 #72 14c9c0c 원격·본문 일치. 주문 정보 갱신 중 터치가 끊기는 경우를 재현해 완료 버튼을 고정하고 실패 안내 위치를 바로잡았다. 단순 선택만으로 매번 발생하지는 않았다. iOS·Android 모의 검증, Jest 66건. 실제 서버 저장은 제외했다. 댓글 45780 및 Ready for Deploy 확인. 중복 처리하지 않는다.
- **앱 진행 중** — 17982 희망 배송일이 지난 주문 상태 변경, 17981 기본 프로필 아이콘 12px. 기존 앱 세션에 전달했다. 담당자 확인과 진행 중 전환 완료. 중복 전달하지 않고 #72 결과 확인 후 웹 세션이 각 카드에 FE 코드 이력과 상태를 반영한다. 17982는 웹 IN_PROGRESS와 IN_FABRICATION 검증 차이가 있어 제보 경로 기준으로 대조한다. 17983은 타 담당. 18:40 및 19:00 점검 후 자동화 종료.

### 2026-12-16 · 18:00 QA 회차

- **18:08 사용자 수정 확인** — [45723](https://innovaid.atlassian.net/browse/DL-17956?focusedCommentId=45723)에서 사용자가 확인 요청을 삭제하고 직접 태그했다. 새 시안 반영 약속은 사용자가 [45765](https://innovaid.atlassian.net/browse/DL-17956?focusedCommentId=45765)로 따로 회신했다. 앱 작업은 계속하며 이후에는 반영 결과만 남긴다. 기능이 어떻게 보이는지는 작업 기록에 포함할 수 있다. 독자에게 확인을 안내·요청하거나 진행을 약속하는 말은 분리한다. 오늘 작성분 28개 관련 카드, 사용자 계정 댓글 32건을 재확인했다. 배포 후 확인 가능 안내는 오늘 QA 9건과 원작업 DL-17717의 45688까지 10건이다. 이미 사용자 검토를 거친 DL-17955의 45719·45728과 구분한다. 직접 수정한 댓글·사용자 회신에는 손대지 않는다.
- **댓글 점검 정정** — 사용자가 지적한 [45723](https://innovaid.atlassian.net/browse/DL-17956?focusedCommentId=45723)의 끝 문장은 직접 확인 요청이다. 두 상위의 해당 주문 상세 QA 27건에 남아 있는 사용자 계정 댓글 30건을 다시 대조했다. 이전 9건의 배포 후 확인 가능 안내도 앞으로 생략한다. 과거 45728 회신, 45719 발송 링크 요청 및 사용자가 직접 작성·수정한 내용과 구분한다. 기존 댓글은 수정·삭제하지 않았다. 게시 전과 과거 검토 모두 문장별로 판별하도록 공통 지침과 남은 점검을 보완했다. 앱 달력 작업은 계속 진행한다.
- **[DL-17956 앱 추가 시안](https://innovaid.atlassian.net/browse/DL-17956?focusedCommentId=45764)** — [598:28111](https://www.figma.com/design/Fq4EuqKyvylml1zHEancrn/?node-id=598-28111) 실물과 앱 de31505를 대조했다. 다른 주문 출고 예정일 안내를 달력 위로 옮겨 주황 배경·점·문구로 표시하고 해당 일자에 주황 글자와 점을 함께 표시하는 후속이다. 앱에 있는 다른 주문 출고일 데이터로 가능하다. 기존 웹·앱 작업은 Ready for Deploy. Jira에서 다음 상태 READY FOR QA만 허용해 진행 중 복귀는 불가했다. 배포 전이라 QA 단계로 넘기지 않는다. 앱 결과 확인 후에만 새 내용 기록, 45723 중복 금지. 실제 답글은 작성하지 않는다.
- **[DL-17980](https://innovaid.atlassian.net/browse/DL-17980)** — 진행 중. 안드로이드 치과 의사 변경 검색창에 포커스만 준 뒤 의사 선택과 완료 무반응(32204)을 위 건과 함께 앱 세션에 전달했다. 앱 #72 커밋과 PR 본문·검증 확인 후 Jira 정리. 두 건 모두 중복 인계 금지.
- 양쪽 Figma 댓글과 답글 변동 없음. 위 시안은 Jira 멘션에서 확인했다. DL-17947은 완료, 17978 기획 답변 및 17962 사용자 업로드 대기 유지. 17981은 타 담당.

### 2026-12-16 · 17:52 Figma 점검 기준

- 오늘 19시 마지막 점검까지 Jira와 함께 [웹 주문 상세](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=232-35360)와 [기공소앱 주문 상세](https://www.figma.com/design/Fq4EuqKyvylml1zHEancrn/?node-id=8-43828) 양쪽 파일의 새 댓글·기존 스레드 답글을 읽는다. Jira 링크·멘션 유무와 무관하게 원댓글·위치·기존 조치를 대조한다. 담당 카드의 명확한 미반영은 누적 QA 절차를 따른다. 카드 연결이 불확실하면 임의로 Jira를 수정하지 않는다. Figma는 읽기 전용.
- 최초 대조 기준은 웹 파일 2048708189(홈, 별건), 주문 상세 2047105793(원주문 정보, 반영), 앱 [2049081310](https://www.figma.com/design/Fq4EuqKyvylml1zHEancrn/?node-id=595-27450#2049081310)이다. 앱 추가금 ‘항목 선택’ 제목은 DL-17974의 cb8dec4와 앱 #72 de31505에 반영 확인. 이미 처리한 건은 재보고·중복 댓글 없음.

### 2026-12-16 · 17:40 QA 회차

- **[DL-17970 재확인 요청](https://innovaid.atlassian.net/browse/DL-17970?focusedCommentId=45760)** — 디자이너 45760과 사용자 45761에 따라 승인 대기 전환 경로를 대조했다. 앱 [#72](https://github.com/Innvoaid/dentlink-lab-app/pull/72)의 f8f4dd3에서 OFFICE_APPROVAL_PENDING·DESIGN_UPLOAD가 공유하는 StatusChangeDesignUploadStep의 CAD 등록 영역과 요청값을 제거했다. 일반 첨부·URL과 기존 CAD 조회는 유지한다. 현행 release/v1.1.1 파일에는 아직 CAD 업로드가 있다. 누적 QA PR은 미병합이고 제보 기기의 설치 버전은 미확인. 이전 양 OS 모의 검증과 [승인 대기 화면](/Users/parkjongsun/.codex/visualizations/2026/12/14/01a272c6-d15c-7913-9406-bf76d60c7c51/DL-17970/manual-a.png), 자동·수동 디자인 및 시술 승인 테스트 확인. CHECK REQUEST에서 진행 중 경유 Ready for Deploy로 돌렸다. 기존 작업 기록 45752에 없던 승인 대기 전환 경로만 [45762](https://innovaid.atlassian.net/browse/DL-17970?focusedCommentId=45762)에 보완했다. 이미 반영된 재확인 건은 일반 처리로 분류하고 전달용 문구·회신 초안·별도 보고를 생략한다. 남은 점검에도 적용했다.
- **[DL-17977](https://innovaid.atlassian.net/browse/DL-17977)** — 앱 #72 de31505에서 상단에 현재 상태만 남겼다. 양 OS 모의 주문 및 Jest 89건 결과와 PR 본문 확인 후 [45763](https://innovaid.atlassian.net/browse/DL-17977?focusedCommentId=45763) 기록, Ready for Deploy 전환. 미병합·미배포. DL-17978은 기획 답변·DL-17962는 사용자 CDN 교체 소식이 없다.

### 2026-12-16 · 17:20 QA 회차

- **앱 완료** — [#72](https://github.com/Innvoaid/dentlink-lab-app/pull/72) cb8dec4·c52a5ab과 기존 59aeea3 확인. iOS·Android 모의 검증과 관련 Jest 50건 결과로 [DL-17974](https://innovaid.atlassian.net/browse/DL-17974?focusedCommentId=45758) 추가금 선택 바텀시트, [DL-17975](https://innovaid.atlassian.net/browse/DL-17975?focusedCommentId=45757) 담당자·책임자명 및 주문 건수 글자 크기, [DL-17976](https://innovaid.atlassian.net/browse/DL-17976?focusedCommentId=45759) 배송 조회 밑줄(기존 반영분 확인)을 각각 기록하고 Ready for Deploy 전환. 병합·배포 없음.
- **정책 답변 대기** — [DL-17978](https://innovaid.atlassian.net/browse/DL-17978) 첨부 32202는 웹 주문 상세의 승인 대기 리메이크다. 본문은 Completed만 주문 피드백을 기본 펼침으로 할지 디자이너가 기획자에게 확인 중이다. [PRD](https://github.com/Innvoaid/dentlink-studio/blob/main/workspaces/DL-17290/prd.md#L216-L223)는 상태 전환 후에도 섹션 노출, [기존 Figma 답변](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=698-32431#2037966518)은 취소 리메이크도 펼침이다. 웹·앱은 현재 주문에 피드백이 있으면 상태와 무관하게 열고 읽음을 요청한다. 접으면 첫 펼침까지 읽음이 늦춰진다. 연관 피드백 검토 중·취소 기준과 알림 진입은 별도다. 사용자에게 근거와 문안 전달. 기획 답변 전 코드와 Jira 유지, 다음 회차마다 원문 답변을 확인하고 결정이 나면 양쪽 처리. 17968 댓글 45756은 디자이너가 레이아웃 요청을 이미 보냈다는 회신이며 정렬과 별개다.

### 2026-12-16 · 17:00 QA 회차

- **작업 기록 완료** — [DL-17970](https://innovaid.atlassian.net/browse/DL-17970?focusedCommentId=45752) 앱 CAD 원본 업로드 제거·기존 파일 조회 유지, [DL-17973](https://innovaid.atlassian.net/browse/DL-17973?focusedCommentId=45753) 웹·앱 추가금 이력 반영. [웹 #5084](https://github.com/Innvoaid/dentlink-client/pull/5084) df23f8009 및 [앱 #72](https://github.com/Innvoaid/dentlink-lab-app/pull/72) f8f4dd3·b2098ab과 모의 검증 확인 후 각각 댓글 및 Ready for Deploy 전환. 현재 회차 미승인 금액의 시안 간 색 차이는 앱에서 기존 진한 색 유지로 안내했다. 병합·배포하지 않았다.
- **앱 진행 중** — 새 담당 [DL-17974](https://innovaid.atlassian.net/browse/DL-17974) 추가금 카테고리·항목 바텀시트, [DL-17975](https://innovaid.atlassian.net/browse/DL-17975) 담당자·책임자명 16px과 주문 건수 13px, [DL-17976](https://innovaid.atlassian.net/browse/DL-17976) 배송 조회 밑줄 색상. 전부 앱 전용이다. 이번에 17974의 담당자가 변경됐다. 세 건 진행 중 전환 및 앱 세션 전달 완료. 다음 회차에 #72 반영 및 검증 결과를 확인한 뒤 웹 세션에서 하위 카드별 작업 기록과 상태를 마무리한다. 반복 전달하지 않는다.

### 2026-12-16 · 16:40 QA 회차

- **[DL-17973](https://innovaid.atlassian.net/browse/DL-17973) 웹** — [#5084](https://github.com/Innvoaid/dentlink-client/pull/5084) `df23f8009` 원격·본문 확인. Figma [접힘](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=1782-36769)과 [펼침](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=1782-36829)에 맞춰 정산 금액 아래, 요청 버튼 위에 DLOS Card와 Arrow/up.small-line으로 이력을 배치했다. 원주문·이전 리메이크만 승인/요청별 최근 회차부터, 같은 회차는 응답 순서. 현재 회차 및 이전 PVS 제외, 이력은 읽기 전용. 시안의 ‘요청 3건’ 아래 실제 예시 카드는 2장이다. 표시 건수는 기존처럼 실제 요청 수를 사용하고, 필수값이 비었을 때 요청 버튼을 비활성화하는 동작과 사유 자동 높이도 유지했다. 좁은 폭에 금액이 안 들어가면 다음 줄 오른쪽에 배치했다.
- **검증** — [모의 화면](/Users/parkjongsun/.codex/visualizations/2026/12/03/01a23b6d-e06a-78f3-8fb3-203cb52d1506/DL-17973)에서 실제 추가금 폼과 DLOS, 한·영 리소스, Pretendard를 사용했다. Chromium·WebKit 400px 패널에서 이력 x20 y382, 폭 360px, 접힘 54px·펼침 692px, 전체 높이 540px·1178px, 승인·요청·거절 예시 높이 95·91·191px 일치. 320px 한·영 장문 가로 넘침 없음. 키보드 토글, 사유 보존, 모의 요청값, 승인만·요청만·이력 없음, 완료 상태 확인. 단위 9건, 한영 키 1,137개, 타입·푸시 검사 통과, 기존 lint 경고 유지. E2E 가드 NO_IMPACT, 실서버 저장·E2E 미실행. 병합·배포 없음.
- **다음 점검** — 앱 세션에 [DL-17970](https://innovaid.atlassian.net/browse/DL-17970) CAD 원본 업로드 제거·기존 파일 보기 유지와 DL-17973 앱 시안 적용 전달. 두 건 진행 중 전환. 앱 [#72](https://github.com/Innvoaid/dentlink-lab-app/pull/72) 완료 회신·본문·검증 확인 후 17970은 앱 단독, 17973은 양쪽 결과를 한 번에 기록하고 Ready for Deploy로 전환한다. 중복 전달 불필요. DL-17974·17965는 타 담당.

### 2026-12-16 · 16:20 QA 회차

- **[DL-17966](https://innovaid.atlassian.net/browse/DL-17966?focusedCommentId=45742)** — [웹 #5084](https://github.com/Innvoaid/dentlink-client/pull/5084) `1b7c7bf79`. 추가금 레일 안의 DLOS 사유 입력란만 고정 높이 대신 최소 40px과 CSS `field-sizing: content`를 사용한다. 미지원 브라우저는 수동 조절 유지. 공유 DLOS·기존 추가금 화면·저장 규칙은 그대로다. 실제 폼과 모의 데이터로 Chromium·WebKit에서 기존 두 줄 40px과 내부 넘침 20px을 재현했다. 수정 후 한 줄 40px, 두 줄 60px, 장문·폭 변경·직접 줄바꿈·삭제·취소 및 요청값을 확인했다. Firefox는 자동화 브라우저 기동 시간 초과로 미검증. 관련 Jest 8건, 타입·푸시 검사 통과. E2E 가드 NO_IMPACT, 실서버 실행 없음.
- **[DL-17968](https://innovaid.atlassian.net/browse/DL-17968?focusedCommentId=45743)** — 앱 [#72](https://github.com/Innvoaid/dentlink-lab-app/pull/72) `0897bddd` 최신 수정·작성순 표시 및 양 OS 검증 확인. [45741](https://innovaid.atlassian.net/browse/DL-17968?focusedCommentId=45741)은 기획에서 디자이너에게 긴 문구 배치 검토를 요청한 건이다. 이전 화면 첨부와 달리 DL-17959에서 이미 일시를 다음 줄로 분리했다. 별도 답글 없이 검증한 결과만 기록했다. 두 카드 모두 Ready for Deploy, 누적 PR 본문·원격 확인, 미병합·미배포.
- **확인 필요** — DL-17968은 안드로이드 제보라 웹 정렬을 임의 변경하지 않았다. 웹 `toFeedbackSection`에 15:38 → 16:08 수정 시각 순으로 모의 응답을 주면 서버 순서 그대로 표시된다. 실서버 순서는 미확인. 웹도 마지막 수정·작성순을 적용할지 사용자에게 한 번 확인하고 결정 전까지 보류한다. DL-17947은 새 제보 없이 상태만 변경, DL-17962는 사용자 CDN 교체 대기 유지.

### 2026-12-16 · 15:40 QA 회차

- **[DL-17947](https://innovaid.atlassian.net/browse/DL-17947?focusedCommentId=45737)** — 사용자 댓글 45734 이후 디자이너가 15:28 정상 표시를 확인했고 직접 완료 처리하겠다고 회신했다. 신규 재현 정보나 수정 요청은 없다. 원래 일시적 차이의 원인은 미확인. 해당 카드 상태·댓글과 제품 코드는 그대로 두고 자동화의 개별 답글 대기를 종료했다.
- **[DL-17961](https://innovaid.atlassian.net/browse/DL-17961?focusedCommentId=45739)** — 앱 [PR #72](https://github.com/Innvoaid/dentlink-lab-app/pull/72) 579a83d 원격과 본문 확인. 짧은 주문에서 사용자가 직접 누른 영역을 탭 아래로 이동하고 필요한 여백만 임시 확보한 뒤 위로 돌아오면 제거한다. 앱 세션에서 iOS·Android 모의 주문과 관련 검사 75건 확인. Jira 45739 작업 기록 및 Ready for Deploy 전환. 병합·배포 없음.
- 두 상위 직속 79건, 새 배정·멘션 및 대기 댓글 대조. 신규 담당 QA 없음. DL-17962는 사용자가 45736에서 배포 전 직접 교체 후 알리기로 했다. 교체 소식 전에는 재요청하지 않는다.

### 2026-12-16 · 15:29 피드백 카드 웹·앱 완료 및 외부 조치 기록 원칙

- [DL-17959](https://innovaid.atlassian.net/browse/DL-17959?focusedCommentId=45738) 웹 #5084 584811868, 앱 #72 748145c 원격·본문 확인, Jira 작업 기록 45738 및 Ready for Deploy. 앱은 373:21118에 맞춰 연관 주문번호가 있을 때만 첫 줄, 평가·사유 아래 일시·수정됨·NEW. iOS·Android 모의 375/320과 관련 Jest 55건. 앱 설명은 세 줄이나 그림과 기존 동작의 두 줄 더보기 유지. 웹은 왼쪽 NEW와 일시, 오른쪽 연관 주문번호, 아래 평가·사유. 실서버·병합·배포 없음.
- [DL-17962](https://innovaid.atlassian.net/browse/DL-17962) CDN 이미지 교체는 사용자에게 전달 완료. 접수·준비·대기는 Jira 기록 대상에서 제외하도록 공통 지침과 자동화를 갱신. 기존 45733을 임의 수정·삭제하지 않는다. 실제 반영 전까지 반복 안내하지 않는다. DL-17961 앱 및 DL-17947 사용자 댓글 이후 새 답글 대기.

### 2026-12-16 · 15:26 앱 메모 수정 및 배송 정보 회신 대기

- **[DL-17960](https://innovaid.atlassian.net/browse/DL-17960?focusedCommentId=45735)** — 기공소앱 [PR #72](https://github.com/Innvoaid/dentlink-lab-app/pull/72) 3650a72 원격·본문 확인. iOS 시뮬레이터 두벌식 입력에서 분리되던 ‘ㅁㅔㅁㅗ’가 ‘메모’로 표시되고 모의 등록값도 일치. 실기기·실서버 저장 미확인. 작업 기록 45735 및 Ready for Deploy. 미병합·미배포.
- **[DL-17947](https://innovaid.atlassian.net/browse/DL-17947)** — 사용자가 직접 댓글을 작성했다고 전달했다. 15:40 회차부터 사용자 댓글 다음의 새 답글을 원문 확인 후 조사·처리하도록 금일 한시 자동화에 명시. 모의 주문에서는 제보가 재현되지 않았고 별도 간격·색상만 수정했다. 실제 주문·화면 근거가 들어오면 제보와 비교한다. 실제 회신은 사용자에게만 초안으로 준다. DL-17959 앱, DL-17961 진행 중, DL-17962 CDN 교체 대기.

### 2026-12-16 · 15:20 QA 회차

- 두 상위 직속 79건 및 신규 배정·멘션·답글을 대조. [DL-17961](https://innovaid.atlassian.net/browse/DL-17961) 앱 주문 상세 스크롤 후 영역 이동 불가 건을 앱 전담 세션에 전달하고 진행 중으로 전환. DL-17959 앱·17960과 함께 앱 결과를 기다린다. 이미 전달한 건은 중복 요청하지 않는다.
- [DL-17962](https://innovaid.atlassian.net/browse/DL-17962) 웹 튜토리얼 첫 모달의 일러스트 교체. 첨부 32191 원본 864×400을 수정 없이 [업로드용 PNG](/Users/parkjongsun/.codex/visualizations/2026/12/03/01a23b6d-e06a-78f3-8fb3-203cb52d1506/DL-17962/lab-order-detail-feedback.png)로 준비하고 동일 바이트 확인. 432×200 표시. 진행 중 및 파일 준비 기록 45733. 개발·운영 universal/assets/images/onboarding/lab-order-detail-feedback.png 업로드는 사용자 담당. 교체 확인 후 FeedbackTutorialPopup의 ?v=20261211을 새 버전으로 갱신한다. 일반 QA #5084와 분리된 튜토리얼 #5082가 열려 있어 사용자와 대상 PR을 확인 후 진행한다. 기존 노출과 기능은 유지. 코드·PR·CDN 변경 없음.
- [DL-17947](https://innovaid.atlassian.net/browse/DL-17947) 기존 45713은 현재 Jira에 남아 있지 않다. 원 제보는 실제 주문번호·화면 미제공으로 재현하지 못했고 별도 간격과 색상만 보정했다. 모의 확인과 신고 주문 원인을 구분하고 운송장 유무에 따른 표시 조건과 재현 자료 요청을 사용자에게 초안으로 전달. Jira에 다시 게시하지 않는다.

### 2026-12-16 · 15시대 첫 점검 및 19:00까지 한시 운영

- **점검** — 현재 채팅에 기기 전용 자동화 86bdb7cf-1b66-45bf-a6e3-4962e77ced3a 등록. 당일 15:20부터 매시 00·20·40분, 한국시간 19:00 최종 확인 후 종료. 조기 호출되면 해당 시각까지 한 번 기다린다. 두 상위 직속 77건과 Jira 배정·멘션 활동 및 대기 댓글을 대조. 알림함 전체를 직접 읽는 방식은 아니며 활동 조회에 안 보인 45725·45726을 카드 원문에서 확인했다. 진행 중인 앱 작업을 중복 지시하지 않는다.
- **[DL-17955](https://innovaid.atlassian.net/browse/DL-17955?focusedCommentId=45726)** — BE가 앱 푸시만 ?section=feedback으로 변경 완료. 기존 앱과 웹 알림함은 기존 주문 링크 및 FEEDBACK 분류 사용. 코드 확인, Ready for Deploy. 실제 푸시 수신은 배포 후 확인. [45728](https://innovaid.atlassian.net/browse/DL-17955?focusedCommentId=45728)은 에이전트가 직접 답했고 사용자가 태그를 추가했다. 이후 업무 기록 외 회신은 AI_WORKFLOW.md Jira Work Updates 및 공통 지침 633d9bf를 따른다. 현재 관련 20개 카드 댓글 44개 대조, 과거 45713은 재현 자료 요청 포함. 기존 댓글은 수정·삭제하지 않았다.
- **[DL-17959](https://innovaid.atlassian.net/browse/DL-17959)** — [웹 #5084](https://github.com/Innvoaid/dentlink-client/pull/5084) 584811868 원격·PR 본문 확인. [최종안](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=1768-36352)과 1768:36419 기준으로 주문·연관 공용 아이템 상단 왼쪽 NEW·일시, 오른쪽 주문번호, 4px 아래 평가·키워드. DLOS Badge·caption·body4, 기존 외부 링크 14px. 날짜가 없으면 빈 행 없음. 서버 isNew와 날짜 옆 수정됨, 기존 두 줄 더보기 유지. 마지막 확인 이후 수정 전용 신호는 현 FE 계약에 없어 별도 보라색 수정 배지는 추정하지 않았다. 실서버 대신 로컬 컴포넌트에 모의 데이터로 한·영 각 7개 구성, 폭 1112·360·300px, 여백·글꼴·재접기·가로 넘침 확인. 관련 39건, 타입·린트·푸시 검사, E2E 가드 NO_IMPACT. 실제 E2E·병합·배포 없음.
- **다음** — DL-17959 앱 레이아웃과 [DL-17960](https://innovaid.atlassian.net/browse/DL-17960) iOS 메모 자모 분리는 기공소앱 전담 세션에 전달했다. 두 건 진행 중, 앱 [#72](https://github.com/Innvoaid/dentlink-lab-app/pull/72) 결과를 받으면 카드별 적용 범위 확인 후 웹 세션에서 기록과 상태 정리. 다음 회차에서 신규·재개 QA와 답변 확인.

### 2026-12-16 · 디지털 제작 완료일 강조 QA

- **[DL-17958](https://innovaid.atlassian.net/browse/DL-17958?focusedCommentId=45724)** — 두 상위 직속 75건 대조 시 신규 담당 QA 1건. [웹 #5084](https://github.com/Innvoaid/dentlink-client/pull/5084) `e562e6344`, [앱 #72](https://github.com/Innvoaid/dentlink-lab-app/pull/72) `263497c` 푸시 및 본문 반영. 실제 처리 내용을 하위 카드에 태그 없이 남기고 Ready for Deploy 확인. 사용자 병합·배포 대기.
- **원인과 기준** — [제작 완료 전](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=1267-27986)·[후](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=1267-28216)와 첨부 32188 대조. 웹의 완료 처리에서 배송 완료 행만 현재로 인식해 제작 완료일이 지난 일정으로 표시됐다. 제작 중에는 제작 완료 예정일, 완료 후에는 실제 제작 완료일을 기존 DLOS 토큰으로 강조한다. 희망일은 테두리로 유지한다. 날짜나 액션은 바꾸지 않았으며 완료일이 없는 경우 예정일로 대체하지 않는다.
- **웹 확인** — [수정 전](/Users/parkjongsun/.codex/visualizations/2026/12/03/01a23b6d-e06a-78f3-8fb3-203cb52d1506/dl17958-before.png)·[후](/Users/parkjongsun/.codex/visualizations/2026/12/03/01a23b6d-e06a-78f3-8fb3-203cb52d1506/dl17958-web.png). Chromium의 모의 주문 6가지로 진한 점(8px, Mono/800), 날짜 굵기 700, 접기·펼치기, 배송 이력 혼재, 날짜 누락, 실물 출고·배송 완료 및 배송 조회를 확인했다. 배송 테스트 17건, 타입·린트·푸시 검사 통과. E2E 정적 영향 없음, 실서버 미실행. 앱 293:17222의 회색 예시보다 Jira 32188을 우선했다. 관련 단위 테스트의 과거 표시 기대값 1건을 새 기준으로 수정. 앱 Jest 29건 및 변경 파일 린트·형식 통과, iOS·Android 모의 화면 대조. 앱 타입 검사 기존 오류 24건은 그대로다.
- **다음 재개** — [DL-17955](https://innovaid.atlassian.net/browse/DL-17955?focusedCommentId=45719) 사용자 발송 링크 변경 요청 이후 새 답변이 없어 진행 중 유지. 해당 댓글을 수정하거나 재문의하지 않았다. 다음 사용자 호출 때 추가 답변·신규 담당 QA를 확인한다.

### 2026-12-16 · 상태 변경 달력 QA 반영, 알림 발송 답변 대기

- **[DL-17956](https://innovaid.atlassian.net/browse/DL-17956?focusedCommentId=45723)** — [웹 #5084](https://github.com/Innvoaid/dentlink-client/pull/5084) `0eab7cfb9`, [앱 #72](https://github.com/Innvoaid/dentlink-lab-app/pull/72) `42830aa`에 푸시하고 PR 본문·원격 head 확인. 삭제된 가능 여부 댓글은 복원하지 않았다. 45723은 작업 결과 뒤에 “배포 후 확인해 주세요”라는 요청까지 적었다. 이전 점검이 이 문장을 누락했다. Ready for Deploy 확인. 미병합·미배포.
- **상태 변경 및 출고일 수정** — 희망일과 동일 치과의 다른 주문 출고 예정일을 구별한다. 합배송 확정으로 보지 않는다. 웹은 Jira 첨부 32187의 파란 날짜와 주황 별표를 유지한다. 시안에 명시되지 않은 겹침·선택일·오늘은 기존 달력의 파란 테두리를 적용했다. 공용 DLDS 달력에서 별표가 테두리 색까지 바꾸던 현상을 고쳤다. 새 DLDS 사용처는 없고 조회용 배송 팝오버의 표시는 유지한다.
- **웹 재현과 검증** — 주문에 희망일이 비면 배송 일정의 turnaroundDate를 치과 국별 형식으로 해석해 표시한다. 날짜만 있는 문자열의 미국 시간대 하루 밀림을 해결했다. Chromium 한국·미국 시간대 실제 상태 변경 컴포넌트에 모의 응답을 연결해 조회 지연, 겹침, 휴일, 선택, 빈 결과, 잘못된 날짜와 편집을 확인했다. [기본](/Users/parkjongsun/.codex/visualizations/2026/12/03/01a23b6d-e06a-78f3-8fb3-203cb52d1506/dl17956-web.png) · [겹침](/Users/parkjongsun/.codex/visualizations/2026/12/03/01a23b6d-e06a-78f3-8fb3-203cb52d1506/dl17956-overlap.png). 웹 22건·달력 48건·세 서비스 타입·푸시 검사 통과. E2E 정적 영향 없음. 실제 서버 E2E·저장 미실행.
- **구분** — 앱 양 OS 모의 검증과 기존 오류는 위 앱 기록 참조. 앱에서 희망일 당일을 고를 때 상태 변경과 연필 편집의 버튼 활성화가 다른 기존 동작은 이번 표시 수정 범위에서 유지했다. QA 카드에 누락 제보와 가능 여부 질문이 함께 있으면 기존 기능을 먼저 대조하고, 동작 가능한 부분을 수정·검증한다. 가능 여부 답변으로 종결하지 않는다.
- **[DL-17955](https://innovaid.atlassian.net/browse/DL-17955)** — 사용자가 추가 댓글을 남겼다. 다음 QA 검토 요청 때 해당 댓글 이후 답변부터 확인해 조치한다. 이번 달력 처리에서는 재문의·수정하지 않았다. 자동 모니터링 없음.

### 2026-12-16 · 피드백 알림 이동 및 상태 변경 달력 QA

- **[DL-17955](https://innovaid.atlassian.net/browse/DL-17955?focusedCommentId=45719)** — DL-17290 하위 이번 대상 1건. [웹 #5084](https://github.com/Innvoaid/dentlink-client/pull/5084) `24acea78a`·`4bf7c965e`, [앱 #72](https://github.com/Innvoaid/dentlink-lab-app/pull/72) `bf65f84` 푸시 및 PR 본문 확인. 웹·앱 알림함의 FEEDBACK은 피드백 위치로 이동한다. 연관 피드백만 있으면 기존 펼침·읽음 규칙을 유지하고 표시 대상이 없으면 기본 화면을 유지한다.
- **FE 판단과 남은 일** — 기존 레일 tab과 분리해 웹·앱 공통 주문 링크에 `?section=feedback`을 채택했다. 웹은 안내 종료 후 고정 헤더 아래 12px 여백을 두고 1회 이동한다. 현재 앱 푸시의 주문 링크와 읽음용 deliveryId만으로는 일반 알림과 구분할 수 없다. 문구로 추정하지 않는다. 발송 측에서 `FEEDBACK_SUBMITTED_REMINDER`의 PUSH 링크에만 위 값을 추가하고 배포 후 새 푸시로 확인해야 한다. Jira에 발송 링크 변경 요청을 남기고 진행 중 유지.
- **검증** — 웹 관련 73건·타입·푸시 검사 통과. 모의 데이터로 Chromium 375·960px, 안내 종료 후 이동·기본 진입·알림 구분을 확인했다. 웹 E2E 영향 가드 NO_IMPACT. 앱 관련 101건과 iOS·Android 모의 주문, 모의 인박스·푸시 진입 5경로를 확인했다. 실제 서버 E2E·푸시 미실행. 두 누적 PR은 열려 있으며 병합·배포는 사용자 담당이다.

### 2026-12-16 · 담당 QA 재확인 완료, 추가 제보 대기

- **FE 기준** — 사용자와 합의한 완료 기준은 해당 화면의 코드와 필요한 API 호출이 반영된 상태다. 배포·단말 업데이트·실데이터 재현 여부는 별도로 구분한다. 피드백 앱 버전 문의는 기존 API 호출 코드를 확인해 종결했다. 카드 변경이나 추가 버전 조사는 하지 않는다.
- **대조 결과** — [DL-17321](https://innovaid.atlassian.net/browse/DL-17321) 하위 담당 QA 10건 모두 Ready for Deploy. [웹 #5084](https://github.com/Innvoaid/dentlink-client/pull/5084) 2ea83019e에 일반 8건, 이 중 공통 3건(DL-17936·17944·17947)은 [앱 #72](https://github.com/Innvoaid/dentlink-lab-app/pull/72) 59aeea3에도 반영했다. [웹 튜토리얼 #5082](https://github.com/Innvoaid/dentlink-client/pull/5082) 17c169b8a가 별도 2건(DL-17920·17924)을 포함한다. 점검 당시 세 PR은 열려 있고 웹·앱 작업 트리는 깨끗하다.
- **재개** — 미처리 FE 작업 없음. 사용자가 추가 QA를 알릴 때만 하위 카드와 각 PR 상태를 새로 확인한다. 이미 처리한 항목은 새 증거나 재요청이 있을 때 재검토한다.

### 2026-12-16 · 기공소 주문 상세 QA 처리 기준 (웹·앱 한정)

- **예외만 즉시 보고 (15:43 사용자 확정)** — 정상적인 신규 접수·수정·검증·푸시·완료는 자율 진행하며 작업 기록만 남긴다. 재현 불가·외부 조치·시안과 정책 충돌·자체 판단이 들어간 예외·답변 필요·검증 실패·회귀 위험·권한 또는 PR 문제 등 새 특이사항만 발견 즉시 카드와 영향, 필요한 조치를 알린다. 동일 건은 변화가 있을 때만 다시 전달하고 독립 작업은 계속한다. 당일 정기 점검에도 적용했다.
- **재개** — 사용자가 “카드 나왔어, 확인해줘” 등으로 요청할 때 그 시점의 [DL-17321](https://innovaid.atlassian.net/browse/DL-17321)과 [DL-17290](https://innovaid.atlassian.net/browse/DL-17290) 직속 하위 중 Frankie(박종선) 담당으로 이번 기공소 웹·앱 주문 상세에서 작업한 QA만 확인한다. 주문 상세 피드백은 포함하고 관리자·치과·타 작업은 제외한다. 2026-12-16에 한해 15시대 첫 수동 확인 후 매시 00·20·40분에 알림과 함께 확인하고 한국시간 19:00 회차를 끝으로 종료한다. 이후 다시 사용자 요청 시에만 확인한다. 기존 작업·PR과 중복 여부를 먼저 확인한다. 웹 튜토리얼은 [PR #5082](https://github.com/Innvoaid/dentlink-client/pull/5082)에 따로 두고 일반 QA에는 섞지 않는다.
- **사용자 정정 반영** — 이번부터 첫 QA 때 누적 PR을 열어 두고 같은 PR에 후속 커밋을 계속 추가한다. 제품별로 해당 최신 릴리즈에서 QA 브랜치 하나를 만들어 같은 릴리즈로 보낸다. 매번 브랜치·PR을 새로 만들지 않는다. PR 제목은 제품과 주문 상세 QA 누적 범위를 표시하고, 본문에는 카드별 변경·검증을 이어서 정리한다. 병합은 사용자가 한 번에 진행한다. 에이전트가 병합이나 배포를 시작하지 않는다.
- **웹** — [기존 워크트리](/Users/parkjongsun/Repository/dentlink-client-dl-17717/dentlink-client)의 `feat/v1.97.0-qa` → `release/v1.97.0`, [QA 누적 PR #5084](https://github.com/Innvoaid/dentlink-client/pull/5084). 다음 재개 때 PR이 열린 상태와 원격 head를 확인하고 이 브랜치에 건별 수정·검증·커밋·푸시한다. 링크톡 스티키 stash `3191cb83d` 보관 유지.
- **앱** — [기공소앱 QA 재개 지점](#기공소앱-qa-재개-지점)과 [앱 누적 PR #72](https://github.com/Innvoaid/dentlink-lab-app/pull/72)에서 별도 관리한다.
- **검증** — 소규모 QA는 필요한 단위 테스트·실제 동작 등 영향 범위에 맞게 검증한다. 매번 전체 검사·E2E를 반복하지 않는다. 후속 커밋별 미검증 범위를 남기고 모인 뒤 병합 전 필요한 전체 검사·E2E를 검토한다. 회귀 위험이 크거나 개별 확인에 꼭 필요하면 먼저 확대한다. 필수 훅과 E2E 영향 가드는 유지한다. 실제 서버 데이터를 변경하는 실행은 저장소 지침에 따른다.
- **Jira** — 해당 하위 카드에 실제 처리 단계에 맞는 상태와 확인할 동작을 짧게 남긴다. 기존 반영·중복 건은 근거를 남기고 재구현하지 않는다. 상위·타인 담당 카드 수정과 타인 태그는 하지 않는다. 업무 기록과 회신을 분리한다. 질문에 대한 답·요청·협의는 사용자가 검토하므로 원댓글 링크와 복사용 초안을 여기서 전달한다. 사용자가 게시를 명시적으로 맡기면 태그 없이 쓰고 즉시 문안과 링크를 공유한다. 태그는 사용자가 직접 한다. 사용자 직접 처리 건은 별도 관리하고 한 번 알린다. 해당 카드 댓글은 사용자 전담이며 에이전트는 직접 위임 전에는 작업 기록도 게시하지 않는다.

### 2026-12-16 · DL-17947 출고·배송 완료 요약 대조 및 후속 QA

- **웹** — [누적 PR #5084](https://github.com/Innvoaid/dentlink-client/pull/5084) `feat/v1.97.0-qa@2ea83019e` → `release/v1.97.0`에 8번째 QA 반영. 로컬·원격·PR 일치. [출고 완료](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=958-29297)와 [배송 완료](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=958-29418)의 접힘·펼침을 대조해 OrderDelivery의 제목·배지 간격을 6px, 조회와 날짜 사이 최소 간격을 12px로 수정. 좁은 화면의 기존 줄 간격 8px 유지. 웹 일정 점은 이미 시안 색상과 같다.
- **구분** — 스테이징 배포본 af6dbab77 기준 웹에도 조회 가능한 출고 운송장이 있을 때 보라색 트럭 또는 회색 상자와 배송 조회가 보이는 코드가 있다. 실제 출고일·배송 완료일, 운송장 조건, 선발급과 DL-17936 동작 그대로. 신고 주문번호와 실제 응답이 없어 해당 화면의 차이 원인은 미확인. 재현 시 주문번호·화면을 받아 배송 상태와 출고 운송장 응답을 먼저 대조한다.
- **검증** — 배송 Jest 17건, 웹 3개 서비스 타입 검사 및 푸시 훅 통과(기존 경고). E2E 영향 없음. 모의 주문으로 Chromium에서 한영 335·396·400px 가로 넘침 없음, 335px 영문만 기존대로 두 줄. 접힘·펼침, 운송장 유무, 실적일 누락, 조회 대상 확인. 실제 서버·기기 E2E 미실행.
- **앱·Jira** — [앱 PR #72](https://github.com/Innvoaid/dentlink-lab-app/pull/72) 59aeea3에 앱 시안 기준 링크·밑줄·일정 점 색상 수정, 배송 테스트 29건 통과. [하위 카드 댓글 45713](https://innovaid.atlassian.net/browse/DL-17947?focusedCommentId=45713)에 양쪽 결과를 남기고 Ready for Deploy 확인. DL-17321 직속 43건 중 Frankie 담당 일반 QA 8건 및 별도 튜토리얼 2건 모두 Ready for Deploy. 머지·배포는 사용자 담당. 이후 요청 시 기존 QA PR에 누적한다.

### 2026-12-16 · DL-17936 승인 대기 리메이크 배송 요약 수정 완료

- **이후 기준** — [디자이너 설명과 접힌 카드 예시](https://innovaid.atlassian.net/browse/DL-17936?focusedCommentId=45708) 및 사용자 확인으로 아래 CHECK REQUEST 보류를 종료했다. 요청은 승인 대기의 요약 표시다. 현재 주문의 배송 일정으로 구현 가능하다. [백엔드 답변](https://innovaid.atlassian.net/browse/DL-17936?focusedCommentId=45707)상 희망 배송일은 회차별, 출고 예정일 자체는 회차별 관리하지 않는다. 별도 운송장 식별이나 예정일 재산출은 이 카드 범위 밖이다.
- **웹** — [누적 PR #5084](https://github.com/Innvoaid/dentlink-client/pull/5084) `feat/v1.97.0-qa@84a43a326` → `release/v1.97.0`, 로컬·원격·PR 일치, 이전 배송 보류 문구를 대체해 총 7건. OrderDelivery 및 테스트만 수정. 실물 리메이크(isRemake 또는 remakeCount 양수) 중 OFFICE_APPROVAL_PENDING에서는 주문의 deliverySchedule에 들어 있는 출고 예정일과 일수, 미정일 때 기존 희망일을 유지한다. 과거 운송장·실적일이 현재 요약·일정·달력을 덮지 않는다. 발급 이력은 이전 배송에서 조회한다. 다른 상태의 최신 운송장 선택, 제작 중 선발급, 출고 후 및 PVS는 그대로다. 날짜로 회차를 추정하지 않는다.
- **검증** — 수정 전 회귀 테스트 2건 실패 확인, 수정 후 배송 17건·웹 3개 서비스 타입·push 훅 통과(린트 경고만). E2E 가드 NO_IMPACT. 모의 데이터 Chromium 335px에서 지남 일수·날짜와 이전 배송·선발급·PVS·미정·출고 후에 열린 ID를 대조했다. 실서버 E2E·실기기·배포 확인은 하지 않았다.
- **양쪽 처리** — 전담 세션이 [기공소앱 PR #72](https://github.com/Innvoaid/dentlink-lab-app/pull/72) `feat/v1.1.1-qa@12c5bae` → `release/v1.1.1`에 같은 조건으로 푸시. 앱 PR의 배송 테스트 29건과 모의 검증 결과를 확인했다. 웹에서 [작업 결과 댓글 45712](https://innovaid.atlassian.net/browse/DL-17936?focusedCommentId=45712) 하나만 추가하고 Ready for Deploy 확인. 사용자 댓글 유지. 이후 요청 시 기존 QA PR에 누적하고 병합·배포는 사용자 담당.

### 2026-12-16 · 웹 타임라인 거절 카드 및 웹·앱 공통 QA 처리

- **웹 누적 PR** — [#5084](https://github.com/Innvoaid/dentlink-client/pull/5084) `feat/v1.97.0-qa@aaff189e7` → `release/v1.97.0`. 로컬·원격·PR 일치, OPEN·MERGEABLE. 42개 직속 하위 중 본인에게 새로 배정된 QA는 [DL-17944](https://innovaid.atlassian.net/browse/DL-17944?focusedCommentId=45709) 한 건. 기존 5건에 더해 누적 6건이다. 다음 요청도 이 PR에 쌓는다. 머지와 배포는 사용자 담당.
- **수정·확인** — [웹 타임라인](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=619-34677)과 Jira 첨부 32171을 대조. OrderTimelinePanel에서 문구나 주문 상태와 무관하게 `action === "REJECT_RESULT"` 카드 본문만 DLOS Red/100(#fff2ed). 나머지와 action 누락은 Mono/200 유지. OrderFiles.test.tsx의 상태별 5건 중 수정 전 거절만 실패, 수정 후 관련 22건 통과. 격리 Chromium 모의 데이터로 두 정렬에서 배경 및 18px 아이콘 바탕·12px 도형·여백 확인. 3개 웹 타입 검사와 push 훅 통과(린트 경고만), E2E 가드 NO_IMPACT. 실서버 E2E·스테이징 확인은 누적분 검증 때 검토한다.
- **공통 카드** — 기존 DL-17718 전담 세션에 전달. [앱 누적 PR #72](https://github.com/Innvoaid/dentlink-lab-app/pull/72) `feat/v1.1.1-qa@138faf4` → `release/v1.1.1`에 동일 조건과 색 적용 확인. 앱의 본문 거절 예시는 없어 명시된 Jira 요청을 적용했고 앱 PR에 모의 검증과 기기 미실행을 구분했다. 웹·앱 PR 확인 후 웹 세션이 태그 없는 통합 댓글 45709 하나를 남기고 Ready for Deploy로 이동한 것을 확인. 이 카드에는 별도 중복 댓글 불필요.
- **보류** — DL-17936은 사용자의 목록 API 요청 댓글 45703 이후 새 답변이 없어 CHECK REQUEST 유지. 사용자가 재개를 요청할 때까지 변경하지 않는다. 리메이크 회차 추정 코드는 포함하지 않았다. 링크톡 스티키 stash와 튜토리얼 별도 PR은 그대로 둔다.

### 2026-12-16 · 배송 회차 수정 보류와 치과의사 모달 QA

- **웹 재개 기준** — [누적 PR #5084](https://github.com/Innvoaid/dentlink-client/pull/5084) `feat/v1.97.0-qa` → `release/v1.97.0`, 로컬·원격·PR head `c666d2708`, OPEN·Ready·MERGEABLE. 직속 하위 40건 확인. 본인 신규 대상은 DL-17943 한 건. 이전 4건(DL-17926·17927·17935·17937) 유지, 현재 포함 5건. 사용자가 병합·배포한다. 다음 요청 시 기존 PR과 하위 카드부터 확인한다.
- **[DL-17936](https://innovaid.atlassian.net/browse/DL-17936?focusedCommentId=45703) CHECK REQUEST** — 사용자가 Jira 상태와 댓글을 직접 정리하고 12:12 이후 요청을 배송 추적 **목록만**으로 정정했다. 사용자가 다시 말하면 그때 답변에 따라 재개한다. 배송별 회차를 추정했던 `0b4e65032`는 `186669210`에서 되돌려 `a2f7ccae4`와 동일함을 확인했다. 배송 코드·테스트·공용 날짜 유틸은 릴리즈와 차이 없음. 최신 출고 운송장을 여는 기존 방식이므로 회차가 다른 경우가 아직 남는다. Jira 상태와 사용자의 댓글은 수정하지 않았다.
- **FE 기준** — 현재 기공소 웹 배송 추적 API로는 회차를 확정할 수 없다. `GET /lab/v2/shipments/trackings/orders/{orderId}`에서 조회한 주문 기준으로 각 운송장의 회차(원주문 0, 리메이크 N)를 식별할 수 있으면 현재·이전 분리가 가능하다. 합배송에서도 이 주문 기준이어야 한다. 상세는 이미 고른 shipmentId로 열어 상세 API 변경은 필요 없다. 서버 내부 shipment_detail의 컬럼·쿼리는 가능성의 근거이며 모든 배송의 실제 값과 FE 제공 확정 근거는 아니다. 별도 일정 값은 서버의 현재 일정 확인 대상이다.
- **[DL-17943](https://innovaid.atlassian.net/browse/DL-17943?focusedCommentId=45706)** — [시안 1561:33452](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=1561-33452)과 일치하게 웹 치과의사 목록 행 배경을 제거하고 행 사이만 DLOS Mono 200으로 통일. 선택 이름·라디오 강조와 공통 모달 버튼 상단의 Cool 200 구분선 유지. 태그 없는 댓글과 Ready for Deploy 재확인.
- **검증** — 격리 Chromium에서 모의 데이터로 420×514 모달, 380×65 행, 20px 라디오, 첫·중간·마지막 선택 및 저장 콜백 1회 확인. 배송 15건·치과의사 모달 4건, 타입과 필수 훅 통과. 린트 경고만 있음. E2E 가드 NO_IMPACT, 실서버 E2E 미실행. FE가 지금 할 수 있는 일과 서버 내부 단서를 분리하는 원칙을 AI_WORKFLOW.md와 DEVELOPMENT_STYLE.md에 반영.

### 2026-12-16 · 웹 후속 QA 3건, 누적 PR #5084

- **이전 기록 · DL-17936 사용자 상태 정정 전** — 사용자에 따르면 리메이크·배송 분리 구조상 백엔드 회차 제공은 현재 불가하다. 앞선 백엔드 변경 제안은 보류한다. [작업 내용·한계](https://innovaid.atlassian.net/browse/DL-17936?focusedCommentId=45700)와 [디자이너에게 공유할 짧은 질문](https://innovaid.atlassian.net/browse/DL-17936?focusedCommentId=45703)을 태그 없이 두 댓글로 구분했다. 불명확할 때 상단에는 일정만, 운송장은 하단 목록에서 선택하는 안은 답변 대기이며 미구현이다. Jira에서 진행 중으로 직접 이동이 거부됐다. 현재 Ready for Deploy에서 가능한 전환은 Staging 배포뿐이라 실제 상태는 그대로다. 작업 재개 시 이미 처리된 카드로 제외하지 말고 답변을 확인한다. 코드·PR 변경 없음.

- **상태** — ‘카드 확인’ 시 DL-17321 직속 하위 37건에서 새로 확인한 Frankie 담당 웹 QA 3건만 처리했다. `feat/v1.97.0-qa` 로컬·원격·[PR #5084](https://github.com/Innvoaid/dentlink-client/pull/5084) head `0b4e65032`. base `release/v1.97.0`, OPEN·Ready·MERGEABLE, 본문 누적 5건. 아래 3건은 각 댓글 1개와 Ready for Deploy 재확인. 상위·타 담당·앱·튜토리얼·링크톡 스티키는 변경하지 않았다. 병합·배포는 사용자 담당이다.
- [DL-17935](https://innovaid.atlassian.net/browse/DL-17935?focusedCommentId=45698) `569b15ee3` — [피드백 시안](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=706-15363)에 그림자 효과가 남아 있으나 Jira ‘그림자 효과 제가 요청’은 제거 요청으로 해석했다. 주문·연관 카드 1px DLOS Mono 300, 접힘 호버 Primary 200·100, 그림자 없음 확인.
- [DL-17937](https://innovaid.atlassian.net/browse/DL-17937?focusedCommentId=45699) `a2f7ccae4` — [추가금 패널](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=718-17855)과 첨부 표시 기준으로 정산 금액 하단에서 버튼 영역 구분선까지 0→40px. 구분선 아래 안쪽 20px 유지. DLOS 패널만 변경했다.
- [DL-17936](https://innovaid.atlassian.net/browse/DL-17936?focusedCommentId=45700) `0b4e65032` — 이제 리메이크 상단은 전체에서 무조건 최신이 아니라 이번 회차의 최신 출고를 연다. [백엔드 develop 850d63d1b 추적 목록](https://github.com/Innvoaid/dentlink-backend/blob/850d63d1be09cd6e16a5b538439e82967bfbd23a/src/main/java/com/innovaid/dentlink/shipment/adapter/in/web/dto/v2/ShipmentTrackingListDto.java)에는 회차 없음. 회차별 요청 시각과 운송장 발급 시각(shippingStartedAt, 발송지 현지 시각)을 비교하며 마지막 갱신은 사용하지 않는다. 발송지 시각은 기공소 캘린더·치과 시간대로 변환한다. 시각 판별 불가 시 출고 전에는 번호·링크가 있는 PRE_DELIVERY만 상단에, 출고 후에는 기존 최신 발급 건을 우선한다. 그 외 발급 건은 이전 배송에서 개별 조회. 리메이크 픽업·완료에 원주문 값이 섞이지 않게 했다. 출고 예정일은 [서버의 현재 일정](https://github.com/Innvoaid/dentlink-backend/blob/850d63d1be09cd6e16a5b538439e82967bfbd23a/src/main/java/com/innovaid/dentlink/order/domain/Order.java#L1530) 그대로다. 리메이크 접수 때 초기화되므로 날짜만 보고 임의로 가리지 않았다. 원본 QA 주문에서 예정일이 여전히 과거라면 실제 응답 progressEndDate 확인. 식별을 보장하려면 추적 목록에 회차가 필요하다. 앱도 기존 전체 최신 출고 선택을 쓰는지 앱 세션에서 참고할 수 있다.
- **12/16 후속 위험 검토** — DL-17936은 FE 보완 단계다. 원주문 운송장만 있고 시각이 누락된 상태에서 현재 회차가 출고되면 상단에서 이전 ID가 열린다. 원주문 건의 발급 시각이 재접수 이후인 경우도 같은 결과다. 두 가지 모두 격리 Chromium 모의 데이터로 재현, 실제 주문 발생 여부는 미확인. [서버 배송 상세의 주문별 회차](https://github.com/Innvoaid/dentlink-backend/blob/850d63d1be09cd6e16a5b538439e82967bfbd23a/src/main/java/com/innovaid/dentlink/shipment/adapter/out/persistence/ShipmentRepositoryImpl.java#L117)를 추적 목록에 요청 주문 기준으로 내려주도록 권장한다. 반영 전 임시안은 회차가 불명확한 건을 상단에서 바로 열지 않고 목록에서 선택하게 하는 것. 기존 합의와 달라 사용자 판단 전 변경하지 않는다. DL-17935는 Figma에 주문 카드 그림자가 남아 제거 의도만 디자이너 확인 권장. DL-17937은 첨부와 시안 일치, 별도 문의 불필요. 이 검토에서 코드·PR·Jira 변경이나 대외 요청은 하지 않았다.
- **검증·재개** — 관련 Jest 5개 묶음 64건, 웹 3개 서비스 타입, 필수 push 훅(린트 경고만, DLOS 가드, 공용 테스트 178+120) 통과. 격리한 Chromium 모의 화면에서 피드백·추가금 실측과 미정·일정 등록·선발급의 현재/이전 운송장 클릭 ID 확인. 누적 변경 12개 파일 E2E 영향 NO_IMPACT. 실주문·스테이징 E2E 미실행. 누적 후 병합 전 필요 범위 협의. 다음 ‘카드 확인’에서 그 시점의 하위 카드와 기존 PR 상태를 다시 확인한다.

### 2026-12-16 · 최초 QA 4건 처리

- [DL-17920](https://innovaid.atlassian.net/browse/DL-17920?focusedCommentId=45689) 첫 방문 모달·말풍선 닫기 숨김과 [DL-17924](https://innovaid.atlassian.net/browse/DL-17924?focusedCommentId=45690) 환자·담당자 추가 및 순서는 #5082 `17c169b8a`에서 이미 구현했다. 첫 방문 E2E 진행 처리 포함, 기존 CDN 이미지 유지. 확인 당시 별도 PR이 열린 상태였다.
- [DL-17927](https://innovaid.atlassian.net/browse/DL-17927?focusedCommentId=45692) `e6fd11b15` — 환자 정보 내 승인 대기 아이콘은 현재·다른 주문 모두 문구와 같은 DLOS orange[600]을 쓴다. 보류·일반 색상 유지.
- [DL-17926](https://innovaid.atlassian.net/browse/DL-17926?focusedCommentId=45691) `c2bafc147` — 이미지 파일과 피드백 사진은 기공소 DLOS 모달과 하단 조작부를 공유한다. 공용 승인 뷰어에 이미지 배치만 선택적으로 지정해 휠·드래그를 유지한다. 일반 파일은 기존처럼 다중 첨부일 때만 이동 표시. PDF·3D 및 기본 공용 표시 경로 유지.
- **검증·상태** — 관련 테스트 29+46건, 웹 3개 서비스 타입과 필수 훅 통과. 린트는 경고만 있었다. 모의 Chromium에서 승인 아이콘 14px·#ec7a09, 850×470·1244×756·1920×1199 하단 고정, 축소·확대, 휠·드래그, 전환·다운로드 대상과 피드백 사진 확인. 기본 공용 뷰어도 이미지·오버레이·휠 검증. 가드 NO_IMPACT. 실제 DEV·STG E2E, 실파일 전송, 배포는 미실행. 4건 모두 Ready for Deploy와 댓글 하나씩 확인. #5084는 릴리즈 `0bf009fe9` 기준 두 커밋으로 원격 일치, 정식 PR, 충돌 없음, 리뷰 대기. 새 제보 전까지 대기.

### 튜토리얼 및 이전 QA 이력

- **2026-12-16 · 튜토리얼 후속** — [정식 PR #5082](https://github.com/Innvoaid/dentlink-client/pull/5082) 대기. #5072 병합을 확인하고 [기존 웹 워크트리](/Users/parkjongsun/Repository/dentlink-client-dl-17717/dentlink-client)에서 최신 `origin/release/v1.97.0@0bf009fe9` 기준으로 `feat/DL-17717-tutorial`을 새로 만들어 같은 릴리즈로 PR했다. 변경 한 커밋 `17c169b8a` 원격 일치, 12파일, 로컬 깨끗함. 링크톡 전체 스티키는 stash `3191cb83d`에 그대로 보관. 앱은 범위 밖.
- [기획·디자인 합의](https://innovaidhq.slack.com/archives/C04T5SU6A2U/p1797378076311259)와 [시안](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=1377-25492) 순서대로 첫 모달 → 환자 정보 버튼 → 변경 가능한 담당자 버튼만 → 제품·의사 → 일정 → 레일 도구 → 추가 정보. 책임자 제외. 없는 대상은 진행 표시에서도 제외한다. 공용 설명의 상시 닫기보다 첫 방문 개별 시안을 우선해 DLOS Tutorial에 기본 true인 dismissible을 추가했다. 첫 진입에는 X·Esc가 없고 재방문에는 허용한다. 기존 직원별 seen/hidden, 12/29 0시 KST 종료 유지. 버튼이나 단계 번호에 의존하지 않고 모달 진입 때 상단 이동 후 표시, 단계 진입 때 필요한 거리만 부드럽게 이동, 종료 때 상단 복귀를 유지한다.
- **검증** — 웹 3개 서비스와 DLOS·E2E 타입, Lab 관련 211건, DLOS 536건, E2E 자체 252건, 주문 번역 1,141키와 변수, 커밋·푸시 훅 통과. 전체 린트 경고만 있음. 기존 DLOS README 예시 서식은 유지했다. Chromium 모의 주문과 실제 안내·환자·담당자 컴포넌트로 한·영 6/7단계, 재방문, 모달 복귀, 종료, 좁은 화면, 미노출, E2E 공통 진입을 검증했다. 한국어 말풍선 320×163·320×160. 배송·상태·피드백의 공통 진입이 첫 방문에 닫기 대신 실제 다음·완료로 진행한다. 가드 IMPACT_FIXED. 사용자 지시로 실제 DEV·STG E2E 제외.
- **튜토리얼 PR 기록** — [DL-17717 댓글 45688](https://innovaid.atlassian.net/browse/DL-17717?focusedCommentId=45688)에 추가 안내와 검증을 기록했다. 기존 완료 유지. PR 개설 시점에 충돌 없음, 리뷰와 검사 대기. PR까지 요청으로 병합·배포·자동 추적 없이 중단. 다음 지시 시 PR 상태부터 확인한다.
- **2026-12-15 18:00 KST** [PR #5072](https://github.com/Innvoaid/dentlink-client/pull/5072) `feat/DL-17717@d97ff108d`가 [release/v1.97.0@c84ea0453](https://github.com/Innvoaid/dentlink-client/commit/c84ea045341656c41f5ee38282d792837a99055e)에 스쿼시 병합됐다. GitHub와 Git에서 확인했다. 검증한 브랜치와 병합본의 전체 파일 트리가 `c788bead0`으로 같다. 사용자가 배포 진행 중이라고 알렸다. 배포 결과는 확인하지 않았다.
- **QA 중점** — 리메이크 배정·원주문 정보, 피드백 날짜와 긴 문구, 좁은 화면의 레일, 링크톡 일반 입력과 서포트 전달, 첫 모달과 이전·닫기 시 스크롤 복귀를 확인한다. 링크톡 전체 스티키는 이번 QA 대상에서 제외한다.

### 릴리즈 통합과 튜토리얼 검증

- `68e575aa3`에서 삭제된 SvgNewMessage를 제외하고 QA 아이콘 25개와 릴리즈 변경을 반영해 아이콘 타입 목록을 재생성했다. `5b6cc3ccd`에서 후속 릴리즈 #5071을 통합했다. 충돌 표시는 없었지만 주문 상세 입력창 스타일이 서포트 전달에도 적용됐다. 일반 입력만 글자 16px·세로 여백 16px, 서포트 전달은 릴리즈 14px·12px로 분리했다.
- 사용자 확정 사항은 기공소 주문 상세에만 적용한다. `203146cce`에서 닫기·완료·만료 시 실제로 닫히면 페이지 맨 위로 부드럽게 복귀한다. `66354c9f2`에서 첫 진입과 이전으로 첫 모달에 돌아갈 때 스크롤 0 도착 뒤 모달을 표시한다. 단계 번호를 고정하지 않고 다음·이전 대상까지 필요한 만큼 움직인다. `d97ff108d`는 종료 시점 모의 테스트 정리다.
- FE 판단으로 DLOS Tutorial에 선택 옵션 scrollIntroToTop과 scrollBehavior를 뒀다. 기본 동작은 유지한다. 모달 대기 중 투명 레이어로 입력을 막고 이동 중에는 대상 위치를 추적한다. 단계 전환·상단 복귀 후 모달 표시는 거리별 200~400ms, 안내 종료 후 복귀는 브라우저 기본 부드러운 스크롤이다. 동작 줄이기에서는 즉시 이동한다.
- Chromium에서 실제 컴포넌트와 모의 주문 배치로 첫 진입, 이전 후 모달 표시, 긴 거리·반대 방향 이동, 이동 도중 닫기, 완료, 긴 카드 읽기, 동작 줄이기를 확인했다. 서포트 입력은 실제 스타일과 모의 상태로 대조했다. 실계정·서버 데이터 변경이나 통합 E2E는 실행하지 않았다. DLOS 536건, Lab 관련 206건(테스트 수정 후 안내 11건 재확인), E2E 도구 252건, 3개 서비스·DLOS·E2E 타입 검사, 푸시 가드 NO_IMPACT 및 훅 통과.

### 링크톡 스티키 보관과 재개

- **보관 위치** — 이 Mac의 웹 저장소에 `3191cb83dfae22adc5cf284409600e977f347bfd`로 스태시했다. `5b6cc3ccd` 기준 `lab/src/components/OrderDetailLinkTalk/OrderDetailLinkTalk.tsx` 한 파일이며 주문 상세 Main은 변경하지 않았다. PR과 릴리즈에 포함되지 않았다. 개인 원격에는 위치와 사양만 기록한다.
- **재개 순서** — 요청이 있을 때 해시로 스태시와 작업 중인 변경을 먼저 확인한다. 병합본과 동일한 파일 트리에서 스태시 패치의 `git apply --check`가 통과했다. 재개 시 대상 기준에서 다시 검사하고 서포트 입력 스타일 분리를 유지한다. 검증까지 원본 스태시를 보존한다.
- **예비 복원본** — 스태시가 없을 때만 [초기 패치](/Users/parkjongsun/.codex/memories/extensions/ad_hoc/notes/20261215-172646-dl17717-linktalk-sticky-restore.md)를 참고한다. 서포트 통합 전 `c721b1a80` 기준의 파일 SHA-256은 `9daf6122cec035da3da9b1fdfec49d558888b753707ffc30dbb5ab7cb2258b8b`다. 두 복원본을 중복 적용하지 않는다.
- **링크톡 스티키 도입 판단** — 사용자는 향후 변경으로 고정이나 스크롤 보정이 일시적으로 어긋날 가능성만으로 도입을 포기할 필요는 없다고 판단했다. CSS sticky로 고정하고 IntersectionObserver·ResizeObserver로 전환과 높이 변화를 감지한다. 매 스크롤마다 직접 계산하지 않아 성능 우려는 낮아 보이나 별도 성능 측정은 하지 않았다. 현재는 검토 기록만 남기며 실제 도입은 보류한다.
- **재개 시 유지보수 기준** — 적용할 때 다음 작업자가 놓치지 않도록 관련 코드 주석이나 개발 문서에 의존성과 확인 항목을 남긴다. 주문 상세 헤더 높이·상하 여백·스크롤 부모·열 배치 변경 시 고정과 해제, 헤더·입력창 노출을 확인한다. 공용 링크톡 목록의 `.item-display-view-scroll-container`가 바뀌면 하단 보정이 생략될 수 있다. 최신 글을 보고 있을 때와 과거 글을 읽을 때의 위치, 낮은 창에서 답장·첨부와 입력·전송 접근성을 확인한다. 선택자 의존은 공용 목록 ref 등으로 줄이는 방안을 재개 시 검토한다.
- **동작** — 처음과 복귀 시 기존 왼쪽 정보 열 높이에 맞춰 760~1,020px. 배송은 흘려 보내고 두 열에서 링크톡 상단이 주문 헤더 아래 30px에 닿을 때만 하단 60px을 남기고 높이를 제한한다. 원래 영역을 유지해 본문 길이 변화를 막는다. 한 열·모바일은 기존 동작이며 창 높이 600px 미만에서는 고정하지 않는다. 600px 예외와 여백 처리 방식은 FE 판단이다.
- **검증과 우려** — 타입·린트·관련 129건 통과. 실제 스타일과 훅을 이용한 Chromium 모의 레이아웃에서 짧고 긴 주문, 배송 높이 변경, 본문 길이, 한 열 전환과 고정/복귀를 확인했다. 실제 계정·대화 연동 검증은 별도다. 768px 창에서 최신보다 150px 위를 읽다 고정 해제 후 재고정하면 최신으로 이동함을 재현했다. 450px·900px 위는 유지됐다. 커진 목록에서 스크롤 한계에 닿은 상태를 최신 열람으로 판단한다. 600px 창에서 큰 입력을 가정하면 목록이 55px까지 줄었다. 하단 보정은 공용 목록의 CSS 선택자에 의존한다. 재개 시 이 두 UX와 실제 답장·첨부를 먼저 확인한다. 추가 보완 작업은 보류했다.
- **공통 지침** — `DEVELOPMENT_STYLE.md`의 `Layout, Table, And Scroll`과 `Interaction Components`에 스크롤 의존성 기록 및 단계 이동 검증 기준을 반영했다. 이 화면의 수치와 모달 복귀 정책은 주문 상세에 한정한다.

## 2026-12-15 · 기공소 웹 주문 상세 QA 보완 PR #5072 · 병합 전 브레이크포인트

- **확인한 것** — [웹 시안](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=232-35360) 직전 13개 영역의 주요 설명 ID·내용, 최근 댓글·답글 50건, 최근 노드 ID를 확인했다. 최신 댓글 2047105793은 이미 반영한 원주문 정보, 최신 1688:36092는 검토한 피드백 수정됨 레이어다. 추가 작업 요청은 발견하지 못했다. 노드 ID만으로 기존 요소 안의 모든 편집을 판정할 수는 없다.
- **커밋·푸시** — [PR #5072](https://github.com/Innvoaid/dentlink-client/pull/5072) 정식 리뷰 대상. `feat/DL-17717@c721b1a80` → `release/v1.97.0@c71e39c8c`. [기존 웹 워크트리](/Users/parkjongsun/Repository/dentlink-client-dl-17717/dentlink-client). 새 커밋은 아이콘 `2b6254bef`, 공용 DLOS `545e1bbc6`, 웹 `eff2ee0a7`, 릴리즈 통합 `c721b1a80`. 로컬·원격 일치와 깨끗한 작업 트리 확인. 과거 스쿼시 병합 이력이 커밋 목록에 보인다. 120개 중 릴리즈와 같아진 CalendarDateGrid를 제외한 119개만 실제 차이(Lab 44, DLOS 18, 아이콘 52, 공용 링크톡 4, 직원 비교 테스트 1).
- **스쿼시 검증 및 이후 기준** — 릴리즈 병합 후 웹 QA는 기존 워크트리에서 해당 원격 릴리즈 최신 커밋으로 새 브랜치를 만들어 같은 릴리즈로 PR한다. #5072는 기존 브랜치를 재사용해 이전 58건을 포함한 62개 커밋이 보인다. 릴리즈 `c71e39c8c`에 QA만 적용해 달력 조정과 회귀 테스트를 포함한 전체 Git 트리가 GitHub 예상 병합 트리 `3ca90ad74`와 일치했다(119파일). 현 head `c721b1a80`은 PR 교체 불필요. guard·verify 통과, 확인 당시 리뷰 승인 및 CodeRabbit 대기. 실제 병합·배포 없음.
- **된 것** — 상단·상태 배너·의사·치식도·배송·피드백·리메이크·레일·링크톡의 웹 시안 및 동작 보완. 담당자·책임자는 선택 역할만 즉시 저장한다. 원주문과 달라진 역할은 원주문 정보의 디자인 승인 아래 책임자→담당자 순으로 0~2행이다. 피드백 날짜는 오른쪽 상단에, 긴 평가와 키워드는 가용 폭 기준으로 배치한다. 코멘트는 두 줄에 더보기를 겹치지 않게 표시한다. [시안·실측](/Users/parkjongsun/.codex/visualizations/2026/12/03/01a23b6d-e06a-78f3-8fb3-203cb52d1506/dl17717-design-coverage.md) · [시안 없는 조건부 동작](/Users/parkjongsun/.codex/visualizations/2026/12/03/01a23b6d-e06a-78f3-8fb3-203cb52d1506/dl17717-figma-gaps.md).
- **검증** — 릴리즈 통합 후 기공소 웹 335, DLOS 534, 배정 판정 11, 아이콘 2건이 통과했다. 한영 주문 번역 키·변수 1,135개 일치, 치과·기공소·어드민·DLOS 타입, 수기 파일 포맷과 변경분 공백 검사 통과. 린트 경고가 있으나 푸시 훅 통과. E2E 타입 검사와 도구 테스트 252건 통과. E2E 영향 가드 NO_IMPACT. 생성·배송·상태·링크톡·피드백 경로의 선택자·문구·API를 대조했으며 E2E 파일 변경은 없다.
- **남은 것** — 사용자 요청은 PR 생성까지. 병합·배포하지 않았다. PR 생성 직후 GitHub에서 충돌 없음, 필수 리뷰 미완료, guard·verify 및 CodeRabbit 대기로 확인했다. 다음은 사용자 요청 시 웹 PR 리뷰 및 QA 대응이다. 웹 배포 트리거는 develop·stage의 lab/** 경로 등이다. 실제 주문 저장·발송·업로드·물리 출력·특수 CAD·스테이징 전체 E2E는 별도 단계다. 앱은 별도 세션에서 관리한다.
- **공유해야 할 정보** — 디자이너에게는 리메이크 추가금 이력과 좁은 폭의 표시 기준, QA에는 담당자·책임자 변경과 원주문 비교, 파일 회차, 피드백과 모달·레일 동작이 중점이다. 새 BE·PM 결정 요청은 확인되지 않았다.
- **문제** — 링크톡·추가금 3개 파일은 이전 스쿼시로 충돌했으나 릴리즈와 작업 전 파일이 같음을 확인해 검증한 수정본을 유지했다. 달력 3개 충돌은 릴리즈 공통 주 수 로직과 inline 홈 달력을 유지하고 compact 화살표만 분리하여 해결했다. 회귀 검사를 추가했다.
- **임의로 한 것** — 기존 판단은 바로 아래 검수 기록 참조. 이번 통합에서는 중복 주 수 계산을 제거하고 홈 달력에 별도 화살표가 전파되지 않게 했다. 새 기능 추가·강제 푸시·릴리즈 직접 반영 없음.
- **아직 켜져 있는 것** — 웹 전용 검증 서버·탭·임시 파일은 정리된 상태다. 사용자 창을 조작하지 않았다. 종료 시점에 로컬 3005 포트 리스너는 확인되지 않았다. 새 실행·배포·자동 추적 없음.

## 2026-12-15 · DL-17718 기공소앱 주문 상세 시안 보완 PR #70 · 병합 전 브레이크포인트

- **확인한 것** — [앱 주문 상세](https://www.figma.com/design/Fq4EuqKyvylml1zHEancrn/?node-id=109-13089)에서 최종 검수 이후 직접 하위 항목 83개 ID·이름·크기와 관련 댓글·답글 19건에 차이가 없었다. ID 대조만으로 기존 노드 안의 편집 전부를 확인할 수는 없다. [원주문 정보](https://www.figma.com/design/Fq4EuqKyvylml1zHEancrn/?node-id=360-67394)와 피드백·승인·추가금·모달 등은 이전 검수 근거를 재사용했다. 로컬 검수 자료 `~/.codex/visualizations/2026/12/14/01a272c6-d15c-7913-9406-bf76d60c7c51/DL-17718-order-detail-icons.html`에 모의 주문 121쌍, 아이콘 등 89건, 시안 목차 270개가 있다. 목차 전체를 기기에서 모두 검수한 것은 아니다.
- **커밋·푸시** — [PR #70](https://github.com/Innvoaid/dentlink-lab-app/pull/70), `feat/DL-17718@12f9f6b` → `release/v1.1.1@e39eafb`. 기존 워크트리 `~/Repository/worktrees/dentlink-lab-app-dl-17718`에서 대시보드 #69가 반영된 릴리즈를 기존 작업 브랜치에 통합했다(`838b7e7`). 공용 UI·아이콘 `32a6c55`, 본문·배정·승인과 시트 `80f83a2`, 이전 회차 추가금·첨부 `afdbae0`, 피드백 `12f9f6b`. #67 스쿼시 병합 이전 커밋이 이력에 남아 있으나 실제 릴리즈 대비 112파일(+1599/−938)이며 통합 전후 변경 내용과 PR 파일 목록 일치. 원격·로컬 일치, 작업 트리 깨끗함. Ready for review, 병합 가능 확인. PR 병합·CodePush·배포 없음.
- **된 것** — 책임자 없음 고정 첫 행, 직원 중 두 역할 모두 본인 우선·실제 배정에 체크. 리메이크 상단은 현재 회차만, 추가 정보의 디자인 승인 아래 원주문 책임자→담당자 중 직원 ID가 다른 항목만 0~2행. 원복 시 사라지며 원주문 책임자가 없었으면 책임자 없음으로 표시. 이전 회차 추가금 이력·건너뜀 종류·파일·메모·타임라인과 배송 달력, 긴 값, 아이콘·간격·선택 상태 보완. 관련 Jest 21개 묶음 267건과 변경 TS/TSX 87개 ESLint, diff 검사 통과.
- **남은 것** — 다음 시작은 사용자 지시에 따라 PR 검토 또는 병합 여부 확인. 12/14 배포본에는 이 변경이 없다. 별도 승인 전 병합·배포·리뷰 모니터링 금지. 모의 주문 검증 뒤 릴리즈 통합 시에는 자동 검사만 했다. 실제 읽음·배정 변경과 원복, 계정별 권한, 키보드와 화면 왕복, 첨부·링크톡·배송 조회는 실제 계정 QA에 남는다. 같은 주문·직원으로 웹과 앱을 함께 보면 읽음이 공유된다.
- **공유해야 할 정보** — 디자인은 정산 항목이 전혀 없을 때 모의 주문에서 회색 박스가 남은 사례를 실데이터에서 확인한 뒤 정책 결정. QA는 현재·연관 피드백의 날짜와 NEW, 배정 표시, 이전 추가금, 타 기공소 제한을 우선 점검. [DL-17718](https://innovaid.atlassian.net/browse/DL-17718)은 기존 배포분 READY FOR QA 유지. 이번에는 외부 댓글과 Jira 변경 없음.
- **문제** — 릴리즈 기준과 동일한 타입 오류 24건(기존 10건과 #69 반영 후 공용 번역 등록 중복 14건). 전체 Jest는 44개 묶음 508건 통과, 기존 App.test.tsx의 RNGestureHandlerModule 초기화 실패 1개 묶음. Prettier는 일반 소스 83개 통과, SVG 색인과 번역 파일 4개는 기존 서식 차이 유지.
- **임의로 한 것** — 피드백 예시가 없는 조합은 사용자 확정 의도에 따라 주문번호·평가를 좌측 위에서부터 채우고 NEW·일시·수정됨은 우측 상단에 둔다. 가용 폭이 좁으면 평가 묶음을 아래로 보낸다. 더보기는 두 줄에 실제로 들어가게 측정한다. 공통 토스트와 기존 메모 1개·500MB 한도를 유지했다. 임시 검증 코드·테스트 변경은 제품에 포함하지 않았다.
- **아직 켜져 있는 것** — 이 작업의 Metro와 두 검수 기기는 종료 상태. 자동 추적 없이 다음 지시 대기.

## 2026-12-15 · 기공소 웹 최종 검토와 좁은 폭 보완 · 미커밋

- 웹 `feat/DL-17717` @ `7f8ac83eb`. 120개 로컬 파일(기공소 44, DLOS 19, 아이콘 52, 공용 UI 4, 배정 테스트 1). 스테이징·커밋·푸시·PR·배포 없음. 최근 Figma 댓글·답글 50건은 직전 확인과 같았다. [주문 상세](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=232-35360) 13개 영역의 기존 기록, 현행 설명과 12개 관련 노드, 조건·권한과 공용 변경을 다시 확인했다. [검수표](/Users/parkjongsun/.codex/visualizations/2026/12/03/01a23b6d-e06a-78f3-8fb3-203cb52d1506/dl17717-design-coverage.md) · [시안 누락과 기존 기능](/Users/parkjongsun/.codex/visualizations/2026/12/03/01a23b6d-e06a-78f3-8fb3-203cb52d1506/dl17717-figma-gaps.md).
- 웹 공통 피드백 본문의 더보기가 둘째 줄 끝 글자와 말줄임표를 가렸다. 접힌 상태에서 버튼 실제 폭을 따로 확보했다. 전체 폭 기준 두 줄 초과 여부만 측정하고, 더보기·접기를 점검하는 회귀 테스트를 추가했다. 헤더는 CSS로 우상단 정렬하며 598px 분기를 두지 않는다. [좁은 예시](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=1139-30268)의 긴 문단은 웹의 기존 두 줄 합의를 유지한다. 둘째 줄이 짧아도 더보기는 우측이다.
- [배정 메뉴](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=1627-8362) 320px 창의 왼쪽 8px 잘림을 수정했다. 화면이 336px 미만이면 주문 상세에 한해 DLOS 여백 8px씩을 남겨 폭을 줄인다. 그 밖은 320px이다. [링크톡](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=808-104884) 번역 버튼은 내부 태그 덮어쓰기 대신 DLOS iconSize로 20px 지정. 아이콘 25종 생성·사용·내보내기 확인.
- 로컬 내장 브라우저에서 실제 React 컴포넌트와 모의 데이터로 한영 피드백 폭 320·420·1112, 배정 메뉴 폭 320·420·650, 역할별 선택값과 재선택 무요청, 링크톡 320·398·400 헤더와 스위치 전환을 확인했다. 임시 서버·탭·파일 정리. 사용자 3005와 Chrome은 조작하지 않았다. Lab 334, DLOS 529, 원주문 배정 11, 아이콘 2건 통과. Lab·DLOS·아이콘 타입, 한영 1,146키와 변수, 수기 소스 포맷, 공백 검사 통과. 린트 오류 0, 기존 경고 Lab 3·DLOS 4·공용 UI 10. 자동 생성 icon-type.ts 한 줄 형식은 원본 유지.
- 앱 소유 세션에 동일 기준과 이번 두 사례를 전달했다. 앱 완료 판정은 별도다. 웹에서 새로 결정이 필요한 정책은 발견하지 못했다. 실주문 변경·실물 인쇄·특수 CAD·스테이징 전체 화면 검증은 별도다. 다음은 사용자 로컬 확인 또는 별도 승인 후 커밋 준비.

## 2026-12-15 · 피드백 상단 정렬과 긴 평가 줄바꿈 반영

- **의도와 승인**. [피드백 아이템](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=704-15036) 및 [420px 예시](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=1139-30268). 디자이너의 목적은 주문번호 등 선택 데이터가 달라져도 정렬을 유지하는 것. 시안은 모든 조합을 담지 못하므로 빈 줄과 좁은 열을 피하는 반응형 보완을 사용자 승인으로 적용했다. 좁은 폭 설명은 날짜를 아래로 적었지만 그림과 확정 의견에 따라 날짜를 우상단에 유지한다. 시안이 있는 다른 화면을 임의 변경할 근거로 삼지 않는다.
- **웹 동작**. 현재·연관 공통으로 오른쪽 맨 위에 NEW(있을 때)와 일시·수정됨을 나란히 둔다. NEW가 사라져도 일시는 유지한다. 왼쪽에 연관 주문번호 링크가 있으면 그 아래에 평가, 번호가 없으면 평가부터 위에 채운다. 현재 주문은 응답에 번호가 있어도 링크 없음. 번호가 없고 남은 폭이 부족한 경우만 평가와 키워드를 함께 다음 줄로 내려 전체 폭을 쓴다. 회차·날짜 판정과 읽음·첨부는 유지한다. OrderFeedbackItem.tsx에서 CSS flex-wrap과 실제 내용 너비로 판단한다. 598px 등 고정 분기, 별도 JS 크기 측정 없음. [전후 비교](/Users/parkjongsun/.codex/visualizations/2026/12/03/01a23b6d-e06a-78f3-8fb3-203cb52d1506/dl17717-feedback-width.html).
- **확인**. 실제 로컬 Chrome 현재 1건·연관 4건. 837px 현재 항목에서 평가와 일시가 위 12px, 839px 연관에서 번호·일시는 12px, 평가는 38px로 확인. 제품 컴포넌트로 만든 모의 현재/연관 18개 조합을 320·420·1112px에서 실측. 일시 위 12px·오른쪽 16px 유지, 가로 넘침 없음. 420px의 긴 키워드 5개는 4줄에서 2줄로 줄었고 짧은 평가는 일시와 같은 줄. 1112px에서 번호 없는 긴 평가도 첫 줄. 앱 세션 01a272c6-d15c-7913-9406-bf76d60c7c51에 앱 시안도 모든 데이터 조합을 담지 못할 수 있으니 같은 의도로 검토·반영하도록 전달. 앱 결과는 별도.
- 레일은 추가금 이력과 별개. Chrome에서 긴 선택값으로 폭 399px에 내용 758px이 된 문제를 확인. 추가금 그리드의 열 최소폭을 0으로 잡아 DLOS Select 말줄임이 작동하도록 하고 패널 본문은 긴 단어를 줄바꿈했다. 기존 세로 스크롤과 공유 컴포넌트 유지. 모의 데이터로 레일 5종 400·320px 모두 가로 초과 0px, 선택값과 파일명 말줄임 및 하단 액션 확인. 실제 주문 저장 없음.
- Lab 17묶음 136개, 타입, 해당 파일 ESLint·Prettier, diff 검사 통과. 앱 세션에 피드백·긴 내용·조건별 누락 점검과 사용자 정정 요청 전달. 앱 검증은 별도. 임시 표본 서버·탭 종료, 사용자 3005 창 유지. 웹과 기록 모두 미커밋.

## 2026-12-15 · 리메이크 원주문 배정 표시 이전과 조건부 기능 점검

- 사용자와 디자이너의 [최신 원주문 정보 시안](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=1319-29613) 및 댓글 2047105793 반영. 기존 상단 ‘원주문 담당·책임’ 유지 방침을 대체한다. 웹 상단은 현재 회차만, 추가 정보 → 원주문 정보 → 디자인 승인 다음에 원주문 책임자, 원주문 담당자 순으로 0~2행이다. 현재 회차와 원주문의 직원 ID를 역할별로 비교한다. 동일·원복·일반 주문·회차 담당자 누락·배정 기능 없는 공유 기공소는 미표시. 원주문 책임자 미지정 상태에서 새로 배정하면 ‘없음’, 반대는 원주문 이름을 표시한다. 이력 안의 담당자/책임자, 기존 WebView 유지.
- 개편 전 e460fd9f3과 조건별로 대조했다. 이전 회차 추가금 이력 설명과 요청 수 및 상태·회차 구분을 복구했다. 전용 시안이 없어 기존 배송 이력의 펼침 UI와 파일 패널의 회차 표현을 적용했다. 승인 건너뜀은 디자인·시술 종류를 복구하고 리메이크 제목도 종류에 맞췄다. 클릭·수집은 계속 차단한다. 상태 변경·취소 모달, 스캔 임시 접수·삭제, 리메이크 편집, 덴처·밀링 등 기존 기능 유지. [누락 점검표](/Users/parkjongsun/.codex/visualizations/2026/12/03/01a23b6d-e06a-78f3-8fb3-203cb52d1506/dl17717-figma-gaps.md). 앱 세션 01a272c6-d15c-7913-9406-bf76d60c7c51에 최신 시안 및 책임자 먼저의 확정 순서로 정정 전달. 앱 반영은 별도.
- 웹 feat/DL-17717@7f8ac83eb 누적 120파일 로컬 변경, 스테이징 0. 미커밋 유지. Lab 타입, 관련 Jest 15묶음 124건, 공용 배정 비교 Vitest 11건, 이번 Lab 변경부 ESLint·포맷, 주문 한영 1,146키·변수, git diff --check 통과. 모의 컴포넌트 웹 실측 결과 2행 360×336, 1행 360×275, 0행 360×214px. 승인 설명 펼침·접힘, 추가금 이력과 건너뜀 표시 확인. 실서버 변경 요청·출력·배포 없음. 임시 검증 탭·서버·표본 정리, 사용자 Chrome·3005 유지.

## 2026-12-15 · 새 구현부터 시안 기준 적용 및 리메이크 원주문 표시 확인

- 사용자 공통 지시를 AGENTS.md에서 DEVELOPMENT_STYLE.md의 Figma And QA로 연결했다. 웹·앱 모두 첫 구현에서 디자인 시스템 컴포넌트·옵션·상태·실제 출력을 맞춘다. 기능, 조건부 정보·권한, 시각 검증을 분리한다. 기존 코드에만 있는 표시도 먼저 보고하며 사용자 지적이 있으면 같은 원인이 있는 다른 곳을 확인한다. 앱 담당 세션에 공통 요청과 원주문 표시 확인 전달. 앱 결과는 별도.
- [리메이크 시안](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=891-51345)과 주문 상세 페이지의 텍스트 9,943개에서 ‘원주문 책임’·‘원주문 담당’ 안내는 없었다. 개편 전 e460fd9f3에도 OrderAssigneeBar의 originalNotes에 해당 안내가 있었다. 원주문과 현재 회차의 각 직원 ID가 다를 때만 원래 직원 이름 또는 ‘원주문 책임자 없음’을 표시한다. 이번에는 확인 요청이라 보존. 시안 적용 완료와 구분한다.
- 추가금 폼의 하단 버튼과 정산액 간격, 수량 120×36, 안내문, 거절 상태를 보정했다. 웹에 한정해 DLOS NumberInput의 스타일을 확장했고 공용 EmptyState의 숫자 height에 px을 적용해 누락되던 높이를 복구했다. 파일·메모·추가금 200px, 타임라인 300px 사용. 실제 렌더는 모의 데이터로 추가금 5개 상태를 검증했다. 기본 438, 입력 614, 이력 카드 95·91·170, 빈 상태 200px. 요청 조건과 정산식은 그대로다.
- 웹 feat/DL-17717@7f8ac83eb, 누적 117파일 미커밋. Lab 타입·135건, DLOS 타입·529건, 한영 1,143키·변수, 변경부 포맷·린트 오류 0(기존 경고 3), 공백 검사 통과. [시안 대조표](/Users/parkjongsun/.codex/visualizations/2026/12/03/01a23b6d-e06a-78f3-8fb3-203cb52d1506/dl17717-design-coverage.md). 전용 탭과 3731만 종료하고 사용자 3005는 유지했다. 실주문 계정별 조합, 실제 저장·출력·CAD 및 전체 재배포 검증과 구분한다.

## 2026-12-15 · 웹 시안 재검수와 가격 표시 확인 · 미커밋

- 웹 `feat/DL-17717@7f8ac83eb`에 누적 115개 로컬 변경(Lab 42, DLOS 17, 아이콘 52, shared/ui 4). 추가 스테이징·커밋·푸시·배포 없음. 사용자 3005와 Chrome 유지, 전용 3731과 검증 탭 종료. [검수 내역](/Users/parkjongsun/.codex/visualizations/2026/12/03/01a23b6d-e06a-78f3-8fb3-203cb52d1506/dl17717-design-coverage.md)에 13개 영역과 69개 댓글·답글 검토, 코드·모의 화면·기존 검증 구분 및 예외 기록.
- 책임자 없음이 첫 항목이고 실제 직원 중 본인 우선. 긴 주문명에서도 날짜 유지. 피드백 날짜는 [넓은 시안](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=808-100934)에서 평가 행 우측, 번호·NEW는 그 위다. 내부 598px 이상에서 키워드만 줄바꿈하는 기준은 FE 판단(450+12+136). 바깥 880·715 카드에서 우측 여백 16px, [좁은 항목 420](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=1139-30268)에서 넘치면 아래 줄. 사진·뷰어, 인쇄·QR·더보기, 의사 선택, 달력·이력, 메모, 추가금, 웹 문구도 보정. 더보기 호버·희망일 마커와 범례의 색상은 그림 우선. 앱 세션에 검수 요청과 책임자·날짜·가격 사항 전달. 앱 완료 판정은 분리한다.
- 가격은 개편 전 `e460fd9f3`에서 LAB이 상세·추가금 탭에 함께 표시한 주문 요약이 지금 [추가 정보](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=619-36755)로 이동했다. 상품 정산단가×수량+옵션 정산액, 추가금, 할인은 기존 표시. 치과 총액·크레딧과 PVS 요금 제외. EDITOR 요약 미표시, 타기공소 금액 가림. 별도 추가금 요청 탭과 구분. 금액 계산·권한 변경 없음.
- 최종 Lab 타입과 20묶음 135건, 별도 임시 모의 렌더 11건, 한영 1,141키·변수, 공백 검사 통과. Lab 린트 오류 0, 기존 경고 3. 실제 주문 저장·출력·CAD·전체 튜토리얼 재실행이나 배포 검증은 이번 범위에 포함하지 않았다. 다음은 사용자 로컬 점검과 피드백이다.

## 2026-12-15 · 피드백에서 발견한 아이콘 차이와 웹 리소스 재검수 · 미커밋

- 웹 `feat/DL-17717` @ `7f8ac83eb` 누적 113개 파일이 로컬 변경 상태다. Lab 40, DLOS 17, 공용 UI 4, 아이콘 52(원본 25개와 생성 컴포넌트 25개, 인덱스·타입). 스테이지·커밋·푸시·배포 없음. 사용자 브라우저와 3005 서버는 건드리지 않았다.
- 사용자가 지적한 [연관 피드백](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=706-15235)의 새 창은 기존 유사 아이콘을 잘못 선택했다. 대각선 새 창, 사각 점 안내, 각진 화살표로 수정했다. 사진 뷰어는 아이콘 원본이 같아도 기본 버튼이 크기를 22px로 덮었다. 32px 버튼 안에 다운로드·닫기 22px, 축소·확대 18px, 이전·다음 20px로 보정했다.
- 리메이크의 대각선 클립과 메모의 세로 클립, 파일 다운로드·선택, 환자 목록 상태, 진행 단계, 승인 배너, 타임라인, 담당자·책임자, 의사 변경, 레일·추가금·달력·배송 등을 대조했다. [파일 일부 선택](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=597-20744) 때 전체 선택의 시각 표시는 회색 체크, 접근성은 mixed 유지. 다른 화면의 DLOS 기본 아이콘은 유지하고 주문 상세에서 옵션으로 지정한다. 신규 DLDS·CDN 자산 없음.
- 따로 놓인 이전 예시 `633:25277`과 `633:18867`은 '피드백 전체 보기' 패널이 있다. 현재 웹 [피드백 화면](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=808-100934)과 전용 컴포넌트 `704:15036` 기준으로 현재·연관 두 카드를 유지했다. 별도 패널은 추가하지 않았다. 튜토리얼 그림 속 달력은 실제 배송 버튼과 구분했다.
- React가 생성한 SVG 58종을 Figma 70개 사례와 같은 크기로 래스터화해 모양을 대조했다. [수정 전후 비교 그림](/Users/parkjongsun/.codex/visualizations/2026/12/03/01a23b6d-e06a-78f3-8fb3-203cb52d1506/dl17717-icon-qa.png) · [노드와 측정표](/Users/parkjongsun/.codex/visualizations/2026/12/03/01a23b6d-e06a-78f3-8fb3-203cb52d1506/dl17717-icon-audit.md) (이 Mac 로컬). 정규화한 알파 차이는 0~0.70%로 페이지 일치율이 아니다. 모의 응답으로 실제 컴포넌트의 HTML·스타일을 브라우저에서 검사했다. 펼침·접힘 20px과 방향, 주문번호 및 안내 14px, 뷰어 6개 버튼 크기와 색을 확인하고 임시 탭과 서버는 종료했다. 실주문 전 상태, CDN 원본, 특수 뷰어 전체 픽셀 검증은 미포함이다.
- 앱 세션에 실제 도형, 상속 색·크기, 상태별 차이 확인을 전달했다. 앱 검증은 별도다. 공유 기준은 DEVELOPMENT_STYLE.md에 반영했다. 다음은 사용자 로컬 확인, 추가 요청 전 미커밋 유지.
- 최종 검사로 기공소 웹 19개 묶음 133건, DLOS 58개 묶음 528건, 아이콘 2건이 통과했다. Lab·치과·어드민·DLOS·아이콘 타입, 포맷, git diff --check 통과. Lab 린트 오류 0건, 기존 Header 훅과 추가금 목록 훅 의존성 경고 3건이 있다.

## 2026-12-15 · 기공소 웹 디자인 QA 전 대조 결과 · 미커밋

[기준 페이지](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=232-35360) · 웹 DL-17717 · `feat/DL-17717` @ `7f8ac83eb` · [작업 위치](/Users/parkjongsun/Repository/dentlink-client-dl-17717/dentlink-client)

**현재 위치**. 누적 47개 파일(Lab 37, DLOS 6, 공용 UI 4)을 로컬에서 수정했다. 스테이지·커밋·푸시·PR·배포 없음. 사용자 포트 3005와 Chrome은 유지하고 검증용 탭과 3731 서버는 종료했다. 기공소앱 세션에 공통 검토 기준과 후속 발견 사항을 전달했다. 앱 결과는 별도다.

**방법**. 시안의 보이는 레이어·컴포넌트 변형·간격·색·타이포그래피, 기존 댓글과 후속 안내를 대조했다. 실제 Chrome에서 기존 로컬 주문을 읽기 전용으로 실측했다. 별도로 실제 React 컴포넌트에 모의 데이터와 동작을 연결하고 상태별 HTML과 스타일을 브라우저에서 검사했다. 이 검사는 실서버에서 모든 동작을 실행한 결과와 구분한다. 앞선 30개 화면 및 리메이크 19개 상태와 이번 21개 기본 상태는 중복이 있다. 긴 이름·파일 40건·긴 피드백·의사 빈 검색·대화·이력·달력과 폭별 사례를 추가 확인했다.

| 확인한 구역 | 결과와 근거 |
|---|---|
| [기본 화면](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=808-104884) | 실제 본문 최대 1,300, 왼쪽 880, 사이 20, 오른쪽 400px. 배경 #F9F9F9. 가용 폭 1,920·1,670·1,190·900에서 모의 배치와 문서 가로 넘침 확인. 가용 폭 1,190에서 레일 개폐 전후 제품과 배송 위치 동일. |
| [헤더](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=792-54218) | 헤더 60px, 안쪽 여백과 액션 간격, 인쇄·상태 변경 진입점 대조. 인쇄물 출력은 하지 않음. |
| [주문 상단](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=790-43490) | 치과·의사 라벨은 한 줄, 긴 이름은 줄바꿈. 담당자·책임자는 선택 즉시 해당 역할만 저장. 중복 모달 삭제. 취소창 딤은 실제 Chrome에서 상단·본문·좌우 모두 덮는지 확인. |
| [책임자 없음](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=1627-8362) | 미지정 트리거·체크·직원 우선순위·메뉴 높이 대조. 아바타 테두리와 자간 보정. 저장 실패 및 중복 방지 테스트. |
| [환자 정보](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=955-77087) | 본문 위 패널, 환자·케이스·주문 행 글자와 간격. 실제 주문 이동이나 수정은 하지 않음. |
| [상태 배너](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=698-24564) | 승인·거절·취소·보류 문구와 배지, 카드 겹침 10px. 기존 비포털 모달을 가두던 상위 레이어 격리 제거. |
| [리메이크](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=891-51345) | 회차·승인 배너·정보 행·승인 조건·첨부 진입 대조. 앞선 조건부 표본 858px. 이번에 회차 칩, 현재 회차 기본 표시와 파일 목록을 재확인. CAD 배너와 목록은 확인했고 실제 CAD 뷰어 조작은 후순위. |
| [제품 요약](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=795-55197) | 기존 TeethLayer 배율 유지. 카드 880에서 치식도 배경 400×344, 715에서 255×344 확인. 기존 덴처 단계는 별도 상태 표본과 테스트 참조. |
| [주문 의사](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=1561-33650) | 선호사항 비선택 색상, 목록과 빈 상태 대조. 실제 렌더 420×514, 행 380×65 네 줄에서 불필요한 스크롤 0. 검색 결과 없음 420×475, 안내 영역 380×221. |
| [피드백](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=704-15036) | 실제 연관 카드와 모의 긴 글, 주문 번호·키워드·날짜·더보기 스타일 대조. 정적 표본으로 더보기의 실시간 높이 감지까지 판정하지 않음. 읽음·N·수정됨 정책 유지. |
| [배송·달력](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=971-29439) | 출고 후 요약, 일정, 이전 배송 2건과 아이콘·행 간격 대조. 5주·범례 4종은 280×396, 범례 구역 254×55. DLOS 기본 6주 보존, 주문 상세만 해당 월을 포함하는 주 표시. 4·5·6주 마지막 날짜 테스트. |
| [레일](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=718-16502) | 빈 상태, 선택·회차·파일 40건, 메모 대기·입력·첨부·목록, 타임라인, 추가금, 추가 정보·주문 요약 대조. 파일 패널 67px은 업로드 날짜·서비스 포함, 메모·타임라인은 52px 간소화. 미리보기 동작과 다운로드 구분 유지. |
| [링크톡](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=808-104884) | 실제 대화의 글자 차이를 확인 후 주문 상세 데스크톱에서만 보정. 모의 대화로 날짜 10px 한 줄, 메시지 14px, 첨부 안내 12px, 전송 16px, 입력부 132px 확인. 기존 공용 링크톡의 동작·직원 날짜 형식은 유지. 공용 UI에 스타일 적용 대상을 식별하는 속성·구분용 span만 추가. |
| [튜토리얼](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=1377-25492) | 첫 진입·재진입 구성, 닫기와 다시 보지 않기, 코치마크 기준 대조. 이전에 합의한 위치 자동 보정·그라데이션·움직임 유지. 이번 정적 표본의 CDN 이미지 및 실제 순회는 새로 검증한 것으로 세지 않음. |

**시안과 달리 유지한 기준**

- 오른쪽 본문은 합의한 400px 기준이다. 시안 398px과 달라 최대 왼쪽 카드 880px과 882px의 차이가 있다. 치식도는 [최신 지시](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=1154-33052) 255~420px을 적용했다. 이전 원본의 최소값 247px과 다르다.
- 메모 한도는 시안 예시 10MB와 달리 승인된 500MB를 유지했다. PVS 행 배송 조회는 디자이너 별도 댓글에 따라 13px, 상단은 14px. 튜토리얼 제목은 [검정 요청](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=1372-27559#2046950932)을 재진입에도 적용했다.
- 책임자 메뉴는 원본 기호의 ‘담당자 변경’과 구분선 대신 실제 웹 예시 ‘책임자 변경’과 구분선 없음에 맞췄다. 의사 변경 검색 결과 없음에서 유효한 변경 대상이 없으면 완료 버튼은 비활성이다. 사진 없는 직원은 기본 아바타를 쓴다.

**FE 판단과 검증 한계**. 월별 주 수 조정, 치식도 중간 폭의 제품 옵션 우선 배분(420px), 긴 이름 줄바꿈은 시안을 구현하는 과정에서 정했다. 링크톡 영문은 Lato 우선, 없으면 기존 Pretendard로 표시한다. 신규 폰트·CDN 파일·DLDS는 추가하지 않았다. 기존 공용 링크톡·WebView와 특수 뷰어는 남아 있다. 메모 임시 첨부 배경 #F6F6F7과 책임자 점선 등 일치 토큰이 없는 색은 해당 영역에서만 사용했다. 실제 CDN 이미지의 원본 대조, 실주문 저장·전송·파일 업로드·출력, 모든 프레임의 픽셀 단위 동등성은 이번 검사로 증명하지 않았다.

**검사**. Lab 19개 묶음 132건, DLOS 58개 묶음 527건 통과. Lab·치과·어드민·DLOS 타입 검사, 영한 주문 키 일치, 포맷·git diff --check 통과. Lab Header의 기존 경고 1건. 공용 UI 린트는 상위 ESLint 플러그인 중복 때문에 패키지 설정을 지정해 검사했고 변경 전과 같은 경고 10건, 오류 0건이다.

**다음**. 사용자의 로컬 확인과 후속 요청을 기다린다. 이 변경은 스테이징에 없다. 동일 브랜치에서 미커밋 변경을 보존하고 후속 커밋·배포 요청을 별도로 받는다. 웹·앱 공통 사전 검수 원칙은 DEVELOPMENT_STYLE.md에 기록했다.

## 2026-12-15 · 웹 상단 모달 겹침, 담당자·책임자 즉시 변경, 리메이크 재검수 · 미커밋

- 웹 feat/DL-17717@7f8ac83eb 누적 34개 파일 로컬 변경. 스테이징 반영 전이다. 작업자가 실행한 localhost:3005 및 Chrome은 유지했고 별도의 모의 화면 서버는 종료했다. 실제 주문 취소, 상태 저장 또는 직원 변경은 실행하지 않았다.
- 주문 취소창의 딤 위로 좌측 메뉴·상단 헤더·우측 레일이 보이는 것을 사용자의 Chrome에서 확인했다. 직전 로컬 수정에서 배너를 10px 겹치려 HeaderStack에 isolation, TitleCard에 z-index를 둬 카드 안의 기존 비포털 모달(주문 취소·상태 변경)이 갇혔다. 레일·튜토리얼 또는 딤 색상 결함이 아니다. 헤더의 레이어 격리를 제거하고 배너 테두리를 inset으로 바꿨다. 공용 모달·딤·z-index는 유지했다. 실제 열린 취소창 수정 전후 같은 네 지점(메뉴/헤더/본문/레일) 최상단 요소를 확인했고 수정 후 딤이 모두 가렸다. 실제 상태 변경 컴포넌트에 모의 주문을 넣어 가용 폭 1670/1245에서 레일 위 딤을 확인했다. 승인 배너 10px 겹침 유지. OrderHeader.test에 모달 조상 스타일 회귀 검사 추가.
- 추가로 코드에서 의사 변경·QR 인쇄·파일 및 피드백 사진·추가금·환자 정보는 포털 사용, 기존 배송 일정·링크톡 선호사항 모달은 헤더 외부에 렌더링됨을 확인했다. 전부 실주문으로 동작시킨 것은 아니다. 추후 포털 없는 창을 새로 격리된 레이어 안에 넣으면 재발 가능하다.
- [웹 선택](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=717-16017) 및 [미지정](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=1627-8362). 개편에서 드롭다운 선택 후 기존 통합 변경창까지 열던 중복을 삭제했다. 웹은 고른 역할만 바로 저장, 같은 값은 요청 없이 닫기, 책임자 해제 null, 저장 중 재선택 방지, 실패 시 기존 표시 유지. 책임자 알림은 역할에 맞게 한·영 구분했다. WebView의 기존 단일 변경창은 유지했다. 메뉴 선택 이후 확인이 실제 필요한 삭제·취소나 인쇄 옵션은 보존했다.
- [리메이크](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=891-51345), 승인 864:50243, CAD 864:50636, 조건 864:49115. 모의 주문 리메이크 19상태를 대조했고 승인 조건 화살표 간격 4px·자간, CAD 첨부 전 하단 10px, 제작 가능 인라인 아이콘을 수정했다. 대표 4회차 주문의 1차 이력은 높이 858px 일치. 우측 열 400px 합의로 해당 본문 폭은 880px(시안 882px). 현재 회차 기본 / 선택 회차 첨부 파일 연결 유지.
- Lab 15개 묶음 112개, DLOS 58개 묶음 524개 및 두 타입 검사, 포맷과 git diff --check 통과. Lab 린트 기존 Layout/Header.tsx:67 경고 1건. 기공소앱 세션 01a272c6-d15c-7913-9406-bf76d60c7c51에 중복 단계·리메이크와 고정 영역 위 모달·닫은 뒤 복구 점검을 전달했다. 앱 결과는 별도. 다음은 사용자 로컬 확인 및 추가 피드백 대기. 제품·개인 기록 미커밋 유지.

## 2026-12-15 · 웹 디자인 재대조 2차 및 책임자 미지정 시안 반영 · 미커밋

- [웹 주문 상세](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=232-35360) 13개 섹션의 구조와 변경점을 비교했다. 페이지 원댓글 69개와 연결 답글 54개 검토. 모든 인스턴스 픽셀 동등을 의미하지 않는다. 사용자 후속 지시로 책임자 보류 해제. 공통 실측 원칙을 DEVELOPMENT_STYLE.md의 Web and app visual verification에 정리하고 기존 기공소앱 세션에 원칙과 책임자 후속 요청을 전달했다. 앱 코드와 기기 검증은 앱 세션 소관.
- [책임자 없음](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=1627-8362) 시안으로 편집 가능한 웹 주문에서 미지정일 때도 지정할 수 있다. 미지정이면 없음이 첫 줄에 체크, 지정 상태는 기존 본인 다음에 없음 유지. 두 경우 직원 중 본인 우선, 원주문/리메이크 변경 확인 모달과 기존 수정 제한 유지. 목록 DTO에 사진 주소가 없어 기본 사람 아이콘 사용. DLOS에 없는 점선 #c7c7cc는 미지정 아이콘에만 적용. 공용 ActionMenu 간격은 기존 기본값 유지, 주문 담당자·책임자만 10px 사용.
- [디자이너 제목 색상 댓글](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=1372-27559#2046950932)과 첫 진입 변경 기준으로 재진입 제목도 검정으로 통일했다. 재진입 원본은 보라색이 남았고, 문구는 기존 확정본 유지. 상태 배너와 카드 10px 겹침, 추가금 그룹·요청 간격·버튼과 빈 패널 수, 리메이크 테두리·CAD 목록 여백, 파일명 자간 0.15px 반영. CAD 파일명은 Lato 우선, 번들에 없어 미설치 환경에서 기존 Pretendard 사용. 링크톡 공용 메시지·날짜의 기존 DLDS 구현을 교체하거나 신규 DLDS를 추가하지 않았다.
- 모의 데이터와 실제 컴포넌트로 생성한 30개 로컬 렌더링 결과를 본문 가용 폭 1670/1190에서 검사. 모두 상단과 본문 표시 및 문서 가로 넘침 없음. 대표 실측은 미지정 버튼 110×34, 후보 5명 메뉴 320×398, 여는 간격 10(모의 좌표로도 확인), 승인·거절 포함 상단 약 211, 취소·보류 234, 리메이크 858, 펼친 CAD 169, 로컬 표본 파일 썸네일 32×32. 링크톡은 모의 대화 및 실제 날짜·말풍선 부분, 팝업은 모의 주문에서 확인. 실제 앱 연동, STG 로그인 주문, 실데이터 대화·파일, 튜토리얼 CDN 이미지 최종 표시는 미검증. 사용자 제공 개발 S3 직접 링크는 쿼리 유무 모두 HTTP 403으로 CDN 실패로 해석하지 않는다.
- 웹 feat/DL-17717@7f8ac83eb 누적 27파일 미커밋. Lab 15개 묶음 111개와 DLOS 58개 묶음 524개, 양쪽 타입 검사, 변경 파일 포맷·git diff --check 통과. 린트 오류 없음, 기존 Layout/Header.tsx:67 경고 1건. 검증용 파일 제거와 전용 서버 종료. 커밋·푸시·배포 없음. 다음 점검은 위 실데이터 및 서체 차이와 사용자 확인 후 진행한다.

## 2026-12-15 · 기공소 웹 주문 상세 디자인 재대조 중간 기록 · 미커밋

- STG에서 폰트·간격 불일치 제보. [주문 상세 Figma](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=232-35360)의 시안·설명·댓글을 검토했다. 기존 앱 세션 01a272c6-d15c-7913-9406-bf76d60c7c51에 앱 기준 대조·수정·미커밋 요청을 먼저 전달했다. 앱 검증 결과는 별도다.
- 기존 웹 워크트리 feat/DL-17717@7f8ac83eb 기준 lab·shared·clinic·admin이 origin/stage@713616a4a와 같음을 확인한 뒤 24개 파일을 로컬에서만 수정했다. 주문 상세에서 DLOS에 Next 폰트를 연결하고 리셋에 의해 풀린 굵기, 헤더·카드 여백, 상태·담당자·의사 선택, 제품·배송·피드백·링크톡 헤더, 레일과 패널을 조정했다. DLOS ActionMenu는 선택 표시와 포털 스타일을 선택적으로 받는다.
- 제품 요약 전용 시안 우선으로 옵션은 왼쪽 정렬. 합의된 오른쪽 열 400px과 치식도 배경 255~420px 유지. 중간 너비에서는 옵션에 최대 400px까지 우선 배정하는 보간 방식을 FE에서 정했다. 레일을 열어 카드가 715px이면 치식도 배경 255px, 옵션 400px. 본인 우선·권한·기존 액션·직원 날짜 정책 유지.
- Lab 108개, DLOS 524개 테스트와 타입 검사, 변경 파일 포맷 및 diff 검사 통과. Lab 설정으로 검사한 린트는 기존 Layout/Header.tsx:67 의존성 경고 1개. STG는 로그인 화면까지만 확인. 실제 컴포넌트를 모의 데이터로 렌더링한 로컬 브라우저에서 대표 상태와 반응형을 측정했다. 검증용 임시 파일은 제품 저장소에서 제거하고 전용 서버 종료. 다음 확인은 로그인된 실제 주문의 파일 썸네일·링크톡 대화와 나머지 상태. 커밋·푸시·배포 전이다.

## 2026-12-14 · DL-17877 배송 E2E 후속 릴리즈·stage 병합 완료, 사용자 결과 확인 대기

- 사용자 요청으로 [#5065](https://github.com/Innvoaid/dentlink-client/pull/5065)를 승인 대기 상태에서 관리자 스쿼시 병합해 `release/v1.97.0@336bc1b57`에 반영했다. 기존 `feat/DL-17877@ea7614046`은 로컬·원격 그대로 두었다. 제품 저장소 워크트리 깨끗함.
- 이전 `stage@da4973e50`에 별도 변경·열린 PR·보호 규칙이 없음을 확인하고 `refs/recovery/stage-before-dl17877-shipment-price-20261214`에 보존했다. 원격 stage를 기존 SHA 조건으로 삭제하고 최신 master `d77c0b80d`에서 미존재 조건으로 다시 만들었다. 이전 #5064와 동일한 앱 변경 해시, 가드 NEEDS_RUN 기록 및 검사 통과. 기존 린트 경고가 있었고 푸시 훅 통과.
- [#5066](https://github.com/Innvoaid/dentlink-client/pull/5066) 302개 파일이 로컬 비교와 일치. 첫 300개에 clinic 10·lab 132·admin 35개가 포함되어 세 서비스 배포 트리거에 해당한다. 23:42 KST 일반 병합 후 원격 `stage@713616a4a`의 두 부모는 master·릴리즈 순서이고 최종 트리는 릴리즈와 작업 브랜치와 동일하다. 이전 stage와의 차이는 E2E·문서 9개뿐이다. 실제 4010 제외 코드도 원격 반영 확인.
- 사용자 지시로 **병합 확인에서 종료**. 배포·STG E2E·슬랙 결과는 사용자가 확인한다. 수동 배포·실서버 테스트·결과 추적은 하지 않았다. 내일 사용자 공유 결과로 재개한다. 가격 조회 오류로 인한 배송 6건 제외는 전체 검증 완료가 아니다. 정상 가격이면 자동 실행되며 가격표와 서버 조회 조건의 원인 구분은 여전히 미확정이다.
- 후속 참고. #5065의 경미한 CodeRabbit 의견 2건은 이번 병합 요청에서 수정하지 않았다. [팀용 E2E 가이드의 조건부 제외 설명](https://github.com/Innvoaid/dentlink-client/pull/5065#discussion_r4914047874)과 [판정기 화살표 함수 표기](https://github.com/Innvoaid/dentlink-client/pull/5065#discussion_r4914047893)다. README·백로그·코드·PR 본문에는 제외 근거가 이미 있다.

## 2026-12-14 · DL-17877 배송 가격 조회 불가 조건부 제외 · PR #5065까지

- [12/3 19:06 KST](https://github.com/Innvoaid/dentlink-client/actions/runs/47080934552)가 마지막 STG 전체 판정 통과(104 통과, 기존 허용 제외 5). [12/4](https://github.com/Innvoaid/dentlink-client/actions/runs/47321506513)와 [12/7](https://github.com/Innvoaid/dentlink-client/actions/runs/47770618143)은 각각 102 통과·1 실패·1 미실행·5 제외. 세부 리포트 보관 만료로 같은 원인인지 미확인. 12/3과 12/14 첫 실패 사이 주문 옵션 검증·저장 코드는 동일. 12/14 첫 실행은 필수값 누락, #5063 반영 후에는 저장 요청까지 진행한 뒤 서버 가격 조회 4010. 설정 변경 이력과 서버 결함은 구별되지 않음.
- 사용자가 전용 테스트 데이터 문제로 인한 실패를 구분하고 PR까지만 요청. 기존 작업 브랜치에 동일 트리인 릴리즈 이력을 통합하고 `feat/DL-17877@ea7614046` 푸시. [PR #5065](https://github.com/Innvoaid/dentlink-client/pull/5065) → `release/v1.97.0@27388f64d`, Ready, 9개 파일 확인. 제품 코드·계정·서버 설정·Jira 변경, 병합·배포·실서버 재실행 없음.
- STG 04 첫 주문 첫 시도에서 같은 주문 PUT과 Night Guards 2402의 정확한 옵션 4쌍, HTTP 400 및 4010 가격 메시지가 맞을 때만 연속 6건을 명시적으로 제외. 6개 사유·시나리오가 전부 일치하고 나머지가 통과하면 CI 통과, 알림에 사유 표시, staging_full_verified=false. 실제 실행 0건, 다른 오류·시도·환경은 허용하지 않음. e2e/README.md와 백로그에 반영. 다른 케이스로 확대하지 않는다.
- Playwright 격리 모의 실행 6가지(지정 오류, 정상, 500, 두 번째 주문, DEV, 재시도), E2E 회귀 252건, 타입 검사, 변경 코드 포맷, 가드 및 푸시 검사 통과(기존 lint 경고, 275건). 다음은 STG 전용 거래의 적용 가격표·유효기간 및 서버의 옵션 가격 조회 조건 확인. 가격 정상화 시 6건은 자동 재개되며 STG 전체 판정은 별도 확인. 사용자 지시 전 병합·배포하지 않는다.

## 2026-12-14 · DL-17877 STG E2E 후속 조사 · 배송 준비 주문 가격 오류 4010

- [Slack](https://innovaidhq.slack.com/archives/C09613TBE5A/p1797252828781869) · [실행 49288722735](https://github.com/Innvoaid/dentlink-client/actions/runs/49288722735) 판정·리포트·trace 확인. 시작과 종료 모두 `da4973e50`이고 세 서비스 BUILD_ID 유지. 109건 중 통과 98, 실패 1, 미실행 5, 허용 제외 5, flaky 0. 이전 6건 중 치과 틀니·ISV 2건 및 기공소 상태·피드백까지 5건은 첫 시도에 통과.
- `04_labShipment.spec.ts:105`는 이전 필수값 누락을 넘어 저장 단계에 도달했다. 3회 모두 Night Guards(2402)의 현재 카탈로그와 필수값 ID가 일치했지만 PUT /lab/orders/{id}/option에서 HTTP 400, 4010 Option value price is not found. 후속 주문·배송·픽업 5건은 미실행. 모의 검증으로는 실제 가격 적용을 확인하지 못했다.
- **전용 그룹 유지 확인**. 12/14 #5063 전후 두 실행의 trace 3회씩 모두 문서상 STG E2E Clinic 2158·Lab 2178, Night Guards 2402 및 필수 옵션 ID 동일. 이전 3회는 옵션 PUT이 없고 수정 후 3회는 4010이다. [12/3 전체 통과](https://github.com/Innvoaid/dentlink-client/actions/runs/47080934552)와 12/14 첫 실패의 배송 테스트·옵션 검증·저장 코드가 같다. 12/3의 상품 응답은 보관 기한이 지나 비교 불가. 전용 그룹 신설을 제안하지 말고 기존 그룹에서 상품 옵션·적용 가격 변경 이력과 서버 조회 기준을 확인한다.
- STG E2E 대상에 적용되는 가격표에서 CASE인 Durasoft (Hybrid) 4705와 테스트용으로 선택한 ondo° Standard 7005부터 확인한다. 응답은 문제의 옵션을 특정하지 않으며 Datadog 해당 시간대 조회로도 특정하지 못했다. INFORMATION 기본값·체크박스도 전송됨. 가격 설정과 서버 조회 조건 중 어디에 문제가 있는지 미확정.
- 사용자 요청은 조사만. 재실행·제품/테스트/설정·Jira 변경 없음. 다음 요청 시 고정 배송 품목의 유효 가격을 확인해 관리 가능한 조합을 유지한다. 임의 대체·skip·재시도로 숨기지 않는다. 별도 승인 후 04 전체와 스테이징 전체를 검증한다.

## 2026-12-14 · DL-17877 E2E 수정 #5063 · 릴리즈 → stage #5064 일반 병합 및 배포 시작

- 사용자 요청으로 [실패한 스테이징 E2E](https://github.com/Innvoaid/dentlink-client/actions/runs/49272235059)의 6건 모두 처리했다. 기존 웹 워크트리에서 `release/v1.97.0@3477ea46a` 기반 `feat/DL-17877@3c1825e63`을 커밋·푸시했다. [일반 PR #5063](https://github.com/Innvoaid/dentlink-client/pull/5063) 릴리즈 병합 완료. [DL-17877 댓글](https://innovaid.atlassian.net/browse/DL-17877?focusedCommentId=45660) 등록. Ready for Deploy 유지.
- 원인 분류를 바로잡았다. 기공소 3건, 치과 3건이다. 기공소 상태·피드백 2건은 주문 상세 방문 시 Playwright 페이지에 동작 줄이기를 적용해 안내의 실제 버튼을 클릭한다. 기공소 배송용 주문 1건은 STG 상품 조회 응답과 실패 화면에서 필수 타입과 체크박스 누락을 확인했다. 공통 주문 3단계로 Durasoft, Normal, ondo° Standard, 필수 옵션을 입력·검증한다. Standard는 테스트용으로 선택했다.
- 치과 틀니는 재료 버튼이 없어 현재 1-6 teeth 기본값과 A2를 사용한다. Insta Smile과 추가정보 UI 검증은 Natural과 Ideal로 맞췄다. E2E_ENV를 우선해 원격 DEV의 기존 값을 유지한다. 제품·워크플로·테스트 목록·허용 제외·재시도·제한시간 변경 없음.
- E2E 및 세 서비스 타입 검사, 회귀 검사 250건, 변경 파일 Prettier, 푸시 훅(기존 린트 경고, 공용 275건), 가드 통과. 격리한 Chromium 모의 화면에서 첫 방문·재방문 안내 처리와 3종 옵션 입력·다음 단계 이동을 확인했다. 실제 STG 통과 증거와 구분한다.
- 사용자가 승인 대기 중인 [#5063](https://github.com/Innvoaid/dentlink-client/pull/5063)의 관리자 스쿼시 병합을 지시했다. 21시 11분 KST `release/v1.97.0@27388f64d` 반영, 작업 브랜치와 트리 일치. 기존 원격 stage는 이전 릴리즈와 트리 동일, 별도 PR·보호 규칙 없음. `refs/recovery/stage-before-v1.97.0-dl17877-20261214`에 `d6e40be1c`를 보존하고 SHA 조건부로 삭제했다. 첫 재생성 시 zsh가 변수 뒤 콜론을 해석해 실패했다. 최신 master를 다시 확인하고 전체 SHA와 원격 미존재 조건으로 재생성해 `origin/stage=origin/master=d77c0b80d`를 확인했다.
- [릴리즈 전체 PR #5064](https://github.com/Innvoaid/dentlink-client/pull/5064) 변경 296개가 로컬과 일치. E2E 가드 NEEDS_RUN. 21시 14분 KST 일반 병합으로 `stage@da4973e50` 생성. 부모는 순서대로 `d77c0b80d`, `27388f64d`이고 최종 트리는 릴리즈와 동일하다. 이 SHA에 대한 [치과](https://github.com/Innvoaid/dentlink-client/actions/runs/49283734952)·[기공소](https://github.com/Innvoaid/dentlink-client/actions/runs/49283734864)·[관리자](https://github.com/Innvoaid/dentlink-client/actions/runs/49283734993) STG 배포 시작 확인. 이후 상태·기능 QA 미확인.
- 요청 시 치과 STG 배포 성공 후 연결되는 별도 E2E에서 이전 실패 6건 및 미실행 28건 포함 전체 판정을 확인한다. 별도 실행·폴링·수동 알림은 하지 않았다.

## 2026-12-14 · DL-17717 웹 빌드 오류 수정 PR #5060 병합, 치과·기공소 DEV·STG 배포 성공 후 QA 대기

- 실패한 배포는 [develop #5058](https://github.com/Innvoaid/dentlink-client/pull/5058)과 [stage #5059](https://github.com/Innvoaid/dentlink-client/pull/5059)다. 두 트리는 [PR #5055](https://github.com/Innvoaid/dentlink-client/pull/5055) 병합본 `release/v1.97.0@8bdbc4002`와 같다. 치과·기공소는 Next 타입 검사에서 중단, 관리자는 양쪽 성공. v1.94.0은 개편 이전이며 사용자가 실패한 버전부터 수정하도록 확인했다.
- [치과](https://github.com/Innvoaid/dentlink-client/actions/runs/49256683726)는 공용 링크톡·추가금을 통해 들어온 DLOS가 Docker builder에서 React를 찾지 못했다. DLOS 버튼·첨부 아이콘과 추가금 화면을 Lab에서 공급하고 shared/ui의 DLOS 의존성을 제거했다. 기공소 레일과 기존 웹뷰 추가금 탭, 일반 전송·서포트 모드 조건 유지.
- [기공소](https://github.com/Innvoaid/dentlink-client/actions/runs/49257019543)는 2GB 힙 소진. 인프라·Dockerfile·워크플로·메모리 한도·도구 버전 그대로 유지. Next 배포 빌드에서만 `lab/tsconfig.build.json`을 선택해 테스트와 테스트 전용 전역 타입은 별도 검사한다. 엄격 모드 유지. 전체 1,109개 진입 파일 중 191개 테스트만 분리했고 기존 개발·전체 타입 검사 설정은 유지했다.
- Node 20.19.5·TypeScript 5.0.4에서 Next 타입 검사 통과. 치과는 DLOS 의존성이 없는 조건에서 DLOS TSX 유입 0건, 기공소는 2,048MB와 1,984MB에서 통과. 기공소 전체 타입 검사 5,114파일 통과. 실제 설정 파일 로딩 없이 Jest 기공소 108·치과 37건 통과. 변경 파일 ESLint 신규 지적 없음(기존 오류 4·경고 48). 로컬 검증 시점에는 Docker 전체 빌드와 배포는 미확인. 이후 배포 결과는 아래 기록 참조.
- **후속 PR**. 기존 `/Users/parkjongsun/Repository/dentlink-client-dl-17717/dentlink-client`에서 릴리즈 동기화 `9e0ffca47`(트리 8bdbc4002와 동일), DLOS 분리 `95b4b6398`, 빌드용 검사 분리 `800c0b95f`를 푸시했다. [일반 PR #5060](https://github.com/Innvoaid/dentlink-client/pull/5060) `feat/DL-17717@800c0b95f` → `release/v1.97.0@8bdbc4002`. 생성 시 OPEN·병합 가능·자동 병합 없음. 로컬과 원격 일치, clean. 스쿼시된 #5055 이전 커밋까지 총 57개가 표시되지만 실제 차이는 Lab 12개, shared/ui 7개, 잠금 파일 1개다.
- **CodeRabbit #5060**. 12/14 [함수 선언 지적 1건](https://github.com/Innvoaid/dentlink-client/pull/5060#discussion_r4911613310)을 `7f8ac83eb`에 반영·푸시하고 검증 근거로 답변 후 해결했다. `lab/next.config.js`의 `getNextConfig` 선언만 분리했다. 실제 Next.js 로더로 변경 전후 설정과 배포 빌드·개발·서버·테스트의 tsconfig 선택이 같음을 검증했다. 세 서비스 타입 검사·푸시 훅·공용 275건 통과, 기존 린트 경고, E2E NO_IMPACT. 미해결 0건. 마지막 확인된 봇 리뷰는 800c0b95f이며 새 HEAD에 대한 추가 리뷰는 미확인이다.
- **추가 확인**. 세 서비스의 전체 타입 검사, 푸시 훅(기존 린트 경고, 관리자 DLOS 가드, 공용 테스트 275건) 통과. E2E 가드 NO_IMPACT, 배송·상태 변경·링크톡·피드백 흐름 정적 대조. 실제 E2E 미실행. [DL-17717 댓글](https://innovaid.atlassian.net/browse/DL-17717?focusedCommentId=45658) 등록 및 Ready for Deploy 확인. DL-17871은 앱 세션의 합의된 예외 포함 개발 완료 유지.
- **병합·배포**. 12월 14일 19시 43분 KST [PR #5060](https://github.com/Innvoaid/dentlink-client/pull/5060)의 최종 `7f8ac83eb`가 [release/v1.97.0의 3477ea46a](https://github.com/Innvoaid/dentlink-client/commit/3477ea46a8d2f4d47014f7e8264a35b2c0d17e5c)로 병합된 것을 확인했다. 사용자가 CodeRabbit 추가 리뷰를 기다리지 않고 병합·배포했다고 알렸다. 수정분만으로는 치과웹 자동 배포를 예상하지 않았으나 실제로는 양쪽 환경에서 두 서비스 모두 push로 실행됐다.
- **배포 결과**. 12월 14일 20시 8분 KST에 GitHub Actions 확인. `develop@eb17f82b2`([기공소](https://github.com/Innvoaid/dentlink-client/actions/runs/49268125743)·[치과](https://github.com/Innvoaid/dentlink-client/actions/runs/49268125736))와 `stage@d6e40be1c`([기공소](https://github.com/Innvoaid/dentlink-client/actions/runs/49268253993)·[치과](https://github.com/Innvoaid/dentlink-client/actions/runs/49268253914)) 모두 `3477ea46a`를 포함하고 소스 차이 없음. 네 건 모두 이미지 빌드·게시와 ECS 배포 성공. 치과 STG 서울·오하이오 모두 롤백 검사 통과. 일회 확인 예약 삭제. 기능 QA는 별도다.
- **배포 후 별도 E2E**. 12월 14일 20시 46분 [Slack](https://innovaidhq.slack.com/archives/C09613TBE5A/p1797248766918759) · [STG 실행 49272235059](https://github.com/Innvoaid/dentlink-client/actions/runs/49272235059) report.json 확인. 70 통과, 6 실패, 28 미실행, 5 허용 제외. 실행 절차는 master@d77c0b80d, 실제 테스트는 배포 커밋 stage@d6e40be1c. master를 포함하고 릴리즈의 #5055 테스트 변경도 들어 있다.
- 기공소 상태 변경·피드백 2건은 e2e/clinic/utils/lab.ts:66에서 튜토리얼의 ‘안내 닫기’ 클릭 시 위치가 안정되지 않아 90초 만료. shared/dlos/src/components/Tutorial.tsx에서 닫기 버튼을 포함한 말풍선이 계속 상하 이동한다. 치과 주문 작성 4건은 3단계에서 Co-Cr Frame 1건·Natural I 2건 버튼 표시 대기, 배송 테스트용 주문의 다음 단계 이동 대기 1건이 시간 초과했다. 치과 쪽 근본 원인은 미확정.
- **초기 조사 당시**. 사용자가 조사를 요청해 결과만 확인했다. 수정·재실행·모니터링 없음. 후속 요청 시 기공소 E2E에서만 동작 줄이기 설정으로 닫기 안정성을 검증하고 치과 4건은 별도 분리해 확인한다. 제품 QA는 접수 대기.
- **다음 공용 UI 변경 시**. 서비스 분기 안에서만 그리는 컴포넌트도 정적 import가 있으면 다른 앱의 타입 검사에 포함된다. 새 workspace 의존성이 들어오면 소비 서비스별 builder 복사 목록과 실제 배포 Node 한도에서 먼저 검사한다. 로컬 전체 의존성과 큰 힙으로 통과한 검사만으로 배포 가능하다고 판단하지 않는다.

## 2026-12-14 · DL-17718 기공소앱 개발 iOS TestFlight 1.1.1 (1)

- 19:39 KST 개발 iOS 앱에 `release/v1.1.1@64c110811`을 `yarn fastlane-ios:dev`로 업로드했다. App Store Connect에서 VALID 및 IN_BETA_TESTING 확인. 자동 배포 내부 그룹에 새 빌드가 포함됐다. [DL-17718 댓글 45659](https://innovaid.atlassian.net/browse/DL-17718?focusedCommentId=45659), READY FOR QA 유지.
- Match 복호화와 기존 배포 인증서·프로필 설치는 성공했다. 첫 아카이브는 자동 서명이 개발용 프로필을 찾지 못해 실패했다. 사용자 승인 후 이번 실행에만 `XCODE_XCCONFIG_FILE`로 DentlinkLabDevelopment 타깃에 수동 서명과 기존 Apple Distribution 및 Match App Store 프로필을 지정해 같은 스크립트로 성공했다. 빌드 직후 임시 파일을 삭제했고 당시에는 암호를 저장하지 않았다. 앱 코드·스크립트·프로젝트 설정은 그대로여서 다음 빌드 때 서명 선택을 다시 확인한다.
- 서명된 IPA의 앱 식별자·버전과 내장 JS에 주문 상세 탭, 연관 피드백 조회, 두 읽음 영역과 분석 코드가 포함된 것을 확인했다. iOS Development v56은 1.1.0 대상이고 빌드 이후 변경이 없어 별도 CodePush는 생략했다. 기존 iOS 스테이징 v86과 Android 개발·스테이징 1.1.1 (12)는 그대로다. 상용 배포 없음.
- 사용자 확인으로 iOS·Android 모두 개발·스테이징에서 반영된 앱이 실제 기기에서 정상 실행됐다. Android 두 환경과 iOS 개발은 1.1.1, iOS 스테이징은 v86 적용 시 1.1.1.86 표시가 정상이다. 추가 CodePush는 필요 없다.
- 12/14 후속 요청으로 이 Mac의 로그인 키체인에 Match 암호를 등록했다. Fastlane의 자동 조회와 배포 인증서 복호화를 검증했다. 같은 환경에서는 매번 재입력하지 않는다. 빌드 한정 프로필 지정과는 별개다.
- **브레이크포인트**. DL-17718 READY FOR QA. 관련 테스트 357건, 양쪽 모의 기기 점검, 사용자 실기기 실행 확인까지 완료했다. 주문 목록·알림 진입, 피드백 읽음과 배지, 첨부 저장, 역할별 승인·취소, 치과 수정 후 재접수 등 실제 기능 QA 결과를 기다린다. 상용 배포는 별도다. 추가 작업·모니터링 없이 QA 피드백 때 재개한다.

## 2026-12-14 · DL-17718 기공소앱 iOS 스테이징 CodePush v86 완료

- 사용자 요청으로 개발 iOS를 기다리지 않고 기공소앱 iOS 스테이징만 배포했다. `release/v1.1.1@64c110811`에서 `yarn codepush-force-ios:staging --mute`를 실행했다. 19:27 KST Revopush `Dentlink-Lab-iOS / Staging`의 v86이 1.1.1 대상, 필수 업데이트, 활성 100%이며 커밋이 일치함을 확인했다. 이전 v85의 대상은 1.1.0이다. Android는 앞서 개발·스테이징 빌드 1.1.1 (12)에 포함해 추가 CodePush를 하지 않았다. 상용·개발 iOS 변경 및 Slack 전송 없음.
- [DL-17718 댓글 45657](https://innovaid.atlassian.net/browse/DL-17718?focusedCommentId=45657)에 양쪽 스테이징 확인 방법과 미배포 환경을 남기고 READY FOR QA를 확인했다. DL-17871은 사용자 합의대로 Ready for Deploy 유지. 기존 양 기기 모의 점검·관련 테스트 357건에서 새 크래시는 발견되지 않았다. 실제 TestFlight 스테이징 1.1.1 (1)에서의 수신·적용 및 실기기 QA는 확인하지 않았다. 목록·알림 진입, N/NEW와 읽음 동기화, 첨부 저장·권한별 승인과 취소를 확인한다.
- **대기**. 개발 iOS는 사용자가 개발자에게 Match 설정을 문의 중이다. 사용자가 재개하면 당시 릴리즈와 배포 이력을 확인해 개발 iOS만 진행한다. 스테이징 재업로드·기기 모니터링·상용 배포는 하지 않는다.

## 2026-12-14 · DL-17718 앱 릴리즈 병합, Android 개발·스테이징 1.1.1 배포

- 사용자가 [PR #67](https://github.com/Innvoaid/dentlink-lab-app/pull/67)을 18:48 KST에 병합했다. `release/v1.1.1@64c110811`의 트리가 점검한 병합 예상본 `c5cd891c`와 일치한다. `feat/DL-17718@e31a112c`는 그대로 보존했다. 전용 워크트리 `/Users/parkjongsun/Repository/worktrees/dentlink-lab-app-dl-17718`는 남은 배포를 위해 원격 릴리즈와 같은 `release/v1.1.1`로 두었다. 해당 버전의 react-native-video 패치를 로컬 의존성에 적용했다.
- **Android**. 위 릴리즈에서 arm64-v8a 서명 APK 1.1.1 (12)를 한 건씩 배포했다. Firebase App Distribution API에서 [개발](https://appdistribution.firebase.google.com/testerapps/1:350368677628:android:0e2324a30d52aefb80e179/releases/7ggac5nk2vr0o) 19:03, [스테이징](https://appdistribution.firebase.google.com/testerapps/1:471525816318:android:cb5441989e638ae02c32af/releases/26bv400u41jgg) 19:13 KST 등록을 각각 확인했다. 각 앱 식별자·서명 검증 통과. 기존 원본의 서명 키를 빌드 중에만 연결했고 임시 링크는 제거했다. 실제 단말 설치와 QA는 미확인이다. Slack 전송·상용 변경 없음.
- 개발 Android는 처음에 `bundle exec fastlane android development`로 직접 실행했다. 등록 성공 후 중복 업로드하지 않았다. 스테이징은 최초 직접 실행을 업로드 전에 중단하고 `yarn fastlane-android:staging`으로 빌드·배포했다. Slack 자동 발송만 해당 프로세스에서 차단했다. 앞으로 iOS·Android 모두 [지정된 패키지 스크립트](/Users/parkjongsun/Repository/codex-personal-context/SESSION_WORKFLOW.md#dentlink-app-release-and-delivery-policy)로 한 번에 한 건씩 실행한다. 사용자 지침을 `497ed35`에 반영했다.
- **개발 iOS**. 직접 실행 후 `yarn fastlane-ios:dev`로도 확인했다. App Store Connect 조회와 Match 저장소 접근은 성공했지만, 읽기 전용 Match에서 기존 인증서 복호화 암호 입력을 요구해 중단했다. 새 아카이브·업로드 없음. 1.1.0 (1)이 최신이다. 사용자가 앱 개발자에게 로컬 MATCH_PASSWORD 설정을 문의한다. 암호를 채팅·저장소·로그에 남기지 않는다. GitHub 워크플로의 참조는 주석 처리된 상용 배포 블록이다. Apple 계정 로그인이나 Android 서명 키로 해결할 수 없다.
- 이때의 개발 iOS 이후 스테이징 배포 계획은 사용자 요청으로 변경됐다. 스테이징 v86 완료 기록을 참고한다.
- **[DL-17871](https://innovaid.atlassian.net/browse/DL-17871)**. 12/14 사용자 재확인 후 Ready for Deploy로 상태만 바꾸고 재조회했다. 웹·앱 연관 토글과 최초 N 여부는 병합됐다. [노션 요청](https://app.notion.com/p/21ece072e82f808ba1cff20e603f89fe?d=8c9ce072e82f8308a15d834e8f424ecb&c=433ce072e82f8037b1da001d7f62d538)은 푸시의 템플릿 코드 또는 이벤트 기록이다. 기공소의 일반 주문 링크와 deliveryId로는 분류할 정보가 없어 `pushType`은 기존 All을 유지하는 **합의된 예외**다. 별도 카드·댓글 없이 개인 메모리에만 보존한다. 사용자가 제외로 확정한 항목은 처리가 끝난 범위로 판단한다. 새 요청이 없으면 미완료로 되돌리거나 추가 추적하지 않는다.

## 2026-12-14 · DL-17718 기공소앱 주문 상세 피드백 연동 및 병합 전 점검

- **앱 병합 후보**. [PR #67](https://github.com/Innvoaid/dentlink-lab-app/pull/67) `feat/DL-17718@e31a112c` → `release/v1.1.1`. 기존 전용 워크트리 `/Users/parkjongsun/Repository/worktrees/dentlink-lab-app-dl-17718`. `c35b5c3` 피드백 조회·읽음·첨부·분석·테스트, `46f5bae` 직원 알림 설정과 번역·테스트, `e31a112` 문서. 원격·PR·로컬 일치, clean. PR 설명 갱신. **병합·배포 안 함**. 아래 과거의 ‘피드백 대기’는 종료.
- **동작**. [DEV 계약](https://innovaid.atlassian.net/browse/DL-17290?focusedCommentId=45645), [앱 펼침](https://www.figma.com/design/Fq4EuqKyvylml1zHEancrn/?node-id=412-48442#2043308714), [배지 해제](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=1036-33922#2043361623)와 웹 최종 정책 대조. 내 기공소의 임시저장·삭제 외 주문에서 현재와 연관을 함께 조회한다. 현재는 기본 펼침, 연관은 NEW·CANCELED만 기본 펼침. 서버가 선정한 피드백을 같은 주문이라도 각각 표시한다. 첨부는 기존 사진·파일 UX를 사용한다. 기공소 직원 설정만 ‘치과 피드백’으로 표시한다. 일반 알림 읽음과 별개다.
- **읽음**. 비어 있지 않은 영역 최초 펼침에 N이 없어도 조회 후 현재 주문 ID로 POST한다. 같은 내용은 중복 방지. N과 NEW는 서버의 영역·카드 isNew를 따르며 접으면 숨기고 실패하면 복구한다. 작성·수정 시각이 다르면 수정됨은 유지한다. 재진입·직원 전환은 새 응답으로 판단한다. Android 재시도 직후 접으면 N이 남던 현상을 테스트로 재현해 렌더 직후 다음 입력 전에 읽음을 시작하도록 수정했다.
- **검증**. 관련 Jest 27묶음 357건 통과, 전체 44묶음 508건 통과. 기존 App.test.tsx는 RNGestureHandlerModule 누락으로 시작 실패. 변경 파일 ESLint 오류 0, 기존 경고 1. 일반 타입 오류 6건. PR의 과거 baseRefOid 대신 실제 원격 릴리즈 `9b10f26a`와 대조했다. 충돌 없이 병합 예상 트리를 만들고 TypeScript 입력을 메모리에서 치환해 릴리즈와 대조했다. 양쪽 동일한 기존 10건(릴리즈에서 Node 타이머 선언이 제외돼 setTimeout 4건 추가). PR Open / Ready / CLEAN, add-labels 성공, 사람·CodeRabbit 리뷰 0, 미해결 스레드 0. 자동 리뷰 통과를 의미하지 않는다.
- **관련 가이드**. codex-personal-context/projects/dentlink-lab-order-detail-development-guide.md의 앱 피드백·조작·파일 항목을 최신화했다. 바로가기 4종과 추가 정보 본문 탭을 구분한다. 출력·ZIP은 앱 제외다.
- **기기**. 외부 iPhone 17 Pro·Android API 36 동일 Metro 8082, Reactotron 양쪽 연결. 피드백·알림 설정 모의 응답으로 첨부, N/NEW, 수정됨, 연관 이동 등 확인. 최종 코드에서 읽음 실패·재시도·빠른 접기·재진입·N 없는 최초 읽음·동일 내용 새로고침을 양쪽에서 점검했다. 확인 중 크래시 없음. 홈 복귀 후 임시 응답과 피드백 캐시 제거 확인. **이전 점검 중 Android DEV 9000010239에 실제 RELATED_FEEDBACK 읽음 성공 6회가 기록됨**. 당시 최초 N은 미확인이다. 같은 직원·주문을 웹과 함께 최초 읽음 검증에 쓰지 않는다. 화면 소스 변경 전 DEV 주문 상세에서 벗어나고 모의 응답을 먼저 격리한다.
- **정리**. [DL-17718](https://innovaid.atlassian.net/browse/DL-17718?focusedCommentId=45655) 범위·확인 항목 갱신, Ready for Deploy. [DL-17871](https://innovaid.atlassian.net/browse/DL-17871?focusedCommentId=45656) 앱 반영 댓글, 진행 중. 웹·앱 양쪽 구현 확인 후 노션 [relatedorder_toggle_click](https://app.notion.com/p/433ce072e82f80978cbdd7ca566a2e59) 진행률 개발 완료, [isNewRelatedOrder](https://app.notion.com/p/433ce072e82f80eabeddd2d0a7b9c04e) 작업 단계 완료로 변경·재조회. 최초 N은 읽음 전 값으로 한 번만, 미조회·실패는 생략, 정상 빈 배열은 false. 연관 영역 직접 토글만 open/close. 타 이벤트와 공유하는 actionType·pushType은 변경하지 않았다.
- **재개**. [pushType 요청](https://app.notion.com/p/21ece072e82f808ba1cff20e603f89fe?d=8c9ce072e82f8308a15d834e8f424ecb&c=433ce072e82f8037b1da001d7f62d538)은 [푸시 전송 코드](https://github.com/Innvoaid/dentlink-backend/blob/develop/src/main/java/com/innovaid/dentlink/message/application/service/PushService.java#L118-L143)상 deeplink·deliveryId만으로 일반 주문과 구분할 수 없다. 읽음 응답에도 종류가 없다. 일반 주문 링크의 기존 All을 유지하고 치과용 1st Feedback/Order Feedback을 유추하지 않는다. BE 구분값과 분석 표기 확정 후 별도 반영한다. 실제 알림 수신·저장, 웹·앱 직원별 읽음 동기화, 실기기 저장·승인·취소·리메이크 CAD와 파일 다운로드, Amplitude 실수집 및 Detox는 미검증이다. 병합·배포는 별도 승인 후 진행한다.

## 2026-12-14 · DL-17717 기공소 웹 릴리즈 병합 완료, QA 접수 대기

- 18:37 KST 사용자가 [웹 PR #5055](https://github.com/Innvoaid/dentlink-client/pull/5055)를 `release/v1.97.0`에 병합했다. GitHub와 원격 Git에서 [8bdbc4002](https://github.com/Innvoaid/dentlink-client/commit/8bdbc40026f75ab2c2164dc5f095ecf8cfad0d34) 확인. 관리자 VOC #5057이 반영된 부모 `e460fd9f3`에 웹 147파일이 추가된 결과로, 마지막 로컬 병합 예상 트리 `be5d51986`와 실제 전체 파일이 일치한다. 앞선 병합 전 기록은 이력이다.
- 웹 개발 완료. 12/14 사용자가 병합 후 직접 배포를 진행했다고 공유했다. 환경별 배포 성공 여부와 통합 QA 결과는 별도 확인하지 않았다. 배포 추적 없이 사용자가 QA 이슈를 전달할 때 해당 건부터 재개한다. 병합 시점 기준으로 [DL-17717](https://innovaid.atlassian.net/browse/DL-17717)·17876·17877은 Ready for Deploy 유지. [DL-17871](https://innovaid.atlassian.net/browse/DL-17871?focusedCommentId=45656)은 웹 반영 완료, 앱 푸시 구분값 확인은 앱 담당 범위다.
- **QA 재개**. 기존 `/Users/parkjongsun/Repository/dentlink-client-dl-17717/dentlink-client`의 `feat/DL-17717@ec7f5fb03`는 깨끗한 상태로 보존했다. QA 카드가 오면 대상 환경·배포본과 최신 릴리즈를 먼저 대조한다. 기존 기능 브랜치는 병합 전 코드이므로 그대로 배포본으로 간주하지 않는다. 재현 조건은 주문 상태·리메이크 회차·직원·소속·권한과 실제 조작을 기준으로 필요한 부분만 확인한다.
- **피드백 회귀 확인**. 관리자 대리 입력 및 내부 VOC도 기공소 피드백에 포함한다. 작성 경로와 작성자 이름은 관리자 화면에서만 구분한다. 기공소의 N·NEW는 서버 기준이며, 같은 직원이 웹과 앱에서 먼저 펼친 쪽이 읽음에 영향을 준다. 실제 주문·기기 간 읽음·이벤트 실수집 등 미검증 범위는 아래 기록 참조.

## 2026-12-14 · DL-17717 웹 병합 전 최종 점검

- [PR #5055](https://github.com/Innvoaid/dentlink-client/pull/5055) `feat/DL-17717@ec7f5fb03` 그대로가 웹 병합 후보. 작업 트리·원격·PR 일치, Open / Ready / Approved / Clean. 제품 코드 추가 변경·병합·배포 없음. GitHub PR 조회의 base SHA가 과거 값으로 나왔으나 실제 원격 `release/v1.97.0@e142f008a`와 [병합 예상 커밋](https://github.com/Innvoaid/dentlink-client/commit/31d38508a24803919d33312693a3a1f80a7d13ae)의 두 부모, 로컬 merge-tree와 GitHub 트리 `7772c1154`가 일치했다. 릴리즈 병합 자체로 개발·스테이징 자동 배포가 시작되지는 않는다.
- **리뷰 범위**. 기존 스레드 17건 해결, 미해결 0. 사람 승인은 `034e0b636`, 마지막 CodeRabbit 리뷰는 `0e7da93ba`. 최종 상태 성공 표기에도 설명이 `Review paused`이고 리뷰 커밋 수 한도 안내가 있다. 이후 호환성·피드백·알림·보류 테스트 4개 커밋은 직접 점검했다. 봇 재요청·외부 메시지는 보내지 않았다. GitHub guard·verify 성공, publish 생략.
- 병합 소스 112파일의 차이를 메모리에서 적용해 Lab·Clinic 타입 오류 0을 확인했다. 릴리즈에서 이동한 ZIP 의존성은 기존 jszip 3.10.1로 해석했다. 기공소 주문 상세·피드백 및 공용 알림 소스는 최종 브랜치와 일치하고 치과 소스는 릴리즈와 일치한다. 브랜치 관련 검사 Lab 186, Clinic 76, DLOS 519 통과. DLOS 테스트에서 jsdom navigation 경고가 있었고, Lab 전체의 기존 밀링센터 4건 실패는 matchMedia 호출 경로가 릴리즈와 동일하다. E2E 가드 재확인. 실제 주문·스테이징 E2E는 별도다.
- Figma 주문 상세 13개 섹션의 구조·주요 설명·최근 댓글과 피드백 시안, DEV API, Studio 기획서의 이전 대조 결과 및 현재 소스를 확인했다. 새 미반영 요구나 병합 차단 결함은 확인되지 않았다. PR의 피드백 연동 대기 및 E2E NO_IMPACT 안내를 실제 연동·IMPACT_FIXED와 검증 범위로 정정했다. DL-17717·17876·17877 개발 완료, DL-17871은 웹 반영·앱 별도 확인으로 상태와 기존 댓글 유지.
- **다음**. 웹 코드 또는 릴리즈가 바뀌면 바뀐 구간 중심으로 재확인한다. 같은 코드에서 남은 것은 필요 시 추가 리뷰, 별도 승인 후 병합·배포와 실제 주문 QA다.

## 2026-12-14 · DL-17717 웹 피드백 API와 읽음 처리까지 개발 완료, PR #5055 반영

- `/Users/parkjongsun/Repository/dentlink-client-dl-17717/dentlink-client` · `feat/DL-17717` → `release/v1.97.0` [PR #5055](https://github.com/Innvoaid/dentlink-client/pull/5055). 피드백 연동 `9176905e5`, 직원 알림 명칭 `2e1519fb2`, 보류 E2E `ec7f5fb03`. 원격·PR과 HEAD 일치. 병합·배포 전. [DEV 배포 댓글](https://innovaid.atlassian.net/browse/DL-17290?focusedCommentId=45645) 및 Swagger 재확인. 전체 생성 시 무관한 변경이 많아 기존 OrderFeedbackDto의 문항·답변·최초 작성 시각을 재사용하고 기공소 전용 타입·조회는 OrderTypes / OrderApisLab에 추가했다. 자동 생성 파일은 그대로다.
- **사용자 확정**. 본인 기공소 주문 상세 접근 허용 후 접힘에 관계없이 영역 2개를 조회한다. 현재 주문은 데이터가 있으면 기본 펼침, 연관은 NEW·CANCELED 기본 펼침. 읽음은 각 GET 성공 후 비어 있지 않은 영역이 처음 열릴 때(기본 펼침 포함) 현재 주문에 POST. N이 없어도 처음에는 기록하고 같은 조회 내용 반복 열기·렌더링에는 중복 전송하지 않는다. 제목 N·개별 NEW는 서버 isNew로 표시한다. 펼친 동안 유지, 다시 접을 때 바로 해제, 읽음 실패 시 복원하고 다시 열 때 재시도. 재진입은 새 응답 기준. 날짜 비교는 수정됨 표시에만 사용. 기기 영구 저장 없음.
- `orderFeedback.ts`, `useOrderFeedback`, `useOrderDetailView`, 상세 페이지·카드·파일 연결. 작성 당시 문항의 키워드, 서버 집계·정렬, 사진 확대/다운로드, 사진 외 기존 OrderFileRows 미리보기·다운로드. 같은 제작 단계에서 불필요한 재조회는 피하고 담당의·회차·목록 고정 전환 시에는 서버에서 다시 받는다. 직원 전환·타 기공소·기존 앱 WebView 차단. 기공소 직원 알림 설정에만 ‘치과 피드백’ 적용. [DL-17871](https://innovaid.atlassian.net/browse/DL-17871) 최초 연관 N을 진입 이벤트에 1회 반영(실패·미조회 시 속성 생략), 직접 토글만 클릭 기록.
- **검증**. 모의 HTTP 응답을 포함한 Lab 관련 114/114, Clinic 알림 12/12, Lab·Clinic·Admin 타입 검사·포맷·diff 검사 통과. ESLint 오류 0, 기존 경고 2개. 공용 UI는 Storybook 플러그인 중복으로 분리 검사했다. Lab 전체 1963/1967 통과, 기존 밀링센터 LocationDetail 테스트의 matchMedia 누락 4건은 해당 함수만 일시 모의하여 4/4 통과. 공용 테스트 설정은 건드리지 않았다. 푸시 훅에서 세 서비스 린트 오류 0, 관리자 DLOS 검사와 공용 커버리지 검사 통과.
- **E2E**. `05_labStatus.spec.ts`의 ‘New → Pending Order’에서 늦은 읽음 POST가 보류 성공으로 취급되는 문제를 모의 응답으로 재현했다. 사용자 승인 후 `statusChangeNewToPendingOrder`가 같은 주문의 `PATCH /lab/orders/{orderId}/pending` 200만 받도록 한정했다. 읽음·다른 주문·다른 메서드·실패 응답 제외 회귀 검사를 추가했다. 시나리오 증감 없음. E2E 타입 검사와 `pnpm e2e:check` 250/250 통과, `IMPACT_FIXED` 기록 및 푸시 전 가드 통과. 브라우저 E2E는 미실행. 이후에도 상세 진입 중 비동기 저장이 추가되면 상태 변경 테스트가 동일 주문·경로·메서드·성공 응답을 구분하는지 확인한다.
- **Jira**. [DL-17717](https://innovaid.atlassian.net/browse/DL-17717?focusedCommentId=45651) 개발 완료(Ready for Deploy). [DL-17877](https://innovaid.atlassian.net/browse/DL-17877?focusedCommentId=45652) 보류 테스트 보완 댓글, 개발 완료 유지. [DL-17871](https://innovaid.atlassian.net/browse/DL-17871?focusedCommentId=45653) 웹 반영 댓글, 앱 이벤트와 피드백 푸시 분류 확인이 남아 진행 중. DL-17876은 변경하지 않았다.
- **다음**. 웹 구현 대기 항목 없음. 앱의 피드백 연동과 `pushType`은 앱 담당 세션에서 별도 확인한다. 웹과 앱이 동일 직원·주문으로 검증하면 먼저 연 쪽에서 읽음이 저장된다. 피드백 실주문·브라우저·기기 간 읽음 동기화·Amplitude 실수집·알림 발송은 아직 검증하지 않았다.

## 2026-12-14 · DL-17718 앱 연동 전 기록 및 DL-17535 보류 주문 통합 QA

- **피드백 재개 조건**. 웹 DL-17717에서 먼저 진행한다. 이후 사용자 요청으로 앱도 연동했다. 최종 상태는 문서 상단에 있다.
- **치과앱과 연결되는 범위**. [치과앱 DL-17535 PR #385](https://github.com/Innvoaid/dentlink-app/pull/385)가 `release/v2.2.7`에 `6c5ec5d3`으로 병합됐다. 치과앱의 기존 주문 수정·보류 주문 옵션 수정 및 재제출과 기공소앱의 보류·해제·조회는 호출 경로가 분리돼 있다. 코드 대조에서 [기공소앱 #67](https://github.com/Innvoaid/dentlink-lab-app/pull/67) 추가 수정 필요성은 확인되지 않았다.
- **추후 확인**. 기공소에서 보류 → 치과에서 같은 주문의 옵션 수정·재제출 → 기공소 상세 새로고침 후 동일 주문 번호의 상태·옵션·납기 확인. 양쪽 앱을 연결한 실주문 검증은 아직 하지 않았다.

## 2026-12-14 · 기공소 웹 피드백 DEV 계약 확인 및 구현 전 계획

- 웹 `feat/DL-17717@87cde72ec`에서 조사만 진행. [DL-17290 배포 댓글 45645](https://innovaid.atlassian.net/browse/DL-17290?focusedCommentId=45645)과 [DEV Swagger](https://dev-api.dentlink.io/v3/api-docs)에서 DL-17757·17888 조회, DL-17795 읽음 확인. 실제 주문 조회·읽음 POST·런타임 검증·제품 변경은 하지 않았다. 앱은 별도 담당.
- 본인 기공소의 상세가 허용되고 활성 직원이 일치할 때만 현재 주문 번호로 `GET /lab/orders/{orderId}/feedbacks`와 `/related-feedbacks`. 영역 isNew는 제목 N, 항목 isNew는 카드 NEW. 영역을 열어 내용을 표시하기 전에 해당 GET 결과를 먼저 확보하고, 열린 영역에만 현재 보고 있는 주문 번호로 `POST /lab/orders/{orderId}/read` (ORIGINAL_FEEDBACK / RELATED_FEEDBACK). 연관 카드의 orderId는 그 주문을 새 창으로 여는 용도. 직원×현재 주문×영역의 마지막 읽은 시각은 서버가 저장한다. 카드별 영구 저장·접수일 자체 비교·localStorage 사용 없음.
- [Studio PRD](https://dentlink-studio.vercel.app/projects/DL-17290?tab=prd) main e7846b0 본문 212~232, QA 727~731. 닫힌 영역은 첫 펼침, 기본 펼침은 진입 시 확인. 현재 주문은 있으면 상태와 무관하게 펼침. 연관은 [검토 중과 취소 확정](https://www.figma.com/design/Fq4EuqKyvylml1zHEancrn/?node-id=412-48442#2043308714)만 기본 펼침. [웹 시안·기획 최종 답글](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=1036-33922#2043361623) 우선. 펼쳐 보는 동안 표시 유지, 다시 접으면 즉시 해제, 열린 채로 나가도 재진입·새로고침은 서버 재판정. 미확인 신규·수정 모두 NEW, 수정됨은 두 시각이 다를 때만 마지막 수정 시각 옆에 유지. [현재·연관 좁은 폭 예시](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=1139-30268) 둘 다 NEW 사용.
- 충돌 구분. PRD의 접수 이전 제외·다음 방문까지 표시·DB 미저장과 컴포넌트의 브라우저 저장 설명은 최신 [정책 정리](https://innovaidhq.slack.com/archives/C0C651ZAX2A/p1796965849549039)·기획 답글·실제 계약과 다르다. 첫 조회 기록이 없으면 모두 신규다. 담당의 변경 시 초기화하지 않는다. 12/14 Studio 03b2d61에서 배송 전 담당의 변경 시 기존 읽음 시각 비교, 배송 후 고정 유지로 정정(main 미반영). 연관 선정·스냅샷·샘플 예외는 서버 담당. 클라이언트의 작성일 재정렬, 주문별 묶기, 5건 재절단 제거. 현재는 작성순 전체, 연관은 수정순 최대 5건, 빈 영역 숨김.
- 구현 후보. 현행 페이지는 orderId만 전달해 데이터 미연동. questions와 answers 코드로 레이블 연결, ratingCount 사용. 카드 ID가 없어 같은 주문의 여러 항목·동시각·재정렬 시 상태 섞임 방지. [DL-17871](https://innovaid.atlassian.net/browse/DL-17871) [진입 속성](https://app.notion.com/p/433ce072e82f80eabeddd2d0a7b9c04e)은 읽기 전 연관 N으로 한 번만, 실패·미조회는 값 생략. [토글](https://app.notion.com/p/433ce072e82f80978cbdd7ca566a2e59)은 직접 동작만. [알림 설정](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=1036-35033#2038391835)의 기공소 직원 FEEDBACK은 치과 피드백, 상세 표시와 알림 수신은 독립. [BE #2812](https://github.com/Innvoaid/dentlink-backend/pull/2812) 참고.
- 다음은 사용자 확인 후 구현. **제안 단계**인 N 없는 유효 영역도 첫 표시 시 읽은 시각 갱신(현재는 신규만), 사진 외 첨부의 파일명 다운로드 표현, Lab 알림 설정 문구 범위를 구분한다. 주문·구성원 전환, 늦은 응답·재조회·실패·닫은 뒤 재열기, 같은 주문 다건, 미열람 재진입, 타 기공소 차단을 검증한다.

## 2026-12-14 · 웹 주문 상세와 release/v1.97.0 호환 확인

- [PR #5055](https://github.com/Innvoaid/dentlink-client/pull/5055) `feat/DL-17717@87cde72ec` 푸시. 로컬·원격·PR head 일치. [치과웹 #5056](https://github.com/Innvoaid/dentlink-client/pull/5056)까지 포함한 릴리즈 `e142f008a`와의 GitHub 병합 예상 트리 `6fed849b6`는 로컬 계산과 일치한다. #5056의 20개 파일이 그대로 남는다. 실제 병합·배포는 하지 않았다.
- 텍스트 충돌은 없었지만 치과 웹뷰 정리로 삭제된 공용 훅을 기공소 헤더와 타이틀이 가져와 TS2307 두 건이 발생했다. 기공소 버튼 조건과 액션을 lab/src/components/OrderDetail/useOrderDetailTitleButtons.ts에 분리했다. 치과 납기 보존·웹뷰 정리 유지. 앞선 [링크톡 서포트 #5051](https://github.com/Innvoaid/dentlink-client/pull/5051)의 독립 분기에 필수 스타일 속성이 없어 발생한 TS2769도 해소했다. 일반 기공소 주문 전송 40px, 서포트 32px 유지.
- Lab 주문 159건 및 병합 기준 링크톡 임시 테스트 7건 통과. 병합 소스를 메모리에서 조합한 Lab·Clinic 타입 검사 오류 0건(릴리즈 ZIP 모듈은 해당 워크스페이스 경로와 로컬 jszip 3.10.1로 연결). 기본 타입·린트·커버리지, 정적 E2E 영향 가드 통과. 실제 브라우저·통합 E2E 미실행. 기존 CodeRabbit 해결 건과 이번 커밋 리뷰는 구분한다. 다음 개발 재개는 피드백 API 확인 시점이다.

릴리즈 호환 확인 시 파일 충돌 유무 외에 상대 브랜치가 삭제한 모듈의 참조, 변경된 필수 속성의 새 호출부를 확인하고 병합 예상 코드로 양쪽 타입을 검증한다.

## 2026-12-14 · 기공소 웹 CodeRabbit 후속 4건 처리 후 대기

- [PR #5055](https://github.com/Innvoaid/dentlink-client/pull/5055) `feat/DL-17717@0e7da93ba` → `release/v1.97.0`. 로컬·원격·PR head 일치, 작업 트리 깨끗함. [수정 커밋](https://github.com/Innvoaid/dentlink-client/commit/0e7da93ba7a7755ef16b2d42b50dcc63f9120506) 푸시 후 기존 4건에 답변하고 해결 처리했다. 마감 조회 시 총 17건 중 미해결 0건. 새 커밋의 자동 리뷰 완료나 PR 승인·병합·배포를 의미하지 않는다.
- [DLOS NumberInput](https://github.com/Innvoaid/dentlink-client/pull/5055#discussion_r4909158737)에서 빈 입력을 알린 뒤 0을 허용하는 폼의 값이 복구되지 않는 현상을 재현했다. 무효 입력을 알린 경우에만 표시값이 같아도 유효한 숫자를 한 번 전달한다. 포커스 이동·Enter·0 재입력과 추가금의 최솟값 1, 제출 차단을 검증했다. 다른 세미콜론 지적 3건은 파일별 Prettier 설정 semi=true를 확인해 형식을 유지했다.
- DLOS 전체 519건, Lab 주문 상세·폼 97건 통과. 타입·린트·커버리지 및 푸시 가드 통과. E2E는 정적 NO_IMPACT로 실행하지 않았다. 다음은 피드백 API 계약 확인 후 연동. 추가 요청까지 대기한다.

## 2026-12-14 · 기공소 웹 브레이크포인트 (DL-17717)

- [웹 PR #5055](https://github.com/Innvoaid/dentlink-client/pull/5055) `feat/DL-17717@a37b7acc8` → `release/v1.97.0` 열림. 전용 경로 `/Users/parkjongsun/Repository/dentlink-client-dl-17717/dentlink-client`의 로컬·원격·PR head가 같고 작업 트리는 깨끗하다. 이번 마감은 기록만 정리했다.
- **구현 범위**. 현재 요청 중 피드백을 제외한 웹 기능 개발 완료. [DL-17877](https://innovaid.atlassian.net/browse/DL-17877)과 [DL-17876](https://innovaid.atlassian.net/browse/DL-17876)은 Ready for Deploy. Amplitude 웹·앱 11개 행 모두 인쇄 포함 개발 완료로 확인했다. 아래 이전 진행률은 당시 기록이다. 특이사항은 아래 ‘Amplitude 예외 확정’과 ‘전송값’에서 요청자에게 필요한 미반영·제외·명세 누락 사유만 추린다.
- **리뷰와 기능을 구분**. 기존 13건 해결 후 추가된 미해결 리뷰 4건은 마감 시점에 읽기만 했다. [담당자](https://github.com/Innvoaid/dentlink-client/pull/5055#discussion_r4909158724)·[테스트](https://github.com/Innvoaid/dentlink-client/pull/5055#discussion_r4909158729)·[추가금](https://github.com/Innvoaid/dentlink-client/pull/5055#discussion_r4909158743) 세미콜론 삭제는 저장소 .prettierrc의 semi=true와 충돌한다. [NumberInput](https://github.com/Innvoaid/dentlink-client/pull/5055#discussion_r4909158737)은 onInvalidDraft를 쓰고 0이 유효한 경우 빈 입력 확정 시 표시와 폼 값이 달라질 가능성이다. 현재 유일한 호출부인 추가금 수량은 min=1이다. PR 리뷰 처리 요청 시 별도로 판정하고 대응한다.
- **재개**. [DL-17717](https://innovaid.atlassian.net/browse/DL-17717)·[DL-17871](https://innovaid.atlassian.net/browse/DL-17871)은 진행 중. 피드백 API가 준비되면 현재·연관 주문 피드백 조회, 읽음과 N 배지, orderdetail_view.isNewRelatedOrder를 실제 계약에 맞춰 확인한다. 앱은 별도 담당이다. 통합 QA·실수집·병합·배포는 별도이며 자동 모니터링 없이 대기한다.

Amplitude 공통 지침. 노션 속성 형식으로 변환하고 기존 서비스의 전송 경로를 확인한다. 대상 제품의 코드와 합의된 제외 처리가 모두 끝나면 개발 완료로 판단하고 배포·QA·실수집은 별도로 관리한다.

## 2026-12-14 · DL-17876 노션 최종 상태 (웹·앱)

- 사용자 확정. Amplitude 진행률은 코드 반영을 기준으로 판단한다. 구현과 합의된 제외 처리가 모두 끝나면 개발 완료이고, 배포·실수집 QA는 별도다. 이전 기록의 개발 중 표시는 당시 상태다.
- [웹](https://app.notion.com/p/innovaid/1aece072e82f8082b52ce49e409d3f6d?v=1f4ce072e82f80e0a8ae000c4ea73a4c) 9종·[앱](https://app.notion.com/p/innovaid/1aece072e82f8082b52ce49e409d3f6d?v=200ce072e82f80d4b19d000c12b2d785) 10종의 중복을 제외한 11개 행 모두 진행률만 개발 완료로 변경하고 개별 재조회했다. 프로덕트·환경 구분은 유지했다. [인쇄](https://app.notion.com/p/1d7ce072e82f804c8fc6fb28ef373495)도 사용자 지시로 포함했다. 웹 a37b7acc8 상단 인쇄 메뉴 열기에서 orderId·remakeCount 전송 확인, OrderPrintActions 테스트 5/5 통과. 제품 코드와 Jira는 이번에 변경하지 않았다.

## 2026-12-14 · DL-17876 기공소앱 주문 상세 Amplitude 특이사항과 재개 지점 (DL-17718)

- **앱 최종 기준**. [PR #67](https://github.com/Innvoaid/dentlink-lab-app/pull/67) `feat/DL-17718` → `release/v1.1.1`, 코드·회귀 검사 [74de0d26](https://github.com/Innvoaid/dentlink-lab-app/commit/74de0d26d50b2e4e50d1b03d1240abff2851405b), 문서 [8434ef96](https://github.com/Innvoaid/dentlink-lab-app/commit/8434ef96e29869a53e43fb68e7a413dc84502655)까지 푸시. 로컬·원격·PR 일치, 작업 트리 깨끗함. [웹 #5055](https://github.com/Innvoaid/dentlink-client/pull/5055) `a37b7acc8`까지 대조. 피드백 외 요청된 개발을 마치고 대기한다.
- **개인 메모 전용 예외**. 취소·보류 사유는 클릭할 수 없는 안내라 집계하지 않는다. 리메이크 이력 탭은 [tabName](https://app.notion.com/p/436ce072e82f817089c0ebc2a65c084d)이 정해질 때까지 해당 탭 클릭만 제외한다. 실제 상태 변경 시트에서의 보류 요청·해제나 회차별 다운로드는 정상 집계한다.
- **피드백 푸시 집계 예외 · DL-17871**. 사용자 확정으로 처리 완료, 카드 Ready for Deploy. 일반 주문과 같은 링크로 수신해 Amplitude `push_click`의 `pushType`은 기존 `All`로 남는다. 피드백 푸시 클릭만 따로 집계할 수 없다. 주문 상세의 피드백 표시·읽음과는 별개이며 `isNewRelatedOrder`와 `relatedorder_toggle_click`은 반영됐다. 사용자 요청으로 개인 메모에만 남기고 마감한다. 추후 요청 시 푸시 구분값과 분석 명세부터 확인한다.
- **앱 10종**. [슬랙](https://innovaidhq.slack.com/archives/C04T5SU6A2U/p1797218248265759)과 [노션 앱 목록](https://app.notion.com/p/innovaid/1aece072e82f8082b52ce49e409d3f6d?v=200ce072e82f80d4b19d000c12b2d785) 및 개별 댓글 기준. 바로가기·배송 조회·승인 배너는 `sidepanel_click`·`shippingtracking_click`·`orderstatus_banner_click`으로 교체. `patientinfo_click`·`shippingschedule_click`·`orderdetail_tab_click` 추가. `linktalk_orderdetails_click`·`downloadsingle_click`·`downloadall_click` 보완. Jira 앱 목록에서 [change_orderstatus_click](https://app.notion.com/p/1f4ce072e82f807c85f9fe4eb37ace94)까지 추가 확인해 반영했다. 앱에 인쇄·ZIP·리메이크 요청은 만들지 않는다.
- **전송값**. 분석 키·값은 API에서 노션 형식으로 변환한다. 승인 배너 `productType=App`, UTC `requestedAt=yyyy:HH:mm`(월·일 없음), `responseAt=yyyy/MM/dd HH:mm`. 기존 상세 진입은 Q4 유지. 상태 변경은 ‘다음’을 제외한 요청 클릭에만 현재 회차 승인 정보·상품 ID 배열·영문 previousStatus/changedStatus를 기록한다. 다른 orderStatus와 선택한 배송 status는 코드값이다. 단일·일괄 fileExtension은 문자열 배열, 일괄은 downloadType=default, fileRound는 선택 회차(원주문 0). 미리보기는 현재 파일 기준이고 메모·타임라인에서 디자인 컨펌으로 잘못 기록하지 않는다.
- **앱 최종 확인**. [DL-17876 앱 댓글 45648](https://innovaid.atlassian.net/browse/DL-17876?focusedCommentId=45648)과 웹 45647. Jira는 Ready for Deploy다. 노션에서 앱 10종과 웹 전용 인쇄까지 11개 행의 개발 완료를 재확인했다. ‘확인 요청·미작업’ 목록에서는 완료 행이 보이지 않으므로 이벤트명으로 찾는다. 치과에서 계속 사용하는 이벤트의 미운영 전환은 없다.
- **앱 PR 검토**. 12/14 [#67](https://github.com/Innvoaid/dentlink-lab-app/pull/67) `8434ef96`에서 GitHub 리뷰·인라인 스레드·일반 댓글 모두 0건으로 CodeRabbit 대응 대상이 없었다. 앱의 분석 기준은 [네이티브 주문 상세 7절](https://github.com/Innvoaid/dentlink-lab-app/blob/8434ef96e29869a53e43fb68e7a413dc84502655/docs/migration/order-detail.md#7-분석-이벤트)이다. 12/9 Q20에서 보류한 상태 변경 클릭은 DL-17876에서 반영했다. 공통 지침 검토에서 추가 기능 수정은 없었다.
**앱 주문 상세 Amplitude · 2026-12-14.** 바로가기 4종과 본문 탭을 구분한다. 추가 정보는 탭에서만 기록한다. 딥링크 진입·스크롤과 ‘다음’으로 입력 단계에 들어간 경우는 클릭 집계에서 제외한다. 미리보기에서 다운로드하면 현재 파일을 기준으로 확인하고, 주문 파일·메모·타임라인이 디자인 컨펌으로 집계되지 않는지 함께 확인한다. 개인 컨텍스트의 projects/dentlink-lab-order-detail-development-guide.md와 함께 유지한다.
- **검증과 재개**. 주문 상세 Jest 19개 묶음 247건 통과. 전체 485건 통과, 기존 App.test.tsx의 RNGestureHandlerModule 로드 실패 1개 묶음, 기존 타입 오류 6건·미리보기 key 경고 1건. 변경 파일 ESLint 오류 0, Prettier·diff 검사 통과. 이번 변경은 이벤트 수집만으로 기존 양 기기 검증을 재사용했고 새 기기 실행·실수집 확인은 하지 않았다. [DL-17718 댓글 45649](https://innovaid.atlassian.net/browse/DL-17718?focusedCommentId=45649)과 DL-17871은 피드백 API 대기로 진행 중. 다음은 피드백 조회·연관 주문·N 배지 계약 확인 후 연동. 실기기 저장·승인·취소·다운로드 QA, 실제 수집, 병합·배포는 별도다. 기존 `~/Repository/worktrees/dentlink-lab-app-dl-17718`을 유지한다.

## 2026-12-14 · DL-17876 기공소 웹 Amplitude 특이사항과 재개 지점

- **웹 체크포인트**. [DL-17717](https://innovaid.atlassian.net/browse/DL-17717) `feat/DL-17717`은 `034e0b636`에 이어 `a37b7acc8`까지 푸시했다. [PR #5055](https://github.com/Innvoaid/dentlink-client/pull/5055) → `release/v1.97.0`의 head와 원격·로컬 일치. 피드백 API를 제외한 현 요청의 웹 구현은 여기서 멈춘다. 다음에는 조회 API와 N 배지 계약을 확인하고 연동한다. 병합·배포·실수집 QA는 별개다.
- **특이사항 검색어**. DL-17876, Amplitude, requestedAt, responseAt, previousStatus, changedStatus, fileRound. [노션](https://app.notion.com/p/innovaid/1aece072e82f8082b52ce49e409d3f6d?v=1f4ce072e82f80e0a8ae000c4ea73a4c)의 이벤트별 댓글과 연결 속성까지 대조했다. 아래 12/14 사용자 확정 예외 두 건은 웹·앱 공통이며 개인 기록으로만 보관한다.
- **전송값**. 기공소 새 상세에서만 상태 변경 전후는 공통 영문 명칭(New, Lab Processing 등)을 쓰며 디자인 업로드·제작 시작은 진행 중의 세부 단계로 처리했다. 다른 이벤트의 orderStatus는 기존 코드값이다. 승인 배너의 [requestedAt](https://app.notion.com/p/348ce072e82f80a08cd2f85a61aaaba4)은 명세 그대로 연도:시:분(월·일 없음), [responseAt](https://app.notion.com/p/348ce072e82f804fa8a0c8be2815baa1)은 정정 댓글대로 연/월/일 시:분이다. 웹은 UTC 기준이며 누락·오류 시각은 생성하지 않는다. 향후 요청 시각 명세가 정정되면 orderDetailAnalytics.ts와 OrderHeader.test.tsx를 함께 갱신한다.
- **중복·공용 영향**. 단일 다운로드 아이콘과 미리보기 안의 다운로드는 같은 처리 경로다. 일괄은 일반·ZIP과 사용자가 고른 회차를 기록한다. 레일 직접 클릭만 집계한다. 치과의 기존 승인·배송·타임라인은 유지했다. 기존 리메이크 요청은 유지한다.
- **앱 반영 전 기록**. [DL-17876 댓글 45647](https://innovaid.atlassian.net/browse/DL-17876?focusedCommentId=45647)에 웹 9건을 정리했다. 당시 앱 작업이 남아 공용 카드는 진행 중이었다. 노션 orderprint_click·downloadsingle_click은 개발 중으로 변경했다. [앱 요청 목록](https://app.notion.com/p/innovaid/1aece072e82f8082b52ce49e409d3f6d?v=200ce072e82f80d4b19d000c12b2d785)은 확인 요청·미작업만 표시하므로 WEB·APP 공용 7건은 확인 요청으로 유지했고 실제 목록에 남은 것도 확인했다. 앱 전용 2건은 건드리지 않았다. 이후 진행률은 위 ‘DL-17876 노션 최종 상태’에서 확인한다.
- **검증**. 주문 상세 93/93, Clinic·Lab·Admin 타입·린트 및 푸시 가드·커버리지 통과. E2E는 정적 NO_IMPACT. 공용 UI 린트는 Storybook 플러그인 중복으로 설정별 분리 검사, 기존 훅 경고 3개. Lab 전체 1,951개 중 1,947개 통과. 미변경 밀링센터 LocationDetail → McDetailPageLayout → Notifications → useMediaQuery의 테스트 환경에 window.matchMedia가 없어 4건 실패. 해당 브라우저 함수만 일시 모의한 분리 재검사 4/4 통과, 테스트 환경 수정은 커밋하지 않았다.

**Amplitude 명세와 작업 목록 · 2026-12-14.** 이벤트별 본문·댓글과 연결된 속성의 키·타입·노출값을 함께 본다. API와 표기가 달라도 확보한 값은 FE에서 분석 명세로 변환한다. 공용 이벤트는 다른 서비스의 전송 경로와 노션 작업 목록의 상태 필터를 함께 확인한다. 한 제품의 구현만으로 다른 제품의 미완료 작업을 목록에서 지우지 않는다.

## 2026-12-14 · 기공소 주문 상세 Amplitude 예외 확정 (DL-17717·DL-17718)

- 사용자 확정. 웹·앱에서 클릭할 수 없는 취소·보류 사유는 클릭 이벤트를 수집하지 않는다. 수집을 위해 클릭 동작을 추가하지 않는다.
- 리메이크 이력 탭은 [노션 tabName](https://app.notion.com/p/436ce072e82f817089c0ebc2a65c084d) 값이 정해질 때까지 해당 탭 클릭만 제외한다. 웹도 같은 원칙을 따른다. 기존 리메이크 요청(`remake_click`), 회차별 파일 다운로드 등 별도 이벤트는 유지한다.
- 이벤트 이름·속성 키·타입·값은 [노션 분석 명세](https://app.notion.com/p/innovaid/1aece072e82f8082b52ce49e409d3f6d?v=1f4ce072e82f80e0a8ae000c4ea73a4c)에 맞춰 API 데이터와 화면 상태에서 변환한다. 데이터 자체를 얻을 수 없거나 해당 동작이 없을 때만 재검토한다. 치과가 쓰는 공용 이벤트의 전체 미운영 전환은 하지 않는다.
- 기록 시점에 웹 [#5055](https://github.com/Innvoaid/dentlink-client/pull/5055) `034e0b636`은 웹 대상 반영 완료. 앱 [#67](https://github.com/Innvoaid/dentlink-lab-app/pull/67) `c2cbde20`은 기존 기능 반영 완료, Amplitude 후속 9종은 대조만 완료했다. 기존 3종 교체·신규 3종·속성 보완 3종의 구현과 검증이 남았다. 피드백 API 대기는 별도다. 이번 결정은 개인 메모리에만 기록했다.

## 2026-12-14 · DL-17717 웹 Amplitude 반영 완료

웹 034e0b636를 기존 PR #5055에 푸시했다. 하단 조사 이후 노션 5종이 WEB·APP 공통으로 바뀌었다. 웹 이벤트 3종 교체·2종 신규, 파일·인쇄·상태 변경 속성 보완. 취소·보류 및 SKIP은 클릭 동작이 없어 제외했다. 레일 직접 클릭과 자동 열기를 구분한다. 기존 세 이벤트는 치과·기존 WebView에서 계속 써서 미운영 변경 0건이다. 앱은 별도. Lab 269건·DLOS 516건 및 E2E 정적 가드 통과. 실제 수집은 배포 후 확인한다. 개인 정본 projects/dentlink-lab-order-detail-dl-17717.md 참조.

## 2026-12-14 · 주문 상세 Amplitude 추가 요청 조사 및 인계

[슬랙 논의](https://innovaidhq.slack.com/archives/C04T5SU6A2U/p1797218248265759)와 [노션 웹 요청 목록](https://app.notion.com/p/innovaid/1aece072e82f8082b52ce49e409d3f6d?v=1f4ce072e82f80e0a8ae000c4ea73a4c)을 웹 `098fd05b8`과 앱 `50f4bafb` 당시 작업 코드에 대조했다. [DL-17876](https://innovaid.atlassian.net/browse/DL-17876) 관련 후속이다. 홈 5건은 다른 담당이고 연관 피드백 DL-17871은 별건이다. 두 작업 채팅에 전달했으며 이 요청의 구현·실수집 검증·노션 상태 변경은 하지 않았다.

- **웹 교체 3건**. `timeline_click` → `sidepanel_click`(레일 직접 클릭, `panelName`은 file/additionalfee/memo/timeline/addinfo), `inshipping_card_click` → `shippingtracking_click`(주문 ID·주문 상태·배송 상태), `approval_status_click` → `orderstatus_banner_click`(기존 `requestAt`·`confirmRequestDetailType`과 명세 `requestedAt`·`detailType` 대조). 기존 치과·WebView 공용 경로는 보존한다. 전송 중단 확인 후 기공소에 한해 노션 미운영 처리 범위를 구분한다.
- **웹 신규 2건과 파일**. 환자 정보 `patientinfo_click`, 배송 달력 `shippingschedule_click`에 `orderId`·`orderStatus`. `downloadall_click`은 일반만 연결되어 ZIP과 `downloadType`(default/zip)·`fileRound`(선택 회차, 원주문 0) 보완 필요. `downloadsingle_click`은 이미 연결됨. 양쪽 다운로드의 `fileExtension` 중첩 배열을 명세 `String[]`과 대조한다.
- **기존 동작과 확인 사항**. 웹 리메이크 요청은 `OrderHeader`에서 `useOrderDetail.handlerCreateRemake`까지 `remake_click`이 연결돼 중복 추가 불필요. 취소·보류는 클릭 없는 안내이고 `orderprint_click`은 주문서 인쇄 메뉴 선택 시 호출된다. 클릭 가능한 배너만 수집할지, 프린트 아이콘과 실제 인쇄 선택 중 어느 시점으로 할지는 미확정이다. 사용자가 필요시 직접 문의한다. 슬랙에 게시하지 않았다.
- **앱**. 웹 확정 후 같은 이벤트를 요청할 예정이며 새 5종은 조사 당시 WEB 표기다. 기존 3종과 단일·일괄 다운로드는 연결돼 있다. 앱 바로가기 4종과 승인 이벤트의 `productType: "Web"`을 앱 명세와 재대조한다. 리메이크 요청 버튼·인쇄·ZIP은 기존 앱 범위에서 제외했다. 웹·앱 모두 추가 구현은 사용자 지시를 기다린다.

## 2026-12-14 · DL-17718 기공소앱 주문 상세 후속 수정과 기기 점검 완료

- **현재 상태**. [PR #67](https://github.com/Innvoaid/dentlink-lab-app/pull/67)은 `feat/DL-17718` → `release/v1.1.1`로 열려 있다. [c2cbde20](https://github.com/Innvoaid/dentlink-lab-app/commit/c2cbde209ccea3d51ed2d6d21e00044359bd846a)까지 로컬·원격·PR 일치, 작업 트리 깨끗함. 이번에 `f3ec3524` 첨부 미리보기, `24eabfc0` 담당자·책임자와 의사, `912a8b67` 메모·타임라인, `c2cbde20` 가격 요약을 푸시했다. 아래의 2ab153e 시점 인계·기기 검증 대기 기록을 갱신한다.
- **가격 요약 정정**. 개편 전 웹뷰 하위 행과 [웹 정정 24f7e6fcf](https://github.com/Innvoaid/dentlink-client/commit/24f7e6fcfaac848445c5144421a01cb3a2ef674d)를 확인하고 사용자가 승인했다. 앱 `7b42638f`의 표시 변경을 되돌려 기공소 가격 요약은 정산 유형과 무관하게 PVS 요금과 0원 행을 제외한다. 일반 추가금·할인, 추가금 요청 목록·건수의 PVS 제외, 배송·픽업은 그대로다.
- **기존 PR 후속**. `2ab153e4..50f4bafb`에서 자동 승인 1시간 미만 문구, 주문 응답 검증·타임라인 읽음 갱신, 소속에 따른 조회·변경 권한, 출고일 선택·저장 전 휴무일 확인을 보완했다. 인계받은 의사명 클릭·선호사항 이벤트와 첫 주문 배지, 수동 디자인 승인 대기 회수·자동 승인 대기 제한도 앱 코드에서 확인했다.
- **앱 결정**. [Figma 댓글](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=717-15779#2045377579)과 사용자 확인에 따라 담당자와 책임자는 로그인한 기공소 직원이 후보에 있을 때 첫 줄, 체크는 현재 지정자에게 둔다. 앱은 선택 시 즉시 저장, 책임자 미지정 시 진입점 숨김·지정된 경우 ‘책임자 없음’으로 해제를 유지한다. 치과의사는 [앱 시안](https://www.figma.com/design/Fq4EuqKyvylml1zHEancrn/?node-id=268-39223)에 따라 검색과 목록을 바로 열고 초기 선택은 없다. 현재 의사와 다른 사람이 선택되고 검색 결과에 보일 때만 완료할 수 있다.
- **메모·타임라인·파일**. 새 글과 메모별 수정 초안·첨부를 분리했다. 수정은 해당 카드에서 하고 시트 종료 시 미저장 초안을 비운다. iOS 파일 선택기 전환은 보존한다. 작성·수정 중에도 지원 파일은 URL이 있으면 미리본다. 공용 업로드 결과의 선택적 URL을 쓰고 저장에는 기존 파일 ID만 쓴다. 타임라인은 메뉴에서 순서를 고를 때만 바뀐다. 파일·메모·타임라인에서 이름과 URL이 있는 지원 형식은 ID 없이도 미리보기·이전/다음·개별 다운로드 가능하다. 일괄 선택은 ID 필수, 앱 3D는 STL·PLY만, OBJ·GLB와 iOS WebM은 다운로드로 유지한다.
- **기기 검증**. 외부 iOS 26.5·Android API 36에서 동일 DEV 주문으로 담당자·책임자 정렬 및 체크, 치과의사 선택 상태, 메모 수정 중 PNG 미리보기·복귀, 타임라인 정렬을 확인했다. Android는 새 글 입력 후 다른 메모 수정·취소, 의사 검색 결과 없음과 초기화도 확인했다. iOS 키 입력은 도구로 확인하지 못했다. 코드 교체 중 React 훅 오류와 Android 개발 번들 재로딩 중 검은 화면·로딩 지연이 있었다. 다시 불러온 iOS와 재실행한 Android에서 주문 상세·선택창·메모가 열렸고 훅 오류 재현, 크래시, Android ANR은 관측되지 않았다. 두 기기 Reactotron 연결 확인.
- **자동 검증**. PVS 정산 유형 미지정·정액·비율 3건은 수정 전 실패, 수정 후 통과했다. 일반 추가금·할인 순서도 검증했다. 주문 상세 Jest 17개 묶음 232건 통과, 전체 470건 통과·기존 `App.test.tsx` 제스처 핸들러 초기화 실패 1개 묶음. 변경 파일 ESLint·Git 공백 검사 통과, 전체 타입 검사는 기존 오류 6건 그대로, 저장소 전체 lint도 기존 오류가 남아 있다. 마지막 가격 필터 변경은 자동 검사로 확인했고 기기에서 PVS 주문을 재검증하지 않았다.
- **다음**. 피드백은 UI 구현, 조회 및 연관 주문 데이터 연결 대기. 앱 Amplitude 추가 요청은 확정·지시 대기. 실제 등록·저장·삭제, 신규 파일 업로드, 권한별 실제 승인·취소와 회차별 실서버 QA, Detox는 이번 검증에 포함하지 않았다. 병합·배포는 별도 지시를 기다린다. 기존 전용 워크트리 `~/Repository/worktrees/dentlink-lab-app-dl-17718`을 계속 사용한다.

## 2026-12-14 · DL-17717 웹 PR #5055 선택창·입력 복구 완료

웹 2f0fb8288 푸시. 아래 조사 때 보류한 2건에 답변이 왔다. Figma 717:15779 및 사용자 확정으로 담당자·책임자 모두 로그인 직원이 첫 줄이고 실제 담당 체크와 저장 확인은 유지한다. 1561:33650·33452·33807 의사 검색과 라디오, 목록 스크롤·빈 상태를 적용했다. 추가금 증감, 인라인 메모·초안과 첨부 분리, 미리보기·다운로드 분리도 복구했다. Lab 261·DLOS 516건, 타입·E2E 정적 가드 및 브라우저 테스트 데이터 확인. 실서버 QA는 별도다. 웹은 피드백 API 대기, 12/14 Amplitude 추가 건은 지시 대기다. 앱은 별도 세션. 정본은 projects/dentlink-lab-order-detail-dl-17717.md.

## 2026-12-14 · DL-17717 웹 선택창과 입력 동작 재점검

웹 `098fd05b8` 조사만 했다. 사용자가 담당자 상단 정렬과 치과의사 변경창을 디자이너에게 문의했다. 후보 선택 후 기존 양쪽 역할 저장창을 여는 연결과 의사 목록을 검색형 드롭다운으로 바꾼 것은 FE 판단이다. 추가금 수량 −/+ 누락, 메모 수정 시 새 글·임시 첨부 초기화 위험, 작성·수정 중 첨부 미리보기·용량 표시 누락, ZIP 등 미지원 파일 행 클릭 즉시 다운로드와 미리보기 다운로드 위치 변경을 확인했다. 승인 후 복구 검토. 앱은 별도 조사 프롬프트만 제공. 개인 정본 `projects/dentlink-lab-order-detail-dl-17717.md` 참조.

## 2026-12-14 · DL-17717 웹 리뷰 수정 재점검

웹 `d6763f9ad..24f7e6fcf`에서 추가로 잘못 적용된 리뷰는 발견하지 못했다. 최초 개편 때 누락된 ID 없는 첨부·OBJ·GLB 미리보기를 파일 레일·메모·타임라인에 복구했다. 웹 `098fd05b8` 푸시, Lab 124건 통과, CodeRabbit 최신 변경 2개 파일 추가 지적 없음. 실제 3D 렌더링과 서버 다운로드는 미검증이다. 앱에는 지원 형식 미리보기의 ID 조건만 별도로 확인하도록 전달문을 제공했다. 앱의 OBJ·GLB는 뷰어 지원 전까지 다운로드 유지. 정본은 `codex-personal-context/projects/dentlink-lab-order-detail-dl-17717.md`다.

## 2026-12-14 · DL-17717 웹 PVS 요금 기준 정정

- [웹 PR #5055](https://github.com/Innvoaid/dentlink-client/pull/5055)에서 `24f7e6fcf`를 푸시했다. `5732968d6`의 PVS 요금 표시 안내는 철회한다. 개편 전 기공소 가격 요약의 `OrderDetailBoxSummaryPriceItem`은 LAB에서 PVS 행을 숨긴다. 정산 유형 누락·정액·비율, 본인·타 기공소 모두 같다. 0원 제외와 추가금 요청 목록·건수의 PVS 제외, 배송·픽업 정보 표시는 유지한다. 웹 Lab 117건 통과.
- 앱 담당자가 같은 요금 행을 표시하도록 바꿨다면 기존 제외 기준으로 복구할 사항이다. 웹 세션은 앱 코드를 변경하지 않았다. 정본은 `codex-personal-context/projects/dentlink-lab-order-detail-dl-17717.md`다.
- 추가 CodeRabbit 확인 요청이 있으면 실제 푸시 기준 약 15분 뒤 확인한다. 반복 모니터링이나 병합은 별도 지시가 필요하다.

## 2026-12-14 DL-17718 기공소앱 주문 상세 인계

기공소앱은 `작업 폴더`의 Codex 채팅 `DL-17718 기공소앱 주문 상세 개편 인수인계`(`01a272c6-d15c-7913-9406-bf76d60c7c51`)로 인계했다. 기존 `/Users/parkjongsun/Repository/worktrees/dentlink-lab-app-dl-17718`의 `feat/DL-17718@2ab153e`와 [PR #67](https://github.com/Innvoaid/dentlink-lab-app/pull/67)을 이어받는다. 첫 요청 범위는 이력·현재 상태 확인과 사용자 브리핑까지다. 웹 DL-17717은 기존 전담 채팅이 계속 맡는다.

메인은 이전 담당자가 남긴 PR 생성 기록 세 파일을 정리했다. 앱 채팅은 사용자 승인 후 기존 리뷰 결과와 판단 근거부터 확인하고 남은 범위를 이어간다. 최종 코드 리뷰·부작용 점검은 인계 당시 결과 미확인이다. 피드백 조회 API 연동, 12/14 변경분 기기 검증과 Detox는 별도 대기 사항이다.

## 2026-12-14 · PR #67 생성(release/v1.1.1)

- 사용자 지시로 `feat/DL-17718` `2ab153e` → `release/v1.1.1` [PR #67](https://github.com/Innvoaid/dentlink-lab-app/pull/67)을 열었다. main은 이미 포함, 릴리즈 3건(#64~#66)과 충돌 없음, 네이티브 변경 없음(CodePush 대상).
- 본문은 웹 저장소 `.claude/skills/pr-create` 템플릿을 썼다. 앱 저장소와 `~/.claude`에는 이 스킬이 없다.
- Jira DL-17718 댓글 45637에 PR과 검증 범위를 남겼고, 피드백 API가 남아 진행 중을 유지했다.
- 12/14 변경분 기기 확인은 사용자가 다른 곳에서 하기로 했다. 리뷰 대응·머지·CodePush는 지시 대기. 재개 정보는 개인 컨텍스트 체크포인트 맨 위.

## 2026-12-14 · 배송 일정 시안 변경 반영(2ab153e 푸시)

- 웹 `63252ec19`(시안 958:29558 댓글)를 앱에 반영했다.
  - 예정일은 그대로 두고 실제 출고·배송 완료일 행을 추가해 강조한다.
  - 출고 전 운송장 발급 시 요약에는 배송 조회만 보인다.
  - 실제 배송 완료일이 없으면 대시로 표시한다.
  - 달력에는 실제 날짜만 보인다.
- Q24를 갱신했다. 사용자 지시로 `2ab153e`를 커밋·푸시했으며 PR은 아직 만들지 않았다.

## 2026-12-14 · 기공소앱 DEV 전 최종 점검 반영(5608dc3 푸시)

- **상태**: 사용자 지시로 `feat/DL-17718`에 `5608dc3`을 커밋·푸시했다(26개 파일). 원격과 일치하며 PR은 아직 만들지 않았다.
- **반영(웹 `7da30f26d`·`5021ec28a`·`9f86447e2`, 기존 웹뷰 `63be5b99e` 대조)**:
  - 일정 달력은 점만 표시한다.
  - 덴처 연결 치식을 표시한다.
  - 의사 이름은 선호사항이 있을 때만 누를 수 있다.
  - 추가 정보에 PVS 행과 원주문 정보를 넣었다.
  - 의사 디자인 승인은 현재 리메이크 회차 값을 쓴다.
  - 책임자 시트 안내를 바꿨다.
  - 디지털 주문 일정 규칙을 넣었다.
  - 승인 배너:
    - AUTO 승인은 미리보기로 연다.
    - 남은 시간을 계산한다.
    - 이벤트 2종을 복구했다.
  - 추가금 이벤트 3종을 복구했다.
  - 리메이크 회차에서 CAD 원본을 첨부할 수 있다.
  - 출고일 달력은 직원 시간대 기준이다.
  - 승인 문구는 "필요할 때 요청"으로 통일했다.
  - 수동 디자인 승인 회수를 허용했다(사용자 확정 · 웹 `9f86447e2`).
- **남은 것**:
  - 할인 금액 줄은 모델에 필드가 없어 제외한다.
  - 기기·DEV 확인은 하지 않았다.
  - `App.test.tsx`는 기존 제스처 핸들러 목 누락으로 실행 실패한다.
  - 정본은 codex-personal-context `01f7b46`이다.

## 2026-12-11 · 기공소앱 웹 인계 반영·타 기공소 배너 (91df858 푸시)

- 앱 `feat/DL-17718` 91df858 푸시(PR 미생성): 공정 이력 "1014" 숨김, 덴처 응답 전 로딩·시안 466:26205 대조, 제품 요약 굵은 라벨 mono900, 타 기공소 안내를 새 앱 시안 474:26184 배너(헤더 아래·상단 카드 위, 잠금 아이콘 추가)로 교체, LOD-020 정정.
- 검증: tsc 기존 6·eslint 0·Jest 188, iOS 일반 요약·배너(강제 표시 후 원복)·앵커 탭 확인. 덴처·실제 타 기공소 데이터 없음, Android·Detox 미실행.
- 후속 6110099 푸시: 본문 굵은 라벨 mono900 통일, 리메이크 이력 보라 테두리(382:28475). 타 기공소는 웹 isDifferentLab·getOrderAccess 전수 대조 결과 앱에 모두 있음, 달력은 웹과 같이 이미 원 채움(하나)·점(여럿). 디자이너 확인 남은 것 없음.
- 12/11 최종(c8a8862): **앱 FE 개발 완료.** 남은 개발은 BE 대기뿐(피드백 조회 API·N 뱃지, 읽음 POST는 swagger 재생성 후, 피드백 푸시 종류 구분). 나머지는 QA(덴처·타 기공소·리메이크 실데이터, Android·Detox)와 PR 시점(사용자 결정). 연관 피드백 펼침(검토 중·취소)은 앱이 시안 412:48442 기준으로 맞고, 웹(NEW만) 차이는 사용자가 웹에 전달. 이후 011a423: 스크롤 위로 버튼을 공통 컴포넌트로 통일. 피드백 읽음 POST는 앱 models에 없어 피드백 API 연결 때 swagger와 함께. 정본은 개인 컨텍스트 체크포인트 맨 위.

## 2026-12-11 · E2E·Amplitude 후속 DL-17876·17877·17871 (앱 완료, 웹 인계)

- 사용자 기준: E2E는 주문 상세 전용이 원래 없으면 넘어가고, 주문 상세를 거치는 기존 테스트만 바뀐 화면에 맞게 수정. Amplitude는 기획이 준 것(DL-17871)만. Jira 상태는 건드리지 않고 앱 상황만 태그 없이 댓글(45587·45588·45589). 상태 이동은 웹까지 끝낸 뒤 웹 에이전트가 함.
- 앱(feat/DL-17718 95e6978 푸시): Detox `isvOrder`·`linktalk`의 웹뷰 확인 → `order-detail-scroll` 표시 확인. `relatedorder_toggle_click` {orderId 문자열, actionType open/close}를 연관 피드백 헤더 토글에 추가. `isNewRelatedOrder`는 피드백 API, 피드백 `pushType`은 푸시 링크 형식 확정 후. tsc 신규 0·eslint 0·Jest 180, Detox 미실행.
- 웹 인계 정본: codex-personal-context projects/dentlink-lab-order-detail-dl-17717.md 맨 위 절(웹에도 relatedorder_toggle_click 없음, 웹 E2E는 웹에서 확인).

## DL-17717 웹 피드백 카드 완료 · 12월 10일

독립된 현재·연관 카드(20px), 상태별 기본 개폐 및 카드별 N·NEW 해제, 좁은 폭 배지 수정. 모의 주문 7종·아이템 420px·사진 5→6과 배율·긴 글 확인, 관련 Jest 36건·Lab 타입·변경 TSX 린트 통과. 제품은 0ff5b438e 위 미커밋. 조회·읽음 저장·알림 계약 대기. 튜토리얼은 다음번 사용자와 시안과 별도로 테스트 개발한다.

## DL-17717 웹 피드백 재검토 · 12월 10일

웹 Figma 최신 완료 화면은 현재·연관 피드백 독립 카드(20px 간격), 각자 개폐. 현재 구현은 현재 항상 펼침+연관 중첩이라 목데이터로 디자인 보완 가능. 현재 주문 제목의 총 건수 대신 미확인 N·Good/Bad 집계·화살표를 대조한다. 튜토리얼 4단계(1377:25492)는 명시적 제외. 앱 기록에서 확인한 DLOS Green/100 #E8FFF2와 웹 공용 토큰 #EEFEF3 차이, 앱 Q27의 웹 PVS 설명이 이전 기준임을 체크포인트에 기록했다. 기존 피드백 7개 테스트 통과. 제품 파일은 검토 전 미커밋 상태 그대로다. 웹 재개 근거는 codex-personal-context의 DL-17717 프로젝트 기록 참조.

## DL-17717 웹 · 2026-12-10

웹 `feat/DL-17717`의 `0ff5b438e` 위 로컬 미커밋. 12월 9~10일 웹 시안·댓글을 반영했다. 디지털 제작 정보, 달력 범례, 아바타별 책임자·담당자 변경, 원주문/현재 회차 승인 조건, 타임라인 파일·아이콘, N 배지 즉시 해제. Lab 타입과 Jest 35건 통과, 모의 브라우저 확인. 웹 다단계 틀니 ‘다음 단계’ 유일 진입을 숨길지 확인. 피드백 조회·읽음 및 알림 계약 대기. 상세 내역은 codex-personal-context의 `projects/dentlink-lab-order-detail-dl-17717.md` 웹 기록 참조.

## 웹·앱 공통 참조 (12/10, 다른 에이전트 웹 작업에도 적용)

- 정본: codex-personal-context projects/dentlink-lab-order-detail-dl-17717.md 맨 위 "웹·앱 공통 참조" 섹션. 기공소 주문 상세를 웹이든 앱이든 만지기 전에 먼저 읽는다.
- 핵심: 디자인=모양, 로직=웹 DL-17717. 앱 책임자 탭=책임자 변경 시트·담당자 탭=담당자 변경 시트, 책임자 없으면 노출·트리거 없음, 웹 프로필 카드 없음. 앱 미지원 기능은 숨김(수정·리메이크 요청·틀니 다음 단계·임시 삭제·밀링·출력물·ZIP, 링크톡 제외). Q30 피드백은 화면만 구현, 데이터는 BE API 대기.

## 2026-12-10 · DL-17718 당시 상태 (최신은 문서 상단 참고)

- 앱 `feat/DL-17718` 최신 `fa1cfc5` 커밋·푸시 완료(로컬=원격, 미커밋 없음). PR 미생성. 현재 FE 완료(사용자 확인). Jira DL-17718 본문 갱신, 상태 진행 중.
- d0a4a64: 연관 주문 피드백을 시안 설명 412:48442대로 검토 중(NEW)·취소(CANCELED) 주문만 펼친 채 시작, 완료 등은 닫힘(`isOrderDetailRelatedFeedbackInitiallyOpen` + Jest). 사용자 결정 "디스크립션이 있으면 그게 맞다"(웹은 검토 중만 펼침). Jest 440·tsc 기존 6·eslint 0. 피드백 데이터가 비어 있어 기기 확인은 생략(단위 테스트로 확인).
- 12/11 피그마 재확인: 구조·문구는 12/10 18:44 점검본과 동일(변경 없음). 새 댓글 2건(디자이너 간 논의, 미확정): ① 412:48442 Yoonie→Mimi "In review, canceled 맞나요?"(d0a4a64로 반영한 연관 피드백 펼침 조건 — 답에 따라 수정 가능) ② 406:41168 배송 달력 날짜 아래 점 대신 날짜 뒤 원형 음영 제안. 확정되면 반영.
- 12/11 2fe28de: 하단 바 안전 영역 보완. 시안 여백 20은 시스템 하단 영역 0 기준(268:38881)이라 앱의 다른 하단 고정 버튼 바(밀링 생산 상세·재작업·출고)와 같게 iOS max(하단 영역, 20)·Android 하단 영역 + 20(전에는 iOS 20 고정이라 홈 바에 걸림, 사용자 제보). iOS·Android 로컬 DEV 확인, tsc 기존 6·eslint 0.
- 12/11 7597d75: 앵커 탭 "추가 정보" 이동 보완(사용자 제보). 마지막 섹션이라 내용이 짧으면 탭 바로 아래까지 못 올라가고, 맨 아래에서 접으면 화면이 튀고, 끝까지 내리면 탭이 먼저 바뀌던 문제. 추가 정보 영역에 화면 높이만큼 최소 높이(흰 배경)를 잡아 접혀도 다른 섹션처럼 이동(설명 406:35900, 구현 방식이라 디자이너 확인 불필요로 사용자 합의). iOS·Android 로컬 DEV 확인, tsc 기존 6·eslint 0·Jest 176.
- 7d4f943(12/10 반영 전 시안 최종 점검): 시트 하단 여백 max(30, 안전 영역+12)(268:38881), 담당자 목록 맨 위 현재 담당자(406:35871), 파일 행 406:38403(이름 1줄·메타 한 줄씩·썸네일 테두리), 피드백 코멘트 2줄+줄 끝 "… 더보기"/"접기"(시안·웹 2줄), 추가금 등록 버튼 보라 테두리·글자 40px. iOS·Android 로컬 DEV 확인, Jest 439(App.test 기존 실패)·tsc 기존 6·eslint 0. 나머지 프레임(배송·제품·의사·추가 정보·상태 변경·타임라인·메모·탑 버튼)은 일치 또는 기존 결정(Q23 비활성 버튼, Q29 타임라인 점, 시간 HH:mm 웹 기준).
- 3f03a14 포함: 12/10 시안 재확인 반영, 담당자 시트 현재 회차·안내, 주문 피드백 섹션·"피드백" 탭(데이터 비움, BE API 대기), 사진 확대 보기(기존 MediaPreviewModal, "+n"은 5번째부터), 연관 피드백 접힘 시작(시안대로, 사용자 결정·웹과 다름), DLOS 색 정리(새 소식 점 Red 600, 메모 링크 Blue 600 확정).
- 검증: tsc 기존 6, eslint 0, Jest 439 통과(App.test 기존 실패). 사진 확대(사진→그 사진, "+2"→5/6)는 iOS·Android(emulator-5554) 임시 모의로 확인 후 원복.
- 남은 것: PR(지시 대기), 피드백 API 연결(BE 후), 통합 QA(실주문 CAD·파일 선택 다운로드, 메모 등록, 상태 변경 최종 제출, 보류·승인·리메이크 주문 화면), 후속(Q9 웹 정리·Q4/Q20 Amplitude·Q28 ZIP).
- 메모만(수정 안 함): 시안 "정상"·피드백 Good 배지 배경 Color/Green100(234:28431, 374:21295·373:21152), 공용 TextInput 오류색 #FF5151, 그림자색(#121212 시안·#000 시안 없음), 웹 green 100 #EEFEF3, 메모 링크 DLOS Blue 600.
- 12/11 오후 Figma 재확인: ① 412:48442 연관 피드백 펼침 — Mimi 답글 "네네"로 In review·Canceled 확정, d0a4a64와 일치(작업 없음). ② 406:41168 배송 달력 점→원형 음영 제안 — 답 없음, 대기. ③ 신규 194:18574 APP/상단 카드(Mimi→Frankie, "나중에 반영"): 상태 줄을 웹처럼 지난 단계(✓ 이름 >) + 현재 단계로 표시. 웹 OrderHeader pastSteps 규칙(NEW←IN_PROGRESS·승인대기·출고·완료, IN_PROGRESS←출고·완료, SHIPPING←완료+배송 대상) 그대로 옮기면 됨. 반영 시점은 사용자 결정 대기.
- 12/11 7583fc9: 상단 카드 상태 줄을 주문 진행 단계로 변경(194:18574 · 459:25786, Mimi 댓글 반영). 현재 단계 앞에 지난 단계(체크 · 회색 · 꺾쇠). 규칙은 웹 OrderHeader pastSteps와 같게 configs/utils/orderDetailStatusStep. 체크 아이콘 SvgOrderStepCheck 추가. iOS(완료·제작 대기 중)·Android(완료) 로컬 DEV 확인, tsc 기존 6·eslint 0·Jest 180.
- 12/11 b17ce62: 추가 정보 하단 영역 정리(사용자 결정). 7597d75의 화면 높이 최소 높이(접어도 남던 흰 영역) 제거, 하단은 공통 여백 60만. 탭 이동은 접힌 추가 정보를 펼친 뒤 이동(제목이 탭 바로 아래까지 못 갈 수 있음 — 감수, 요구는 "튀지 않기"). 맨 아래 접기는 줄어든 높이만큼 임시 채움 + 끝 위치로 부드러운 스크롤, 도착(없으면 1초) 후 제거, 영역이 실제로 빠질 때까지 탭 선택 유지(Android는 직후 이전 높이로 스크롤 이벤트를 보냄). LayoutAnimation은 iOS 점프를 못 막아 미사용. iOS·Android 로컬 DEV 확인, tsc 기존 6·eslint 0·Jest 180.
- 12/11 fa1cfc5: 앵커 탭 선택 규칙 통일(손 스크롤 시 의사 정보 건너뜀 제보). `getOrderDetailVisibleAnchor`(configs/utils/orderDetailAnchor + Jest)로 끝까지 한 화면 남았을 때부터 기준선을 화면 아래까지 비례 이동, 콘텐츠 높이 변화 때도 재계산, 끝이면 마지막 탭 강제 제거. 탭 클릭은 직접 끌기 전까지 고정, 추가 정보 직접 펼침·접힘 시 해제. iOS·Android 로컬 DEV 확인, tsc 기존 6·eslint 0·Jest 185. 원칙은 [[feedback_interaction_single_rule]].
- 확인할 것: 406:41168 달력 표시 결론.
## 2026-12-10 · DL-17718 담당자 안내·피드백 화면 (3f03a14에 포함)

- 사용자 지시("피드백은 BE 반영 필요, 디자인·목업으로 가능하면 시안대로 + 담당자 추가분 + 피드백 탭 → 현재 FE 완료")로 처리. 이후 3f03a14로 커밋.
- 담당자 시트(428:49028): 담당자 시트만 제목 아래 안내 "변경된 담당자는 해당 주문에만 적용됩니다."(웹 note). 리메이크 주문은 웹처럼 "{{round}}차 리메이크 담당자 변경" 제목과 회차 안내(noteRemake). 앱에 현재 회차 판단이 없어 웹 getCurrentOrderAssignees와 같은 `configs/utils/orderDetailAssignee.ts` 추가 → 헤더 아바타·시트 선택값도 현재 회차 기준(앱 RemakeHistoryDetailDto에 manager 필드가 없어 좁혀 읽음). 책임자 시트는 웹처럼 안내 없음.
- 피드백: `configs/utils/orderDetailFeedback.ts`(웹 OrderFeedbackData 형태·노출 조건: 완료 또는 리메이크만 이 주문, 임시저장·삭제 숨김, 연관은 작성일 최근 5건, 검토 중이면 연관 펼침, 접으면 업데이트 확인), `OrderDetailFeedbackSection`·아이템·평가 배지. 앱 시안대로 두 섹션 분리(웹은 중첩, 웹 시안도 최근 독립 카드). 코멘트 3줄+더보기/접기(줄 아래), 사진 5칸·넘치면 4장+"+n", 연관 주문번호 누르면 그 주문 상세(push). 앵커 탭 "피드백"은 배송 정보·리메이크 이력 다음.
- 데이터: 조회 API 없음 → 화면에서 feedbackData=undefined로 두어 제품에는 섹션·탭 안 나옴(웹도 prop 미연결). 임시 목업으로 iOS 17 Pro·Android 5554 확인(검토 중/완료 강제, N·NEW·더보기·+2·접기 시 N 해제) 후 되돌림·재확인.
- 시안 대비 판단: Good 배지 배경도 시안은 이전 변수 Color/Green100 #EEFEF3(374:21295·373:21152) → DLOS Green/100 #E8FFF2 적용(DLOS 기준). 디자이너에게 "정상" 배지와 같이 알릴 위치. 연관 피드백은 시안대로 접힘 시작(12/10 사용자 결정, 웹과 다름). 사진 확대 보기 연결 완료, API 연결은 BE 후.
- 검증: tsc 기존 6, eslint 0, Jest 전체 440 통과(App.test 기존 실패), 피드백·담당자 유틸 테스트 추가.

## 2026-12-10 · DL-17718 시안 이탈 수정·iOS 시트 미리보기 (미커밋)

- 2553a0c 위 미커밋. 타임라인 재디자인, iOS 시트 위 미리보기 문제 수정(CustomBottomSheetModal `isFullWindowOverlay` 추가, 전체 높이 시트 4개만 false), 디자인 감사 13건 수정(바로가기 13·사유 박스·승인 배너 줄바꿈 i18n·배송·닫기 원형 X·기공소 전용 알약·치식도 보기 mono900·리메이크 이력·메모 첨부를 파일 행 재사용·메모 입력 16/1.5/6), 치식도 시트 제목 "주문 치식도"+X(사용자 지적, 시안 258:20462).
- 원인 정리: iOS 문제는 "시트에서 여는 모든 것"(파일 미리보기 자체 아님). 치과앱은 파일·타임라인이 섹션이라 해당 없음. ZIP은 웹만 있음·치과앱도 없음 → 제외 유지(Q28).
- 검증: tsc 기존 6, eslint 0, Jest 427(App.test 기존 실패), iOS·Android 로컬 DEV 화면 확인.
- 메모 ⋮ 메뉴(사용자 지적): 카드 안에 펼쳐 카드가 늘어나던 것을 웹 ActionMenu·화면 헤더 ⋮처럼 위에 뜨는 메뉴로 변경(목록이 그림, 바깥 누르면 닫힘). 양 OS 확인.
- 판단 8건 반영(12/10 사용자 지시, 미커밋): ① 시안 색은 전부 DLOS 변수라 앱 팔레트에 DLOS 색상 체계를 새 이름으로 추가(neutralCool·dlosRed·dlosYellow·dlosGreen·dlosOrange·dlosBlue, 같은 이름의 기존 앱 red 등은 값이 달라 덮어쓰지 않음)·주문 상세의 red/yellow/green/orange/blue와 하드코딩 hex를 같은 단계 DLOS 토큰으로 교체, 만료·취소 배경은 Neutral/Cool 200. ② 상단 카드 위 여백 20. ③ 앵커 탭 "의사 정보"(i18n dentistInfoTab, 섹션 제목은 "주문 의사 정보" 유지). ④ 배송 조회 트럭은 시안 그림대로 제거(12/10 재지시). ⑤ CAD 행 좌우 16 유지. ⑥ 하단 바 아래 여백: iOS 20 고정(홈 바 기기 포함), Android는 시스템 내비 여백과 20 중 큰 값. ⑦ 아바타: 주문 응답(OrderManagerDto)에 사진 필드 없음 → 웹처럼 이름 첫 글자(없으면 기본 아이콘). ⑧ 메모 입력 포커스 링 3px Primary/200.
- 연두 100 정리(12/10 사용자 결정·디자이너 구두 확인 완료, 색 기준은 Figma DLOS): Figma DLOS Green/100 = #E8FFF2가 정본. 주문 상세 시안의 승인 배너(191:17314·191:17338)·타임라인 Approved(376:21352)는 DLOS Green/100으로 맞음. 예외는 배송 정보 섹션 타이틀 "정상" 배지 배경(234:28431 안 I234:28544;216:18897, 섹션 타이틀 컴포넌트 216:18895)만 이전 변수 Color/Green100 #EEFEF3 → 디자이너 수정 대상(Jira 코멘트는 사용자가 직접). 앱 팔레트 dlos-green 100을 #E8FFF2로 변경(웹 코드 shared/dlos green 100 #eefef3은 Figma와 다름, 웹 쪽 알림 필요). 나머지 디자이너 질문(트럭·CAD·하단 바)은 정리 완료.
- Figma 최신 확인(12/10 17시대): 새 노드 2개. ① 담당자 변경 시트 새 컴포넌트 428:49028(예전 234:27819 삭제) — 제목 아래 안내 "변경된 담당자는 해당 주문에만 적용됩니다." 추가(웹 OrderAssigneeModal managers.order.note, 리메이크는 noteRemake "{{round}}차 리메이크에만 적용…"). 앱 미반영 → FE 잔여. ② 주문상세 전체 화면 426:48720 — 앵커 탭에 "피드백"(배송 정보 다음) 포함, Q30 대기와 같은 범위. 새 댓글은 사용자의 "정상" 배지 green100 코멘트(234:28431)뿐, 배지는 아직 Color/Green100.
- 검증: tsc 기존 6, eslint 0, Jest 427(App.test 기존 실패). iOS: 상단 카드·첫 글자 아바타·탭 문구·하단 바·포커스 링 확인. Android: 메인 화면 확인. 색 교체가 보이는 보류·승인 배너·배송 타임라인은 해당 상태 주문으로 눈 확인 안 함.

## 2026-12-10 · DL-17718 브레이크포인트

- `origin/feat/DL-17718` `2553a0c` 1커밋·150파일, 로컬=원격·clean. PR 미생성(지시 대기).
- Figma 13:48 이후 새 댓글 없음, 추가 FE 없음. tsc 기존 6건·eslint 변경 파일 0·Jest 427 통과(App.test 기존 실패).
- 남은 일: PR, 피드백 섹션(Q30), 통합 QA(실주문 CAD·파일 다운로드·메모 등록·상태 변경 제출·키보드), 웹 정리 PR(Q9), Amplitude, ZIP 후속, Jira 갱신.
- 책임자·담당자(12/10 사용자 확정, Figma 댓글 401:33396): 책임자 탭=책임자 변경 시트, 담당자 탭=담당자 변경 시트, API 동일, 웹 책임자 프로필 카드는 앱에 없음. 현재 구현 그대로. 책임자 없는 주문은 노출·변경 트리거 모두 없음(사용자 확정).
- 로컬 실행: 워크트리 Metro는 ~/.local/share/dentlink-local-runtime/lab-metro-8082-dl17718.command(8082), 기존 lab-metro-8082.command는 원본 checkout 기준이라 이 작업 확인엔 쓰지 않음.
- Figma 사후 점검: 2차 재확인 이후 새 노드는 피드백 섹션뿐(현 주문 피드백 접힘 상태 424:25549, 연관 피드백 접힘). Q30 재개 때 반영. 기존 노드 수정은 ID로 못 봐서 PR 전 눈 대조 권장. Jira는 진행 중 유지, 갱신은 PR 후.
- 정본: codex-personal-context projects/dentlink-lab-order-detail-dl-17717.md 브레이크포인트 블록(공유 정보·임의 판단·문제 포함).

## 2026-12-10 · DL-17718 시안 2차 재확인·양 OS 확인 (최신)

- 누락 반영(미커밋): 리메이크 앵커 탭, 추가 정보 접힘·탭 자동 펼침·주문/치과/가격 묶음, CAD 접힘+기공소 전용 배지+줄무늬 목록, 맨 위로 버튼, 리메이크 블록 순서·디자인 승인 정책을 주문 정보 박스 행으로, 의사 선호 탭 2개 이상일 때만. 새 댓글 "앱에서 리메이크 안됨"은 Q26과 같음.
- 검증: tsc 기존 6건, eslint 0, Jest 336건. iOS 17 Pro·Android 에뮬 로컬 DEV 확인. CAD는 DEV에 파일 있는 주문이 없어 임시 샘플로 모양만 보고 즉시 원복.
- Android 에뮬의 옛 앱(11/3 빌드)은 worklets 버전 불일치라 워크트리 12/9 APK로 재설치. 앱 디버그 서버는 8082라 확인 동안만 adb reverse 8082→8081, 끝나고 원복.
- **12/10 확정 규칙(디자이너·사용자): 기공소앱 주문 상세의 미지원 기능은 안내창 없이 처음부터 숨김.** 전부 반영(수정·리메이크 요청·틀니 다음 단계·임시 삭제·밀링 의뢰·출력물·ZIP). 링크톡은 주문 상세에서 넘어가도 별도 기능이라 이번 작업과 무관(사용자 12/10).
- 주문 수정(12/10 점검): 기공소앱은 주문 화면이 없어 네이티브 상세에서 수정 버튼을 숨긴 현 상태 유지(LOD-017, 치과앱 #376과 같음). 상용 WebView도 눌러봐야 모바일 미지원 안내뿐이라 잃는 기능 없음. 코드 작업 없음. 치과앱은 네이티브 전환 후 수정 진입점이 아예 없음(DL-17535 범위 재정의 필요).
- 재개: 커밋 지시 → 웹 피드백 API 후 Q30. 정본은 codex-personal-context projects/dentlink-lab-order-detail-dl-17717.md.

## 2026-12-08 · 웹 완료 범위와 다음 재개 순서

기공소가 자체 주문 상세를 제공하도록 웹 화면을 DLOS 기준으로 개편했다. 웹 브랜치 `feat/DL-17717`은 `0ff5b438e`까지 푸시했고 작업 트리는 깨끗하다.

| 완료 영역 | 결과 |
|---|---|
| 본문·레일·링크톡 | 화면 폭에 따라 두 열과 한 열로 배치한다. 레일 선택은 URL에, 개폐는 화면 상태에 둔다. 공간이 부족하면 열린 패널은 본문 위에 겹친다. 링크톡 높이와 날짜 구분줄을 조정했다. |
| 주문 정보·액션 | 환자 정보 패널이 본문을 밀지 않도록 했다. 제품·치식도·의사 정보와 승인·거절·보류 배너를 시안에 맞췄다. 파일은 현재 회차를 기본으로 열고, 리메이크 첨부 안내는 해당 회차 파일로 연결했다. |
| 배송·피드백 | 상단 배송 조회는 최신 출고 건, 이전 배송 카드는 개별 운송장을 연다. 조회용 배송 달력은 화살표로만 월을 이동한다. 현재 주문 피드백과 연관 피드백을 분리하고, 연관은 주문 수와 무관하게 작성 순 최신 5건을 표시한다. |

주문 상세 댓글 47개와 최근 답글을 직전 점검에서 확인했다. 배송 달력·배송·피드백 테스트 27건이 통과했고 월 이동과 최근 5건은 로컬 모의 주문으로 확인했다. 실주문 통합 QA와 기공소앱은 별도 단계다.

**재개할 때 먼저 챙길 일**

1. 이 워크트리와 기록을 동기화한 뒤 마지막 확인 시점 이후의 Figma 댓글·정책 변경과 새로 나온 계약을 대조한다. 현재 최우선은 기공소 피드백 조회·읽음 API다.
2. 피드백 API가 나오면 대상 환경의 응답에서 현재·연관 구분, 원 주문 식별자, 작성·수정 시각, 직원별 읽음·갱신 기준과 최근 5건을 구성할 수 있는지 확인한다. 기존 UI에 연결한 뒤 실제 응답으로 최신순·주문 링크·재진입 후 읽음 표시를 검증한다.
3. 알림 설정 키가 먼저 확정되면 ‘치과 피드백’ 문구, 구성원별 기본값·저장, 푸시·인박스 동작을 확인한다. 책임자·담당자 변경은 합의된 권한과 동작을 받은 뒤 재개한다.
4. 기공소앱은 후속 시안과 구현 승인이 오면 별도 체크아웃의 기능 대조표에서 시작한다. 실주문 배송일 저장·파일 업로드·역할별 승인·거절·실물 출력은 통합 QA 일정에 확인한다.

## 2026-12-08 · 배송 달력·연관 피드백 푸시 및 웹 댓글 재점검

**웹 작업 대기.** 현재 Frankie가 추가로 조치할 일은 없다. 새 피드백 조회·읽음 API, 치과 피드백 알림 설정 키, 책임자·담당자 변경 정책 중 하나가 확정되면 해당 항목부터 재개한다. 기공소앱과 통합 QA는 별도 일정이다.

- 웹 `feat/DL-17717`의 배송 달력 커밋 `f3331e38d`를 원격에서 확인했다. DLOS Calendar에 날짜 선택을 끄는 옵션과 색 원 표시를 추가했다. 월 이동은 헤더 화살표만 사용한다. 단일 일정은 최신 시안의 색 원, 같은 날 여러 일정은 기존 설명의 두 점을 적용했다. 3건 이상이면 기존 범례 순서의 앞 두 색을 쓰고 범례에는 전체 일정을 표시한다. [시안과 댓글](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=971-29439#2038330753)
- 푸시 후 웹 워크트리의 `OrderFeedback.tsx`와 테스트에 연관 피드백 최근 5건을 반영했다. 주문 수와 무관하게 피드백 작성 시각 내림차순으로 정렬한다. 원 주문 링크와 새 탭 동작을 유지하고, Good·Bad·업데이트 표시는 노출 5건을 기준으로 한다. 현재 주문 피드백에는 제한을 적용하지 않는다. 작성 시각이 없거나 유효하지 않으면 유효한 시각 뒤에서 입력 순서를 유지한다. 두 파일은 `0ff5b438e`로 푸시했다. 원격과 로컬 HEAD가 일치하고 작업 트리는 깨끗하다. [최종 답글](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=1036-33922#2038414212)
- DLOS 달력 11건, Lab 배송 9건, 피드백 7건 통과. 로컬 모의 주문에서 단일 날짜의 28px 색 원, 날짜 클릭 시 표시 월 유지, 12월↔1월 이동 및 다섯 주문의 피드백 여덟 건 중 최신 다섯 건·원 주문 링크·Good 3/Bad 2를 확인했다.
- 주문 상세 페이지 댓글 47개와 파일의 최근 답글을 다시 대조했다. 최신 답글은 최근 피드백 5건이고, 현재 확정된 웹 주문 상세 UI에 추가로 반영할 사항은 찾지 못했다. 피드백 조회·읽음은 새 API를 기다린다. 책임자·담당자 변경은 정책 논의 중이다.
- 별도 알림 설정에서 새 ‘치과 피드백’ 항목은 서버가 내려주는 구성원별 카테고리와 웹 채널 설정에 따라 표시된다. 현재 공용 `FEEDBACK`의 기공소 한글 표시는 ‘피드백’이다. 서버가 실제 사용할 키가 정해지면 설정 행의 ‘치과 피드백’ 문구와 기본값·저장·푸시/인박스 발송을 확인한다. [알림 설정 댓글](https://www.figma.com/design/ym8uOJWIJevDHW3D2FhNNt/?node-id=1036-35033#2038391835)

2026-12-08 18:24 KST까지 Figma 댓글 조회. 웹 47e467915 이후 연관 피드백은 주문 수 무관 최근 피드백 5건으로 변경. 배송 달력 조회용 날짜 색 원(현재 점), 알림 설정 치과 피드백(구성원별 기본 ON, OFF 시 푸시·인박스 중단) 확인. 책임자·담당자 변경 정책은 논의 중. 제품 수정은 별도 요청 대기.

## DL-17718 2026-12-10 Figma 재확인 반영 (최신, 미커밋)

- 12/10 시안: 하단 바 링크톡+상태 변경, 바로가기 줄(파일·추가금·메모·타임라인), 앵커 탭 고정·섹션 이동, 더보기 제거, 바로가기 4개 전체 화면. 모두 구현(시트를 전체 높이로 띄우는 방식, 앱 문서 Q29).
- 시안과 다름: 추가 정보 항목은 웹 기준(Q27), ZIP 다운로드는 12/10 사용자 결정으로 이번 범위 제외·후속 과제(Q28), 피드백 섹션 API 대기(Q30), 리메이크 버튼·보류 사유 시트(Q26 유지).
- 디자이너가 12/10 10:12 "조금만 수정할게요" → 재확인 필요할 수 있음. 컴포넌트 설명 목록: side-session-notes dl17718-figma-descriptions-20261210.md.
- 검증: tsc 기존 6건, eslint 0, Jest 336건. 12/10 iOS 17 Pro 기기 확인 후 앵커 탭 위치·상태바 배경막 수정, 메모를 새 시안 353:17303(위쪽 입력 카드)으로 교체. 미확인: 키보드·파일 선택·Android. 정본: codex-personal-context projects/dentlink-lab-order-detail-dl-17717.md.

## DL-17718 기공소앱 주문 상세 네이티브 전환 — 현재 상태 (2026-12-09 2단계 구현·로컬 DEV 기기 확인, 미커밋)

**커밋 시점(12/9 사용자 결정)**: 시안이 나와 임시 UI를 교체한 뒤 커밋. 그 전에는 미커밋 유지.

**12/9 사용자 결정 반영(최신)**: 치식도 시트 구현(시안 SVG 32개 데이터화, 웹 TeethLayer 강조·브릿지 규칙, 제품 요약 "치식도 보기"), 메모 첨부 500MB(웹), 비활성 버튼 디자인 시스템 기본, 배송 일정 웹 규칙(예정일 행→완료일 대체). 시안과 다른 항목은 앱 docs Q21~Q26. 더보기(하단 바 → 추가금·메모·타임라인 시트) 위치 질문 답 대기. Jest 427·tsc 기존 6·eslint 0, Android 확인. 미커밋.

**12/9 앱 시안 전체 반영**: Figma 109:13089 앱 시안 전 섹션 반영(6영역 병렬 후 통합, i18n 25키, rail/info 삭제, 추가 정보·주문 가격 본문 이동, 하단 바 LinkTalk·파일·더보기, 메모 첨부, 환자 정보 전체 화면, 시트 하단 여백 훅). 제외: 치식도 시트(별도 작업), 리메이크 요청 버튼 숨김, 보류 사유 시트 유지. 판단 대기: 치식도 여부·메모 첨부 10MB vs 웹 500MB·더보기 시트 vs 전체 화면·메모 ⋮ 범위·비활성 버튼 색·녹색 토큰·배송 타임라인 규칙. tsc 기존 6·eslint 0·Jest 421. Android 주요 화면 확인, iOS는 본문만. 미커밋, 커밋은 명시 확인 후. DLOS는 웹 전용(앱은 design-system·치과앱 규칙, 사용자 12/9).

**12/9 추가금 키보드 수정·액션 점검(최신)**: Android 추가금 사유 입력 시 버튼 가림 수정(ExtraFeeBottomSheet·Content·Form, 사유 포커스 때만 가린 만큼 스크롤). 디자인 제외 액션을 Android에서 최종 전송 직전까지 점검, 웹과 다른 동작 없음. 담당자 시트는 행 탭이 즉시 저장이라 미점검. DEV 데이터 변경 없음. tsc 기존 6·eslint 0·Jest 415 통과(App.test 기존 실패). BE 필요는 피드백 조회(LOD-091)만. 상세는 codex-personal-context 체크포인트 “현재 상태” 맨 위.

**12/9 로컬 DEV 기기 확인**: 사용자 "확인 진행" 지시로 iOS 시뮬(iPhone 17 Pro)·Android 에뮬(API 36)에 DEV 빌드를 올려 DEV 테스트 계정으로 확인했다. Reactotron 두 OS 연결 확인.
- 확인한 것: 상세 진입(딥링크), 헤더·섹션·레일 5개 시트, 상태 변경(제작 대기중→제작 중, 출고 예정일 선택), 출고 예정일 변경 시트·달력, CAD 원본 첨부 시트와 iOS 파일 선택기 열기·취소 후 시트 복귀, 환자 주문 시트, Android 메모·추가금 입력 키보드.
- 고친 버그 4건:
  - 통화가 null일 때 "null 0.00"으로 나옴. 웹처럼 USD로 표시(`orderDetailInfoFormat`·`orderDetailExtraFee`, Jest 추가).
  - 바텀시트 5개가 헤더만 보이고 내용이 0높이. 동적 높이 시트 안의 `BottomSheetScrollView`를 RN `ScrollView`로 바꿈(상태 변경·출고 예정일 변경·운송장 상세·배송 이력·CAD 원본 첨부).
  - 환자 생년월일이 "MM/dd/yyyy"라 공용 `formatDate`가 오늘 날짜를 표시. 시트에서 먼저 읽고 못 읽으면 원문 표시.
  - 상태 변경 뒤 환자 케이스 목록 상태칩이 그대로. 취소만 무효화하던 환자 케이스 쿼리를 모든 상태 변경에 추가.
- 버그 아님(웹과 같음): 취소 사유 영어 코드, 옵션명 "null,null", 서버 영어 타임라인 문구, 배송 예측 성공 시 지연 확인 생략.
- 남은 것·미확인: iOS 소프트 키보드(시뮬 입력 불가), 실제 파일 업로드·메모/추가금 저장(DEV 데이터 추가 회피), Android 추가금 입력 중 하단 버튼이 키보드에 일부 가림(키보드 내리면 보임). 메모 시트는 내용이 적으면 85%보다 낮게 열림(동적 높이, 유지).
- DEV 데이터 변경: 주문 1000000119 상태 제작 대기중→제작 중, 출고 예정일 2026/12/14.
- 검증: tsc 신규 오류 0(기존 6), eslint 0, Jest 35개 중 34 통과·417건 통과(App.test.tsx 기존 실패, 수정 없는 App.tsx의 gesture-handler 네이티브 모듈).

**상태(최신)**: 사용자 지시(12/8 밤): "시안 참고해 가능한 것은 적용, 나머지는 추천대로. 디자인은 나중에 바뀌어도 기능을 최대한 빨리 따라간다. 판단이 필요한 것은 추천대로 먼저 하고 최종 보고 때 알릴 것." 이 지시로 2단계 네이티브 화면을 구현했다. 미커밋이며 커밋·push·PR 지시는 없다. 기기 확인은 위 12/9 기록.
**재개 시점**:
- ① 기기 확인 완료(12/9). 남은 미확인 항목은 사용자 QA 또는 다음 지시 때.
- ② 시안(DL-17788) 확정분이 오면 임시 UI를 교체한다.
- ③ 커밋 지시가 오면 커밋한다.

**결과(앱 워크트리 `src/features/orderDetail/`, 68파일, 약 1.37만 줄)**
- 화면: `screens/OrderDetailScreen.tsx`. `AllScreens.ts`가 이 화면을 가리킨다. 기존 WebView 화면 `orderList/screens/OrderDetailScreen.tsx`와 그 테스트는 삭제했다(치과앱과 같음).
- 섹션:
  - 헤더: 첫 주문 배지, 주문번호 복사, 환자, 치과·의사, 단계, 담당자·책임자, 사유, 승인 배너, 다른 기공소 안내, 상태 변경 버튼.
  - 본문: 리메이크 이력, CAD 원본, 배송, 제품, 의사.
- 레일: 하단 바에서 파일·추가금·메모·타임라인·추가 정보를 각각 85% 바텀시트로 연다.
- 액션 시트:
  - 상태 변경 전 흐름(출고 예정일 달력, 지연 확인, 보류 사유, 디자인·시술 업로드, CAD 원본)
  - 취소, 담당자·책임자, 치과의사, 환자 주문, 케이스 선호
  - 배송 상세·이력·달력, 출고 예정일 변경
- i18n:
  - `orderDetail` namespace에 240키를 ko·en 동일하게 넣고 registry도 함께 추가했다.
  - 기존 번역과 뜻이 겹치는 6단어(메모·승인·취소·취소하기·완료·제작 중)는 `configs/utils/orderDetailText.ts`의 `translateOrderDetailText`로 처리했다.
- 검증:
  - tsc 신규 오류 0(기존 6건), eslint 0.
  - Jest 33/34 스위트·413건 통과. App.test.tsx는 기존 실패다.
  - 기기 실행과 실제 쓰기 API는 확인하지 않았다.
- 임의 판단(Parity 문서 Q15~Q20):
  - 레일 85% 시트, 시안 없는 부분은 웹 기준 임시 UI, 겹치는 번역 처리
  - 지연 확인은 시트 안 단계, 파일은 문서 선택기만, 상태 변경 Amplitude 미포함
  - 담당자는 행을 누르면 바로 저장, 치식도 생략, 메모 첨부 없음, ZIP 대신 downloadFiles
  - 승인 배너는 모든 유형을 DesignConfirmationScreen으로 연결
- 후속:
  - 기기 확인: 시트 위 팝업, 키보드, iOS 파일 선택기
  - 정리할 것: `DentlinkWebView` 주문 상세 분기 잔존 코드, 삭제한 WebView 테스트가 덮던 인증·쿠키 검증
  - 확인할 것: 보류 해제 후 상태(Q11), 리메이크 승인·원본 카드 미연결

### DL-17718 1단계 기록 (2026-12-08, API·로직·진입)

**상태(최신)**: 사용자 "1단계 시작" 지시로 시안 없이 가능한 1단계(API·노출/계산 로직·진입 처리, UI 없음)를 구현했다. Jira DL-17718 진행 중. 미커밋(커밋·push·PR 지시 없음). Parity 문서 상태 In Progress, In·Adapt 42행 Approved.
**재개 시점**: ① Mimi 시안(DL-17788) 완료를 사용자가 알려주면 2단계(상태 변경 시트·화면 골격)부터, ② 사용자가 시안 없이 화면 골격 착수를 지시하면, ③ 커밋 지시가 오면 커밋.

**1단계 결과(앱 워크트리, 모두 untracked + queryKey.ts 19줄 수정)**
- API: `src/services/labOrderDetail.service.ts`·`labOrderDetail.types.ts`·`codes.service.ts`, `src/queries/useLabOrderDetailQueries.ts`·`useCodesQueries.ts`. 조회 키에 employer·employee 포함(isScopeCurrent), 무효화 맵 `LAB_ORDER_DETAIL_INVALIDATE_KEYS`(웹 대비 LAB_SEARCH_ORDER 추가). 임시 삭제·next-order·remake-draft·PATCH remake 제외.
- 로직+Jest: `src/configs/utils/orderDetailStatusChange.ts`·`orderDetailVisibility.ts`·`orderDetailDelivery.ts`·`orderDetailAccess.ts`·`orderDetailTimeline.ts`(치과 복사)·`orderDetailFile.ts`·`orderDetailWorkflow.ts`·`casePreferenceDisplay.ts`·`orderDetailEntry.ts`(tab 기본 DETAIL, tracking-details·Case Preference). `__tests__/utils/`에 테스트, deepLink.test.ts에 기공소 주문 상세 4건 추가.
- 검증: tsc 새 파일 오류 0(기존 무관 6건), eslint 통과, Jest 33/34 스위트·420건 통과(App.test.tsx는 RNGestureHandler 네이티브 모듈 부재로 기존 실패, 무관).
- DEV 403(앱 기공소 테스트 계정, 조회만): 자체 주문 하위 조회 15종 200. 다른 기공소 주문은 상세·추가금 403/1018, 공정 이력·승인 400/1014, 출고 예정일 400/4004, 나머지 200 → 로그아웃 403 없음, fetcher 수정 불필요. 접근 가능한 다른 기공소(isDifferentLab) 주문과 쓰기 API는 미확인.
- 열린 판단(문서 Q11~Q14): 보류 해제 후 상태 NEW(웹 표시) vs IN_PROGRESS(주석) → 2단계 DEV 실행 때 확인, 배송 없는 상품 제작 전환은 acceptOrder(웹 그대로), 미리보기 조건은 기공소 웹 기준, 덴처 productId 11종 상수 복사.
- 다음(2단계~): 화면 골격·상태 변경 시트 → 출고일·추가금·의사/담당자·취소·배송 → 표시 섹션·하단 5개·i18n → OrderDetailScreen.test 갱신·RootNavigator 제외 처리·정리.

### 플래닝 기준 (2026-12-08 플래닝 마감 내용, 계속 유효)

**상태**: 플래닝 마감. 시안(DL-17788, Mimi) 작업 중이라 사전 플래닝으로 진행했다. 제품 코드 변경 없음. 구현 지시 대기.
**재개 시점**: ① 사용자가 구현 착수를 지시하면(시안 없이 가능한 1단계부터) 또는 ② Mimi 시안 완료를 사용자가 알려주면.

**위치**
- 앱 워크트리 /Users/parkjongsun/Repository/worktrees/dentlink-lab-app-dl-17718, 브랜치 feat/DL-17718 (origin/main@7e58ef9, upstream 없음, docs/ untracked·미커밋). 원본 dentlink-lab-app(release/v1.1.0)은 건드리지 않는다.
- 웹 기준: /Users/parkjongsun/Repository/dentlink-client-dl-17717/dentlink-client feat/DL-17717@47e467915.
- 레퍼런스: 치과앱 #376 (Innvoaid/dentlink-app, origin/release/v2.2.6, 12/7 병합, 2.2.6 CodePush). src/features/orderDetail 32파일, docs/migration/order-detail.md.
- 정본 문서: 앱 워크트리 docs/migration/order-detail.md(Parity LOD-001~091, 전 행 Draft, 0·1·3·5·6·7·8·9·12·14·15절), README.md(규칙), _TEMPLATE.md.

**목표·원칙(사용자 확정)**
- 기공소앱 주문 상세의 WebView를 앱 화면으로 교체. 치과앱 #376을 레퍼런스로 구조·제한 처리를 같게 맞춘다. 혼합·fallback 없음.
- 앱에서 못 하는 액션(수정·리메이크 요청·틀니 다음 단계·임시 주문 삭제)은 치과앱처럼 안내창 없이 버튼 숨김. 임시 리메이크 생성 안 함.
- 팝업·모달은 모두 앱 자체 구현. 주문 상세에서 덴트링크 웹을 여는 곳 0.
- 미리보기 모달·파일 뷰어(exocad HTML·외부 링크 WebView 포함)·디자인 컨펌 화면·링크톡 FAB·downloadFiles는 기공소앱 기존 공용 기능 — 호출만, 변경 없음(작업 범위 아님).

**범위**
- 새로 만듦: 진입(조회·1018 접근 불가·실패 시 토스트 후 뒤로·딥링크/푸시), 헤더(배지·주문번호·환자·치과·의사 변경·담당자/책임자·상태), 상태 변경 7종(접수·보류·보류 해제(revisions)·승인 요청/업로드/CAD·승인 회수·제작·완료), 취소, 배송(일정·출고 조회·운송장(FedEx 외부 브라우저)·이전 배송·출고일 변경), 본문(제품 요약·덴처 단계 표시·의사 정보·선호사항·리메이크 이력·CAD·승인 배너), 하단 5개(파일·추가금·메모·타임라인·추가 정보), 권한·노출 조건 전부(Jest), Amplitude(웹과 같은 이름 1회, productType "Web", 애매한 것은 백로그).
- 숨김: 수정·리메이크 요청·틀니 다음 단계·임시 주문 삭제.
- 원래 안 되던 것: 출력·밀링 의뢰·웹 사이드바·링크톡 템플릿에서 상태 변경 바로 열기.
- 보류: 피드백(API 없음, BE Leo).
- 집계: Parity 52행 중 42 네이티브(In 39·Adapt 3), Drop 9, Defer 1.
- 범위 밖: 주문하기·주문 수정(기공소앱엔 주문 화면 없음), 보류 Review Order(DL-17535), 대시보드(DL-17719), 헬프센터·결제 등 주문 상세 밖 WebView.

**치과앱에서 가져올 것**: 미지원 숨김 방식, 403(fetcher 수정 없음, 특정 코드만 접근 불가), Amplitude(RootNavigator 제외 유지+화면 1회), 타임라인 변환 parseOrderDetailTimelineDescription(orderDetailTimeline.ts), 미리보기 대상 isOrderDetailPreviewableFile(orderDetailFile.ts: 이미지·동영상·html·pdf·ply·stl, iOS webm·obj·glb 다운로드), 바텀시트·배송 추적·선호사항·케이스 주문 구현 방식.
**치과앱과 다른 것**: 화면 기준은 새 시안, 상태 변경 7종+업로드(최대 작업), 하단 5개, 담당자·출고일 변경, 틀니 다음 단계 숨김, 피드백 보류, 접근 불가 코드 1018.

**구현 메모**: 웹 노출 조건 shared/ui/.../useOrderDetailTitleButtons.ts, 상태 전환 mutation lab/src/lib/OrderDetailForm/useOrderDetailForm.ts, 페이지 lab/src/pages/orders/[order_id]/index.tsx, 컴포넌트 lab/src/components/OrderDetail/. 앱 서비스는 주문 조회·파일·승인 조회·링크톡·유저뿐 → 나머지 서비스/쿼리 신규(Api.ts 생성 그대로). 앱 fetcher.ts:169-187은 403(1018·2005·2004 외) 로그아웃 → 노출 조건 가드 후 호출, DEV 확인 필요. 날짜는 user.countryCode. 일괄 다운로드는 기존 downloadFiles(). 기존 테스트 OrderDetailScreen.test.tsx·deepLink.test.ts 갱신. 새 i18n(ko/en·textRegistry). 새 네이티브 모듈 없음 → CodePush.

**진행 순서(목표 개발 4~5일 + 웹 정리 0.5~1일)**: 1 서비스·쿼리·노출 조건 Jest·골격·딥링크(시안 무관) → 2 상태 변경 시트(최고 위험) → 3 출고일·추가금·의사/담당자·취소·배송 → 4 표시 섹션·하단 5개·번역 → 5 정리, 사용자용 확인 체크리스트 전달(QA는 사용자 직접).

**남은 것(작업을 막지 않음)**: Q1 시안 공백·Q8 치식도 생략(Mimi), Q4 productType(기본 "Web"). 403 로그아웃 여부는 구현 때 DEV 확인. 디자이너 요구·배포/QA 논의는 사용자가 불필요하다고 함.
**위험**: 시안 1장·마감 12/21, 이후 웹 변경 시 앱 별도 반영, 웹 DL-17717 선배포 시 기존 앱 WebView에 새 웹이 좁게 보임, 하위 API 403 로그아웃.
**범위 밖 관찰**: 치과 네이티브 주문 상세는 RootNavigator 제외 상태에서 orderdetail_view를 안 보내 조회 이벤트가 빠진 것으로 보임 → 사용자에게 알림 완료.

**재개 절차**
1. ~/.claude·codex-personal-context pull, 이 블록과 codex-personal-context projects/dentlink-lab-order-detail-dl-17717.md 맨 위 확인.
2. 앱 워크트리 git status(docs/ untracked 유지 확인)·origin/main 변화, 웹 feat/DL-17717과 치과 release/v2.2.6 이후 변경 여부 확인 → 바뀌었으면 order-detail.md 근거 줄 갱신.
3. 시안 상태 확인(사용자 전달 기준), Parity 행 Draft → Approved 전환(사용자 결정 반영), Jira DL-17718을 작업 중으로 이동.
4. 1단계부터 착수, 주요 단계마다 짧게 보고. 커밋·push·PR은 명시 지시 때만.

## 이전 기록

<details><summary>DL-17718 12/8 플래닝 중간 기록(통합 전)</summary>

## DL-17718 재개 요약 (2026-12-08 기준, 구현 전)

**위치**: 워크트리 /Users/parkjongsun/Repository/worktrees/dentlink-lab-app-dl-17718, 브랜치 feat/DL-17718 (origin/main@7e58ef9, upstream 없음). 원본 dentlink-lab-app(release/v1.1.0)은 건드리지 않는다. 웹 기준은 /Users/parkjongsun/Repository/dentlink-client-dl-17717/dentlink-client feat/DL-17717@47e467915.
**정본 문서**: 워크트리 docs/migration/README.md(운영 규칙), _TEMPLATE.md, order-detail.md(Parity 대조표 LOD-001~091, 전 행 Draft, 웹 근거 path:line·API Api.ts 줄·이벤트·브릿지 대체·결정·Q1~Q10·웹 정리 후보). 제품 repo 미커밋(docs/ untracked). 재개 시 order-detail.md부터 읽는다.

**치과앱 #376 정렬(12/8 사용자 확정 — 최종 방향을 이 기준으로 갱신)**
- 치과앱 #376(release/v2.2.6, 12/7 병합, 2.2.6 CodePush)은 앱에서 못 하는 액션(Edit·Edit Remake·Remake·Delete Draft·크레딧·ISV)을 안내창 없이 버튼 숨김. 예외는 Review Order 팝업 하나(보류 안내 문구가 버튼을 가리킴). 기공소는 같은 예외가 없음(보류 해제는 상태 변경 시트로 지원).
- 기공소 적용: 수정·리메이크 요청·틀니 다음 단계·임시 주문 삭제 버튼 숨김(LOD-016~019 Drop). 미지원 안내창·새 문구 불필요. 임시 리메이크 생성 안 함.
- 403: 1018만 접근 불가 화면, 나머지 조회 실패는 토스트 후 뒤로, fetcher 수정 없음(치과는 2152).
- Amplitude: RootNavigator 주문 상세 제외 유지 + 화면에서 웹 orderdetail_view 1회. 웹과 같은 이름·속성, productType "Web".
- 타임라인 HTML: 치과앱 parseOrderDetailTimelineDescription 재사용(b·strong 굵게, br 줄바꿈, 나머지 제거).
- 미리보기 대상: 치과앱 isOrderDetailPreviewableFile과 같게(이미지·동영상·html·pdf·ply·stl, iOS webm·obj·glb는 다운로드). exocad HTML·외부 디자인 링크 WebView는 치과앱도 같은 MediaPreviewModal로 유지.
- 집계 갱신: Parity 52행 중 42 네이티브(In 39·Adapt 3), Drop 9, Defer 1. 지금보다 줄어드는 것: 수정·리메이크·틀니 버튼 안 보임, 임시 주문 삭제 불가, 임시 리메이크 미생성, obj·glb·iOS webm 다운로드만.
- 치과앱 관찰(범위 밖, 사용자에게 알림): 치과 네이티브 주문 상세는 RootNavigator에서 제외된 채 orderdetail_view를 보내지 않아 조회 이벤트가 빠진 것으로 보임.

**최종 방향(12/8 사용자 확인 — 앞으로 이 기준으로 진행)**
- 주문 상세 본문·모든 액션·간단한 팝업(미지원 안내 포함)은 앱 자체 구현. 보기만 하는 뷰어는 기존 방식(WebView 포함) 그대로. 주문 데이터를 바꾸는 덴트링크 웹 컴포넌트를 부분 WebView로 넣지 않는다(로그인 전달·브릿지·갱신·웹 앱 모드 코드 유지로 더 불안정).
- 앱 미리보기는 이미 대부분 네이티브: 이미지·PDF·동영상·STL·PLY. WebView로 남는 곳은 exocad 3D HTML 파일, AUTO 디자인 승인 외부 링크(앱 안에서 열기) 두 가지뿐. obj·glb는 앱 뷰어 미지원이라 다운로드만.
- (치과앱 정렬 전 집계) As-is/To-be: Parity 52행 중 47 네이티브(In 41·Adapt 6), Drop 4(사이드바·밀링·출력·링크톡 템플릿 상태 변경 — 모두 지금도 앱에서 안 되던 것), Defer 1(피드백, 웹도 API 대기). 줄어드는 것은 obj·glb 미리보기와 리메이크 임시본 생성(의도) 두 가지뿐. 달라지는 것은 디자인·속도·덴트링크 웹 비의존.
- 운영 주의: 이후 웹 주문 상세 변경 시 앱도 따로 맞춤(Parity 문서·노출 조건 Jest). 웹 DL-17717이 앱보다 먼저 나가면 기존 앱 WebView에 새 웹이 좁게 보임. 웹 앱 전용 코드는 앱 상용 확산 뒤 정리.
- 안정 개발: 위험도 순(상태 변경 시트 먼저 → 출고일·추가금·의사/담당자·취소/삭제·배송 → 표시 섹션), 치과앱 #376·기존 앱 컴포넌트 재사용, 웹 노출 조건 1:1 이식+Jest, 새 네이티브 모듈 없이 CodePush.
- 앱 전체 WebView 제거는 최종 목표지만 이번 작업 범위 밖. 앱 전체로는 헬프센터·결제수단(대체 가능), Eximbay 등록창(논외)·로컬 정책 HTML·위 뷰어(남음).
- 정본: 워크트리 docs/migration/order-detail.md 15절(As-is/To-be)과 9절(결정).

**범위(사용자 확정)**
- WebView 사용 기준(12/8 사용자): 주문 상세에서 대체 가능한 곳은 모두 앱 구현, 정말 대체할 수 없는 곳만 WebView 유지. 해당: exocad 3D 디자인 HTML 파일 보기(DesignConfirmFileListItem file:// WebView), AUTO 디자인 승인 외부 링크(approval.url, MediaPreviewModal) — 기존 컴포넌트 재사용, 외부 링크도 앱 안 WebView 유지. 덴트링크 웹 WebView는 주문 상세에 0. 이미지·PDF·동영상은 이미 네이티브. (Eximbay 등 주문 상세 밖은 논외)\n- 핵심 원칙(12/8): WebView가 하던 역할만 그대로 앱으로 옮긴다. 되던 것은 되게, 안 되던 것(모바일 미지원 안내)은 안 되게. 단 안내창 포함 모든 팝업·모달은 웹 화면을 열지 않고 앱 자체 구현(디자인시스템 Modal, 웹 문구를 앱 i18n ko/en·textRegistry에 추가 — 앱엔 미지원 문구 없음). 수정 버튼은 노출 조건 그대로 + 앱 미지원 Modal.
- 목표: WebView로 보이던 기공소 주문 상세 페이지(웹 주문 상세 한 장)를 앱 자체 화면으로 교체. 혼합·fallback 없음. 이후 주문 상세에서 WebView 안 씀.
- 표시뿐 아니라 그 페이지 안의 실제 액션 전부(상태 변경 7종, 취소, 임시 삭제, 의사·담당자, 출고일, 파일, 추가금, 메모, 타임라인, 추가 정보, 승인·CAD, 배송 조회) 개발. 권한·노출 조건 전부 이식.
- 원래 모바일 미지원(주문 수정·리메이크 작성 안내, 틀니·ISV 팝업)은 그대로 유지. 주문하기·주문 수정은 범위 아님(기공소앱엔 네이티브 OrderScreen 없음, 치과앱만 있음). 보류 Review Order는 DL-17535(웹 #5012·치과앱 #375) 별도.
- 제외: 출력물(스티커·주문서·QR·PDF), 밀링 의뢰. 보류: 기공소 피드백(API 없음, BE Leo).
- Amplitude는 가능한 것만 앱으로, 애매하면 제외 후 백로그. 웹의 앱 WebView 전용 코드도 정리(앱 상용 CodePush 확산 뒤 다음 웹 릴리즈 별도 PR).
- 테스트는 사용자가 직접(주문하기부터 전체). 에이전트는 개발 집중, 개발 완료 시 확인 체크리스트 제공.
- 디자인은 사용자가 알려줌(Figma Fq4EuqKyvylml1zHEancrn 109:13089, 기본 화면 1장, DL-17788 Mimi). 미확정 화면은 먼저 구현하지 않음.
- 공수: 에이전트 연속 작업·시안 확정·기존 API 전제로 목표 1주, 개발 약 4~5일 + 웹 정리 0.5~1일.

**열린 질문 결론(사용자 승인)**
- Q2 403: 기공소앱 fetcher.ts:169-187은 403(1018·2005·2004 외) 시 로그아웃. fetcher 수정 없이 노출 조건 가드 후에만 하위 API 호출. DEV에서 로그아웃 API 나오면 예외 코드 추가는 별도 승인.
- Q3 리메이크 요청: 앱 미지원 Modal만, 임시 리메이크 생성 안 함(웹은 useRemakeSelectCreate.tsx:108-124에서 생성하지만 그건 앱이 더 이상 열지 않는 웹 작성 페이지로 가기 위한 단계). 사용자 "안내창은 앱에서 만드는 게 맞다"로 유지 해석. remake_click 백로그.
- Q5 일괄 다운로드: 앱 기존 downloadFiles()(DentlinkWebView.tsx:695와 같은 함수).
- Q6 링크톡 템플릿: 앱 링크톡은 이미 네이티브(MessageTemplate.tsx:250, 294), 화면 이름 OrderDetailScreen 유지로 자동 연결. 상태 변경 창 바로 열기 안 넣음(LOD-037 Drop).
- Q7 날짜: 기공소앱 기존 user.countryCode 방식.
- Q9 웹 정리: 앱 상용 확산 후 다음 웹 릴리즈.
- Q10: 웹 #5012는 clinic/ 4파일뿐 → 겹침 없음. 기공소 보류 해제 = revisions(PENDING_ORDER→IN_PROGRESS).
- 남은 질문: Q1 시안 없는 화면·Q8 치식도 생략 이유(Mimi), Q4 Amplitude productType(데이터팀, 기본안은 치과앱 값).

**구현 메모**: 주문 상세에서 남는 WebView 연관: 결제 정책 이동은 기공소에서 실행 안 되던 코드(웹 예상 비용 패널이 serviceType !== LAB일 때만)라 대체 없음, MediaPreviewModal은 AUTO 디자인 승인 미리보기(LOD-022)에 그대로 사용(렌더러라 유지). 앱 전체 WebView 제외가 최종 목표지만 이번 작업은 주문 상세만 — 남는 것은 헬프센터·결제수단(바꿀 수 있음), Eximbay 등록창·로컬 정책 HTML·파일 미리보기(남음). 웹 상태 전환 mutation은 lab/src/lib/OrderDetailForm/useOrderDetailForm.ts, 노출 조건은 shared/ui/.../useOrderDetailTitleButtons.ts. 앱 서비스는 주문 조회·파일·승인 조회·링크톡·유저뿐이라 나머지 서비스/쿼리 신규(Api.ts는 생성 그대로). RootNavigator.tsx:187-200의 주문 상세 조회 이벤트 제외 복원. 기존 테스트 2개(OrderDetailScreen.test.tsx, deepLink.test.ts) 갱신. 네이티브 모듈 없음 예상 → CodePush. 치과앱 #376(src/features/orderDetail 32파일)과 docs/migration을 참고.

**다음 단계**: 사용자 구현 지시 대기 → Draft 행 승인 → 시안 확인 → 서비스·쿼리·노출 조건 계층부터(위험도 순). Mimi(Q1·Q8)·데이터팀(Q4) 답은 사용자 전달 대기. 상세 경위는 codex-personal-context projects/dentlink-lab-order-detail-dl-17717.md.

</details>


2026-12-08 DL-17718 Parity 문서 작성: 기공소앱 워크트리 docs/migration/{README,_TEMPLATE,order-detail}.md(치과앱 형식, LOD-001~091 전 행 Draft, 웹 근거 path:line, Q1~Q10, 웹 정리 후보). 상태 전환 mutation은 웹 lab/src/lib/OrderDetailForm/useOrderDetailForm.ts, 기공소 보류 해제는 revisions. 제품 repo 미커밋(docs/ untracked). 행 승인과 구현 지시 대기. 열린 질문 결론(사용자 승인): 403은 fetcher 수정 없이 가드, 리메이크 요청은 안내만(임시 리메이크 생성 안 함), 일괄 다운로드는 기존 downloadFiles(), 링크톡 템플릿은 추가 매핑 없음, 날짜는 user.countryCode, 웹 정리는 앱 상용 확산 뒤, DL-17535와 겹침 없음. 남은 질문 Q1·Q8(Mimi)·Q4(데이터팀).

2026-12-08 DL-17718 기공소앱 플래닝(구현 전). 워크트리 /Users/parkjongsun/Repository/worktrees/dentlink-lab-app-dl-17718, feat/DL-17718(origin/main@7e58ef9), 제품 변경 없음. 앱 시안은 새 Figma 파일 Fq4EuqKyvylml1zHEancrn 109:13089(기본 화면 1장, DL-17788 Mimi 진행 중). 현재 앱 주문 상세는 웹 WebView + 링크톡 FAB만 네이티브. Api.ts엔 기공소 피드백 외 API 생성돼 있고 서비스는 대부분 신규. 예비 난이도 상·약 5~7주, 12/21 마감에 앱 전체는 어려움. 같은 날 사용자 결정: 주문 상세와 필요한 화면을 모두 앱 자체 구현, 이후 주문 상세 흐름 WebView 완전 제거(혼합 방식 안 씀), 기본 화면 정보 표시에 더해 웹의 실제 액션 전부 개발. 12/8 추가 결정: 디자인은 사용자가 알려줌(지금은 사전 파악), Amplitude는 앱 이전·애매하면 백로그, 테스트는 사용자가 직접(체크리스트만 제공), 권한 전부 이식, 웹의 앱 WebView 전용 코드도 정리. 사전 파악: 치과앱 DL-17175 #376(12/7) 네이티브 전환과 docs/migration Parity 문서가 선례, 기공소앱 fetcher는 403(1018·2005·2004 외)에서 로그아웃시키므로 하위 API 가드 필요. 구현 원칙(사용자 확정): 기공소앱이 원래 모바일에서 지원하지 않던 동작(수정·리메이크 작성 미지원 안내, 틀니·ISV 팝업 등)은 그대로 유지하고, 오직 WebView가 있던 곳(OrderDetailScreen)만 앱 자체로 대체. 범위 최종(사용자): 주문 상세만(WebView 주문 상세 페이지 대체). 기공소앱엔 네이티브 주문하기·수정 화면이 없어 제외 확정, 보류 수정은 치과 쪽 별도 작업 DL-17535(웹 #5012·치과앱 #375). 지금 WebView가 보여주던 주문 상세를 새 시안대로 앱 자체 구현. 주문 수정은 범위 아님(웹도 모바일에선 미지원 안내), 리메이크 작성도 동일, 스티커·주문서·PDF 등 출력물 제외, 기공소 피드백 API 없음으로 제외. 약 4~5일 계획. 이전 메모: 공수는 사용자 정정으로 에이전트 연속 작업·시안 확정·기존 API 기준 목표 1주(7일 계획: 표시·서비스 → 액션 → 하단 도구 → 주문 수정·리메이크·다음 단계 → 출력·링크 연결 → 양 OS 검증). 위험: 주문 수정 위저드 규모, 출력 네이티브 라이브러리(심사), 기공소 피드백 API 없음. 남은 결정: 단계 출시 시 미구현 진입 숨김, WebView 제외 범위(주문 상세 흐름 vs 앱 전체), 출력 방식. 상세는 codex-personal-context projects/dentlink-lab-order-detail-dl-17717.md 맨 위.

2026-12-08 기공소 웹 주문 상세 본문 최대 1300px·30px 여백, 치식도 배경 255~420px(그림 고정), 피드백 최근 주문 3건·주문당 의견 무제한·새 탭·읽지 않은 등록/수정 NEW·취소 등 리메이크 현재 피드백 노출 반영. 실제 모의 주문 브라우저 및 테스트 29개 확인. 작업 브랜치 feat/DL-17717, 원격·로컬 47e467915. 확정 웹 작업 완료. Frankie가 피드백 API 또는 기공소앱 후속 시안을 알릴 때까지 대기. 웹은 실데이터·서버 읽음 연동, 앱은 시안 검토부터 재개. PR·통합 QA는 별도 착수 전. 자세한 디자인 불일치와 검증은 개인 Git 체크포인트 12월 8일 절.

2026-12-07 브레이크포인트. 기공소 웹 feat/DL-17717 세 건 푸시, 원격·로컬 ebb19a802, 작업 트리 깨끗함, PR 전. 주문 상세 테스트 27개·타입·푸시 훅 통과. 웹은 피드백 API와 기존 정책 댓글 답변 대기. 앱 DL-17718은 기본 시안 확인 후 세부 시안·승인 대기, 별도 네이티브 구현 및 iOS·Android 검증. 통합 QA는 실주문 배송일 저장·업로드·역할별 승인/거절·실물 출력·피드백 읽음. Frankie가 피드백 API나 기공소앱 후속 시안 준비를 알릴 때까지 대기한다. 통합 QA 미착수. PR 준비 시 공용 DLOS/링크톡/치과 경로 및 E2E 영향을 집중 검토한다.

2026-12-07 배송 카드 Figma 글자 크기 두 건 미커밋 반영. 로컬 모의 주문에서 검토 중 픽업·희망 배송 날짜 14px, PVS 픽업 행 배송 조회 13px, 상단 조회와 트럭 14px 및 픽업 운송장 연결 확인. 주문 상세 테스트 27개, 타입·ESLint 통과. 최신 출고 조회 Mimi 동의. 피드백 실데이터·서버 읽음과 연관 피드백 정책 검토 및 연관 주문 새 탭 여부만 대기(현재 새 탭).

2026-12-07 최신 결정. 상단 배송 조회는 원주문·리메이크 모두 기존 주문별 조회의 가장 최근 발급 출고 한 건. 더 최근 픽업·발급 전 출고는 제외. 새 운송장 발급 전 직전 출고, 발급 후 새 출고. 대표 운송장 식별 BE 문의 종료. 디자이너 공유는 사용자가 맡는다. 제품 미커밋, 로컬 모의 주문 상단 95→99번·이력 95번 및 Jest 27개·Lab 타입·ESLint 통과. 피드백 실데이터·읽음 연동 대기.

2026-12-07 DL-17717 배송 확인. 상단의 목표는 현재 출고 조회. 기존 카드는 클릭한 운송장을 열었고, 기공소 목록은 주문 전체의 추적 코드 보유 건을 배송 ID 내림차순으로 반환한다. BE는 배송 상세의 주문별 회차를 저장하지만 기공소 추적 목록 DTO에는 회차·현재 출고 ID가 없다. 리메이크 후 새 운송장 발급 전 이전 회차의 단건을 잘못 열지 않도록 한다. 제품 수정 없이 조사.

2026-12-07 최신. feat/DL-17717 원격 7a5f3b252 위 미커밋. Chrome 동일 주문의 날짜가 기존 53px 한 줄, 작업 화면 20px 네 줄이던 원인은 주문 상세 열의 overflow-wrap 상속. 오른쪽 열을 복원한 뒤 53px 한 줄 확인. 이전 배송 조회는 현재 출고가 식별되면 제외하고 기존 배열 순서의 이력 전체를 토글한다. 모의 주문 5개와 해당 운송장 클릭 확인. 피드백 UI는 현재·연관·빈 상태, 열람 배지·두 줄 코멘트·첨부 뷰어·배율 및 앞뒤 이동 구현과 모의 주문 검증 완료. 추가 BE 계약은 피드백 실데이터 및 읽음 동기화다. 리메이크·복수 출고의 대표 운송장은 추정하지 않는다. 제품 통합 QA·앱은 별도다. 상세 기록은 codex-personal-context/projects/dentlink-lab-order-detail-dl-17717.md.

2026-12-07 직전 원격 저장점. 기공소 웹 feat/DL-17717 7a5f3b252 원격 반영. 환자 패널 본문 폭 고정·치료 계획 만료 문구·운송장 발급 직후 배송 조회·달력과 요약 글자/트럭 14px 반영. 로컬 실제 상세에 모의 주문을 연결해 발급 전후, 해당 운송장 모달, 배송 완료와 만료/거절, 달력을 확인했다. 웹의 남은 개발은 기존 주문별 배송 배열의 이력 토글·카드와 나온 시안에 따른 피드백 UI다. 이력 UI에 회차 API가 필요하다고 한 해석을 정정했다. 복수 출고 운송장의 대표 링크 대상은 별도 확인한다. API와 디자인 변경은 후속 보완하며 통합 QA·기공소앱은 별도로 관리한다. 자세한 내용은 개인 Git 개발 가이드와 체크포인트 최신 절 참조.

2026-12-07 후속. Frankie가 수정된 환자 패널을 직접 확인했다. 주문 상세·링크톡 날짜 구분선은 현재 소속 기공소 국가별 숫자 형식을 쓴다. 과거 ‘직원별’ 표현을 정정했다. 말풍선은 12시간제, 메시지 메뉴는 날짜+24시간제다. 날짜 형식은 디자이너 문의에서 제외한다. 배송 요약은 12:02 KST Frankie의 Figma 댓글 2036305489로 확정했다. 출고 전 출고 예정일이 있을 때만 요약에 표시하고 SHIPPING부터 숨긴다. 배송 요약 질문 종료. 12:13 KST Mimi 댓글 2036312329와 Figma 864:50235에서 치료 계획 만료 문구가 ‘치료 계획이 만료되었습니다.’로 수정된 것을 확인해 남은 디자인 질문은 종료했다. 웹에는 아직 ‘만료’로 표시돼 문구 반영이 남았다. 중복 PVS와 환자 정보 레일 제안은 FE 판단으로 재질문하지 않고 현행 시안을 유지한다. 환자 정보 개폐 시 15px 스크롤바가 사라져 레일 1,670px 경계를 넘어가던 문제를 기공소 웹 주문 상세의 scrollbar-gutter로 수정했다. 사용자 Chrome 1920px에서 레일 닫힘·펼침 모두 개폐 전후 본문 폭과 링크톡·레일 x/y 변화 0px. 제품은 feat/DL-17717 로컬 미커밋, 원격 88f0de0a4. 수치는 개인 Git 체크포인트 맨 위에 있다.

2026-12-07 현재. 제품 feat/DL-17717 원격 88f0de0a4. 새 Figma 댓글 3개, 배송 v2와 기공소앱 375×812 기본 시안을 확인했다. 웹 환자 정보 상시 진입·500px 패널, 링크톡 760~1,020px, 배송 조회 달력·범례·연필 편집·단건 추적을 반영했다. 전용 브라우저 DEV 실제 주문에서 패널·달력·링크톡, 환자 버튼 68×22px를 확인했다. 제작 중 모의 주문에서 연필을 눌러 기존 편집 창도 확인했다. 디자인 그림과 설명의 출고 후 요약 날짜 노출 차이, 이전 배송 구분 계약, PVS 중복·치료 계획 만료·피드백 정책/API가 남았다. 앱 상세 상태와 자체 구현은 별도 승인 대기다. 최신 근거와 QA는 개인 Git projects/dentlink-lab-order-detail-development-guide.md, projects/dentlink-lab-order-detail-dl-17717.md 맨 위를 본다.

2026-12-03 Figma 화면 문구·댓글 원글 17건·답글 16건 및 Jira 재검토 완료. 전체 방향은 각 앱 자체 구현이다. Frankie는 기공소 전용 웹과 기공소앱 자체 주문 상세(iOS·Android)를 맡는다. 치과 웹·앱은 다른 담당이다. 대응하는 DLOS 요소를 재사용하고 없는 요소는 DLOS에 추가한다. 피드백 새 API는 Leo 담당, 다른 기능은 기존 동작 유지가 기본이다. 웹·앱 독립 구현을 포함해 예비 난이도 중상.

이후 Figma 최상위 19항목·대표 화면 17개·원본 라이브러리, Jira·PM 자료, 웹·앱 코드, 실제 DEV 주문 상세 한 건을 대조했다. 구현 전 기준과 근거는 개인 저장소 `projects/dentlink-lab-order-detail-development-guide.md`, Git/세션 내역은 `projects/dentlink-lab-order-detail-dl-17717.md`에 있다. 웹 중상, 앱 상. 메모 500자·첨부 1개 500MB가 현행이다. 10MB는 시안의 이전 문구다. 시안에서 DLDS 원본 최소 23종을 확인했으며 DLOS로 대응한다. 앱 디자인은 아직 나오지 않았다. 앱 자체 구현 시 기공소 주문 상세와 연관된 웹 기능을 모두 챙기고 불필요해진 기공소 전용 WebView 코드를 제거한다. 치과앱이 쓰는 공용 WebView 코드·브리지는 보존한다. 날짜 계산·표기에는 기존 규칙을, 화면 표현에는 디자인을 따른다. 피드백 정책·API 계약은 미정이다. 공유한 파일이 현재 자료 전부이며 질문은 조사 후 한 번에 전달한다. 구현은 별도 승인 대기다.

2026-12-03 추가. Frankie가 웹 DL-17717만 제품 커밋 직전까지 승인해 전용 워크트리 `/Users/parkjongsun/Repository/dentlink-client-dl-17717/dentlink-client`의 `feat/DL-17717`에 미스테이징으로 저장했다. Jira 진행 중. 조회·반응형은 DEV 주문에서, 상태·메모·추가금·의사·배송·다른 주문 링크톡 전송과 번역 등은 모의 요청으로 확인했다. 회귀 테스트 112개와 Lab·Clinic·DLOS 타입 검사 통과. 실물 출력·실제 업로드·승인 왕복, 기존 공용 UI 내부 DLDS 범위 확인이 남았다. 피드백·기공소앱 대기. 제품 커밋·배포를 재개할 때는 추가 지시를 확인한다. 자세한 내용은 개인 Git `projects/dentlink-lab-order-detail-dl-17717.md` 최신 마감 기록을 본다.

2026-12-04 새벽 마감. DL-17717 웹 feat/DL-17717, 63be5b99e 기준 제품 미커밋. 메모 첨부 중 취소·조기 등록, 화면 제목·번역 안내 위치 수정. 브라우저 모의 업로드(CAD 등록 재시도·메모), 디자인 승인·거절 사유 재진입, 1440/1920px, A4·70×30mm 라벨 검증. 이번 영향 범위 테스트 45개와 Lab·Clinic·DLOS 타입 검사 통과. 실서비스 통합·실물 출력·기존 공용 DLDS 범위가 남음. 개인 Git projects/dentlink-lab-order-detail-dl-17717.md 참조.

2026-12-04 Figma 19개 구역 및 댓글 원글 18·답글 17 재대조. 기공소 웹 미커밋. 레일 1,670px 자동 개폐·입력 보존, 레일과 헤더 간격 보정(27개 창 너비), 배송/링크톡 396/398px·최대 높이 1,020px, 치식도 고정 스케일·배경 247~420px, 카드·패널 보정. 의사 선호 설명 2열/프레임 3열은 확인 필요. Frankie 요청으로 디자이너 공유용 DLOS 재사용·신규 Rail/SidePanel·Popover 수정·기존 공용 DLDS 잔존 및 조치/확인 사항을 개인 Git 개발 가이드에 누적한다. 상세는 projects/dentlink-lab-order-detail-development-guide.md 및 projects/dentlink-lab-order-detail-dl-17717.md.

2026-12-04 대표 화면 재대조. 기공소 웹 쿼리 없음/FILE=파일, 명시한 DETAIL=추가 정보. 메모·추가금·타임라인은 기존 값. 열림은 화면 내부 상태이며 수동/자동 닫기에서 선택·메모 초안 유지, 새로고침은 URL 선택과 콘텐츠 1,670px 기준 적용. 실제 브라우저 확인. 헤더·파일/제품/담당자/링크톡 추가 보정과 DLOS 처리, 검증 한계는 개인 Git 개발 가이드와 체크포인트 최신 절 참조. 제품 변경 미커밋.

2026-12-04 상태별 디자인 검토. 대표 화면만으로 전체 디자인 완료 판단 불가. 배송 완료에도 도착이 현재 단계였던 표시를 바로잡고 출고 전·배송 중·완료 × PVS 유무 6개 브라우저 모의 사례와 Lab 타입 검사를 확인했다. 배송 시안·작성 설명의 체크/점, 상태 색상 충돌을 개인 Git 가이드에 기록했다. 나머지 상태별 화면 대조 필요, 제품 미커밋.

2026-12-04 웹 상태별 실화면 대조 완료. Figma와 모의 주문을 표시한 로컬 웹에서 배너 12종, 레일 5종의 최소 데이터·24건 목록, 1440·1920px의 의사 선호사항 2종을 확인했다. 한 줄 배너 51px, 긴 목록 내부 스크롤·가로 넘침 없음, 메모 수정 진입·페이지 이동, 추가금 취소 확인창, 타임라인 정렬, 거절 사유 재진입을 확인했다. 배너·파일/메모 빈 상태·레일 내역과 입력 양식·의사 카드 표시를 보정했다. 웹은 feat/DL-17717에 미커밋. 의사 선호사항의 2/3열, 배송 단계 기호·문구 색상, 치료 계획의 회색 거절과 만료 구분은 디자이너 확인 대기. DLOS green/100 원본 값 차이 및 공용 변경은 개인 Git 개발 가이드에 기록했다.

2026-12-04 디자이너 확인 후 갱신. 의사 정보 접기·열 수 미확정은 종료됐다. 수정된 Figma 설명대로 디자인 승인 코멘트와 완료한 의사 선호사항을 즉시 표시하며, 3열과 원본 항목 순서를 적용했다. 나란히 배치한 링크톡은 배송 아래 남은 왼쪽 정보 열 높이에 맞추고 최대 1,020px이다. 로컬 모의 주문으로 685px부터 1,020px까지 실측, 탭·미입력·항상 요청 확인, Lab 타입 검사 통과. 제품 미커밋. Figma 원문과 세부 실측은 개인 Git 체크포인트 최신 항목 참조.

2026-12-04 DL-17717 추가 결정. 시각 요소는 실제 Figma 그림을 먼저 보고 설명은 동작·UX에 사용한다. 보고에 그림·안내 불일치와 적용 결과, 신규·확장 DLOS·기존 DLDS 잔존 및 기타 확인 사항을 함께 남긴다. 의사 카드의 중복 편집·이름은 제거하고 상단의 의사 행에서만 편집한다. 배송 지난 단계 회색 점, 배송 중 보라·완료 회색은 시안으로 확정해 이전 문의 종료. 추가 정보 치과명 중복 등 보정. 모의 브라우저 재현·재검증, 배송 6조합, Lab 타입·관련 테스트 10개 통과. 치료 계획 회색 배너 의미와 공용 DLDS 전환 범위는 확인 대기. 웹 미커밋. 상세 내용은 개인 Git의 개발 가이드와 최신 체크포인트 참조.

2026-12-04 로컬 최종 점검 전. 기공소 웹 DL-17717, feat/DL-17717, HEAD 63be5b99e 미스테이징·미커밋. 이전 왼쪽 패널의 ‘주문하기’ 링크를 새 ‘주문 N건’ 패널 하단으로 옮긴 것은 FE 판단 오류였다. 새 그림·안내에 근거가 없어 제거하고 패널 행·아이콘·정렬을 보정했다. 로컬 모의 주문 10상태, 케이스 접기·키보드·다른 주문 이동, Lab 타입 검사·Jest 33개 통과. 링크톡 최초 높이와 조작 후 계속 조절할지는 다른 질문이다. Figma #2034530786은 답글 대기, 현재는 계속 조절한다. 회색 치료 계획 배너, 초록 토큰, 공용 DLDS 범위, 좁은 폭 지정 링크, 헤더 지난 단계, 배송 시간대 안내, 피드백 API·앱 시안은 확인 대상이다. 실저장·역할별 왕복·실물 인쇄 QA가 남았다. 다음은 Frankie가 로컬에서 직접 점검한 뒤 다음 주 질문. 판단·근거·점검 순서는 개인 Git의 projects/dentlink-lab-order-detail-development-guide.md 최상단, 작업 위치와 이력은 projects/dentlink-lab-order-detail-dl-17717.md에 있다. 제품 커밋·푸시·PR·배포는 별도 지시 후 진행한다.

2026-12-04 상단 액션·운송장 추가 점검. feat/DL-17717 웹 미커밋. 더보기 24px 및 실제 호버, 보류·취소 주문의 잔존 운송장 노출 회귀 수정. 모의 브라우저에서 메뉴·상태·기공소 권한·의치 다음 단계·복수 추적 목적지, 관련 테스트 4개·Lab 타입 검사 통과. Figma에 리메이크 이력(891:51328), 차수별 승인·CAD 시안이 있음을 확인해 ‘제목만’ 기록 정정. 기존 공용 이력 카드의 추가 대조 필요. 신청·다음 단계·복수 운송장 배치, 만료 변형과 거절 문구 불일치는 개인 Git 개발 가이드의 확인 목록 참조.
더보기의 가는 세로 점 원본을 공용 아이콘 SvgObjectDots3Small에 추가했다. 로컬 도형 3×18px·호버 색 및 공용 아이콘 생성 테스트 2개 검증.

2026-12-04 Frankie는 좁은 화면의 주문 레일 겹침 방식을 디자이너에게 제안하려 한다. 콘텐츠 1,670px 기본 개폐는 Figma, 1,242px 미만에서 수동으로 연 패널을 겹치는 것은 FE 판단이다. 공통화 제안은 레일과 패널 배치 동작을 DLOS에서 재사용하고 각 화면이 최소 본문 폭·패널 폭·기본 펼침 기준을 주는 방식이다. 개인 Git 개발 가이드 ‘디자이너에게 제안할 레일 배치’에 정리했다. 제품 코드 변경 없음.

2026-12-04 반응형 정책 재합의. 개인 Git 개발 가이드의 “주문 상세 반응형 UX 기준”이 최신이다. 글로벌 메뉴는 공통, 전체 폭 1,670px에서 기본 개폐, 메뉴 75px 상시, 패널 최대 400px. 두 열을 수용하면 옆에, 부족하면 본문을 재배치하지 않고 패널만 겹친다. 본문 자체가 좁을 때만 왼쪽 정보→배송→링크톡 한 열로 쌓아 전체 폭을 쓴다. 현행 FE 1,242/768/680px는 디자인 고정 기준이 아니다. 수정 전 정책 정리이며 새 레이아웃 코드·실측 검증은 다음 단계다.

2026-12-04 DL-17717. Frankie가 디자이너 의도를 확인했다. 두 열의 링크톡은 배송 아래에서 왼쪽 열 하단까지 높이 변화마다 다시 맞추고 최대 1,020px로 제한한다. 기존 미답변 표기는 종료했다. 한 열의 694px은 별도 FE 기준이다.

2026-12-04 반응형 기준 보완. 사용자 의도는 공용 레일에 공간에 따른 옆 배치·겹침과 독립적인 개폐를 두고, 주문 상세의 기본 개폐·패널 폭·필요한 본문 폭과 업무 상태는 화면이 정하는 것이다. 데스크톱 단일 열 링크톡은 FE 결정으로 기존 694px 기준을 유지한다. 제품 코드 반영 전이다.

2026-12-04 DL-17717 디자인 기준 정정. 기공소 웹 주문 상세의 오른쪽 레일 메뉴는 모든 화면 폭에서 계속 보인다. 접힘·펼침 및 본문 위 겹침은 선택한 항목의 내용 패널에만 적용한다. 메뉴 상시 표시는 디자인 요구다.

2026-12-04 오른쪽 열·링크톡 크기 재검토. 1920/1440 Figma 원본 열 398, 배송 외곽 396, 링크톡 외곽 398, 양쪽 안쪽 테두리 1px. Frankie는 명목 400px와 한 열 694px의 우연한 잔존 가능성을 제시했다. FE 권장은 오른쪽 열 선호 외곽 400px, 두 카드가 열 채움, 한 열 링크톡은 가용 높이에 맞춤. 수치 유래·디자인 명시·구현 완료로 단정하지 않는다.

2026-12-04 최종 UX 브리핑. 개인 Git 개발 가이드 맨 위 반응형 기준이 정본이다. 두 열의 본문 오른쪽 열 선호 폭 400px, 데스크톱 한 열 링크톡은 694px 대신 가용 높이·내부 스크롤로 FE 기준 정리. 주문 상세의 전체 폭 1,670px에서 패널 기본 개폐, 75px 메뉴 상시 표시, 패널 최대 400px 옆 또는 겹침. 두 열 링크톡은 왼쪽 하단 연동 최대 1,020px. 정책 문서만 갱신했고 새 기준의 제품 반영·실측은 다음 단계다.

2026-12-04 DL-17717. Frankie가 디자이너에게 공유할 6개 UX 행(글로벌 메뉴, 레일 상시 표시와 콘텐츠 폭 1,670px 기본 개폐, 옆 배치·겹침, 왼쪽 우선 축소와 한 열 전환, 링크톡 동적 높이, URL 선택·초안·스크롤)을 구현 기준으로 승인했다. 두 열 오른쪽 열 선호 외곽 400px, 데스크톱 한 열 694px 고정 해제. DLOS에는 공간에 따른 배치, 기공소 웹에는 도메인 정책을 둔다. 웹만 미커밋으로 구현·검증하며 공유는 Frankie가 직접 한다.

2026-12-04 DL-17717 반응형 구현 완료. 공용 DLOS RailLayout 및 기공소 웹 적용, 새 DLDS 없음. 전체 폭 1670 기본 개폐, 이번 조합 1317부터 옆 배치(메뉴75+패널400+최소본문842), 미만 겹침. 겹침 전후 카드·치식·제품 줄바꿈 동일. 두 열 배송/링크톡 외곽 400; 채팅 973→864→973·긴 주문1020, 데스크톱 한 열 688→868 및 입력창 검증. 선택·메모 초안·직접링크·메뉴/헤더·목록 스크롤 검증. Lab/DLOS 타입, Lab 12개·DLOS 480개 테스트 통과. 기존 3005 유지, QA 3731 종료, 제품 feat/DL-17717 미커밋. 디자이너 공유는 Frankie가 직접 한다.

2026-12-04 Frankie가 반응형 결과를 확인했다. 주문 상세 전체의 남은 웹 작업 중 FE 우선순위는 새 Figma 리메이크 이력과 공용 카드의 대조·조치다. DLOS 전달 목록에 RailLayout을 보충했다. 기존 정책 판단·통합 QA·피드백/앱 대기는 개인 Git 프로젝트 체크포인트에 구분했다.

2026-12-04 오후 Figma 댓글 재점검. 17:04~17:23 KST 새 원글 5·답글 2. 파일 레일 리메이크 현재 회차 기본값과 배송 달력 시안 색 대비가 코드와 다르다. 환자 정보 변경 제안·중복 PVS 최신값 처리는 미정, 모바일 고려만 전달. 배송 예시 카드 +106px·링크톡 -106px는 합의와 일치. 개인 Git 개발 가이드에 댓글 근거 기록, 이번 제품 수정 없음.

2026-12-04 속도 저하로 사용자 요청 중단. feat/DL-17717 제품 미커밋. 파일 현재 회차 기본값·배송 달력 cool 700·기공소 웹 전용 리메이크 이력과 DLOS Primary 칩 저장. Lab/DLOS 타입 검사, 관련 Jest 30 통과. 3731 검증 서버 종료. 실제 DEV 목록 이후 상세 DOM 대기 시간 초과로 변경 동작 미검증. 다음은 회차/달력/이력 승인·첨부·CAD 클릭 점검. 이력 첨부 배너 목적지 미정, 기존 목록 유지. Git 개인 개발 가이드·체크포인트 참조.

2026-12-04 DL-17717 재개 기준 갱신. 중단 당시 미커밋 상태를 대체한다. 사용자가 코드·문서 저장 후 마감을 요청했고 제품 `feat/DL-17717`의 77개 파일을 `d3da49af79b166fc370313df10dd3c6f7f68f791`에 커밋·푸시했다. 로컬/원격 SHA 일치, 작업 트리 깨끗함, 열린 PR 없음. 세 웹 타입 검사·lint(오류 0), 관리자 DLOS 가드·공용 테스트 207개 통과. 새 브라우저 검증은 하지 않았다. 다음 시작점은 파일 회차 → 달력 권한 → 이력 승인·첨부·CAD 동작 확인이다. 미정 사항과 FE 판단은 개인 Git의 projects/dentlink-lab-order-detail-dl-17717.md, projects/dentlink-lab-order-detail-development-guide.md 참조. 재개 요청까지 대기.

2026-12-04 DL-17717 웹 검증 재개 완료. DEV 실제 목록→상세, 회차·권한별 모의 응답으로 파일 현재/빈 회차·선택 해제, 배송 달력 18px cool 700·편집/조회 전용, 회차별 승인·코멘트·첨부 미리보기·CAD 다운로드·등록 창 통과. 파일 회차 Jest 회귀 1건을 bd4acf827b0ea144e072117c121b544ee756e704로 커밋·푸시. 로컬/원격 SHA 동일, QA 3731 종료. 추가 UX 결정 없음. 실데이터 변경·승인 왕복·실물 출력, 디자이너/PM 미정 및 앱/피드백 대기. 세부 검증은 Git 체크포인트와 개발 가이드 참조.

2026-12-04 DL-17717 마감. 웹 feat/DL-17717은 bd4acf827로 푸시했다. 실제 DEV 목록→상세 진입, 검증용 응답으로 현재·빈 회차 파일, 달력 편집 권한, 리메이크 승인·첨부·CAD 동작 검증을 마쳤다. 주문 상세 Figma 원글 26개·답글 19개 재점검 결과 추가로 확정된 웹 변경은 없었다. 웹 Jira 진행 중 댓글 45497, 앱 해야 할 일 댓글 45498에 진행 상황을 기록했다. 다음은 실주문 저장·권한별 승인·실물 출력 QA, 첨부 배너 목적지·만료 문구·환자 정보·중복 PVS 결정, 피드백 정책/API 및 앱 시안 대기다. 새 UX 결정은 없다. 개인 Git 6548a3e의 projects/dentlink-lab-order-detail-development-guide.md 및 projects/dentlink-lab-order-detail-dl-17717.md 참조.

2026-12-04 DL-17717 정정. Frankie 확인으로 디자이너 질문 1번(리메이크 첨부 배너 목적지)은 해결됐다. 배너를 누르면 해당 이력 회차의 파일 레일을 연다. 웹 afb22178b 푸시, 회귀 테스트 통과, 개인 Git 5895de1 및 Jira DL-17717 댓글 45497에 반영했다. 첨부 목적지는 다시 묻지 않는다. 앞서 전달한 목록 중 치료 계획 만료 문구·환자 정보·PVS 중복 표시가 남았다.

2026-12-08 기공소앱 DL-17718: 사용자 결정으로 앱만 따로 플래닝부터 한다. 전용 워크트리는 `~/Repository/worktrees/dentlink-lab-app-dl-17718`(`feat/DL-17718` ← origin/main@7e58ef9)이고, Claude 작업 세션 `local_3f20a341-…`(top-level)이 담당한다. 지금은 파악·플래닝만 하고 구현은 지시 후에 한다. Figma 초안은 Fq4EuqKyvylml1zHEancrn 109:13089이고 수정될 수 있다.
