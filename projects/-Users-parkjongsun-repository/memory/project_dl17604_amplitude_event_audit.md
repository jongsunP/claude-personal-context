---
name: DL-17604 Amplitude 이벤트 읽기 전용 조사
description: 2026-11-24 웹·Office·Lab 코드 조사 완료. 87개 고유명 중 85개 호출 및 2개 미발견
type: project
---

- Codex 담당 채팅 `01a20b41-ed6f-7b30-99cd-7bb151a66fdf` / Amplitude 이벤트 확인 · DL-17604. 기존 메인 프로젝트 폴더, 현재 Mac local, gpt-6.2-astra/ultra 실제 적용 확인.
- Frankie 담당 Notion 이벤트가 웹·치과앱·기공소앱 코드에 선언되고 실제 호출되는지 조사한다. Jira 본문의 Notion 상태변경보다 사용자 '우선 변경하지 말고 확인만' 지시가 우선한다.
- 코드·Jira·Notion·branch/worktree/PR·배포 변경 없음. 실제 Amplitude 수집 여부는 검증 범위가 아니다.
- 등록·초기 조사 시작 확인 후 메인은 폴링하지 않는다. 결과는 담당 채팅에서 사용자에게 직접 보고한다.
- 정본: `/Users/parkjongsun/Repository/codex-personal-context/projects/dentlink-amplitude-event-audit-dl17604.md`. 지정 제품·환경과 88행별 호출 조건·속성·커밋별 파일과 줄을 기록했다.

## 2026-11-24 조사 완료

- Frankie 담당 88행(개발 완료 58·확인 요청 27·미작업 2·미운영 1)은 고유명 87개다. 미운영 Lab 행과 Office/Lab 운영 행에 같은 messagesend_click이 있다. 85개 이름에 실제 호출 경로가 있고, 2개는 현재 코드에서 찾지 못했다. 세 제품 기본 checkout은 clean, 원격과 동일한 웹 master 96bdacda6 / Office main 8d620786 / Lab main 12cd290이었다.
- 픽업 주문 목록의 pickup_orderlist_click·viewdetails_orderlist_click은 표에서는 개발 완료지만 현재 해당 UI와 호출이 없다. 홈 View Details는 별도 이름이다. advanced_export_button_click·export_button_click·refresh_data_button_click·default_view_click은 지정이 Office APP인데 웹 호출만 확인했다.
- 미작업 pendingreviews_click과 welcome_view는 각각 치과 앱 프로필과 치과 웹 웰컴 페이지에서 호출한다. LinkTalk Enter 전송은 웹 버튼 이벤트를 건너뛰고, orderdetail_view는 양 앱 네이티브 + WebView 양쪽 호출 가능. 알림 설정 조회 이벤트는 상세 기획에 맞고 집계표 Trigger와 다르다.
- 코드상 존재와 속성·조건 차이를 분리해 기록했다. 운영 수집·배포 검증, 외부 상태 변경은 수행하지 않았다. 후속 수정과 Notion 진행률 갱신은 사용자 요청 시 진행한다.

## 2026-11-24 후속 반영 완료

사용자 지시에 따라 진행률은 현재 코드에 해당 이벤트 호출이 있는지로 맞췄습니다. 확인 요청은 Frankie에게 점검을 맡긴 상태이고, 호출 미발견은 미작업입니다. 27개 확인 요청과 기존 미작업 2개를 개발 완료로, 치과 주문 목록의 `pickup_orderlist_click`·`viewdetails_orderlist_click`을 개발 완료에서 미작업으로 바꿨습니다. 기존 미운영 중복 행은 유지했습니다. 최종 88행은 **개발 완료 85 · 미작업 2 · 미운영 1 · 확인 요청 0**입니다.

Office 웹 포털의 내보내기·새로고침·기본 화면 변경은 웹 화면의 실제 트래킹과 앱의 화면/딥링크/WebView 경로를 다시 대조했습니다. `advanced_export_button_click`, `export_button_click`, `refresh_data_button_click`, `default_view_click`의 접속 환경을 APP에서 WEB으로 정정했습니다. 변경한 진행률 31행과 해당 플랫폼 4행을 Notion에서 개별 재조회했습니다. 속성·호출 시점·문서 불일치·주문 상세 중복 가능성은 이번에 다루지 않기로 했습니다. 제품 코드나 Jira 변경은 없습니다.

