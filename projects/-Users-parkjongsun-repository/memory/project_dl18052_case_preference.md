---
name: 치과앱 Case Preference 소개 화면 문구 누락과 Start 버튼 겹침
description: DL-18052 개발 마감, 양 OS 직접 진입 정상, PM이 QA 상태 관리
type: project
---

## 2026-12-21

치과앱 DL-18051 / DL-18052 개발 마감. PR #397은 release/v2.2.7@fa9bf848에 병합됐고 스테이징 2.2.7 iOS v371·Android v370 활성 확인. 사용자가 CP 미작성 계정으로 양 OS 실기기에서 직접 진입해 정상 확인했다. 실제 푸시 탭은 미검증이다. Jira는 PM이 변경하도록 READY FOR QA 유지. 상용은 릴리즈와 함께 반영 예정이며 사용자 직접 배포 여부와 실제 반영은 미확인이다. 자동 추적 없음. 사용자 승인으로 전용 워크트리와 로컬 feat/DL-18052를 삭제하고 원격은 보존했다. 후속 QA는 최신 릴리즈와 #397 기준.

소개 화면 표시 후 가용 높이 재계산으로 두 OS 공통 flex 영역이 0이 됐다. 푸시는 제보 경로다. 안쪽 flex 제거, 넘칠 때만 스크롤, 첫 질문·소개 복귀 시 상단 초기화. DEV 미작성 응답은 모의했고 실제 계정 답변은 변경하지 않았다. 양 OS에서 레이아웃 재현·수정 확인, Jest 75건 통과. 기존 타입 오류 20건 동일. Revopush 표시는 feat/DL-18052이나 배포 소스는 검증한 릴리즈 트리다.

치과앱 `main@a29d84bc`와 `release/v2.2.7@fa9bf848`, 기공소앱 `main@797ccef`와 `release/v1.1.1@1b5a876`을 최신화하고 원격과 일치 확인. 기존 체크아웃은 치과앱 `release/v2.2.7`, 기공소앱 `release/v1.1.0@b1ece9e`을 유지했다. 두 곳 모두 clean이며 통합 QA 워크트리는 변경하지 않았다.

정본은 codex-personal-context/projects/dentlink-case-preference-dl-18052.md이다.
