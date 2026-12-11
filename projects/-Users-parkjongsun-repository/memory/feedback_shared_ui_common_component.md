---
name: feedback-shared-ui-common-component
description: 다른 화면에도 있는 UI(스크롤 위로 버튼 등)는 공통 컴포넌트와 노출 규칙을 그대로 쓴다
metadata:
  type: feedback
---

다른 화면에 이미 있는 UI는 기존 공통 컴포넌트와 노출 규칙을 그대로 쓰고, 화면 전용 복사본이나 모양 덮어쓰기를 만들지 않는다.

**Why:** 2026-12-11 DL-17718 주문 상세 스크롤 위로 버튼이 다른 화면과 노출 기준·컴포넌트가 달랐고, 사용자가 "컴포넌트도 따로 쓰는 게 아니어야 하지 않나?"라고 지적함.

**How to apply:** 공통으로 보이는 UI를 넣기 전에 다른 화면 구현을 먼저 검색한다(예: `@app-ui/ScrollTopButton` + `hooks/useListScroll`). 시안이 조금 다르게 그려져 있어도 공통을 따른다. 관련: [[feedback-design-reference-logic-web]] [[project_dl17717_lab_order_detail]]
