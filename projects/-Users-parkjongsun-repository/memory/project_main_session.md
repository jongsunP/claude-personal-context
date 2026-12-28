---
name: dentlink-fe-main-session
description: 에이전트별 Dentlink FE 메인세션 구조(2026-11-12 확정) — 사무실/집 Claude 메인 ID·폴더·역할·작업 세션 만드는 법·앱 설정
metadata:
  type: project
---

## 2026-12-24 DL-18097 기공소 웹 배송 정보 제보

상위 버그 DL-18096은 근거로만 유지한다. 사용자가 하위 DL-18097 담당을 Frankie로 변경했다. 전담 세션 `01a2a5dd-e2db-7e02-b33a-01037d9d17c7`에서 worktrees/dentlink-client-dl-18097 및 feat/DL-18097 기준으로 조사한다. projects/dentlink-remake-shipping-dl-18097.md 참조. Jira 자동 생성 하위가 다른 사람 담당이면 상위 번호를 대신 쓰지 말고 사용자와 담당부터 확인한다.

## 2026-12-21 DL-18051·18052 치과앱 신규 조사

배포 QA와 분리했다. 별도 작업 폴더 세션 `01a29763-611e-7003-9244-19a0b1e12716`에서 치과앱 origin/main 기준 feat/DL-18052, worktrees/dentlink-app-dl-18052로 Case Preference 푸시 첫 화면 오류부터 조사한다. 상세는 codex-personal-context/projects/dentlink-case-preference-dl-18052.md 참고.

## 2026-12-21 배포 QA 마감

[12/21 QA 최종 기록](codex-personal-context/projects/dentlink-release-qa-20261221.md) · 웹 #5117·#5118 릴리스 병합, DL-18048 완료·DL-18043 READY FOR QA. 사용자 확인으로 상용 외 배포 완료, 상용은 사용자 담당이며 미배포. 전용 워크트리 3개·로컬 QA 브랜치 4개 정리 완료. 이 전담 업무는 종료하고 신규 QA 요청 시 재개한다. 별도 보류 DL-18000·18001 유지.

## 2026-12-21 Dentlink FE 배포 전 정리

DL-17718 기공소앱 전용 워크트리는 제거했다. 상용 배포 전 보존한 로컬 `feat/DL-17718`과 `release/v1.1.1`은 배포 후 사용자가 별도로 정리를 요청할 때만 배포 반영·고유 변경·사용 여부를 확인하고 정리한다. 자동 추적이나 삭제는 하지 않는다.

