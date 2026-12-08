## 2026-12-04 · DL-17535 CodeRabbit 리뷰 처리 후 대기

- 12/4 최종 확인. 웹 `2fdc52167`과 치과앱 `0358e1ab` 모두 CodeRabbit의 검토 완료 커밋이 현재 PR head와 일치했다. 신규 수정 요청 및 미해결 의견은 양쪽 모두 0건이다. 치과앱의 기존 세 스레드는 모두 해결됐다. [웹 리뷰](https://github.com/Innvoaid/dentlink-client/pull/5012#issuecomment-7371911405) · [치과앱 재리뷰](https://github.com/Innvoaid/dentlink-app/pull/375#issuecomment-7399738938)
- 웹 [#5012](https://github.com/Innvoaid/dentlink-client/pull/5012)은 수정 지적 0건, master 기준 Draft이며 head는 `2fdc52167`이다.
- 치과앱 [#375](https://github.com/Innvoaid/dentlink-app/pull/375)은 지적 3건을 수정해 같은 브랜치에 푸시했다. `9d95f1d2`에서 선택된 분기의 누락된 필수 옵션만 복원한다. `0358e1ab`에서 옵션 편집 중 보류가 풀리면 상세로 복귀하고, 픽업 예약 변경·취소 후 추가정보로 재진입하면 납기를 다시 선택하게 했다. 각 스레드에 근거를 답변했고 최종 조회 시 미해결 0건, main 기준 Draft다.
- 주문 화면·옵션·권한 관련 Jest 62개 통과. 별도 컴포넌트 검사에서 API 응답을 모의해 픽업 유지·변경·취소 3개 시나리오를 통과했다. 변경 파일 ESLint 오류 0건, 앱 전체 타입 검사는 기존 7건으로 실패했다.
- 다음 릴리즈 전 iOS·Android 실기기에서 핵심 경로와 PVS 픽업·복수 상품/케이스 QA를 진행할 예정이다. 이번 리뷰에서 실기기나 DEV 주문 재제출은 실행하지 않았다. 두 PR은 코드 확인용으로 열어 두고 사용자 재개 지시를 기다린다.

## 2026-12-03 · DL-17535 보류 주문 수정 구현·DEV 검증

- **대기 결정(12/3)** 사용자가 재개를 요청할 때까지 코드 확인용 Draft PR을 유지한다. 현시점에 추가 코드 재검토·전수조사는 계획하지 않는다. 기공소는 DEV에서 주문을 보류하는 테스트 역할이다.
- **재개 지점** 단일 디지털 크라운 주문의 옵션 수정·재제출과 웹↔치과앱 재조회는 DEV에서 확인했다. 다음 릴리즈 전 iOS·Android 실기기로 핵심 경로를 확인하고, PVS 픽업과 복수 상품·케이스 주문에서 변경한 옵션과 기존 값 보존을 검증한다.

- 작업 채팅 `01a23a50-f4eb-7850-a2eb-8e9bbf7ba980`, 사무실 Mac. 다음 릴리즈 대상. 현재 PR은 코드 확인용 Draft이며 릴리즈 통합과 배포는 별도 결정.
- 양쪽 브랜치는 `feat/DL-17535`. 웹 `/Users/parkjongsun/Repository/dentlink-client-dl-17535/dentlink-client` (master `63be5b99e`), 치과앱 `/Users/parkjongsun/Repository/dentlink-app-dl-17535/dentlink-app` (main `1a5e6b46`). 두 checkout 연결, 채팅 기본 경로는 치과앱. 허용된 로컬 env 계승 확인.
- Frankie 하위 DL-17535 진행 중. 상위 DL-17527에는 변경 없음. 양쪽 제품 변경은 각 원격 작업 브랜치에 보관.
- 신버전 치과앱의 일반 보류 주문 Review Order는 기존 ID의 네이티브 옵션 단계로 진입한다. 최초 진입 때 최신 상세·담당 권한을 확인하고, 옵션 저장 후 상세를 재조회해 메모·파일 등 저장 응답에서 생략되는 값을 복원한다. 기존 치과 현지 납기와 저장 옵션을 유지한다. 일반 웹·구버전 앱의 기존 경로, 상단 Edit·리메이크와 미지원 정책을 보존.
- 실제 DEV에서 WEB 최초 제출 주문 9000010198(테스트 API 생성·첨부·제출) → 기공소 보류 → iPhone 17 Pro의 주문 상세 딥링크 → Review Order → 색상 A2→A3 → 재제출. 웹 계정 재조회에서 같은 ID, NEW / REVISION_COMPLETED, 재료·스테이닝·치아·첨부 22722·메모·치과 현지 납기(2027-01-11 21:00) 일치. 1차 QA에서 옵션 저장 응답의 메모 누락 발견, 수정 후 같은 데이터로 재검증.
- DEV Android Dentlink_API_36에서 9000010199(API로 작성한 초안)를 네이티브로 처음 제출 → 기공소 보류 → 홈 알림 → Review Order → 색상 A2→A3 → 재제출. 동일 ID, NEW / REVISION_COMPLETED, 기타 확인 필드 일치. 최초 환자·상품 입력은 API, 기공소 보류는 기공소 DEV 역할 API. 실물 기기 및 운영 배포 없이 시뮬레이터·에뮬레이터 검증. 웹 localhost:3535, 앱 Metro 8135, QA WebView 주소 임시 설정은 제품 소스에서 제거.
- 백엔드 develop 33de7dc9에서 orderClient는 DRAFT 최초 제출 시 설정하며 수정 제출에서 최초 채널 유지. DEV 조회 DTO에 해당 필드가 없어 채널 보존은 코드로 확인. 보류 재제출 상태 전환은 양 OS 모두 DEV 조회로 확인.
- 웹 관련 테스트 54개, 앱 70개 통과. 웹 타입 검사 통과. 앱 타입 검사는 기준 main 1a5e6b46과 같은 오류 7개(5개 파일). 권한·리메이크·ISV·상단 Edit·구버전 경로는 자동 테스트 범위. 테스트용 E.max 정산가 미설정으로 DEV 오류가 있어 기존 Zirconia에서 색상만 변경해 검증했다.
- 웹 교차 검증 완료. 9000010198의 일반 웹 상세에서 In Review, A3, Zirconia, Light, 치아 #4, 메모, 01/11/2027, Medit Link와 Files 탭의 DL17535-QA.png(68 B) 확인.
- 9000010199에서 일반 웹 Review Order → A3를 A1로 변경 → Save Changes → 웹 상세 및 Android 상세에서 A1 확인. 옵션만 바꿔도 기존 웹 저장이 치과 현지 납기를 12/23 정오에서 자정으로 바꾸는 문제를 발견했다. 일반 보류 주문의 기존 날짜·시각을 그대로 제출하도록 수정했다. 같은 DEV 주문을 정오 납기·보류 상태로 다시 준비하고 웹에서 A1을 A2로만 변경해 재제출했다. 웹과 Android(Dentlink_API_36) 상세에서 동일 ID, In Review, A2·Zirconia·Light·Carestream·12/23 확인. DEV 앱 계정 재조회에서 NEW / REVISION_COMPLETED, 치과 현지 2026-12-23 12:00 등 대조한 필드 모두 기대값과 일치. 테스트 코드는 기존 보류 납기와 변경한 날짜 및 초안의 저장 동작을 구분한다.
- 치과·기공소 DEV 테스트 계정은 기존 로컬 보안 저장소를 사용했다. 전용 브라우저는 사용자 로그인 후 같은 인증 세션에서 두 주문을 확인했다.
- Jira DL-17535에 DEV 검증 댓글 45474 기록. 사용자 요청으로 웹 2fdc52167(4파일, 보류 주문의 치과앱 수정 연결과 기존 납기 보존), 치과앱 ffc90f142(8파일, 치과앱 보류 주문 옵션 수정 및 재제출)을 각각 origin/feat/DL-17535에 푸시했다. 원격 SHA 일치와 양쪽 clean 확인. 웹 훅의 Next.js 타입 선언을 생성하고 같은 저장소의 기존 커버리지 기준을 재사용해 커밋·푸시 검사를 통과했다. 이후 사용자 요청으로 같은 브랜치에서 코드 확인용 Draft PR을 생성했다.
- 웹 [#5012](https://github.com/Innvoaid/dentlink-client/pull/5012/files)는 master 기준 1커밋·4파일, 치과앱 [#375](https://github.com/Innvoaid/dentlink-app/pull/375/files)는 main 기준 1커밋·8파일이다. 두 PR의 GitHub Draft 상태, [WIP] 제목, DRAFT 라벨, 원격 head SHA와 변경 파일 일치를 확인했다. 웹 E2E 가드는 기존 일반 웹 경로·저장 요청·상태 검증과 대조해 NO_IMPACT로 통과했다. 이번 PR 생성 때 추가 E2E 실행은 없었다.
- Frankie 하위 Jira DL-17535에 두 PR과 검증 근거를 댓글 45478로 연결했다. 코드 확인을 위해 열어 둔 상태로 다음 릴리즈 지시까지 대기. 릴리즈 버전·머지·배포는 별도 결정.
