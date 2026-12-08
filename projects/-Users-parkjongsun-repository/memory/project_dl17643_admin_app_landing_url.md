# DL-17650 — 관리자 앱 랜딩 URL 표시 (DL-17643 댓글 후속)

## 현재 상태 — 2026-11-27 최종 정리·메모리 동기화·대기

- 사용자가 PR4990 병합·배포 완료에 이어 Jira 카드 상태도 직접 변경했다고 확인했다. 정확한 최종 Jira 상태명과 배포 환경은 별도로 조회하지 않았으며 사용자 완료 확인으로 기록한다. 아래 Ready for Deploy는 이전 직접 관찰 상태로, 현재 상태로 해석하지 않는다.
- “정리하고 메모리하고 대기” 요청에 따라 작업을 마감한다. DL-17650 앱 랜딩 URL 표시 및 DL-17644 회원 상세 읽음 표시의 구현·PR 기록이 보존됐고, DL-17644 병합·배포·Jira 상태 정리는 사용자 확인으로 완료됐다. 남은 승인된 작업 없음.
- 최종 로컬 확인: 기존 worktree `/Users/parkjongsun/Repository/dentlink-client-dl-17643-app-landing-url/dentlink-client`, branch `feat/DL-17644`, HEAD `d745b8626c2fe89ce3d29ba096b48d46f4086b05`, clean. 작업 폴더·브랜치를 보존한다. 제품 코드/원격 branch 삭제, archive, 추가 Jira 쓰기는 하지 않는다.
- 사용자 검증 생략 유지. 실제 화면/실응답 검증, 리뷰·CI·배포 모니터링, 메인 세션 보고 없이 다음 명시 요청까지 대기한다. 재개 시 이 체크포인트에서 요청 범위에 필요한 현재 상태만 확인한다.
- 개인 Git 정본과 Claude 메모리에 동일 마감 내용을 반영하고, Codex 보조 메모리에는 별도 업데이트 노트를 남긴다.

## 이전 상태 — 2026-11-27 사용자 병합·배포 완료 확인

- 사용자가 “머지 및 배포했음”으로 DL-17644 / PR4990의 병합·배포 완료를 알려 주었다. 사용자 확인 기준으로 완료 기록한다. 배포 환경·배포 SHA·실제 화면 동작은 이번 턴에 독립 확인하지 않았으며 추정하지 않는다.
- 구현·커밋·push·PR·Jira 정리에 이어 사용자 병합·배포까지 완료. 추가 구현 요청이나 남은 승인된 실행 없음. 검증 생략 지시 유지, 자동 GitHub/CI/서버 조회·테스트·리뷰 추적 없이 대기한다.
- 기존 worktree와 feat/DL-17644는 유지한다. 제품 Git·Jira를 이번 턴에 변경하지 않았으며, Jira의 마지막 직접 확인 상태는 Ready for Deploy이다. 다음 명시 요청 때 필요한 상태만 갱신한다.

## 이전 상태 — 2026-11-27 DL-17644 커밋·푸시·PR 및 Jira 정리 완료

