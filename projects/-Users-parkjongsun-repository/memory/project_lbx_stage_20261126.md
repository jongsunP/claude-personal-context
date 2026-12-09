---
name: LBX 최종 배포 및 마감
description: 1.96.1 세 환경 배포, 로컬 전용 자원 정리 및 후속 작업 재개 기준
type: project
---

- 정본: /Users/parkjongsun/Repository/codex-personal-context/projects/dentlink-client-lbx.md.
- 원본 feature/DL-16387@5237f2c6d: 최신 master023057ab6 병합, LBX 기능 및 기존 master 타입 유지. 누락된 원본 LBX DTO10개 복원. 원격 push 완료.
- 별도 feat/DL-16387-stage-20261126@4ff9816c6에서 stage9aef3b3cf 통합. PR https://github.com/Innvoaid/dentlink-client/pull/4966 MERGED(14:06:19 KST), merge c2c9d51743ec8b11aac92cf80610e5e45023f3fd. 사용자가 배포 완료 보고; Actions/실서비스 별도 검증 없음. stage 대비 LBX20파일만 변경(Admin11/shared9), source/master와 동일 patch. Admin 자동 배포 경로 조건 확인; stage에 LBX가 없어 삭제/재생성 불필요.
- 원본·전달 타입/정상 hooks·합성7/7·E2E 정적 가드 통과. 실제 E2E/API·배포는 실행하지 않음.
- 운영 릴리즈 홀드. 사용자 merge/deploy 완료. 앞으로 릴리즈 없이 DEV/STG 배포가 필요하면 사용자 요청 후 별도 전달 준비. 원본은 향후 master 업데이트 기준으로 보존, stage 이력 역병합 금지. 자동 모니터링 없음.
- LBX worktree /Users/parkjongsun/Repository/dentlink-client-lbx/dentlink-client 에서 원본 checkout으로 복귀.

## 11/30 최종 상태

PR #4998 stage 병합 및 해당 커밋 Admin Stage 배포 성공. 운영 보류, 원본 유지. 정본 projects/dentlink-client-lbx.md.

## PR #4998 준비 당시

