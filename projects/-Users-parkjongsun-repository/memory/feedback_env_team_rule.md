---
name: env-team-rule-no-agent-env
description: env 값은 사람이 관리하고, 새 worktree에는 기존 로컬 env 전체를 내용 미열람·기존 파일 보존 방식으로 자동 복사하는 개인 예외
metadata:
  type: feedback
---

최신 master의 `dentlink-client/CLAUDE.md`에 팀 규칙이 있다: 환경변수 값은 사람이 관리한다. 에이전트는 값 없는 `.env.example`, 변수 이름, 사용 코드만 다룬다. 실제 `.env*`(example 제외)를 읽거나 만들거나 고치지 않고, Git 이력·GitHub Variables/Secrets·로그·프로세스 환경으로 값을 우회 조회하거나 복원하지 않는다.

**Why:** 2026-11-11 오전 사용자 지시로 집 Mac 웹 env를 Git 직전본 값으로 재구성하고 GitHub DEV Variables와 대조했는데, 이는 이 팀 규칙에 어긋났다(당시 이전 버전 CLAUDE.md만 확인). 사용자에게 알렸고, 사용자가 "팀 규칙이 맞고 이번만 내가 시킨 것"이라고 확인했다. 기존 env 파일은 그대로 둔다.

**How to apply:** 실제 값을 새로 준비하거나 바꾸는 작업은 키 이름·`.env.example`만 다루고 사람이 준비하도록 안내한다. 새 worktree에 기존 파일을 그대로 상속하는 작업은 아래 상시 승인된 개인 예외를 자동 적용한다. 사용자가 다시 env 값 작업을 지시하면 이 팀 규칙과 충돌함을 먼저 알리고 확인한다. 작업 전 해당 저장소의 최신 `CLAUDE.md`를 다시 확인한다.

**예외 (2026-10-29 승인, 2026-11-23 재확인):** 새 worktree를 만들면 메인 worktree의 로컬 `.env*`(Git 무시·미추적, example·산출물 폴더 제외)를 내용을 보지 않고 같은 경로로 복사한다. 묻지 않고 worktree 생성 직후 `~/.claude/scripts/copy-worktree-env.sh <메인> <새 worktree>`로 실행한다. 11-23에 DL-17548 worktree에서 env가 없어 웹 로컬 확인이 막혔고, 사용자가 "로컬용이라 괜찮다, 앞으로도 자동으로"라고 지시했다. 값 읽기·수정·복원·커밋은 여전히 금지.

관련: [[test-credentials-and-env-tokens]], [[codex-guidelines-adopted]]


**11/23 문구 정리:** 새 worktree는 실행할 서비스에 한정하지 않고 위 조건의 로컬 env 전체를 생성 직후 복사한다. 목적지에 이미 있는 파일은 값이 달라도 덮어쓰지 않고 알리며, 이미 준비된 checkout을 쓰는 새 세션은 재복사하지 않는다. 실제 실행이 범위에 있을 때만 서버 cwd/port를 확인한다. 정본·AGENTS 진입점도 같은 범위로 통일했으며 이번 문구 정리에서 실제 env/제품 코드/복사 도구는 변경하지 않았다.
