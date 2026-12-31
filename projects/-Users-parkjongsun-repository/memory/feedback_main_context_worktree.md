---
name: 개인 컨텍스트 단일화와 세션 경로 분리
description: 개인 컨텍스트는 사무실 Mac의 Repository-personal 아래 하나만 유지하며 메인 cwd와 같을 필요 없음
type: feedback
---

- 개인 지침·기록 checkout은 `/Users/parkjongsun/Repository-personal/codex-personal-context` 하나다. 추가 관리용 worktree·clone·감싸는 폴더는 필요 없다.
- 프로젝트 묶음, 채팅 cwd, 개인 기록 저장소는 별개다. 기존 메인을 유지하며 안정적인 기존 디렉터리를 cwd로 사용할 수 있다. 기록 명령은 원본 저장소에서 실행한다.
- 2026-11-25 기존 메인 실제 cwd는 `/Users/parkjongsun/Repository`로 복구됐고 중복 `dentlink-fe-main-context`는 삭제 및 Git/첨부 정리 완료. 후보 메인들은 보관됐다. 원본 연결·세션 교체 대기라는 이전 계획은 종료됐다.
- 각 worktree는 소속 제품의 루트 아래 worktrees에 두며 담당 세션이 연결한다. 메인에서 대신 생성해 메인 cwd를 바꾸지 않는다. 기존 기능 세션 경고는 사용자 지시대로 작업 종료 때 정리하며 자동 수리하지 않는다.
- 정본: SESSION_WORKFLOW.md, projects/dentlink-fe.md.
