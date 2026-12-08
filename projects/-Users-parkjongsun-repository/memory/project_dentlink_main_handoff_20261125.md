---
name: 사무실 Codex 기존 메인 유지와 중복 정리 완료
description: 새 메인 교체 철회, 기존 메인 cwd Repository 복구와 개인 컨텍스트 단일화 완료
type: project
---

- 기존 메인 `01a08f0c-2057-7852-ae8d-0cf950a91fd3` 유지. 교체 후보들은 보관됐으며 새 메인 교체·기존 메인 보관을 재개하지 않는다.
- 사용자 조작 후 실제 pwd·채팅 cwd가 `/Users/parkjongsun/Repository`로 일치하고 `dentlink-fe-main-context` 폴더 부재를 확인했다. 에이전트는 남은 첨부 및 prunable Git 등록을 제거했다.
- 사용자 후속 관찰: 경고가 있던 세션들을 다른 폴더로 이동했다가 원래 프로젝트 폴더로 되돌리자 경고가 사라졌다. 정확한 원인·일반 재현성은 미확정이며, 재발 시 참고만 하고 다른 세션을 자동 이동/점검하지 않는다.
- 개인 기록 checkout은 `/Users/parkjongsun/Repository/codex-personal-context`의 main 하나다. 세션 cwd·프로젝트 묶음과 별개이며 추가 감싸는 폴더가 필요 없다.
- 제품·기존 기능 세션은 유지했다. 정본은 `projects/dentlink-fe.md`, 종료 이력은 `projects/dentlink-fe-main-handoff-20261125.md`다.
- 최종 테스트: 같은 `프로젝트 폴더`의 local 새 세션에서 실제 cwd Repository·gpt-6-astra/xhigh·초기 턴 완료를 확인했고 사용자도 경고 없음을 확인했다. 테스트 채팅은 사용자 요청으로 영구 삭제했다. 제품 worktree 생성 테스트는 아니며, 새 물리 폴더는 없다.
- Repository는 기본 저장소 5개·현재 기능용 웹 worktree 5개, 모두 clean·경로 존재·등록 일치. 중복 메인 후보는 보관 상태이며 이미 보관된 (2)/(3) 복사본도 유지한다. 종료된 /tmp 초기화·스키마 파일은 제거했다. 이번 정리 완료, 자동 복구 재개 없음.
