---
name: 회사와 개인 저장소 위치 및 워크트리 생성
description: 사무실 Mac은 회사 Repository와 개인 Repository-personal로 구분하고 다른 기기는 기존 루트를 유지
type: feedback
---

## 2026-12-31 사무실 Mac 현행 기준

Dentlink 및 회사 워크트리는 `~/Repository` 아래에 유지한다. ASJ와 Wake Ride, 공통 `codex-personal-context`는 `~/Repository-personal`로 옮겼다. 회사에서도 같은 공통 저장소를 사용한다. 각 루트의 원본은 직하에, 새 링크드 워크트리는 해당 루트의 `worktrees/<저장소명>-<작업명>`에 둔다. 다른 기기의 기존 경로와 대소문자는 유지한다.

이전 경로의 숨김 링크는 기존 세션용이다. 새 명령은 물리 경로를 쓴다. 기존 메인 경고는 11월 25일에 복구했다. 아래 단일 루트와 경고 미완료 기록은 당시 이력이다.

## 신규 워크트리 배치

새 워크트리의 Git 최상위는 <기존 저장소 루트>/worktrees/<저장소명>-<작업명> 그 자체이며, 소스는 그 바로 아래에 둔다.

2026-12-21 사용자 지침. 실행 위치를 안내할 때 Git 최상위 경로와 워크트리 등록 경로를 대조하고 해당 위치의 현재 브랜치를 확인한다. 워크트리 경로와 브랜치명을 별도 줄에 표시한다. 링크와 cd에는 실제 경로를 쓰고 브랜치의 -8 같은 번호를 폴더명에 임의로 붙이지 않는다. 정본은 codex-personal-context/SESSION_WORKFLOW.md의 Git Repository And Worktree Location이다.

2026-12-07 사용자 선택. Dentlink 작업 채팅은 Codex의 작업 폴더에 모은다. 각 작업은 지정한 전용 워크트리에서 수행한다. 메인이 정확한 경로를 전달하고 담당자는 실제 Git 최상위와 등록된 경로를 대조한 뒤 그 위치에서 파일 조회·수정, Git, 테스트, 서버 실행을 한다. 채팅 기본 경로는 유효한 Repository여도 되며, 사용자가 직접 요청할 때만 워크트리와 맞춘다. 평소 사용자에게 수동 경로 설정을 요청하지 않는다. 기존 세션은 그대로 둔다.


- 사용자 명시 지침 2026-11-25: 생성·이동·정리 등 모든 Git 관련 프로젝트/실제 checkout/worktree를 디바이스별 이미 쓰는 한곳에 모은다. 사무실 /Users/parkjongsun/Repository, 집은 실제 기존 ~/repository일 수 있다. 기존 경로·대소문자를 확인하고 다른 root를 만들지 않는다.
- ~/.codex/worktrees 등 숨김/임시/임의 경로를 최종 작업 위치로 사용하지 않는다. 툴 기본값으로 예외를 만들거나 symlink만 Repository에 두는 방식은 불가. 필수 도구가 임시 위치만 만들면 코드 편집·실행 전에 Git으로 이동하고 등록 경로를 확인한다.
- 이번 현재 3개 별도 웹 worktree도 Repository로 실제 이동하고, main에서 작업하던 라벨·스티커도 별도 worktree로 분리하도록 각 소유 세션에 지시한다. source main, HEAD/branch/index/dirty/untracked/ignored/env를 보존하고 이관 검증 뒤 정리한다. 원격/PR/배포 범위로 확대하지 않는다.
- 정본: codex-personal-context/SESSION_WORKFLOW.md의 Git Repository And Worktree Location, AGENTS.md. 세션 폴더 UI와 코드 checkout 경로는 별개다. 이 지침은 사용자만 명시적으로 변경할 수 있다.
- 11/25 당시 실제로 사라진 채팅 디렉터리 때문에 경고가 발생했다. 현재는 채팅 경로 자체가 유효하면 된다. 실제 경고를 해결할 때는 지원되는 도구를 이용하고, 빈 폴더나 symlink로 경고를 숨기거나 런타임 DB를 직접 수정하지 않는다.

## 2026-11-25 공식 신규 worktree 위치 설정 확인

- 공식 https://learn.chatgpt.com/docs/environments/git-worktrees FAQ에 Settings > Worktrees > Worktree root에서 managed worktree 생성 위치를 지정할 수 있다고 명시되어 있다. 향후 생성 위치 설정은 기존 /Users/parkjongsun/Repository로 맞추는 공식 UI부터 확인한다. 설치 앱의 항목 노출/설정 적용/실제 신규 생성 검증은 아직 하지 않았으며 CUA helper 시작 실패로 이번 턴 변경하지 않았다. 기존 채팅의 stale cwd 복구와는 별개다.
- 피드백 Amplitude 조사 세션 01a211d5-91e6-7a70-bfd6-a25bd4ed22dc는 사용자가 이번 조사만 예외 승인하여 기존 정상 프로젝트 cwd와 Repository 전용 worktree 명시 방식으로 시작했다. 상세 정본 projects/dentlink-feedback-amplitude-audit.md. 다른 신규 세션의 일괄 예외가 아니다.

## 2026-11-25 후속 적용 완료와 남은 메인 경고

- 공식 UI 설정 > Worktree > Worktree 루트에 /Users/parkjongsun/Repository를 입력하고 저장 성공 알림/값을 확인했다. 기존 세션/checkout 및 자동 삭제 설정은 보존. 다음 신규 생성에서 실제 경로/cwd 검증 필요.
- 앞으로 create_worktree는 담당 작업 세션에서 호출한다. 메인에서 대신 만들면 메인의 persisted cwd까지 바뀌고 이동/첨부 제거 후에도 옛 경로가 남을 수 있다. 일반 메인을 제품 worktree 준비용으로 사용하지 않는다.
- 메인 01a08f0c-2057-7852-ae8d-0cf950a91fd3 경고 복구는 미완료. cwd는 이전 숨김 feedback-amplitude-audit 경로이며 원래 관리 폴더 attach는 linked worktree가 아니라 거절됐다. runtime DB/옛 빈 폴더/symlink/다른 제품 연결/앱 재시작으로 우회하지 않았다. 정상 절대 workdir를 명시하여 도구 실행 중.