- 사용자 “커밋푸쉬 PR 진행해줘”, “지라도 상태 및 제목등 정리 다시해줘” 승인으로 진행했다.
- 제품 commit `d745b8626c2fe89ce3d29ba096b48d46f4086b05` (`fix: 회원 상세 알림 타임라인 읽음 여부 표시`), branch `feat/DL-17644`, 원격 동일·clean. [PR4990](https://github.com/Innvoaid/dentlink-client/pull/4990): `feat/DL-17644` → `release/v1.95.0`, 일반 OPEN, 한 파일 +3/-6. 같은 checkout/cwd 유지. 병합·배포 없음.
- 사용자 검증 생략에 따라 commit/push 명령에만 HUSKY=0 적용. E2E 가드 SKIPPED 기록 및 PR 생성 전 마커 검사 통과. 타입·테스트·브라우저 실검증을 수행했다는 의미는 아니며, 미실행 항목을 PR 본문에 명시했다.
- DL-17644 제목을 `[FE] 관리자 회원 상세 알림 읽음 여부 표시`로 정리하고, 관리자 웹 범위·기대 표시·별도 DL-17650 구분을 본문에 반영했다. 기존 요청과 두 첨부 이미지는 보존했다. HTML 도구가 목록 내부 이미지를 누락하는 문제가 있어, 원래 media ID 그대로 최상위 figure로 복원했고 반환 HTML에서 두 참조를 확인했다. ADF 형식은 도구 안내와 달리 현재 connector schema가 거절하여 사용하지 않았다.
- 상태는 개발 완료 transition12에 따라 `Ready for Deploy`. [댓글45394](https://innovaid.atlassian.net/browse/DL-17644?focusedCommentId=45394)에 PR·변경 결과·미병합/미배포·검증 생략 기록. Frankie 담당·상위 DL-17643 관계는 유지, 다른 카드·상위 본문/댓글 무변경.
- 남은 일: PR 리뷰/병합 및 배포는 별도 요청 시 진행. 자동 리뷰/CI/배포 폴링 없음.

## 이전 상태 — 2026-11-27 DL-17644 읽음 표시 로컬 구현 완료

- 사용자 지시로 상위 DL-17643 및 하위 DL-17644/17648/17650을 읽기 전용 확인한 뒤, “작업 진행해줘”에 따라 FE 읽음 표시를 구현했다. Jira 본문·댓글·부모 관계는 변경하지 않았다.
- Jira 근거: DL-17643 댓글45392(Leo, 11/27 18:32 KST)는 알림 로그 메뉴와 유저 상세 알림 히스토리 모두 BE 반영 완료라고 확인한다. DL-17648은 완료. Frankie 담당 DL-17644 본문에는 읽음 상태 업데이트와 앱푸시 SENT 대신 읽음 표시가 있고, 댓글45359는 회원 상세 발송 이력에도 적용 검토를 요청한다. 본문 첨부32064/32063을 직접 열어 두 화면 모두 회원 상세 Activity timeline임을 확인했다. 서버 완료 댓글과 실제 환경 응답 관찰은 구분한다.
- 기존 PR4969는 GitHub 직접 조회 결과 11/26 18:25:52 KST 병합 완료(merge 4aeb7beef04d6364a0fe539497b14d8e7f0189ba). 아래 11/26의 미병합 기록은 당시 상태다.
- 같은 worktree·채팅 cwd를 유지하고, 별도 미완료 FE 카드용 `feat/DL-17644`를 최신 `origin/release/v1.95.0@64fbf80fb8c7464dbb56784b4c8e4a482826df7b`에서 생성했다. 동일 로컬/원격 브랜치 및 다른 worktree 소유 없음 확인. 기존 feat/DL-17650 보존. 새 branch의 release 추적 설정은 제거하여 의도치 않은 release push를 방지했다.
- 현재 제품 변경은 `admin/src/components/CRM/CrmNotificationTimeline.tsx` 한 파일, 미커밋이다. 앱푸시 `push.status` 대신 `formatMessageReadStatus(push.isRead)`를 표시하고 웹알림도 같은 기존 함수를 재사용한다. boolean true=읽음, false=안읽음, 누락/null/비boolean='-'. 기존 표시 위치·스타일과 그 외 메시지 상태는 유지한다.
- release의 알림 로그 목록에는 웹/앱푸시 읽음 여부·읽음일시가 이미 있어 추가 수정하지 않았다. 타입과 API 호출 경로도 기존 것으로 충분하다. 웹알림의 정상 boolean 표시는 원래 있었으므로 이번 수정이 BE의 읽음 상태 갱신 자체를 해결했다는 주장은 하지 않는다.
- 사용자 “e2e나 검증 그냥 넘겨줘” 지시를 유지해 E2E·타입/정적 검사·브라우저·실응답 확인을 실행하지 않았다. 변경 diff와 호출 경로만 읽었다. 제품 커밋·push·PR 생성·병합·배포는 하지 않았다. DL-17650의 기존 PR 승인과 이번 새 카드 범위를 구분한다.
- 다음 시작점: 같은 checkout의 feat/DL-17644에 로컬 수정이 있다. 사용자 후속 지시에 따라 이 변경의 commit/push 및 release/v1.95.0 대상 PR을 진행한다. 테스트 생략 유지, 자동 모니터링 없음.

## 이전 — 2026-11-26 구현·PR·리뷰 완료, 정리·대기

- 사용자 “메모리하고 정리하고 대기”에 따라 마감. PR4969·HEAD5b06dc1·feat/DL-17650 보존, 리뷰 마감 재확인 미해결0건. 이번 저장 턴 외부 재조회 없음. 미병합 PR 후속용 worktree/env/branch 유지, archive/삭제 없음. 병합·배포·STG 실응답/화면/CSV 확인은 미실행. 추가 검증 생략 유지, 자동 모니터링/메인 전달 없이 다음 명시 지시 대기.

- 11/26 CodeRabbit PR4969 리뷰1건 검토·resolve 완료. 빈값 표시 지적은 오탐: 실제 DLOS dataList.utils.ts의 isBlank/formatCellText가 null/undefined/빈문자열·공백을 이미 '-' 처리하며 레거시 DataTableRow 후처리도 동일. 근거 회신4704932731, thread PRRT_kwDOJnA7-868QPE4 resolve. 코드/HEAD5b06dc1 유지, 사용자 검증 생략 지시에 따라 추가 테스트/화면 실행 없음. 병합/배포 미실행.

- 사용자 생성 카드 DL-17650으로 브랜치 rename: `feat/DL-17650`. 사용자 확인대로 release/v1.95.0@e5a880cb1 기반으로 정렬한 뒤 같은 release 대상 [PR4969](https://github.com/Innvoaid/dentlink-client/pull/4969) 생성. Commit `5b06dc1624bfd3cede405b5963f3eca06f31cc8a` push 완료, 일반 Open PR, 두 파일6줄만 추가, merge/deploy 없음.
- 기존 랜딩 URL 바로 옆에 앱 랜딩 URL 텍스트 열260px + FE 파생 타입의 appLandingUrl?:string. 빈 값은 기존 '-', CSV 동일 열 자동 포함. 읽음일시/이벤트 코드 유지. 생성 타입/API/native/공통 표 변경 없음.
- Clinic/Lab/Admin 타입·DLOS·포맷 통과. E2E 정적 영향 NO_IMPACT 완료. 이후 사용자 “e2e나 검증 그냥 넘겨줘” 지시로 push hook 중 coverage를 SIGINT 중단하고 HUSKY=0을 push 1회에만 적용. 추가 검증/E2E 실실행/실응답·브라우저·CSV 확인은 하지 않는다.
- 동일 worktree/채팅 cwd 유지. offline 의존성 설치 및 ignored next-env.d.ts 생성만 로컬 준비. Jira DL-17650 댓글45365에 결과/PR/검증 한계 기록, 카드 상태·상위 댓글 무변경. 개인 정본 projects/dentlink-admin-app-landing-url-dl-17643.md 업데이트. 다음 요청 전 대기, 자동 폴링 없음.

## 최초 조사 이력 — 이후 상태는 위 현재 기록 우선

- 2026-11-26 사용자 요청: https://innovaid.atlassian.net/browse/DL-17643?focusedCommentId=45364 만 별도 세션·worktree에서 먼저 확인한다. 댓글은 관리자 `/notifications/web`에 이미 제공되는 `appLandingUrl`도 표시해 달라는 내용이다. 데이터 제공 여부와 현재 표시 구조는 담당 세션에서 확인한다.
- 신규 세션: `01a2169c-f4aa-7d40-a5cf-1141de706c9a`, 관리자 앱 랜딩 URL 표시 · DL-17643 후속. 메인 현행 gpt-6-astra / xhigh로 생성.
- 새 세션이 최신 origin/master 기준 Repository 아래 web worktree와 `feat/DL-17643-app-landing-url` 브랜치를 준비한다. 기존 주 checkout/타 작업을 전환하지 않는다. 초기 준비/조사만 승인, 구현·commit/push/PR·Jira 변경·배포는 후속 지시 대기.
- 상위의 읽음 표시 개선, 전체 알림센터/앱 작업은 제외. 기존 DL-16140 PR #4953 접점만 필요시 확인한다. 사용자에게 담당 세션이 직접 보고하고 메인은 폴링하지 않는다.
- 2026-11-26 담당 Codex 준비·조사 완료: worktree `/Users/parkjongsun/Repository/dentlink-client-dl-17643-app-landing-url/dentlink-client`, `feat/DL-17643-app-landing-url@023057ab6` (최신 origin/master에서 시작). 실제 폴더·Git 등록·persisted cwd 일치, gpt-6-astra/xhigh 실제 turn 확인, env6개 opaque 복사·대조. 제품 clean, 설치/서버/테스트/제품 코드 수정·커밋·푸시/Jira 쓰기 없음. 개인 정본 `5f4b6b3` commit/push 완료.
- 기존 웹 알림 표에는 landingUrl만 있고 소비 DTO에도 appLandingUrl이 없다. 11/26 DEV Swagger HTTP200의 NotificationListAdminDto에는 appLandingUrl:string(필수/nullable 미선언)이 확인됐다. API는 res.data를 그대로 전달하므로 필드가 내려와도 표에는 안 보이는 구조다. STG 실응답은 관리자 인증 부재로 미확인이며 서버 명세와 실제 값 관찰을 구분한다.
- 사용자 후속 요청대로 조사 우선·구현 대기. 최소안은 FE 파생 타입에 선택 string 추가 + 기존 랜딩 URL 바로 옆에 앱 랜딩 URL 텍스트 열(260px) 추가, 빈 값은 기존 '-' 처리. 같은 columns를 쓰는 CSV에도 자동 포함. 생성 파일 손수정·호출/발송/딥링크/읽음 정책 변경 없음.
- PR4953은 별도 정본 최신 기록상 release/v1.95.0 병합 완료. release의 같은 컬럼/타입 접점만 확인했고 이번 표시 추가에 해당 변경을 선행 merge할 필요는 없다. 다른 worktree 무수정.
- 정본: codex-personal-context/projects/dentlink-admin-app-landing-url-dl-17643.md. 메인의 projects/dentlink-fe.md 인계 항목은 동시 편집하지 않았다. 다음 구현 지시 전 대기.
