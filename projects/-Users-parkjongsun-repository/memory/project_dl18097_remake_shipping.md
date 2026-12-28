---
name: 기공소 웹 리메이크 주문 배송 정보 DL-18097
description: 디자인 진행 중 출고 예정일이 배송 조회로 전환되는 조건과 상용 영향 조사
type: project
---

# 기공소 웹·앱 리메이크 주문 배송 정보 · DL-18097 / DL-18099

## 2026-12-24 Jira 개발 기록 반영

- [웹 DL-18097](https://innovaid.atlassian.net/browse/DL-18097?focusedCommentId=45961)과 [앱 DL-18099](https://innovaid.atlassian.net/browse/DL-18099?focusedCommentId=45962)에 개발 이력을 한 건씩 기록하고 Ready for Deploy로 변경했다. 제목과 설명에도 출고 예정일 유지, 현재 회차 PVS 픽업일, 회차와 무관한 배송 조회 및 유지할 동작을 반영하고 저장값을 확인했다.
- 상위 DL-18096과 두 PR은 변경하지 않았다. 병합은 사용자가 직접 진행한다.

## 2026-12-24 픽업 버튼 복원 후 CodeRabbit 재확인

- 푸시 15분 후 [웹 #5126](https://github.com/Innvoaid/dentlink-client/pull/5126#issuecomment-8019120318)은 `ec7c25cdd`까지 Review completed, 수정 요청 없음. 봇이 언급한 이전 회차 픽업 조회는 의도된 동작이며 두 PR 본문에 이미 명시돼 있다. 웹 자동 요약의 제작 중 조회 설명은 부정확하다. 제작 중 선발급 조회는 유지한다.
- [앱 #90](https://github.com/Innvoaid/dentlink-lab-app/pull/90) `4520e51`은 add-labels만 실행돼 직접 검토했다. 두 PR 모두 사람 승인·미해결 스레드 없음. 웹 봇이 생략한 ESLint를 포함해 변경 파일 린트와 웹 36건·앱 33건 통과. 앱 모의 렌더링에서 두 상태의 지연 응답, 복수 픽업 상세·FedEx, 이전 배송, 픽업 없는 회차 전환 및 선발급 조회도 통과했다. 추가 수정·강제 리뷰·병합·배포 없이 팀 리뷰 대기.

## 2026-12-24 리메이크 PVS 픽업일 옆 배송 조회 버튼 복원

- 사용자 요청으로 웹 [#5126](https://github.com/Innvoaid/dentlink-client/pull/5126) `ec7c25cdd` → `release/v1.98.0`, 앱 [#90](https://github.com/Innvoaid/dentlink-lab-app/pull/90) `4520e51` → `release/v1.1.2`에 버튼 숨김만 되돌려 푸시했다. PR 본문·원격 커밋·병합 가능 상태를 확인했다. 확인 시 웹 CodeRabbit 자동 요약은 이전 숨김 설명이 남아 있었다.
- 픽업일은 현재 회차 기준이다. 일정을 펼치면 기존대로 회차에 관계없이 배송 중·완료된 픽업 운송장별로 조회할 수 있다. 디자인 진행 중·제작 대기 중 출고 예정일, 제작 중 선발급 조회, 이전 배송 조회, 서버 API는 유지했다.
- 웹 200건·앱 304건 통과. 두 제품 각각 모의 입력 7,700개에서 748개는 해당 버튼만 복원됐고 6,952개는 비교한 동작이 같았다. 단일·복수 운송장 연결도 확인했다. 웹 푸시 검사에 기존 린트 경고가 있었고 앱 전체 타입 검사는 이전과 동일한 오류 22건이 남았다. 실주문·실기기·운송사 연동 QA와 병합·배포는 하지 않았다.

## 2026-12-24 재확인 · 배송 전체 이력과 픽업 바로가기 구분

- [제보](https://innovaidhq.slack.com/archives/C04T5SU6A2U/p1798076696500919)는 디자인 진행 중 상단 요약의 출고 예정일이다. [기존 디자인 합의](https://www.figma.com/file/ym8uOJWIJevDHW3D2FhNNt#2036459272)는 상단 조회 노출 시 최근 배송을 열자는 내용이다. [중복 PVS 댓글](https://www.figma.com/file/ym8uOJWIJevDHW3D2FhNNt#2034634829)은 최신 한 건만 표시하는 방안을 재고한 기록이다. 회차별 픽업 운송장 선별이나 리메이크 바로가기 숨김이 기존 필수 요건이라는 근거는 없다.
- [서버 조회](https://github.com/Innvoaid/dentlink-backend/blob/a6c14b227a595ac30d4d90179f64dcdd73a8a570/src/main/java/com/innovaid/dentlink/shipment/adapter/out/persistence/ShipmentRepositoryImpl.java#L182-L203)는 주문 번호 기준으로 삭제되지 않은 배송을 회차와 무관하게 읽는다. 현재 회차 운송장 한 건만 연결해야 한다고 전제해 API 보완이나 우회가 필요하다고 안내한 것은 잘못이다. 일정 표시와 주문 전체 추적은 기존 API로 충족한다.
- 웹 #5126·앱 #90 각 부모와 PR 커밋에 동일 모의 입력 8종을 비교했다. 사용자가 별도 지시한 리메이크 픽업 바로가기 숨김은 한 건이어도 적용된다. 모의 입력에서 조회 가능한 운송장 집합은 같고, 픽업을 열려면 이력을 펼쳐야 한다. 날짜가 등록된 디자인·제작 대기에는 상단 출고도 이력으로 이동했다. 실제 주문은 미확인. 이번 재점검으로 제품·PR 변경 없음.

## 2026-12-24 CodeRabbit 및 픽업일 확인

- [웹 #5126 리뷰](https://github.com/Innvoaid/dentlink-client/pull/5126#issuecomment-8019120318)는 최신 `90e4d4d62`까지 완료, 수정 요청·스레드 없음. [앱 #90](https://github.com/Innvoaid/dentlink-lab-app/pull/90) `717c1ab`에는 CodeRabbit 상태·리뷰·댓글이 없어 직접 검토했다. 두 PR의 피드백은 종료 시 재확인해 동일했고 사람 승인 기록도 없다. 강제 리뷰 요청이나 제품 변경·병합·배포 없음.
- 웹 요약의 픽업일 잔존 우려는 백엔드 main `a6c14b227` 소스로 대조했다. [주문과 회차로 연결](https://github.com/Innvoaid/dentlink-backend/blob/a6c14b227a595ac30d4d90179f64dcdd73a8a570/src/main/java/com/innovaid/dentlink/order/adapter/out/persistence/OrderEntity.java#L206-L211)하고 해당 이력의 픽업일 또는 null을 읽는다(같은 파일 375, 461행). [회차 변경](https://github.com/Innvoaid/dentlink-backend/blob/a6c14b227a595ac30d4d90179f64dcdd73a8a570/src/main/java/com/innovaid/dentlink/order/domain/Order.java#L1618-L1628)에서도 새 이력의 값을 대입한다. 별도 FE 보정 근거 없음. 실환경 응답은 미확인.
- 웹·앱 동일 모의 입력 105개(7단계 × 픽업일 조건 5개 × 운송장 조합 3개), 웹 Jest 200건·앱 304건, 변경 파일 ESLint 통과. 웹 봇은 의존성 문제로 ESLint를 생략하고 기존 `.coderabbit.yml`의 `reviews.guidelines`를 무시했다. 공유 설정은 건드리지 않았다.

## 2026-12-24 기공소 웹·앱 릴리즈 PR 생성 완료

- 사용자가 제보와 추가 수정 범위가 완료됐으면 커밋·푸시·릴리즈 PR 생성을 승인했다. 각 제품에서 배송 정보 표시 수정 한 커밋으로 묶었다. [웹 #5126](https://github.com/Innvoaid/dentlink-client/pull/5126) `feat/DL-18097@90e4d4d62` → `release/v1.98.0@2749c6b64` (OrderDelivery.tsx, OrderDelivery.test.tsx). [앱 #90](https://github.com/Innvoaid/dentlink-lab-app/pull/90) `feat/DL-18099@717c1ab` → `release/v1.1.2@c27e976` (orderDetailDelivery.ts). 앱 자동 제목 적용 후에도 대상 유지. 두 PR OPEN, Ready for review, MERGEABLE. 원격과 로컬 HEAD 일치, 작업본 clean, 변경 파일·이슈 링크 확인.
- 디자인 진행 중·제작 대기 중 등록된 출고 예정일 보호, 전체 실물 리메이크의 현재 회차 PVS 픽업일 유지와 이력에서만 픽업 운송장 조회. 예정일 미정, 일반 주문, 제작 중 선발급, 출고 후 상단 조회 유지. 아래 웹 200·앱 304건과 모의 비교에 더해 웹 세 서비스 타입 검사 및 푸시 훅 통과(기존 린트 경고). 첫 웹 푸시는 로컬 기준 파일 부재로 중단되어 공통 코드가 분기점과 동일한지 확인하고 pnpm coverage:baseline 후 재시도했다. 공통 테스트 333건 통과 및 커버리지 변화 없음. 웹 E2E 가드 NO_IMPACT. 앱 타입 진단은 기존 22건과 동일하다.
- 미실행 범위는 실제 브라우저·기기·연동 주문·운송사·실데이터 E2E다. 이번 요청은 PR까지로 Jira·Slack 수정, 병합·배포, 리뷰 대기·모니터링은 하지 않았다. 다음 지시 시 두 PR 기준으로 이어간다.

## 2026-12-24 리메이크 PVS 픽업일 옆 배송 조회 숨김 · 웹·앱 로컬 반영 완료

- 사용자가 아래 제안을 승인했다. 웹 DL-18097 `OrderDelivery.tsx`와 앱 DL-18099 `orderDetailDelivery.ts`에서 기존 실물 리메이크 판정으로 픽업일 옆 조회만 제외했다. 현재 회차 날짜·달력 유지. 현재·과거 픽업 운송장은 이전 배송 조회에서 연다. 일반 주문 픽업 바로가기, 제작 중 선발급, 상단 출고 조회와 배송 이력 선택은 그대로다. 백엔드·API·네이티브 변경 없음.
- 웹 `OrderDelivery.test.tsx`에 리메이크 표시값만 있는 경우와 회차만 있는 경우, 늦게 받은 운송장, 두 픽업 이력 ID 클릭을 반영했다. 수정 전 두 건 실패를 확인했고, 접힌 이력의 대체 문구와 구분하도록 픽업 행 안의 버튼을 검사했다. 웹 관련 Jest 200건·앱 주문 상세 304건, 변경 파일 ESLint·Prettier·diff와 웹 타입 검사 통과. 앱 전체 타입 진단은 기존 22건과 동일했다.
- 이번 버튼 수정 직전 소스와 최종본의 모의 7,700개 조합을 두 제품에서 비교했다. 748개에서 바로가기만 사라졌고 모두 이전 배송 조회로 같은 상세 ID·외부 URL을 열 수 있었다. 나머지 6,952개는 확인 항목 동일. 앱 React 모의 렌더로 일반·리메이크 전환, 이력, 선발급·출고, 딥링크와 클릭 이벤트를 확인했다. 실기기·실주문·실제 운송사 연동은 미확인. 제품은 두 기존 브랜치에 미커밋, PR·배포·Jira 변경 없음.

## 2026-12-24 PVS 픽업일 추가 수정 · 웹 DL-18097 / 기공소앱 DL-18099

- **픽업일 옆 버튼 관련 정정 및 미적용 제안.** 웹·앱 HEAD, 출고 수정 직후, PVS 수정본을 같은 모의 운송장으로 비교했다. 원주문에 픽업일이 있으면 수정 전에도 전 회차 조회 버튼이 있었지만 현재 회차 날짜 옆에 배치되는 점은 바뀐다. 원주문에 픽업이 없고 리메이크 1·2회차에 픽업이 있으면 2회차 일정에 1회차 버튼이 새로 생길 수 있다. 이번 운송장이 아직 없으면 이전 것만 뜨기도 한다. 기공소용 배송 추적 목록·상세, 주문 이력과 최신 배송 응답에 회차와 운송장을 직접 연결하는 값이 없다. 실물 리메이크에서는 픽업 행의 바로가기만 빼고 기존 이전 배송 조회에서 모두 여는 대안을 메모리에서만 비교했다. 7,700개 중 748개에 바로가기만 사라지고 나머지 검사 항목 동일. 사용자가 결정하기 전 미적용, 실주문 발생 미확인.
- 사용자 요청으로 위 두 로컬 작업본에 추가 반영했다. 웹 `OrderDelivery.tsx`·`OrderDelivery.test.tsx`, 앱 `orderDetailDelivery.ts`에만 변경이 있다. 백엔드·API·제품 커밋·푸시·PR·배포·Jira 변경 없음.
- 실물 리메이크 배송 일정·달력은 검토 중 이후에도 `remakePickUpAt`을 우선하고, 없으면 현재 `remakeCount`와 일치하는 이력의 `pickUpAt`만 사용한다. 이번 픽업이 없으면 원주문·이전 회차 날짜와 픽업일 옆 버튼을 표시하지 않는다. 웹의 시간대 안내도 맞췄다. 원주문 정보, 회차별 이력, 희망일, 앞서 고친 출고 예정일과 상단 조회 판단은 그대로다.
- 기존 조회 정책을 유지했다. 픽업일이 있는 펼친 일정에서 배송 중(IN_TRANSIT)·완료(DELIVERED) 픽업 운송장별 버튼이 표시된다. 목록에 회차 식별자가 없어 이전 회차 운송장이 함께 보일 수 있다. 날짜로 추정하지 않았다. 픽업일이 없어도 기존 이전 배송 조회에서 운송장을 연다. 디지털·취소·보류는 기존 조회 제외.
- 수정 전 웹 회귀 검사 2건 실패 후 수정본 통과. 웹 Jest 200건·앱 304건, 양쪽 변경 파일 ESLint·Prettier·diff, 웹 타입 검사 통과. 앱 전체 타입 진단 22건은 HEAD와 동일하다. PVS 수정 직전 대비 모의 7,700개 조합(11상태 × 배송 20 × 주문 35)으로 웹·앱 날짜, 버튼 대상, 이력, 상단 조회, 편집을 대조했다. 픽업일 자체와 그에 따른 인라인 버튼 외 검사 항목은 동일했다. 별도 출고 일정 검사 3,003개는 기존 코드 입력 픽업일을 기대값으로 맞춰 재검증했다. 앱 React 모의 렌더에서 실제 배송 섹션·이력 컴포넌트의 늦은 응답, 회차 변경, 상세 ID·FedEx URL 분기, 이벤트, 딥링크, 예정일 미정 이력을 확인했다. 실주문·실기기·운송사 연결·실제 배포 환경 동작은 미확인. 다음 지시 전 제품은 미커밋 상태로 유지한다.

## 2026-12-24 기공소 웹·앱 로컬 수정 완료

- 사용자 지시로 기존 API만 사용해 실물 리메이크 디자인 진행 중·제작 대기 중 표시를 수정했다. [웹 DL-18097](https://innovaid.atlassian.net/browse/DL-18097) `~/Repository/worktrees/dentlink-client-dl-18097`의 `feat/DL-18097@867da7245`에서 OrderDelivery.tsx, OrderDelivery.test.tsx 수정. 기존 웹 카드 유지. 앱 전용 카드가 없어 같은 상위의 [기공소앱 DL-18099](https://innovaid.atlassian.net/browse/DL-18099)를 생성하고 Frankie 담당 확인. 새 `~/Repository/worktrees/dentlink-lab-app-dl-18099`의 `feat/DL-18099@976ac31`(origin/main, 로컬 env 1개 상속 확인)에서 src/configs/utils/orderDetailDelivery.ts만 수정했다. 두 제품 모두 미커밋, 원격 푸시·PR·배포 없음. Jira 상태·댓글 변경 없음.
- **최종 조건.** 실물 리메이크 IN_PROGRESS + DESIGN 또는 READY_FOR_FABRICATION에 기존 일정의 progressEndDate 또는 estimatedShipmentDate가 있을 때만 승인 대기와 같은 방식으로 이전 출고 실적·운송장이 요약·달력의 일정을 가리지 않게 했다. 이전 배송 조회로 운송장 접근 유지. 두 상태 전체에 적용하던 첫 시도에서는 예정일이 없고 과거 운송장·원주문 PVS가 있으면 기존 조회 대신 원주문 픽업일이 요약에 새로 나타나는 문제가 있었다. 예정일이 없는 경우 기존 표시를 그대로 유지하도록 제한했다. 기존 PVS 날짜 선택·제작 중 선발급·출고 후 최근 배송 정책·컴포넌트·문구·통신·네이티브 기능은 변경하지 않았다.
- **검증.** 웹 회귀 검사에서 수정 전 두 상태 실패, 첫 시도 미정·PVS 두 건 실패 후 최종 통과. 웹 Lab Jest 14묶음 198건, 앱 주문 상세 Jest 20묶음 304건 통과. 양쪽 변경 파일 ESLint·Prettier·diff 검사 통과(Prettier 기존 설정 경고). 새 웹 작업본은 next typegen으로 이미지 타입 생성 후 Lab 타입 검사 통과. 앱 전체 타입 검사는 기존 오류 22건이 남으며 같은 의존성으로 HEAD와 작업본의 진단 파일·위치·메시지 일치, 변경 파일 오류 없음. 앱 지침에 따라 테스트 파일 변경 없이 검증했다.
- **영향 대조.** 웹·앱 각각 HEAD와 작업본의 TSX·계산 로직에 동일한 모의 입력 3,003개(상태 11 × 배송 13 × 주문 21)를 적용했다. 상태 전환과 예외를 고려한 조합으로 실제 발생 건수와 구분한다. 대상 밖 2,691개 표시·클릭·이력·픽업·달력·편집 결과 불변. 대상 312개는 승인 대기와 같은 표시이며, 웹·앱 간 결과 일치. 별도 확인한 두 상태의 앱 React 모의 렌더에서 펼친 채로 응답이 도착해도 날짜 유지, 이력 ID 41, 제작 중 선발급 ID 42, 출고 후 실제 날짜 표시 확인. 권한·딥링크·FedEx 이력 핸들러 확인. 기존 화면의 판단 조건만 변경해 실제 브라우저·iOS/Android·실주문·운송사 조회는 진행하지 않았다. 기존 PVS 원주문 픽업일·비정상 API 응답 방어는 별도 이슈이며 미수정이다.
- **다음.** 추가 지시 전 현재 로컬 작업본을 유지한다. 제품 커밋·푸시·PR 준비 및 배포는 별도 승인 범위다.

## 2026-12-24 재검토 결론 · 기존 API로 FE 처리 가능

- **DL-18097의 핵심은 출고 예정일 표시다.** 기공소 웹·앱에서 같은 실물 리메이크 디자인 진행 중 주문 응답을 고정했다. 추적 목록 미도착·빈 목록·픽업만 있으면 ‘출고 예정일 4일 남음 2026/12/28’, 발급 출고 1건을 넣으면 ‘배송 조회’, 다시 빼면 같은 날짜가 복원됐다. 달력에는 계속 12/28이 남았다. 실제 STG 응답·운송장 귀속은 확인하지 않았다. 상용과 STG 웹의 최신 성공 배포는 동일한 분기를 사용한다.
- **기존 API로 충분하다.** 주문 status·detailStatus·isRemake/remakeCount·deliverySchedule(progressEndDate 또는 estimatedShipmentDate)로 요약을 결정할 수 있다. 종전 QA는 검토 중·승인 대기만 처리했다. 디자인 진행 중은 제보에서 예정일 유지 요청이 명확하다. 제작 대기 중도 모의 재현되어 같은 처리 권장, 추가 제안으로 구분한다. 제작 중 선발급·출고 후 조회는 기존대로 둔다.
- **앞선 판단 정정.** [12월 7일 결정](dentlink-lab-order-detail-dl-17717.md#2026-12-07--최신-출고-운송장-선택-확정)과 [개발 가이드](dentlink-lab-order-detail-development-guide.md)에서 상단 조회 대상은 주문의 최근 발급 출고 1건으로 합의했다. [웹 회귀 테스트](https://github.com/Innvoaid/dentlink-client/blob/1deff5d840d63ca085a4dad71b08c36d35b4f6bb/lab/src/components/OrderDetail/OrderDelivery.test.tsx#L852-L876)도 이를 명시한다. 이번 회차의 운송장만 열도록 제한하는 별도 요구를 잘못 전제해 BE 변경과 제작 중 링크 이동을 권했다. 두 권고를 철회한다. PVS 날짜와 잘못된 응답 방어는 별도 검토 사항이다. 제품·Jira·Slack 변경 없음.

## 2026-12-24 웹·앱 추가 조사 · 구현 전

- **범위와 근거.** 사용자가 디자인 진행 중 외의 상태와 부작용까지 요청했다. 위임 당시의 웹 단독 제안은 아래 조사로 보완한다. 웹 [배포본](https://github.com/Innvoaid/dentlink-client/blob/1deff5d840d63ca085a4dad71b08c36d35b4f6bb/lab/src/components/OrderDetail/OrderDelivery.tsx#L68-L110)과 기공소앱 [상태 계산](https://github.com/Innvoaid/dentlink-lab-app/blob/976ac318a4f6892befb9dc12042c80ebe38a481c/src/configs/utils/orderDetailDelivery.ts#L180-L229)·[배송 섹션](https://github.com/Innvoaid/dentlink-lab-app/blob/976ac318a4f6892befb9dc12042c80ebe38a481c/src/features/orderDetail/sections/OrderDetailDeliverySection.tsx#L175-L210)을 대조했다. 앱 main·release/v1.1.1은 976ac31, release/v1.1.2@c27e976도 해당 로직 동일. 웹 개편 #5055 이후 #5084가 승인 대기, #5107이 검토 중만 예외로 추가했다. 디자인·제작 대기는 처음부터 누락돼 있었다.
- **검증.** 실제 TSX의 상태·출력·이벤트 경로를 메모리에서 실행했다. React·조회·날짜 포맷·하위 컴포넌트 등은 모의 처리했다. 표시 상태 10종과 진행 중 세부 상태 누락 × 배송 목록 13종 × 주문 조건 13종으로 같은 1,859개 조합을 양쪽에 적용했다. 요약·조회 ID·이전 배송·픽업 링크·달력 날짜·편집 노출 결과가 일치했다. 경계값과 실제로 성립하지 않을 조합을 포함한 비교다. 별도로 권한, 앱 딥링크, FedEx 이력 핸들러, 잘못된 응답을 확인했다. 실주문·운송사·브라우저·기기 미실행, 앱·서버 실배포 버전 미확인.
- **우선 조치 제안.** 실물 리메이크의 디자인 진행 중과 제작 대기 중에 종전 출고 건만 늦게 들어와도 양쪽 모두 예정일·일수가 배송 조회로 바뀌고 예전 ID가 열린다. 미정이면 희망일도 가린다. 두 상태만 승인 대기와 같이 현재 일정 유지·발급 건 이력 처리하는 것이 우선이다. [기공소 출고 등록 목록](https://github.com/Innvoaid/dentlink-backend/blob/a6c14b227a595ac30d4d90179f64dcdd73a8a570/src/main/java/com/innovaid/dentlink/order/adapter/out/persistence/OrderRepositoryImpl.java#L1833-L1855)은 제작 중만 조회한다. 검토 중·승인 대기 요약은 보호되고 보류·취소·디지털은 운송장이 요약을 덮지 않는다. 임시 주문서에 과거 건을 강제하면 조회가 뜨지만 리메이크 임시 저장은 기존 상태에서 detailStatus만 REMAKE_DRAFT로 바뀌므로 일반 임시 주문서 발생 근거는 없다.
- **별도 정책을 가정한 검토(이번 제보에 불필요).** 제작 중(세부 상태 누락 포함)은 이전 건만 있으면 그 ID가 요약에 뜬다. 이번 선발급이 앞에 오면 정상 조회된다. 진행 중 전체를 차단하면 선발급을 잃는다. 출고 완료·완료도 현재 운송장 없이 이전 건만 오면 현재 날짜 옆에서 과거 ID가 열린다. [목록 API](https://github.com/Innvoaid/dentlink-backend/blob/a6c14b227a595ac30d4d90179f64dcdd73a8a570/src/main/java/com/innovaid/dentlink/shipment/application/service/tracking/GetShipmentTrackingService.java#L65-L82)는 주문별 전 회차 중 운송장 번호가 있는 건을 조회한다. [응답](https://github.com/Innvoaid/dentlink-backend/blob/a6c14b227a595ac30d4d90179f64dcdd73a8a570/src/main/java/com/innovaid/dentlink/shipment/adapter/in/web/dto/v2/ShipmentTrackingListDto.java#L12-L33)에 회차가 없다. 묶음 배송도 요청한 주문의 배송 상세 기준 회차 또는 이번 회차 여부가 필요하다. 날짜·ID 순서·운송 상태만으로 구분하지 않는다.
- **PVS.** 검토 중 외에는 [원주문 픽업일](https://github.com/Innvoaid/dentlink-backend/blob/a6c14b227a595ac30d4d90179f64dcdd73a8a570/src/main/java/com/innovaid/dentlink/order/adapter/in/web/dto/order/OrderAdditionalDto.java#L22-L25)을 사용한다. 원주문 11/05, 이번 회차 12/21이면 검토 중 12/21에서 승인 대기 등 일정·달력 11/05로 바뀐다. 이번 픽업만 있으면 누락되며, 펼친 픽업 행에는 이전·현재 조회가 같이 나올 수 있다. 날짜는 remakePickUpAt 또는 일치하는 remakeHistories[].pickUpAt을 사용하고 이번 회차 픽업이 없으면 원주문으로 대체하지 않는 방안을 권장한다. 링크는 회차 식별과 함께 검토한다.
- **조건부 위험.** 주문 공통 deliveredAt 또는 shippingStatus가 과거 완료로 남았다고 가정하면 보류·취소를 포함해 배송 완료로 잘못 판단할 수 있다. 제작 중에는 예정일 편집과 달력 마커가 사라진다. 실제 잔존은 미확인이다. 서버 main의 일정·출고일은 회차를 반영하므로 무조건 과거 값으로 보지 않는다. 양쪽 모두 추적 목록에 null 원소, 배열 이외의 값, 숫자 운송장 번호를 넣으면 렌더 중 예외가 발생했다. 실발생 증거 없음. 조회 경계에서 오류로 처리하는 보강 권장.
- **상태.** 읽기 전용 검토까지 완료. 웹·앱·서버·Jira·Slack 변경 없음. 구현 범위와 사용자 지시 대기. 웹 DL-18097만 작업 카드가 확인됐다. 앱·서버 후속은 별도 확인한다.

## 2026-12-24 읽기 전용 조사 완료 · 구현 승인 대기

- **상용에서도 같은 조건이면 발생 가능.** 기공소 웹 GitHub Actions 최신 성공 배포는 [상용 12/21 `1deff5d84`](https://github.com/Innvoaid/dentlink-client/actions/runs/50765839557)와 [STG 12/23 `1cfb5d411`](https://github.com/Innvoaid/dentlink-client/actions/runs/51289756850). 두 실행의 ECS 배포 단계 성공을 확인했다. 두 커밋과 `feat/DL-18097@867da7245`의 `lab/src` 및 배송 모델 트리가 각각 일치한다. 상용 주문 접근·실재현은 하지 않았고 STG 제보 주문의 실제 응답과 운송장 회차는 미확인이다.
- **원인.** 주문과 [배송 추적 목록](https://github.com/Innvoaid/dentlink-client/blob/1deff5d840d63ca085a4dad71b08c36d35b4f6bb/lab/src/services/shipment/shipping.query.ts#L122-L134)은 따로 조회한다. [기존 예외](https://github.com/Innvoaid/dentlink-client/blob/1deff5d840d63ca085a4dad71b08c36d35b4f6bb/lab/src/components/OrderDetail/OrderDelivery.tsx#L68-L82)는 실물 리메이크 검토 중(희망 배송일)과 승인 대기(출고 예정일)만 포함한다. 디자인 진행 중(`IN_PROGRESS` + `DESIGN`)에는 회차 필드가 없는 목록에서 [발급된 첫 출고 건](https://github.com/Innvoaid/dentlink-client/blob/1deff5d840d63ca085a4dad71b08c36d35b4f6bb/lab/src/components/OrderDetail/OrderDelivery.tsx#L240-L257)을 요약에 쓰고 이력에서 뺀다. 목록이 나중에 오면 출고 전 요약 날짜·일수가 사라진다. 이 분기에 3초 타이머는 없다.
- **확인.** 각 배포 SHA의 OrderDelivery를 메모리에서 변환해 React·날짜 등 의존성을 모의 처리하고 9가지 입력씩 비교했다. 2회차 디자인 진행 중에 과거 배송 완료 출고 1건을 추가하면 ‘출고 예정일 4일 남음 2026/12/28’ → ‘배송 조회’, 클릭 시 그 운송장 ID가 전달됐다. 펼친 일정에는 예정일이 남았다. 픽업만 있거나 운송장 생성 중이면 예정일 유지. 검토 중·승인 대기는 과거 건을 이력에 유지한다. 제작 중 선발급 및 출고 후에는 최신 건을 조회한다. 브라우저·실서버 검증은 하지 않았다.
- **수정 제안(난이도 낮음).** 웹 OrderDelivery의 `beforeRemakeShipment`에 실물 리메이크 디자인 진행 중만 추가해 예정일·일수와 일정·달력을 유지하고 운송장은 이전 배송 조회로 보낸다. 일정이 없을 때는 승인 대기의 기존 처리 유지. 회차를 날짜로 추정하지 않는다. OrderDelivery.test.tsx에서 지연 응답 전후·이력 클릭·제작 중 선발급을 구분한다. 제작 대기·제작 중·출고 후 조건은 임의로 바꾸지 않는다. [기공소앱 main 976ac31](https://github.com/Innvoaid/dentlink-lab-app/blob/976ac318a4f6892befb9dc12042c80ebe38a481c/src/configs/utils/orderDetailDelivery.ts#L181-L187)도 같은 조건이라 가능성만 확인했다. 앱 배포·재현은 미확인이다.
- **재개.** 담당 하위 DL-18097의 웹 구현 지시 대기. 제품 작업본 clean, Jira·Slack·제품 코드·PR·배포 변경 없음.

## 2026-12-24 메인 인계

- [작업 DL-18097](https://innovaid.atlassian.net/browse/DL-18097) · [상위 DL-18096](https://innovaid.atlassian.net/browse/DL-18096) · [슬랙 제보와 영상](https://innovaidhq.slack.com/archives/C04T5SU6A2U/p1798076696500919). 자동 생성된 하위 카드 담당자를 사용자가 Frankie로 변경한 뒤 Jira에서 확인했다. 상위는 근거로만 유지한다.
- 작업 폴더 세션 `01a2a5dd-e2db-7e02-b33a-01037d9d17c7` · `~/Repository/worktrees/dentlink-client-dl-18097` · `feat/DL-18097` · `origin/master@867da7245`. 처음 사용한 상위 번호를 동일 작업본에서 하위 번호로 정정했다. 기존 폴더·로컬 브랜치 중복 없음. 등록·HEAD·clean·환경 파일 6개 일치 확인.
- 스테이징 웹 주문 7000004653, 리메이크 2회차 디자인 진행 중. 영상 새로고침 뒤 4.65초에 출고 예정일이 보이고 6.67초에는 배송 조회로 바뀐다. [DL-17936](https://innovaid.atlassian.net/browse/DL-17936)은 승인 대기, [DL-18027](https://innovaid.atlassian.net/browse/DL-18027)은 검토 중 관련 이력이다.
- 조사 시점의 Git 후보는 기공소 상용 태그 prd/lab/v1.97.0@1deff5d84, origin/stage@1cfb5d411이다. 전담 세션에서 실제 배포본·발생 조건을 대조하고 상용 가능성과 실재현을 구분해 보고한다. 수정·배포 승인 전이다.
