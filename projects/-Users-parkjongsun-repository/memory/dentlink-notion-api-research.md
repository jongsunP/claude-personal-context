# DL-17765 관리자 VOC 등록

## 2026-12-08 VOC 최종 수정 DEV PR 준비

- [DEV Draft PR #5047](https://github.com/Innvoaid/dentlink-client/pull/5047)은 `develop` 대상이며 기존 배포 브랜치 `feat/DL-17765-develop`의 `9b67cf700`이다. 이전 DEV 배포 이후의 복수 키워드 자동 선택과 재조회 시 주문 선택 유지 수정만 담았다. 변경된 Admin 폼 3개 파일은 원본 #5030의 `975474f6b`와 동일하다.
- Admin 타입, 모의 API 폼 검증, 푸시 훅이 통과했다. E2E 가드는 사용자 지시로 생략했다. GitHub에서 병합 가능과 Admin DEV 워크플로의 경로 조건을 확인했다. 사용자가 머지할 때까지 대기한다.

## 2026-12-08 원본 PR 무한 스크롤 후속 리뷰

- 원본 `feat/DL-17765`의 [Draft PR #5030](https://github.com/Innvoaid/dentlink-client/pull/5030)에 `975474f6b`까지 푸시했다. 텍스트형 카테고리의 복수 키워드가 자동 선택되고 원문과 수동 선택을 보존한다. 같은 조건으로 재조회하면 다음 페이지에서 고른 주문이 유지된다. 검색 조건 변경 또는 전체 결과에서 제외된 경우 선택을 해제한다.
- 최신 master의 공용 패키지 버전 0.1.12를 기준으로 세 패키지를 0.1.13으로 맞췄다. [GitHub Release check](https://github.com/Innvoaid/dentlink-client/actions/runs/48004502476)가 통과했다. 모의 API를 사용한 폼 재현, 116건 무한 스크롤, DLOS Select 9건, 타입 및 푸시 훅이 통과했다. E2E 가드는 기존 사용자 요청으로 생략했다.
- 세 의견에 검증 결과를 남기고 리졸브했다. 확인 시점 미해결 0건. 기존 DEV 배포는 사용자가 완료했다고 알려줬으며 이번 수정은 원본 PR에만 반영했다. 후속 요청 시 이 커밋에서 재개한다.

## 2026-12-08 VOC 노션 데이터 소스 제한 해제 · 로컬 수정

- 사용자 결정에 따라 VOC 가져오기는 페이지 ID와 노션 연동의 읽기 범위를 기준으로 한다. 데이터베이스 이름·위치·ID가 바뀌어도 동일한 속성은 같은 방식으로 매핑한다. 주문 조회·생성 권한 검사와 본문 이미지 처리를 유지한다.
- `feat/DL-17765` 워크트리의 `admin/src/pages/api/feedbacks/notion-page.ts`에서 고정 데이터 소스 ID 검사를 제거했다. 제품 수정은 로컬에 있으며 원본 PR과 기존 DEV 배포에는 아직 반영되지 않았다.
- 모의 응답을 사용해 진입 URL에서 API 핸들러와 폼까지 확인했다. 기존·작업용 데이터 소스와 일반 페이지에서 가져오기, 속성 누락·타입 불일치, 이미지, 조회 실패 후 직접 작성, 권한 차단이 통과했다. Admin 타입과 변경 파일 린트 통과. DEV 배포 후 실제 작업용 페이지로 확인할 수 있다.

## 2026-12-08 develop 병합 및 Admin DEV 배포 시작

- [개발 서버 PR #5039](https://github.com/Innvoaid/dentlink-client/pull/5039)가 12:00:57 KST에 `develop`에 병합됐다. 병합 커밋 `7eaa73f3e`의 [Admin DEV 배포](https://github.com/Innvoaid/dentlink-client/actions/runs/47975420643)가 12:00:59에 시작됐으며 확인 시점에 진행 중이었다. 먼저 병합된 LBX #5040과 VOC 변경은 함께 유지된다.
- [원본 PR #5030](https://github.com/Innvoaid/dentlink-client/pull/5030)은 `feat/DL-17765`의 `248ffb95f`에서 `master` 대상 Draft로 열려 있다. 사용자가 배포 후 문제를 알려주면 같은 작업 브랜치에서 재개한다. 실제 완료 주문 등록과 첨부 열람 결과는 사용자 확인 대기다.

## 2026-12-08 Admin DEV 배포 PR 준비

- 기존 작업 브랜치 `feat/DL-17765`의 `248ffb95f`에서 `develop` 대상 [배포 PR #5039](https://github.com/Innvoaid/dentlink-client/pull/5039)를 열었다. 기준 `d55ad8dd4`와 충돌이 없고 GitHub 변경 파일 21개 중 18개가 Admin DEV 워크플로의 `admin/**` 조건을 충족했다. [master 원본 Draft PR #5030](https://github.com/Innvoaid/dentlink-client/pull/5030)은 같은 커밋으로 유지했다.
- 사용자 병합 대기. 배포 후 실제 완료 주문에서 피드백 등록과 첨부 열람을 확인한다. [Jira 배포 준비 기록](https://innovaid.atlassian.net/browse/DL-17765?focusedCommentId=45534)

## 2026-12-08 CodeRabbit 리뷰 3건 처리

- 원본 Draft PR의 `248ffb95f`에 노션 페이지·이미지 조회 시 ORDER 조회·생성 권한을 모두 확인하는 변경을 반영했다. 주문 응답의 이력 필드가 누락되면 기존 주문별 피드백 API를 조회하고, 명시적인 빈 배열은 빈 이력으로 표시한다. [PR #5030](https://github.com/Innvoaid/dentlink-client/pull/5030)
- DEV Swagger에서 같은 관리자가 같은 주문에 다시 등록하면 서버가 거절한다고 명시한 것을 확인했다. API 함수와 리뷰 답변에 계약을 기록했다. 모의 응답으로 권한별 차단·허용, 세션 만료, 이력 포함·누락·빈 배열과 상세 열람, 폼 제출과 첨부 보존을 검증했다. 타입·린트·DLOS·푸시 훅 통과. 종료 시 미해결 스레드 0건이다.
- 최신 커밋까지 [CodeRabbit 재리뷰](https://github.com/Innvoaid/dentlink-client/pull/5030#pullrequestreview-6233467439)가 완료됐다. 사용자가 배포 시점을 다시 알려주기로 해 대기한다. DEV 반영 후에는 실제 완료 주문의 등록과 첨부 열람을 확인한다.

## 2026-12-08 관리자 VOC 서버 API 연결

- 백엔드가 DEV에 제공한 주문 탐색·주문별 문항 조회·피드백 등록 API를 연결했다. `feat/DL-17765`의 `c01e5d9fd`, `495f10c0c`를 master 대상 원본 Draft PR에 반영했다. 기존 DEV 배포는 12월 7일 목업 버전이다. [백엔드 안내](https://innovaid.atlassian.net/browse/DL-17290?focusedCommentId=45530) · [원본 PR #5030](https://github.com/Innvoaid/dentlink-client/pull/5030)
- 주문번호가 우선이며 응답에서 정확히 일치할 때만 자동 선택한다. 의사명은 공백 제외 3글자 이상으로 검색하고 직접 선택한다. 선택한 주문의 이전 피드백을 표시하고 서버 문항으로 평가·키워드·내용·파일 답변을 구성한다. 등록 권한은 ORDER CREATE이고 등록 본문에는 `answers`를 전송한다. 작성자와 템플릿 버전은 서버가 결정한다.
- 실제 폼과 모의 응답으로 노션 매핑, 이름·번호 검색과 빈 결과, 문항 재조회, 중복 제출 방지, 실패 후 재시도, 주문 변경 시 파일 ID 갱신을 검증했다. 성공하거나 저장 여부가 불확실한 요청의 첨부를 보존하고 버린 초안의 파일을 정리한다. Clinic·Lab·Admin 타입, 변경 파일 린트, DLOS 검사를 통과했다. E2E 가드는 기존 요청대로 생략했다.
- 다음 확인은 이 PR의 FE로 주문 조회·생성 권한이 있는 계정에서 DEV의 등록 가능한 완료 주문을 골라 등록한 뒤 목록·상세와 첨부 열람을 확인하는 것이다. 실제 DEV 주문 등록과 첨부 열람은 미검증이다. Jira는 Ready for Deploy로 전환했다. [작업 댓글](https://innovaid.atlassian.net/browse/DL-17765?focusedCommentId=45532) [로컬 빈 폼](http://localhost:3002/feedbacks/create) · [노션 예시](http://localhost:3002/feedbacks/create?notionPageId=422ce072e82f815aa214ce26b7a513a3)

## 2026-12-07 VOC 생성 폼 정리 · 원본 PR 반영

- `feat/DL-17765`의 `f2e9cc624`를 [master 대상 Draft PR #5030](https://github.com/Innvoaid/dentlink-client/pull/5030)에 푸시했다. 개발 서버용 `develop`은 이전 배포 커밋 `b0301a916`이다.
- 주문 이력 표에서 기존 피드백 목록 조회 훅을 직접 사용한다. VOC 생성 폼은 주문 응답의 이력을 표시하고 주문 상세는 기존 API로 조회한다. 노션 키워드와 초기 입력값은 같은 속성 변환 결과를 사용한다.
- 모의 통신에서 VOC의 이력이 빈 배열이거나 여러 건일 때 추가 목록 요청 0회, 주문 상세 첫 페이지 요청 1회를 확인했다. 지연된 노션 응답의 요약과 키워드가 먼저 작성한 내용과 함께 유지된다. 타입·변경 파일 린트·DLOS·푸시 훅 통과. E2E 가드는 기존 요청대로 생략했다.
- 사용자가 현재 FE 작업과 코드 정리를 마감하고 Mac 종료를 요청했다. 다음 요구사항이나 백엔드 API를 전달받을 때까지 대기한다. 재개 시 같은 브랜치에서 주문 탐색·문항 조회·실제 등록과 등록 성공 후 첨부 보존을 이어간다.

## 2026-12-07 develop 병합 · 다음 요구사항과 백엔드 API 대기

- 같은 작업 브랜치 `feat/DL-17765`의 `e4566b33e`로 올린 [개발 배포 PR #5036](https://github.com/Innvoaid/dentlink-client/pull/5036)이 12월 7일 18:47 KST에 `develop`으로 병합됐다. 병합 커밋은 `b0301a916`이다. [master 원본 PR #5030](https://github.com/Innvoaid/dentlink-client/pull/5030)은 Draft로 열려 있다.
- 사용자가 DEV 배포까지 진행했다고 알려주었다. 인계 시점에 GitHub에서 같은 커밋의 [Admin DEV 배포 실행](https://github.com/Innvoaid/dentlink-client/actions/runs/47793569199)이 시작되어 진행 중임을 확인했다. 다음 요구사항 또는 백엔드 API 소식을 받으면 이 작업 브랜치에서 재개한다.
- 주문번호·의사명·조회는 한쪽에 모으고 결과 건수와 주문 선택을 아래에 배치했다. 번호가 정확히 일치할 때 자동 선택하고, 의사명이나 일치하지 않는 번호는 직접 선택한다. 목업 주문·피드백·문항에 `(목업)`을 표시한다. 확정 시 파일 ID가 포함된 예상 JSON을 확인할 수 있다.
- 타입·린트·DLOS 검사와 푸시 훅을 통과했다. 전체 린트에는 기존 경고가 있다. 목업으로 주문 자동·수동 선택, 빈 결과·재조회, 좁은 화면 줄바꿈을 검증했다. 사용자 요청에 따라 E2E 가드는 생략했다.
- 다음 작업은 전용 API가 제공되면 `feedbackDraftSource.ts`의 주문 탐색·문항 조회를 연결하고, 등록 성공 시 첨부 보존 및 실제 주문 이력을 DEV에서 검증하는 것이다. Jira는 API 대기로 ‘해야 할 일’에 두었다. [Jira 인계 댓글](https://innovaid.atlassian.net/browse/DL-17765?focusedCommentId=45526)
- 배포 후 `9001001`을 입력하면 목업 주문과 기존 피드백 두 건이 보인다. 의사명만 입력하면 주문을 직접 고른다. [DEV 빈 폼](https://dev-admin.dentlink.io/feedbacks/create) · [노션 예시로 열기](https://dev-admin.dentlink.io/feedbacks/create?notionPageId=422ce072e82f815aa214ce26b7a513a3)

## 2026-12-07 주문 선택과 확정 조건

- `08297f59a`를 기존 [master 대상 Draft PR #5030](https://github.com/Innvoaid/dentlink-client/pull/5030)에 반영했다. 입력한 주문번호가 응답의 주문 목록에 있으면 원장명과 관계없이 자동 선택한다. 원장명만 검색한 경우 결과가 한 건이어도 직접 선택한다. 번호가 없거나 다른 번호만 오면 미선택 상태에서 직접 선택하거나 다시 조회한다.
- 주문 선택 전에는 초안을 편집할 수 있다. 확정 미리보기에는 선택된 주문의 `orderId`와 응답에 있는 담당의 `userId`를 사용한다. 빈 결과·재조회·늦은 응답·담당의 이름 불일치·초안 보존을 모의 통신으로 검증했다.
- FE 선행 범위 완료. 주문 탐색과 작성 문항은 목 응답이고 실제 등록은 제출 전 미리보기다. 서버가 전용 API 경로·메서드와 등록 계약을 제공하면 연결하고 실제 주문·첨부·등록 결과를 DEV에서 검증한다. [서버 계약 초안](https://innovaid.atlassian.net/browse/DL-17290?focusedCommentId=45522)

## 2026-12-07 기본 모의 주문 조회와 노션 재작성

- `feat/DL-17765`의 `fd3a1f82f`, `d3ee2ea9a`, `c718ab4eb`를 [master 대상 Draft PR #5030](https://github.com/Innvoaid/dentlink-client/pull/5030)에 푸시했다. DEV 배포 전이다. [Jira 진행 댓글](https://innovaid.atlassian.net/browse/DL-17765?focusedCommentId=45525)
- [일반 생성 폼](http://localhost:3002/feedbacks/create)에서 별도 플래그 없이 주문 탐색과 작성 문항의 모의 응답을 사용한다. 빈 폼, 노션 URL·ID 진입과 수동 재작성에 동일하게 적용한다. 드롭다운은 주문번호만 표시한다. 9001001은 이력 2건과 상세, 9001002는 이력이 없고 문항 선택지가 다른 예시다. 임의 주문번호와 원장명으로도 확인할 수 있다. 노션·첨부 업로드는 기존 연동이다.
- 수동 조회는 초안 전체 재작성으로 확정했다. 취소 시 편집·첨부가 보존된다. 확인 시 선택 주문·평가·키워드·내용·첨부·원본 JSON을 초기화하고, URL에 페이지 ID를 반영한 뒤 같은 ID도 한 번 새로 조회한다. 실패 시 빈 폼으로 작성한다. 늦게 도착한 이전 응답은 새 초안에 영향을 주지 않는다.
- 타입·린트·DLOS 및 푸시 훅 통과. 실제 컴포넌트와 모의 통신으로 주문 선택·이력 상세, 문항 제한·재시도, 취소·동일 페이지 재작성·이전 첨부 정리·원본 교체·조회 실패를 검증했다. E2E 가드는 사용자 요청으로 생략했다.
- 다음 단계는 전용 탐색·문항 API가 제공되면 `feedbackDraftSource.ts`의 응답 공급자를 교체하고 등록 계약으로 제출을 연결하는 것이다. [로컬 노션 진입](http://localhost:3002/feedbacks/create?notionPageId=422ce072e82f815aa214ce26b7a513a3)

## 2026-12-07 고정 VOC 폼과 주문 검색 안의 기존 이력

- `feat/DL-17765`의 [고정 폼 변경](https://github.com/Innvoaid/dentlink-client/commit/6bba2bf42)과 [공용 폼·주문 검색 보완](https://github.com/Innvoaid/dentlink-client/commit/ab9ddcdf3)을 [master 대상 Draft PR #5030](https://github.com/Innvoaid/dentlink-client/pull/5030)에 반영했다. 와이어프레임은 구조와 순서의 참고 자료다. 실제 UI는 어드민의 BaseForm·BaseShow와 DLOS를 사용한다.
- 주문 검색 카드 안에서 주문번호·원장명 검색, 주문 선택, 기존 오피스 피드백 표와 상세로 이어진다. 아래에는 평가·사유 키워드·내용·첨부파일 네 필드가 있다. 긍정/부정만 Good/Bad 자동 선택하고 그 외에는 직접 선택해야 확정할 수 있다. 노션 카테고리 원문 바로 아래에 주문별 키워드 칩을 표시한다.
- 요약은 단일 내용에, 본문의 중첩 이미지는 별도 첨부 목록에 들어간다. 이후 수동/지연 응답은 작성 내용 끝에 문단과 파일을 추가한다. 하단에서 편집 전 JSON을 보거나 예상 제출 값을 확인한다. 프리사인된 파일 ID와 `comment`, `rating`, `keywordCodes`, 선택한 주문과 일치하는 담당의 식별자만 사용한다. 실제 등록은 서버 계약 확정 후 연결한다.
- [서버팀 API 초안](https://innovaid.atlassian.net/browse/DL-17290?focusedCommentId=45522)은 의사명 완전 일치 또는 주문번호로 탐색한다. 등록 가능 주문, 담당의, 주문별 previousFeedbacks가 함께 온다. 주문 선택 후 폼 조회의 questions에서 선택지와 작성 제약을 받는다. API 경로·메서드와 최종 등록 DTO는 미정이다. 연동 시 임시 주문 검색·기존 이력 기반 문항을 교체하고 유저 ID와 답변 코드의 최종 계약을 확인한다.
- Clinic·Lab·Admin 타입, 변경 파일 ESLint, Admin DLOS 검사를 통과했다. 모의 API로 빈 폼, 노션 자동 1회와 지연·수동 추가, 원문 보존, 키워드 선택, 다중 파일·삭제·재시도와 페이로드를 검증했다. 채팅 브라우저에서도 선택한 주문 이력과 원문 아래 매핑된 칩을 확인했다. 이번 변경은 개발 서버 배포 전이다. [로컬 테스트](http://localhost:3002/feedbacks/create?notionPageId=422ce072e82f815aa214ce26b7a513a3) · [Jira 진행 댓글](https://innovaid.atlassian.net/browse/DL-17765?focusedCommentId=45524)

## 2026-12-07 평가와 주문번호별 사유 키워드

- [커밋 b38fb1649](https://github.com/Innvoaid/dentlink-client/commit/b38fb1649)을 [기존 master 대상 Draft PR #5030](https://github.com/Innvoaid/dentlink-client/pull/5030)에 반영했다. 평가 선택지는 좋음·나쁨 두 가지다. 긍정·부정만 자동 선택하고 나머지와 빈 폼은 모두 체크가 비어 수동으로 고를 수 있다.
- 전용 API가 나오기 전에는 선택한 주문번호의 오피스 피드백 목록 첫 페이지에서 버전이 가장 높은 문항을 사용한다. 목록에 문항이 없고 작성자 ID가 있으면 기존 상세를 조회한다. 이력이 없는 주문은 키워드가 비어 있다. 납기·커뮤니케이션만 서버 선택지와 매칭하고, 이미 작성한 피드백의 답은 가져오지 않는다.
- 빈 폼의 수동 선택, 노션 자동 체크와 재조회 후 수동값 보존, 주문 변경 중 늦은 응답 격리, 목록 요청 공유와 상세 보완, 오류 재시도를 모의 API로 검증했다. Clinic·Lab·Admin 타입 검사와 푸시 훅을 통과했다. 재개 지점은 DEV 확인 또는 전용 키워드·VOC 등록 API 계약 반영이다. [Jira 진행 댓글](https://innovaid.atlassian.net/browse/DL-17765?focusedCommentId=45521)

## 2026-12-07 노션 VOC 속성 매핑과 주문 피드백

- [작업 커밋 e2a61e787](https://github.com/Innvoaid/dentlink-client/commit/e2a61e787)과 [master 대상 Draft PR #5030](https://github.com/Innvoaid/dentlink-client/pull/5030)에 반영했다. DEV 반영은 후속이다.
- 노션 예시 데이터 소스에서 감정(select), 카테고리(multi_select), 요약·주문번호·원장명(rich_text)에 대응하는 속성을 확인했다. 폼에는 본문의 중첩 이미지와 요약만 영역으로 붙이고, 원본 속성과 전체 JSON을 별도로 볼 수 있다. 긍정·부정은 좋음·나쁨으로 채운다. 기존 편집값과 선택한 주문을 유지한다.
- 주문번호·원장명 중 있는 값으로 기존 관리자 주문 검색 API를 사용한다. 드롭다운에서 주문을 선택하면 주문 요약과 주문 이력의 오피스 피드백 표 및 상세를 표시한다. 원장명이 선택한 주문의 담당의 이름과 일치할 때만 담당의 ID를 제출 미리보기에 담는다.
- 자동 진입은 `notionPageId` 우선, 없으면 `notionPageUrl`에서 페이지 ID를 추출한다. 수동 추가와 같은 파서다. 완전한 노션 링크를 다른 링크의 쿼리 값으로 만들 때는 URL 인코딩한다. [로컬 예시](http://localhost:3002/feedbacks/create?notionPageUrl=https%3A%2F%2Fapp.notion.com%2Fp%2Finnovaid%2FTony-Dentlink--422ce072e82f815aa214ce26b7a513a3%3Fsource%3Dcopy_link)
- DEV Swagger와 FE 계약에서 신규 작성용 어드민 키워드 템플릿 경로를 확인하지 못했다. 기존 피드백 질문은 작성 당시 버전의 전체 스냅샷이다. 신규 템플릿 연결 전 원본 카테고리와 빈 선택을 표시한다. 선택지 제공 시 납기 → Delivery, 커뮤니케이션 → Communication을 매칭하고 수동 변경을 보존하는 동작을 모의 입력으로 확인했다.
- Clinic·Lab·Admin 타입, 변경 파일 린트, Admin DLOS 가드, 모의 DOM 흐름을 검증했다. 실서비스 주문/파일 요청과 최종 저장은 이번 검증 범위 밖이다. 다음 작업은 신규 템플릿과 등록 API 계약을 받아 서버 선택지 및 제출 경로를 연결하는 것이다. [Jira 진행 댓글](https://innovaid.atlassian.net/browse/DL-17765?focusedCommentId=45518)

## 2026-12-07 순서형 영역과 노션 수동 추가

- `feat/DL-17765`의 [커밋 63cae367b](https://github.com/Innvoaid/dentlink-client/commit/63cae367bbec5d45bc9f4a48a3c03e4b26bc11f3)을 [master 대상 Draft PR #5030](https://github.com/Innvoaid/dentlink-client/pull/5030)에 푸시했다. 이 후속 변경은 작업 브랜치에 있으며 별도 DEV 배포는 진행하지 않았다.
- 목록의 ‘VOC 작성’ 또는 쿼리 없는 생성 주소는 영역 0개로 시작한다. 영역 추가 시 빈 텍스트를 만들고 파일 선택 시 그 자리에 파일을 넣는다. 여러 파일은 선택한 순서로 이어지며 업로드 완료 전에는 제출할 수 없다.
- 쿼리로 자동 조회하거나 폼에서 노션 URL·ID를 입력해 수동으로 불러온다. 본문 글과 이미지를 원문 순서로 현재 편집 끝에 붙인다. 같은 페이지를 다시 추가해도 각 영역을 독립적으로 편집·삭제한다. 원본 JSON은 조회한 페이지별로 보존한다.
- 제출 미리보기의 예상 구조는 `{areas: [{type: "text", text: "…"}, {type: "file", fileId: 123}]}`다. 빈 글·공백은 폼에 유지하고 미리보기에서 제외한다. 실제 VOC 저장은 백엔드 계약 확정 후 연결한다.
- 컴포넌트 모의 테스트에서 빈 폼 진입, 한 칸의 파일 전환, 업로드 실패·재시도·교체·삭제, 영역과 페이로드 순서, URL·ID 수동 조회 및 중복 클릭, 지연·오류·재진입 시 데이터 보존을 확인했다. Clinic·Lab·Admin 타입 검사와 푸시 훅을 통과했다. 다음 확인은 작업 브랜치의 [로컬 피드백 목록](http://localhost:3002/feedbacks)에서 시작한다.

## 2026-12-07 master 대상 Draft PR

- 기존 `feat/DL-17765`의 `00467e436`로 [Draft PR #5030](https://github.com/Innvoaid/dentlink-client/pull/5030)을 열었다. 대상은 `master`이며 GitHub Draft 상태, `[WIP]` 제목 및 `DRAFT` 라벨을 확인했다. 추가 코드 변경은 없다. [Jira 진행 댓글](https://innovaid.atlassian.net/browse/DL-17765?focusedCommentId=45510)
- 제출 팝업은 예상 데이터를 표시한다. 실제 등록은 백엔드 API 확정 후 이어간다.

## 2026-12-04 Admin DEV 배포 및 사용자 검증 인계

- 원작업 브랜치 `feat/DL-17765`의 `00467e436`에 VOC 폼과 DEV용 노션 토큰 연결이 함께 있다. [PR #5029](https://github.com/Innvoaid/dentlink-client/pull/5029)가 22:44 KST에 `develop`으로 병합됐다. 병합 커밋은 `3a9348589`다.
- 같은 커밋의 [Admin DEV 배포](https://github.com/Innvoaid/dentlink-client/actions/runs/47346711046)가 시작됐으며 마지막 확인 상태는 진행 중이었다. 배포 완료와 실제 DEV 결과는 사용자가 직접 확인한다. 재개는 사용자 피드백부터다.
- 로그인 후 노션 본문과 이미지가 나타나는지, 첨부가 ‘업로드 완료’된 뒤 ‘제출하기’에서 편집한 글과 현재 파일 ID가 보이는지 확인한다. [DEV 테스트 페이지](https://dev-admin.dentlink.io/feedbacks/create?notionPageId=422ce072e82f815aa214ce26b7a513a3) · [빈 폼](https://dev-admin.dentlink.io/feedbacks/create)
- 사무실 Mac 워크트리는 `/Users/parkjongsun/Repository/worktrees/dentlink-client-dl-17765/dentlink-client`, 작업 대화는 `01a24052-ec82-7011-8e21-6896946b7c1e`다.
- 해당 워크트리에서 `pnpm --filter dentlink-admin-web dev`를 실행하고 어드민에 로그인한다. [예시 노션으로 열기](http://localhost:3002/feedbacks/create?notionPageId=422ce072e82f815aa214ce26b7a513a3) · [빈 폼 열기](http://localhost:3002/feedbacks/create)

## 12월 4일 DEV 반영 당시 폼 동작

- 쿼리가 없거나 비면 즉시 직접 작성한다. 값이 있으면 형식을 사전 검사하지 않고 진입 시 한 번 조회한다. 5초가 지나면 직접 작성을 열고, 늦게 온 본문은 기존 입력 뒤에 한 번 추가한다. 오류나 60초 요청 제한 뒤에도 작성할 수 있다.
- 본문의 글과 이미지 캡션을 텍스트 항목으로, 이미지를 별도 첨부 영역으로 옮긴다. 각 영역에서 편집·추가·삭제할 수 있다. 하단의 ‘원본 JSON 보기’는 편집 전 페이지 정보와 본문 블록을 보여준다. 새로 진입하면 원문부터 시작한다.
- 노션 이미지는 브라우저에서 파일로 읽어 같은 바이트를 미리보기와 업로드에 사용한다. 지정된 Slack·Notion 파일 호스트는 어드민 권한을 확인하는 같은 출처의 이미지 경로를 거친다. 다른 원본은 브라우저에서 직접 읽으므로 해당 호스트의 CORS 허용이 필요하다. 사용자가 직접 선택한 이미지도 즉시 직원용 업로드를 시작한다. 다운로드 폴더 저장이나 브라우저 캐시 보관에 의존하지 않는다.
- 파일 업로드는 링크톡에서 사용하는 직원용 프리사인 → 조각 전송 → 완료 호출 순서다. 실패한 첨부는 재시도·교체·삭제할 수 있다. 제거·교체하거나 화면 내에서 이동할 때 미리보기 URL을 해제하고, 미완료 업로드 취소 또는 등록 전 업로드 사본 삭제를 시도한다. 브라우저 강제 종료 뒤 서버 자원 정리는 보장할 수 없다.
- 첨부가 완료되면 ‘제출하기’로 `{texts: string[], fileIds: number[]}`를 확인할 수 있다. 빈 텍스트를 제외하고 현재 항목 순서를 유지하며, 파일 ID는 업로드 완료 응답에서 가져온다. 팝업을 닫아도 편집 상태는 유지된다. 필드 이름은 예상 계약이고 VOC 등록 API 호출은 아직 없다.

## 12월 4일 검증과 남은 일

- 실제 예시 페이지의 PNG 596,491바이트가 새 이미지 경로를 통과하는 것을 확인했다. 이때 어드민 권한은 모의 응답을 사용했다. 실제 어드민의 노션 페이지 조회는 이전 단계에서 사용자가 확인했다.
- 실제 폼·DLOS 컴포넌트를 사용한 모의 DOM 테스트로 진입 1회, 늦은 응답 병합, 원본 JSON, 로컬·노션 첨부 자동 업로드, 순서대로 조각 전송, 삭제·교체 중 완료, 실패·재시도, 팝업의 최신 텍스트·파일 ID와 반복 제출 시 재업로드 방지를 검증했다. Clinic·Lab·Admin 타입 검사와 푸시 훅, DLOS 가드 및 커버리지 검사를 통과했다. 실제 Dentlink 파일 서버 쓰기는 미검증이다.
- 최종 PR에는 기능과 배포 설정을 합한 5개 커밋, 12개 파일이 포함됐다. 사용자 요청으로 E2E 가드를 생략했다. DEV 워크플로가 별도의 `NOTION_API_TOKEN`을 Admin ECS 컨테이너에 공급하도록 설정한 것을 YAML로 검증했다. GitHub Secret 추가는 사용자 확인 사항이다.
- 다음 개발 단계는 백엔드가 확정한 DTO에 맞춰 VOC 등록 요청과 성공 응답을 연결하고, 등록된 첨부 파일을 보존하는 것이다.

## 이전 단계

`63be5b99e`에서 시작해 `c96db3376`에 서버 측 Notion 조회, `11fcfcd1f`에 편집 초안, `ad15d4944`에 빈 폼과 늦은 조회 결과 병합을 구현했다. `POST /api/feedbacks/notion-page`는 관리자 `ORDER` 읽기 권한과 ‘고객의 소리’ 데이터 소스 소속을 확인한다. 서버 전용 변수는 `NOTION_API_TOKEN`이며 기존 `NOTION_API_KEY`는 별도 용도다. 하위 페이지·데이터베이스는 항목만 표시한다. [이전 진행 댓글](https://innovaid.atlassian.net/browse/DL-17765?focusedCommentId=45500) · [Notion 블록 조회](https://developers.notion.com/reference/get-block-children)

[기능 PR #5027](https://github.com/Innvoaid/dentlink-client/pull/5027)은 처음 구성한 `develop`에 병합됐다. 이후 사용자가 `develop`을 재구성하면서 [토큰 전용 PR #5028](https://github.com/Innvoaid/dentlink-client/pull/5028)은 닫혔고, 별도 브랜치는 로컬과 원격에서 삭제했다. 기능과 토큰 설정을 함께 반영한 PR은 #5029다.
