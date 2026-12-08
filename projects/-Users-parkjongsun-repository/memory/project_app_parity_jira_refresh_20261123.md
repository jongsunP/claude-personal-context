---
name: project-app-parity-jira-refresh-20261123
description: 앱 미지원 조사 세션의 DL-17202 최신 포함 범위와 내용 갱신만 수행한 경계
metadata:
  type: project
---

# 앱 미지원 조사 세션 — DL-17202 내용 갱신(2026-11-23)

- 사용자 요청은 Jira 재조회·내용 갱신만이며 실제 작업은 없다. 원 조사/Notion 정리는 완료 상태이고 이 세션(`01a17657-caad-70f1-9a40-dbde874a3d42`)은 유지·대기한다.
- [DL-17202](https://innovaid.atlassian.net/browse/DL-17202)를 직접 읽었다(본문·댓글 3개). 제목은 `[치과앱] 알림센터 연계 크레딧·청구서·결제 내역 목록 추가`, Jira 상태 **완료**. 상위 DL-17174 `앱 기능 지원 확대`.
- 기존 Credits·Statements에 **Payment History 조회**가 추가됐다(DL-17533): 모바일웹 `/billing/payment-history` 기준 검색·상태 필터/건수·주문번호에서 주문 상세 이동.
- Statements View → 해당 청구서 번호로 검색한 Payment History. `No Charge`는 비활성. 딥링크 `billing/payment-history?employerId=` 및 웹 URL `/billing/payment-history`도 앱 화면으로 연결.
- 별도 메뉴 없이 알림/푸시·Statements View 진입 허용. 선택/Pay Now 결제 실행 및 Invoice/Receipt/Statement WebView·PDF 확장은 계속 제외. 11/2 후보·11/3 두 목록만의 범위는 당시 이력이며 Payment History는 현재 포함 범위다.
- 구현·QA·배포 최신 상태는 codex-personal-context의 `projects/dentlink-unified-notification-center.md`를 따른다. 댓글 45258의 `PR 머지·배포 전`은 작성 당시 이력이고 현재 상태로 복사하지 않는다. 이번에 코드·기기·배포를 검증하거나 작업을 재개하지 않았다.
- 개인 Git 정본: `/Users/parkjongsun/Repository/codex-personal-context/projects/dentlink-mobile-web-app-parity.md`. 이 기록과 Git 체크포인트만 갱신했으며 Jira·Notion·제품 수정은 없다. 다음 명시 요청까지 대기한다.
