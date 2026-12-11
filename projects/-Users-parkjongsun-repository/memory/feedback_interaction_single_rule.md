---
name: feedback-interaction-single-rule
description: 스크롤·탭·접기처럼 얽힌 상호작용은 증상별 덧댐 대신 전체를 덮는 규칙 하나를 먼저 설계
metadata:
  type: feedback
---

스크롤 연동 탭·접히는 섹션처럼 여러 동작이 얽힌 화면은, 제보된 증상만 하나씩 고치지 말고 손 스크롤·탭 클릭·펼치기/접기를 모두 덮는 규칙 하나를 먼저 정한 뒤 구현한다.

**Why:** 2026-12-11 DL-17718 앵커 탭에서 "끝이면 마지막 탭", 하단 빈 영역, Android 보정 등 예외를 덧대다 보니 사용자가 "하나씩 핀트가 안 맞는다, 스크롤하던 클릭하던 유기적으로 맞아야"라고 지적했다.

**How to apply:** 수정 전에 각 동작 조합(스크롤 위·아래, 각 탭 클릭, 펼침/접힘 상태)에서 기대 결과를 표로 정리하고 하나의 규칙으로 맞는지 본다. 정본 지침은 codex-personal-context DEVELOPMENT_STYLE "Layout, Table, And Scroll"의 스크롤 연동 탭 항목. 관련: [[project_dl17717_lab_order_detail]]
