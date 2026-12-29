---
name: project-design-reject-capture-exocad-20261120
description: 치과 웹 디자인 Reject 캡처 exocad 모델 누락(Firefox) DL-18193 — 12/29 PR #5164 release/v1.98.0 병합·로컬 정리 완료, 배포는 사용자 담당
metadata:
  type: project
---

**현재 상태(12/29):** 사용자 지시로 Jira 카드 생성 후 구현. 상위 DL-18192(버그), 작업 카드 DL-18193(자동 생성, 담당을 Tom에서 종선님으로 변경 승인받음, Ready for Deploy). PR #5164 → release/v1.98.0 병합(사용자, fffaae896), 배포는 사용자가 진행, 커밋 a517a03e9(CodeRabbit 1건 수정·해결).

- 방식: 치과앱(DL-14083, Daniel, 4/21)과 같음. 치과 `preview-file` API가 exocad HTML의 head에 `preserveDrawingBuffer` 스크립트를 넣고, `captureExocadCanvas`가 canvas를 직접 이미지로 저장. 11/20에 후보로 둔 화면 공유 방식은 쓰지 않음.
- 확인: 실제 exocad 파일로 Mac Firefox 160(수정 전 누락·후 정상), Chromium, WebKit. 실제 디자인 컨펌 화면은 사용자가 로컬에서 정상 확인(12/29). 미확인: Windows Firefox.
- 범위: 치과 웹만. 기공소 웹·앱은 Reject 캡처 기능 없음. 기공소앱에 이 기능이 생기면 치과앱의 exocad 처리도 함께 넣는다.
- Daniel의 DL-18063(18064·18151)은 앱 STL이 검게 보이는 별개 문제.
- worktree와 로컬·원격 브랜치 정리 완료. 설치된 Firefox를 시험용으로 실행하면 대기 중 업데이트가 적용될 수 있음(159→160.0.1로 올라감) — 실행 전 확인.

아래는 11/20 조사 기록.

2026-11-20 Slack 제보(New York DMD Sandra Low, Thomas→Tom→Frankie) 조사. 단독 세션 "디자인 reject Capture&annotate exocad 화면 오류 조사"(메인에서 분리).

- 원장님 환경: Amplitude 이벤트 속성상 **Windows Firefox 160**, 승인 /orders/1000068762/approvals/24066. 캡처 클릭 2초 안에 Screenshot 모드 진입(화면 공유 창 없음) → `captureHtmlIframePreview`(iframe DOM 복제 + SVG foreignObject) 경로 성공. 이후 그림 그리기·Delete screenshot·재캡처 반복.
- exocad webview HTML은 3D를 WebGL canvas(preserveDrawingBuffer false)로 그림 → DOM 복제 시 canvas 내용 없음 → 캡처에 치아 모델 없이 보라 배경만 남음(로컬 승인 1834로 재현 이미지 확인).
- Chrome 158에서는 blob URL foreignObject SVG가 canvas를 오염시켜 HTML 복제 캡처가 항상 실패 → getDisplayMedia(화면 공유 "허용") 경로로 넘어가 모델이 정상 캡처됨. data URL로 바꾸면 Chrome도 복제 경로가 성공해 같은 버그가 생기므로 단순 data URL 전환은 금지.
- Amplitude 리플레이는 canvas를 녹화하지 못해 화면 판단 근거로 못 씀(이벤트 속성·타이밍은 유효).

- 11/20 사용자 실제 Mac Firefox 159로 같은 승인 재현 확인(모델 누락). 원장님은 08:34 스크린샷 없이 사유만 반려 제출.
- 팀 공유 노션: DEV Team/Development Documents "디자인 컨펌 Reject 캡처 시 exocad 3D 모델 누락 (Firefox)" https://app.notion.com/p/41ece072e82f816c8172eb1abe39a91f (FE·Issue, 재현 사진·Amplitude 근거·후보 방향). 수정 방향은 사용자가 팀 회의 후 결정.

**Why:** DOM 복제로는 WebGL 내용이 옮겨지지 않는다.
**How to apply:** 이어서 작업 시 위 사실에서 시작, 로컬 데이터는 주문 9000010104/승인 1834(exocad HTML).
