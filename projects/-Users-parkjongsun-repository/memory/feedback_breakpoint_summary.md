---
name: feedback_breakpoint_summary
description: "브레이크포인트로 정리" 요청 시 FE 잔여 확인 → 작업 브랜치 커밋·푸시 → 정해진 제목의 요약 → 기록 원격화 (12/10 사용자가 형식 유지 지시)
metadata:
  type: feedback
---

사용자가 "브레이크포인트로 정리하자"고 하면 이어서 재개할 수 있는 정지점으로 만든다(릴리즈·PR 단계 아님).

1. 합의된 범위에 FE 잔여가 없는지 먼저 확인: 새 디자인 댓글, 마지막 확인 이후 디자인 변경(Figma는 댓글 + 노드 ID로 새 노드 스캔, 기존 노드 수정은 ID로 못 잡는다고 밝힘), 최종 정적 검사·테스트(기존 실패는 구분).
2. 잔여가 없으면 작업 브랜치 커밋·푸시까지 한다(이 요청이 커밋·푸시 승인. PR·머지·배포·Jira 변경은 따로 요청 시만). 로컬=원격·clean 확인.
3. 요약 제목은 고정: 확인한 것 / 커밋·푸시 / 된 것 / 남은 것 / 공유해야 할 정보(디자이너·PM/QA·BE 등 대상별) / 문제 / 임의로 한 것(판단·임시 테스트 변경과 원복) / 아직 켜져 있는 것(Metro·시뮬·에뮬, 닫으면 안 되는 창).
4. 같은 블록을 프로젝트 기록 현재 상태·PROJECTS.md·MEMORY_CHANGELOG.md와 이 메모리에 남기고 모두 푸시한다.
5. 요청 시 PR 대상 사실(base·뒤처짐·충돌·템플릿 기본값)만 정리하고 PR 결정은 사용자에게 둔다.

**Why:** 2026-12-10 DL-17718 브레이크포인트 정리를 보고 사용자가 "지금 정리 아주 좋아, 계속 유지" 지시.

**How to apply:** 브레이크포인트·정지점 정리 요청마다 위 순서와 제목을 그대로 쓴다. 정본은 codex-personal-context SESSION_WORKFLOW.md "Breakpoint" 절. 관련: [[feedback_commit_push_explicit_only]], [[record-to-both-claude-and-codex-context]].
