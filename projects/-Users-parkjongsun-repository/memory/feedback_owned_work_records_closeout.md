---
name: feedback-owned-work-records-closeout
description: 작업 완료 시 본인 PR 리뷰 기록·Jira·관련 문서를 함께 검토하고 정리
type: feedback
---

2026-11-16 사용자 지시: 작업이 끝나면 본인 주체의 PR 리뷰, Jira, 관련 문서도 검토하고 필요한 정리를 처리한다. 매번 별도 요청을 기다리지 않는다.

- 해당 작업의 완료 내용·검증 한계·남은 일·링크·실제 상태를 일치시키고 오래된 대기 사유와 명칭을 보완한다.
- PR 양식·사용자 편집·유효한 과거 기록을 보존하고, 중복 댓글/문서를 늘리지 않는다.
- 기존 리뷰 후속은 승인 범위에서 처리한다. 미해결 댓글 0건과 리뷰 완료, Draft로 인한 리뷰 미실행은 구분한다.
- 개발 완료·리뷰 승인·통합 QA·병합·배포를 구분하고 기존 권한 경계를 유지한다.

정본: `/Users/parkjongsun/Repository-personal/codex-personal-context/SESSION_WORKFLOW.md`의 User-Owned Work Records At Completion. 구체적 PR/Jira 상태는 해당 프로젝트 체크포인트와 실시간 조회를 따른다.


## 릴리즈 후 대청소 — 2026-11-23 사용자 보완

- 목적은 큰 릴리즈를 마감하고 다음 작업을 시작할 상태로 정리하는 것. 최신 요약·색인·메모리·세션 상태를 맞추고 유효한 과거 이력/미확정/보류는 구분해 보존한다. 동일 로그를 여러 정본에 계속 복제하지 않는다.
- 로컬 완료 branch/worktree뿐 아니라 이번 릴리즈의 설정/env 변경, 필요한 파일, 미사용 산출물/인증 파일도 범위에 맞춰 확인한다. 실제 값 접근 금지와 기존 삭제/진행 세션 소유 규칙은 유지한다. 낯선 파일은 용도와 현재 참조부터 확인하고 애매하면 질문한다.
- 삭제한 것·이미 정리돼 있던 것·의도적으로 남긴 것·실제로 검증하지 않은 것을 구분한다. 현재 기본 checkout/다음 시작점까지 기록·push하고 바뀐 공통 지침은 로컬에도 동기화한다. 추가 배포·QA·폴링을 자동으로 붙이지 않는다.
- 11/23 env 대조: 웹은 시트용 GOOGLE_SERVICE_ACCOUNT_KEY/SHEETS_SHEET_NAME/SHEETS_SPREADSHEET_ID 제거, 추가 키 없음. 양앱 env 변경 없음. 실제값 미열람/미변경, 로컬 파일 존재·웹 ignore만 확인. 상세 projects/dentlink-client-env-management.md.

정본: SESSION_WORKFLOW.md의 Post-Release Housekeeping. 이번 규칙 자체가 미승인 제품/원격 변경이나 모든 env·백업 삭제의 포괄 승인은 아니다.
