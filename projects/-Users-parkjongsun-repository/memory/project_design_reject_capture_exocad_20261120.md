---
name: project-design-reject-capture-exocad-20261120
description: 치과 웹 디자인 Reject 캡처 exocad 모델 누락(Firefox) DL-18193 — PR #5164 release/v1.98.0 병합, 12/31 작업 마감. 배포는 예정(사용자 담당)
metadata:
  type: project
---

**상태(12/31 마감):** PR #5164 release/v1.98.0 병합(fffaae896). 아직 배포 전이며 배포는 사용자가 진행한다. 작업본·브랜치·임시 파일 정리 완료, 추적 없음. QA 이슈가 오면 재개한다. Jira 상위 DL-18192, 작업 카드 DL-18193.

- 원인: HTML 캡처가 DOM을 복제해 WebGL canvas 내용이 빠진다. Firefox에서 드러나고, Chrome은 복제가 실패해 화면 공유로 넘어가 정상으로 보였다.
- 수정: 치과앱 DL-14083과 같은 방식. 치과 `preview-file` API가 exocad HTML에 `preserveDrawingBuffer` 스크립트를 넣고 `captureExocadCanvas`가 canvas를 직접 저장한다. 3D 화면만 저장되고 Chrome도 화면 공유 창이 뜨지 않는다.
- 확인: Mac Firefox 160·Chromium·WebKit, 사용자 로컬 실제 화면. **Windows Firefox(제보 환경)는 미확인.**
- 범위: 치과 웹만. 기공소 웹·앱은 Reject 캡처가 없다. 기공소앱에 생기면 치과앱의 exocad 처리도 함께 넣는다.

**Why:** 같은 증상이 다시 들어오면 원인과 이미 적용한 방식을 바로 확인하기 위해 남긴다.
**How to apply:** 재현은 로컬 주문 9000010104/승인 1834(exocad HTML). 설치된 Firefox를 시험용으로 실행하면 대기 중 업데이트가 적용되니 실행 전 사용자에게 확인한다. Amplitude 리플레이는 canvas를 녹화하지 못해 화면 근거로 쓰지 않는다. 조사 문서: https://app.notion.com/p/41ece072e82f816c8172eb1abe39a91f
