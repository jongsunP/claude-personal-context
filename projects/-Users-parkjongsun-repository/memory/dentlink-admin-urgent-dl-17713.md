---
name: 관리자 Urgent 예상출고일 조회 범위
description: DL-17713의 FE 상한, BE 조회 계약, 세션 작업 위치
type: project
---

# Dentlink 관리자 Urgent 조회 조건 · DL-17713

## 2026-12-03 Draft PR 및 CodeRabbit 리뷰 요청

- [CodeRabbit 리뷰 결과](https://github.com/Innvoaid/dentlink-client/pull/5002#issuecomment-7366369294)에서 현재 커밋의 수정 지적과 미해결 스레드는 0건이었다. 추가 코드 수정 없이 Draft로 대기한다. 병합 전 실제 서버 데이터에서 이틀 뒤 마지막 시각 포함과 사흘 뒤 0시 제외를 확인하는 QA가 남았다.
- Frankie 담당 하위 카드 DL-17713을 `Ready for Deploy`로 변경했다. 본문에 예상출고일 범위를 명시하고 [댓글 45459](https://innovaid.atlassian.net/browse/DL-17713?focusedCommentId=45459)에 모의 주문 검증 결과와 Draft PR을 기록했다.
- [웹 PR #5002](https://github.com/Innvoaid/dentlink-client/pull/5002)를 `feat/DL-17713` → `master`로 열었다. GitHub Draft 상태, `DRAFT` 라벨, `[WIP] ` 제목 접두사, head `3d5fe3726`와 관리자 웹 5개 파일을 확인했다.
- 기존 웹 E2E는 관리자 주문 화면과 해당 조회 API에 의존하지 않아 영향 없음으로 기록하고 PR 가드를 통과했다. 앞선 모의 API 기반 웹 검증 결과를 PR 본문에 포함했다.
- 자동 리뷰가 생략되는 Draft에서 [CodeRabbit 수동 리뷰 요청](https://github.com/Innvoaid/dentlink-client/pull/5002#issuecomment-7366367807)을 남겼다. [봇 응답](https://github.com/Innvoaid/dentlink-client/pull/5002#issuecomment-7366374281)과 커밋 상태에서 head `3d5fe3726` 리뷰가 시작된 것을 확인했다.

## 2026-12-03 구현·검증·푸시 완료

- 관리자 웹의 주문 목록과 대시보드에서 Urgent 조회와 표시 건수에 같은 예상출고일 상한을 적용했다. 기존 대상에 오늘부터 이틀 뒤인 주문까지 포함한다. Delay, Action Required의 날짜 기준은 유지했다. 난이도는 낮으며 추가 질의나 BE·앱 변경은 필요하지 않다.
- 로컬 관리자 웹을 실행해 헤드리스 Chromium에서 모의 API와 주문 데이터로 서울 월말·연말 및 뉴욕 서머타임 시작·종료 4건을 검증했다. 대시보드에서 목록 이동, 주문 포함·제외, 건수 일치, Urgent 해제·재선택, Delay 전환과 Action Required 조회 날짜가 통과했다. 실제 서버 데이터 통합 QA와 배포는 별도다.
- 웹 3종 타입 검사, lint, Admin DLOS 검사, 공유 패키지 테스트 169개 통과. 새 워크트리의 로컬 커버리지 비교 기준을 원본 커밋에서 생성해 정상 pre-push 훅에서 변화 없음을 확인했다.
- 전용 워크트리의 `feat/DL-17713`과 원격 브랜치가 [3d5fe3726](https://github.com/Innvoaid/dentlink-client/commit/3d5fe3726b9b0f6db678eaf9cf4772ce5cd9e35c)로 일치하고 작업 트리가 깨끗하다. 요청한 푸시까지 완료했으며 PR·배포는 진행하지 않았다.

- 실시간 재검증에서 11월 30일 기준 예상출고일이 12월 2일인 주문까지 포함되고 12월 3일부터 제외되는 것을 확인했다. 모의 주문 5건에서 Urgent 선택·해제·재선택 시 3건 → 5건 → 3건이었다. 브리핑 후 사용자 요청으로 대기한다. 다음 단계는 PR 생성·리뷰와 실제 환경 확인이다.

## 2026-12-03 조사 결과

- [상위 DL-17707의 최종 댓글](https://innovaid.atlassian.net/browse/DL-17707?focusedCommentId=45445)은 관리자 주문 목록에서 기공소 예상출고일이 오늘부터 이틀 뒤인 날까지 포함되도록 요청한다. 이미 지난 날짜도 유지한다. 나머지 세 댓글은 운영 확인·담당자 배정이며, [Frankie 담당 하위 카드](https://innovaid.atlassian.net/browse/DL-17713)는 본문과 댓글이 비어 있다.
- 관리자 화면의 예상 출고일은 `progressEndDate`, 희망 배송일은 `officeDeliveryRequestAt`이다. FE는 현지 자정에 24시간을 더해 ISO 시각을 만들고, Urgent 버튼·활성 판정·대시보드 바로가기와 Delay가 이 값을 공유한다. 주문 목록은 `POST /admin/orders/search` 본문의 `progressEndAt`, 건수는 `GET /admin/orders/issue-count`의 `progressEndDate`를 사용한다.
- [BE 목록 조건](https://github.com/Innvoaid/dentlink-backend/blob/33de7dc96869632b2fe731725598fc2dfb74bc4d/src/main/java/com/innovaid/dentlink/order/adapter/out/persistence/OrderRepositoryImpl.java#L1126-L1147)과 [Urgent 집계](https://github.com/Innvoaid/dentlink-backend/blob/33de7dc96869632b2fe731725598fc2dfb74bc4d/src/main/java/com/innovaid/dentlink/order/adapter/out/persistence/OrderRepositoryImpl.java#L719-L734)는 예상출고일이 있고 상한보다 이른 주문을 대상으로 한다. 날짜 조건에 연결된 상태는 `NEW`, `IN_PROGRESS`, `PENDING_ORDER`, `OFFICE_APPROVAL_PENDING`이다. 집계 서비스는 `progressEndDate`를 Urgent에만 넘긴다.
- 구현 승인 후 관리자 FE에서 Urgent 전용 상한을 현지 달력 기준 오늘 +3일 0시로 계산해 목록·활성 표시·대시보드 진입·건수에 적용한다. Delay와 희망배송일 기준은 유지한다. 11월 30일에는 12월 2일 말까지 포함하고 12월 3일 0시부터 제외한다. 근거는 FE·BE 소스와 월말 날짜 계산이며 실제 API·화면 QA는 후속이다.

## 세션과 작업 위치

- 사무실 Mac 전용 채팅 `01a239a2-3f62-7792-9ddb-1c646ff2056c`. 조회 당시 FE `origin/master`는 `023057ab6109e54d263079a6c64c139407f02a6b`, BE `master`는 `33de7dc96869632b2fe731725598fc2dfb74bc4d`이다. 제품 코드·Jira·PR·배포 변경 없이 조사했다.
- 전용 워크트리는 `/Users/parkjongsun/Repository/dentlink-dl-17713/dentlink-client`이다. 최초 조사 시 detached HEAD였다. 메인 워크트리의 ignored env 6개를 상속했다. 12/3 채팅에 저장된 경로와 실제 Git 워크트리의 일치를 확인했다.