개인 컨텍스트 main 505bdda, projects/dentlink-fe.md 및 SESSION_WORKFLOW.md 참고. 작업 폴더 세션 5개 보관, 메인 유지. 일반 폴더와 DL-18000·18001 제외. 최종 확인 시 파생 워크트리 0개. 로컬 파생 브랜치 20개 정리, 원본 기능·릴리즈 브랜치는 보존. DL-17765 환경 파일 별도 보존 여부는 미확인. Repository/ 아래 원본, worktrees/<repo>-<task>/ 바로 아래 소스. 세션 보관 후에도 실제 경로와 빈 상위 폴더를 확인한다.
담당 62건 중 DL-18045만 READY FOR QA, 나머지 완료. 배포는 사용자가 담당한다. 점검 시 기공소앱 v1.1.1 원격 1b5a876(#84)이 로컬 0c64eae보다 한 커밋 앞섰다. 실배포 여부와 최신 커밋은 재개 시 재확인한다. 후속 QA는 해당 제품의 실제 배포 기준에서 새로 분기한다. 상용 전 정리 시 원본·배포 경로와 재현이 불확실한 로컬 설정은 보호하고 Git 등록·실제 경로를 모두 확인한다.

## 12/21 배포 전 확인 · FE 검토 완료

[DL-18036](https://innovaid.atlassian.net/browse/DL-18036) · 치과 웹 DL-18044·앱 DL-18045 권한별 FE 검토 완료. 정상 응답 기준 추가 개발 없음. 사용자가 앱 멤버 병원명 미노출을 확인했고 배포는 직접 진행한다. [DL-18046](https://innovaid.atlassian.net/browse/DL-18046)은 Jira 완료. 상용 반영 완료로 간주하지 않는다. 상세 기록은 codex-personal-context/projects/dentlink-notification-member-dl-18044.md 참조.

- 사용자가 [ISV 배너](https://innovaidhq.slack.com/archives/C09613TBE5A/p1797580522397239)를 올렸다. CDN PNG 응답 200, 814004바이트(10:42 KST).
- [금요일 14:38 심사 준비 안내](https://innovaidhq.slack.com/archives/C09613TBE5A/p1797572334187149) 후 19:13 [#395](https://github.com/Innvoaid/dentlink-app/pull/395)가 병합됐다. 오늘 release/v2.2.7 d085483c의 직전 커밋은 cf6f8401. [10:22 STG](https://innovaidhq.slack.com/archives/C0CC487CPRQ/p1797816143325809)는 같은 릴리즈의 ISV QA(iOS v368·Android v367). 정확한 빌드 SHA가 없고 번들 조회는 403. 당시 양 OS 상용 OTA는 2.2.6 v91. 중복 배포가 필요하다는 근거는 없다. DL-18036에는 웹 버전만 지정됐고 앱 하위 수정 버전은 비어 있다.
- 웹 release/v1.97.0 60fa529d3과 stage b2dd00f4d 트리 동일. 치과·어드민 12/21, 기공소 12/18 STG Actions 성공. 기공소앱 release/v1.1.1 0c64eae STG iOS v97·Android v96, 양쪽 상용 v24. 오늘 세 버전 모두 Jira 미출시. codex-personal-context/projects/work-todo-checkpoint.md.

## 작업 세션 배정 우선순위

Dentlink FE는 작은 일도 메인과 분리하는 것을 우선한다. 이미 맡긴 기능의 후속은 기존 작업 세션에서 잇는다. 명확하고 아주 간단한 단일 제품 작업만 메인 직접 처리도 가능하다. 웹·앱 등 여러 제품에 걸친 업무를 배정받으면 별도 요청 없이 동일 기능당 작업 세션 하나에서 함께 맡고, 제품별 Git·검증·PR·배포는 구분한다. 조사·구현 승인 범위와 Jira 링크만 받은 경우의 확인 절차는 유지한다.

## Codex 신규 세션 실행 권한

작업 폴더의 새 대화는 생성 시점 메인의 모델·추론과 실행 권한·승인 정책을 맞춘다. 생성 도구에서 직접 지정할 수 없으면 첫 지시문에 기대값을 전달하고 첫 명령 전에 실제 적용값을 대조한다. 다르면 같은 대화에서 조정하거나 필요한 조치를 한 번만 안내한다. 별도 작업 승인과 화면 사용 규칙은 유지한다. DL-18044는 기존 실행 동안 권한 요청이 반복됐고 설정 변경 후 다음 두 실행에서 메인과 같은 전체 접근·never를 확인했다. 정본은 codex-personal-context/AI_WORKFLOW.md의 New Session Permission Matching.

## DL-18036 · 치과 알림 설정 멤버 권한 병원 노출 인계

[상위 DL-18036](https://innovaid.atlassian.net/browse/DL-18036)의 [담당 하위 DL-18044](https://innovaid.atlassian.net/browse/DL-18044)는 작업 폴더의 전용 세션 `01a2888c-e8df-7953-8225-02af693f6a57`에서 진행한다. 접수 시 웹·앱 통합 카드였다. 메인과 동일한 모델·추론 및 지시 전달을 확인했다. 먼저 웹·치과앱·기공소앱의 실제 영향 범위를 비교하고, 필요한 제품만 별도 워크트리에서 구현·검증·푸시 후 PR까지 진행한다. PR 대상은 웹 v1.97.0, 치과앱 v2.2.7, 기공소앱 v1.1.1이다. 이번 위임에 병합과 배포는 포함되지 않는다.

2026-12-04 Codex 메인 인계: 기존 Notion 페이지의 API 조회 사전조사는 전용 대화 `01a24052-ec82-7011-8e21-6896946b7c1e`에서 진행한다. 대상 페이지와 읽을 내용은 사용자 확인 대기. 작업 경로는 `codex-personal-context/projects/dentlink-fe.md`에 기록했다.

2026-11-12 사용자 확정: 에이전트(사무실 Codex, 사무실 Claude Code, 집 Codex, 집 Claude Code, 이후 추가분)마다 **메인세션은 하나**이고 각자 따로 운영한다. 메인끼리 메시지·통제 없음. 공통 기록은 codex-personal-context에만, 회사 저장소(`~/.codex`, `~/.claude`)에는 그 에이전트 실행에 필요한 것만 둔다. 정본은 codex `projects/dentlink-fe.md` Session Ownership.

| 에이전트 | 메인세션 | 폴더 |
| --- | --- | --- |
| 사무실 Claude | "Dentlink FE 메인세션 (사무실 Claude)" `local_322c0b9d-e807-4b1c-ad23-416fd7d5b025` (11-12 지정, dentlink-app 폴더에서 옮김) | `/Users/parkjongsun/Repository` |
| 집 Claude | "Dentlink FE 메인세션" `local_ee66b909-c034-43a9-af56-066bf4ace9c5` (11-11 지정) | `/Users/parkjongsun/repository` |
| 사무실 Codex | 메인세션 `01a08f0c-…` | `Documents/ChatGPT/메인 프로젝트` |
| 집 Codex | 미지정 | — |

**Why:** 사용자는 메인을 접수·조율 중심으로 두고 구현은 기능별 세션에 맡기는 Codex 시절 운영을 원하고, 기기·에이전트가 늘어도 기록은 개인 Git 저장소 하나로 모으려 한다.

**How to apply:**
- macOS 대소문자 무시로 사무실 `Repository`와 집 `repository`는 같은 메모리 폴더 키(`-Users-parkjongsun-repository/memory`)를 쓴다. 웹 폴더 키 `-Users-parkjongsun-repository-dentlink-client/memory`는 여기로 연결된 링크.
- 작업 세션(기능 담당, 메인과 분리): Git으로 `feat/<Jira>` 브랜치·worktree를 직접 만든 뒤 `start_session`(`cwd`=`~/Repository`(2026-11-20 변경, worktree 절대경로는 브리프에 명시), `use_worktree: false`, `model`·`effort` 생략=메인 상속). 만든 뒤 `get_session`으로 모델 확인하고 바로 `detach_session`으로 top-level 분리(메인에 자동 알림 안 오게). 넘긴 뒤 폴링 금지(완료 알림은 앱이 줌).
- 앱 설정(계정/기기): 브랜치 접두어 `feat`, 새 세션 Remote Control 연결 켬(사무실은 11-12 설정). 새 세션 기본 모델 설정은 `claude-sonnet-4-6`이라 작업 세션 모델은 반드시 상속으로.
- 메인세션은 보관하지 않는다. "정리하고 대기"는 기록 저장 후 대기 의미.
- 동기화·기록 시점은 [[record-to-both-claude-and-codex-context]].
- 메인은 메인 폴더 아래 모든 프로젝트를 직접 읽기·수정·Git·빌드·실행할 수 있다. 구현은 기본 작업 세션, 수정 전 대상 repo·브랜치·worktree 확인, 각 repo CLAUDE.md 적용.
- **에이전트 전달함(2026-11-12, 방향 무관: Codex↔Claude·기기 간·모든 에이전트):** 사용자가 "다른 에이전트도 이렇게 하래"라고 하면 codex `AGENT_INBOX.md`의 그 에이전트 섹션에 남긴다. 동기화 때 내 섹션·"모든 에이전트"의 `열림` 항목을 적용하고 완료 표시. 남긴 것: 집 Claude(메인 폴더 아래 전체 제어 방식), 사무실 Codex(pull+setup-local-codex.sh), 집 Codex(사용 시 메인 지정), 모든 에이전트(11-12 구조·시점 확인).

- **2026-11-12 사용자 지시:** 메인은 특정 작업에 묶지 않는 일반 메인(세션 PR 표시도 해제). 기능별 분리된 작업 세션을 둔다 — 통합알림센터는 `local_62b33d4f-d04d-4faa-8d55-5db9ceefc994`("Dentlink 알림센터 (작업 세션)", top-level)이 전체 담당(보관 안 함). 이름만 바꾸는 게 아니라 실제로 알림센터 요청은 그 세션으로 보낸다. 넘긴 뒤 추적·폴링 금지, 완료 알림이 오면 간단히 전달(재검증은 사용자가 요청할 때만).
- **역할 재확인(사용자 2026-11-12):** 메인은 말 그대로 작업을 총괄하는 세션이다. 새 작업 접수(분류 후 해당 분리된 작업 세션 또는 새 작업 세션으로)나 작업 지침 업데이트 요청이 올 때 움직이고, 그 외에는 정리·기록 후 대기한다.

관련: [[codex-guidelines-adopted]], [[local-repo-setup-status]], [[user-environment]]