## 2026-11-24 주문 목록 픽업 2개 이력 확인

치과 웹 기존 주문 목록은 오늘 픽업이 없으면 Pickup 버튼에서 `pickup_orderlist_click`을, 있으면 View Details에서 `viewdetails_orderlist_click`을 호출했습니다. 2026-01-09 [#3636](https://github.com/Innvoaid/dentlink-client/pull/3636)에서 두 이름이 추가됐습니다. 03-26 [#3836](https://github.com/Innvoaid/dentlink-client/pull/3836)에서 주문 목록을 교체하며 픽업 메뉴가 화면에서 빠졌고, 04-06 [#3925](https://github.com/Innvoaid/dentlink-client/pull/3925)에서 기존 메뉴 파일과 호출이 삭제됐습니다. 현재 기본 브랜치에는 두 클릭 경로가 없습니다. 과거 구현 누락이 아닌 화면 개편에 따른 중단입니다. 읽기 전용 확인으로 Notion 두 행은 미작업을 유지합니다.

## 2026-11-24 픽업 2행 미운영 반영과 홈 주문 속성 요청

사용자 승인으로 `pickup_orderlist_click`·`viewdetails_orderlist_click`의 Notion 진행률을 미작업에서 미운영으로 변경하고 각각 재조회했습니다. 앞선 88행 집계에 반영하면 개발 완료 85, 미운영 3입니다.

`order_main_click`은 11월 23일 Frankie에게 `orderStatus`를 연결해 달라는 미해결 댓글이 있습니다. Notion 속성 관계에는 이미 있고, 치과 웹 홈 주문 클릭의 데스크톱·모바일 핸들러는 현재 모두 `orderId`만 보냅니다. 이벤트 존재 기준 진행률은 개발 완료이며 추가 속성은 코드에 미반영입니다. [원문 댓글](https://app.notion.com/p/232ce072e82f803d92afc5bfe5354109?d=463ce072e82f837eafad03289d83a60e)

## 2026-11-24 치과 웹 orderStatus 후속 구현

치과 웹 홈 주문 목록의 기존 `order_main_click` 호출 두 곳에 클릭한 주문의 `status`를 `orderStatus`로 추가했습니다. 데스크톱 목록과 모바일 웹 카드가 대상입니다. 기존 주문 상세 이동 및 기공소 분기는 유지됩니다. 웹 기본 checkout에서 `origin/master@96bdacda6` 기반 `feat/DL-17604@220694014`로 커밋·푸시했습니다. [PR #4945](https://github.com/Innvoaid/dentlink-client/pull/4945)는 `release/v1.95.0` 대상 OPEN(일반 리뷰)으로 확인했고 제품 diff는 파일 하나에 두 줄입니다.

두 주문 상태를 사용해 치과 데스크톱·모바일 웹과 기공소 분기의 실제 핸들러를 분리 실행한 6가지 사례에서 인자와 이동 ID를 확인했습니다. 누락된 로컬 패키지 링크와 타입 캐시 복구 후 Clinic·Lab·Admin 타입 검사를 포함한 커밋·푸시 훅을 통과했습니다. 별도 shared/ui 패키지 타입 검사에는 변경 전후 동일한 기존 진단 628개가 있습니다. E2E 가드 NO_IMPACT, 실서버·화면 E2E·실제 수집은 미검증입니다. 다음 단계는 PR 리뷰입니다.

## 2026-11-24 PR #4945 CodeRabbit 리뷰 처리

주문 상태가 선택값인 점에 대한 지적 1건을 확인했습니다. 치과 웹 데스크톱·모바일에서 상태가 있는 경우와 없는 경우를 각각 실제 클릭 핸들러와 Amplitude SDK 전송 직렬화로 검증했습니다(fetch 대체). 네 경우 모두 이벤트 1회 및 주문 상세 이동을 유지했고, status가 없으면 전송 JSON에서 orderStatus만 생략됐습니다. 코드 수정 없이 [검증 결과로 답변](https://github.com/Innvoaid/dentlink-client/pull/4945#discussion_r4675006727)하고 스레드를 해결했습니다. 종료 시 미해결 0건, PR OPEN·사람 리뷰 대기, head 220694014입니다.
