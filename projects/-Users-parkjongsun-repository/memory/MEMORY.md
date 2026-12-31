- 2026-12-31 사무실 Mac. Dentlink와 회사 worktrees는 `~/Repository`에 유지합니다. 회사도 공통 지침과 기록은 비공개 `~/Repository-personal/codex-personal-context` 하나에 씁니다. Codex의 작업 폴더와 일반 폴더는 같은 cwd를 쓰므로 프로젝트 ID를 구분합니다. 회사와 ASJ의 신규 세션에서 경로·권한·공통 기록 읽기와 쓰기를 확인했습니다. 과거 링크는 기존 세션용입니다.
- [12/29 FE 발표 자료 3D](https://app.notion.com/445ce072e82f8181a62dc95c917b8f42) 정리 완료. WebGL·Three.js에서 Unity 웹 실행과 React Native 연동으로 이어지는 개념을 다뤘습니다. 원본 기공물 파일을 유지한 채 캡처에 3D 표시를 더하는 방법과 Isaac Sim 현장 활용은 발표용 아이디어입니다.
- [12/28 STG E2E 실패 원인](project_stg_e2e_fail_20261228.md) — STG 카테고리 이름 변경(서버 데이터), FE 회귀 아님. E2E 수정 PR #5160 release/v1.98.0 병합. 12/31 1.98.0 재확인 결과 카테고리 관련 이상 없음. 신정 픽업 실패는 기존 문제라 두기로 함. 작업본 정리 완료
- [DL-18097 기공소 웹 리메이크 배송 정보](project_dl18097_remake_shipping.md) — 웹 DL-18097·앱 DL-18099 디자인 진행 중·제작 대기 중 등록된 출고 예정일 유지. 로컬 수정, 검증 완료. 미커밋.
- [DL-18051 치과앱 Case Preference 소개 화면](project_dl18052_case_preference.md) — DL-18052 개발 마감. 스테이징 양 OS 직접 진입 정상, PM이 QA 상태 관리. 상용 미확인, 전용 로컬 작업본 정리 완료.
- [DL-18036 치과 알림 설정 멤버 병원명](project_dl18044_notification_member.md) — 웹 DL-18044·앱 DL-18045 작업 이력.
- [기공소 주문 상세 DL-17717·DL-17718, DL-17876 Amplitude 특이사항](project_dl17717_lab_order_detail.md) — 12/17 기공소 주문 상세 FE 조치 완료. 웹 #5104 병합·사용자 배포, 앱 #81 병합·스테이징 및 개발 CodePush 활성화. QA 대기 9건, 추가 요청 시 재개. 피드백 배치는 DL-17935 최종, DL-17988 재발 시 별도 이슈로 분리. 링크톡 스티키 별도 보관.
- [Dentlink 앱 배포 명령과 기공소 개발 iOS 서명](feedback_dentlink_app_delivery_scripts.md) — 지정 Yarn 스크립트로 한 건씩 배포한다. Match 성공 후 아카이브 서명 불일치 시 빌드 한정 프로필 지정 절차를 확인한다.
- [DL-17594 기공소 가입 주소 검색](project_dl17594_lab_signup_postcode.md) — 웹 Draft PR #5004, CodeRabbit 전체 리뷰 완료·수정 요청 0건.
- [DL-17674 치과 피드백 알림 설정](project_dl17674_feedback_notification.md) — 사용자 단위 표시·저장 모의 확인, BE 응답과 기존 설정 이관 QA 대기.
- DL-17727 치과 웹 신규 픽업 PR #5009와 문구 후속 #5013이 웹 1.96.0에 병합됨(후속 70d5defa8). 사용자 배포 완료 보고, Jira READY FOR QA 확인. 비용 대상 없음·혼합 로컬 모의 검증 완료, 배포 환경 QA 대기. 개인 컨텍스트 projects/dentlink-pickup-confirmation-dl-17727.md 참조.
- [DL-17713 관리자 Urgent](dentlink-admin-urgent-dl-17713.md) — 기공소 예상출고일 상한·목록과 건수의 서버 조건, 전용 작업 경로.
- [DL-17588 관리자 기공소 리메이크 통계](project_dl17588_admin_remake_statistics.md) — 회차별 이력 구현·웹 및 CSV 확인·커밋 푸시 완료. PR 생성 대기.
- [DL-17683 치과 웹 병원 전환](project_dl17683_office_switch.md) — 동일 브라우저 두 창의 병원 선택 공유를 사용자 사례로 정리, 추가 조사 종료.
- [LBX 최종 배포·마감](project_lbx_stage_20261126.md) — 1.96.1 세 환경 배포 완료. 전용 로컬 브랜치·워크트리 정리. 후속은 메인에서 새로 시작.
- [앱 검증은 위험에 따라 선택](feedback_app_runtime_risk_based.md) — 11/16 최신: 최초 기능·명시요청·구체 위험 때만 기기검증. 저위험 후속은 tests/static·기존 근거 재사용, 매번 전체검수 금지.

- [DL-17636 E2E 실행·알림 조사](project_dl17636_e2e_workflow_audit.md) — 별도 세션·web worktree 준비 위임, DEV/STG/PR 트리거와 Slack 정책 읽기 전용 조사.
# Memory Index
- [DL-18000 기공소앱 키보드](project_dl18000_lab_keyboard.md) — 12/31 DL-18001 개발 마감. PR #100 미병합·배포 예정, 로컬 워크트리·브랜치 정리 완료.
- [DL-17665/17671 PVS·픽업과 납기](project_dl17665_order_pvs_tat.md) — 웹 PR4987 4파일·Office PR368 1파일 구현/푸시/리뷰 정리 완료. 사용자 최종 메모리·대기 요청, 머지배포는 별도 지시. Lab앱 제외·앱 신규Retry UI 보류·자동추적 없음.
- [공수는 에이전트 연속 작업 기준](feedback_estimate_agent_workflow.md) — 12/8: 무보조 개발자 몇 달 식 견적 금지, 레퍼런스·시안·API 전제로 일 단위 계획
- [미완성 초안을 제품에 넣지 않기](feedback_no_temporary_product_features.md) — 11/26: 미확정 방향은 계획으로만, 합의 후 구현. 보류 초안의 실제 UI 연결은 정리.
- [DL-17643 관리자 앱 랜딩 URL](project_dl17643_admin_app_landing_url.md) — 지정 댓글의 appLandingUrl 표시만 별도 세션·worktree에서 먼저 확인.
- [일일 메인 보고 형식](feedback_daily_main_request_report.md) — 오늘 접수·후속 요청 기준으로 업무/관리 모두 포함한 구분·요청·결과 표.
- [2026-11-25 요청·결과](project_dentlink_fe_daily_20261125.md) — 사용자 확인 일일 보고, 기능별 PR/대기 및 메인 환경 정리.
- [문제 해결 접근 방식](feedback_proportionate_troubleshooting.md) — 작은 문제의 구조 확대·근거 없는 반복·검증 전 해결 약속 금지.

- [사무실 Codex 기존 메인 유지](project_dentlink_main_handoff_20261125.md) — 11/25 기존 메인 유지·중복 정리 완료. 신규 local 세션 경고 없음 사용자 확인·테스트 삭제, 최종 점검 완료.

- [개인 컨텍스트 단일화](feedback_main_context_worktree.md) — 원본 하나 유지, 추가 감싸는 폴더 불필요. 메인 cwd·세션 묶음과 기록 저장소는 별개.
- [화면 점유 전 먼저 질문](feedback_ask_before_screen_control.md) — 11/25 모든 작업: 사용자의 병행 작업을 가정하고 화면·공유 입력을 가져오기 전 현재 허락을 받음.

- [피드백 Amplitude 경로별 조사](project_feedback_amplitude_audit_20261125.md) — 웹·모바일웹·native·WebView 코드만 조사, 별도 세션/worktree. 제품 수정·실제 화면 실행 없음.

- [동일 작업은 기존 워크트리·정식 브랜치 유지](feedback_same_task_worktree_continuity.md) — 11/27 필수: 릴리즈 PR/충돌/백업만으로 별도 정본·checkout 금지. 분리 전 승인, 정리 완료 전 실제 폴더·branch·PR·채팅 cwd 일치 확인.

- [저장소와 워크트리 위치](feedback_git_projects_single_repository_root.md) · 사무실 Mac은 회사와 개인을 분리하고 다른 기기는 기존 루트를 유지합니다.

- [관리자 피드백 썸네일 QA DL-17615](project_dl17615_admin_feedback_thumbnail.md) — 관리자 feedbacks 한정, 첨부와 실제 이미지 소비를 대조하고 별도 세션/worktree에서 처리.

- [배송 업데이트 패널 노출 제한 DL-17625](project_dl17625_shipment_panel_visibility.md) — 배송·픽업에서만 표시. 별도 세션/worktree, 웹 v1.95.0 대상.

- [딥링크 없는 공지성 푸시](project_push_without_deeplink_20261125.md) — 11/25 코드 검토: 양앱 deeplink 생략은 랜딩만 생략, deliveryId 읽음 별도. 실제 신규 푸시 검증은 안 함.

- [Codex 로컬 프로젝트와 사이드바 섹션](project_codex_session_folders_20261125.md) — 11/30 기준 메인은 작업 폴더 소속. 대화·섹션·프로젝트·원격 접근을 구분.

- [DL-17612 Sample Case 피드백 키워드](project_dl17612_sample_feedback_keywords.md) — 검토·사용자 공유 완료. 기존 API 내 연결 추가는 FE 수정 불필요, 현재 추가 작업 없이 대기.

- [기공소 라벨·스티커 출력](project_lab_batch_label_print_20261124.md) — 11/27 사용자 병합·개발/스테이징 배포 및 포스터 직접 제작 완료 보고. PR4983, 개발 일단락·대기. 로컬/세션 유지, 5/7은 재개 메모만. 자동 검증/폴링/포스터 제작 없음.

- [DL-17604 Amplitude 이벤트 조사](project_dl17604_amplitude_event_audit.md) — Notion 진행률 31행·접속 환경 4행 반영. 개발 완료 85·미운영 3. 픽업 2행 미운영 반영. orderStatus 치과 웹 구현 PR #4945 리뷰 대기.

## User
- [사용자 프로필](user_profile.md) — parkjongsun, Dentlink 프론트 개발자, 협업 파트너로서의 Claude를 지향
- [작업 환경 (집/사무실)](user_environment.md) — 사무실 Mac이 실행 호스트, 집 Mac은 보조(경로 소문자 repository), 환경을 최대한 맞추는 것이 우선

- [npm 캐시 권한 문제](user_npm_cache_permission.md) — ~/.npm 일부 root 소유, optional dep 조용한 설치 실패 원인

## Feedback
- [브레이크포인트 정리 형식](feedback_breakpoint_summary.md) — 12/10 유지 지시: FE 잔여 확인 → 작업 브랜치 커밋·푸시 → 고정 제목 요약 → 기록 원격화, PR은 사용자 결정
- [공통 UI는 공통 컴포넌트 그대로](feedback_shared_ui_common_component.md) — 12/11: 스크롤 위로 버튼 등 다른 화면에 있는 UI는 기존 컴포넌트·노출 규칙 사용, 화면 전용 복사·덮어쓰기 금지
- [얽힌 상호작용은 규칙 하나로](feedback_interaction_single_rule.md) — 12/11: 스크롤·탭·접기 증상별 덧댐 금지, 전체 동작을 덮는 규칙 먼저 설계
- [시안은 디자인 참조, 정책은 웹](feedback_design_reference_logic_web.md) — 12/9: 로직·한도·규칙은 웹(없으면 치과앱) 기준, 시안과 다름은 문서 체크 후 알림
- [새 세션 모델·추론은 현재 선택과 동일](feedback_new_session_current_model_reasoning.md) — 11/24: 매 생성 직전 메인 설정 확인·동일 적용. 고정 최고값/fallback 폐기, 확인 불가면 질문. 기존 세션 유지.
- [알림센터 이후 STG만](feedback_notification_center_stg_only.md) — 11/20부터 웹·앱 DEV 무시, 배포·확인·보고는 STG 기준
- [앱 기기 테스트는 로컬 DEV](feedback_app_local_test_dev.md) — 11/23: 따로 지시 없으면 시뮬·에뮬 확인은 항상 로컬 DEV 빌드·DEV API·DEV 계정
- [앱 신규 스크린 안전영역·배경 필수](feedback_app_safe_area_background.md) — 스크린 추가 때 노치/헤더/본문색·inset·진입/복귀 및 기존 홈/프로필 영향 반드시 챙김; 실행검증은 위험 기반
- [Dentlink 세션 폴더 기본값 ~/Repository](feedback_session_folder_repository_default.md) — 11/20: 따로 지정 없으면 조사·구현 모든 새 세션 cwd=~/Repository, 구현은 worktree 경로를 브리프에·repo 지침/E2E 가드 직접 수행
- [자체 판단 즉시 공유와 예외 협의](feedback_collaborative_decisions.md) — 모든 작업에서 스스로 결정한 내용·이유·영향을 결과와 무관하게 즉시 사용자에게 알리고 최종 보고에도 요약. 결정·승인이 필요하면 먼저 확인
- [작업 완료·릴리즈 후 대청소](feedback_owned_work_records_closeout.md) — 최신 요약/색인·메모리·세션·로컬 잔여물과 릴리즈 env/설정 변경까지 확인, 값 접근·삭제 승인 경계 유지
- [브라우저는 인앱·비표시 우선](feedback_browser_visibility_default.md) — 일반 조사·자동화의 외부 창 깜박임 방지. 외부 visible은 사용자 요청/실제 필요 시, CfT 격리와 표시 모드 구분
- [제품 간 동일 동작 검증](feedback_equivalent_product_behavior.md) — 같은 요구는 웹·양앱을 함께 대조. 저장 입력 차단과 비활성 색상 구분, 최종 영향 플랫폼 검증 없이 완료로 묶지 않음
- [기록은 양쪽에·동기화/기록 시점](record-to-both-claude-and-codex-context.md) — codex-personal-context와 Claude 메모리 둘 다, 동기화는 세션 시작·재개 시 자동, 기록은 작업 끝날 때 필요한 것
- [시뮬·에뮬 실행 전 확인](feedback_ask_before_device_runs.md) — 띄우기 전에 묻고 그 환경 데이터 유무부터 확인, 아니면 실기기 CodePush 후 사용자 QA
- [방향 근거는 확인한 범위만](feedback_no_guessing_on_direction.md) — 선례·약속을 일부 사례로 일반화하거나 추정을 사실처럼 말하지 않음
- [앱은 심사 필요 변경만 알림](feedback_app_store_review_only.md) — CodePush 시차·옛 앱 버전 언급·대비 금지, 네이티브(심사) 필요할 때만 알림
- [Dentlink 앱 수정 승인 범위](dentlink-app-fix-approval-scope.md) — 조사≠실행, JS만, 네이티브·애매하면 재질문, 리뷰용 PR 불변
- [앱 작업 지침 재점검(먼저)](app-guidelines-recheck-from-app-dev-review.md) — 다음 앱 작업 전, 앱 개발자 리뷰 기준(models엔 생성 파일만·styled-components·응답 null 검증·공용 로직 QA)으로 지침 대조·개인 지침·제품 스타일 잔존·최종 검증·리뷰 해결 완료
- [앱 PR 팀 규칙](dentlink-app-pr-team-rules.md) — 제목 [DL-]/[QA], 스쿼시는 PR 제목, release 네이티브 PR은 실기기 확인 후 머지
- [막히면 커넥터 직접 연결](connect-tools-directly-when-blocked.md) — Slack·Jira 등 접근 제한 시 MCP 커넥터 연결을 먼저 제안
- [Lab i18n JSON만, 시트 운영 중단](feedback_lab_i18n_no_sheet.md) — 11-20 확정: 시트·generate/check/audit 미사용, 기존 ko/en JSON이 정본. generate:i18n 실행 금지(2,086 key 삭제). 시트 연동 제거 PR #4928 release/v1.94.0 머지·정리 완료
- [env 팀 규칙과 개인 상속 예외](feedback_env_team_rule.md) — 값 접근/변경 금지 유지. 새 worktree 생성 직후 같은 저장소의 eligible 로컬 env 전체 자동 복사, 기존 목적지·준비된 checkout 보존(11-23)
- [시뮬·에뮬은 클로드 앱 밖](feedback_devices_outside_claude_app.md) — 인앱 시뮬 패널 대신 DeviceHub(Xcode 27.2)·터미널 창 .command로 에뮬·Metro
- [실행 탭 안내·보고 범위](feedback_running_services_and_report_scope.md) — 계속 켜 둘 탭과 닫아도 될 탭을 구분해 안내, 사무실 Mac 미커밋은 보고에서 제외
- [Codex 지침 승계](feedback_codex_guidelines_adopted.md) — codex-personal-context가 정본(읽는 순서·Claude Code 대응표), 핵심 규칙 요약, 기록은 양쪽에
- [언어 및 말투 설정](feedback_language.md) — 항상 한글 존댓말로 일관되게 응답 (반말 혼용 금지)
- [메모리 자동 저장 기준](feedback_memory_management.md) — 작업 마무리와 중요 결정 저장. 사용자 의견·함께 해결한 문제는 재사용 기준으로 남기고 애매할 때 먼저 확인
- [툴 사용 권한 사전 허락](feedback_permissions.md) — 작업 중 모든 툴 사용 묻지 않고 바로 진행 (외부 영향 제외)
- [긴 작업 중간 보고](feedback_progress_update.md) — 1분 이상 무응답 금지, 간략한 진행 상황 텍스트 보고 필수
- [개인 설정 기본값](feedback_personal_settings_default.md) — 별도 지정 없으면 모든 설정은 ~/.claude/ 개인 설정에 적용
- [/welcome 페이지 가드 미추가는 의도된 설계](feedback_welcome_guard.md) — 이미 확인한 사용자의 /welcome 직접 접근을 막지 않는 것은 의도적 결정
- [경고성 주석 배치 위치](feedback_warning_comment_placement.md) — NOTE 주석은 코드 블록 안이 아니라 함수/파일 상단 독립 위치에
- [PR 리뷰 안전 대응·resolve](feedback_pr_review_resolve.md) — 실제 요구사항/기존 기능 보존, 최소 수정·호출 흐름 회귀 검증 후 push/resolve. 요청 범위만 재검토, 새 리뷰 없으면 넘어가고 무한 폴링 없이 마감
- [미완료 작업 선제 고지](feedback_honesty_incomplete.md) — 요청을 완전히 못 했으면 사용자가 묻기 전에 먼저 솔직하게 말한다
- [브리핑 시 백로그 포함](feedback_briefing_include_backlog.md) — 현황 브리핑 시 즉시 작업 외 백로그(미구현·세팅 대기)도 함께 언급
- [E2E 빨간색 waitFor 진단 원칙](feedback_e2e_red_highlights.md) — 근본 파악 우선. 시간 단축이 목적 아님. flaky 위험 생기면 대명제 위반
- [E2E 결정론 원칙](feedback_e2e_determinism.md) — 어떤 스크립트로 몇 번 실행해도 항상 동일한 결과. 로컬 2연속 + 스테이징 2연속 = 완료 기준
- [E2E 순차 실행 필수](feedback_e2e_sequential_run.md) — 로컬·스테이징 동시 실행 금지. auth 파일 오염으로 false negative 대량 발생
- [불확실할 때 먼저 질문](feedback_ask_when_uncertain.md) — 의도가 불명확하거나 되돌리기 어려운 작업 전엔 먼저 확인 후 진행
- [E2E page.route() 모킹 허용 조건](feedback_e2e_route_mocking.md) — Elasticsearch 등 환경 의존적 표시용 API에 한해 허용. 핵심 API는 real 호출 필수
- [E2E 고정 오피스(setup fixture) 삭제 위험](feedback_e2e_fixture_office_risk.md) — 영구 보존 주석 있어도 삭제 가능. MAIN employer가 가장 안정적 타겟
- [E2E specs vs scripts 폴더 기준](feedback_e2e_scripts_vs_specs.md) — specs/는 실제 시나리오만. one-off 환경 설정 스크립트는 e2e/scripts/에 보관
- [claude-personal-context 레포 자동 동기화](feedback_claude_personal_repo_sync.md) — 설정·메모리 변경 시 커밋·푸시 자동 처리
- [브랜치 네이밍 컨벤션](feedback_branch_naming.md) — 신규 브랜치는 feat/<Jira> (2026-11-04부터), 기존 feature/는 유지, 에이전트 prefix 금지
- [커밋·푸쉬 명시적 요청 시에만](feedback_commit_push_explicit_only.md) — 코드 수정 후 커밋·푸쉬는 자동 실행 금지, 명시적 지시 필요
- [의도적 제외 결정은 반드시 기록](feedback_intentional_exclusion.md) — 범위 제외·예외 처리 판단은 메모리나 주석에 근거 남기기
- [PR 생성 시 /pr-create 스킬 필수](feedback_pr_create_skill.md) — PR 생성 요청 시 항상 /pr-create 스킬·템플릿 사용, 타겟은 배포 예정 release
- [공유 문서 간결함·한 번에 복사·노션 위치](feedback_notion_format.md) — 상세 요청 전에는 짧고 쉽게; 노션은 직접 저장, 사용자 게시용 댓글·슬랙 등은 전체 완성본 코드블록 하나; 개발 자료 기본 DEV Team/Development Documents + 기존 태그
- [앱 서버 저장 토글 체크리스트](feedback_app_server_toggle_pattern.md) — Switch는 정상, 즉시 표시·마지막 선택·확인 GET 재확인·작은 컴포넌트 분리·hitSlop·양OS 연속탭 확인
- [설정 깜박임·반응성 함께 검증](feedback_inline_settings_responsiveness.md) — 일반 설정 즉시 표시·성공 유지·실패 복구, 최소 중복 가드, 동등 제품 최종 화면 함께 검증
- [기존 코드·컨텍스트 기반 선제 추론](feedback_infer_from_context.md) — 확인/수정 시 기존 패턴·세트 파일을 먼저 보고 일관성 있게 처리 (사용자 지적 전에)
- [워크트리 고아 폴더 판단 기준](feedback_worktree_orphan_check.md) — git worktree list 미등록 + .git 파일 존재 둘 다 확인 후 결론

- [인수 작업은 리뷰 대응만](feedback_handoff_review_scope.md) — 완성된 작업의 리뷰 지적 처리 시 범위 한정, 무관 사항을 확인 필요로 올리지 않음

## Project
- [DL-18202 기공소 웹 의사 선호 사항](project_dl18202_lab_doctor_preferences.md) — 12/31 DL-18205 단독 탭 숨김, PR #5170 리뷰 가능. 미병합·미배포.
- [DL-18197 기공소 주문 상세 당일 표시](project_dl18197_lab_order_today.md) — 12/31 개발 마감, 미배포. 웹 #5169 병합, 앱 #103 미병합 인계. 전용 워크트리와 로컬 브랜치 정리, 원격 유지.
- [주문 상세 전환 후 앱 기능 비교](project_app_parity_20261221.md) — 12/21 양쪽 상세 네이티브, 남은 웹뷰·모바일웹 대비 미지원·PC 제한 구분. 배포 가정, 코드 검토만 수행.

- [DL-17688 앱 타 치과 피드백](project_dl17688_office_app_feedback.md) — PR #371 병합, 2.2.6 스테이징·개발 CodePush 활성화, READY FOR QA.
- [앱 미지원 조사 DL-17202 갱신](project_app_parity_jira_refresh_20261123.md) — 11/23 Payment History 조회·Statements View 연결 추가 확인, Jira 완료. 개인 기록만 갱신, 구현 없이 세션 유지·대기
- [DL-17548 CP SCRP 분리](project_dl17548_cp_scrp.md) — 웹 #4936·치과앱 #358 release 머지, 치과 STG CodePush v360/v359 포함, READY FOR QA·worktree 정리(11-23)
- [11/23 릴리즈 최종 로컬·메모리 정리](project_release_cleanup_20261123.md) — 웹 master·양앱 main/기본 checkout만, 원격 일치·모두 clean. 미사용 시트 인증 파일 제거, 알림센터·마케팅 세션 보관
- [11/16 로컬 브랜치·worktree 정리](project_local_cleanup_20261116.md) — 28브랜치·4worktree 정리 완료, 진행 세션 소유/현재 릴리즈/Lab 근거 부족4개 보존
- [DLDS 준비용 워크트리 보관 판단](project_dlds_worktree_retention.md) — 11/16 사용자 승인으로 빈 준비용 사본 삭제 완료. 필요 시 최신 master에서 재준비, Studio/PR62/복구 백업 보존
- [디자인 Reject 캡처 exocad DL-18193](project_design_reject_capture_exocad_20261120.md) — 12/31 마감. 웹 PR #5164 release/v1.98.0 병합, 배포 예정(사용자 담당). Windows Firefox 미확인.
- [알림센터 최종 상태(11/23)](notification-center-resume-20261116.md) — 웹1.94.0·Office2.2.5·Lab1.0.6 master/main 통합, 앱 Production v89/v22 활성·작업 마감·세션 보관. DL-17533 완료, DL-17469 보류·치과 기존 설치 OTA 원인 미확정은 별도
- [DL-17535 치과 주문 수정](dentlink-pending-order-dl-17535.md) — 12/14 웹 #5056·치과앱 #385 릴리즈 머지 완료. QA 이슈 또는 배포 요청까지 대기
- [알림 설정 즉시 표시·개발 전달 완료](notification-settings-immediate-20261113.md) — 11/13 로컬확인후 웹DEVPR4891→develop7c8eef28c 배포시작, Officev147both/LabiOSv46·Androidv45 게시·활성. PR유지/Jira댓글·공통지침·기록완료. 후속4구현실DEV저장/원복으로첫GET구값→두번째반영값확인,저장확인GET유지·추가수정없음. 사용자실기기QA결과대기. 후속 웹문구/스타일 a67e1e215 푸시·미배포; 1.93 후 Office 자체주문상세 랜딩 DL-17436 ToDo(기공소제외). 번역시트/사용처 동기화는11/11부터중단,코드ko/en만관리·검증.
- [알림센터 11/13 보완·앱 전달 이력](notification-center-parity-20261113.md) — 직전 배포 이력: 11/13 16시 Web b6cffe2f8→DEV b8ce6c6ae 시작, Office v146/v146·Lab v45/v44 게시. 저장 깜박임·동등 흐름·조회 중복 수정/양OS 검증. 새 Amplitude 없음. iOS 아이콘 실행 배너는 기존탭방지와 다른 미확정 제보. 기존PR 유지·지침/기록 후 대기
- [알림센터 11/13 개발 QA 이력](notification-center-redeploy-20261113.md) — 11/13 명시 승인 후 DEV PR4888→develop f9d5fde66 양 웹 배포 시작만 확인. Office v145/v145(2.2.4), Lab v44/v43(1.0.5) 게시·활성, 기존 PR 유지. 이전 미배포 후속 포함. 실제 웹 결과/기기 적용·QA는 사용자 확인. 본인 Jira17058/17059/17060/17425 최신 전달 댓글 정리·개발완료 유지, 사용자 제보까지 자동 추적 없이 대기.
- [알림센터 DL-17425 이벤트·문구](notification-analytics-20261113.md) — 11/13 Web2484bd91a/Office0b19ce6/Labc31f311 커밋·푸시·기존PR유지·미배포. 웹/양앱 클릭·조회·설정 분석, Lab배너/선택소제목 확정 반영. 브라우저/양OS 최종SDK경계 검증, DL17425개발완료. 사용자 해석: 분석문서는 개발API와 엄격일치 불필요, 가능한 의도대로 구현. 다음 요청까지 대기.
- [해외 사용자 포털 API 실패 조사](project_overseas_api_access_investigation.md) — 11/13 조사 전용 세션 인계. 원인·FE/인프라 대응·관측 대안 분석, 개발/실제 조치 없음
- [DL-17208 치과 마케팅 수신 동의](project_dl17208_email_marketing_consent.md) — 11/23 이번 릴리즈 master/main 통합·작업 세션 보관·로컬 정리 완료, 검증 범위와 원격 이력 유지
- [알림센터 11/13 DEV 배포·후속 수정](notification-center-dev-delivery-20261113.md) — 웹06f519aa6 양 DEV 성공, Officev144/LabiOSv43·Androidv42 게시. 이후 Webe34325468/Office3fe716a/Labcc41f03 디자인·저장 깜박임 수정은 push·미배포. 실제 DEV 기능/설정 원복·앱 양OS 검증 완료, Lab 문구/BE44994·45009/실기기·실푸시 후속. 사용자 재배포 지시까지 대기. 사용자 실기기 확인 인계·미확인 체크리스트 저장; 한계 반복 안내 없이 추가 요청까지 대기.
- [알림센터 FE 보완·리뷰 감사 이력](notification-settings-live-review-20261112.md) — 11/12~13 배포 이전 감사 이력. 최신 상태는 위 11/23 정본. 밀링 담당범위 제외, 다음주1.93→master후수용; 본체2주뒤1.94.
- [알림센터 DEV 전달·마감](notification-center-dev-delivery-20261112.md) — 웹develop e72bbafbee 배포시작, Officev143/LabiOSv42·Androidv41, 기존PR유지·후속Jira6건·임시폴더충돌복구
- [알림센터 전체 규약·요구사항 검토](notification-center-convention-review-20261112.md) — 배포 승인 전 감사/최종 웹·양OS 검증 증거; 이후 DEV 전달은 위 마감 기록
- [알림센터 Codex 재개 동기화](notification-center-codex-resume-sync-20261112.md) — 19시대 동기화 이력; 이후 제품 후속 완료 상태는 위 전체 검토 기록
- [테스트 계정·env 토큰 규칙](feedback_test_credentials.md) — env 개인 토큰 금지, 개발 계정은 키체인 codex.dentlink.development.* 에 저장해 재사용
- [Dentlink FE 메인세션](project_main_session.md) — 에이전트별 메인 1개(11-12 확정), 사무실 Claude ~/Repository·집 Claude ~/repository, 하위 세션은 feat 브랜치·모델 상속
- [통합알림센터 상태](dentlink-notification-center-status-20261110.md) — 과거 배포/설정 이전 이력; 11-12 최종 후속은 위 전체 검토 기록
- [알림 설정 렌더·매핑](dentlink-notification-settings-render-audit-20261110.md) — 옛 {view, setting} 응답 기준 조사·매핑(11-12 API 변경으로 참고용)
- [집 Mac 작업환경 맞춤 현황](project_local_repo_setup.md) — 2026-11-11 세팅 완료·마감(저장소·도구·env·worktree·iOS/Android 앱·테스트 로그인·키체인), 실행 환경은 사용자가 종료
- [DL-16317 권한관리 현황](project_dl16317_permission_progress.md) — PR #4700 (→release/v1.89.0), Claude가 Codex 작업 인수·CodeRabbit 3건 처리(55ad768d5). Office 앱 미커밋 변경 소유권 미확인
- [Lab i18n 시스템 구현 현황](project_i18n_progress.md) — feature/i18n 브랜치, Sheets→JSON 파이프라인 완료. 언어 추가·CI 연결 등 향후 과제 포함
- [DL-14232 초대 기능 작업 현황](project_dl14232_invite_progress.md) — feature/DL-14232, 워크트리 `dentlink-client-invite`. FE 하위 8개 티켓(DL-15489~15495, DL-15162). 플래닝 진행 중.
- [DL-15478 이미지 최적화 원복](project_dl15478_progress.md) — feature/DL-15478, PR #4335 오픈. DL-15348 프리로드·eager 제거, 배포 후 성능 확인 예정
- [DL-15443 작업 현황](project_dl15443_progress.md) — feature/DL-15443, PR #4337 오픈 (→ release/v1.77.0). e2e 워크트리는 DL-15560으로 이동
- [라벨 프린트 PDF 작업 현황](project_pdf_print_work.md) — 서버사이드(DL-15438)만 배포 결정. PR #4336 Draft 오픈(master 비교용). concurrency limiter + node_modules 경로 적용 완료
- [DL-15107 작업 현황](project_dl15107_progress.md) — feature/DL-15107, PR #4266 오픈 + QA 픽스 PR #4284 오픈 (→ release/v1.76.0)
- [DL-15287 작업 현황](project_dl15287_progress.md) — feature/DL-15287, Shippable→Physical 명칭 변경, PR #4285 오픈 (→ release/v1.76.0)
- [DL-13254 작업 현황](project_dl13254_progress.md) — feature/DL-15197, rebase 완료, 옵션 이미지·OptionImage 컴포넌트 완료. 남은 것: 주문상세 EstimatedCostPanel, 2단계 상품 노출, PR
- [DL-13254 주문 2단계 PM 스펙](project_dl13254_step2_spec.md) — 상품 노출 조건(New/Follow-up), 컨설팅 혼합 제한, 예상 가격 표시, lab/admin은 제한 없음
- [E2E 신규 클리닉 계정 세팅](project_e2e_new_clinic_account.md) — e2e.clinic@dentlink.app, tata.test4 대체 계정, 오피스 정보 및 .env 업데이트 체크리스트
- [DL-14752 티켓 진행 현황](project_dl14752_progress.md) — 코드 검증 완료. 배포 후 수기 확인 3건(DL-14732, DL-14754, DL-15168), PR #4219 머지 대기
- [DL-15157 GA4/Meta Pixel 전환 추적](project_dl15157_ga_tracking.md) — 회원가입 lazy loading 구현 완료, PR #4218 오픈
- [E2E 마스터 플랜](project_e2e_master_plan.md) — 버전업 대응 모드. feature/DL-15560 진단 완료. 우선순위: 기존문제→버전업→신규시나리오
- [E2E SSE 발견 — networkidle 무력화](project_e2e_sse_discovery.md) — lab 앱 전역 SSE(50s 하트비트)가 networkidle을 막음. 픽업/배송 페이지에서 toPass+reload 패턴 사용
- [레거시 페이지 목록](project_legacy_pages.md) — /office/onboard/ 등 미사용 페이지, 수정 범위 제외
- [DL-14232 Clinic Invite](../../dentlink-client-invite.md) — Clinic 초대/회원관리 UI 작업 체크포인트. 실제 Clinic invite API 전 단계까지 완료

## Reference
- [커넥터 현황](connectors-status.md) — Slack(읽기 전용)·Figma·Notion 동작, Atlassian은 11-11 집 Mac에서 정상 확인
- [codex-personal-context 인수 정본](reference_codex_personal_context.md) — 이전 에이전트(Codex) 작업 기록 repo, 이어받기 전 pull·현재 상태 확인
- [Claude 메모리 동기화 방법](reference_claude_sync.md) — ~/.claude를 git repo(jongsunP/claude-personal-context)로 관리, clone/pull/push 명령어
- [DL-13254 링크 모음](reference_dl13254_links.md) — AOX 관련 Figma 디자인·FigJam 보드·Notion Component 문서·Jira 티켓 URL
- [스테이징 배포 태그 형식](reference_stg_deploy_tag.md) — 코드 변경 없이 배포 시 `stg/clinic/[브랜치명]` 태그 push 사용
- [스웨거 생성 파일 그대로](swagger-generated-files-as-is.md) — 생성 결과 커밋, 변경은 FE 가공 계층에만
- [Jira 업무 기록과 실제 답변 분리](feedback_jira_records_and_replies.md) — 업무 기록은 에이전트가, 실제 답변은 사용자 검토. 기본은 대화에 초안만. 태그는 사용자가 직접.
- [BE 안내는 멘션 기준으로 찾기](jira-find-be-comments-via-mentions.md) — 상위 카드에 없으면 BE 본인 카드의 사용자 멘션 댓글 확인
- [알림센터 참조 자료](reference-notification-center-sources.md) — 노션 기획서·Jira DL-16140 상하위 카드·DL-17114 BE 안내·PM Slack
- [dev API 직접 조회](dev-api-live-check-with-test-accounts.md) — 키체인 테스트 계정으로 로그인해 실제 응답 확인, 사용자에게 달라고 하지 않기
- [일반 메인·분리된 작업 세션](main-no-tracking-after-handoff.md) — 모든 에이전트 공통: 메인은 작업에 안 묶음, 큰 기능은 분리된 작업 세션, 넘긴 뒤 추적 금지
- [DL-17665/17671 PVS·픽업 TAT](project_dl17665_order_pvs_tat.md) — 웹 PR4987·Office PR368 생성, 각각 release/v1.95.0·v2.2.7 대상. 머지배포 없이 대기, 앱 수정 진입 한계는 PR/Jira 기록
- [앱 미리보기 = Reactotron 연결까지](app-preview-reactotron-required.md) — Reactotron 실행·adb reverse 9090·iOS/Android 두 연결 확인까지 한 세트
- [웹 PUSH 숨김 재수정 대상](notification-web-push-hiding-pending-be-key.md) — toggleChannel 추론 임시 처리, BE 노출 키 생기면 그 키로 변경
- [요청 시 업무 요청·대기 답변 확인](feedback_work_todo_on_request.md)

- [치과 웹 병원 전환 QA 조사 DL-17683](../../../../Repository-personal/codex-personal-context/projects/dentlink-fe.md) · 전용 세션 결과는 기능별 개인 체크포인트에 기록.

- CodePush 환경 승인(2026-11-30): 사용자가 어디에 배포할지 생략하면 업로드 전에 개발·스테이징·상용 중 어디인지 묻고 답을 기다린다. 대상이 명시되면 그 환경과 순서만 실행한다.
- 앱 릴리즈 대상 교차 확인 (2026-11-30): 같은 배포에서 검증된 결론은 재사용하고, 제품·바이너리·배포 방식과 Git 대상이 분명하면 종료한다. 불확실할 때만 Jira와 담당자 Slack, 남은 질문에 해당하는 TestFlight·App Tester·스토어 또는 Revopush를 선택해 확인한다. 불일치가 남으면 변경 전 사용자에게 묻는다. 정본은 codex-personal-context/SESSION_WORKFLOW.md의 Dentlink App Release And Delivery Policy.
- 신규 Jira 링크만 받으면 새 세션·전용 워크트리에서 조사할지 먼저 확인한다. “같은 방식으로” 등 이미 지시한 경우 바로 준비한다. 새 세션은 카드 요청·조사 결론, 영향받는 웹 화면/앱, 착수 가능 여부, 예상 난이도를 짧게 보고한다. 메인에서 논의 중 “진행”의 범위가 애매하면 합의된 세팅·조사까지만 넘긴다. 담당 세션이 결과를 보고한 뒤 구현 여부를 묻는다. 명시된 구현 승인은 그대로 전달한다. 새 세션은 조사 후 승인된 구현에 착수하면 사용자 담당 Jira 하위 카드를 작업 중으로 옮기고 필요한 본문만 보완한다. PR 생성 후 실제 단계와 결과 댓글을 갱신한다. 상위 카드 수정과 다른 사람 태그는 생략한다. 구현 승인 후 담당 세션은 현재 하는 일을 주요 단계마다 짧게 알린다. 마무리할 때 작업 내용·난이도·서비스 범위, 커밋·푸시·PR 단계, 실제 검증 환경과 결과, 문제나 질문 및 결론을 보고한다. 메인은 인계 후 폴링하지 않는다. 불분명한 점은 행동 전에 묻는다. Codex 관리형 경로는 Repository 아래 생성된 그대로 유지하고 채팅 경로와 실제 Git 루트를 대조한다. 웹은 해당 워크트리에서 실제 프로젝트를 세션별 전용 포트로 띄우고, 같은 세션의 Codex 내부 탭에서 그 주소를 직접 조작한다. 모의 응답 사용은 사전 안내하고 DEV 연동과 구분한다. 앱은 실제 네이티브 기기의 채팅 내 실시간 뷰를 우선하고, 없으면 외부 시뮬레이터·에뮬레이터 창을 백그라운드에 준비한다. 동시 검증은 세션별 별도 가상 기기와 Metro 포트를 배정하고 자원이 부족하면 순차 사용한다. 검증 시작 시 확인 항목과 주소나 기기를 안내하고 사용자 포커스를 유지한다. 새 세션 인계문에 이 지침을 넣어 사용자가 매번 요청하지 않아도 적용한다. FE 정리는 그 프로젝트만 대상으로 한다. `일반 폴더`는 사용자가 직접 관리한다. 양쪽이 같은 Repository 경로를 사용하므로 세션 소속으로 구분한다. 12/3 검증 화면 지침을 DL-17588·17674·17713·17594 네 세션에 전달했다. 당일 운영 결정은 projects/dentlink-fe.md의 12/3 정리를 참조한다.
- 11/30 담당 FE Jira 12건 완료. 웹 1.95.0 누락 5건 보완. 사용자 최종 확인으로 치과앱 2.2.6, 기공소앱 1.1.0, 웹 1.95.0 상용 배포와 로컬 정리 완료. 웹 로컬 브랜치·워크트리는 master와 LBX만 유지. 배포 패치와 같은 로컬 브랜치는 원본 SHA가 달라도 백업 없이 정리한다. Orca 임시 준비 작업본은 확인 후 삭제했고 개인 컨텍스트는 main 한 개다. 현황과 예외는 codex-personal-context/projects/dentlink-fe.md, 남은 업무 5건은 projects/work-todo-checkpoint.md.

- 11/30 18시대 치과앱 2.2.6 상용 CodePush는 iOS·Android v90 필수·100% 활성 확인. PR #372 main 병합 및 Git 태그 v2.2.6.1 확인. 기공소앱 1.1.0도 앱 개발자가 상용 배포 완료했다고 사용자가 전달했다. 웹 v1.95.0 기공소·어드민 배포 성공, 18:43 KST 치과 서울·오하이오 진행 중. 웹 PR #5001 충돌은 담당자 확인 대기. 정본 projects/dentlink-fe.md와 projects/dentlink-app.md.

- 12/3 치과 앱 태그 조사. Git `v2.2.6.1`은 main에 병합된 #345의 바이너리별 계산 결과, 상용 RevoPush는 양 OS v90 활성. 수동 정정명과 dev·staging 보존 수, production 2.2.4용 v87 보존 여부를 Daniel에게 확인한다. release 보존, 병합·완료된 원격 feat만 정리 후보. 제품 변경 없이 조사 종료. 상세와 재개 채팅은 codex-personal-context/projects/dentlink-app.md.
- 치과 앱 태그·RevoPush 12/3 권한 확인: GitHub 쓰기 가능, 현 CLI 계정은 양 OS Owner. 팀 가이드상 버전별 삭제는 Owner 웹 화면에서 가능하다. 웹 로그인은 미검증. 담당자 확인과 사용자 승인 후 실행. 정본 codex-personal-context/projects/dentlink-app.md.
- 12/3 최종: 종선님 원격 작업 브랜치 치과 24개·기공소 10개 삭제. 치과 RevoPush 개발·스테이징은 최신과 기반 각 2개, 상용은 양 OS v82·v89·v90으로 사용자가 마감했다. 치과 앱 11/30 배포 커밋 1a5e6b46의 Git 태그와 기존 GitHub Release를 v2.2.6.90으로 정정하고 원격 v2.2.6.1 삭제를 확인했다. 세 요청 마감. 정본 projects/dentlink-app.md.
- 12/24 Daniel 미사용 브랜치 요청. 사용자가 별도로 지정한 치과 feat/DL-17535-hold-edit(#389 미병합 종료) 추가 삭제 포함, 종선님 원격 치과앱 6개·기공소앱 7개 삭제 후 원격 검증 완료. 기공소 feat/DL-18099는 배포 진행 건으로 유지. 로컬·공용·릴리스·타인 브랜치 변경 없음. projects/dentlink-app.md, dentlink-lab-app.md 참고.

- [관리자 VOC 등록·수정과 관리자 QA](dentlink-notion-api-research.md) — #5052·#5057·#5085·#5092 병합, #5092 사용자 배포 확인. 12월 17일 DL-17999 후속 #5098 release/v1.97.0@754ed5bbd 병합. 최종 수정 포함, CodeRabbit 미해결 0건, Jira 완료. 개발·스테이징 배포 완료는 사용자 확인. 예약 없음.
- “레보푸시 정리해줘” 요청 시 codex-personal-context/skills/revopush-cleanup/SKILL.md 적용. 치과·기공소 양 OS 개발과 스테이징의 최신본·현재 배포본·필요한 기반 릴리스를 보존. 상용은 별도 명시 요청 시만 다룬다. 삭제 대상이 있을 때만 첫 삭제 직전 전체를 묶어 한 번 승인받고, 승인된 대상만 삭제·검증한다. 이후 추가·변경된 대상은 보류한다. 12/21 개발 4개·치과 스테이징 6개 삭제, 8곳 각 2개 보존·설정 동일 및 --resume 대조 확인. RevoPush 웹 로그아웃 후 기존 Google 세션의 CLI Owner로 비밀번호 없이 재로그인 검증. 인증 직후 404는 Back Home으로 복구하고 Profile 계정과 대상 앱을 확인한다. Google 세션 만료·자동 완성은 미검증이며 추가 인증은 사용자에게 맡긴다. 이력은 projects/dentlink-app.md, dentlink-lab-app.md 참고.
- [12/28 STG E2E 실패 조사](project_stg_e2e_20261228.md) — 79/5/20, 조사 세션 배정 기록(결과·마감은 위 STG E2E 실패 원인 메모)
- [12/28 사전 검토 3건 조사](project_precheck_3tasks_20261228.md) — DL-17442 PR #5156 1.98.0 병합·배포 예정, 로컬·기록 정리 완료, DL-18001은 PR #100으로 진행(별도 메모), DL-17426 제외
- [답변은 항상 간단히](feedback_brief_answers.md) — 12/28: 질문별 핵심만 짧게, 과정·근거는 필요할 때만
