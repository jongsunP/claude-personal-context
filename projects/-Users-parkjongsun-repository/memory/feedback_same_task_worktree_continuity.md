---
name: 동일 작업은 기존 워크트리와 정식 브랜치 유지
description: 릴리즈 PR과 충돌 해결을 이유로 별도 정본 브랜치나 작업 폴더를 만들지 않고 하나의 기존 checkout을 유지
type: feedback
---

사용자 명시 지시 2026-11-27. 정본은 codex-personal-context/SESSION_WORKFLOW.md의 Same-Task Worktree And Branch Continuity 및 AGENTS.md, DEVELOPMENT_STYLE.md.

- 같은 저장소의 동일 작업은 구현·리뷰·피드백·릴리즈 PR·충돌 해결까지 기존 local checkout 하나와 정식 feat/<Jira>를 계속 쓴다. master에서 시작했어도 release 호환 조정은 그 정식 feature에 반영한다.
- 릴리즈 대상 변경이나 백업만으로 -release-v... 정본/별도 worktree를 만들지 않는다. 실제 병행 작업이 필요하면 기존 checkout으로 안 되는 이유를 설명하고 생성 전에 승인받는다. 명시적으로 별도 승인된 배포용 준비는 그 지시를 따른다.
- 백업 ref와 checkout을 구분한다. 브랜치 보존은 별도 로컬 폴더 생성의 근거가 아니다. 사용자 요청 시 본인 소유 불필요한 로컬 사본은 정리하고 다른 작업은 보존한다.
- 정리 전 path/branch/HEAD/upstream/index/dirty와 branch checkout 소유를 확인하고, 완료 시 사용자에게 하나의 작업 경로와 branch를 제시한다. 물리 폴더/Git 등록/PR head-base/채팅 persisted cwd까지 일치해야 완료다.
- attach_worktree나 명시 workdir만으로 persisted cwd가 바뀌었다고 단정하지 않는다. primary checkout 삭제가 막히면 지원 방식으로 cwd부터 수정해야 한다. DB 수정·강제 삭제·빈 폴더·symlink·새 worktree로 우회하지 않고 남은 제한을 정확히 보고한다.
- DL-17583에서 추가 checkout 생성 때문에 원래 폴더에서 정식 branch를 checkout할 수 없었다. 기존 폴더를 정식 branch로 복귀시켰으나 추가 checkout의 archive는 채팅 기본 경로 보호로 차단됐다. 승인받은 Codex CUA 접근도 도구에서 금지되어 마지막 경로 전환/삭제는 미완료다. 현재 세부 상태는 프로젝트 정본을 확인한다.

## 2026-12-15 · 기공소앱 릴리즈 병합 후 QA

- 최초 PR이 릴리즈에 병합되면 후속 수정은 QA로 구분한다. 기존 워크트리에서 최초 PR이 실제로 병합된 릴리즈의 최신 원격 커밋으로 새 브랜치를 만들고 같은 릴리즈로 PR을 보낸다. 시작점과 변경 범위를 확인한다. 스쿼시 후 기존 브랜치를 계속 쓰면 DL-17718 #70처럼 이전 커밋도 다시 보일 수 있다. 개인 정본 SESSION_WORKFLOW.md의 Same-Task Worktree And Branch Continuity 참고.
