---
name: project_release_cleanup_20261123
description: 11/23 릴리즈 병합·세션 보관 완료 후 최종 로컬 기본 브랜치와 메모리 정리
metadata:
  type: project
---

2026-11-23 사용자 요청으로 큰 릴리즈 이후 메모리·로컬 최종 정리를 완료했다.

- 웹 v1.94.0 PR4942→master96bdacda6, Office v2.2.5 PR361→main8d620786, Lab v1.0.6 PR54→main12cd290. 이번 메인 점검에서 실제 로컬/원격 기본 branch 일치, 각각 기본 checkout/로컬 branch 1개만 확인했다. 추가 작업 worktree나 feature/QA/release 로컬 branch 없음.
- Office Production 양OS v89·Lab 양OS v22 활성 완료 기록과 사용자 iOS 적용 확인 보존. 치과 기존 설치 OTA 미적용 원인은 미확정이다.
- 알림센터와 마케팅 동의 Codex 세션의 보관 목록을 확인했다. FE 메인·Studio·LBX 운영 홀드·별도 조사들은 유지한다.
- 웹 미추적 lab/scripts/i18n/service-account.json은 제거된 번역 시트 연동 인증용. 사용자 용도 판단/처리 위임 후 옛 코드 사용 경로·제거 커밋471e4032b·현재 참조 없음 확인, 파일/Finder메타/빈 폴더 삭제. 비밀 내용 열람/백업/원격 키 폐기 안 함. 세 저장소 모두 clean.
- 원격 branch/tag/PR, 기본 실행 env/의존성, 기존 복구 자료, Codex의 0B worktree 이름 메타데이터는 그대로. 이번 메인 정리에서 제품 tracked 코드·배포·외부 문서는 변경하지 않았다.
- 이전 단계별 삭제 목록·배포 증거는 Git 정본 projects/dentlink-fe.md와 projects/dentlink-unified-notification-center.md에 유지. 과거 release checkout 보존 문구는 현재 상태가 아니다.
- 다음 일반 작업은 웹 최신 origin/master·앱 최신 origin/main에서 시작. 보류/새 QA는 명시 요청 시에만, 자동 재개·폴링 없음.

- 사용자 후속 요청으로 env 변경도 대조: 웹 시트용 3키 제거만 확인, 신규 키/양앱 env 변경 없음. 필요한 로컬 파일 존재·웹 ignore 정상, 값은 팀 지침상 미검증/미변경. 공통 Post-Release Housekeeping 지침 보완. 정본 projects/dentlink-client-env-management.md.
