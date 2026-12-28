---
name: project-app-parity-20261221
description: 양 앱 주문 상세 네이티브 전환 후 모바일웹 대비 미지원 업무와 웹뷰 사용 검토
metadata:
  type: project
---

## 2026-12-21 양 앱 주문 상세 전환 후 재검토

[기존 2차 회의록](https://app.notion.com/p/innovaid/405ce072e82f80a9a1f7ccd329fa2d3d) 36행(치과 27, 기공소 9)과 [치과 1차](https://app.notion.com/p/innovaid/405ce072e82f8156a03af685077e9a88)·[기공소 1차](https://app.notion.com/p/innovaid/405ce072e82f81258a94efb5735b8086)를 최신 릴리스의 메뉴, 화면, 호출부와 대조했다. 사용자가 양 앱 주문 상세까지 배포된 것으로 가정하도록 요청했다. 설치 앱·운영 배포·권한별 실제 계정은 검증하지 않았다. Notion, Jira, 제품 코드는 변경하지 않았다.

- [웹 1.97.0](https://github.com/Innvoaid/dentlink-client/tree/60fa529d3eb87262e559d5ff3531f3f43e86d4b9) · [치과앱 2.2.7](https://github.com/Innvoaid/dentlink-app/tree/d085483c53a0c0e7b5e79c6e9fc3a000ddf83b6c) · [기공소앱 1.1.1](https://github.com/Innvoaid/dentlink-lab-app/tree/1b5a8763c3caaee7f0cbdc15e420ba929f16346d). 각 저장소 동기화 후 원격 release 커밋을 직접 읽었다. 당시 웹 master와 기공소 기본 체크아웃 1.1.0은 비교 기준에서 제외했다.
- 모바일웹에서 실제 진입 가능한 업무를 우선했다. 앱에 화면이 있어도 일반 메뉴가 없거나 일부 동작만 가능한 경우를 구분했다. PC 전용과 웹에서도 막힌 흐름은 아래에 따로 남겼다. 우선순위 변경이나 개발 착수 지시는 없다.

### 모바일웹 대비 남은 차이

| 기능 | 치과앱 | 기공소앱 |
| --- | --- | --- |
| 출고·픽업 | 픽업 목록·신청, 픽업 라벨과 목록 출력 경로가 없다. | 전체 배송 목록·검색, 배송에서 픽업 상세 열기, QR로 여러 주문을 치과별로 묶어 출고 등록, 라벨 생성·출력과 일괄 출력이 없다. 홈 출고 일정·등록 상태, 주문별 추적, QR 촬영 후 링크톡 사진 전송은 가능하다. |
| 주문 상세·목록 | 상세에서 해당 주문의 개인 크레딧 적용액을 다시 바꾸는 동작이 없다. 주문 작성 중 크레딧 적용과 잔액·이력 조회는 가능하다. | 임시 주문 삭제, 권한별 밀링 의뢰·주문서/QR 출력, ZIP 묶음 다운로드, 목록의 인보이스 엑셀 내보내기가 없다. 여러 파일 선택 다운로드는 가능하다. |
| 결제·증빙 | 미납 필터 조회는 된다. 미납 전용 목록에서 결제하거나 내역을 선택해 Pay Now로 결제하기, Invoice·Receipt·Statement PDF 받기는 안 된다. 크레딧·청구서·결제 내역은 알림·딥링크 중심이며 일반 웹 메뉴와 진입 방식이 다르다. | 일반 기공소 결제수단은 정상 사용 경로가 없어 웹뷰 지원으로 세지 않았다. |
| 계정·소속 | 회원가입, 로그인 후 비밀번호 변경·탈퇴, 개인 전화번호 수정, 초대·수락, 오피스 찾기·등록·온보딩과 웹 서비스 데모가 없다. 일반 비밀번호 찾기는 인증코드부터 새 비밀번호 저장까지 앱에서 된다. | 회원가입·로그인 전 비밀번호 찾기, 로그인 후 비밀번호 변경·탈퇴, 직원 초대·관리, 초대 수락·소속 가입이 없다. 프로필 편집과 기존 소속 전환은 가능하다. |
| 운영·설정 | 오피스 Overview·정보 수정·멤버 관리, Fee Schedule, 스캐너 등록·기본 지정·삭제, 추천인 관리가 없다. 스캐너 초안 수신·재개, 주문에서 기본 스캐너 반영·업로드 플랫폼 선택은 지원한다. | 자체·공유 기공소의 설비 및 자재 관리 목록(구매·검사·공급사 등), 공유 기공소 제품·옵션·가격표·공정 관리 목록은 앱에서 같은 진입을 찾지 못했다. 공유 기공소 주문·생산·QR·재고 탭은 지원한다. |
| 정책 안내 | 웹 약관·개인정보·보증 정책에 대응하는 독립 메뉴는 확인되지 않았다. 결제 정책은 별도 지원한다. | 모바일웹 메뉴의 약관·개인정보처리방침에 대응하는 독립 메뉴는 확인되지 않았다. |

### 남은 웹뷰와 네이티브 전환

- 두 앱 공통으로 Help Center 게시판·검색·글 본문은 웹뷰다. 디자인·플래닝 승인 및 링크톡 등에서 HTML 첨부 또는 URL을 열 때도 해당 뷰어만 웹뷰다. 이미지·영상·PDF·STL/PLY는 별도 뷰어다. 외부 브라우저로 여는 배송사 링크는 제외했다.
- 치과는 소유자·결제 담당자의 결제수단 관리, 카드 등록과 Eximbay 인증이 웹뷰다. 주문 옵션·상세의 Billing Policy는 앱에 포함한 국가별 HTML을 웹뷰로 표시한다. 기공소는 PaymentMethodScreen의 권한값이 false이고 최종적으로 null을 반환한다. Eximbay와 Billing Policy는 화면 등록만 있고 정상 진입을 찾지 못했다.
- [치과 주문 상세](https://github.com/Innvoaid/dentlink-app/blob/d085483c53a0c0e7b5e79c6e9fc3a000ddf83b6c/src/features/orderDetail/screens/OrderDetailScreen.tsx)와 [기공소 주문 상세](https://github.com/Innvoaid/dentlink-lab-app/blob/1b5a8763c3caaee7f0cbdc15e420ba929f16346d/src/features/orderDetail/screens/OrderDetailScreen.tsx)는 네이티브다. 두 앱 모두 알림 이력·설정도 지원한다. 치과는 조건부 Edit·Review Order·틀니 다음 단계, 일반 임시 주문 목록에서 삭제도 가능하다.
- [기공소앱 검색 조건](https://github.com/Innvoaid/dentlink-lab-app/blob/1b5a8763c3caaee7f0cbdc15e420ba929f16346d/src/features/orderList/tabs/OrderListTabScreen.tsx#L142)과 [웹](https://github.com/Innvoaid/dentlink-client/blob/60fa529d3eb87262e559d5ff3531f3f43e86d4b9/lab/src/components/Order/OrderList/orderList.config.ts#L378)은 주문번호·치과명·환자명 검색, 상태·담당자·책임자·카테고리, 주문일·출고예정일·배송요청일 조건을 제공한다. 취소일은 현재 웹 필터에도 없다. 구 홈의 긴급·지연 모아보기는 최신 웹 홈에 동일한 집계 진입이 없다. 웹과 앱 모두 출고 일정과 지연 표시가 있다.
- [웹 배송 목록 동작](https://github.com/Innvoaid/dentlink-client/blob/60fa529d3eb87262e559d5ff3531f3f43e86d4b9/lab/src/components/Shipping/ShippingList/ShippingListActions.tsx)과 달리 [앱 홈](https://github.com/Innvoaid/dentlink-lab-app/blob/1b5a8763c3caaee7f0cbdc15e420ba929f16346d/src/features/home/sections/HomeShippingScheduleSection.tsx#L116)은 조회용이다. 앱의 useLabCreateShipmentMutation은 선언만 있고 호출 화면이 없다. 일반 자재 탭은 IS_MATERIAL_TAB_ENABLED=false이고 별도 재고 탭은 SHARED 조건이다.
- [치과 웹 결제](https://github.com/Innvoaid/dentlink-client/blob/60fa529d3eb87262e559d5ff3531f3f43e86d4b9/clinic/src/pages/billing/payment-history/index.tsx#L140)와 [앱 조회 화면](https://github.com/Innvoaid/dentlink-app/blob/d085483c53a0c0e7b5e79c6e9fc3a000ddf83b6c/src/features/billing/screens/PaymentHistoryScreen.tsx)을 구분한다. 웹뷰 근거는 두 앱의 src/features/common/screens, designConfirm/components/DesignConfirmFileList 및 DesignConfirmFileListItem, src/components/app-ui/MediaPreviewModal이다.

### 모바일웹에서도 제한되거나 비교를 유보한 항목

- 양쪽 리메이크 요청·목록은 모바일웹도 미지원 안내를 띄운다. 이력 조회와 구분한다. 양쪽 일반 웹 주문 폼도 모바일에서 차단된다. 기공소 수정·리메이크 수정·틀니 다음 단계는 앱에서 숨긴 기능이며 모바일웹에서 작성까지 되는 차이로 분류하지 않는다.
- 치과 조직 대시보드·오피스·빌링·미수금은 모바일웹에서도 차단된다. 주문 보드는 모바일 메뉴에 없고, 환자별 주문 조회는 양 앱에 있다. 환자·케이스 편집은 PC와 모바일 진입이 달라 일괄 누락으로 세지 않았다. 스캐너 외부 계정 연결 중 PC 안내가 있는 흐름은 스캐너 설정 목록과 구분한다.
- 기공소 주문 보드·담당자별 현황·일반 정산은 PC 메뉴에 있고 일반 모바일 메뉴 진입은 확인하지 못했다. 밀링 정산은 웹도 준비 중이다. 웹 전용 등록 버튼과 권한별 기능은 앱 전체의 누락으로 확대하지 않는다.
- 다음 검토는 이 비교를 기준으로 요청받은 영역만 재확인한다. 1차·2차 기록과 사용자가 정한 우선순위는 그대로 보존한다.