[PR #4998](https://github.com/Innvoaid/dentlink-client/pull/4998)은 원본 `feature/DL-16387@5237f2c6d`에서 `stage@ed26d6059`로 직접 열었다. GitHub에서 OPEN·MERGEABLE, Admin 11개와 공용 9개를 확인했다. 기존 stage에 LBX 변경만 적용되는 것을 검증했고, 원본 자동 삭제 설정은 꺼져 있다. 별도 브랜치나 stage 초기화 없이 준비했다. 어드민 자동 배포 조건과 E2E 정적 가드를 통과했다. 다음 단계는 사용자 병합·배포이며 운영 릴리즈는 보류한다.


- 2026-12-04 원본 feature/DL-16387@0b8405672에 master@63be5b99e 병합 및 픽업 입력 DLOS 전환 후 push. 배송 목록 표와 Baby·Mother는 기존 DLOS. PR #5021 원본 → stage OPEN·MERGEABLE, Admin 11/shared 모델 5, 어드민 배포 트리거 확인. 테스트 8개 통과. 2026-12-04 LBX 픽업 DLOS 보완을 포함한 PR #5021은 11:45 KST에 stage로 병합됨(8cba99e08). 사용자가 어드민 스테이징 배포 완료를 확인함. 운영 적용은 보류. 원본 feature/DL-16387@0b8405672는 로컬·원격 일치, 기존 워크트리 clean. 다음 요청 시 이 원본에서 재개.

## 현재 체크포인트 — 2026-12-08 운영 기공소 고정 및 master 대상 Draft PR

원본 `feature/DL-16387@798cc800a`에 `origin/master@d55ad8dd4`를 병합했다. 배송 필터 충돌은 기공사 검색과 LBX 스위치의 편집 값이 모두 유지되도록 해결했다. [DL-17121](https://innovaid.atlassian.net/browse/DL-17121)에 따라 운영에서 Baby·픽업의 IDS (129) 선택을 잠그고 표시·조회·제출에 같은 고정값을 사용한다. 개발·스테이징에서는 선택한 기공소 ID를 사용한다. 세 환경 × 두 폼의 모의 API 검사, Clinic·Lab·Admin 타입 검사, push 훅과 E2E 정적 가드를 통과했다.

[Draft PR #5037](https://github.com/Innvoaid/dentlink-client/pull/5037)은 원본에서 master로 열었으며 [CodeRabbit 전체 리뷰](https://github.com/Innvoaid/dentlink-client/pull/5037#issuecomment-7502766444)를 요청했다. Jira 하위 카드는 Ready for Deploy. 이번 변경은 원본에만 푸시했고, 마지막 사용자 확인 어드민 스테이징 배포는 12월 4일 PR #5021이다. 운영 배포는 보류 중이다.

2026-12-08 CodeRabbit 리뷰 후속. PR #5037의 지적 6건을 원본 feature/DL-16387@1ef6f78ee에 반영하고 푸시했다. 배송 조회 페이지 종료 조건, 배송 필터 포커스, 픽업 주말 날짜·전화번호 검증, 세 폼 제출 오류 초기화 및 DLOS 달력 Escape를 보완했다. DateField 18개, 세 환경의 모의 폼·페이지 조회 15개 및 필터 포커스 1개 통과. 세 서비스 타입 검사와 푸시 훅 통과, 린트 경고만 있음. 리뷰 댓글 6개에 답변·해결 후 미해결 0건 확인. master 대상 Draft 및 운영 보류 유지. 다음 단계는 사용자 검토 또는 별도 배포 요청이다.

## 현재 체크포인트 — 2026-12-08 release/v1.96.1 대상 검토

[PR #5037](https://github.com/Innvoaid/dentlink-client/pull/5037)은 사용자 retarget 및 Ready for review 후 원본 feature/DL-16387@15a54f4c3 → release/v1.96.1이다. 사용자 선택으로 Admin만 1.96.1, Clinic·Lab은 1.95.0 유지. 공용 DLOS DateField 변경에 따른 lockstep 규칙으로 icons·DLDS·DLOS 버전만 0.1.12로 함께 갱신했다. 최종 GitHub verify 및 guard 통과, publish는 PR이라 skipped. 확인 당시 CodeRabbit 재검토 진행·리뷰 승인 대기. 병합·배포는 사용자 결정.

사이드이펙트 검토: Admin·Lab의 DLOS 날짜 입력 사용처와 별도 DLDS 날짜 입력을 구분했다. 공용 DateField·Calendar·Dialog·ComboBox 51건, 어드민 날짜·시간 입력과 Lab 밀링센터 재료 입고 유효기간 셀을 포함한 실제 컴포넌트/모의 API 검사 8건을 각 환경에서 통과했다. 과거 로컬 합성 설정의 development 강제 덮어쓰기를 발견해 외부 검사 설정에서 제거하고 환경값을 대조한 뒤 개발·스테이징·운영을 각각 재검증했다. CRM 편집기 Escape 캡처는 기존 동작. 배포 화면 E2E는 수행하지 않았다.

12월 8일 후속 리뷰. PR #5037의 Mother 번호 조회가 업무 오류를 빈 목록으로 표시하는 문제를 재현했다. 원본 feature/DL-16387@aacc8c302에 LBX 조회 응답 코드 검사를 추가해 푸시했다. Baby·Mother 모달의 업무/네트워크 오류, 정상 빈 목록, 재조회 성공 후 선택 복구를 검증했고, 오피스·기공소·픽업 대상 조회에도 동일한 업무 오류가 재현되어 함께 적용했다. 로컬 모의 API 테스트 17개와 타입·푸시 검사 통과. [리뷰 답변](https://github.com/Innvoaid/dentlink-client/pull/5037#discussion_r4835274155) 후 미해결 0건, PR OPEN·필수 승인 대기. 병합은 사용자가 진행한다.

[PR #5037](https://github.com/Innvoaid/dentlink-client/pull/5037)이 12월 8일 11:54 KST에 release/v1.96.1로 병합됐다. GitHub의 병합 커밋 74efd2d7b와 동일한 원격 릴리즈 HEAD를 확인했다. 어드민 1.96.1 배포 완료는 사용자가 확인했다. 원본 feature/DL-16387은 로컬·원격 모두 aacc8c302이며 기존 워크트리는 깨끗하다. 후속 작업은 사용자가 문제를 알려주면 이 원본과 병합 커밋을 기준으로 재개한다.
- 2026-12-08 후속. DEV 백엔드 #2808에 맞춰 어드민 Baby·Mother 드롭다운에서 useIntersectionObserver 무한 스크롤로 10건씩 조회한다. 원본 feature/DL-16387@dde229207, 릴리즈 전달 feat/DL-16387-mother-pagination@79c9b1de5, Draft PR https://github.com/Innvoaid/dentlink-client/pull/5043 → release/v1.96.1. 모의 테스트 21건씩 및 Chromium 10→20→23건 확인. 후속분 미병합·미배포.
- 2026-12-08. LBX Baby·Mother 생성 모달의 Mother 번호 무한 스크롤 PR #5043이 15:23 KST에 release/v1.96.1로 병합됐다(7168511c3). 재배포 완료는 사용자 확인. 원본 feature/DL-16387@dde229207과 릴리즈 파일 트리가 일치한다. 병합된 로컬 전달 브랜치만 정리했고 원격과 원본 워크트리는 유지했다. 후속 요청까지 대기.
- 2026-12-08 최종 마감. 사용자 확인으로 release/v1.96.1의 LBX 후속 PR #5043까지 개발·스테이징·상용 모두 배포 완료. 원본 feature/DL-16387 유지. 남은 작업 없음.
- LBX 최종 마감(2026-12-08). 사용자 확인으로 release/v1.96.1 기준 개발·스테이징·상용 배포 완료. PR #5037, #5043. 원격 원본 feature/DL-16387@dde229207과 릴리즈 병합 7168511c3의 파일 트리 일치 확인. 전용 로컬 원본·전달 브랜치 및 워크트리 제거, 원격 브랜치 유지. 현재 업무 목록에서 제외. 후속 이슈는 메인에서 projects/dentlink-client-lbx.md와 최신 Git 상태를 확인해 새로 시작한다.
