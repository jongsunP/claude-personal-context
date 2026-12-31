## 2026-12-31 사무실 Mac 경로 이전

- 사무실 Mac은 `~/Repository-personal` 아래 action-sports-journal-app, codex-personal-context, wake-ride, wake-ride-lab, wake-ride-unity를 둡니다. 회사도 같은 공통 기록 정본을 씁니다. 다른 기기 경로는 유지합니다. 기존 숨김 링크는 예전 세션과 Unity Hub용이며 실제 작업은 새 경로입니다. ASJ 메인/서브 이력과 소속을 유지하고 신규 Codex 회사·ASJ 세션 실행과 공통 기록 접근을 검증했습니다.
- ASJ와 공통 기록 저장소를 비공개로 바꿨습니다. ASJ master 2f16fa0은 경로 관련 변경만 포함합니다. 미커밋 WebView 7개 파일은 원본을 유지하고 비공개 archive/asj-webview-20261231 태그로 따로 보관했습니다. Unity v93 소스 59a3706과 Lab 80c910b 스냅샷도 비공개로 보관하고 유료 자산과 빌드 파일은 제외했습니다. Sites 변경과 ASJ 제품 추가 개발은 없습니다.

## 2026-12-29 ASJ 메인세션과 서브세션 · Action Sports Journal

- ASJ 메인세션(01a2a67f-a070-75b0-bad8-61e18ff533bd)은 앱과 Wake Ride의 기획, 기술 판단, 승인된 개발과 QA, 기록을 맡습니다. ASJ 개발세션(01a2a68f-f3a3-7863-8bd3-e04270e8b40a)은 보관했습니다.
- ASJ 서브세션(01a2c04e-ac8b-73d0-9831-6a26397277f3)은 BGM을 포함한 ASJ 전반의 질문·조사·검토용입니다. ASJ와 Wake Ride 개인 기록을 먼저 보고, 최신 맥락이 더 필요하면 메인의 기존 대화를 읽기 전용으로 확인합니다. 진행 확인을 위해 메인에 질문이나 프롬프트를 보내지 않습니다. 계획과 반영·배포를 구분하고 확인하지 못한 부분을 밝힙니다. 별도 요청이 있어야 메인 전달이나 개발을 실행합니다.
- 정본은 ~/Repository-personal/codex-personal-context/projects/action-sports-journal-app.md 입니다. 재개 시 원격을 먼저 확인하고 제품 문서는 ASJ 저장소의 README 순서를 따릅니다.
- 2026-12-29 ASJ 서브세션에서 Wake Ride 배경음악, 효과음, 진동 효과, 앱 출시를 검토 후보로 기록했습니다. BGM이 먼저 떠오른 아이디어이며 웹 적용 시점과 앱 출시, 개발 순서는 미정입니다. 사용자는 AI 음악 제작과 유통 기초를 알고 있습니다. 레퍼런스의 분위기를 일상어로 받아 Suno 연주곡 프롬프트와 Unity 적용을 돕고, 무료 시안과 유료 신규 생성곡, 게임·개인 게시와 정식 음원 유통을 구분합니다. 세부 구상은 정본의 ‘ASJ 서브세션 · Wake Ride 검토 주제’에 있습니다. 실행이나 메인 전달 없이 다음 질문까지 대기합니다.
- 현재 메인의 실제 작업 경로는 ~/Repository-personal/action-sports-journal-app 입니다. 프로젝트에 상위 ~/Repository도 연결된 상태입니다. 회사 업무, 계정, 서명, 환경 및 실행은 분리합니다. 앱 코드 변경, 빌드, 배포, DB 쓰기, 비용 발생 및 제품 Git 반영은 기존 승인 범위를 지킵니다.
- 2026-12-24 데스크톱 ASJ 소속과 단일 워크트리 master c755d6f의 원격 일치 확인. ASJ 명령에만 Node 22를 지정해 의존성, 타입, Expo 설정, 지식 규칙·코칭 예제 검사를 통과했습니다. iPhone 감지와 로컬 개발 인증서의 개인 팀 일치를 확인했습니다. 실제 빌드의 팀과 프로비저닝은 미확인입니다.
- 앱 실연동 전 ASJ 분석 서버 주소와 Supabase URL·공개 키 복원 및 푸시 설정 확인이 필요합니다. 서버, DB, 실제 영상, 기기 앱, 유료 호출은 검증하지 않았습니다. 이후 작업은 기준 영상 준비 및 TS/HS 판정 근거 확인입니다.

- 2026-12-24 19:37 KST SUWONJSPARK88 개인 웨이크보드 웹게임 버전 12 공개 완료. 기존 공개 주소 https://wake-ride.parkjongsunfrankie.chatgpt.site 유지. 게임 전용 ~/Repository/wake-ride main 41d4c75. 조작, 로프·팔, 좁은 화면 안내와 착지 판정 개선. 189개 테스트 통과, 비로그인 HTTP 200과 게임 본문·스타일·스크립트 일치 확인. 실기기 양손 조작과 장시간 성능은 미검증. ASJ 원본과 회사 업무 분리 유지. 복귀 기준은 ~/Repository/codex-personal-context/projects/wake-ride.md 의 버전 12 공개 기록. AI 분석용 트릭 판정 레퍼런스를 찾다가 게임을 만든 경위이며 모델 추가 학습을 했다고 표현하지 않음.

- 2026-12-24 19:43 KST 개인 게임 v12 41d4c75 링크 공유 후 추가 검토만 진행. 수동 턴과 점프 드래그 타이밍, 역순 로프 관통 49/864건, 90초 점수 역전, 연습 복귀 및 작은 가로 화면 결과 겹침. 재현 절차와 실험 결과는 ~/Repository/codex-personal-context/projects/wake-ride.md의 공개 버전 12 추가 검토에 기록. 게임 소스와 공개 버전 유지.

- 2026-12-24 19:54 KST SUWONJSPARK88 v13 기존 주소 https://wake-ride.parkjongsunfrankie.chatgpt.site 공개 완료. 도크 자동 점프스타트와 일시정지 버전 표시, 197개 통과 및 공개판 확인. 개인 GitHub https://github.com/jongsunP/wake-ride 비공개 main v12 5b55f5b → v13 5434d39. ~/Repository/wake-ride main은 Sites bbaa906, github/main과 파일 동일. 회사 이메일 분리를 위해 이력 별개, 동기화 방법과 다음 수동 턴·드래그·역순 로프 등 검토 내용은 ~/Repository/codex-personal-context/projects/wake-ride.md (1df0873) 참조. ASJ 앱 변경 없이 게임만 배포.

- 2026-12-24 20:09 KST ASJ 웨이크보드 웹게임 v14 공개. 프로젝트명은 ASJ, SUWONJSPARK88과 개발자 이름은 일시정지에만 표시. 기존 공유 주소와 게임 단독 저장소 유지. GitHub jongsunP/wake-ride main 697236a, Sites 8a5b69c 파일 일치, 비로그인 200 및 공개판 확인. 수동 턴·드래그, 로프·글라이드, 90초 상위 10회, 모바일 복귀·좁은 화면 개선. 262개 테스트 통과. 실기기 양손·앱 전환·장시간 성능 미확인. 상세 및 이력 분리 원칙은 ~/Repository/codex-personal-context/projects/wake-ride.md 참조.

- 2026-12-24 ASJ v14 유료 앱 품질 검토. 웹·Github v14 유지, 수정이나 배포 없음. 같은 틱 양손 해제·점프 순서, 준비 시 진입면, 기술별 이륙과 시범-수동 타이밍, 평수 고난도 기술, 로프 장력·시점·반사, 유료판 진행과 기록을 검토했습니다. 근거와 제안은 ~/Repository/codex-personal-context/projects/wake-ride.md 의 동명 절 참조. 모두 검토 의견으로 미구현.

- 2026-12-24 ASJ 개인 웨이크보드 웹게임 v15 공개. ~/Repository/wake-ride 전용 폴더, 개인 비공개 GitHub jongsunP/wake-ride main 6a8b3ff와 Sites 59af2c7 트리 동일, 이력 합치지 않음. 기존 공개 주소 https://wake-ride.parkjongsunfrankie.chatgpt.site/ 비로그인 200 및 v15 확인. 양손 입력·팝·블라인드·그랩·로프·물보라·자동 구도, 5회 대회·설정·직접 도전·시범 비교·선택형 효과음·무음 영상 저장 개선. 테스트 289개, 브라우저 수동 착지, 대회, MP4 디코딩 확인. 로그인과 자동 보존 없음. 다음은 iPhone·Android 양손/복귀/녹화 공유/진동·발열과 실제 라이더 검증. 토큰 여유에 따라 검증 가능한 범위를 최대한 처리하고 나머지는 이어갈 수 있게 기록. 상세는 ~/Repository/codex-personal-context/projects/wake-ride.md f12e3ec.

- 2026-12-24 ASJ 게임 v16 공개. 과도한 무게 증가 없이 서울 도심 대회 색감·수면·계기판·착지 결과·버튼 디자인 개선. 개인 GitHub bd0cb56, Sites 6fb7e12 트리 일치 및 익명 200. 289개 통과, 2,922프레임 3D 부하 추정 동일, 단일 HTML 15,239바이트 감소. 실기기 FPS·발열 미검증. 자세한 내용은 codex-personal-context/projects/wake-ride.md.

- 2026-12-24 ASJ 개인 웹게임 v17 일시정지 메뉴 재구성·산타 모자 기본 착용 및 설정 스위치·서울 업무지구 교체, v18 조이스틱은 화면 기준 라이더 좌우·보트 좌우 반전·측면 상하. 개인 GitHub 41e4d9f, Sites f13bf4b 트리 일치, 익명 200, v18 측면 공개 확인. 298개 통과. 실기기 QA는 별도. 상세 codex-personal-context/projects/wake-ride.md.

- 2026-12-24 ASJ 개인 웹게임 v19 한국 프로 라이더, 장비·그랩 개선 및 v20 강변 안개 보정 공개 완료. github/main a51d2fa, Sites f6291a7, 동일 소스. 익명 HTTP 200 및 공개 v20 확인, 테스트 300개 통과. v18 대비 라이더 버퍼 646272→209592바이트, 장면 최대 그리기 85회 유지. 보트 1.8배, 내 설정에서 모자 해제로 확인. 실제 휴대폰 장시간 FPS와 발열 미확인. 상세는 codex-personal-context/projects/wake-ride.md.

- 2026-12-24 ASJ 웹게임 v21 공개. 개인 wake-ride GitHub c5018f4, Sites c943919, 공개판 200과 본문 일치, 324개 테스트 통과. 왼손은 조향 후 현재 앞발·복귀 에지에 맞춘 기술, 오른손은 점프와 그랩·블라인드. 팝 시점 진입 정보는 착지 후에도 구분. 경기 영상 주요 구간 기준 자세 조정. 실기기 양손 간격·발열·FPS 확인이 다음. 상세 기록은 codex-personal-context/projects/wake-ride.md.

- 2026-12-24 ASJ 게임 공개 v23 고정. GitHub 439cf97, Sites 7252207, 355개 테스트 통과와 공개 v23 확인. 영문 고정 키캡, 전 그랩 길게 누르면 Bone, 관절·조명 개선. 다음은 상용 스포츠 게임급 모델 로컬 검증만. 상세는 codex-personal-context/projects/wake-ride.md.

- 2026-12-24 ASJ 공개 v23과 GitHub 그대로. Mac ~/Repository/wake-ride main 로컬에 모바일 버튼·상단 축소 및 90초 도전·5회 대회·시간 표기 제거, 353개 통과. 모델은 qa/lab 전용. controls.html과 compare.html 확인. 미배포, 실기기 검증 전. codex-personal-context projects/wake-ride.md 참조.

- 2026-12-24 23:04 KST ASJ 웹게임 리플레이·비교·녹화 제거, 자동 기술 및 연습 유지, 강조 버튼 가독성 수정. Mac 실시간 고해상도 선수 3시점 평균 2.39~2.50ms, 347개 테스트 통과. 전 구간 고해상도 실기기 확인 권장. 로컬만 반영, 게임 GitHub와 공개 v23 유지. 세부 결과는 codex-personal-context/projects/wake-ride.md 참조.

- 2026-12-24 23:16 KST ASJ 게임 기본판 v24 https://wake-ride.parkjongsunfrankie.chatgpt.site/ 및 전 구간 고해상도 V2 https://wake-ride-v2.parkjongsunfrankie.chatgpt.site/ 모두 공개. V2 /compare/와 /lite/ 포함 4개 비로그인 HTTP 200 및 파일 일치. 원격 확인에는 공개 URL 전달, Mac 로컬 링크 단독 안내 금지. 게임 GitHub 6adf3d6, 기본 Sites bf7a902, V2 Sites 59c3cbd, 349 테스트 통과. V2 포함 정본은 wake-ride이고 wake-ride-lab은 V2 배포 전용. 실기기 발열·입력 미검증. codex-personal-context/projects/wake-ride.md 참조.

- 2026-12-24 23:41 KST ASJ 게임 v25는 기존 공개판과 V2에 같은 고해상도 모델·게임을 배포하고 비로그인 본문과 자산까지 검증함. 이후 V2는 공개 개발판으로 먼저 검증하고 기존 주소는 공개판 반영 요청 시 업데이트함. Spin S, Raley F, G·H 해제. 점수·보트 속도 표시·버튼 크기 아래 옵션 제거, 준비 후 투웨이크 비거리 8.15m로 단축, 올백과 묶은 머리·성별·조끼·데크 선택·모자 기본 끔. GitHub jongsunP/wake-ride main bd12201, 테스트 354건 통과. 세부 기록은 codex-personal-context/projects/wake-ride.md 참조.

- 2026-12-25 00:06 KST 개인 웨이크보드 V2만 v26 배포 https://wake-ride-v2.parkjongsunfrankie.chatgpt.site/ . V1은 v25 그대로 유지하고 지시 후 반영합니다. ASJ는 내부명으로만, 멜버른 수변과 작은 목재 폰툰·와인색 인보트, 기존 0.7×가 기본 1.0×, 남녀 얼굴·헤어·소매 구분. 준비! 전 수동 정지·알리, 후 손 놓으면 자동 복귀, 뒷발과 테일 쪽으로 줄에 맞서 기대는 슬라럼. GitHub 249efd4, V2 Sites 5f0c9a6. 테스트 372건·V2 세 공개 응답 ASJ 0건. 실기기 미확인. codex-personal-context/projects/wake-ride.md 참조.

- 2026-12-25 00:15 KST 개인 게임 V2 v27 https://wake-ride-v2.parkjongsunfrankie.chatgpt.site/ 공개 검증, V1 v25 그대로. 보트 1× 양쪽 웨이크, 측면 1× 선미와 선수, 세 시점 0.5× 축소 및 수동 슬라럼 중간 정지 시 시점 방향별 이중 꺾쇠. 실제 점프 물리 유지. 테스트 382건, GitHub 61706a5, V2 7a97001. 실기기 체감 미검증. codex-personal-context/projects/wake-ride.md 참조.

- 2026-12-25 00:28 KST 개인 게임 V2 v28 https://wake-ride-v2.parkjongsunfrankie.chatgpt.site/ 공개 검증. V1은 v25 유지. 왼쪽 아래 S Raley·F FSpin·G BSpin. 백스핀 탭마다 180도 누적, 2회 백3, 3회 백5. 보트/측면 선수 약 50/20% 확대, 투웨이크 약 2.05m, 선미·웨이크 시야와 쉬운 입력 유지. 411건 통과. GitHub 4ee2da1, V2 df795df. 실기기 체감 미확인. codex-personal-context/projects/wake-ride.md 참조.

- 2026-12-25 00:41 KST 개인 게임 V2 v29 https://wake-ride-v2.parkjongsunfrankie.chatgpt.site/ 배포 및 비로그인 확인. V1 v25 유지. 보트·측면은 선수 중심으로 확대하고 로프·비거리 물리 유지. BSpin(G) 첫 탭부터 회전, 두 번째부터 즉시 가속, 팝 전 연타 합산. KGB는 시범 순서 유지. 414건 통과, 브라우저 BS 360/540° Blind 클린 착지. GitHub 4b5e8b2, V2 b60c54b. 폰 실기기 체감 미확인. codex-personal-context/projects/wake-ride.md 참조.

- 2026-12-25 00:57 KST 웨이크보드 V2 v30 https://wake-ride-v2.parkjongsunfrankie.chatgpt.site/ 공개 검증. V1 v25 유지. 시점별 강조는 카메라 임의 회전 금지. v28처럼 정측면 복원 후 화면상 거리만 단축하고 보트 시점 수면 폭은 가로 60%로 표시. 테스트 416건, 로프 중심선 검사 73,476건. GitHub 108414f, Sites c8a30f3. 실기기 체감 미확인. codex-personal-context/projects/wake-ride.md 참조.

- 2026-12-25 01:05 KST 웨이크보드 V2 v31 https://wake-ride-v2.parkjongsunfrankie.chatgpt.site/?v=31 배포. 보트 간격 +12%, 측면 줄 약 +10%, 선수 54→58%, 두 시점 웨이크 둥글게, 투웨이크 상승폭 25% 감소. 시점 방향과 물리 유지. 417건 통과. GitHub bde80de, Sites 02f0756. V1 v25 유지. codex-personal-context/projects/wake-ride.md 참조.

- 2026-12-25 01:18 KST 웨이크보드 V2 v32 https://wake-ride-v2.parkjongsunfrankie.chatgpt.site/ 배포. 보트 선수 크기를 기본 시점과 맞추고 물결 높이 -30%, 마루 간격 +9%. 정측면 선수 위치 58→60.7%, 투웨이크 상승폭 v31 대비 -27%. 418건 통과. GitHub 95df82c, Sites 0869fcd. V1 v25 유지. codex-personal-context/projects/wake-ride.md 참조.

- 2026-12-25 01:34 KST 개인 웨이크보드 게임 v32 확정. 상용 https://wake-ride.parkjongsunfrankie.chatgpt.site/ 과 개발 https://wake-ride-v2.parkjongsunfrankie.chatgpt.site/ 동일 게임 확인. 다음 작업은 개발 V2에서 먼저 진행·검증하고 명시적인 상용 반영 요청이 있을 때만 검증된 버전을 상용에 배포합니다. GitHub jongsunP/wake-ride 95df82c, 상용 Sites c068170, 개발 Sites 0869fcd. ASJ 원본 앱·분석과 회사 프로젝트는 별도입니다. codex-personal-context/projects/wake-ride.md 참조.

- 2026-12-25 01:43 KST v32 상용·개발 동일 기준점 저장 후, 기존 자동 기술의 초기 남성 시범 빈 화면 및 연습 안내·Bone 그랩 핸들 관통을 개발판 v33에서만 복구했습니다. 상용 v32 고정. GitHub 44498a3, 개발 Sites 6f486fa. 자동 테스트 424건 통과. 다음 검토 후보는 동시 조향과 기술 판정 불일치, 핸들 패스, 시범 착지 거리, 작은 화면 설정입니다. codex-personal-context/projects/wake-ride.md 참조.

- 2026-12-25 01:51 KST 웨이크보드 v34 상용·개발 동기화 완료. v33 복구 및 조향·기술 동시 입력, 그랩 연계, 핸들 패스 자유 팔 보정. 431개 테스트, 비로그인 두 주소의 게임 내용 일치. GitHub cb199d7, 상용 51c883c, 개발 99a3c75. 텐트럼 손목 부근 일부 겹침 잔존. 우선순위 2까지로 종료·대기. 이후 개발은 V2 우선, 상용은 별도 요청 시에만. codex-personal-context/projects/wake-ride.md 참조.

- 2026-12-25 02:12 KST 웨이크보드 v35 개발·상용 동기화. 준비 전 연속 커팅 거리로 점프 높이 결정, 웨이크 통과 시 감속과 누적 거리 80% 차감. 알리와 준비 후 투웨이크 유지. 테스트 437개, 공개 주소 두 곳 게임 코드 일치. GitHub 77bd80a, 상용 e4e9f23, 개발 893891d. 정리 후 대기, 다음은 V2 우선. codex-personal-context/projects/wake-ride.md 참조.

- 2026-12-25 10:53 KST 웨이크보드 v36. 사용자 변경 지시로 별도 요청 전까지 항상 개발 V2 검증 후 상용까지 같은 버전을 함께 배포. 실제 공중 웨이크 경로로 알리, 원웨이크 인아웃·아웃인, 투웨이크 구분. 조향 해제 직후 관성 소폭 보강, 경사면 팝 개선. 테스트 447개, 두 공개 주소 게임 일치. GitHub aa4f4e1, 상용 73c791e, 개발 be8e043. codex-personal-context/projects/wake-ride.md 참조.

- 2026-12-25 11:07 KST 웨이크보드 v37 양쪽 배포 완료. 웨이크 높이·오르막 수면 상승에 맞춰 짧은 원웨이크 팝 보강, 평수면 알리와 준비 투웨이크 유지. 테스트 451개, 공개 두 주소 게임 일치. GitHub ee727b3, 상용 65c1ce5, 개발 5edb671. 별도 요청 전까지 개발 검증 후 상용에도 함께 반영. codex-personal-context/projects/wake-ride.md 참조.

- 2026-12-25 11:25 KST 웨이크보드 v38 양쪽 배포 및 공개 코드 일치 확인. 공중 조향 차단, 남은 관성으로 감속, 첫 립을 지난 뒤 횡단 보조 해제, 경사 수면 14cm부터 원웨이크로 판정. 테스트 460개, 1,692조건 공중 좌우·중립 결과 동일. GitHub 6779a56, 상용 5078ba7, 개발 27962c4. 개발 검증 후 상용에도 계속 함께 반영. codex-personal-context/projects/wake-ride.md 참조.

- 2026-12-25 11:45 KST 웨이크보드 v39 개발·상용 배포, 두 기본 주소 게임 일치 확인. 사용자 선택 폭에 따라 바깥에서 안으로 돌아오는 동안만 추가 관성, 평수면·정점 팝 유지, 손 뗀 뒤 속도 복원 제거. 467 테스트, GitHub 64eaca3, 상용 e2af3e1, 개발 26fdc27. 운동역학 조사 및 다음 검토는 늦은 투웨이크 보조 급단차와 플립의 줄 길이, 트립 엣지와 착수 하중. 계속 두 환경 동시 반영. codex-personal-context/projects/wake-ride.md 참조.

- 2026-12-25 13:20 KST 웨이크보드 v40 개발·상용 배포 및 공개 주소 양쪽 게임 일치 확인. GitHub aca84a2, 상용 1023d8b, 개발 1492aa8. 직진 데크와 상하체 분리, 뒷발 쪽으로 기대고 슬라럼은 배를 보며 어프로치 유지. 높이뛰기 배면뛰기처럼 가슴을 열고 골반을 넘기는 Tantrum. 늦은 팝, 로프 길이, 엣지 전환, 착지 하중, 자동 기술 거리 및 조작 개선. 테스트 485개 통과. 계속 개발 후 상용 동시 반영. codex-personal-context/projects/wake-ride.md 참조.

- 2026-12-25 13:44 KST 웨이크보드 v41 개발·상용 배포 및 두 게임 일치. GitHub 1abcacd, 상용 12f8b0f, 개발 4288a51. 주행은 배를 보는 이전 지시를 대체해 진행 방향을 바라봅니다. 노즈는 살짝 들고 골반·앞뒷다리·양팔의 각도는 비대칭, 기술 전용 자세 유지. 텐트럼 팝 전 데크의 불필요한 방향 전환 제거. 얇은 주황 로프와 노란 그립. 488개 테스트 통과. codex-personal-context/projects/wake-ride.md 참조.

- 2026-12-25 14:09 KST 웨이크보드 v42 개발 Sites 19 → 상용 Sites 35 배포 완료. 두 공개 게임 일치, GitHub 881dcbf, 상용 95bc00f, 개발 9c25ba0, 493개 테스트 통과. 실제 폰 체감 미검증. 기본 BBP는 덕 스탠스, 뒷발 쪽으로 열린 골반, 트릭스키처럼 노즈 대각선으로 굽히는 앞무릎과 하중 받는 뒷다리, 테일 잠김. 기술 자세 별도. 텐트럼은 팝 직전 노즈가 선수 6시, 테일 선미 12시로 정렬된 뒤 배면뛰기. TS 프론트롤은 사람 기준 앞구르기이며 사선 웨이크 때문에 노즈 쪽으로 보일 수 있음. 스켈크로우·크로우모브도 같은 바탕. 강한 복귀 글라이드만 활강 연장. 차분하고 얇은 로프. ASJ의 향후 실제 영상 분석 관찰 기준과 게임 수치 구분은 codex-personal-context/projects/wake-ride.md 참조. 별도 변경 전까지 개발 검증 뒤 상용에도 동일 배포.

- 2026-12-25 14:33 KST 웨이크보드 v43 개발 Sites 20 → 상용 Sites 36 배포 완료. 게임 동일, GitHub 5535597, 상용 c516389, 개발 dc32ad0. 498개 테스트, 844×390 키보드 HS Tantrum·TS Back Roll·TS Front Roll CLEAN. 실제 폰 미검증. BBP는 평소 양 무릎을 더 모으고 편하게 펴며 힘쓸 때만 깊게 굽힙니다. 텐트럼과 토백롤은 가슴·골반이 넘어간 뒤 두 발이 함께 따라오는 배면뛰기. 토백롤은 토 엣지와 늦은 뒷손 해제로 구분하되 단일 단서로 판정하지 않습니다. 주선 블루, 삼각 연결부 민트, 그립 아이보리. 실제 경기와 대조할 ASJ 관찰 기준은 codex-personal-context/projects/wake-ride.md. 원본 앱과 분석 엔진 유지.

- 2026-12-25 15:14 KST 웨이크보드 v44 개발 Sites 21 → 상용 Sites 37 배포 완료. 양쪽 비로그인 HTTP 200 및 게임 동일. GitHub b4d17b5, 상용 5a6fc7d, 개발 539f328. 504개 테스트, 로컬 Q TS Back Roll·E Front Roll 및 일시정지 v44 확인. 폰 미검증. BBP는 앞무릎을 펴고 뒷발에 싣고 노즈를 조금 듭니다. 슬라럼은 데크가 선행하고 시선은 배와 진행 방향 사이, 복귀는 진행 방향. TS 다운은 골반을 테일 쪽으로 돌리고 뒷어깨만 조금 엽니다. 핸들은 허리 가까이, 굽은 팔꿈치는 몸통 가까이. 보트 시점 줄 굵기 완화, 굵은 브라이들과 와인색 그립. 상세 근거는 codex-personal-context/projects/wake-ride.md. ASJ 앱은 그대로, 사용자 피드백까지 대기.

- 2026-12-25 15:30 KST 웨이크보드 v45 개발 Sites 22 → 상용 38 모두 공개 확인. GitHub 08e994f, 상용 3cd15ec, 개발 dc3f4e4. 507개 통과, 실제 폰 미검증. 슬라럼은 어깨와 골반 같은 방향, 실제 토사이드 나가기는 닫힌 상체와 진행 방향 시선, 힐사이드는 배와 진행 사이. 준비 후 배를 확인하고 복귀는 웨이크를 봅니다. TS 복귀 다운만 허리·가슴 비틀림. 원호의 가속분을 자세와 물보라에 연결하고 팔꿈치 입체감 및 BS540의 브라이들 간격을 개선했습니다. 자세한 기록은 codex-personal-context/projects/wake-ride.md.

- 2026-12-25 18:13 KST 웨이크보드 v46. 개발 Sites 23 → 상용 39 모두 공개본 일치. GitHub 7ebbdd2, 상용 b382fc3, 개발 7c7c8ef. HS Tantrum·TS Back Roll은 트릭킹 백플립의 수직 팝 → 무릎과 데크 상승 → 공중 배면 순서. 초반 상체 던짐은 오류. 한 장으로 단정하지 말고 진입 엣지·순서를 확인합니다. 손잡이와 팔 간섭 보정. 자동 테스트 509개 통과, 휴대폰 미검증. 세부 기준은 codex-personal-context/projects/wake-ride.md의 ASJ 관찰 기준과 v46 참고.

- 2026-12-25 웨이크보드 고급기술 이름만 조사. v46 그대로. codex-personal-context/projects/wake-ride.md의 Wrapped 표 참고. 랩 진입, 공중 패스와 Olé, 블라인드 착지, 스탠스와 회전 순서를 구분합니다. 랩 진입과 블라인드 착지는 공존할 수 있습니다. 제안은 Wrapped TS BS 180·HS FS 360부터, 기존 KGB와 Wrapped KGB 비교. 구현 미승인.

- 2026-12-25 웨이크보드 고유 기술명만 추가 조사. v46 유지. codex-personal-context/projects/wake-ride.md의 Zero, Mobes and Olé 참조. 제로는 3 to 3(FS360→BS360)이 유력, 009 별개. 모브 이름 미확정. Whirlybird는 Tantrum+Olé BS360, Big Worm은 TS Front Roll+Olé FS540. 고유 기술명·방향 반전·핸들 경로 구분. 대회 영상 프레임 검증은 추후.

- 2026-12-25 Wake Ride v48. 개인 GitHub a312263f, V2 Sites 25 및 상용 41 모두 v48 검증. 기존 14 + 신규 50 시범, 고급(X)·Wrap(Z)·QWER 예약과 실주행, 두 스탠스. 영상만드는남자VM의 스핀/프론롤/백롤/텐트럼 네 편과 실사 참조. ASJ는 랩 진입·패스·Olé·되감기와 착지 그립을 구분. 533개 통과, 400회 착지. 잔여는 일부 고회전의 순간 장비 간섭과 모바일 실기기 확인. 앱·회사 무관. 상세 codex-personal-context/projects/wake-ride.md.

- 2026-12-25 19:51 KST Wake Ride v49 GitHub 29e9a3d, 개발 26·상용 42에 원웨이크 대기만 보정해 양쪽 HTTP 200 빌드 일치. 534개 테스트·400회 고급 착지 통과. 모델링 전 별도 기준점. 콘텐츠·리워드 보류.

- 2026-12-25 20:00 KST Wake Ride v50 GitHub f7caaf1, 개발 27·상용 43 동일 게임 확인. v49 보정판 뒤에 얼굴·무릎·소매·부츠와 조끼 LOD 추가. 542개 테스트와 400회 착지 통과. 실제 폰 성능, 근접 경계·고회전 로프는 추가 검증 대상.

- 2026-12-25 20:11 KST Wake Ride v51 마네킹 실험은 개발 V2 전용(Sites 28 e7fb05e3), 상용 v50 Sites 43 유지. 개인 GitHub 0ab5b30과 로컬 4a18633 동일 트리. /compare/에서 v50 선수와 수동·자동 동작을 나란히 검토 가능. 마네킹 상용 전환은 별도 요청 대기.

- 2026-12-25 20:24 KST Wake Ride v52 개발 V2 Sites 29 b8e77b41 인체 모델과 /compare/ 세 모델 비교 배포, /mannequin/은 v51. 상용 v50 유지. GitHub 85d138c과 로컬 3fc8cfd 동일 트리. v51과 v52가 관절 16개를 공유하며 상용 전환 요청 대기.

- 2026-12-25 20:48 KST Wake Ride v53 개발 V2만 Sites 30, GitHub 889b056. 앞으로 인체 기본으로 V2에서 세부 조정. 남성·여성·마네킹을 성별에서 상시 전환. 어깨·팔꿈치, 양쪽 진입 전경, 토 진입 골반과 양어깨 열기, 무릎 압축·팝·착지 및 랩 보정. 상용 v50 유지, 명시적 요청 때만 상용 반영. 세부 기록은 codex-personal-context/projects/wake-ride.md.

- 2026-12-25 21:01 KST Wake Ride v54 개발 V2에만 Sites 31, GitHub 10de8c9. 마네킹은 전용 격자 훈련실, 인체는 강변. 어깨 피부를 관절선 가까이 조정하고 지상 무릎 굽힘 소폭 증가. 준비 첫 프레임부터 배를 바라보고 힐 진입은 상체를 세우며 토 진입은 뒷발 쪽으로 조금 이동. 상용 v50 유지. codex-personal-context/projects/wake-ride.md 참조.

- 2026-12-25 21:26 KST Wake Ride v55 개발 V2만 Sites 32, GitHub a73ec25. 강변과 훈련실의 모든 캐릭터는 같은 판정을 사용하고 훈련실 점선은 각 웨이크 안쪽 0.92m·바깥쪽 1.07m 진입 경계와 일치. 준비 시선은 배와 진행 방향의 중간. 무릎 소폭 더 굽힘, 힐 진입 흉곽을 수면 기준 수직에 가깝게, 상박·하박 각각 5% 단축. 상용 v50 유지. codex-personal-context/projects/wake-ride.md 참조.

- 2026-12-25 21:41 KST Wake Ride v56 공개판 Sites 44·개발 V2 Sites 33, GitHub e8093cd. 마네킹 기반 얇은 스킨과 양팔 추가 단축, 기본 TS Front Roll·Scarecrow 양손 그립, 준비 색상 변경. 사용자 상시 지시로 앞으로 개발·공개 배포마다 codex-personal-context/projects/wake-ride.md의 ASJ 관찰 기준과 버전 기록에 재사용 단서·예외·실사 검증 여부·게임 전용 수치를 구분해 기록합니다. 그랩·패스·가림과 추가 회전은 별도 관찰. 향후 공개판 반영은 사용자 요청 시.

- 2026-12-25 21:54 KST Wake Ride v57 개발 V2만 v57 MPFB(Sites 34 bf8b227c), GitHub main c61fb6e. 개발판 /와 /external/은 새 남녀 몸통·팔다리, /human/·/mannequin/·/lite/는 기존 v56, /compare/에서 삼자와 2분할 비교. 상용 Sites 44 v56 파일 일치. 565개 테스트와 400착지 통과, 64개 시연 256조합 3,840프레임에서 v56 관절·그립 일치. 실제 휴대폰 성능과 채택은 미결. ASJ는 체형·착의로 달라지는 윤곽과 관절 중심을 구분하고 가림을 미확인 처리. projects/wake-ride.md 참조.

- 2026-12-25 22:17 KST Wake Ride v58 상용 Sites 45 bea25d9와 개발 35 08b8467 모두 v58 · MPFB, GitHub main ae39b40, 공개 7경로 빌드와 일치. 보트 시점 피드백을 모든 시점에 반영. 팔 3.3% 단축, TS 앞어깨 개방·HS 가슴 쏠림 완화, 마네킹 대비 팔과 종아리 보강, 남녀 얼굴과 젖은 헤어 변경. 판정·점선 폭 1.99→2.28m. ASJ 관찰 기준 8에 보트 원근과 어깨·골반·하체 축 분리 기록. 게임 수치를 실사에 그대로 쓰지 않음. 566개 테스트 및 844×390 브라우저 확인, 실물 폰 FPS·실사 미검증. 다음은 보트 시점에서 사용감 확인. ASJ 앱 변경 없음. 자세한 배포·검증 기록은 codex-personal-context/projects/wake-ride.md.

- 2026-12-25 22:29 KST Wake Ride v59 상용 46 (414716e)과 개발 36 (7adbffc) v59 · MPFB 배포. 7개 주소 원본 일치. GitHub main 424de0e. 마네킹 v58 관절·장비 유지 확인 1,792표본. 인체만 약 7등신으로 머리를 키우고 허벅지와 반바지 안쪽 볼륨 보강. 토사이드 어프로치에서 앞골반 쪽 그립 위치와 바 회전만 조정해 보트 시점 하박 투영 17.40→15.25px, 팔 길이는 동일. 568개 테스트 통과. ASJ 관찰 기준 8에 그립과 원근, 의복 가림 기록. 실제 폰 체감 미확인. 상세 기록은 codex-personal-context/projects/wake-ride.md.

- 2026-12-25 22:49 KST Wake Ride v60 상용 Sites 47·개발 37 공개 및 GitHub 655241c 동기화, HTTP 7경로·571개 테스트 통과. 인체는 고정 등신 없이 스포츠모델 비율, 남성 올백·여성 짧은 웻슈트, 목·눈·헤어와 허벅지 연결 개선. 마네킹 유지. ASJ는 도크의 얕은 도약을 웨이크 팝과 구분하고 Tail Bone에서 뒷팔꿈치 테일 방향·앞다리 신전·반대 손 그립과 회전을 함께 추적합니다. TS Roll to Blind 인계는 허리에서 간격 확보. 실제 휴대폰 확인과 영상 검증은 별도. codex-personal-context/projects/wake-ride.md 참고.

- 2026-12-25 23:10 KST Wake Ride v61 · 개발 38에서 귀 뒤 보정 후 개발 39와 상용 48 동기화, GitHub e5f6a02, 7경로 및 테스트 575개 통과. 마른 머리 볼륨·이마선·뒤통수와 남성 운동선수 실루엣, 측면 뷰에서 화면 폭과 비율에 따라 선수 위치 변경. 마네킹 동작 유지. ASJ는 도크 기립→무릎만 눌러 도약→이륙 뒤 견인 반대로 버팀, Tail Bone에서 배꼽 쪽 전굴과 테일 쪽 가슴·시선 측굴 구분. 화면 거리로 물리량 추정 금지. 실사·실기기 별도. codex-personal-context/projects/wake-ride.md 참조.

- 2026-12-25 23:33 KST Wake Ride v62 · 개인 GitHub 71d3faa, 개발 Sites 40 34beac9, 상용 49 4837b80 모두 공개 확인. v61 인체 전용 자세 분기를 제거해 남녀·마네킹 공통 관절과 그립 기준. 도크는 핸들이 팔꿈치보다 약간 아래, Tail Bone은 데크 축과 중력에 대한 팔꿈치 방향·상체·시선 구별. 실사 ASJ 임계값으로 게임 수치를 사용하지 않음. 옆얼굴·헤어와 측면 화면 위치 보정. 전체 테스트 576개, 로프 검사 5개 통과. 폰 체감 미확인. 세부는 codex-personal-context/projects/wake-ride.md v62.

- 2026-12-26 00:08 KST Wake Ride v63 · 개인 GitHub 4d87a5e, 개발 Sites 41 57194e9, 상용 50 cf5a393 동기화, 7개 경로 빌드 일치. 578개 테스트와 별도 로프 5개 통과, 얼굴·머리 교차 16,096개 표본 0. 상용에서 남녀 전환 및 버전 확인. 남녀 반팔과 여성 일체형 쇼티, 스튜디오 볼륨의 올린 머리·긴 머리, 입체적인 옆얼굴. 배우 실물은 모델링하지 않음. HS·TS 어프로치에서 세 캐릭터 공통 상체를 조금 더 테일 쪽으로 옮김. 측면은 크기와 줌에 따라 라이더와 선미 간격을 조절. ASJ 분석 시 골반 대비 어깨와 머리 중심의 데크 축 투영과 중력 기준 기울기를 따로 기록, 카메라 원근·헤어·소매 가림에 주의. 게임 수치를 실사 기준으로 쓰지 않음. 확대 시 머리 묶음 표현이 남고 실제 폰과 실사 검증은 별도. 앱 무변경. 다음 사용자 피드백까지 종료.

- 2026-12-26 00:17 KST ASJ 실전 영상 검토표와 v63 이후 3D 표현 조사 · 개인 문서 projects/action-sports-journal-app.md에 실전 시도별 TS/HS 검토 양식 추가. 최종 진입의 엣지를 우선하고 진입·팝·공중을 분리, 가림은 반례로 세지 않고 unknown, 충돌은 ambiguous 사유 기록. 게임 수치나 자세를 실사 정답으로 사용하지 않음. projects/wake-ride.md에 공개 제작 자료와 소스·캡처 대조 기록. 1배 보트에서 상체·팔·핸들 명암, 여러 각도 헤어와 얼굴, 자세별 피부·소매 보정, 웨이크 거품과 원경 순으로 연구 후보. 실기기에서 프레임 시간과 내부 해상도 함께 비교. 조사와 문서화만 요청됨. 게임과 앱 코드·실사 분석·배포 작업 없음.

- 2026-12-26 00:33 KST Wake Ride v64 · 개발 V2만 Sites 42 (9210357), 개인 GitHub main 92a6d94, 상용 v63 Sites 50 유지. 보트 시점에서 헤어·눈가·옷·수면·배경 가독성 개선. v63 대비 관절과 그립 등 5,406쌍 일치, 테스트 580+5 통과. Mac 모바일 설정에서 해상도·그리기 횟수·프레임 중앙값 동일, 휴대폰은 미측정. ASJ에서는 소매·머릿결·깜빡임·잔류 거품과 실제 관절·시선·접촉을 구별. 개인 컨텍스트 projects/wake-ride.md 참고. 상용은 명시적 요청 시만.

- 2026-12-26 00:55 KST Wake Ride 상용 v64 Sites 51 (86909b2) 배포 성공. 개발 v64 Sites 42 유지. GitHub 92a6d94와 같은 소스 트리. ASJ 새 동작 기준 없음. 다음 모델은 조사만 함. 844×390 기본 보트에서 머리 약 16 CSS px라 어깨와 소매의 접힘을 먼저 개선하고, 헤어와 눈은 거리별로 최적화하며 근접 시 CharMorph Vitruvian 창작 헤드를 기존 관절에 맞추는 안. 개인 컨텍스트 projects/wake-ride.md 참고.

- 2026-12-26 02:25 KST Wake Ride는 개발 V2 v65만 배포(Sites 43 f68a63b, GitHub main 849dc53). 상용 v64 Sites 51 유지. Vitruvian 남녀 얼굴과 거리별 헤어·얼굴, MPFB 어깨·소매 및 조끼 변형. 583개 테스트와 v64 대비 자세 5,406쌍 일치. ASJ는 소매·헤어 외곽과 관절 중심을 구분. 실제 휴대폰 성능은 미검증. 다음 상용 전환은 별도 요청 시에만. codex-personal-context/projects/wake-ride.md 참조.

- 2026-12-26 09:12 KST Wake Ride v65 이후 몸 교체 검토만 진행. Vitruvian 몸 남녀 공통 축소 실험 3,706점 7,310삼각형(마감 전), 목·손목·발목 경계 5개. 기존 16관절과 조작 유지 가능, 새 가중치·의상·모바일 검증 필요. 코드·배포 그대로. projects/wake-ride.md 참조.

- 2026-12-26 09:31 KST Wake Ride 개발 V2 v66만 반영(Sites 44 48e2eab, GitHub 7405d77), 상용 v64 그대로. 남녀 Vitruvian 몸과 기존 관절, 남성 골반·다리, 여성 반팔 원피스 서프슈트. 알리 < 원웨이크 < 투웨이크 < 스핀 공중 접힘 강화. 590개 및 9,396쌍 검증. ASJ는 팝과 공중 회수 분리, 실사 각도 기준 금지. projects/wake-ride.md 기준 11 참조.

- 2026-12-26 10:14 KST Wake Ride 개발 V2 v67·v68만 배포 완료(Sites 46 96f40cb, GitHub 673c6a7), 상용 v64 유지. 선택 화면은 남성·여성·마네킹 순 고정, 차콜·청록과 네이비·라벤더를 3D에 연동. 남녀 도크, 마네킹 트레이닝. 남성 골반 축소와 투웨이크 무릎 회수 강화, 테스트 597개 통과. ASJ는 무릎 모음 단독으로 그랩을 판단하지 말고 손·데크 접촉과 가림을 구분. 실사 검증 전. codex-personal-context/projects/wake-ride.md 기준 12 참조.

- 2026-12-26 10:38 KST Wake Ride v69 개발 V2만 배포(Sites 47 a9f74c3, GitHub b1197ef). 상용 v64 유지. PC 그래픽 우선, 모바일 반응형·터치 유지. 선택창 남성/여성/마네킹 한 줄, 원화 기반 얼굴·헤어·조끼·아이보리 소재와 셀 명암. 600개 통과, v68 대비 상태 128,096틱과 포즈 12,582쌍 일치. ASJ 관찰 기준 12에 로프 가림·반사 예외 보완. 실사와 실기기 성능 미검증. codex-personal-context/projects/wake-ride.md 참조.

- 2026-12-26 11:03 KST Wake Ride v70 양쪽 배포. 개발 Sites 48 d2554a5, 상용 52 200ebc4, GitHub ee6c2bf. 원화 기반 얼굴·머리·조끼·팔, 강변 일러스트와 반사, 보트와 도크. 607 검사 통과, v69 대비 128,096틱과 12,582쌍 포즈 일치, WebGL과 원격 본문·이미지 검증. ASJ는 머리카락과 머리 방향, 반사와 실제 데크 구분. 실사·실기기 미검증. 후속은 남녀 피부 통일과 전신 실루엣. 상세 기록은 codex-personal-context/projects/wake-ride.md.

- 2026-12-26 11:18 KST Wake Ride v71 개발 Sites 49 4a2f2d1, 상용 53 500c5a4, GitHub 6ff60f3. 현실 비율 제약을 풀고 격투 게임처럼 남녀 전신 실루엣과 조끼, 팔다리, 얼굴 및 부츠를 조형. 얼굴·목·손·팔다리 같은 피부 광원 사용. 610개 통과, v70 대비 128,096틱·12,582쌍 일치, WebGL 남녀 보트 확대 및 원격 파일 일치. 고급 랩 2,024표본 중 기존 팔·바/브라이들 교차 63→60건, 새 교차 표본 0. 다음에 잔여 교차 확인. ASJ에서는 과장된 체격·명암·겹침과 실제 관절·패스 구분. 실기기·실사 미검증. 상세 codex-personal-context/projects/wake-ride.md.

- 2026-12-26 11:54 KST Wake Ride v72 개발만 Sites 50 d1c015a, GitHub 3e2964b, 로컬 86b2d33 동일 트리. 상용 v71 Sites 53 유지. 남녀 전신·근육·의복·헤어·표정·손가락·부츠·접촉광 개선. 3D 다운로드 이전 첫 선택 접수, 진행 표시와 중복 방지. 623개 통과, v71 128,096틱/12,582쌍 동작 일치, 2,024장 팔 겹침 60→48건 잔존. 5.3초 지연 로컬 성공, 실제 V2 3종 및 파일 8개 확인. 실제 폰과 영상 미검증. ASJ는 손목과 핸들·데크 상대 궤적의 접촉/분리 순서만 확인, 가림은 보류. 표정·주름·손가락만으로 판단하지 않음. 세부 기준과 다음 검증은 projects/wake-ride.md 참조.

- 2026-12-26 12:05 KST Wake Ride v73 개발판만 Sites 51 a4d78e5, GitHub fd2b5a6, 로컬 8100c60 동일. 상용 v71 유지. 모바일 터치 전용일 때 선수와 배경 및 해상도는 유지하고 수면 반사 재렌더를 제거, 잔물결과 상시 분무 축소. WebGL 120프레임 비교 세 시점 호출 23~28% 감소, PC 시간과 실기기 FPS 별개, 휴대폰 미측정. 626개 통과와 v72 128,096틱/12,582쌍 자세 일치, 원격 8개 대조. ASJ는 포말과 반사를 힘·팝의 단독 단서로 쓰지 말고 데크와 경사면·항적 단절과 접수를 확인. 실제 영상 미검증. projects/wake-ride.md 참조.

- 2026-12-26 12:12 KST Wake Ride v73 동기화 브레이크포인트. 상용 Sites 54 a40e80a appgdep_6b2f303bb2b0819199a10a8c336258e3 성공, 개발 V2 Sites 51 a4d78e5 그대로. GitHub main 14b41f2 동등. 게임 구현 변경 없이 README 버전만 정리. 두 빌드는 제목·검색 메타만 다름. 626개 통과 및 원격 게임·이미지와 상용 남녀·마네킹·보트·일시정지 v73 확인. ASJ는 반사·물보라 단독 판정 금지 유지, 영상·실기기 미검증. 요청 시 V2부터 재개, 상용은 별도 지시. 휴대폰 첫 선택/성능과 고급 랩 간섭은 검토 후보. projects/wake-ride.md 참조.

- 2026-12-26 12:19 KST Wake Ride v73 이후 V2 개선 조사만 완료. 게임·상용 Sites 54·개발 Sites 51 그대로. codex-personal-context 8ffe8c6 projects/wake-ride.md 참조. 로컬 Node 5회 중앙값으로 캐릭터 준비 남성 232·여성 301·마네킹 236ms. 보트 844×390 얼굴 기하 투영 약 14 CSS px. 선택한 외형 먼저 준비, 도크·시범도 화면 크기에 맞춰 경량화, 눈매·헤어 강조, Wrapped Moby Dick 삼각부와 Wrapped KGB 바·전완 간섭부터 비교 제안. 기기·게임 화면·실사 검증 미포함. ASJ는 팔 가림·손잡이 접촉·패스 구분. 구현 지시 시 V2부터, 상용은 별도 요청.

- 2026-12-26 13:04 KST Wake Ride v74 동기화. 개인 기록 97b23b7 projects/wake-ride.md. 개발 Sites 52 618181e, 공개 Sites 55 51aa2e3, GitHub e5d939f 동일 소스. 최초 선택 외형 우선, 모바일 도크·자동 기술 표시 크기별 정밀도, 눈·앞머리 그림자와 머릿결, 랩 패스 팔꿈치 개선. 637개 통과, 시뮬레이션 128096틱과 팔꿈치 제외 자세 12582쌍 일치. 원격 8+3개 파일 및 상용 마네킹→남녀·3.2배·v74 확인. 기하 교차 2024장 48→5, 별도 연속 656장 152→64. ASJ는 그립 양끝·받는 손·넘기는 손의 순서를 보고 가림은 유보. 실제 영상·휴대폰 미검증. 후속 조사만 완료, 다음은 V2에서 확대 첫 생성 분산, 중앙 배율 바 가림, KGB 0.825~0.883초 구간과 Moby Dick 분리 검토. 상용 변경은 별도 요청 시.

- 2026-12-26 13:08 KST ASJ 사용자 아이디어. 세션에 올린 본인 영상 하나에서 실제 자세와 타이밍, 실수까지 Wake Ride 관절형 마네킹으로 재현해 분석 피드백과 함께 본다. 같은 기술의 게임 시범으로 대체하지 않는다. 원본과 동기화해 비교하고 가림과 추정을 구분하는 것은 검증 제안이다. 구현·배포 없이 개인 기록만 남겼다. codex-personal-context projects/action-sports-journal-app.md 및 projects/wake-ride.md d6beb4a.

- 2026-12-26 13:10 KST 사용자 결정. 웨이크보드 세 기능은 직접 게임 플레이, ASJ 내 영상 분석, 동일 영상 속 실제 동작을 마네킹으로 재현하기다. 세 번째는 보류 TODO로 남기고 지금은 게임 개발 V2를 진행한다. codex-personal-context projects/action-sports-journal-app.md 7334428.

- 2026-12-26 13:19 KST Wake Ride 개발 V2 v75만 배포 완료(Sites 53, 7eca5a26), 상용 v74 유지. GitHub main 4cd4d76. 정밀 외형 첫 확대 분리·PC 보트 배율 이동·화면 밖 수면 생략·랩 팔 표면 보정. 646개 테스트, v74 대비 관절·그립과 동작 유지. 연속 랩 교차 64→26건 잔여, 실기기 성능 및 실사 검증 대기. ASJ는 표면 겹침으로 손 놓음 판정 금지. 게임·내 영상 분석·내 동작 마네킹 재현 중 재현은 보류 TODO. 상세 codex-personal-context/projects/wake-ride.md.

- 2026-12-26 13:25 KST Wake Ride 상용 Sites 56(6fd4c926)과 개발 Sites 53(7eca5a26) v75 동기화 완료. 개인 GitHub main 716d9d7. 646개 테스트, 원격 파일 4+9개와 상용 보트 3.2배 및 버전 확인. ASJ 랩 관찰 기준 동일, 실사 미검증. 개발판 추가 구현 없이 복구 후 오류 잔류, JUMP에서 밀어 그랩 시 Bone 누락, 짧은 화면 자동 기술·고급 겹침, 고주사율 연습 중복 그리기, 랩 확대 검토 순서로 기록. 상세 codex-personal-context/projects/wake-ride.md.

- 2026-12-26 13:35 KST Wake Ride v76 개발 V2(Sites 54, e644de6b), 상용 v75 유지. 개인 GitHub main eb89fe7. WebGL 복구, JUMP 슬라이드 Bone, 작은 가로 화면 버튼 간격, 고주사율 연습 중복 렌더 생략, 랩 전완 보정. 666개 테스트와 로컬 브라우저 그래픽 복구 5회·화면 26조건, 개발 9개/상용 4개 원격 대조. 근접 랩 일부 겹침, 실기기 성능 확인 남음. ASJ는 손-데크 접촉부터 다리 신전과 회수까지 관찰, 게임 입력 시간과 교차 수치는 배제. 실사 미검증. codex-personal-context/projects/wake-ride.md 참고.

- 2026-12-26 13:48 KST Wake Ride v76 상용 Sites 57(53e865fa)과 개발 V2 Sites 54(e644de6b) 동일, GitHub 7efa826. 666개 테스트, 양쪽 원격 파일 및 상용 Crow Mobe 연습 성공 확인. 후속 조사만 수행. 우선 Tantrum 앞팔꿈치 반전과 Elephant 등 로프 삼각부 도약, 직접 타기 예약 누락, 수동 추가 회전 1틱 경계. 그다음 화면 밖 선체, 세로 경량 외형 전환, 정지 줌, 수동 확대 화면 이탈·손가락. 기본 구도 유지. 실제 영상·휴대폰 성능 미측정, 게임 좌표를 ASJ 정답으로 취급하지 않음. codex-personal-context/projects/wake-ride.md의 v76 후속 검토 참고.

- 2026-12-26 14:46 KST Wake Ride v77 상용 Sites 58(96e061f1), 개발 V2 55(d850e869), 개인 GitHub main 274b4232 동기화. 직접 타기 예약과 팝 후 스핀, 방향키 유지, 텐트럼 팔꿈치·Elephant 삼각부, 6종 손끝, 수동 줌, 모바일 선체·정지·워커 개선. 688개 테스트, 128,096틱 기존 궤적 비교, 양쪽 원격 파일 및 상용 Crow Mobe 성공. ASJ는 손목·손끝·가림 및 팝과 회전 시작 구분, 실사 미검증. 후속은 겹치는 두 손가락 스핀과 정지 복귀, 확대 시범 안내 가림, 랩 삼각부 잔여 교차, 강변과 첫 인체 계산 순으로 검토만 완료. 정본 projects/wake-ride.md의 v77 후속 검토 참조.

- 2026-12-26 15:10 KST Wake Ride v78 상용 Sites 59(b181d5ba), 개발 V2 56(ac9f3f77), 개인 GitHub main 6aad9e28 일치. 스핀 연타와 준비 복귀, 가로 확대 안내·재생 막대, 랩/깊은 패스 삼각부, 강변과 인체 유휴 준비. 709개 검사와 128,096틱 비교, 개발 Wrapped KGB와 상용 Crow Mobe 성공 확인. 보트 급회전 53쌍과 별도 팔 교차 18/656 잔존. 후속 조사만 진행. 직접 타기 대기·빈 JUMP 예약 일치, 구피 3 to 1 바를 놓을 때 오른팔 644→645, 수동 측면 버튼 가림, 첫 조끼 워커 순. ASJ는 T 손잡이·바·팔의 상대 이동과 가림을 구분하고 게임 수치를 실사에 쓰지 않음. 실사·휴대폰 성능 미검증. 상세는 codex-personal-context/projects/wake-ride.md v78.

- 2026-12-26 16:39 KST Wake Ride v79 상용 Sites 60(929e0b05), 개발 V2 57(08eb1af1), 개인 GitHub main 7ed10417 동기화. 직접 타기 대기·JUMP 합류, 3 to 1 릴리스·랩 소매 교차, 모바일 버튼 사이 구도, 첫 조끼 준비. 734검사·128,096틱 비교, 상용 Moby Dick 예약 취소와 Crow Mobe 성공. ASJ는 자유 손·바·삼각부를 분리하고 가림·화면 밖·저속 보간을 구분. 실사·폰 GPU 확인 없음. 후속 검토만 진행. 자동 Wrap 취소, 여성 레귤러 Wrapped KGB 545~547, 확대 데크 끝, 법선 압축. 상세 codex-personal-context/projects/wake-ride.md v79.

- 2026-12-26 17:03 KST Wake Ride v80. v79 후속 네 항목과 추가 반복 검증을 묶어 개인 GitHub 6회 저장, main 31f945ee와 상용 Sites 61(47d1b8c1) 동일 트리. 개발 V2 58(8f025b83) 성공 후 상용 순차 배포. 수동 Wrap 복원·스위치 시범 방향·늦은 JUMP 예약·랩 삼각부·측면 최대 확대와 메뉴 보정·모바일 몸과 조끼 동적 전송량 25% 절감. 754개 통과, 물리 128,096틱 일치. 가로 수동 투영 데크 끝 이탈 2,046→64/27,288. 개발 Zero 취소·Wrapped KGB, 상용 Crow Mobe 성공 확인. 남는 일부 팔꿈치·삼각부 급변을 무리해서 줄이면 다른 방향의 교차가 증가해 제외. ASJ는 스위치 직후 실제 선행 발·바와 손목 연속성, 가림과 화면 밖 구별. 실사·실기기 FPS 미검증. 마네킹 영상 재현은 보류. 자세한 범위·예외는 codex-personal-context/projects/wake-ride.md 참조.

- 2026-12-26 17:11 KST Wake Ride v80 개발판 후속 구조 검토만 진행. 코드·배포 그대로. Method Bone·Melon Bone 24조합에서 발목 고정 상태로 앞무릎이 데크 상면 최대 26.4·6.7cm 관통. 부츠 입구·데크·양 무릎 제약을 먼저 검사하고 특히 Method는 골반과 데크 상대 자세도 함께 조정할 필요. Crow Mobe 540 삼각부 후보 전환, Discombobulator 팔꿈치 보정 반전, Blind Pete 자유 손의 어깨 접근을 구분. 영상 진행 구간별 팔·삼각부 공동 경로 및 연속값 보간 검토, 모두 미구현. 계측과 한계는 codex-personal-context/projects/wake-ride.md에 남김.

- 2026-12-26 17:43 KST Wake Ride v81. 최종본만 개발 V2 Sites 59(88325699) → 상용 62(626d7d59), 개인 GitHub fb8eb7a4와 상용 동일 트리. 그랩 하체·팔, 늦은 글라이드 입력, 등 뒤 패스·랩 로프 경로 개선. 764건 통과, 128,096틱 상태 일치, 데크·다리 교차 8,216표본에서 1,164→0. 상용 여성 보트 HS Method Bone·TS Melon Bone 직접 실행과 Crow Mobe 목표 성공 확인. ASJ는 데크 기준 발목·정강이와 무릎, 고정/인계 손, 바와 삼각부를 구분하고 가림은 불확실로 둠. 일부 랩 급변·세부 접촉, 실기기·실사 검증 남음. 게임 수치를 실사 기준으로 쓰지 않음. 영상 마네킹 재현 별도 보류. 상세는 codex-personal-context/projects/wake-ride.md.

- 2026-12-26 18:07 KST Wake Ride v82. 노즈 본 시선과 구피 HS 360·540의 바 경로 수정. 다른 그랩·물리·입력 유지. 개발 V2 Sites 60(3ac18f0b) → 상용 63(70581a54), 개인 GitHub 28f002b7과 상용 동일 트리. 766개 테스트 통과, 128,096틱 상태 일치. 개발 남성·상용 여성 보트 시점 양쪽 Nose Bone, 상용 TS Crow Mobe 착지 확인. ASJ는 앞손과 노즈·반대 다리·시선 전환·지지 손과 바를 구간별로 구분하고 가림은 불확실로 둠. 실사·실기기 미검증. 랩 순간 접촉·고배율 가림 한계와 기록은 codex-personal-context/projects/wake-ride.md 참조. 자동 개선 종료, 실제 사용자 피드백 대기.

- 2026-12-26 18:51 KST Wake Ride v83. 사용자 정정은 Tail Bone. 테일 쪽 상체·뒷팔과 전방 시선을 구분하고 Nose 전용 시선을 되돌림. 스핀·인버트 연계 시 바와 지지 팔 간섭 감소. 단독 본 하체와 그립, 물리·조작 유지. 개발 V2 Sites 61(ac447540) → 상용 64(e3791873), 개인 GitHub 89d84fe5와 상용 동일 트리. 767개 통과, 6종 71,496개 게임 자세에서 얼굴 대 팔·장비 중심선 교차 0, 남녀 조끼 대 장비 중심선 교차 0. 공개 남녀 보트 양방향 Tail Bone 확인. ASJ 관찰 기준과 실사·실기기 미검증, 확대 및 랩 한계는 codex-personal-context/projects/wake-ride.md 참조. 실사용자 피드백 대기.

- 2026-12-26 21:19 KST Wake Ride v84. 보트 랠리는 가슴·고개를 들고 견인점 쪽을 본 뒤 회전·회수에서 시선을 풀도록 수정. Method·Melon 스핀의 목 기울기, 얼굴과 조끼 앞 핸들 경로 개선. 개발 V2 Sites 62(80fc0759) → 상용 65(9280c17e), 개인 GitHub 352face3 같은 소스 트리. 771개 통과, 609개 동작 자동 점검, 배포본 남녀 HS·TS 확인. ASJ는 신전과 회수, 얼굴·흉곽·바의 가림, 한 손·패스 예외를 분리. 랠리 실연에서 순서만 확인했고 눈 방향과 실제 각도는 미측정. 게임 수치는 실사 기준 제외. 기존 팔·데크 접점, 확대·랩 한계와 근거는 codex-personal-context/projects/wake-ride.md 참고. 다음은 사용자 피드백.

- 2026-12-27 07:16 KST Wake Ride v84 블라인드 지지 손과 힐·토 정점 조사만 진행. 패스 없는 BS180에서 착지 뒷손(진입 앞손)이 잡아야 하나 게임은 반대. 공중 패스형과 구분. TS 베이직 노즈가 정점에서 역방향으로 크게 틀어지고 6그랩·본도 HS에 수렴. 비행 경로·잡는 손은 유지하고 엣지별 공중 정렬을 잇는 방안, 영상 관찰 한계와 참고 링크를 codex-personal-context/projects/wake-ride.md에 기록. 수정·배포 없음.

- 2026-12-27 07:34 KST Wake Ride v85. 패스 없는 블라인드의 진입 앞손 유지와 수면 인계, 힐·토 대각선별 베이직과 그랩·본 6종 수정. 개발 V2 Sites 63(9eb273a8) → 상용 66(f5f196f6), 개인 GitHub 309ae56c 동일 트리. 테스트 803개, v84 대비 128,096틱 상태 일치. 상용 기본 링크 v85 재확인. ASJ 관찰·예외·실기기 한계는 codex-personal-context/projects/wake-ride.md에 기록. 게임 수치를 실사 판정에 쓰지 않음. 다음은 실사용 피드백.

- 2026-12-27 07:41 KST Wake Ride v85 후속 조사만. 일반 블라인드 사용자 확인. 수동 랩 + HS BS180·540, TS BS540의 착수 순간 손 급변 및 TS Mute Bone 양팔 교차 확인. 하체와 물리는 유지하고 지지 손과 흉곽·팔 연동부터 볼 것. 코드·배포 유지. 세부는 codex-personal-context/projects/wake-ride.md 참조.

- 2026-12-27 08:06 KST Wake Ride v86. 개발 Sites 64, 상용 67, GitHub 29d12ba 일치. 전용 랩 18종 확인, 수동 랩 T 해제부터 블라인드 착수 손 연결 수정. TS 그랩·본 6종은 하체·입력·물리 유지하고 흉곽과 양팔·바 조정. 812개 통과. 남성 TS Tail 조끼, 기존 HS Mute·Nose 본 일부 접촉은 후속 확인점. ASJ 관찰 기준과 실사 미검증 범위는 codex-personal-context/projects/wake-ride.md의 v86 참조.

- 2026-12-27 10:11 KST Wake Ride v86 이후 Mac 전용 게임 저장소 미커밋. HS Wrap → KGB 이중 감기, 직선 본 6종 골반·다리·데크와 핸들 보정. 820개 통과. 양쪽 Sites와 게임 GitHub v86 유지. 패스 선택 검토만. TS·HS FS360, BS180, 모브·롤·글라이드 계열에서 진입 그립, 공중 패스, 착수 지지 손과 착수 후 회수를 나눠 관찰. ASJ 실사 검증 전. 상세와 출처는 codex-personal-context/projects/wake-ride.md의 동일 시각 항목 참조.

- 2026-12-27 11:07 KST Wake Ride v87 최종본만 개발 V2 Sites 65 fa3c0e0c → 상용 68 94d7a53d 각각 한 번 배포 성공. 개인 GitHub main ac2246c 동일 트리. HS Wrap→KGB, 본 6종, 패스 11쌍 및 홀드·시범·연습, 모바일 긴 제목 보정. 827개 통과, 기존 128,096 상태 운동학 확인. ASJ는 감기·공중 패스·착지·회수와 무릎 신전·피치 구분, 실사·실기기 미검증. codex-personal-context/projects/wake-ride.md 참조. 실사용자 피드백 대기.

- 2026-12-27 11:19 KST Wake Ride 개인 프로젝트 v87은 사용자 피드백까지 대기. 추가 개발·배포·자동 점검 보류. codex-personal-context/projects/wake-ride.md에 재현 조건과 랩·본·패스별 회귀 테스트 3개 경로 기록. GitHub ac2246c 기준. ASJ의 실제 영상 분석 및 영상 기반 마네킹 재현은 게임과 구분.

- 2026-12-27 15:14 KST Wake Ride v88 개발 66·상용 69 각 한 번 배포 성공. 개인 GitHub main 1fb6748, 842개 통과. BSpin 1·3번째 마지막 탭 짧게 공중 패스, 길게 블라인드 후 수면 교환. KGB/Moby Dick 540 첫 패스 유지. 랠리 백5 선입력 회전 시점과 그랩 회수 보정. ASJ 관찰·예외·미검증 및 비교 근거는 codex-personal-context/projects/wake-ride.md. 실사·실기기 확인 전이며 다음 피드백까지 대기.

- 2026-12-27 17:29 KST Wake Ride Unity 1차는 개발 V2 한정. 상용 69와 V2 66은 v88 유지, ASJ 앱 미변경. Mac ~/Repository/wake-ride-unity에 C#과 마네킹, 조작, 고급 50개, 보트·코스·카메라 포팅 및 소스 ZIP 보관, 별도 GitHub 없음. Tools/verify.sh 참조 컴파일과 400개 시나리오 통과. 마네킹 168가지 풀컷 95백분위 구간별 2.41~5.37mm, 313 로프 분기점 최대 36.05mm. Unity Hub 본인 라이선스 활성화 전으로 웹 빌드 중단. 로그인 후 Tools/build-web.sh와 웹 실검증·V2 배포·상용 비교부터. WebView 제외, RN 통합과 남녀 이식은 비교 후 결정. 실사 검증 없음. 세부 내용 codex-personal-context/projects/wake-ride.md 참조.

- 2026-12-27 17:46 KST Wake Ride Unity 1차 개발 V2에만 Sites 67 배포 성공, 250dcabc. 이전 라이선스 장애는 사용자 본인 로그인과 동의 후 Personal 활성화로 해결. M2 Pro 16GB로 웹 빌드 완료. 실제 V2 주소에서 마네킹 훈련실, 보트, 슬라럼, 준비, 기술 입력 확인. 상용 69·개인 GitHub는 Three.js v88, ASJ와 회사 프로젝트 미변경. Mac ~/Repository/wake-ride-unity에 C# 프로젝트와 Build/WakeRide-Unity-01-source.zip 보관. 400개 물리 시나리오 통과. Unity 실행 파일 약 14.9MB, v88 약 2.6MB. 아직 실기기 성능과 그래픽 우위 미확인. 사용자 비교 후 손·로프 접점과 네이티브 성능 확인, 남녀와 ASJ 연동 결정. ASJ용 게임 좌표와 실사 관측 구분. 실사 검증 없음. 상세 codex-personal-context/projects/wake-ride.md.

- 2026-12-27 18:09 KST Wake Ride Unity 02 개발 V2만 Sites 68 dec67506 배포 성공. 실제 주소에서 남녀 도크와 주행, 마네킹 훈련실, 재선택 확인. 기존 입력·물리 유지, v88 비교 400건 통과. 공통 관절 경로라 여성 전용 어깨·팔꿈치 미세 조정은 원본과 다를 수 있음. 강 반사·거품·물보라·그림자·선수 재질 개선. ASJ 관찰은 도크 이탈·줄·착수·안정 시점 구분, 실사 검증 없음. 상용 69와 GitHub v88 및 ASJ 유지. Unity 소스는 Mac ~/Repository/wake-ride-unity/Build/WakeRide-Unity-02-source.zip 로컬 보관. 웹 빌드 18.8MB, 실제 휴대폰 성능 미측정. 사용자 비교 후 접점과 기기 검증. 상세 codex-personal-context/projects/wake-ride.md.

- 2026-12-27 18:52 KST Wake Ride 개발 V2 단독 Unity 03 배포 성공, Sites 69 575f79da. 상용은 별도 Sites 69 및 GitHub Three.js v88 그대로. 웹은 v88 JS 제어·물리·관절 및 HUD를 공유하고 Unity가 렌더링함. C# 독립 경로와 RN 이식은 별도. 자동 기술 85개, 연습·도감·설정·3시점·180° 누적 스핀. iPhone 건너뛰기 SuspendError의 중복 터치 경로 분리. 지원 시 조이스틱 잡기·놓기, 점프·기술 진동과 시각 반응. 브라우저 남녀 건너뛰기·시점·스핀 확인. 실제 iPhone 오류·진동·성능 미검증, iOS Safari 진동 미지원. 842개 원본 검사 및 자세 32,381프레임 대조 통과. 웹 10.6MB, Mac ~/Repository/wake-ride-unity/Build/WakeRide-Unity-03-source.zip 무결성 확인, Unity 소스 GitHub 없음. ASJ는 데크 누적 회전·손 교환과 가림을 별도로 관찰, 게임 입력 제외. 실사 검증 없음. 상세 codex-personal-context/projects/wake-ride.md.

- 2026-12-27 19:02 KST Wake Ride와 ASJ의 종목 공통 기준. 경사와 보드 진행 방향에 맞춰 데크와 인체 중심선을 함께 보고, 팝·단순 통과·착지의 흡수를 구분. 웨이크·케이블과 눈 키커·슬로프는 확장성 예시이고 백롤 전용 수정이나 종목 추가 지시가 아님. 코칭 조사와 v88 20조건 읽기 전용 계측. 레귤러 HS 백롤 웨이크 진입 시 데크 방향 수면 14.21° 대비 데크 장축 0.08°인 표본 확인. 실사 검증 전. 게임 수정·배포 없음. 상세 codex-personal-context/projects/wake-ride.md.

## 2026-12-27 19:27 KST · 상용 v89와 개발 Unity 04 경사 대응 및 배포

- [개발 V2](https://wake-ride-v2.parkjongsunfrankie.chatgpt.site/) Unity 04, Sites 70 `ecadf39e654f0505a0c968e27b1c743d9481709e` 배포 후 [상용](https://wake-ride.parkjongsunfrankie.chatgpt.site/) Three.js v89, 별도 Sites 70 `7986d064b13a9d99f5acc3b133c75fdbd6eabecb` 배포. 각 1회 succeeded. 개인 GitHub main [`9817ad0`](https://github.com/jongsunP/wake-ride/commit/9817ad0a19f21501eda168461ade5c29b5668f7f) 확인. Sites 상용과 소스 트리 `dce8b9892bcec75af617516eb9b6d4f93d31cb7f` 일치. ASJ 앱과 회사 프로젝트 변경 없음.
- 상용·개발 공통. 모든 라이더와 기본·복합·시범의 데크·인체 축에 경사 적용. 테일 지지는 이륙 뒤 0.185초간 감쇠하며 하강 마지막 0.18초 이내는 현재 횡속도로 접수점을 근사합니다. 이륙 전 장력과 크로 계열 손목 이탈 동작을 부드럽게 이었습니다. 조향·점프 입력, 궤적, 판정은 유지했습니다. 레귤러 HS 백롤에서 능선 약 0.61m 전 데크 장축 각도 0.08°→11.71°, 기본 점프 5.02°→17.31°. 기존·신규 자세의 해당 지점만 비교한 값입니다. ASJ 단서와 예외는 위 관찰 기준에 반영했습니다.
- 개발 추가. Unity Web에서 계산한 C# 경사를 JS 관절 해석기가 사용합니다. 독립 에디터·비웹 경로의 손가락별 연속 스핀, 점프에서 버튼으로 밀기, 취소·포커스 이탈을 개선했습니다. 비웹용 관절 자료 666개도 재생성했습니다. 웹은 JS 조작과 물리를 유지하며 앱 빌드는 하지 않았습니다.
- 검사. 상용 849개 통과, JS/C# 경사 12,610개 최대 차이 1.39e-15. 물리 400건·403,530틱, 입력 혼합 144,000틱, 도크 1,206프레임, 웹 자세 32,381프레임·714,438점 최대 0.00107mm. 비웹 트랙은 별도 최대 36.05mm(HS 313). 브라우저에서 두 후보의 보트 시점 Roll to Revert 452·462·533·611프레임 대조, 수면·조명 차이는 유지. 개발 세로 390×844 여성 건너뛰기, 가로 844×390 마네킹 훈련실 확인. 공개 주소 양쪽에서 남성 건너뛰기와 백롤 시범 진입·착지 확인, 팝업·콘솔 오류 없음. 실물 iPhone 진동·터치·성능과 실제 선수 영상은 미검증입니다.
- Unity 소스는 기존 Mac `~/Repository/wake-ride-unity/Build/WakeRide-Unity-04-source.zip` 239개 파일, 13,765,828바이트, SHA-256 `e6daf9a681742c36b976ecd5d78b9443b69843fbb2f7635d0b8d40a084697b0e` 보관. V2 Sites에는 웹 빌드만 배포했습니다. Unity 전용 GitHub 원격은 없습니다. 다음 개발은 상용을 유지하면서 실제 기기 터치·팝업과 웨이크에서의 자세 피드백을 분리하고 비웹 C#의 실시간 관절·메뉴 이식 범위를 좁혀 가는 단계입니다.

- 2026-12-27 상용 v89 · 개발 Unity 04. 팝 여부는 데크 장축을 따라 실제 진행한 경사, 두 바인딩의 접촉, 골반과 양 어깨 중점의 상승 순서로 관찰합니다. 웨이크·케이블 키커·설면 모두 중력축과 접촉면의 법선을 구별하고, 엣지와 장력에 의한 몸의 기울기 및 기술별 데크 정렬을 따로 봅니다. 단순 통과와 다운슬로프 착지는 흡수가 자연스러울 수 있습니다. 공중에서 지나친 능선은 접촉으로 세지 않습니다. 보트 시점의 원근·가림과 물보라로 면을 알 수 없으면 보류합니다. 이륙 직후 손목이 급히 벗어나는지와 핸들 소유 전환도 별개로 관찰합니다. 아래 각도·시간·보간 계수는 게임 전용입니다. 실제 영상의 팝·흡수·착지 표본으로 검증하기 전에는 판정 수치로 쓰지 않습니다.

## 2026-12-27 19:42 KST · 상용 v90 웨이크를 타고 이어지는 이륙

- 사용자가 v89의 백롤이 웨이크에 부딪힌 뒤 느리게 회전한다고 확인해 Unity 이식을 멈추고 [상용](https://wake-ride.parkjongsunfrankie.chatgpt.site/)에만 v90 배포. Sites 71 `898bff505e27cb7fb7951b4edf7d6763528f0f82` succeeded. 개인 GitHub [main `c6bad9c`](https://github.com/jongsunP/wake-ride/commit/c6bad9ca422a48d9d7211d6ddc8fe87eb4ffa2a4)과 소스 트리 `91115284a452b353fbe4e4dc5210613f293c23d6` 일치. 개발 V2는 Unity 04·Sites 70 유지. ASJ와 회사 코드 변경 없음.
- v89에서 팝 직전에 경사가 되돌아오고 공중 회전은 정지에서 시작했습니다. 통과와 점프의 하중을 분리하고 조작에서 준비한 자세와 이륙 직전 속도를 보관합니다. 원·투웨이크와 그랩·스핀·복합은 국소 경사를 이어받고, HS 백롤은 접수 중에 회전을 시작합니다. 긴 복합기술은 기존 회전 진행도에 부드럽게 합류합니다. 세로 보트 화면에서 데크 주변의 과한 수면 압축도 완화했습니다. 기존 수평 알리와 조작·궤적·판정은 유지했습니다.
- 레귤러 수동 HS 백롤의 데크 장축 기울기는 이륙 기준 -12, -7, -3, 0, +4, +10틱에 10.3°, 14.3°, 16.7°, 18.6°, 23.1°, 31.4°로 이어졌습니다. 120Hz 게임 표본입니다. 이전의 정점 몇 장 비교만으로는 중간 역회전을 잡지 못해 양 스탠스와 수동·자동·그립 변형의 연속성 검사를 추가했습니다. 로프 검사도 이륙 직전 실제 프레임부터 비교합니다. ASJ 관찰 기준은 위에 반영했습니다.
- 전체 테스트 853개 통과. 그립 변형을 더해 확장한 신규 검사 4개도 재통과. v89 대비 양 스탠스 시범 170건과 수동 32건의 152,760개 상태에서 위치·속도·회전·점수 등 20개 값 동일. 내장 브라우저에서 남녀·마네킹, 390×844 및 844×390 보트 화면, 전후 연속 장면 비교. 상용 URL의 일시정지 v90, 남성 도크 건너뛰기, 보트 Roll to Revert 팝·착지 확인. 실제 iPhone과 실사 영상 검증은 별도입니다.
- 다음은 상용의 회전 연결에 대한 사용자 피드백 우선. Unity 04의 검증 및 빌드 도구는 v89 트리를 확인합니다. 향후 Unity 작업 재개 시 자세 채널·C# 경사 처리·원본 트리·비웹 트랙을 함께 갱신한 뒤 검증합니다. 이번에는 Unity 파일과 개발판을 그대로 뒀습니다.

- 2026-12-27 상용 v90. 백롤은 대표 사례입니다. 평지 알리를 제외하고 원·투웨이크 모두 접촉면을 오르는 동안 이미 데크와 몸이 기울어집니다. 특히 HS 백롤 계열은 마지막 수면 접촉 전부터 회전 방향으로 데크와 중심선이 움직이고, 테일이 떠날 때 회전이 끊기는지 여러 연속 프레임으로 확인합니다. 평탄화·정지 후 회전하는 모습과 구분합니다. 단순 통과, 반대 레일로 전환하는 텐트럼, 다른 축의 토사이드 기술, 늦은 입력이나 평지 이륙 뒤 능선을 넘은 경우에 백롤의 장축 각도와 방향을 강제하지 않습니다. 카메라 원근, 노즈·테일 가림과 영상 속도 변화가 있으면 구간을 나누고 판단 유보합니다. 사용자 경험과 게임 내 확인만 반영했습니다. 실사 검증 전이며 게임 각도는 판정 기준이 아닙니다.

## 2026-12-27 20:18 KST · 개발 V2 Unity 05 이륙·착수와 C# 동작 정밀도

- 사용자가 상용 v90을 확인하고 개발만 계속해 마지막 한 번 배포하도록 요청했습니다. [개발 V2](https://wake-ride-v2.parkjongsunfrankie.chatgpt.site/)만 Sites 버전 71, `main` `f0dd814d4b5fccd443640b48728e7eb95215e56d`, 공개 유지, 배포 한 번 성공. 상용 v90 Sites 71 `898bff5` 및 개인 GitHub main `c6bad9c`, ASJ 앱과 회사 프로젝트는 변경하지 않았습니다. 두 사이트의 버전 번호는 별개입니다.
- Unity 05 · v90은 상용 소스 트리 `91115284a452b353fbe4e4dc5210613f293c23d6`을 사용합니다. C#에서 웨이크 통과와 팝의 하중을 구분하고 HS 백롤의 선행 회전·복합기술 합류를 계산합니다. 도크 출발, 줌, 카메라 전환 때 실제 선체 타워 위치 하나에서 손과 표시용 로프의 좌표를 구합니다. 강과 훈련실의 세로 보트 화면에서 데크 근처 수면 압축을 줄였고 착수 물보라 시작점을 실제 수면 높이로 보정했습니다. 기존 120Hz 웹 주행·입력·관절 해석·메뉴·시범은 JS, 렌더링은 Unity입니다.
- 별도 비웹용 C# 동작 트랙 666개를 다시 만들었습니다. 슬라럼 끝에서 잔여 바깥 속도로 같은 좌표의 자세를 구분합니다. 데크와 로프 삼각부의 국소 좌표 및 팝 초기 120Hz 표본을 보존하고 가로 이동이 끝난 뒤 랠리·313·S-Mobe가 하강하는 자세까지 재생합니다. 물리·입력·기술 진행도는 유지했습니다. 170개 시나리오의 100,164자세, 좌표 801,312개에서 최대 차이는 36.05→7.55mm, 착지 95백분위는 5.34→3.58mm였습니다. 구간별 회귀 기준은 최대 10mm와 95백분위 4mm입니다. 합성 비교이며 앱 실기기 수치가 아닙니다.
- Unity 6000.7.1f1 WebGL 빌드 10,605,681바이트. 웹용 압축 후 전체 동작 자료 복원 확인. `Tools/verify.sh` 통과. 400회 403,530틱의 54개 항목과 별도 혼합 입력 144,000틱, 경사·회전 22,310개, 수면 국소 투영 60,120점, 도크 1,206프레임. 웹용 계산을 C#→JS 관절→C#으로 연결해 수동 220건·시범 170건, 32,381프레임 714,438점 최대 0.00135mm. 상용 원본의 경사 검사 11개 통과.
- 내장 브라우저에서 여성 보트 Roll to Revert 452·462·469·499·533·611·619 프레임 비교. 데크·몸·손의 방향이 일치하고 수면 색과 거품 표현은 다릅니다. 390×844 남성 도크 건너뛰기, 844×390 측면 알리와 조향 복귀, 훈련실과 일시정지 버전 확인. 실제 개발 주소에서도 남성 건너뛰기·보트 팝·착지 확인, 팝업 및 콘솔 오류 없음. 기존 탭은 선택 화면에 복귀했습니다.
- Unity 소스는 기본 Mac `~/Repository/wake-ride-unity`와 `Build/WakeRide-Unity-05-source.zip`에 보관했습니다. 240개 파일 검증, SHA-256 `32096315935a96b1082e9512a65e24fadcc1e16756dc11cc17f618a107f71ddf`. Sites 소스는 `~/Repository/wake-ride-lab`의 배포 파일이고 Unity 원본은 별도 Git 원격에 올라가지 않았습니다. 전체 측정은 Unity의 `Validation/RESULTS.md`에 있습니다.
- 이후 우선 검증은 사용자 iPhone에서 첫 탭·건너뛰기 후 JSPI 팝업 재발 여부, 조작 반응, 실제 지원 기기의 진동과 보트 시점 체감입니다. 실물 폰과 네이티브 앱, 영상 분석은 이번에 검증하지 않았습니다. 독립 C#의 전체 메뉴·실시간 관절 이식과 ASJ 통합은 별도입니다. 상용으로 자동 전환하지 않습니다.

- 2026-12-27 개발 Unity 05. 데크가 경사에 실리는 동안의 기울기와 중심선 움직임, 마지막 접촉에서 공중 회전까지 흐름을 연속 관찰합니다. 슬라럼 끝은 같은 위치에서도 바깥 속도가 줄어드는 중인지, 인으로 전환했는지 구분합니다. 랠리와 313 등은 반대편 웨이크까지 간 시점과 실제 데크 재접촉을 따로 두고 다리 회수와 줄 방향을 봅니다. 보트 시점의 물 폭 압축과 물보라 높이, 측면 견인점 이동만으로 경사·이륙·착지나 장력을 판정하지 않습니다. 게임의 보간 계수·거리·시간과 합성 좌표 오차는 실사 판정 임계값으로 쓰지 않습니다. 실사 영상 미검증입니다.

## 2026-12-27 21:21 KST · 개발 V2 Unity 06 주행·기술·연습 C# 이식

- 사용자 요청에 따라 [개발 V2](https://wake-ride-v2.parkjongsunfrankie.chatgpt.site/)에만 최종 한 번 배포했습니다. Sites 공개 버전 72 성공, `~/Repository/wake-ride-lab` main `91f9462e49d3ccf234dd40891c653159f378c8b8`. 상용 v90 Sites 71 `898bff5` 및 개인 GitHub, ASJ 앱, 회사 프로젝트에는 변경이 없습니다.
- `~/Repository/wake-ride-unity`의 Unity 06은 상용 v90 트리 `91115284a452b353fbe4e4dc5210613f293c23d6`을 기준으로 도크, 120Hz 주행, 턴 대기와 이륙 예약, 수동 기술 실행 순서, 공중 회전·그랩·본·핸들, 착수·낙수·점수, 시범 경로·재생·탐색과 연습 진행을 C#으로 옮겼습니다. 입력 이벤트에서 Wasm을 직접 호출하지 않고 Unity Update 안에서 요청을 순서대로 처리합니다. 다음 프레임 전 시범 취소와 화면 이탈도 처리합니다.
- JS에는 웹 UI·터치·키보드·진동, 기술 목록·입력 조합 및 예약, 프레임 상태 전달, 세부 관절과 로프 자세 해석이 남습니다. 기존 조작과 자세를 유지하기 위한 선택입니다. 독립 네이티브 앱 이식이나 ASJ 연동까지 완료한 상태는 아닙니다.
- `Tools/verify.sh` 통과. 통합 테스트 수동 400개, 시범 170개, 연습 64개에서 상태 549,924개를 비교했습니다. 비교한 연속 값의 최대 차이는 1.18×10⁻¹⁴ 이하이고 기술과 착지 결과가 일치합니다. 별도 검증으로 공중 48,502프레임, 착수 1,054건, 도크 1,217단계, 프레임 시간 1,200건을 확인했습니다. WebGL 빌드 10,609,450바이트.
- 로컬 내장 브라우저에서 남·여·마네킹, 도크 자동 진행과 건너뛰기, 390×844와 844×390, 세 시점, Roll to Revert의 팝 462·회전 499·착지 611 및 연습 목표 성공, KGB와 Wrapped KGB 직접 타기 예약을 확인했습니다. 공개 주소에서도 Unity 06, 건너뛰기, 보트 시점 JUMP → FSpin → Indy, 공중 조향 잠금·착지 복구, 시범 착지 611까지 오류·팝업 없이 확인하고 선택창으로 돌렸습니다.
- Mac 원본 보관본 `~/Repository/wake-ride-unity/Build/WakeRide-Unity-06-source.zip` 279개 파일, SHA-256 `9e2d7545ee2e2e8a3cfb57b7a851989daf419befcd85900ea439df196a2be7c3`. Sites 원격에는 웹 배포 파일만 있고 Unity 프로젝트는 별도 Git 원격이 없습니다. 다음은 실제 휴대폰 터치·진동·프레임 시간과 iPhone 건너뛰기 확인, 향후 독립 C# 관절·로프 및 조작 화면 전환 검토입니다. 상용 전환은 별도 요청 시에만 합니다.

- 2026-12-27 개발 Unity 06. 영상에서는 슬라럼 끝의 감속, 방향 전환, 사면에 실리는 구간, 데크가 물을 마지막으로 떠나는 순간, 기술 진입과 실제 착수·회복을 따로 기록합니다. 여러 회전이 연속되는 기술은 어깨·그립 전환과 데크 움직임을 함께 봅니다. 게임의 입력 예약 시각·준비 정지·느린 재생·연습 대기·착지 보조는 실사 체공 시간이나 성공 판정 근거로 쓰지 않습니다. 실사 영상 대조는 이번에 하지 않았습니다.

## 2026-12-27 22:05 KST · 개발 V2 Unity 07 전신 동작 및 조작 이식

- [개발 V2](https://wake-ride-v2.parkjongsunfrankie.chatgpt.site/)에 한 번만 배포했습니다. Sites 공개 버전 73 성공, `wake-ride-lab` main `69d8c55dd6a2aefba0d8b69754be6d8d4d841694`. 상용 Three.js v90 Sites 71 `898bff5`, 개인 GitHub, ASJ 앱과 회사 프로젝트는 변경하지 않았습니다.
- Unity 웹 실행에서 Three.js를 제외했습니다. `LivePose.cs`가 데크, 골반, 어깨, 무릎, 시선, 팔과 다리, 그랩·본, 그립, 랩, 로프·삼각 연결과 간섭을 한 프레임 안에서 계산합니다. 두 발과 엣지에 따른 이륙, 복합 경로, 점프별 입력 상한, 준비와 컷 취소, 랩 감기·풀기, 그랩 유지와 늦은 글라이드 전환도 C#입니다. 주행 수치와 버튼 배치는 그대로입니다.
- 웹에 남긴 JS는 터치·키보드·진동과 UI, 기술 목록·즉시 입력 조합·예약 및 일부 경로 선택, 프레임 상태 전달과 화면 전환입니다. iPhone 터치 이벤트에서 Wasm을 직접 다시 호출하지 않습니다. 독립 앱 및 비웹용 실시간 자세 연결은 별도입니다.
- 수동 400가지, 양발 시범 170개, 연습 64개에서 상태 549,924개를 비교했습니다. 전신 검증 259,661개와 별도의 수동 주행 연계 검사 171,433개에서 허용 오차 초과 0건입니다. 랩 보조 그립의 오프셋과 실제 입력 연계 검증에서 드러난 커프드 한 프레임의 로프 경로 동률을 수정해 재검증했습니다. 근거는 `Validation/RESULTS.md`, 재현은 `Tools/verify.sh`입니다.
- 내장 브라우저에서 세 캐릭터, 세 시점, 도크, 세로·가로 화면, 수동 JUMP → FSpin → Indy, Roll to Revert 구간 탐색·따라 타기 성공, Wrapped KGB, Cuffed를 확인했습니다. JS 제어 파일 457,325 → 77,852바이트. Unity 총 빌드 크기 10,314,905바이트입니다.
- 배포 직후 기존 탭 첫 로딩에서 이전 WakeReadPose를 요구하는 Wasm 오류와 스택 오류가 한 차례 발생했습니다. 다시 시도로 회복 후 새 탭과 기존 탭에서 건너뛰기가 정상이며 공개 주소의 수동 연계와 랩 시범을 확인했습니다. 원인은 미확정입니다. 다음 배포 시 Unity 빌드 파일명 또는 경로에 버전을 포함하는 방식을 검토합니다. 현재는 실사용 피드백 대기입니다. 실제 iPhone의 조작·진동·성능 및 실사 영상은 미검증입니다.
- 기본 Mac `~/Repository/wake-ride-unity/Build/WakeRide-Unity-07-source.zip` 343개 파일 SHA-256 `d96b9e4c4e2b051908a6580b7aaceebe0e1dac7399403efa48bb5c93f5c2e2d1`. Unity 소스는 로컬 보관, Sites 원격에는 웹 배포물만 있습니다. ASJ 관찰 기준은 상단 Unity 07 항목에 기록했습니다.

- 2026-12-27 개발 Unity 07. 랩·커프드와 핸들 패스는 감기 시작, 주손·보조 손잡이의 위치, 어깨와 골반의 회전, 팔꿈치 이동, 그립 교환과 줄 풀림을 따로 관찰합니다. 견인점과 화면에 투영된 로프는 다를 수 있습니다. 한 프레임에서 팔꿈치나 줄이 갑자기 바뀌면 전후 프레임의 손 접촉과 데크 방향을 같이 보고, 등 뒤가 가려지면 패스 여부를 미확정으로 둡니다. C#의 로프 경로 선택과 관절 허용 오차는 합성 장면의 재현 검증용입니다. 실제 영상으로 검증하지 않았습니다.


## 2026-12-28 01:14 KST · 개발 V2 Unity 08 단독 실행과 한손 180도

- [개발 V2](https://wake-ride-v2.parkjongsunfrankie.chatgpt.site/)에 최종 1회 배포했습니다. Sites 공개 버전 74 성공, 배포 `appgdep_6b313910848081918d86b3e89b6fdadd`, `wake-ride-lab` main `ffb67cb5b934daa8f9120ad388b07449a548efcf`. 상용 Three.js v90 Sites 71 `898bff5`, 개인 GitHub, ASJ 앱과 회사 프로젝트는 그대로입니다. 명시 요청 전에는 상용에 반영하지 않습니다.
- FSpin 1회 길게 누르면 회전 후반 이륙 기준 앞손을 놓고 스위치 착지까지 균형을 잡은 뒤 재그립합니다. 짧은 180도와 360도 패스·No Pass, BSpin, Wrap은 기존 규칙입니다. 그랩·회전 추가 시 한손을 취소하고 연속 스핀에서 손의 좌우가 갑자기 바뀌지 않도록 처리했습니다.
- `Assets/WakeRide/Play`와 `Core`에서 선택창, 도크, 설정, 조작 UI, 조합·예약, 도감, 시범 85개, 연습 32개, 직접 타기, 탐색, 자세·시점과 120Hz 주행을 Mac과 웹이 공유합니다. 07의 JS 게임 실행부를 빌드에서 제거했습니다. 원본 대조용 도구는 소스에 보존합니다. 브라우저의 로더, 초기 선택 보관, 원시 입력·진동·화면 연결만 웹에서 처리합니다. 빌드 내부 파일명에 개별 해시를 붙여 이전 캐시와 섞일 위험을 낮췄습니다.
- 남녀 어깨·팔다리·골반과 관절 표면, 피부·헤어·슈트 명암과 그림자, 로프, 선체, 물 반사, 웨이크와 착지 물보라를 개선했습니다. 훈련실은 데크 주변 그리드만 깊이를 보정했습니다. 이펙트는 판정과 분리했습니다.
- 상용 기준 수동·도크 407가지 408,048틱, 양 스탠스 시범 170개·연습 128회 291,172프레임, 별도 자세 259,661개와 연속 주행 171,433개에 허용 오차 초과 0건입니다. 목표 조합 212개, 한손 384쌍 117,264틱의 궤적 일치와 착지 132건, 추가 회전 72건, 그랩 48건 및 연속 슬라이드 20건을 확인했습니다. 손의 역할이 바뀌는 동안에도 적어도 한 손은 손잡이에 닿았습니다. 실사 분석에 쓸 관찰 단서와 예외는 위 Unity 08 항목에 정리했습니다.
- `Tools/build-mac.sh --check`로 Mac Unity 플레이어를 서버와 브라우저 없이 화면 없는 모드에서 실행해 세 캐릭터·도크·세 시점·한손 180도·시범·연습을 통과했습니다. 로컬 내장 브라우저에서 데스크톱, 390×844와 844×390 화면, 첫 입력과 건너뛰기, 시점·확대, 메뉴·설정, Crow Mobe 시범·연습과 Wrapped KGB 예약, 한손 착지와 훈련실 접지를 확인했습니다. 실제 V2 주소의 기존 07 탭을 새로고침해 Unity 08, 남성 선택 후 주행, 보트 시점 FS 180° 한손과 일시정지를 확인했습니다. 확인 중 오류나 경고 팝업은 없었습니다. 선택창으로 복귀했습니다.
- 기본 Mac `~/Repository/wake-ride-unity/Build/Desktop/WakeRide.app`, `Build/WakeRide-Unity-08-source.zip` 392개 파일 SHA-256 `917f7e54bc7fbddb88612e616dfda3dead4d88a653e96cedcafee4e98e9d067c`. 소스 ZIP은 로컬 보관입니다. Sites 원격에는 웹 실행물만 있습니다. 다음은 실사용자 피드백입니다. Mac GUI 육안 확인, 실제 iPhone의 첫 선택·건너뛰기·동시 입력·프레임 및 진동, ASJ RN 연동은 별도입니다.

- 2026-12-28 개발 Unity 08. FS 180°에서는 이륙 전 앞손과 스위치 착지 뒤 뒷손이 같은 손입니다. 손의 좌우를 화면 기준으로 바꾸지 않고 양손 접촉, 한 손을 놓는 구간, 남은 손의 견인과 자유 팔의 균형, 착수와 재그립을 순서대로 봅니다. 단순 릴리스와 등 뒤 핸들 패스, Blind·Wrap·Grab은 손과 데크의 전후 관계로 구별합니다. 가려진 손이나 착지 이후가 잘린 영상은 미확정으로 둡니다. 한손 착지는 가능한 스타일 중 하나입니다. 길게 누르는 0.18초와 표시용 손목 거리, 물보라 강도는 실사 분석 기준에서 제외합니다. 합성 동작만 검사했고 실제 선수 영상 검증은 별도입니다.


## 2026-12-28 01:38 KST · 개발 V2 Unity 09 수동 주행 보간과 기본 보트 시점

- [개발 V2](https://wake-ride-v2.parkjongsunfrankie.chatgpt.site/) 최종 1회 배포 성공. Sites 공개 버전 75, `appgdep_6b313e8c491081918e79876fa5ec2875`, `wake-ride-lab` main `1f50572ff5c1d5b0f3f0b5b0ceda4588e28e434b`. 상용 Three.js v90 Sites 71 `898bff5`, GitHub 게임 원본, ASJ 앱, 회사 프로젝트는 변경하지 않았습니다.
- 마네킹에서도 라이더 자체가 끊겨 보인다는 피드백을 받았습니다. 수동 주행은 이전에 마지막 정수 틱만 사용했습니다. `Core/LiveMotion.cs`와 `Play/RidePlayer.cs`에서 120Hz 시뮬레이션의 마지막 틱 직전 값을 재사용해 화면 표시만 최대 한 틱(8.33ms) 범위에서 보간합니다. 라이더·데크·그립·웨이크 접촉·견인점과 카메라가 같은 시각을 사용합니다. 준비 정지, 이륙·착수·스위치, 시범·일시정지·카메라 전환은 이력을 분리했습니다. 입력과 착지 판정은 기존 틱을 유지합니다.
- 사용자는 주로 배에서 라이더를 봅니다. 남녀 도크 자동 종료와 건너뛰기 후, 마네킹과 동작 줄이기 즉시 시작은 보트가 기본입니다. 우상단 카메라 아이콘과 현재 시점명 또는 C 키로 보트 → 측면 → 추적을 순환합니다. 보트의 조향 반전은 그대로입니다.
- `Validation/Motion09`의 30·60·120·144Hz와 변동 간격, 양 스탠스·양방향·5개 입력의 합성 140회에서 물리 상태 81,482틱 일치, 표시 56,816개와 착지 140회 확인. 출발 직후와 준비 정지를 제외하고 슬라럼 속력 1.2m/s 초과 구간의 연속 동일 가로 위치가 2,500회에서 0회가 됐습니다. 이 결과는 실기기 FPS를 보장하지 않습니다. 기존 `Tools/verify.sh` 전부 통과, 수동·도크 407개 및 시범 170개·연습 128회 허용 오차 초과 0건입니다.
- Mac 단독 플레이어 화면 없는 검증으로 세 캐릭터, 기본 보트, 버튼과 단축키 전환, 조향, 틱 사이 이동과 시범·연습을 확인했습니다. 로컬 웹 1280×720, 390×844, 844×390에서 아이콘, 도크와 건너뛰기, 스핀·백롤 확인. 배포 직후 기존 탭에서 08 제목과 함께 로딩 오류가 1회 발생했습니다. 같은 주소를 다시 열어 09 주행·시점 변경과 재진입을 확인했습니다. 원인 미확정입니다. 다음 배포에는 구 버전 진입 페이지의 캐시 전환 중 자산 유지 방안을 검토합니다.
- 기본 Mac `~/Repository/wake-ride-unity/Build/WakeRide-Unity-09-source.zip` 396개 파일 SHA-256 `8583b8ecde4ad3bbdc65b0a2637281aa9e5cc00384af65532a0e44a52c5e23a3` 및 `Build/Desktop/WakeRide.app` 로컬 보관. Sites에는 웹 실행물만 있습니다. 다음은 실제 휴대폰에서 보트 시점 슬라럼의 체감 피드백입니다. ASJ 분석용 예외는 상단 09 항목에 기록했습니다.

- 2026-12-28 개발 Unity 09. 보트에서 라이더를 보는 영상은 기본 추적 시점과 화면 좌우가 반대입니다. 촬영 시점, 견인점과 실제 앞발을 확인한 뒤 엣지와 진행 방향을 구분합니다. 자세가 멈추거나 튀면 원본 타임스탬프, 반복·누락 프레임과 카메라 전환부터 점검합니다. 이륙·착수·스위치 사이를 보간한 가상의 접촉은 분석 증거로 쓰지 않습니다. 이번 비교는 합성 프레임과 게임 화면용입니다. 실제 선수 영상 검증은 별도입니다.

## 2026-12-28 02:09 KST · 개발 V2 Unity 10 웹 출시 후보

- [개발 V2](https://wake-ride-v2.parkjongsunfrankie.chatgpt.site/)에 최종 1회 배포했습니다. Sites 버전 76, `appgdep_6b3145c0b3848191b2644d47cb29c40d`, `wake-ride-lab` main `d8c46a1a9b04ac2abd212fe72e5ba18ae3f5c4b2`. 새 시작 페이지는 10 파일만 읽습니다. 이전 인덱스의 로딩 실패를 줄이기 위해 09 실행 파일 6개도 이번에 한해 같이 뒀습니다. 다음 배포는 09를 정리하고 직전 버전만 남깁니다. [상용 Three.js v90](https://wake-ride.parkjongsunfrankie.chatgpt.site/) Sites 71과 개인 GitHub 게임 원본 `898bff5`, ASJ 앱 및 회사 프로젝트는 그대로입니다.
- 사용자는 Unity를 최종 출시할 후보로 직접 비교하려 합니다. 기본 보트 시점과 120Hz 주행·입력은 유지했습니다. 준비 정지 동안 실제 시각에 맞춰 카메라도 고정하고, 세로 데크 가림과 확대 시 머리·기술명·준비 표시가 겹치는 문제를 조정했습니다. 한 손 FS 180° 이후 같은 손으로 그랩하거나 반대 손으로 바꿀 때 핸들 재접촉을 이어줍니다. 늦은 그랩에서 한 틱 최대 손목 변위가 88.3cm에서 24.8cm로 감소했습니다.
- 공통 관절과 Vitruvian 남녀 원형을 유지했습니다. Unity에서 피부 변형에 필요한 관절을 재사용하고 원거리 눈·얼굴·옷과 데크·바인딩 재질을 다듬었습니다. 데크 접촉부 잔물결을 줄이고 물살, 착수 방향, 로프 투영 두께를 수정했습니다. 지속적으로 느리면 미세 수면 효과부터 줄입니다. 게임 규칙은 C#이며 웹에 필요한 로딩·입력·기기 연결은 JS입니다. 신규 외부 모델 교체나 신규 캐릭터 원화 제작은 없었습니다.
- Mac 내장 브라우저에서 양쪽 웹 주행을 비교하고 로컬에서 남성 보트 1.0배, 1280×720, 2560×1440 버퍼, A·D 2.2초씩 따로 계측했습니다. 아웃·인 네 구간 호출 간격 p95는 상용 10.0~10.2ms, 개발 9.6~9.8ms, 최장 각각 15.3ms와 10.5ms입니다. 상용은 프레임 루프, Unity는 UI 다시 그리기 기준이므로 실제 기기 표시 FPS와 구분합니다. 844×390, 390×844와 375×667, 확대, 세 캐릭터, 도크와 건너뛰기, 시점, 한 손, 그랩과 Wrapped KGB 시범을 확인했습니다.
- 주행 407개 408,048틱, 물리 400회, 시범 170편, 연습 128건, 전체 관절 259,661+171,433프레임 허용차 통과. 손 384쌍과 연계 960건, 보트 가상 주행 20경로, 준비 중 머리 투영 이동 최대 1.352→0px. 그래픽 검사에서 수면 기저 수식·투영을 대조하고 새 국소 감쇠를 1,506개 표본으로 분리 확인했습니다. 마지막 UI 조정 후 Mac 단독 플레이어와 웹을 다시 빌드하고 기기 입력 및 웹 경계를 재검증했습니다. 검증 상세는 로컬 `Validation/RESULTS.md`입니다.
- 기본 Mac `~/Repository/wake-ride-unity/Build/WakeRide-Unity-10-source.zip` 400개 파일 SHA-256 `6894e51a8b46b6b9e2b5260f28ecdaa4781c814461b0222ccf24bd590180f58a`, 로컬 Mac 단독 실행본 `Build/Desktop/WakeRide.app`. Sites는 웹 실행본만 보관합니다. 실제 iPhone 터치·발열·장시간 프레임, ASJ 연동과 스토어 배포는 별도입니다. 사용자 비교 전 상용은 유지합니다.

- 2026-12-28 개발 Unity 10. 한 손 FS 180°에 늦게 그랩을 더할 때 자유 손이 그대로 데크로 가는지, 반대 손이 움직이기 전 어느 손으로 핸들을 다시 잡는지 프레임 순서로 봅니다. 손의 좌우와 스위치 이후 역할을 구별합니다. 물보라가 손이나 데크를 가리면 접촉이나 착수를 단정하지 않습니다. 착수 직전·직후의 데크와 분리된 물보라의 방향, 촬영 시점의 움직임을 구분합니다. 게임의 90ms 손 전환, 준비 정지, 수면 감쇠와 연출된 물보라 크기는 실사 판정값에서 제외합니다. 합성 주행 비교로 실제 선수 영상 검증은 하지 않았습니다.

- 2026-12-28 09:45 KST Wake Ride v91 GitHub 62fedfc3·상용 72 및 Unity 11 개발 77 배포 성공. TS 핸들 앞골반 지지, 상체·그랩 해제, 늦은 스핀과 프론트롤·스케어크로우, 테일 본 팔꿈치 개선. 889개 통과, 2,444조건 하체·입력·물리 보존. ASJ는 양손 지지와 놓는 순서를 구분하고 합성 수치 전용 금지. 자세한 기록은 projects/wake-ride.md. 상용 동결, 개발판에서만 그래픽 차별화.

- 2026-12-28 10:00 KST Wake Ride 개발 V2만 Unity 12 Sites 78 fe3fb954 배포 성공. 상용 v91 Sites 72 유지. 기존 자세·입력 유지, Vitruvian 외형·강 원경·수면·반사·그림자·후처리 개편. 마네킹 유지. 431,094프레임 코드 대조 통과. 브라우저 가로 844×390 확인, iPhone 실기기 미검증. ASJ에서 수면 반사·그림자는 추가 관절이나 접촉으로 세지 않습니다. 실사 검증 없음. 재빌드 zip과 자세한 기록은 codex-personal-context/projects/wake-ride.md에 있습니다.

- 2026-12-28 Wake Ride 상용 v92와 Unity 13 공통 배포 성공. 인디 기본 팔을 펴고 본은 가슴 쪽, 테일은 뒷무릎 접고 앞발 노즈 방향 킥, 노즈는 반대. 실사 채점 기준 아님. GitHub a50cfdf. 개인 context projects/wake-ride.md 참조. 개발만 그래픽 개편.

- 2026-12-28 Wake Ride v93 Sites 74 GitHub 8f2b74f 및 개발 Unity 14 Sites 80 확인. 인디 양 무릎 열기와 메소드 반대 롤, 테일 상체, 노즈 뒷다리. 선수·장비·탑승자·경기장은 개발 전용. 실제 영상과 게임 수치 구분. projects/wake-ride.md 참조.

- 2026-12-28 Wake Ride 상용 Three.js v94 Sites 75, 개인 GitHub ac82b0d. 개발 V2 Unity 15 Sites 81 및 Mac 소스 zip. 인디 본 다리·데크 상승, 상체 접힘 완화. 개발 선수·의상·한강풍 코스 재설계. 공개 양쪽 시연 확인, iPhone 미확인. ASJ 공통 도메인은 관절 구조와 가동·장비 접점·경사와 견인에 따른 물리 및 역학. 두 게임의 그래픽과 UI는 각자 설계. 실사 관찰과 힘 추론, 게임 보정값 분리. 자세한 근거와 지표는 codex-personal-context/projects/wake-ride.md의 v94 / Unity 15 참조.

- 2026-12-28 Wake Ride 개발판만 Unity 16 Sites 82 배포 확인. 상용 v94 유지. 선택 원화와 남녀·마네킹, 한강 노을 코스, 트레이닝룸, 장비, 조작 UI 개편. 기존 메시와 관절·역학·입력 유지. 주행 400회, 자세 431,094프레임 허용 오차 초과 0. 보트 시점에서 공개 V2 여성 인디 본 확인. 실사와 실기기는 별도. ASJ 공통 관찰 단서는 자세와 장비 접점이며 스킨과 UI로 판단하지 않음. Mac Unity 16 원본 ZIP과 배포 내역은 codex-personal-context/projects/wake-ride.md 참조.

- 2026-12-28 Wake Ride Unity 17 개발판만 Sites #83 a45c65f48e2b9b15cb193e21a83e97df99c90668 appgdep_6b31d96d67c081919002f565b6bbfb5f 성공. 기존 인체 리소스 대신 남녀 전신 신규 조형, 공통 관절·조작·마네킹 유지. 주행 400회, 자세 431094프레임, 양 스탠스·남녀 2040개 스킨 표본과 Mac 단독·웹 검사. 상용 v94와 ASJ 앱 그대로. 실사 계측이나 실기기 성능 검증 아님. ASJ는 장비 접점과 관절 중심을 관찰하고 표면·의상·가림과 구분. Mac Build/WakeRide-Unity-17-source.zip SHA256 53070874b90724f901f27780e6192ed2b121318daa4951a4855c633cffa127f0. 상세 projects/wake-ride.md. 다음은 보트 확대 외형과 폰 피드백.

- 2026-12-28 Wake Ride Unity 18 V2 only, Sites #84 cbf3954, Quaternius CC0 male/female skinned via common pose, 2040 bakes passed. Public play verified after a first-load retry. Physics and stance/contact rules are reusable ASJ knowledge. Skin and game tuning are separate. Production v94 unchanged. See codex-personal-context/projects/wake-ride.md.

- 2026-12-28 Wake Ride Unity 19. 개발 V2만 Sites #85 (227b5b14)로 배포, 원격 확인. 상용 Three.js v94와 ASJ는 유지. 구매한 zuzuGi Stylized Kpop Boy/Girl과 같은 관절의 훈련용 마네킹. 기본 헤어, 평상복·수영복·슈트와 조끼 선택. 한국 스트리트 스포츠 스타일의 개성 있는 자세와 첫인상이 중요해 기존 3D 정면 렌더 대신 별도 일러스트 적용. Mac Blender 4.5.18과 로컬 구매 원본으로 Tools/Characters/rebuild.sh 재생성, 구매 원본 및 변환본 직접 공유 금지. 표면과 관절을 분리해 점검하고 실사 기준으로 전용하지 않음. 전신 431,094프레임 허용 초과 0, 3,060개 변형 표본 통과. 실물 iPhone, 사용자 외형 평가 대기. codex-personal-context projects/wake-ride.md d1d80c6 참조.

- 2026-12-28 Wake Ride Unity 20 개발 V2만 Sites #86 (45478bda) 배포. 상용 Three.js v94와 ASJ 앱 유지. 공통 주행 기본 자세는 앞발 고관절이 혼자 돌출돼 보이지 않게 골반 중심 회전과 좌우 높이 차이 완화, 양발 고정과 무릎 연동. 스탠스 반전과 하중 구분. 실사 판정에 각도·수치를 쓰지 않음. 훈련 마네킹은 흰 외장과 안쪽 녹색 관절, 돌출 어깨를 낮춤. 선택 원화, 구매 모델 변형·의상·헤어, 비선택 선수 촬영·마네킹 운전. Mac 3,060개 표본 및 양 스탠스 통과. 배포 직후 최초 로드 오류 1회 후 재시도·신규 탭 정상, 원격 6개 일치. iPhone 미검증. Mac 복원본 ~/Library/Application Support/WakeRide/DesignSnapshots/20261228-trainer-01/ 및 상세 기록 codex-personal-context projects/wake-ride.md 769a3e4. 이후 보트 시점 골반·어깨 피드백 확인.

- 2026-12-28 Wake Ride Unity 21. V2만 Sites #87 (dd54b6cc) 배포. v94 상용에서도 무릎 관통을 재현했으나 변경하지 않음. 지식과 구현 구분. 손·바인딩 접점과 다리 길이를 보존하고 무릎과 흉곽의 표면 교차를 그랩 진입·정점·해제에서 확인. 기본 세 모델 20,028표본 교차 없음. 마네킹은 사람과 다른 비율 허용, 얇은 허리·흉곽과 곡면 관절 외장, 안쪽 녹색. 실사에 게임 수치 적용 금지. 상세는 개인 context projects/wake-ride.md.

- 2026-12-28 18:07 KST Wake Ride Unity 22 V2만 Sites #88 (18b2f8c3) 배포, 파일 검증. 상용 v94/ASJ 유지. 인디 본은 양 무릎을 가슴 쪽으로 들고 데크 길이축 회전, 강물·강변 소폭 밝게. 기본 20,028표본 교차 0. 점프와 기술 각속도는 조사만. 고급 50개 두 스탠스 94/100회 한 축 이상 최고속 0.3초 초과, 선입력 백롤은 정점 전에 한 바퀴 완료. 체공과 기술별 가감속을 분리하고 다축 패스의 연속성 검토. 게임 측정치를 ASJ 실사 판정에 사용하지 않음. codex-personal-context/projects/wake-ride.md 참조.

- 2026-12-28 18:29 KST Wake Ride Unity 23 V2만 Sites #89 (dd64b4ae) 배포 및 HTML·6파일 검증. 상용 v94·ASJ 유지. 베이직부터 시범까지 g=9.81, 상승 높이·착수 관성 보존, HS 백롤 등 수동·복합기술 50종 가감속, FS180 손 전환 수정. Tools/verify-flight.sh 및 웹·Mac 통과. 기기·실제 선수 영상 미검증. 베이직과 축별 회전 구분, 게임 시간·각도는 ASJ 정답으로 쓰지 않음. 상세 및 소스 백업은 codex-personal-context/projects/wake-ride.md.

- 2026-12-28 19:12 KST Wake Ride Unity 24 개발 V2만 Sites #90 (d85a6a4a) 배포, HTML과 6파일 대조. 상용 v94와 ASJ 유지. 텐트럼·패스·블라인드·한 손 180·슬라럼 자유 팔과 손, 인디 본 및 TS 테일·메소드 상체, HS 해제, 로딩·영문 용어·Overhead와 배경 적응 처리. 72쌍 상대 자세, 무릎/흉곽 교차 0/25116, 시범 170개, Mac·웹 검증. 골반에 대한 가슴 회전, 자유 손의 역할·가림과 Olé를 ASJ 관찰 기준에 추가. 실제 기기 FPS와 선수 영상 미검증. 상세 projects/wake-ride.md.

- 2026-12-28 19:19 KST Wake Ride 브레이크포인트. 사용자 확인한 Unity 24 개발 Sites #90(d85a6a4a)를 상용 #76(29c5ab05)으로 재빌드 없이 1회 배포. 두 공개 주소 게임 파일 9개 일치, HTML은 Cloudflare 삽입분 제외. 상용은 wake-ride/out, 개발은 wake-ride-lab/dist. 복구는 상용 #75 Three.js v94, 개인 GitHub 게임 main은 ac82b0d 유지. Unity 소스는 Mac 로컬. 동일 동작으로 ASJ 관찰 기준 유지, 영상·실기기 추가 검증 없음. 다음 피드백 대기, 상용 변경은 별도 요청 시만. 상세 projects/wake-ride.md.

- 2026-12-28 20:41 KST Wake Ride Unity 25 개발 V2만 Sites #91(ec42c35c) 배포 및 실행 6파일 대조. 상용 Unity 24 #76 유지, 별도 요청 전까지 승격하지 않음. 보트 TS 뮤트 본을 놓은 뒤 무릎 재벌어짐과 관련 뮤트·인디 해제 보정, 여섯 그랩 168회 및 44,184개 자세에서 무릎·흉곽 교차 0건. ASJ는 본 해제·손 접점 종료·착지 준비를 구분하고 데크 기준으로 관찰, 실사 미검증. 상세는 codex-personal-context/projects/wake-ride.md.

## 2026-12-28 21:36 KST · Unity 26 그랩 회수·착지 후 주행·보트 응원, 개발판만

- [개발 V2](https://wake-ride-v2.parkjongsunfrankie.chatgpt.site/)만 Sites #92로 한 번 발행해 성공했습니다. 버전 `appgprj_6b2d26f0cf7481918311bfcdce778b81~appgver_d676a36d39fc819181637d2b8f6c075f`, 커밋 `4868c1672532acb837b8088ac24e583e026331f2`, 배포 `appgdep_6b3257adfca88191a75cc6d61abc284c`. 직전 V2 롤백 #91. 상용 Unity 24 #76 유지. ASJ 앱, Three.js GitHub, 회사 작업은 변경하지 않았습니다.
- 25의 해제 검사에서 놓쳤던 손을 놓기 직전의 다리 벌어짐까지 봅니다. 골반과 데크 방향, 무릎이 들리는 높이를 그립과 함께 풀고 6종 본의 어깨·다리 회수를 연결했습니다. 힐·토 인디와 토 뮤트의 단독 점프에는 별도 경로를 쓰고 회전·글라이드와 구분합니다. 이전 빌드 대비 3캐릭터 × 두 스탠스 × 양 엣지 × 보트·측면 × 기본과 6종 일반·본, 총 312개 사례 69,264프레임. 착지 0.4초 전부터 0.24초 뒤까지 데크 축 최대 무릎 간격 TS Mute Bone 74.7→44.8cm, TS Indy Bone 64.5→52.2cm, HS Indy Bone 67.0→52.7cm. 골반 폭·다리 길이·바인딩 간격·비행 시계 유지. 기본 착장 그랩 168회 포함 GrabMeshCheck 무릎·바짓단과 흉곽 교차 0/44,184, 해제 17,352개 자세에서 앞선 유지 폭과 부츠 폭 중 큰 값 대비 추가 벌어짐 0.
- FSpin 단독 180은 짧게 두 손, 0.34초 이상 한 손. BSpin은 기존 0.18초와 연타를 유지합니다. 알리·웨이크의 한 손 180과 블라인드 180·540 및 지원 연계에서 마지막 버튼을 착지 후에도 누르면 조향하며 해당 자세를 유지하고 놓으면 회수합니다. 입력 취소·다음 점프·화면 크기 변경은 별도 처리합니다. 110,880개 조향·손 회수 자세, 혼합 입력 144,000틱, Flight23·Hand08·Motion09·Boat10·Controls 통과.
- 남녀 시작 시 네이비 캡을 쓴 운전석 마네킹이 몸통과 고개를 돌려 주먹을 들어 응원한 뒤 복귀합니다. 보트 1.50초, 도크 이륙 후 조작까지 2.42초, 전체 4.35초. 훈련용은 캡 없이 즉시 시작합니다. 캐릭터 변경은 일시정지 하단 ‘캐릭터 선택’으로만 가능합니다. 다른 하단 동작은 ‘이어서하기’이며 스탠스를 바꿀 때만 재시작을 노출합니다. 산타 모자 삭제. 선수는 의상·조끼·데크, 마네킹은 데크만 커스텀합니다.
- 실제 로컬 WebGL에서 남녀 오프닝, 캐릭터 재선택과 훈련실, 의상·조끼·데크·버튼 크기·스탠스, 보트와 측면 6종 본 착지 직후까지 확인. 부분 캡처 중 뷰포트가 변하면 눌렀던 입력이 해제되므로, 길게 누르기는 고정된 1280×720 화면에서 키보드 및 화면 버튼으로 재확인했습니다. 실제 휴대폰, 모든 조합의 전신 충돌, 선수 실사 검증은 별도입니다.
- 기본 Mac `~/Repository/wake-ride-unity/Build/WakeRide-Unity-26-source.zip` SHA-256 `6c63e6ced623c14439c3e6ec21bf8c621147431a9afae3a9f84204c391125c19`에 유료 원본·가공 모델 제외. 실행 파일 6개 해시와 배포 묶음 확인. 자료는 `BuildLogs/Look26`. 상용 반영은 사용자 확인 후 별도 요청 시 진행합니다.
- **Unity 26 골반·무릎과 착지 후 손**. 손이 데크에서 떨어지기 직전부터 양발이 물을 다시 누르는 구간까지 골반 회전, 허벅지 방향, 무릎과 바인딩의 상대 간격을 함께 봅니다. 카메라 투영과 옷의 가림에 주의합니다. 180° 이륙 전 앞손은 스위치 착지 후 뒷손이 됩니다. 양손 착지, 한 손으로 이어 타기, 블라인드 유지, 핸들 패스와 다시 잡는 시점을 구별합니다. 영상이 끊기거나 손이 가리면 미확정으로 둡니다. 게임의 길게 누르기 시간과 자세 검사 수치는 실사 판정에 쓰지 않습니다. 이번 검증은 게임 내 동작만 대상으로 했습니다.

## 2026-12-28 22:08 KST · Unity 26 이후 시점·메뉴·의상·키 배치·기술 분류 피드백 · 미구현

- 라이더 진행 방향을 기준으로 내부 값과 화면 라벨을 구분합니다. 시작은 라이더 뒤에서 보는 `REAR`(기본)으로 하고, 카메라 버튼과 C키로 `REAR`(기본) → `FRONT`(전면, 기존 보트) → `SIDE`(측면) → 기본 순으로 전환합니다.
- 남녀 의상 버튼 순서는 모두 평상복 → 슈트 → 수영복입니다. 기존 의상 번호는 평상복 0, 슈트 2, 수영복 1이므로 선택과 강조 표시를 함께 매핑합니다. 기본값을 첫 번째에 둔다는 앞선 기준을 함께 적용하면 여성도 슈트에서 평상복 시작으로 바뀝니다. 이 부분은 두 요청을 합친 해석입니다. 조끼와 데크는 첫 항목인 없음·검정 유지.
- 여성 평상복은 상하의가 한 세트로 보이게 통일합니다. 바지는 상의보다 살짝 짙은 보라색, 기존 옆선과 포인트는 유지하는 안입니다.
- 일시정지 제목 아래 ▶ 이어서하기, 캐릭터 선택을 각각 한 줄씩 세로로 쌓고 구분선 아래에 내 설정 → 조작법 → 기술표 순으로 두는 안입니다. 중복되는 자동 기술과 기술표를 통합하되 기술 설명·입력 순서와 시범 실행은 모두 보존합니다. 일반 일시정지 첫 탭은 내 설정, 항목은 스탠스 → 의상 → 조끼 → 데크 → 버튼 크기 순서입니다. 훈련 마네킹은 기존처럼 의상·조끼를 숨깁니다.
- 도크 스타트에서 기본 시점이 잡히면 별도 전환이나 입력 공백 없이 주행으로 연결되는지 확인합니다. 배포된 V2 Unity 26 남성으로 확인한 결과, 오프닝 마지막 후면에서 주행 시작 시 보트 전면으로 컷이 발생합니다. 전환 전부터 D를 유지하면 조향되지 않고 화면 표시 후 새로 누르면 반응했습니다. PlayIntro 종료 시 시점 설정과 ClearControls, 오프닝 중 입력 처리 확인. 다음 구현 때 기본 후면 연결과 미리 유지한 조향, 건너뛰기 입력 분리, 터치·키보드 재검증이 필요합니다.
- 조작법 문구는 ‘고급 또는 Wrap을 누른 뒤 원하는 기술을 선택하세요.’로 순서를 안내하는 안입니다.
- 남성 평상복으로 개발판 보트 시점 2.1배에서 없음·검정·네이비·화이트를 비교했습니다. 모두 적용되며 같은 옷 표면에 조끼 무늬와 두께를 더합니다. 검정·네이비 차이가 작습니다. 색 대비와 조끼 가장자리 두께 강조는 제안입니다.
- 웨이크보드에서 단독 Back Flip 버튼과 기술 목록은 제외하고 공통 동작과 회전축 데이터는 향후 스노우보드 등에 쓸 수 있게 보존합니다. Front Flip·Back Roll·Tantrum은 유지합니다. [Backroll](https://www.wakeboard.com/tricks/wkb75-heelside-backroll), [Front Flip](https://www.wakeboard.com/tricks/wkb107-front-flip), [Tantrum](https://www.wakeboard.com/tricks/wkb92-tantrum) 분류와 선수 사례를 참고했습니다. [Crow Mobe](https://www.wakeboard.com/tricks/wkb50-crow-mobe)는 TS Front Roll + FS 360°입니다. 기본 단축 버튼에서 고급으로 옮기고 수동 Front Roll + FSpin 2회, 기존 핸들 패스·랩 착지와 시범은 살리는 안입니다.
- 기본에서 A/D 조향, S와 Space 모두 점프, F/G 스핀 유지. 고급(X)·Wrap(Z)에서 기술을 선택할 때 기본 Raley와 FSpin 자리를 활용합니다. BSpin까지 포함해 QWERTFG 7칸으로 계열별 배치하고, 예약 후 기본 조작으로 돌아가 예약명만 강조하는 것은 추천안입니다. 모바일도 칸의 순서와 기능을 맞춥니다. 새로 누르는 키와 이미 누른 키를 구분해 한 손·블라인드 유지와 연타를 회귀 검사합니다.
- 기본 Raley 위치는 사용자 최초 T안과 이후 두 R 자리가 비면서 나온 R 추천안을 구분합니다. R안 기준 Q/W/E는 HS Tantrum·Front Flip·Back Roll, TS TS Back Roll·Scarecrow·Front Roll입니다. 기본 T는 비우고 고급·Wrap에서 활용합니다. 최종 키는 미확정입니다.
- 사용자 요청으로 추가 피드백 대기 중입니다. 이번에는 기록만 했으며 코드 수정과 배포는 진행하지 않았습니다.

## 2026-12-28 22:24 KST · Unity 27 스핀 유지·조작·메뉴 및 착장, 개발판만

- [개발 V2](https://wake-ride-v2.parkjongsunfrankie.chatgpt.site/)만 Sites #93에 한 번 배포해 성공했습니다. 버전 `appgprj_6b2d26f0cf7481918311bfcdce778b81~appgver_8c41b96354e48191ba9228c29454d5b9`, 커밋 `aa24403bf14418c042b994f21950644f9ed8df5e`, 배포 `appgdep_6b326313a9988191b1805dac6c767a7e`. 직전 개발판은 Unity 26 #92입니다. 상용은 Unity 24 #76 그대로 두고 사용자 피드백을 기다립니다. 별도 상용 요청 전까지 전환하지 않습니다.
- FSpin과 BSpin은 한 번마다 180°입니다. 연타 후 마지막 입력을 길게 유지하면 중간 패스를 살리고 착지 후에도 마지막 그립으로 조향합니다. 손을 떼면 복귀합니다. FS 홀수 반회전·BS 짝수 반회전은 한 손 균형, FS 짝수는 허리 뒤 No Pass, BS 홀수는 Blind입니다. 단독 FS 180은 0.34초, 나머지 지원 홀드는 0.18초입니다. 조기 해제는 착지 선택과 주행 유지 여부를 구분합니다. 각 복합기술 자체에서 정한 고유 패스와 그랩 조건은 유지합니다.
- A·D 조향, S 또는 Space 점프, Q·W·E는 HS Tantrum·Front Flip·Back Roll / TS TS Back Roll·Scarecrow·Front Roll, R은 공통 Raley, F·G는 스핀입니다. T는 기본에서 비웁니다. X(고급)와 Z(Wrap)에서 QWERTFG 일곱 자리를 활용하며 다음 장은 X입니다. 예약하면 기본 패드로 돌아가며 예약한 기술을 다시 눌러 취소할 수 있습니다. Back Flip 노출만 제거하고 내부 축 데이터 유지. Crow Mobe는 TS 고급 Q로 이동하고 수동 E·F·F도 유지합니다.
- 기본(라이더 뒤) → 전면(보트) → 측면으로 C 또는 카메라 버튼을 순환합니다. 도크 끝에서 시점과 조향을 유지하고 건너뛰기 터치와 점프를 분리했습니다. 일시정지 상단은 이어서하기·캐릭터 선택, 아래는 내 설정·조작법·기술표입니다. 기술표에서 설명·입력·시범·연습을 연결했습니다. 남녀 모두 평상복 → 슈트 → 수영복 순으로 평상복 시작, 여성 바지는 보라색, 조끼 검정·네이비와 가장자리 명암 구분 강화. 조끼 없음·데크 검정이 첫 항목입니다.
- Tools/verify-flight.sh 통과. 스핀 58개 조합, 추가 연타 간격 308개, 양발 고급·Wrap 102회 선택과 취소, Crow 12개 궤적, Raley 4개, 144,000틱 혼합 입력 및 시범 목표 220개 확인. 구 Three.js v94 대조는 Crow 길이 803 대 777프레임으로 중단됐으나 Unity 26과 27은 같은 777프레임입니다. 양발 85종 시범 170클립에서 원본과 보간 총 264,332개 표본의 상태 해시·주요 시점·착지명이 일치했습니다. 비교 출력은 BuildLogs/Look27/parity입니다.
- Mac 단독 실행 검사에서 세 캐릭터, 남녀 각 12개 의상·조끼 조합, 도크 자연 종료·건너뛰기, 조향, 시점 세 가지, S·Space·R 및 TS 360 양방향 유지·회수, 시범·연습 통과. 로컬 WebGL은 1280×720, 844×390, 390×844에서 선택·설정·모바일 배치·고급 예약과 취소·시범·토사이드 FS 360 No Pass 표시·조끼 대비 확인. 브라우저 오류 없음. 실제 휴대폰 터치와 공개 URL 실기기 플레이는 미확인입니다.
- Mac `~/Repository/wake-ride-unity/Build/WakeRide-Unity-27-source.zip` SHA-256 `86879c4ca2e43313656b555a03fa6f96d8fe5ce44a5a6f79cbe8979d2a69a3ea`. 유료 원본과 가공 모델 제외. Sites에는 웹 배포물만 올렸습니다. 27 실행 파일 6개에 해시를 붙이고 캐시 호환을 위해 26을 유지했으며 25를 교체했습니다. 현재 첫 실행 파일 합계 12,068,458바이트입니다.

- **Unity 27 연속 스핀과 착지 후 주행**. 이륙 시 앞발·회전 방향과 각 반회전 구간을 나눈 뒤, 양 손목과 핸들의 접점이 어느 손으로 넘어가는지 봅니다. 중간 패스와 마지막 패스를 따로 기록하고, 마지막 패스 없이 허리 뒤에 핸들을 둔 상태, 블라인드 착지, 한 손 균형 주행과 다시 잡는 시점을 구분합니다. 조향하는 손 하나가 남는 No Pass와 양손 모두 놓는 동작은 구별합니다. 전면 시점과 스위치 착지에서 좌우가 바뀌므로 화면 좌우만으로 손을 단정하지 않습니다. 몸에 가려지면 미확인으로 둡니다. 버튼 시간·회전별 마무리 매핑은 게임 연출 규칙입니다. 이번 변경에는 실제 영상 신규 검증이나 ASJ 코드 변경이 없습니다.


## 2026-12-28 23:12 KST · Unity 28 배트윙·글라이드·고급 기술과 메뉴, 개발판만

- [개발 V2](https://wake-ride-v2.parkjongsunfrankie.chatgpt.site/)만 Sites #94에 한 번 배포해 성공했습니다. 버전 `appgprj_6b2d26f0cf7481918311bfcdce778b81~appgver_4e23e02a7d2081918c03102ceeb6bec4`, 커밋 `45577e50b4ce9cf801203c86ffa7f0d90327c887`, 배포 `appgdep_6b326e4f3230819197cff203e4f86d99`. 복구 기준은 Unity 27 #93입니다. 상용은 Unity 24 #76 유지. 기존 Three.js, ASJ 앱·분석 코드와 회사 프로젝트는 변경하지 않았습니다.
- 라이더 자세 계산 LivePose와 Limb07에서 가슴에 비해 낮은 골반만 글라이드 신전 구간에서 소폭 받칩니다. 팔 접점과 어깨를 기준으로 랠리 정점 약 2.75cm를 보정하고 회전 중 이미 높은 골반은 유지합니다. 앞발과 뒷발에 따라 바인딩·손목·무릎을 함께 풉니다.
- 배트윙은 기존 인디 접촉 위치에 기본 인디의 앉는 자세가 섞이고 그랩 진입 때 손이 멀리 돌던 문제를 수정했습니다. 앞손은 핸들을 앞 힙 쪽으로 당기고 뒷손은 양발 사이 토 엣지에 둡니다. 앞무릎을 접고 뒷다리를 펴며 테일을 들어 올립니다. 시범 정점 장축은 게임 수평 기준 약 69°이고 일반 TS 랠리는 약 4°입니다. 실제 각도 기준은 아래 ASJ 관찰 기록과 구분합니다.
- 일시정지 중 중복 제목·아이콘·띠를 지우고 두 주요 버튼의 간격을 늘렸습니다. 버전은 하단 개발자 표기와 함께 표시합니다. 카메라·줌·전체화면은 상단 중앙, 일시정지는 오른쪽에 두고 버튼 크기는 캐릭터 설정과 나눴습니다. 슬라럼 화살표가 고급 키를 덮지 않게 조정했습니다. 고급은 X로 계열명과 현재 쪽수를 확인하며 이동합니다. TS Front Roll은 두 쪽에 걸칩니다. Wrap은 Z로 별도 전환합니다.
- 남성 평상복·검정 데크, 여성 슈트·연핑크 데크가 기본이고 둘 다 조끼 없음입니다. 선택 순서는 유지합니다. 보트 관중도 기본 의상을 입습니다. 마네킹 선택 시 남성이 운전하고 여성이 촬영하고, 선수 선택 시 캡을 쓴 마네킹이 운전합니다. 마네킹은 훈련실에서 바로 시작합니다.
- 45,972개 비교 포즈의 높이·글라이드 일치, 216개 정점 자세, 수동 배트윙 60건, 고급·Wrap 51개 경로 및 102회 선택·취소, 혼합 조작 144,000틱, 시범 170개, 목표 220개를 확인했습니다. C# 검증과 Mac 단독 실행 검사가 통과했습니다. 로컬 WebGL에서 1280×720, 844×390, 390×844 화면을 확인하고 마지막 배트윙 변경 후 데스크톱에서 세 시점과 착지를 다시 봤습니다. 실제 휴대폰은 미검증입니다. Sites 배포 성공 응답으로 확인했고 배포 후 원격 브라우저 재검증은 하지 않았습니다.
- Mac `~/Repository/wake-ride-unity/Build/WakeRide-Unity-28-source.zip` SHA-256 `28375e97cfff20e497f5ed69587125fcc32b272363ba0a51437e77859297a00f`에 로컬 코드를 보관합니다. 유료 모델 원본·변환물은 제외합니다. Sites에는 웹 빌드만 전송했고 Unity 27 실행 파일은 이전 캐시 호환용으로 유지했습니다. 사용자 피드백 전 상용 배포는 보류합니다.

- **Unity 28 랠리와 배트윙**. 같은 진행 구간에서 가슴과 양쪽 고관절 중점의 높이, 앞뒤 무릎의 접힘, 앞뒤 바인딩 높이 차, 데크 장축·바닥면, 손과 핸들·토 엣지 접촉을 따로 봅니다. 정면 투영만으로 처짐을 판단하지 않습니다. 313과 S-Bend는 회전 단계를 구분합니다. [Batwing의 정의](https://www.wakeboard.com/tricks/wkb159-batwing)는 TS Raley + Indy입니다. [Bomb Padiwat 보트 시범](https://www.wake.sg/batwing/) 약 3.0~4.25초에는 뒷손이 바인딩 사이 토 엣지를 잡고 앞손은 핸들을 유지하며 앞무릎이 접히고 뒷다리가 뻗어 테일이 높아졌다가 내려옵니다. 약 3.75초의 거의 수직인 장축은 한 선수의 화면상 스타일입니다. 스탠스·스위치에 맞춰 앞뒤를 식별합니다. 게임 각도와 거리, 동작 시점을 실사 판정 기준으로 쓰지 않습니다. 선수·시점별 재현성 및 ASJ 영상 판정 검증은 남았습니다.

## 2026-12-28 23:39 KST · Unity 29 기술 탭과 누락된 12개 조합, 개발판만

- [개발 V2](https://wake-ride-v2.parkjongsunfrankie.chatgpt.site/)에만 Sites #95를 한 번 배포해 성공했습니다. 버전 `appgprj_6b2d26f0cf7481918311bfcdce778b81~appgver_27c706a4bd18819187753f86dfdb020f`, 커밋 `417c3c812da3f4c1af4b95c18517ec11d4934a4b`, 배포 `appgdep_6b3274973d288191a832bbe08e87c7f9`입니다. 상용 #76 Unity 24와 ASJ 앱은 그대로입니다. 직전 개발판은 #94 Unity 28입니다.
- 기본, 고급, Wrap을 한 번에 선택합니다. 키보드는 X·Z로 고급·Wrap을 열고 같은 키로 기본에 돌아갑니다. 1~4로 계열을 고르고 여러 쪽인 계열은 같은 번호나 탭을 다시 누릅니다. 가로는 조이스틱 옆에, 세로는 하단에 놓고 기본에서는 계열 줄을 숨깁니다. 기술표와 조작법도 갱신했습니다.
- 고급 45개와 Wrap 18개입니다. 고급에 Tantrum to Blind, Indy Tantrum to Blind, Indy Tantrum, Tantrum to Fakie, Back Mobe, KGB, Roll to Revert, Roll to Blind, Hoochie Glide, Batwing, Blind Judge, Hoochie to Blind를 추가했습니다. 기존 수동 조합과 판정을 사용하고 기술 고유 번호 및 물리·자세 계산은 유지했습니다. 토사이드 고급의 Raley에서 Batwing을 바로 고를 수 있습니다.
- 고급·Wrap의 최근 계열과 페이지는 힐·토별로 기억합니다. 착지 직후 관성으로 반대편에 닿아도 손을 뗀 동안 마지막 계열을 유지하고, 다음 조향이나 예약에 맞춰 전환합니다. 선택 상태와 실제 예약·그립은 별도로 처리합니다. 같은 기술 재선택은 예약 취소입니다. 새로고침 시 초기화합니다.
- 검증은 고유 경로 63개, 선택·취소 126건, 신규 기술의 즉시 실행과 예약 착지 96건, Crow 포함 단축·수동 경로 936건, 기술표의 스탠스·착지 조합 288건, 혼합 입력 144,000틱, 시범 170개입니다. Mac 실행판에서 조이스틱과 기술 탭 동시 입력도 통과했습니다. 화면 배치 252개 조합을 수치로 검사하고, 로컬 웹 1280×720, 844×390, 667×375, 390×844 크기로 확인했습니다. 마지막 관성 보정 후 844×390에서 BATWING 착지와 재조향, 390×844에서 Tantrum 2쪽 복원을 다시 확인했습니다. 휴대폰 실기기와 배포 후 공개 URL의 플레이는 미검증입니다.
- Mac `~/Repository/wake-ride-unity/Build/WakeRide-Unity-29-source.zip` SHA-256 `d23707ebe90f97528c10c16faf8eeb3c6729a8a75218a9091809985a1cb8f2e0`에 코드를 보관합니다. 유료 모델 원본과 변환물은 소스 ZIP에서 제외했습니다. Sites에는 웹 빌드만 보냈고 직전 버전의 캐시 호환 파일도 유지했습니다. 개발판 피드백을 기다리며 별도 요청 전 상용 배포는 보류합니다.

- **Unity 29 계열과 실제 동작 식별**. 예약·단축 버튼과 직접 연속 입력은 같은 동작으로 이어질 수 있습니다. 영상에서는 접근한 엣지, 스탠스와 선행발, 뒤집기와 수직축 회전 순서, 데크의 어느 엣지를 어느 손으로 잡는지, 핸들의 진입·교환·착지 후 유지 순으로 구분합니다. 토사이드 Batwing과 힐사이드 Hoochie Glide는 게임에서 Raley 탭을 공유해도 실제 접근과 그랩이 다릅니다. Wrap 진입과 착지 후 Wrapped·Blind 그립도 분리합니다. 탭·예약 방식이나 착지 후 선택 상태, 게임의 타이밍 수치는 ASJ 판정 근거로 쓰지 않습니다. 이번 검증은 시뮬레이션이며 실제 선수 영상 재검증은 하지 않았습니다.

## 2026-12-29 00:20 KST · Unity 30 계열별 기술 선택, 개발판만

- [개발 V2](https://wake-ride-v2.parkjongsunfrankie.chatgpt.site/)에만 Sites #96를 한 번 배포해 성공했습니다. 버전 `appgprj_6b2d26f0cf7481918311bfcdce778b81~appgver_11374dbed6e081919a8badfa836551e3`, 커밋 `da986dea8fb82abd78638556dc38f03bc99e2d79`, 배포 `appgdep_6b327e4319e48191833f1c607fd2e5ff`입니다. 상용 #76 Unity 24, ASJ 앱과 기존 Three.js 코드는 그대로입니다. 직전 개발판은 #95 Unity 29입니다.
- 기본과 고급을 한 판으로 합치고 Normal과 Wrap을 분리했습니다. Q·W·E·R을 짧게 누르거나 제자리에서 떼면 기본 기술, 0.25초 유지 또는 위로 밀면 해당 계열을 한 번에 열어 최대 3줄로 보여줍니다. 원하는 항목에서 놓거나 PC에서 표시된 키로 선택합니다. 아래로 밀거나 Esc로 취소합니다. 원래 키를 누른 시간은 착지 그립에 포함하지 않습니다. 준비 중에는 선택을 마칠 때까지 자동 출발을 보류합니다.
- 토사이드 Q·W·E는 단독 기술이 다르고 같은 Roll 목록을 공유합니다. R은 Glide, T는 가능한 경우만 Special을 열어 토사이드 009 및 Wrap 특수 스핀을 선택합니다. 선택 후 원래 버튼으로 돌아옵니다. 고유 기술은 Normal 45개, Wrap 18개입니다. F/G 스핀과 그랩, 물리·동작은 유지했습니다.
- 예약이 없을 때 Normal은 화면의 기본 기술과 동일한 엣지를 따릅니다. 예약은 원래 엣지에서 수정·취소하고, 선행 Wrap은 귀환할 방향을 미리 반영합니다. 현재 엣지는 조이스틱, Wrap 진입 엣지는 활성 버튼에 표시합니다. 기술표와 조작법, 한글 글꼴도 갱신했습니다.
- 63개 경로 선택·취소 126건, 단축 기술 착지 96건, 288개 연습 조합, 170개 자동 시범, 혼합 입력 144,000틱을 검증했습니다. Mac 실행판은 Roll 13개 착지, 취소, 준비 보류, 동시 조향과 그립을 확인했습니다. 로컬 웹은 1280×720, 844×390, 390×844, 667×375에서 조작 안내, 슬라럼 엣지 전환, Crow Mobe 드래그 예약과 취소, 009 및 Wrap을 확인했습니다. 휴대폰 실기기와 배포 후 공개 URL 플레이는 미검증입니다.
- 원본은 Mac `~/Repository/wake-ride-unity`, 코드 ZIP은 `Build/WakeRide-Unity-30-source.zip` SHA-256 `5e4a12703c9ac5330102452a142a5e22ced40f62a9c750f2d9c5ab4d96c00314`입니다. 유료 원본과 변환물은 ZIP에서 제외했습니다. Sites에는 웹 빌드와 직전판 캐시 호환 파일만 올렸습니다. 별도 요청 전 상용 승격은 보류합니다. Batwing의 상체와 데크 연동 피드백은 동작 관련 후속 과제입니다.

- **Unity 30 기술 선택과 동작 계열**. 버튼 이름이나 누른 시간으로 실제 동작을 판정하지 않습니다. 힐·토, 스탠스, 팝 당시의 진행 방향, 회전축·순서 및 그랩을 나눠 봅니다. Wrap 진입과 착지 후 핸들 위치는 따로 관찰합니다. 009는 게임에서 Special에 배치한 Spin이며 기술표 기준 Osmosis 540° 후 Olé 360°입니다. 실사 영상으로 새로 검증한 판정 기준은 없습니다.

## 2026-12-29 00:41 KST · Unity 31 Batwing 상체와 모바일 상단 한 줄, 개발판만

- [개발 V2](https://wake-ride-v2.parkjongsunfrankie.chatgpt.site/) Sites #97 배포 성공. 버전 `appgprj_6b2d26f0cf7481918311bfcdce778b81~appgver_c65b59ff3e688191930f8757b05c1c77`, 커밋 `bf11b0f50b0f7a27b1682d7af3d2f0d0517a50a6`, 배포 `appgdep_6b328339d19481919ad7f34afef916c7`입니다. 직전 개발판은 #96 Unity 30입니다. 상용 #76 Unity 24, ASJ 앱, Three.js 및 하단 시전 UI는 그대로입니다.
- 배트윙에서 테일을 올리는 흐름에 맞춰 척추축으로 뒷손 쪽 어깨와 흉곽이 열립니다. 핸들 쪽 팔꿈치가 견인줄 양쪽을 오가는 현상을 줄이고, 데크를 놓는 손을 가슴 바깥으로 돌려 핸들로 복귀시킵니다. 시선과 양손 접점을 유지합니다. 물리와 판정 및 입력은 변경하지 않았습니다.
- 양 스탠스·세 모델·세 시점의 시범, 단축, 직접 조합 54건에서 9,792프레임 대조. 정점 어깨선 각도 약 2.34°에서 32.87~33.29°, 120Hz 골반 기준 한 틱 최대 팔꿈치 이동은 핸들 20.24→5.86cm, 그랩 12.60→8.19cm입니다. 기존 하체·데크·핸들·케이블과 시선 방향을 유지했습니다. 216개 글라이드 정점, 170개 시범, 288개 목표 조합, 63개 기술과 혼합 입력 144,000틱을 검증했습니다.
- 상단 기술표, 시점, 배율, 지원 시 전체화면, 일시정지는 기기 폭과 안전 영역에 따라 간격과 너비를 조절해 가로 한 줄을 유지합니다. 고배율 안내와 좁은 화면의 시범 제목은 버튼을 가리지 않도록 아래에 표시합니다. Mac 실행판에서 132개 배치 조합 검사 통과. 로컬 웹을 320×568, 390×690, 390×844, 844×390, 1050×630에서 확인하고 전면·측면·기본 Batwing 정점, 확대와 메뉴 조작을 확인했습니다. 실기기와 배포 URL에서의 플레이는 미검증입니다.
- 소스는 Mac `~/Repository/wake-ride-unity`에 두며 코드 보관본 `Build/WakeRide-Unity-31-source.zip` SHA-256 `a9aa2fccecd2b38a39071faa0c40e4c1eda43c36c919c37f33423836e9201e50`에는 유료 모델 원본과 변환물을 넣지 않았습니다. Sites에는 웹 배포 파일만 전달했습니다.
- 다음은 기술 시전 UI 논의만 합니다. 사용자 실기기 피드백상 길게 밀어 놓는 방식이 불편합니다. 사용자는 라이브의 2열을 바탕으로 조이스틱 바로 옆에 기술판 번호와 세로 Normal/Wrap, 조이스틱 바로 위에 가로 FSpin/BSpin을 각각 고정하고, 그 위는 그랩 6칸처럼 기술 6칸을 판별로 바꾸는 구상을 제시했습니다. PC 키는 나중에 논의합니다. 직접 누르는 버튼으로 모든 경로를 펼칠 경우 기본 4개 포함 Normal HS 32~33개(6판), TS 18~19개(3~4판), Wrap HS 11개(2판), TS 6개(1판). 페이지 수 및 배치는 아직 확정되지 않았습니다.

- **Unity 31 Batwing의 상체 열림**. 데크가 올라갈 때 핸들을 붙잡은 앞손과 토 엣지를 잡는 뒷손을 구분합니다. 중력 방향을 기준으로 뒷손 쪽 어깨가 앞손 쪽보다 올라가는지, 흉곽이 함께 열리는지, 그랩을 풀며 팔꿈치가 견인줄 가까이에서 튀지 않고 복귀하는지 연속 구간으로 봅니다. 시점과 스탠스에 따라 화면상의 좌우가 달라지고 기본 시점에서는 데크가 상체를 가릴 수 있습니다. 가리면 보류하고 다른 시점으로 보완합니다. 아래 수치는 게임 회귀 검사용이며 실제 선수 영상의 판정 기준으로 검증하지 않았습니다.

## 2026-12-29 00:49 KST · Unity 32 상단 높이 통일, 개발판만

- [개발 V2](https://wake-ride-v2.parkjongsunfrankie.chatgpt.site/) Sites #98 배포 성공. 버전 `appgprj_6b2d26f0cf7481918311bfcdce778b81~appgver_d38cdea96188819193bb6cc914496c73`, 커밋 `5847cde3c251f24bfab41f7a4abcff6fe86b9563`, 배포 `appgdep_6b3284ec901081918fd37630b04aa4a6`입니다. 직전 개발 #97 Unity 31 리소스 유지. 상용 #76 Unity 24, ASJ, Three.js와 게임 동작·하단 조작은 그대로입니다.
- 게임 상단은 Unity에서 직접 그립니다. 배율 배경 상하 여백을 제거하고, 모든 버튼에 같은 기준 높이 40과 화면 배율을 적용했습니다. 단독 실행에서 288개 조건의 표시·입력 상하 경계 일치를 검증했습니다. 로컬 웹에서 320×568, 390×690, 844×390, 1280×720 한 줄 정렬과 확대·초기화·시점 전환 확인. 실물 휴대폰은 미확인입니다. 로컬 소스 `Build/WakeRide-Unity-32-source.zip` SHA256 `8ecfe9c9c473ac14b590fcc216efca0e54be8c755943d6096978df9050d61243`.
- 하단 기술 UI는 논의 중이며 미적용입니다. 사용자 배치안은 조이스틱과 점프 사이에 Normal/Wrap 상태 선택, 그 아래 기술 페이지 1/N 선택을 세로로 둡니다. 상위는 핸들 상태, 하위는 번호 페이지입니다. 기본은 1페이지, 이후 계열별 기술을 배치하고 고급이라는 별도 분류는 표시하지 않습니다. 왼쪽 2열×3행의 기술 6칸만 교체하고 FSpin/BSpin은 왼쪽 조이스틱 바로 위 가로 고정입니다. 오른쪽 그랩도 2열×3행에 두고 점프 위에서 그랩 페이지를 별도로 전환합니다. 6칸 미만이면 아래부터 비워 위치를 유지합니다. 1/5, 1/2는 예시이며 전체 기술 수로 확인합니다. PC 단축키는 나중에 논의합니다.

- **Unity 32 상단 높이**. 기술표·시점·배율·전체화면·일시정지의 표시 및 입력 높이만 통일했습니다. ASJ에 추가할 동작 단서나 실사 검증 결과는 없습니다.

## 2026-12-29 01:15 KST · Unity 33 기술 6칸과 상단 알림, 개발판만

- [개발 V2](https://wake-ride-v2.parkjongsunfrankie.chatgpt.site/) Sites #99 배포 성공. 버전 `appgprj_6b2d26f0cf7481918311bfcdce778b81~appgver_0c29d5fb1fdc8191bb118b0ea69922e9`, 커밋 `2e97db2e0cb04a59a41c4285f1b290373f01a83c`, 배포 `appgdep_6b328b2288d4819192894a0eef937026`입니다. 직전 개발 #98 Unity 32 리소스 유지. 상용 #76 Unity 24와 ASJ 앱, 기존 Three.js 코드에는 변경이 없습니다. 주행 물리, 기술의 동작과 손을 놓는 시간 기준을 유지했습니다.
- 기술을 길게 누르고 밀던 패널을 제거했습니다. 조이스틱 옆에서 Normal과 Wrap을 전환하고 그 아래 기술 번호를 탭하면 페이지를 순환합니다. 기술 1에는 힐·토별 기본 4개를, 2부터는 비슷한 동작을 같은 페이지에 모았습니다. 힐 3번은 왼쪽 Moby Dick, 오른쪽 Whirlybird이며 각각 360°·540°·720° 순서입니다. 2번은 양 엣지의 롤, 4번 첫 칸은 힐 Hoochie Glide와 토 Batwing이 대응합니다. Normal 힐 6장·토 4장, Wrap 힐 2장·토 1장입니다. 그립별 선택을 유지하며 반대 엣지에 같은 번호가 없을 때만 일시적으로 1번을 표시합니다. 손을 뗄 때는 처음 누른 동작을 종료합니다.
- 세로 화면은 2열 3행, 가로 터치는 3열 2행, 넓은 PC는 6열입니다. FSpin과 BSpin은 조이스틱 바로 위에 고정합니다. 그랩 6종은 한 화면에 들어가므로 페이지 버튼이 없습니다. PC에서는 QWERTY 순서로 여섯 칸을 누르고 숫자 키로 페이지를 고릅니다. 기술표의 직접 타기는 해당 기술의 페이지로 연결했습니다. 조작법, 폰트, 긴 이름 줄바꿈과 밝은 배경 위의 대비를 보완했습니다.
- 상단 버튼은 같은 높이로 한 줄을 유지합니다. 짧은 알림은 상단 중앙에 표시하고 확대 시 머리·가슴·핸들·데크에 겹치면 카메라와 배율 영역을 잠시 쓰며 그동안 가려진 입력을 차단합니다. 예약은 가능한 경우 옆 공간으로 이동합니다.
- 63개 경로를 스탠스·선행발·엣지·그립 16개 조합에서 검증했습니다. 직접 타기 288개 조건, 기술 선택과 취소 126건, 스핀 유지와 페이지 전환, 혼합 입력 144,000틱을 통과했습니다. Mac 단독 실행에서 상단 높이와 조작부 288개 조건, 세 캐릭터 준비 자세 기준 알림 1,296개 조합에서 주요 부위 중앙을 덮는 경우가 없었습니다. 모든 비행 프레임을 보증하는 수치는 아닙니다. 웹 빌드가 임시로 동작 파일을 축소하는 동안 원본을 읽는 추가 검사가 실패해 원본 복구 후 재실행해 통과했습니다. 해당 검사는 이후 빌드와 순차 실행합니다.
- 로컬 웹에서 320×568 최대 3.2배, 390×690, 844×390, 1280×720 배치와 페이지 전환을 확인했습니다. 최종 웹 빌드 390×690에서 마네킹으로 Moby Dick 540 예약부터 착지, 힐 3/6에서 토 3/4 유지, 조작법을 확인했고 브라우저 오류가 없었습니다. 실제 휴대폰 터치와 확대 주행 중 가독성은 사용자 피드백 대상입니다. 상용 전환은 별도 요청 시에만 합니다.
- Mac의 `~/Repository/wake-ride-unity/Build/WakeRide-Unity-33-source.zip` SHA256 `1702ee40ec5fec397a8dfe7ecfc3be6e3194b2c3e9abfc06a59004fd093fdfcd`입니다. 유료 모델 원본은 제외했고 Sites에는 웹 빌드만 배포했습니다. `python3 Tools/classify-tricks.py`로 [시범 85개 표의 원본 TSV](/Users/parkjongsun/Repository/codex-personal-context/projects/wake-ride-techniques.md)와 아래 24개 그룹을 다시 생성할 수 있습니다.

### ASJ 웨이크보드 기술 분류 · Unity 33

게임의 동작 정의를 진입 엣지, 그립, 기본 동작으로 묶었습니다. 화면 위치와 난이도는 분류에 쓰지 않습니다. 실사 영상 판정에는 별도 검증이 필요합니다.

- HS는 힐사이드, TS는 토사이드입니다. Switch는 본인 스탠스의 반대발로 진입합니다. 게임에서는 Pete Rose와 Zero가 Switch에서 각각 X-Mobe와 Switch Zero로 바뀝니다.
- FS와 BS는 각각 프론트사이드와 백사이드입니다. 회전 수는 스핀 성분만 나타냅니다. Wrap 진입과 No Pass 착지를 구별합니다. Blind 시범은 착지 이후 손을 바꿉니다.
- 수동 기본은 양쪽 Raley, HS Tantrum·Front Flip·Back Roll, TS Front Roll·TS Back Roll·Scarecrow입니다. Scarecrow는 Front Roll에 FS 180°를 더합니다.
- 점프는 Ollie·One Wake·Wake to Wake로 구분합니다. Nose·Tail·Melon·Method·Indy·Mute는 길게 잡으면 Bone으로 이어질 수 있습니다. 단독 스핀은 180°씩 셉니다. 마지막 입력을 유지하면 FS 홀수·BS 짝수는 한 손, FS 짝수는 No Pass, BS 홀수는 Blind를 선택합니다.

| 엣지 | 그립 | 기본 동작 | 파생 기술과 구별 단서 |
|---|---|---|---|
| HS | Normal | Tantrum | Moby Dick (BS 360°, Pass) · Moby Dick 540 (BS 540°, Pass 또는 Blind) · Moby Dick 720 (BS 720°, Pass ×2) |
| HS | Normal | Tantrum | Whirlybird (BS 360°, Olé) · Whirlybird 540 (BS 540°, Olé) · Whirlybird 720 (BS 720°, Olé) · Whirlydick (BS 720°, Olé → Pass) |
| HS | Normal | Tantrum | Indy Tantrum (Indy) · Indy Tantrum to Blind (Indy, BS 180°, Pass 또는 Blind) · Tantrum to Blind (BS 180°, Pass 또는 Blind) · Tantrum to Fakie (FS 180°) |
| HS | Normal | Front Flip | Slim Chance (FS 360°, Pass) · Front Blind Mobe (BS 360°, Pass) |
| HS | Normal | Back Roll | Roll to Revert (FS 180°) · Back Mobe (FS 360°) · Back Mobe 540 (FS 540°, Pass) |
| HS | Normal | Back Roll | Roll to Blind (BS 180°, Pass 또는 Blind) · KGB (BS 360°) · KGB 540 (BS 540°, Pass 또는 Blind) · Big Mac (BS 360°, Olé) |
| HS | Normal | Back Roll | Double Back Roll · Double Half Cab Roll (Switch, FS 180°) |
| HS | Normal | Raley | Hoochie Glide (Method) · Hoochie to Blind (Method, BS 180°, Pass 또는 Blind) · Blind Judge (BS 180°, Pass 또는 Blind) |
| HS | Normal | Raley | 313 (FS 360°, Pass) · Backside 313 (BS 360°, Pass) · S-Bend (BS 360°, Olé) · S-Mobe (BS 720°, Olé → Pass) |
| TS | Normal | TS Back Roll | TS Roll to Revert (FS 180°) · Pete Rose (FS 360°, Pass) · X-Mobe (Switch, FS 360°, Pass) |
| TS | Normal | TS Back Roll | TS Roll to Blind (BS 180°, Pass 또는 Blind) · Blind Pete (BS 360°, Pass) |
| TS | Normal | Front Roll | Crow Mobe (FS 360°, Pass 또는 No Pass) · Crow Mobe 540 (FS 540°, Pass) · Skeezer (Switch, FS 360°, Pass) · Elephant (FS 180° → BS 180°) |
| TS | Normal | Front Roll | Tootsie Roll (BS 180°, Pass) · Late Tootsie (BS 180°, Late Pass) · Dum Dum (BS 360°, Pass) |
| TS | Normal | Front Roll | Big Worm (FS 540°, Olé) · Big Johnson (FS 720°, Olé) |
| TS | Normal | Raley | Batwing (Indy) |
| TS | Normal | Spin | 009 (FS 900°, Osmosis 540° → Olé 360°) |
| HS | Wrap | Tantrum | Wrapped Moby Dick (BS 360°) |
| HS | Wrap | Front Flip | Remix (FS 360°) |
| HS | Wrap | Back Roll | Blender · Wrapped KGB (BS 360°) · Discombobulator (FS 540°) |
| HS | Wrap | Spin | Wrapped FS 360 (FS 360°) · Wrapped FS 540 (FS 540°) · Wrapped BS 360 (BS 360°) · Mummy Wrapped (팔을 교차하는 진입, FS 360°) |
| HS | Wrap | Spin | Zero (FS 360° → BS 360°) · Switch Zero (FS 360° → BS 360°) · 3 to 1 (FS 360° → BS 180°) |
| TS | Wrap | Front Roll | Wrapped Dum Dum (BS 360°) |
| TS | Wrap | TS Back Roll | Special K (BS 180°) · Slurpee (BS 360°) |
| TS | Wrap | Spin | Wrapped BS 180 (BS 180°) · Wrapped BS 360 (BS 360°) · Cuffed (양손을 등 뒤로, BS 180°) |

경로 63개는 개별 정의 50개와 수동 조합 13개입니다. 시범 85개는 경로 63개, Scarecrow 1개, 양쪽 엣지의 단독 FS 360°·BS 180°·BS 540° 6개와 착지 변형 15개를 포함합니다.

근거는 Unity의 `Assets/WakeRide/Core` 아래 `Ride.Routes.cs`, `Ride.Advanced.cs`, `Ride.Input.cs`, `Ride.OneHand.cs`, `Ride.Flight.cs`, `Lesson08.Data.cs`입니다. 시범에서는 기술명만으로 핸들 교환 시점을 단정할 수 없습니다. 예를 들어 Tantrum to Blind에는 Pass와 Blind 두 시범이 있습니다.

- **Unity 33 기술 계열과 파생**. [시범별 분류표](/Users/parkjongsun/Repository/codex-personal-context/projects/wake-ride-techniques.md)에 기본 동작, 실제 선행발과 스탠스의 관계, 진입 엣지, Wrap 진입, 회전 성분, 핸들 경로와 착지 변형을 구분했습니다. 예를 들어 같은 Tantrum에 BS 360°를 더해도 Moby Dick은 핸들 패스, Whirlybird는 머리 위로 넘기는 동작을 봅니다. 진입 시 미리 감는 Wrap과 패스 없이 착지하는 No Pass는 별도 항목입니다. 손이 가려지면 교환 시점 판정을 보류합니다. 아래 분류는 게임 정의에 근거하며 화면 배치나 점수를 ASJ 분석 기준으로 쓰지 않습니다. 이번에 새로 검증한 실사 자료는 없습니다.

## 2026-12-29 01:56 KST · Unity 34 가로 조향과 두 다이얼, V2만

- [개발 V2](https://wake-ride-v2.parkjongsunfrankie.chatgpt.site/) Sites #100 배포 성공. 버전 appgprj_6b2d26f0cf7481918311bfcdce778b81~appgver_b8df148895c48191aa47acf0e6c08cea, 커밋 b5f922e2bb911f9c52ac2b2db235f7ce672a4eec, 배포 appgdep_6b3294bf90e4819186a5b39cda754faa. 상용 Unity 24와 Three.js, ASJ 앱은 변경하지 않았습니다. Unity 소스는 ~/Repository/wake-ride-unity, 구매 자산을 제외한 재빌드용 로컬 보관본은 Build/WakeRide-Unity-34-source.zip, SHA256 9e199e0f1d547ad46076b3d1e0b171d432a7285a94745a7d04d4cc0d679fe14b입니다.
- B안에 따라 세 시점 모두 좌우 조향, 전면은 좌우 반전, 축소한 점프 위에 그랩 2열 3행, 조이스틱 위에 FSpin과 BSpin을 둡니다. C안 기술 다이얼은 현재 번호를 강조하고 앞뒤 장을 대각선으로 작게 표시합니다. 두 다이얼 모두 탭으로 다음 값, 가로·세로 드래그로 양방향 순환합니다. 중단한 드래그는 취소하며 그립을 바꿔도 각 페이지를 기억합니다.
- 63개 경로와 7개 수동 입력을 6칸씩 고정했습니다. 스탠스·선행발·진입 엣지가 바뀌어도 페이지와 이름을 유지하고 사용할 수 없는 칸은 흐리게 표시하며 입력을 막습니다. Normal 9장, Wrap 3장. Normal 1은 힐 QWE, 양쪽 R Raley, 토 TY 순입니다. 3은 Moby Dick·Whirlybird로 토에서 모두 비활성입니다. 7은 Scarecrow(E)와 Crow Mobe(T)를 함께 두고 1의 Front Roll(Y)에서 FSpin을 더하는 경로도 유지합니다. PC는 1~9로 바로 이동합니다.
- 조작 입력 16조합과 혼합 144,000틱, 직접 타기 288조건, 가로 조향·그립 전환·다중 입력·취소, 화면 배치 288조건과 세 캐릭터 알림 1,296조건을 확인했습니다. Unity 33 대비 Core·Rider·World의 C# 64개 파일은 동일합니다. 로컬 브라우저 320×568, 390×690, 844×390, 1280×720에서 양방향 드래그와 고정 배치, Moby Dick 540 예약, 토 전환, Wrap 복귀를 나눠 확인했습니다. 최종 390×690에서 미리 감은 Wrap 2장을 유지한 채 양방향으로 조향해 HS·TS 표시와 예약할 기술의 일치를 다시 확인했고 브라우저 오류는 없었습니다. 실제 휴대폰 손맛과 가독성은 사용자 피드백 대상입니다. 상용은 요청 시에만 변경합니다.

- **Unity 34 ASJ 관찰 기준**. 조이스틱의 HS·TS 표시는 지금 선택할 기술의 기준입니다. Wrap을 미리 감고 밖으로 나갈 때는 보드의 현재 엣지와 다음 어프로치 엣지가 다를 수 있습니다. ASJ에서는 감기 시작, 방향 전환, 실제 이륙 직전의 엣지와 선행발을 따로 확인합니다. 버튼의 페이지, 노출 순서, 활성 색으로 동작이나 난이도를 추정하지 않습니다. 이번 변경은 조작부에 한정했고 새 실사 영상으로 검증하지 않았습니다.

## 2026-12-29 02:32 KST · Unity 35 고정 6페이지와 메뉴 개편, 개발·상용 동기화

- [개발 V2](https://wake-ride-v2.parkjongsunfrankie.chatgpt.site/) Sites #101 배포 성공. 버전 appgprj_6b2d26f0cf7481918311bfcdce778b81~appgver_8fb2401396c08191a427a56cd0164beb, 커밋 72e942a3ff454eacf2c26bf88973146afee6072f, 배포 appgdep_6b329cd9981c8191b87831cf641c57a1.
- [상용](https://wake-ride.parkjongsunfrankie.chatgpt.site/) Sites #77 배포 성공. 버전 appgprj_6b2cd2df79fc8191b0b1c82b131e18e5~appgver_a68775e7f6a481918658f99aa9e7f95f, 커밋 9f653feb0b61cbb6d87d6cd712e9ca6887137181, 배포 appgdep_6b329d00e4208191a1e20f4c22af4e38.
- 기존 개발 #100(Unity 34)과 상용 #76(Unity 24)에서 각각 1회 배포. 두 사이트의 사용 파일 9개가 일치합니다. 기존 주소·공개 범위와 바로 전 버전의 해시 자산은 유지했습니다. Unity 소스는 ~/Repository/wake-ride-unity에 있고 구매 자산을 제외한 로컬 보관본은 Build/WakeRide-Unity-35-source.zip, SHA256 1874392d4383bb34352a5810258698b04bc7951fbf9910934ff05035dff4adac입니다. Sites에는 게임 배포물만 올렸습니다. 개인 GitHub Three.js v94와 ASJ 앱은 그대로입니다.
- 기술 다이얼은 항상 1~6입니다. Normal/Wrap 전환과 힐·토 변경에도 번호는 유지하고 여섯 칸을 교체합니다. 기술 1은 Normal에서 자주 쓰는 네 동작, 2~6은 관련 파생 우선으로 혼합 배치합니다. 3번은 힐 Moby Dick·Whirlybird, 토 Crow Mobe·Dum Dum입니다. Wrap은 각 장에 힐 2개와 토 1개가 있습니다. 비어 있는 칸은 입력되지 않고 스위치 조건에 안 맞는 기술은 비활성화됩니다. 키와 터치가 같은 표를 사용합니다.
- PC 메뉴 폭은 최대 680입니다. 이어서하기와 캐릭터 선택은 상단 전폭 두 행, 탭은 내 설정·조작법·기술표입니다. 기술표에서 탭 이동 시 필터·쪽을 유지하고 Pass의 두 마무리를 나란히 확인합니다. 완료 표시는 진입 엣지·착지 결과·핸들 처리로 레슨을 구분합니다. 설정 기호는 기존 텍스처의 빈 영역을 사용합니다.
- 분류 63개, 기본 동작 7개, 시범 85개(마무리 변형 15개), 엣지·그립 등 16조합, 직접 타기 288조건, 혼합 입력 144,000틱, 단독 실행과 상단바 배치 288조건을 확인했습니다. Unity 34와 비교해 Core·Rider·World C# 64개는 동일합니다. 로컬 웹 320×568·390×690·844×390·1280×720에서 세 탭, 아이콘과 줄바꿈, 캐릭터별 설정, 탭·드래그, 3번에서 힐·토/Wrap 교체, 기술표의 Wrap 필터·페이지 유지와 Wrapped KGB 시범 → 직접 타기 → Wrap 기술 5, 캐릭터 선택 복귀를 나눠 확인했습니다. 브라우저 콘솔 오류는 관찰되지 않았습니다. 실기기 터치감·가독성은 사용자 피드백으로 확인할 항목입니다. 추가 변경은 피드백을 기다립니다.

- **Unity 35 ASJ 관찰 기준**. 같은 기술명이라도 실제 진입 엣지와 핸들 패스·블라인드·랩 착지 여부를 구분합니다. 조작 페이지와 칸 번호는 화면 배치에만 씁니다. 스위치나 사전 예약으로 표시되는 엣지와 실제 이륙 엣지가 다를 수 있어 영상에서는 이륙 직전 데크와 착수 전후 손의 교환을 따로 확인합니다. 기술 분류와 동작 정의는 유지했으며 새 실사 검증이나 분석 임계값 변경은 없습니다.

## 2026-12-29 02:54 KST · Unity 36 복귀 방향 미리보기와 준비 전 점프, 개발·상용 동기화

- [개발 V2](https://wake-ride-v2.parkjongsunfrankie.chatgpt.site/) Sites #102 배포 성공. 버전 appgprj_6b2d26f0cf7481918311bfcdce778b81~appgver_6604a19fc5948191ac441b327565795a, 커밋 3807d9d32e690495643d96b53f5144660e6644be, 배포 appgdep_6b32a21547b88191964aeb7181d7a35b.
- [상용](https://wake-ride.parkjongsunfrankie.chatgpt.site/) Sites #78 배포 성공. 버전 appgprj_6b2cd2df79fc8191b0b1c82b131e18e5~appgver_d2c56cc7c550819186ae4a7221034003, 커밋 196f89bfa0339463bcddfa7c71546e84c9fb16d3, 배포 appgdep_6b32a24641d081919cf2609f215b63d2.
- 기존 개발 #101과 상용 #77(Unity 35)에서 각각 1회 배포. 활성 파일 9개 동일, 기존 공개 주소와 이전 버전 해시 파일을 유지했습니다. Unity 소스는 ~/Repository/wake-ride-unity, 구매 자산을 제외한 재빌드용 로컬 보관본은 Build/WakeRide-Unity-36-source.zip, SHA256 1fb4d185db46506bc336f8630a1ed916104bbccb58a5de6d9a0ee80d4eab0ca5입니다. 개인 GitHub의 Three.js v94 및 ASJ 앱은 그대로입니다.
- 슬라럼에 나갈 때부터 복귀 방향을 미리 보여 줍니다. 밑줄, 밝은 글자와 PC 키캡은 즉시 입력, 약한 딤은 미리보기, 강한 딤은 스위치 등 조건 미충족입니다. 기술 2~6과 Wrap 조합은 준비 진입 후 입력합니다. 수동 기본 Q/W/E도 실제 방향과 미리보기가 다를 때는 미리보기로 두며 Raley·스핀·그랩은 기존대로입니다. 기술표 직접 타기의 명시적 예약과 취소는 유지합니다.
- 준비 전 JUMP는 실제 이륙 엣지의 Normal 기술 1을 같은 자리에 표시합니다. 기술 다이얼만 가리고 드래그·숫자키도 막습니다. 착지 시 기존 페이지로 돌아옵니다. 짧은 점프에 앞서 직접 준비한 Wrap은 정상 착지 뒤 복원하며 스핀을 계속 누르고 있으면 그 입력이 끝날 때까지 미룹니다. 투웨이크에서 사용한 Wrap은 기존대로 소비합니다. 준비 문구가 사라져도 준비 상태와 복귀 중에 고급 기술을 사용할 수 있습니다.
- 16종 미리보기, 알리·원웨이크 인/아웃 72회, 준비 1틱 전 Wrap 8회, 준비 중 및 안내가 사라진 뒤 투웨이크 16회 검증. 63개 경로·85개 레슨, 직접 타기 288조건, 혼합 144,000틱, 단독 실행에서 숨긴 다이얼과 동시 터치, JUMP 슬라이드, Wrap 복원 확인. Core·Rider·World의 C# 64개는 Unity 35와 동일합니다. 로컬 브라우저에서 390×690 점프 전후 힐·토 교체와 착지, 기술 3의 Crow Mobe, Wrap 유지, 1280×720 숫자키 차단과 844×390 복귀, 320×568 마네킹의 기술 4 → 일시 기본기 → 기술 4 복원 및 조작법을 확인했습니다. 콘솔 오류는 없었습니다. 실기기 조작감과 가독성은 피드백 대상입니다.

- **Unity 36 ASJ 관찰 기준**. 슬라럼을 나갈 때 표시한 복귀 방향은 다음 동작의 예상치입니다. 실제 이륙 엣지는 그 순간의 데크 이동 방향과 선행 발로 별도 확인합니다. 준비 전 알리·원웨이크는 화면에 미리 표시된 복귀 방향과 반대로 이륙할 수 있습니다. 착수 후 다시 감은 Wrap을 공중에서 유지한 그립으로 보지 않습니다. 표시·입력 변경만 적용했고 새 실사 판정 기준이나 실제 영상 검증은 없습니다.

## 2026-12-29 03:52 KST · Unity 37 스위치 배지와 주행 안내 통일, 개발·상용 동기화

- [개발 V2](https://wake-ride-v2.parkjongsunfrankie.chatgpt.site/) Sites #103 배포 성공. 버전 appgprj_6b2d26f0cf7481918311bfcdce778b81~appgver_baafebd9660481919fe810670d16de20, 커밋 73b843599307bf8348be15f4ac8df33e0ba69688, 배포 appgdep_6b32af8d394c8191ac5ad82bd6d042fc.
- [상용](https://wake-ride.parkjongsunfrankie.chatgpt.site/) Sites #79 배포 성공. 버전 appgprj_6b2cd2df79fc8191b0b1c82b131e18e5~appgver_fc31ff5322e8819192691221c6e74f28, 커밋 f6e0332915d00b202254f4925a9d449eb5035d23, 배포 appgdep_6b32afb31cc4819195821ed406cc4713.
- Unity 36 개발 #102, 상용 #78에서 공개 주소·범위를 유지하고 각 1회 배포했습니다. 활성 파일 9개가 동일하고 직전 버전 해시 파일을 유지했습니다. 상용 복구본은 BuildLogs/Look37/rollback-78.tar.gz입니다. 기본 Mac ~/Repository/wake-ride-unity의 구매 원본·변환본 제외 보관본은 Build/WakeRide-Unity-37-source.zip, SHA256 9bd9aaacec699d2c9f51dee3403e432e37da26545aea2caeb44fb7308098b610입니다. GitHub Three.js와 ASJ 앱은 그대로입니다.
- SW 배지는 Normal HS 기술 2 Double Half Cab Roll, TS 기술 3 Skeezer, TS 기술 5 X-Mobe, Wrap HS 기술 4 Switch Zero에만 표시합니다. 비활성·미리보기에도 유지하고 즉시 입력 가능한 PC 키와 나란히 둡니다. 준비 전 기본 기술 오버레이에서는 숨깁니다.
- 주행 토스트는 상단 버튼 아래 같은 기준점에 하나만 표시합니다. 준비, 목표·예약, 착지 결과, 동작·시작 안내, 방향 순으로 우선합니다. BSpin 옆 방향 표시는 제거했고, 웨이크 바깥에서 멈추면 같은 자리에 은은하게 깜박입니다. 전면 시점은 조향과 함께 좌우 반전됩니다. 확대 시 같은 영역을 기준으로 라이더를 피하고 카메라·배율 버튼은 유지합니다.
- 63개 경로와 16가지 표시 조건, 준비 전 점프 72회, 직접 타기 288조합, 144,000틱 혼합 입력, Web 기기 입력 검사 통과. Mac 단독 실행에서 288개 배치와 세 시점 모두 양방향 알림 우선순위를 확인했습니다. 각 모델 720개 화면 표본에서 안내와 선수 영역 겹침 0건. Unity 36과 Core·Rider·World·Opening C# 67개 파일 동일. 기존 ProFace.cs의 CS0649 경고는 남습니다.
- 배포 전 내장 브라우저에서 390×690의 SW·방향 → 준비 위치, 1120×620의 180° 후 R+SW 동시 표시, Skeezer·X-Mobe·Switch Zero 배지와 전면 방향 전환 확인. 브라우저 오류 없음. 휴대폰 실기기 가독성과 조작감은 실제 피드백 대상으로 남깁니다.

- **Unity 37 ASJ 관찰 기준**. 스위치 판정에는 선수의 원래 스탠스와 이륙 직전 실제 선행발을 함께 확인합니다. 직전 180° 착지 뒤 선행발이 바뀌었는지, 다음 어프로치가 힐인지 토인지, Wrap으로 진입했는지를 각각 기록합니다. 카메라 전환으로 화면의 좌우가 바뀔 수 있습니다. SW 배지는 기술의 필요 조건이고 방향 화살표는 조향 안내입니다. 둘 다 실제 선행발이나 엣지의 증거로 쓰지 않습니다. 이번 변경은 게임 표시만 다뤘으며 새 실사 영상 판정이나 ASJ 분석 코드 변경은 없습니다.

## 2026-12-29 08:10 KST · Unity 38 사선 보트 로딩과 캐릭터 선택, 개발·상용 동기화

- [개발 V2](https://wake-ride-v2.parkjongsunfrankie.chatgpt.site/) Sites #104 배포 성공. 버전 appgprj_6b2d26f0cf7481918311bfcdce778b81~appgver_ec808cd7d2f48191b04b4814442df028, 배포 appgdep_6b32ec15e1508191a94d333c92acc5eb, 소스 7db210efe2f4c7c6073c6574f72fb9bead4b056b.
- [상용](https://wake-ride.parkjongsunfrankie.chatgpt.site/) Sites #80 배포 성공. 버전 appgprj_6b2cd2df79fc8191b0b1c82b131e18e5~appgver_c2cce17e7b4c8191a60e0c8538be8c95, 배포 appgdep_6b32ec3e5a348191b624ff1d413f5076, 소스 ba1e1016f844d50f2b80ac307fc323701730d4ab.
- 첫 화면은 배 뒤쪽과 옆선이 함께 보이는 인보트 일러스트로 확정했습니다. ImageGen 가로와 세로 원본 및 프롬프트는 Tools/Artwork/Waterfront38*에 보관합니다. 웹은 방향에 맞는 WebP 한 장만 받습니다. 새 타이틀과 로고는 보류합니다.
- LOADING 글자는 Unity 초기화와 기본 장비 3종, 강과 훈련실, 도크 준비에 걸쳐 차오릅니다. 실제 선택 화면이 그려지면 350ms 사선 전환합니다. 이전 입력은 버립니다. SELECT를 작게 유지하고 확정한 인물만 강조하며 0.30초 동안 107%로 확대 후 복귀합니다. 일시정지에서 재선택하면 로딩을 반복하지 않습니다. 동작 줄이기 환경은 전환과 확대를 생략하고 기존 진입 규칙을 따릅니다.
- Tools/verify-flight.sh와 Mac 실행 검사, WebGL 빌드, device08 통과. 준비 후 시뮬레이션 0틱, 세 선수, 도크 연결, 입력 차단, 재선택과 오류 재시도 검사. Unity 37과 Core·Rider·World 파일이 같습니다. 실제 웹 빌드를 내장 브라우저 390×690, 844×390, 1120×620에서 확인했습니다. 로딩 중 선택 차단, 선택 강조, 남녀 진입, 재선택과 훈련실 직행 확인. 로컬 일부 검사에서만 다운로드를 늦췄습니다. 다음 확인은 iPhone 실기기 첫 진입 체감입니다.
- 두 사이트 웹 파일 11개가 동일합니다. 이전 u37 파일을 유지했고 상용 #79 복구본은 BuildLogs/Look38/rollback-79.tar.gz에 있습니다. Unity 작업 폴더의 Build/WakeRide-Unity-38-source.zip은 유료 자산을 제외한 504개 파일입니다. SHA-256 a7e2134f9c5a5708333f8e8226a1e76acc0ee1c35b20182cb3545084c93e8f61. Sites에는 웹 빌드만 배포했습니다.

- **Unity 38 ASJ 관찰 기준**. 보트 그림과 선택 카드의 확대는 게임 진입 연출입니다. 선수의 이륙이나 견인 시작 시점으로 쓰지 않습니다. 실사 재현 시 영상 속 첫 유효 동작을 기준으로 삼고 로딩 시간, 선택 시점, 카메라 전환은 제외합니다. 새 실사 대조나 ASJ 분석 코드 변경은 없습니다.

## 2026-12-29 08:49 KST · Unity 39 중앙 로딩과 진행률 통합, 개발·상용 동기화

- [개발 V2](https://wake-ride-v2.parkjongsunfrankie.chatgpt.site/) Sites #105 배포 성공. 버전 appgprj_6b2d26f0cf7481918311bfcdce778b81~appgver_dbea244064748191963c261630ee3d68, 배포 appgdep_6b32f534cc34819188386d0d0931381f, 소스 1ac93404510c9c43e390d0d486f9e56587e7ad23.
- [상용](https://wake-ride.parkjongsunfrankie.chatgpt.site/) Sites #81 배포 성공. 버전 appgprj_6b2cd2df79fc8191b0b1c82b131e18e5~appgver_6e8f97bdbc0c8191991cfaf7e9dd64d7, 배포 appgdep_6b32f5610e3c819193c983f93b8f9a97, 소스 bf5b7d801df6ffc8cf93ea1977a99d6f0f50ed48.
- 승인한 A+B 조합을 적용했습니다. 사선 보트 그림을 한 단계 어둡게 하고 중앙 띠에 LOADING과 진행바를 같은 비율로 채웁니다. 숫자 크기는 A안 18에서 43으로 키웠습니다. Unity 초기화 85%, 장면 준비 99%, 첫 선택창이 그려졌을 때 100%입니다. 시안용 반복 타이머는 없습니다.
- WebGL 빌드, verify-flight.sh, device08 통과. 숫자와 접근성 값, 동일 클리핑, 역행 방지, 로딩 입력 차단, 오류 시 재시도 및 재선택을 검사했습니다. 내장 브라우저에서 390×690, 844×390, 1120×620 화면의 로딩과 SELECT 전환, 마네킹 선택과 훈련실 진입을 확인했습니다. 휴대폰 실기기 체감은 미확인입니다.
- 두 사이트의 빌드 파일 11개가 일치합니다. Unity 38과 비교해 게임 C# 변경은 일시정지 버전 표기뿐입니다. u38 파일과 BuildLogs/Look39/rollback-80.tar.gz를 보존했습니다. Build/WakeRide-Unity-39-source.zip은 유료 자산을 제외한 504개 파일이며 SHA-256은 5fbcfc3d4651633a32e13118da2596ed2ca286b258b1293cd0a4077a0feff06c입니다.

- **Unity 39 ASJ 관찰 기준**. 로딩 퍼센트는 웹 준비 단계의 표시입니다. 영상 속 선수의 시간, 기술 완성도나 분석 신뢰도로 사용하지 않습니다. 주행·관절·실사 판정 기준은 그대로이고 새 영상 검증과 ASJ 코드 변경은 없습니다.

## 2026-12-29 09:16 KST · Unity 40 세로 기술 다이얼과 여섯 칸 전환, 0.5배 줌

- [개발 V2](https://wake-ride-v2.parkjongsunfrankie.chatgpt.site/) Sites #106 배포 성공. 버전 appgprj_6b2d26f0cf7481918311bfcdce778b81~appgver_ba6cc32b40f4819196009c3a7f16d8bd, 배포 appgdep_6b32fb2c1efc8191939f736e2da0b4e8, 소스 dda30adfa5ae1398c5424d655e6cb91bce30c0f5.
- [상용](https://wake-ride.parkjongsunfrankie.chatgpt.site/) Sites #82 배포 성공. 버전 appgprj_6b2cd2df79fc8191b0b1c82b131e18e5~appgver_2dfa064470088191919dd6d3c1d79a8b, 배포 appgdep_6b32fb57f80c81919a5724f6ab934c16, 소스 bbaa63eecca2b86ff2cab8e81887047b171cb6bb.
- 기술 다이얼은 조이스틱 옆의 기어봉처럼 기존 너비에 점프 버튼 높이만 맞췄습니다. Normal/Wrap은 보이는 크기를 유지하고 상하 터치 범위를 늘렸습니다. 연속 입력은 마지막 선택을 즉시 반영합니다. 기술 여섯 칸에 전환 효과와 엣지·기술 번호를 잠시 표시합니다. Normal은 민트, Wrap은 살구색입니다. 기존 SW와 스핀·그랩은 독립적입니다.
- 배율 버튼과 키보드는 0.5~3.0배에서 0.5배 간격, 가운데를 누르면 1.0배입니다. 핀치와 휠은 기존 연속 조절을 유지합니다. Unity 39와 소스 비교로 주행·관절·기술 분류가 같은 것을 확인했습니다.
- WebGL과 Mac 단독 빌드, verify-flight, device08, 화면 조합 288건, 터치 영역과 연속 입력·드래그·취소, 기본기 오버레이·착지 복귀, 배율 경계와 확대 후 초기화를 확인했습니다. 내장 브라우저에서 390×690 세로와 844×390 가로 전환을 확인했습니다. 세로에서 연속 탭, 역방향 드래그, Wrap, 1.5·1.0·0.5배, 점프 중 기술 1을 확인했습니다. iPhone 실기기 체감은 미확인입니다.
- 배포물 11개가 일치합니다. u39 파일 및 BuildLogs/Look40/rollback-81.tar.gz 보존. Build/WakeRide-Unity-40-source.zip은 유료 원본과 구매 모델을 제외한 504개 파일이며 SHA-256은 fd88fe2c2af185f4fbb9ec4133888397d5580ea567666d09c4632972fa7f7190입니다.
- 다음 논의는 확대 시 상단 안내의 좌우 이동을 없애고, 준비와 착지 결과의 박스를 제거해 글자만 작게 표시하는 안입니다. 착지 결과는 한 줄을 선호합니다. Unity 40에는 미적용이며 실제 표시는 여전히 라이더를 피해 이동합니다.

- **Unity 40 ASJ 관찰 기준**. 기술 묶음의 HS·TS는 복귀 예정 방향을 미리 보여줄 수 있습니다. Wrap과 페이지 선택도 입력 상태입니다. 실사 엣지나 감기 성공 여부는 데크 궤적과 로프·손의 실제 접점을 확인합니다. 배율 간격은 게임 화면용입니다. 새 동작 판정과 영상 검증, ASJ 코드 변경은 없습니다.

## 2026-12-29 09:32 KST · Unity 42 주행 안내와 시점 공통 배율, 개발·상용 동기화

- [개발 V2](https://wake-ride-v2.parkjongsunfrankie.chatgpt.site/) Sites #108 배포 성공. 버전 appgprj_6b2d26f0cf7481918311bfcdce778b81~appgver_5fdc6b070aec8191bac8c9461902e8e4, 배포 appgdep_6b32ff3619748191af2ebc5f8e707b6d, 소스 fd4045522e7d640997d9438cde02c9189808364c.
- [상용](https://wake-ride.parkjongsunfrankie.chatgpt.site/) Sites #83 배포 성공. 버전 appgprj_6b2cd2df79fc8191b0b1c82b131e18e5~appgver_bcc459af927c8191abf214cf914a2551, 배포 appgdep_6b32ff5b9d6c81919eb5896465a99432, 소스 3b998698f8b2e58b39a27efdccc6504543565ae8.
- Unity 41 안내 변경을 포함합니다. 같은 자세를 다른 각도에서 볼 때 시점별로 배율이 달라지는 문제를 줄이기 위해 기본·전면·측면이 한 배율을 공유합니다. 버튼·키보드의 0.5배 간격, 휠과 핀치의 연속 조절, 새 캐릭터 선택 시 1배, 중앙 또는 0으로 초기화, 시점별 구도와 피사체 보호를 유지합니다.
- 단독 실행 검증에서 카메라 버튼, C 키, 휠, 반 배율 단위와 초기화 후 실제 렌즈·프레임·입력 배율을 비교했습니다. 세 캐릭터 각각 3시점과 9개 배율, 안내 5종, 화면·안전 영역 조합으로 1,620건을 확인했습니다. 안내는 상단 조작부 아래 중앙 고정입니다. 고배율에서 라이더와 일부 겹칠 수 있으며 글자만 표시하는 의도된 동작입니다. 288개 레이아웃에서 조작부 겹침 없음. verify-flight, device08, Mac 단독·WebGL 빌드 통과.
- 최종 웹을 390×690에서 2배로 순환하고 2.5배로 C 키 전환과 1배 복귀, HS·TS·Wrap·기술 2 전환, 준비와 TS ROLL TO REVERT 투웨이크 착지 결과를 확인했습니다. 웹 콘솔 오류 없음. 실제 아이폰은 미확인입니다.
- Unity 40과 비교해 주행 물리, 관절, 기술 판정과 조작 매핑 그대로입니다. 양쪽 현재 빌드 11개 파일이 일치하며 개발은 u41, 상용은 u40 이전 파일을 각각 보존합니다. 상용 롤백은 BuildLogs/Look42/rollback-82.tar.gz. 유료 원본과 구매 모델을 제외한 504개 파일의 Build/WakeRide-Unity-42-source.zip SHA-256 8be18b1589cf84226afc68bbf62ad31e64cf191ade0c1cbd9f8f0e771567b854.
- 다음 피드백은 두 방향 꺾쇠의 가시성입니다. 방향 안내와 준비는 같은 위계입니다. 세 개로 늘리고 준비와 실제 높이·색·외곽선을 맞추며 진행 방향으로 밝아지도록 하는 안을 논의했습니다. Unity 42는 기존 두 개입니다.

## 2026-12-29 09:27 KST · Unity 41 상단 고정 안내와 다이얼 표시, 개발판

- [개발 V2](https://wake-ride-v2.parkjongsunfrankie.chatgpt.site/) Sites #107 배포 성공. 버전 appgprj_6b2d26f0cf7481918311bfcdce778b81~appgver_9921287daf3c81919158f9bfe44df0ae, 배포 appgdep_6b32fe55ca5c8191beb1098a303422cf, 소스 084a433634423e40bd3317887a3cf612848f9315.
- 시점이나 줌에 따라 라이더가 상단 안내 위치에 들어와도 글자가 좌우로 이동하지 않습니다. 상단 조작부 아래에 하나만 표시합니다. 준비는 약 10% 작게 민트색으로 강조하고, 착지 결과와 동작명은 작은 글자와 외곽선만 한 줄로 표시합니다. 긴 착지 세부 정보만 W2W, 1W, Pass, 1H로 줄입니다. 방향 화살표와 페이드에는 동작 줄이기 설정을 반영합니다.
- 6개 슬롯의 얇은 외곽선과 첫 칸 위 HS·TS는 계속 표시하고 Wrap이면 함께 표기합니다. 두 번째 칸 위의 기술 번호와 여섯 칸 강조는 다이얼이나 번호키로 다른 페이지를 직접 선택했을 때만 나타납니다. 힐↔토, 그립, 점프 오버레이와 복귀에 따른 자동 변경은 깜박임을 일으키지 않습니다.
- Mac 단독·웹 빌드, 비행·입력 회귀와 288개 레이아웃 검증. 웹 세로 390×690 훈련실과 가로 844×390 경기장에서 배지 분리, 조향·그립 전환, 배경 없는 방향·준비 안내, 한 손 FS 180°와 투웨이크 TS FRONT ROLL 착지 한 줄을 확인했습니다. 당시 시점별 개별 배율도 확인했고 후속 요청으로 Unity 42에서 통합합니다.
- 상용에는 Unity 41을 따로 배포하지 않고 Unity 42에 포함했습니다. Build/WakeRide-Unity-41-source.zip SHA-256 f4ade972a582a4371c9132750e0a9626f1e4f82a53ad9669b118bdd48977b06f.

- **Unity 42 ASJ 관찰 기준**. 배율은 세 시점이 공유하지만 기본 렌즈와 투영이 서로 다릅니다. 같은 배율의 픽셀 길이만으로 라이더 이동 거리나 관절 각도를 비교하지 않습니다. 영상 분석에는 실제 시점·스케일과 기준점을 별도로 확인합니다. 실사 검증과 ASJ 코드 변경은 없습니다.
- **Unity 41 ASJ 관찰 기준**. 상단 안내 위치와 소멸 시점은 게임 연출입니다. 엣지 배지는 복귀 방향을 먼저 표시할 수 있으므로 프레임에 찍힌 실제 엣지나 동작 타이밍을 판정하는 근거로 쓰지 않습니다. 새 운동역학 기준과 실사 검증은 없습니다.

## 2026-12-29 09:44 KST · Unity 43 슬라럼 방향과 준비 안내, 개발·상용 동기화

- [개발 V2](https://wake-ride-v2.parkjongsunfrankie.chatgpt.site/) Sites #109 배포 성공. 버전 appgprj_6b2d26f0cf7481918311bfcdce778b81~appgver_fc9b7a0d14408191b95f5c39596242b6, 배포 appgdep_6b330219d3008191840bcef3417546a7, 소스 ab753385c30a89b77b15d464ff63492ed76fc44a.
- [상용](https://wake-ride.parkjongsunfrankie.chatgpt.site/) Sites #84 배포 성공. 버전 appgprj_6b2cd2df79fc8191b0b1c82b131e18e5~appgver_0769fae9cd108191a24dd67c22db354d, 배포 appgdep_6b33023fbee081919f6ce56f3531abac, 소스 a24292cbe234e45ee99ff765b487bfe4c2a6a6d9.
- 슬라럼을 끝까지 나가기 전 바깥에서 멈추면 상단 중앙에 민트 꺾쇠 세 개가 나타납니다. 향하는 쪽으로 0.16초 간격으로 밝아집니다. 준비!는 같은 높이·위치에서 처음 0.22초만 최대 11% 커졌다가 고정됩니다. 둘 다 배경 상자 없이 네이비 외곽선과 그림자를 사용합니다. 동작 줄이기에서는 정지 표시입니다. 조향·점프·관절·기술 판정·알림 우선순위는 유지했습니다.
- 웹 사전 점검에서 버튼 배경에 화살표가 겹쳐 보이는 문제를 발견해 텍스처 영역을 분리하고 모든 아이콘 영역의 범위와 겹침 검사를 추가했습니다. 수정본으로 Mac 단독 실행, 288개 레이아웃, 3시점 안내와 동작 줄이기, 63개 기술 경로, 144,000틱 혼합 입력, 웹 빌드 통과. 내장 브라우저에서 390×690 훈련실과 844×390 실제 코스를 조작해 전면 시점 방향 반전, 1.5배 확대, 측면 수면 위 준비 전환 및 버튼 배경을 확인했습니다. 브라우저 콘솔 오류 없음. 실제 아이폰 미검증.
- 두 사이트 현재 빌드 11개 파일 일치. 양쪽 u42 보존. 상용 복원본 BuildLogs/Look43/rollback-83.tar.gz. 유료 모델을 제외한 504개 파일의 Build/WakeRide-Unity-43-source.zip SHA-256 66291fa26912a00ea89ac575046248960086aea8908b8eeb2cdb5ab01b78f45d. 다음은 모바일 실사용 가독성 피드백입니다.

- **Unity 43 ASJ 관찰 기준**. 화살표는 조향을 놓았을 때 더 나갈 수 있음을 알려주고 준비는 게임의 턴 지점을 뜻합니다. 화면상 안내 방향은 전면 시점에서 반전될 수 있습니다. 점멸 속도와 표시 시점을 실제 팝이나 기술 판정 기준으로 쓰지 않습니다. 새 영상 검증과 ASJ 코드 변경은 없습니다.

## 2026-12-29 10:05 KST · Unity 44 슬라럼 안내 시작점, 시점·배율 통합, 그립별 기술 페이지

- [개발 V2](https://wake-ride-v2.parkjongsunfrankie.chatgpt.site/) Sites #110 배포 성공. 버전 appgprj_6b2d26f0cf7481918311bfcdce778b81~appgver_4e7527af333081918d88ba29e2a62e8c, 배포 appgdep_6b33070fa010819194fe9828679155cd, 소스 a1881a33bd9ebb5b9047dbd9ec15e743e7e3b368.
- [상용](https://wake-ride.parkjongsunfrankie.chatgpt.site/) Sites #85 배포 성공. 버전 appgprj_6b2cd2df79fc8191b0b1c82b131e18e5~appgver_a71a2b7f30588191a6c2c32c7271506f, 배포 appgdep_6b3307326be08191b88416b05cb2c192, 소스 cad4d43e69afbcd2b59601b5f10d339bfd8e6828.
- 슬라럼 진입 경계(기존 물리 엔진의 웨이크 정점 바깥 0.65m)부터 ‘준비!’ 직전까지 주행 중·중립·관성·손을 놓은 상태에도 민트 화살표를 표시합니다. 반대 조향·점프·자동 복귀 시에는 즉시 종료합니다. 이전 착지 결과보다 새 방향이 우선하며 예약에 다른 진입이나 스위치가 필요할 때는 예약 안내가 우선입니다. 시점·배율은 한 배경 안에 구분선을 두되 각 터치 영역은 독립적입니다.
- 기술 정렬 원칙은 계열과 파생 관계가 먼저입니다. 슬롯을 채우려고 연관 기술을 나누거나 난도·점수순으로 정렬하지 않습니다. 각 그립의 페이지 수는 해당 배치표 길이로 정하고 힐·토가 바뀌면 위치를 유지합니다. 현재 Normal 6장, Wrap 2장. 마지막으로 보던 페이지를 그립별로 주행 중 따로 기억합니다. 새로고침 시 초기화합니다. Wrap 1은 스핀·되감기, 2는 롤·플립 중심과 Mummy Wrapped입니다. 힐 6칸씩, 토 3칸씩, SW 조건과 예약·해제 및 짧은 점프 복원 유지.
- Unity 43과 비교해 물리·관절·입력 판정 코드 동일. 기술 63경로·시범 85개 대응, 288개 직접 타기 조합, 144,000틱 혼합 입력, 짧은 점프·Wrap 복원·취소·터치와 키보드, 288개 상단 배치·버튼 경계, 양쪽 3시점 방향, Mac 단독과 WebGL 빌드 통과. 내장 브라우저 390×690 마네킹과 844×390 여성 선수에서 Normal 6↔Wrap 2 복원, 힐·토 전환, 줌·시점 및 복귀·점프·준비 안내 확인. 콘솔 오류 없음. 실물 아이폰은 미확인.
- 양쪽 현재 파일 11개 일치, 이전 u43 보존. 상용 복원본 BuildLogs/Look44/rollback-84.tar.gz. 구매 모델을 제외한 504개 파일의 Build/WakeRide-Unity-44-source.zip SHA-256 5d2c4b56642c85a8f759507eef1e9a400fae2f8c388e6fc7ecdb12eb33f5f264. 다음은 실사용 피드백입니다.

- **Unity 44 ASJ 관찰 기준**. 웨이크 바깥 진출, 중립 후 관성, 내측 복귀와 턴을 구분합니다. 화면의 꺾쇠는 직전 조향 의도와 게임 경계에 따른 안내이며 실제 이동 속도나 팝 준비 판정 근거로 사용하지 않습니다. 그립·엣지·스탠스와 기술 계열 및 파생 관계는 UI 페이지·슬롯과 분리합니다. 새 실사 영상 검증이나 ASJ 코드 변경은 없습니다.

## 2026-12-29 10:25 KST · Unity 45 Wrap 진입 방향 기억과 그립 전환, 개발·상용 동기화

- [개발 V2](https://wake-ride-v2.parkjongsunfrankie.chatgpt.site/) Sites #111 배포 성공. 버전 appgprj_6b2d26f0cf7481918311bfcdce778b81~appgver_5ded7cb7f92c8191899235fcbe242d27, 배포 appgdep_6b330bb2d318819196d280dea1fda4c6, 소스 9af72928595f0cb9a45a682d4b9e0ea604e819eb.
- [상용](https://wake-ride.parkjongsunfrankie.chatgpt.site/) Sites #86 배포 성공. 버전 appgprj_6b2cd2df79fc8191b0b1c82b131e18e5~appgver_b32ec1f16a6c81919886794a1b120c2f, 배포 appgdep_6b330bdc50388191a049ed8304f06a81, 소스 603ba2bcc04fb1313c76d5d51afc6a24e0ff88d1.
- Normal 6장·Wrap 2장과 독립 페이지 기억, 엣지별 기술 배치, 기술 없이 감고 자유롭게 주행하는 방식은 유지합니다. Wrap을 처음 켜면 BS로 감습니다. 현재 주행에서 실제 랩 기술 이륙 때 사용한 방향을 기억하고 다음 Wrap에 재사용합니다. 예약 취소와 짧은 점프는 새 방향을 저장하지 않습니다. Zero·3 to 1·Switch Zero의 공중 되감기와 진입은 구분합니다. 캐릭터·스탠스를 바꿔 새로 시작하거나 새로고침하면 초기화됩니다.
- 엣지 옆에 Wrap FS 또는 Wrap BS를 표시합니다. 같은 그립의 기술은 다시 감지 않습니다. 반대로 감아야 하면 기술 위에 민트색 FS 또는 BS, 방향이 같고 손잡이만 달라질 때는 Grip, 스위치 조건에는 SW 표시를 유지합니다. 필요할 때 몸 앞에서 풀고 다시 잡으며 전환 중 보조 손잡이와 손목의 이동을 맞췄습니다. 늦게 선택해도 기존에 입력을 받던 범위에서 립까지 남은 거리로 손동작을 조절합니다.
- 18개 랩 경로와 양 스탠스, 수동 연타·재선택·예약 취소와 복귀 검증. 마지막 허용 시점에 입력한 648개 조합(18종, 스탠스 2종, 자동·직접 복귀, 캐릭터 3종, 시점 3종)에서 이륙 때 덜 감긴 경우 324→0, 이륙 한 틱의 양 손목 중 최대 이동 25.6→1.3cm, 수면 구간 최대 27.0→18.4cm. Unity 44와 비교한 119,556틱의 위치, 수평·수직 속도, 스핀·플립·롤, 비행 시간과 로프 장력은 바이트 단위로 일치했습니다. 기술 63경로·시범 85개, 혼합 144,000틱, 288개 배치, Mac 단독과 WebGL 빌드 통과. 내장 브라우저에서 390×690 및 1120×620 마네킹 주행, FS→BS 재진입, 표시와 그립 전환을 확인했고 콘솔 오류 없음. 실물 아이폰은 미확인입니다.
- 두 사이트 현행 파일 11개 일치. u44 보존. 상용 복원본 BuildLogs/Look45/rollback-85.tar.gz. 구매 모델 제외 506개 파일의 Build/WakeRide-Unity-45-source.zip SHA-256 bf1c8197a509e31253492d5b01c000870457f947f863ddafc14f48f746d4fac7. 다음은 실사용 피드백입니다.

- **Unity 45 ASJ 관찰 기준**. HS·TS 진입 엣지와 FS·BS 첫 회전은 별도 축입니다. 앞발, 주손과 보조 손잡이의 위치, 몸 앞에서 푸는 과정, 등 뒤 양손 Cuffed 및 교차하는 Mummy, 사전 감기와 이륙 후 되감기를 구분해 기록합니다. 진입과 마지막 회전은 다를 수 있으며 감고 주행하는 것만으로 특정 기술을 단정하지 않습니다. 게임의 기본 방향, 기억 규칙, 타이밍과 합성 손목 이동량은 실사 판정 기준으로 쓰지 않습니다. 새 실사 검증 및 ASJ 앱 코드 변경은 없습니다.

## 2026-12-29 10:48 KST · Unity 46 그립 3단과 다이얼 유지, 개발·상용 동기화

- [개발 V2](https://wake-ride-v2.parkjongsunfrankie.chatgpt.site/) Sites #112 배포 성공. 버전 appgprj_6b2d26f0cf7481918311bfcdce778b81~appgver_1553a3c2f804819197712d9063a888f5, 배포 appgdep_6b33111295b48191b4b93119331c1c26, 소스 1d14b0ab7e0d35b9a05955da86ea7727152fea70.
- [상용](https://wake-ride.parkjongsunfrankie.chatgpt.site/) Sites #87 배포 성공. 버전 appgprj_6b2cd2df79fc8191b0b1c82b131e18e5~appgver_6fa7c5b64c6081918b91452b678d562f, 배포 appgdep_6b33114146ec81918c326d7c9dc1dfbc, 소스 4b0a03bab4fd3be6a235dae1b3cf4f4f47c98617.
- 두 다이얼은 점프와 높이를 맞추고 너비는 유지합니다. 그립은 Normal → Wrap FS → Wrap BS 순으로 탭 또는 Z, 양방향 드래그, X로 Normal입니다. 기술 없이도 지정한 방향으로 감아서 주행합니다. Normal 6쪽과 Wrap 2쪽은 별도로 기억하고 두 Wrap 방향은 같은 페이지를 공유합니다. 다이얼은 엣지와 스탠스 전환, 기술, 착지와 낙수에도 유지하며 캐릭터 재선택 또는 새로고침 시 초기화합니다.
- TrickBank에서 선택값과 실제 주행 그립, 임시 기술칸을 분리했습니다. 다른 방향 또는 손잡이인 기술은 기존 중립 전환을 거치며 FS·BS·Grip과 SW 배지를 유지합니다. 한 손·블라인드와 착지 회복이 끝나야 원래 그립으로 자동 복귀합니다. 준비 전 짧은 점프는 Normal 1로, 기술표의 직접 타기는 해당 기술칸으로 임시 전환합니다. 궤적·경사·회전 계산은 그대로입니다.
- Mac 단독 및 WebGL 빌드, 288개 배치, 18개 Wrap × 양 스탠스 × 두 방향의 진입·복귀 72건, 짧은 점프의 한 손·블라인드 유지와 해제 4건, 낙수 복구 2건, 혼합 144,000틱 통과. 기술 63경로와 시범 85개 대응 검증. 로컬 내장 브라우저 390×690에서 Wrap FS 기술 2 → Wrapped KGB 동안 BS → 착지 후 FS, BS 전환과 Normal 6 복원, 짧은 점프 임시 슬롯 및 복귀 확인. 320×568에서 두 줄 그립 표시 확인. 실제 휴대폰 조작감은 사용자 피드백 대기.
- 양쪽 현재 빌드 11개 파일 일치. 양쪽 u45 보존. 상용 복원본 BuildLogs/Look46/rollback-86.tar.gz. 구매 모델 원본 제외 Build/WakeRide-Unity-46-source.zip SHA-256 ab031da9db1ac054ac24dd5bc641925842ca5c16812de988f1eda5d956fb3c43.

- **Unity 46 ASJ 관찰 기준**. 다이얼 설정과 실제 핸들 상태를 분리합니다. 주행 중 미리 감은 방향, 기술 진입 직전의 풀기와 재감기, 첫 회전, 착지 후 한 손·블라인드 유지, 양손 회복과 재진입을 각기 구분합니다. 반대 방향으로 전환되거나 착지 후 이전 방향으로 돌아와도 같은 기술의 추가 회전으로 세지 않습니다. 게임의 자동 복귀 시점은 실제 자세 판정 기준에서 제외합니다. 새 실사 검증과 ASJ 코드 변경은 없습니다.

## 2026-12-29 11:12 KST · Unity 47 사전 Wrap 유지와 수동 스핀, 개발·상용 동기화

- [개발 V2](https://wake-ride-v2.parkjongsunfrankie.chatgpt.site/) Sites #113 배포 성공. 버전 appgprj_6b2d26f0cf7481918311bfcdce778b81~appgver_447d5612c0c48191ada8abeefa4a506e, 배포 appgdep_6b3316a4ab608191bfa5b1dec3a1330a, 소스 caea87199e267c02419239119bad6baa9a673bf8.
- [상용](https://wake-ride.parkjongsunfrankie.chatgpt.site/) Sites #88 배포 성공. 버전 appgprj_6b2cd2df79fc8191b0b1c82b131e18e5~appgver_787c511139248191a40f7e16ca6381c7, 배포 appgdep_6b3316d2aecc8191950e5d3c6bed06eb, 소스 fa3acfe069198a7f80d147dd86132d0fa510ba05.
- 다이얼 순서는 Normal → Wrap BS → Wrap FS입니다. 기존 Normal 여섯 페이지와 두 방향이 공유하는 Wrap 두 페이지, 마지막 페이지와 감기 선택 유지 규칙은 그대로입니다. Wrap 18개 기술칸의 첫 회전 방향을 항상 표시하고 같은 방향은 골드 배지와 가는 테두리, 반대는 회색 배지입니다. 반대 방향 선택은 그대로 가능하고 별도 Grip·SW 조건을 함께 표시합니다. 순서는 실제 사용 빈도를 판정한 것이 아닙니다.
- JUMP 단독 시 감은 상태를 알리·원웨이크·투웨이크와 착지 후까지 유지합니다. 짧은 점프는 다이얼이 그대로인 채 임시 기본 기술만 표시합니다. 이륙 뒤 수동 BSpin 한 번(TS Wrap BS 180), FSpin 두 번(HS Wrap FS 360) 입력으로 직접 풀며 기술 슬롯·자동 예약 없이 실제 입력 수와 회전으로 착지를 판정합니다. 감은 방향을 바꾸는 기술과 한 손·블라인드 후 복귀는 기존 규칙을 유지합니다.
- 독립 실행과 WebGL 빌드, 288개 배치, Wrap 18개 × 양 방향 × 양 스탠스 72건, 순수 점프 16건의 동일 궤적·그립 유지, 이륙 후 0.25초/약 0.42초 지연 수동 스핀 8건, 세 캐릭터와 세 시점의 실시간 관절 72건 통과. 수동 해제 시 손목 이동 완화 후 120Hz 한 틱당 공중 최대 0.100m. 63개 기술·85개 시범 대응과 혼합 144,000틱 통과. 로컬 내장 브라우저 390×690에서 다이얼과 스핀 입력, 짧은 점프 중 랩 유지와 착지 후 기술 복원을 확인했습니다. PC 크기에서 방향·조건 배지와 단축키 표시도 확인했습니다. 실제 휴대폰은 사용자 피드백 대기.
- 개발·상용 활성 빌드 11개 파일 일치. 양쪽 u46 보존. 상용 복원본 BuildLogs/Look47/rollback-87.tar.gz. 유료 모델 원본 제외 Build/WakeRide-Unity-47-source.zip SHA-256 63bba6c75e48180bb39998bdb3a90a659e55b136aa2e22df0a70770e0eb9a8a1.

- **Unity 47 ASJ 관찰 기준**. 사전 Wrap 그립과 실제 풀림 시점은 팝과 독립적입니다. 이륙 직후부터 공중 유지, 보조 손잡이 해제, 첫 회전과 착지 후 연속 유지 또는 다시 감기를 분리합니다. TS Wrapped BS 180은 자동으로 Blind 착지로 분류하지 않습니다. HS Wrapped FS 360도 손잡이 패스 여부와 총 회전량을 따로 확인합니다. 배지와 게임의 입력 지연, 보간 수치는 실사 판정 기준에서 제외합니다. 새 실사 검증이나 ASJ 코드 변경은 없습니다.

## 2026-12-29 11:40 KST · Unity 48 랩 전환과 개발·상용 브레이크포인트

- [개발 V2](https://wake-ride-v2.parkjongsunfrankie.chatgpt.site/) Sites #114 배포 성공. 버전 appgprj_6b2d26f0cf7481918311bfcdce778b81~appgver_e8253eb154f48191924fd5b4687d5f4d, 배포 appgdep_6b331d5f984c819189f94aeed0f394ae, 소스 27be2a61f9dc553481946c14486b59961771cd9f.
- [상용](https://wake-ride.parkjongsunfrankie.chatgpt.site/) Sites #89 배포 성공. 버전 appgprj_6b2cd2df79fc8191b0b1c82b131e18e5~appgver_6c348ff6a088819180aa4a21027e2039, 배포 appgdep_6b331d96c39881919a30cc5c6ea224b4, 소스 2610285850dd0d83b46fe8a99dd1f7785df9efe3.
- JUMP 후 같은 방향은 기존 그립에서 풀며 회전합니다. 반대 입력은 조작과 목표 회전량을 보존하고 몸 앞에서 먼저 푼 다음 일반 스핀으로 처리합니다. 공중에서 다시 감지 않습니다. 착지 후 충격 흡수와 한 손·블라인드 유지가 끝나면 다이얼의 선택 방향으로 복귀합니다. 수면에서 미리 고르는 기술은 기존과 같이 필요할 때 그립을 바꿉니다.
- 랩 18개에서 장력·진입 그립·첫 회전·되감기·착지에 맞춰 주 핸들과 보조 그립 경로를 조정했습니다. 수평 회전이 없는 Blender는 Wrap 공통 표기로 전환했습니다. 일반 Wrapped 180·360 기술 슬롯 이륙 후에도 자유손 그랩을 받습니다. 한 손으로 동시에 두 곳을 잡는 입력은 제외합니다.
- 검증. 일반/반대 공중 스핀 432, 이륙 직전 64, 스핀 전후 그랩 24. 별도 그랩 입력 96개 중 자유손 56건과 비허용 40건 모두 기준 궤적과 일치. 실시간 자세 756개, 자동 랩 36개, 늦은 진입 648개, 전체 기본 10·수동 56·복합 164·시연 170개, Mac 3인과 WebGL 빌드 통과. 로컬 320×568 마네킹으로 BS/FS 배지와 Blender, FS 그립에서 BSpin 후 BS 180 Handle Pass와 BS 그립 BSpin 후 Wrapped BS 180, 다이얼 복귀를 확인했습니다. 실제 휴대폰·실사 대조는 별도입니다.
- Unity 작업 원본은 로컬 wake-ride-unity, 복구용 Build/WakeRide-Unity-48-source.zip SHA-256 3742408132386b0fd1ac66be0eef0554de9606e26dbe103915aad70243c1d28c. 양쪽 활성 파일 11개 바이트 일치, U47 해시 보존, Look48/rollback-88.tar.gz. 유료 원본·회사 코드·ASJ 앱 미배포. 다음은 이 지점 기준 전 기술 외부자료 대조이며 새 수정·배포는 별도 요청 범위입니다.

- **Unity 48 ASJ 관찰 기준**. 사전 랩과 공중 핸들패스 생략·착지 후 랩을 구분합니다. [Danny Harf](https://www.wakeboardingmag.com/how-to-wrapping-up/)와 [Jeff House](https://alliancewake.com/wake/come-correct-wrapped-mute-backside-180-w-jeff-house/) 참고. 실제 리드발·엣지·견인 방향, 낮은 장력에서 감기, 보조 그립이 풀리는 순간, 주 핸들 지지손, 첫 회전과 되감기, 자유손의 데크 접촉, 착지 뒤 재그립을 따로 기록합니다. 손이 가려지면 미확인입니다. 역방향은 게임에서 풀고 일반 회전하는 허용 규칙이며 실사에서 불가능하다고 판정하지 않습니다. Blender의 양 방향 허용, 회전 보간 시간, 손별 허용 조합, 자동 재감기도 게임용입니다. [3 to 1](https://www.wakeboard.com/tricks/wkb46-3-to-1)과 [Zero](https://www.wakeboard.com/tricks/wkb47-3-to-3-or-zero)는 순회전량만으로 분류하지 않습니다. 실제 선수 영상의 프레임별 검증 전입니다.

## 2026-12-29 11:58 KST · Unity 48 배포 후 동작 전수 검토

- [자료와 구현 대조표](/Users/parkjongsun/Repository/codex-personal-context/projects/wake-ride-unity-48-audit.md) · [85개 기술표 양 스탠스 측정](/Users/parkjongsun/Repository/codex-personal-context/projects/wake-ride-unity-48-checks.md). 개발 #114·상용 #89 공통 배포 지점 `96943e9` 유지. 검토 후 게임 수정·추가 배포 없음.
- 도크와 슬라럼, 알리·원웨이크 양방향·투웨이크 HS/TS, 기본과 복합, 그랩 6종과 본, 양방향 스핀, 착지와 사전 랩 18종을 대조했습니다. 시연과 수동 170쌍의 결과명·리드발·종료 그립·착지 손이 일치했습니다. 1,552개 입력 검사는 별도입니다. 게임 손목과 데크·바의 접점 계산이며 선수 영상 프레임별 대조나 실제 휴대폰 검증은 하지 않았습니다.
- 다음 수정 후보는 3 to 1의 Blind 상태와 반대되는 착지 손, S-Mobe 후반 회전 방향, S-Bend 계열 양손, 기본 그랩 조기 해제입니다. 힐 기본 점프의 핸들 거리, Method·TS Mute Bone의 구분, Hoochie·Pete Rose·Big Johnson은 실사와 변형을 더 대조합니다. 사용자 요청 전까지 현 배포를 유지합니다.
- ASJ에서는 주발·리드발·진입 엣지·회전 방향·되감기·보조 그립·패스·착지 손·재그립 시점을 독립 관찰합니다. 009의 같은 손 재포착과 착지 전 최종 패스 생략을 구분합니다. 가림은 미확인, 게임 판정값과 거리·시간은 실사 정답에서 제외합니다. 로컬 검증 자료는 `wake-ride-unity/BuildLogs/Look48/Probe`에 있습니다.


## 2026-12-29 13:31 KST · Unity 49 전수 검토 반영과 개발·상용 브레이크포인트

- [개발 V2](https://wake-ride-v2.parkjongsunfrankie.chatgpt.site/) Sites #115 배포 성공. 버전 appgprj_6b2d26f0cf7481918311bfcdce778b81~appgver_793e7e2408b881919c8546ee3354dc6e, 배포 appgdep_6b3337430e308191a471a1676db6d85c, 소스 7c9d7f085020e52e157fd10200718dc1d028c6d9.
- [상용](https://wake-ride.parkjongsunfrankie.chatgpt.site/) Sites #90 배포 성공. 버전 appgprj_6b2cd2df79fc8191b0b1c82b131e18e5~appgver_8453a69fac70819180be59bcd2f6c5b2, 배포 appgdep_6b33376d85cc8191b1862d163a8e704e, 소스 68b61e9216b23494e1c75a29db0244609ea82cc3.
- [선수 영상·사진 대조와 122개 자세 표본](wake-ride-unity-49-review.md). 사용자가 요청한 전수 검토는 명칭과 회전 수 외에 자세가 실제 선수와 어떻게 다른지 그려 볼 수 있도록 한다. 배트윙은 노즈가 아래, 테일과 그랩 쪽 어깨가 위로 열리고 앞손은 앞골반 쪽으로 당긴다. HS 점프와 백롤의 바, 짧은 그랩, Method·Nose·TS Mute Bone의 데크와 팔다리를 보정했다.
- 3 to 1의 되감기와 Blind 손 유지, S-Bend·S-Mobe의 양손, S-Mobe 후반 FS 회전, Hoochie 선행 그랩, Pete Rose·X-Mobe의 Melon과 후반 패스, Late Tootsie·Big Johnson 교환, Switch Crow의 Skeezer 착지명을 반영했다. 스위치 TS의 오래된 예상 이름을 수정하고 양 스탠스 수동 착지 및 전체 Mac 검증을 다시 통과했다.
- 시범 170개·수동 126개 총 216,654틱의 위치·속도·장력·비행 시간·착지 시점과 발 일치. 38회는 의도한 손·회전 등 상태가 달라졌다. 별도 스위치 Crow는 이름만 변경. 144,000틱 혼합 입력, 메시·독립 실행·WebGL 빌드 통과. 320×568의 로컬 브라우저에서 3 to 1 입력과 스위치, 마네킹 전면 Batwing과 S-Mobe, X-Mobe, 남성 기본 시점 Pete Rose를 확인했다. 휴대폰 실기기와 모든 기술의 실사 동기 대조는 미확인이다.
- Unity 원본은 로컬 wake-ride-unity, 복구용 Build/WakeRide-Unity-49-source.zip SHA-256 818c4e0800929a080a02d169bbc4acf1ced8360a2b296f3c1253defa4ffd7a7b. 양쪽 활성 11개 파일 바이트 일치, U48 해시와 BuildLogs/Look49/rollback-89.tar.gz 보존. 개인 로컬 비교 도구 BuildLogs/Look49/poses.html은 외부 자료 링크와 일곱 구간 양 버전 골격을 포함한다. 구매 원본, 회사, ASJ 앱은 배포에서 제외했다. 이후 실사용 피드백을 기준으로 이어간다.

- **Unity 49 ASJ 관찰 기준**. [선수 영상과 게임 비교](wake-ride-unity-49-review.md). 촬영 방향과 진입 리드발을 먼저 확인하고, 노즈와 테일 높이·바닥 노출, 그랩 쪽 어깨와 흉곽, 두 무릎 굴곡, 주 핸들·그랩 손, 패스·되감기·착지 후 회수 순서를 분리한다. 배트윙의 높은 테일, Pete의 Melon, S-Mobe의 BS→FS는 참고 변형이다. 게임의 고정각과 시각, 가려진 접점을 실사 정답으로 쓰지 않는다.

- **2026-12-29 · Unity 49 후속 실사 조사**. [선수별 관찰과 자세 변형](/Users/parkjongsun/Repository/codex-personal-context/projects/wake-ride-athlete-styles.md) · [영상·사진 58건](/Users/parkjongsun/Repository/codex-personal-context/projects/wake-ride-athlete-data.md#선수-관찰) · [122개 게임 표본 색인](/Users/parkjongsun/Repository/codex-personal-context/projects/wake-ride-athlete-data.md#게임-표본). 국내 자료는 윤상현 선수의 최근 보트 영상부터 본다. S-Bend의 점프 정점과 최대 역위는 다르고 무릎 회수 순서와 견인 팔 당김이 비교 대상이다. 계열 → 기술 → 스타일을 구분하고 실제 착지 그립과 선행 조건은 유지한다. 스타일 순환은 설계 후보이며 게임·앱 수정과 배포는 없었다.
- **선수 실명과 권리 확인**. 선수명은 비공개 조사 기록에서 출처를 구분하는 데만 사용하고 게임과 홍보에서는 일반 기술명과 자세 특징으로 표현합니다. 선수 실명 표시 의무나 별도 허락이 필요할 수 있는 사용(식별 가능한 개인별 표현, 원본 영상·사진 활용 등)은 구현·공개 전에 당사자와 영상 권리자별 확인 사항을 사용자에게 먼저 알려 공식 절차를 검토할 수 있도록 합니다. [저작권법 제66조](https://www.law.go.kr/lsLawLinkInfo.do?chrClsCd=010202&lsJoLnkSeq=900604920) · [부정경쟁방지법 제2조](https://www.law.go.kr/LSW/lsLinkCommonInfo.do?lsJoLnkSeq=1029854381)

## 2026-12-29 14:48 KST · 개발판 v0.0.3.50과 상용 v0.0.3.49

- [개발 V2](https://wake-ride-v2.parkjongsunfrankie.chatgpt.site) Sites #116 배포 성공. 버전 appgprj_6b2d26f0cf7481918311bfcdce778b81~appgver_b751b35431a08191bb2ef4e699450567, 배포 appgdep_6b33494d17cc8191894949446386e8e4, 소스 bc99abdf3083e80319c98f7f77d2c0072a5d0120. 접근 정책 revision 3, 소유자 1명만 허용. 로그인 없는 HTML 및 새 WASM, 데이터 요청 모두 401. 타 기기 로그인은 직접 시험하지 않았다.
- [상용](https://wake-ride.parkjongsunfrankie.chatgpt.site) Sites #91 배포 성공. 버전 appgprj_6b2cd2df79fc8191b0b1c82b131e18e5~appgver_d35ebcfae7288191bac6b48e9e43a6e9, 배포 appgdep_6b3348d7fa708191946613204d22149f, 소스 e960ba6ac695397057a8c936bd70ca539f03386b. #90과 공개 범위·게임·실행 파일 동일. HTML 제목과 메뉴의 버전 문자열만 교체하고 데이터 파일의 해시 이름을 갱신했다. 압축 해제 후 문구를 원복해 원본과 일치함을 확인했다. 기존 데이터도 유지했다.
- 개발판만 S-Bend 수정, 계열 → 기술 ID → 자세 순환을 적용했다. Core/PoseStyles.cs, Ride.Styles.cs, Lesson08, LiveMotion과 Rider/FlightStyles07.cs, SGlide07.cs, GlideStyles07.cs, Play/Session.cs, Menu.cs, 웹 템플릿을 사용한다. 수동·시범·연습의 실제 시작을 세고 취소·미리보기·탐색은 순서를 소비하지 않는다. 기술표 85행 중 72행에 2~3종, 13행은 단일 유지. 조사한 선수의 실명과 원본은 배포물에 추가하지 않았다. 구분 가능한 34개 출처명으로 빌드 문자열을 검사했다.
- v0.0.3.49와 시범 170회 및 수동 512회 총 366,124틱에서 물리·착지 결과 차이 0. Validation/Styles50 상태 검사 51,196건, 1,020회·169,992프레임에서 프리셋 차이 확인, 다리 길이 및 핸들 접점 오차 증가 없음. 테스트와 웹 빌드를 동시에 실행하면 축소 자산을 읽어 실패할 수 있다. 원본 복구 후 차례로 실행해 전체 검사와 혼합 입력 144,000틱 통과. 로컬 웹 상용 메뉴와 개발판 320×568, 390×690, 844×390, 1120×620의 DEV 표시 및 S-Bend 시범 정점·착지 확인. 실제 폰, 모든 자세의 실사 동기 대조는 미확인.
- ASJ 실사·게임 관찰표 6행의 잘못된 열을 분리했다. 기존 Hoochie to Blind 손 전환 구간의 순간 팔꿈치 이동은 별도 확인 대상이다. 다음에는 실제 기기와 동일 시점으로 S-Bend 반복, Batwing 해제, Blind Judge 팔 회수, 더블 롤 중간 자세를 비교한다. 개발 동작은 상용 승인 전까지 유지한다.
- 개인 Mac ~/Repository/wake-ride-unity/Build/WakeRide-Unity-50-source.zip SHA-256 904663429b769432646a7d2ac6c44ade34e4e4b83b9904e72b5b9966e14530f3, 구매한 캐릭터 원본과 변환본 제외. BuildLogs/Look50/rollback-public-90.tar.gz와 기존 49 소스 보존. Sites에는 정적 웹 빌드만 올렸고 별도 GitHub Three.js, ASJ 앱 및 회사 작업은 변경하지 않았다. 이번에는 웹 빌드만 갱신했다.

- **v0.0.3.50 · 같은 기술 안의 자세 차이**. [실사와 게임 적용 범위](/Users/parkjongsun/Repository/codex-personal-context/projects/wake-ride-athlete-styles.md#개발판-v00350에서-달라진-점)를 참고한다. S-Bend는 점프 높이의 정점과 역위 최대 시점, 견인 팔이 접히는 시점, 골반 위 데크의 위치와 좌우 무릎 회수 순서를 따로 본다. 신전 지속 시간과 흉곽 열림은 같은 기술 안의 차이일 수 있다. 랩 방향, 패스 유무, 착수 그립, 스위치 진입은 기술이나 결과를 바꿀 수 있어 분리한다. 보이지 않는 손이나 관절은 미확인으로 두며 게임 프리셋 순서와 수치를 실제 영상의 정답으로 사용하지 않는다. 상용 v0.0.3.49 표기 변경은 추가 분석 단서가 없다.

## 2026-12-29 14:55 KST · HS Nose Bone 관통 조사

- 사용자가 원인과 수정안만 요청했다. 게임 소스·빌드·배포 변경 없음. 개인 Mac의 BuildLogs/Nose51에 계측 자료만 보관했다.
- v0.0.3.49와 v0.0.3.50의 두 스탠스, 3종 모델, 보트·측면, 6그랩 탭·홀드의 투웨이크 46,368개 틱 표본 출력이 일치했다. HS Nose Bone 정점 전후 노즈 쪽 팔꿈치가 얼굴 안쪽으로 접히며 하박 중심선에서 추정 머리 중심까지 최소 0.84cm였다. 일반 HS Nose와 TS Nose Bone은 24cm 이상. 게임 관절 기준이며 실사 판단용 수치가 아니다.
- 원인은 데크 축을 따르는 팔꿈치 접힘 방향과 얼굴 회피 제약 누락이다. 승인 후 어깨·손 고정, 상체 기준 바깥과 아래로 앞팔의 접힘 방향을 보간하고 얼굴·바·브라이들·데크 및 그립 접촉을 재검사한다. 본 진입·정점·해제와 스핀 연계, 실제 스킨을 확인한다.

## 피드백 수집 중 · v0.0.3.50 이후

- 사용자 지시로 추가 피드백을 모아 나중에 한 번에 처리한다. HS Nose Bone 관통, TS Method Bone의 전면 과장, 블라인드 계열의 자유팔과 재그립을 수집했다. 지금은 조사·의견만. 구현·배포는 하지 않는다.
- 보트 시점 설정에서 TS Method 정점의 데크 기울기는 수면 기준 약 44°, Bone은 70°이고 v0.0.3.50 두 번째 Bone은 약 77°다. 기본형은 49와 동일했다. 몸통과 골반 좌우 축 차이가 약 78°라 데크가 보트 쪽으로 열리면서 비틀림이 커 보인다. 그립과 끌어오는 특징을 유지하면서 두 번째 자세의 추가 기울기와 상체 비틀림부터 완화하는 의견이다.
- BS 180, 540, Tantrum to Blind 등 블라인드 착수 시범에서 빈손은 어깨 높이와 비슷하게 유지되고 HS BS 180은 재그립 초기에 팔꿈치가 어깨보다 약 19cm 높다. 회전 중 균형 확보, 착수·유지 시 팔꿈치와 손목 이완, 재그립을 분리한다. 바를 쥔 손과 패스·유지 판정을 지킨다. 수치는 게임 좌표이며 영상 판정 기준이 아니다.

- 추가 피드백 4 · 슬라럼 끝에서 놓은 팔이 어설프다. 한 손을 놓으면 어깨 힘을 빼고 팔꿈치부터 옆구리 쪽으로 내려 손이 허벅지 옆에 자연스럽게 따라오게 한다. 블라인드 회전의 균형 팔과 구분한다. 일반 주행의 한 손·두 손 순환은 제안 단계다. 같은 슬라럼 중에는 유지하고 Wrap·의도적 한 손 유지·기술별 그립을 우선하는 방향을 검토한다. 일괄 작업 전까지 보류한다.

- 추가 피드백 5 · FS 180 한 손에서 뒷손 해제를 조금 늦고 부드럽게 한다. 보트에서 손바닥을 정면으로 드러내는 손목 회전을 피한다. Ride.OneHand의 전환 가중치는 현재 0.143초다. 길게 누르는 판정과 회전 타이밍은 보존하고 손가락이 풀린 뒤 팔꿈치가 내려오며 손바닥이 몸 안쪽과 아래로 향하도록 검토한다. 양 스탠스의 전면 시점과 착지 유지, 재그립을 함께 확인한다. 아직 게임 수정·배포 없음.

- 추가 피드백 6 · 블라인드의 핸들은 허리 뒤 새 앞발 쪽 골반 가까이에 두고, 골반에 대한 상체의 역방향 꼬임과 어깨 너머 시선을 살린다. 자유팔의 힘은 빼고 착지점을 보다가 주행이 안정되면 빠져나갈 쪽을 더 멀리 본다. [HS BS 180 강좌](https://www.wakeboardingmag.com/blog/features/2015/08/25/how-to-the-key-to-backside-180s-3/)와 [Roll to Blind 강좌](https://alliancewake.com/wake/july-2018-come-correct-heelside-stalefish-roll-to-blind-with-luca-kidd/) 참고. [Blind Judge 영상](https://www.wakeboard.com/tricks/wkb128-blind-judge)에서 공중에는 핸들이 떨어졌다가 착수 때 등 뒤로 붙는다. 안구 방향이나 절대 거리는 확정할 수 없다. 패스와 블라인드 유지, 각 파생의 실제 잡은 손과 타이밍 구분.
- 개발판 50 C# 관절 진단 · 수동 BS 180 유지에서 허리 내부 기준점과 바 중심 거리는 착수와 1초 뒤 모두 28.1cm다. 피부와의 간격은 아니다. 레귤러 HS에서 골반 대비 흉곽 수평 회전은 착수 0.2초 전 −47.8°, 직전 +0.9°, 착수 −4.1°, 1초 뒤 −21.4°. TS 착수 −41.8°다. HS는 일찍 풀리는 부분을 검토하고 TS는 과회전 주의. 일괄 각도 가산을 피한다. 머리 앞축과 가슴 사이 수평각은 착수 1초 뒤 HS·TS 모두 약 44°. 고정 각도로 처리하지 말고 착수·주행·재그립의 목표를 나누는 제안. BuildLogs/BlindDistance/valid.tsv.
- 추가 피드백 7 · Tail Bone 상체와 데크는 현재 방향 유지, 머리만 물 기준 수직에 가깝게 되돌린다. 고개를 세우는 것과 턱을 치켜드는 것을 구별한다. Bar07에서 고개를 일부 세운 뒤 LivePose의 Tail Bone 공통 기울기가 다시 적용된다. 수동 투웨이크 정점에서 머리의 수직 이탈각 HS 20.3°, TS 13.4°, 일반 Tail 약 7.6°. 양 스탠스 및 보트·측면 관절값으로 확인했다. BuildLogs/TailGaze51/angles.tsv. 게임 수치는 실사 분석 기준으로 사용하지 않는다. 조사와 피드백 기록만 진행, 게임 수정과 배포 보류.

## 2026-12-29 15:35 KST · 개발 V2 v0.0.3.52 · 자세 피드백 7건 반영

- [개발 V2](https://wake-ride-v2.parkjongsunfrankie.chatgpt.site)만 소유자 전용으로 반영. 상용 v0.0.3.49, ASJ 분석 코드, 별도 Three.js 저장소에는 변경이 없다. 첫 배포 v0.0.3.51은 Sites #117, 커밋 48acab7de52d2546132f4e55477f8742276f82a1, 배포 appgdep_6b335243b444819191d32a1fd996fd1e. 직후 패스형 착수 회귀를 발견해 v0.0.3.52를 정정 배포했다.
- 관통 및 그랩 3건. HS Nose Bone은 어깨·손 접점을 유지한 채 팔꿈치가 얼굴과 데크를 피하도록 경로를 조절했다. 팔 선분과 얼굴 중심의 최소 거리 0.84→19.87cm. TS Method Bone은 두 프리셋의 보트 시점 과장을 줄였다. 게임 정점의 데크 기울기 70.3/77.3→66.3/69.4°. Tail Bone은 테일을 향한 상체 기울기를 유지하고 머리를 수면 기준 수직에서 약 3~5°까지 세웠다.
- 자유팔과 손 3건. 블라인드의 균형 팔은 하강·착수 때 힘을 풀고 재그립에서만 핸들로 복귀한다. 슬라럼 끝의 어깨·팔꿈치·손목을 자연스럽게 낮췄고, 한 손·두 손 교대 프리셋은 추가하지 않았다. FS 180 한 손의 뒷팔은 손가락이 풀린 뒤 더 천천히 내리고 손바닥이 보트를 향하지 않게 했다. 홀드 판정과 입력 시점은 유지했다.
- 블라인드 자세 1건. 바 중심을 새 앞발 쪽 허리 뒤로 가까이 가져오고 골반·흉곽의 상대 회전을 HS와 TS에 다르게 적용했다. 수동 BS180 착수에서 내부 허리 기준점과 바 중심 28.1→24.1cm. 어깨 너머로 착수 지점을 보고 주행으로 이어지며 먼 쪽으로 시선을 올린다. 180/540, 3 to 1, Roll·Tantrum·TS Roll to Blind, Judge, Hoochie, KGB, Moby 540 등을 패스와 유지 경로로 나눠 점검했다.
- 후속 확인. v51의 Hoochie to Blind 패스형에서 착수 전후 팔꿈치가 한 틱에 20.24cm 움직여, 재그립 동작이 필요한 시간만 보정해 5.38cm로 줄였다. 이전 버전부터 글라이드 중 뒤늦게 스핀을 추가하면 활강 종료 시점이 바뀌며 핸들이 갑자기 이동했다. v52에서는 물리와 별개로 자세와 손의 경로를 보간했다. 해당 시범에서 착수 73틱 전 바 이동 46.6→9.1cm. 144가지 글라이드 종료 검사 추가. 근거는 `BuildLogs/Look51/Linked`, `BuildLogs/Look52/linked.log`, `Validation/Hand08/Finish51.cs`.
- QA. v50/52의 시범 170·수동 512회, 총 366,124틱의 궤적·회전·입력·착지 결과 동일. 프리셋 시범 72/72 구분, 1,020회·51,196개 검사 통과. 3종 캐릭터와 양 스탠스에서 384개 그랩 연계 검사. Unity 배치 검사에서 힐 노즈본 팔·얼굴 0/1,614, 무릎·몸통 0/44,184 관통, FS180 손등 1,536개 표본 확인. 게임 배포물에 비공개 실사 기록의 34개 선수명 미포함. 구매 원본과 변환된 모델은 소스 ZIP에 포함하지 않았다.
- ASJ 관찰 항목. 전면에서 팔과 얼굴이 겹쳐 보이면 카메라 투영과 실제 교차를 구분한다. 데크 경사와 골반·어깨 상대각, 머리 기울기와 시선 방향을 따로 본다. 회전 도중 균형 팔, 패스, 착수 때 유지한 손, 다시 잡는 시점을 구분한다. 가림이나 손이 바에 가깝다는 이유만으로 패스나 접촉을 확정하지 않는다. 이번 작업의 수치는 모델 회귀 검사값이다. 실사 선수 동작을 새로 검증하지 않았고, 스타일 차이를 오류로 판정하지 않는다.
- 최종 [개발판](https://wake-ride-v2.parkjongsunfrankie.chatgpt.site) 커밋 d8b0d1a19dfc0e51593dfe2dc4f2053843658652, 버전 appgprj_6b2d26f0cf7481918311bfcdce778b81~appgver_15447d6fadf08191b045ef776467b12f, 배포 appgdep_6b3354a93854819191b9dcb78aeff647 succeeded. 직전 v51 파일은 배포물에 유지했다. Unity 소스 백업은 기본 Mac `~/Repository/wake-ride-unity/Build/WakeRide-Unity-52-source.zip` (SHA-256 247f031a578f7268d668b205b7c91abc976805129ae4f75336b09b07843d1f7b).
- 화면 검증. 내장 브라우저 390×690 전면 2배로 v51 남성 슬라럼, HS Nose Bone, TS Method Bone, Tail Bone, FS180 한 손, BS180과 재그립을 확인했다. 최종 v52는 여성 Hoochie to Blind 두 프리셋의 정점, 0.5배속 해제·패스·착수·주행 복귀를 확인했다. 브라우저 오류 없음. 실제 휴대폰에서의 체감과 사용자 피드백은 미확인이다. 별도 지시 전 상용에 올리지 않는다.

## 2026-12-29 15:40 KST · 개발판 52 블라인드 시선 재확인

- 사용자 피드백 재현. 내장 브라우저 390×690 전면 2배에서 TS BS180 투웨이크와 평수면 착수 모두 BSpin을 계속 누른 상태인데도 얼굴이 보트를 향한다. v52 진단 `BuildLogs/BlindGaze52/live.tsv`에서 토사이드 수동 홀드의 얼굴 앞축과 견인점 사이 수평각은 착수 24.2°, 0.25초 뒤 17.1°, 1초 뒤 22.7°. 힐사이드는 96.8°에서 70.9°로 변한다. BlindLanding07의 목 회전 목표가 진행 방향에 치우쳤다. 기존 검사는 고개를 드는 각도만 확인해 좌우 방향을 놓쳤다.
- 후속안. 핸들을 뒤에 유지하는 동안 보트 반대쪽 착수면에서 빠져나갈 수면을 보도록 하고, 패스·해제 전환에 맞춰 주행 시선으로 복귀한다. 어깨와 골반 방향도 함께 확인한다. [Tantrum to Blind 예시](https://www.wakeboardingmag.com/blog/how-to/higher-learning-wakeboarding/2000/04/02/tantrum-to-blind-2/)의 시선 지시를 모든 기술의 고정 각도로 일반화하지 않는다. 게임 코드와 배포 변경 없음.

### BS 180과 블라인드의 시선 · 종목 공통 관찰과 웨이크보드의 핸들

- 사용자 기준. 회전은 백사이드 180이고, 착지할 때 진행 방향을 미리 보지 않고 고개를 남기는 것이 블라인드의 스타일이다. 모든 선수의 의무 시선으로 정하지 않는다. [선수 인터뷰 전사 11:54–12:05](https://domharveynz.podspun.com/episodes/wakeboarder-brad-smeele-on-becoming-a-quadriplegic-runners-only)에서 to Blind를 설명하며 BS180, 뒤를 보며 착지해 진행 경로가 보이지 않는 것, 등 뒤의 핸들을 함께 말한다. [보트 Ollie Blind 180](https://www.wake.sg/ollie-blind-180/)도 어깨 너머로 전방을 찾지 않고 착지해 그대로 주행하는 예를 든다. 명칭을 처음 만든 사람이나 시점은 확인하지 못했다.
- [스노보드 강좌](https://snowboardaddiction.com/en-eu/blogs/training-education/how-to-land-spins)는 발밑·너클·산 위를 보며 상체를 약간 역회전하는 블라인드 랜딩을 설명하며 BS180·BS540·FS360에도 쓴다. [보트 웨이크보드 용어집](https://www.discoverboating.com/resources/wakeboarding-and-wakeskating-glossary)은 보트에 등을 보이며 핸들을 등 뒤에 둔 무패스 착지로 구분한다. [Indy Tantrum to Blind](https://alliancewake.com/wake/june-2019-come-correct-indy-tantrum-to-blind-w-bec-gange/)는 배를 보지 않으면서 주행하는 쪽을 보는 변형을 뒷받침한다.
- ASJ는 회전 방향·누적량, 착수 전후 머리와 가슴이 데크를 뒤따르는 시점, 수면/설면·실제 이동 방향과의 관계, 웨이크 핸들 접촉·패스 시점을 각각 기록한다. 얼굴 방향만으로 눈동자나 시야를 확정하지 않는다. 게임 기본형 후보는 착지와 홀드에 지나온 물 쪽으로 고개를 남기고, 옆 물가로 시선을 여는 스타일은 별도 후보. 문헌·인터뷰 전사 조사이며 영상 프레임 측정, 코드 수정, 배포 없음.

## 2026-12-29 15:59 KST · 개발 V2 v0.0.3.53 · 블라인드 시선 프리셋과 재그립

- [개발 V2](https://wake-ride-v2.parkjongsunfrankie.chatgpt.site)만 소유자 전용으로 배포 완료. 상용 v0.0.3.49는 그대로 유지했다. Sites 소스 커밋 31a129f05b68b944be5a9430280337b116a0d910, 버전 appgprj_6b2d26f0cf7481918311bfcdce778b81~appgver_e7194db92f34819180241e47128f8ba4, 배포 appgdep_6b335a32e05c819199b6aba7311cf3cd. 재빌드 소스 `~/Repository/wake-ride-unity/Build/WakeRide-Unity-53-source.zip` SHA-256 `8fb86ddb0dd9d528c7ddaff2af11e9bd5bc0b02a50eae2278b87af7389038f98`은 유료 모델 원본과 변환본을 제외한다.
- 블라인드의 마지막 반 회전과 착수에서 지나온 수면을 향해 고개를 남기고, 같은 기술을 다음번에 하면 물가 쪽으로 약간 여는 변형이 나온다. 공중 자세의 순번과 시선은 독립적이다. 수동 주행은 실제 블라인드 착수 때만 다음 순번으로 넘어간다. 시범의 일시정지·탐색·미리보기, 패스 착지, 일반 Wrap, 낙수는 시선 순서를 소모하지 않는다.
- BSpin을 길게 누른 채 착지하면 같은 시선을 유지하고, 놓으면 기존 손 교환 시간에 맞춰 주행 방향으로 돌아온다. 연타 후 마지막 홀드와 버튼이 있는 복합기술도 같다. 3 to 1은 리와인드 후 블라인드로 착수하고 기존대로 자동 교환한다. TS BS 180 전면 시점에서 착수 후 38틱의 얼굴 앞축과 카메라 수평각이 8.97°에서 기본형 110.38°, 변형 92.34°가 됐다.
- 회귀 검사. 양 스탠스의 시범 170개 중 블라인드 13종×2, 수동 52회, 연습 18회, 연속 착수 32회. HS·TS BS 180/540, Tantrum·Indy Tantrum·Roll·TS Roll to Blind, Blind Judge, Hoochie to Blind, KGB 540, Moby Dick 540, 3 to 1을 구분했다. 시선 외 관절 21개는 107,360개 표본에서 v52와 일치한다. 시범 170회와 수동 512회, 366,124틱의 궤적·회전·입력·착지 결과도 동일하다.
- ASJ 관찰 기준. BS 회전과 착수 때 유지한 손, 핸들 패스 및 재그립, 시선 복귀 시점을 따로 본다. 얼굴은 이동 방향·가슴·견인점 및 카메라에 대한 상대 방향으로 기록하고 실제 눈동자나 시야는 단정하지 않는다. 지나온 수면과 옆 수면 쪽으로 고개를 남기는 형태는 스타일 차이다. 프리셋 각도, 홀드 시간, 렌더링 수치를 실사 판정에 쓰지 않는다. 이번에는 새 선수 영상 프레임 검증이나 ASJ 앱 코드 변경이 없다.
- 구현 위치는 Unity의 Core/Ride.Styles.cs, Ride.cs, Ride.Frame.cs, Lesson08.cs, Rider/LivePose.cs, Driver07.cs, BlindLanding07.cs다. Validation/Hand08/Blind53.cs에 실제 손 경로에 따른 시선 분기와 재그립, 순번 유지, 다른 관절 불변 검증을 추가했다. Unity 메시 검사에서 코와 팔의 관통 0/1,614, 무릎과 몸통의 관통 0/44,184. 웹 빌드에는 비공개 실사 자료의 선수 이름 34개가 포함되지 않았다.
- 내장 브라우저의 로컬 웹 빌드 390×690, 전면 2배로 남성 HS·TS 투웨이크 BS180과 평수면 BS180, 버튼 유지 및 해제 후 양손 주행 복귀를 화면으로 확인했다. 콘솔 오류 없음. 배포는 Sites 성공 응답으로 확인했다. 실기기 조작은 미확인이다. 다음은 개발판 피드백 대기이며 상용 승격은 별도 요청 시 진행한다.

## 2026-12-29 16:59 KST · 개발 V2 53 그랩 자세 피드백 재현

- 의견 확인만 진행. 개발판 동일 웹 빌드의 남성 390×690 전면 2배, 측면에서 수동 투웨이크로 Tail Bone의 핸들을 잡은 앞팔을 비교했다. 정점 내부각(펴면 180°) HS 165.5°, TS 90.9°, 핸들 중심은 팔꿈치 대비 HS 6.8cm 아래, TS 14.9cm 위였다. TS 손은 약 15.7cm 위로 올라갔다. 두 스탠스·두 프리셋·세 모델에서 같은 경향. 일반 Tail의 HS 102.9°, TS 83.2°와도 구분한다. 다음 후보는 HS의 과도한 신전과 TS의 높은 그립을 완화하고 양 엣지 차이는 보존하는 것.
- TS Method Bone은 단독 시범이 없어 화면은 세 시점에서 별도 수동 실행, 동일 시점의 관절 비교는 시뮬레이션으로 했다. 기본형 착수 26틱 전 데크 18.7°, 몸통은 수직에서 47.4° 기울어 어깨선이 수평 대비 실제 45.6°에서 보트 화면 약 73°로 보인다. 데크가 풀리는 속도에 맞춰 그랩 쪽 어깨를 일찍 회수하는 방향이 후보다. 카메라별 뼈대 차이는 없었다.
- 진단은 로컬 BuildLogs/MethodView53, TailView53에서 수행했다. 게임 소스·배포 변경 없음. ASJ에서 팔꿈치 굽힘과 손잡이 높이, 몸통과 어깨선 각도, 그랩 해제 시차를 구분하고 화면 투영값을 실제 관절 각도로 쓰지 않는다. 실사 비교를 진행하지 않았고 수정은 후속 요청 대기.

## 2026-12-29 17:07 KST · 노즈 본·테일 본과 한 발 프레스의 공통점과 차이

- 사용자 가설은 한 발로 균형을 잡는 듯한 전신 자세가 그랩에서 본으로 갈 때 선명해진다는 것. [보트 테일 그랩 사진](https://www.wakesports.com/cdn/shop/files/ronix-district-wakeboard-tail-grab-jump-wakesports.jpg?v=1774291285)에서 골반이 뒷발 쪽에 가깝고 뒷무릎이 더 접혔다. 앞무릎은 다 펴지지 않은 일반 그랩 사례로 확인했다. [Peacock Brothers의 2025년 교습과 키커 사진](https://thepeacockbrothers.co.uk/blog/riding-with-style-the-top-5-grabs-to-up-your-game)은 다리 비대칭을 지지한다. 노즈 사진은 역회전 중이므로 보트 기본 자세 각도에 대입하지 않는다.
- [테일 본](https://www.wakeboardingmag.com/blog/how-to/higher-learning-wakeboarding/2004/05/19/tail-grab/)은 뒷무릎을 접어 테일을 당겨 올리며 앞다리를 길게 뻗는다. [노즈](https://www.wakeboardingmag.com/blog/how-to/higher-learning-wakeboarding/2000/04/02/grab-bagnose-grab/)는 앞무릎을 접고 뒷다리를 바깥·아래로 뻗는다. [레일 프레스](https://www.jobesports.com/en/newsflash/5-rail-tricks-to-master-2224/)는 같은 쪽 무릎이 접혀도 그쪽을 지지해 반대쪽 데크 끝을 든다. 한 발 균형이라는 말은 실루엣을 설명하는 비유로 쓴다. 공중의 실제 발 하중, 골반 이동 순서, 팔꿈치 각도는 사진으로 단정하지 않는다.
- ASJ는 그랩 지점, 골반과 양 바인딩의 상대 거리, 양 무릎의 접힘 차이, 데크와 몸통 기울기를 구분한다. [포크 교습](https://www.wakeboardingmag.com/blog/how-to/higher-learning-wakeboarding/2011/07/11/3-simple-secrets-to-better-style/)의 잡기→뻗기→재수납→놓기를 한 가지 예로 둔다. [메소드](https://alliancewake.com/wake/come-correct-switch-method/)는 어느 다리를 뻗는지 스타일 차이가 있다. 실사 연속 프레임 계측 전이며 게임 코드·빌드·배포 변경 없음.

## 2026-12-29 17:24 KST · 개발 V2 v0.0.3.54 · 노즈 본·테일 본의 전신 균형과 토 메소드 본 회수

- [개발 V2](https://wake-ride-v2.parkjongsunfrankie.chatgpt.site)만 소유자 전용으로 1회 배포 성공. 상용 v0.0.3.49 유지. Sites 소스 커밋 4cadc9e66ecc6e19458ba127340166bed83357a1, 버전 appgprj_6b2d26f0cf7481918311bfcdce778b81~appgver_8ac7b5ad83a48191ad55f3e19f3786da, 배포 appgdep_6b336e306c2881918c502d8fdc94643d. 로컬 wake-ride-unity/Build/WakeRide-Unity-54-source.zip SHA-256 1b99b78c56e9db8ed2282ed908b0df47421412b0d47d90258b281bfb22d3f9b3. 소스와 구매한 원본은 사이트에 넣지 않았다.
- LivePose·Reach07에서 바인딩을 기준으로 골반, 양다리, 몸통과 데크의 관계를 함께 조정했다. 테일 본은 뒷무릎을 접고 앞다리를 뻗을 때 상체가 뒤로 과하게 넘어가지 않도록 했다. 노즈 본은 반대로 앞발 쪽으로 모으고 뒷다리를 길게 유지해 얼굴 쪽으로 팔이 겹치는 동작을 줄였다. 테일 본의 핸들을 잡은 앞팔은 힐에서 조금 더 굽히고 토에서 덜 접히도록 했다. 토 메소드 본은 데크를 회수할 때 가슴과 그랩 쪽 어깨도 일찍 복귀한다.
- v53 대비 수동 투웨이크 레귤러 남성 표본. 테일 본 정점 앞팔의 팔꿈치 내각은 힐 165.5°→143.0°, 토 90.9°→123.4°. 토 핸들 중심은 팔꿈치보다 14.9cm 위→4.5cm 아래. 노즈 본 몸통의 수직 대비 기울기는 힐 54.5°→35.9°, 토 41.7°→29.1°. 토 메소드 본은 착수 26틱 전 데크 경사 18.7° 유지, 몸통 기울기 47.4°→29.7°, 보트 시점 어깨선 72.3°→48.0°.
- 보트 전면 2배와 측면에서 남녀·마네킹을 Unity 렌더로 비교했다. 390×690 로컬 WebGL에서도 힐·토 테일 본, 힐 노즈 본, 토 메소드 본을 직접 조작해 전면 2배로 확인했다. 실기기 터치 검증은 하지 않았다. Finish51에 본 균형 108건과 토 메소드 회수 36건 추가. 노즈 얼굴 관통 0/1614, 무릎 몸통 관통 0/44184. 시범 170회와 수동 512회, 총 366124틱에서 v53과 입력·궤적·착지 차이 0. 스타일 1020회 검증. 웹 빌드 중 임시 축소 메시를 읽어 중단됐던 조작 검사는 원본 복구 확인 후 별도 실행해 51196건 통과. 배포 파일 64개 확인.
- ASJ에서는 공중의 한 발 프레스 느낌을 실제 수면의 한 발 하중으로 판정하지 않는다. 골반과 바인딩의 상대 위치, 좌우 무릎의 굽힘 차이, 그랩 지점, 데크와 몸통의 방향, 견인 팔꿈치와 핸들의 상대 높이를 잡기·펴기·회수·착수별로 기록한다. 화면상 어깨선과 실제 몸통 기울기를 구분한다. 게임의 수치와 프리셋은 영상 판정 기준이 아니다. 이번 구현에서 새 실사 영상 검증과 ASJ 앱 코드 변경은 없었다.

## 2026-12-29 17:41 KST · v54 후속 피드백과 FS·BS 핸들패스 진단

- 조사와 의견 단계. 게임 코드와 배포는 그대로다. 토 메소드 본은 착지 전이 아니라 고점에서 상체가 과하게 기운다는 피드백이다. v53→54의 고점 기본형 몸통은 52.4°→48.3°, 보트 시점 어깨선은 61.8°→57.5°. 데크와 하체는 유지하며 고점부터 조절하는 안이다. 토 노즈 본의 앞발 말림도 조금 덜어내되 뒷다리와 앞발 프레스 느낌은 유지한다.
- 보트 전면 3배 중앙 주행에서 상용 v49와 개발 v54 남녀 모두 턱과 목의 가로 경계, 명암 차이와 돌출을 관찰했다. 여성 턱 중앙의 사각 단차와 남성 목 양옆의 외곽선을 점검한다. 얼굴과 몸은 같은 원본 피부 텍스처이나 별도 메시와 셰이더로 연결된다. 접합부의 음영·경계 분할·목 회전 변형을 분리해 확인할 것. 마네킹 목은 별도다.
- 기본 Mac BuildLogs/PassCheck54. 상용 v49 백업과 개발 v54의 C# 경로를 보트 전면 2배 기준으로 계측했다. 판별용으로 양 스탠스와 양 사이드, FS·BS 180~1080의 수동 입력 144개와 시범 85개씩을 계산했다. 레귤러 투웨이크, 이륙 8틱 뒤부터 12틱 간격 탭 기준 받는 팔꿈치의 골반 대비 한 틱(1/120초) 이동이 HS FS360 118틱에서 상용 8.4→개발 15.4cm, HS BS180 120틱에서 6.8→17.1cm였다. 이 구간의 개발 핸들 중심은 각각 1.8, 1.6cm 움직였다. TS FS360과 HS BS180에서 브라이들 회피 보정 방향이 한 틱에 ±0.418rad 양 끝 사이를 바꾼다. BS540에서도 일부 튐이 있다. HS BS360은 두 판 모두 반 바퀴 부근 받는 손이 틱당 8.5→3.2→1.0cm로 급감속한다.
- 방향 제안. 팔 길이, 그립 접점, 입력과 회전 속도를 유지하고 팔꿈치가 줄을 피할 쪽을 일찍 잡아 연속으로 접근하게 한다. 놓는 손과 받는 손 각각의 가감속과 재그립을 구분한다. 게임 좌표 계산 결과이며 실제 기기의 프레임 지연은 측정하지 않았다. ASJ에서는 투영에 따른 착시, 프레임 누락과 실제 관절 움직임을 분리한다. 게임 수치를 실사 기준으로 쓰지 않는다.

## 2026-12-29 18:00 KST · 개발 V2 v0.0.3.55 · 토 본 고점, 남녀 목 경계와 FS·BS 핸들패스

- [개발 V2](https://wake-ride-v2.parkjongsunfrankie.chatgpt.site)만 1회 배포 성공. Sites #121, 소유자 1인 접근 유지 확인. 상용 v0.0.3.49, Three.js, ASJ 앱 코드 유지. Sites 소스 20cbfb64108934acde4e214ca43f5d683bab66bb, 버전 appgprj_6b2d26f0cf7481918311bfcdce778b81~appgver_ad61913e6f488191af81baeb61c6822e, 배포 appgdep_6b337696c5608191ad51d7130fad8cd7.
- 토 메소드 본은 회수와 별도로 고점부터 그랩 쪽 어깨와 가슴을 세웠다. 레귤러 남성 투웨이크 기본형 보트 시점에서 고점 몸통 기울기 48.3°→36.9°. 토 노즈 본은 앞발 프레스를 살리되 골반 쪽 말림 11.0→9.7cm, 양 부츠 수평 간격 34.83→39.16cm, 반대 무릎 약 170° 유지. 남녀는 턱과 목 메시의 분할 경계, 가중치와 음영을 잇고 턱 밑 사각 단차와 목 외곽선을 완화했다. 마네킹 조형은 유지했다.
- Driver07·LivePose·Limb07에서 자유 손이 옆구리와 핸들 삼각부를 지나 받는 경로를 수정했다. 중간 반회전마다 어깨가 순간 감속하던 구간을 부드럽게 연결하고 360은 일찍 받기 시작하며 540은 놓는 팔을 일찍 뺐다. 팔 길이, 핸들을 잡는 손의 접점, 스핀 입력·회전 시계 유지. 고유 Wrap과 복합기술의 손 교환 경로는 유지하고 별도 확인했다.
- Hand08의 양 스탠스·힐토 12건, 이륙 8틱 이후 12틱 간격 탭, 마지막 교환 구간 최대 팔꿈치 이동량(골반 기준 120Hz)은 FS360 17.41→8.82cm, BS180 17.13→8.61cm, BS540 12.44→9.17cm. 기존 급변 재현 및 회귀 검사 추가. 수동 스핀 144, 시범 170, 수동 Wrap 32건에서 접점 소실과 새 근접 경고 없음. 기존 Wrap·복합기술의 팔과 로프 근접 표본은 남아 있으며 이 지표만으로 실제 관통을 단정하지 않는다.
- 시범 170·수동 512건 366124틱 입력·궤적·회전·착지 결과 차이 0. 63개 경로와 144000 혼합 입력 틱 통과. Unity 메시 검사 노즈 얼굴 관통 0/1614, 무릎 몸통 관통 0/44184. Unity에서 남녀·마네킹의 보트 전면 그랩 고점과 회수 및 스핀 교환 전후를 확인했다. 390×690 로컬 WebGL 남녀 전면 3배 목, 토 본과 FS·BS 입력 직접 확인. 실기기 터치와 실제 휴대폰 FPS 미측정. 다음은 소유자 피드백 후 상용 반영 여부 결정.
- ASJ 관찰 기준은 공중 정점과 최대로 뻗은 때, 그랩 해제와 착지 직전을 분리하고 어깨선·몸통 축·데크 기울기와 골반 대비 바인딩을 함께 비교하는 것이다. 패스는 골반 대비 양 손목과 팔꿈치의 속도 변화 및 그립 교대 순서를 본다. Wrap 해제, 노패스 유지, 가림·영상 프레임 누락은 예외로 분리한다. 이번 수치는 게임 검증용이며 실사 판정 임곗값이 아니다. 실사 영상 검증은 별도다.
- 기본 Mac ~/Repository/wake-ride-unity/Build/WakeRide-Unity-55-source.zip SHA-256 c26f3e24a7e587a067098e10484d70a54b7eb3f55bdd5513e4b5273b5971fc6e. 구매 원본·변환본 제외. 로컬 증적 BuildLogs/Pass55/live, PassQA55 및 Tip55.

## 2026-12-29 18:15 KST · v0.0.3.55 보트 전면 재검토와 후속 피드백

- 조사만 진행했다. 공개 49, 소유자 전용 V2 55 유지. 남성 기본 주행 전면 3.2배에서 목 아래 한쪽이 패이고 어깨가 솟는다. 반대 스탠스는 방향이 바뀐다. 다음에는 턱 경계와 별개로 목 밑·쇄골·어깨의 뼈 가중치와 표면 음영, 얼굴·목·가슴·팔의 피부색 연결을 확인한다. 여성 기본 슈트는 상대적으로 덜 두드러진다.
- 토 메소드 본 전면 1.8배 고점에서 허리가 활처럼 휘고 데크가 낮다. 54→55 몸통 각도는 바뀌었지만 무릎·부츠 높이는 그대로였다. 앞무릎을 접고 골반 쪽으로 데크를 들어 올리는 과정부터 검토한다. [메소드 연속 사진](https://www.wakeboardingmag.com/blog/how-to/higher-learning-wakeboarding/2012/05/03/how-to-method-with-josh-twelker/)은 힐 진입의 참고 자료다. 동일한 토 본 전면 실사 검증은 남았다. 토 노즈 본은 앞발 프레스와 바인딩을 유지하며 앞무릎과 데크를 토 엣지 쪽으로 열어 겹침을 줄이는 안을 비교한다.
- 수동 입력 C# 120Hz 재현(BuildLogs/BoatCheck55)에서 힐 FS360 교환 중 팔꿈치 높이가 어깨 기준 +9.5cm에서 0.10초 뒤 −27.8cm로 급변했다. BS도 위팔이 들린다. 실제 폰 프레임 지연은 별도 미측정. [FS](https://www.wake.sg/heelside-frontside-360/)·[BS](https://www.wake.sg/heelside-backside-360/) 패스는 손 교환 시점과 겨드랑이 간격, 팔꿈치 높이의 연속성을 함께 본다. [블라인드 유지](https://www.wakeboardingmag.com/blog/features/2015/08/25/how-to-the-key-to-backside-180s-3/)는 잡은 쪽 위팔을 옆구리에 가깝게 두고 손은 허리 뒤에 뒷짐지듯 둔다. ASJ에서 교환과 유지, 상체 젖힘과 하체 접힘을 분리해 관찰한다. 게임 측정치는 실사 판정 기준으로 쓰지 않는다.

## 2026-12-29 18:42 KST · 개발 V2 v0.0.3.56 · 보트 전면 그랩, 목과 어깨, 패스와 블라인드

- [개발 V2](https://wake-ride-v2.parkjongsunfrankie.chatgpt.site)만 1회 배포. 소유자 전용, Sites #122. 소스 2f2a1a1057249ae81035268ba92d32fbeb1e7d65, 버전 appgprj_6b2d26f0cf7481918311bfcdce778b81~appgver_f3fdd42a8b388191a5981a12021ce3b8, 배포 appgdep_6b33804695748191bb7d0642f639dc2c. 공개 v0.0.3.49, 기존 Three.js 및 ASJ 앱 소스 유지.
- 남녀 얼굴·목·가슴·팔·손의 피부 기준색과 음영을 연결했다. 남성은 팔을 앞으로 내밀 때 어깨 꼭대기까지 위팔 회전을 따라가던 스키닝을 쇄골 쪽으로 나누고 턱과 목 양쪽의 변형을 맞췄다. 양 스탠스에서 경계 68개(남)·64개(여)의 최대 틈 0.0002mm. 조명·머리 방향에 따른 명암은 유지했다.
- 토 메소드 본은 정점에서 무릎과 부츠를 골반 기준 약 17cm 들어 올리고 등과 허리를 덜 젖힌다. 토 노즈 본은 앞무릎을 토 엣지 방향으로 열어 반대편 다리와의 겹침을 줄였다. 바인딩 접점, 앞발 프레스와 반대 다리 신전 유지. BS180 연계에서 해제 구간도 연결했다.
- FS·BS 교환은 허리 가까이에서 건네며 손이 등 뒤에 있을 때 위팔을 옆구리 쪽으로 내린다. 블라인드 유지는 뒷짐 형태로 잡고 재그립까지 낮게 유지한다. 힐 FS360 수동 재현 132→144틱에서 어깨 대비 팔꿈치 높이 변화가 +9.5→−27.8cm에서 −12.4→−27.9cm로 완화. 지속 블라인드 264건에서 잡은 쪽 위팔이 어깨선 바깥으로 벌어진 거리의 중앙값 8.88→3.91cm. 랩 점프 직후 그랩 전환 시 가중치가 0이 되는 순간의 토사이드 핸들 최대 이동 폭 55.31→0.11cm. Hand08에 교환 16건·랩 해제 48건 회귀 검사 추가.
- 55 대비 시범 170·수동 1,064회 799,256틱에서 입력·궤적·회전·착지 결과 차이 0. 85개 기술(변형 보유 72, 랩 18, 블라인드 종료 13), 양 스탠스 346회 프리셋 순환 포함 보트 전면 2,694회 699,924프레임 비교. 패스 834건의 틱당 팔꿈치 최대 이동 폭이 326건 감소, 504건 동등, 여성 Roll to Blind 4건은 최대 4mm 증가. 기본 FS·BS 72건 모두 감소했지만 틱당 이동량 변화의 중앙값은 3.44→3.66cm로 약간 증가했다. 랩 패스 306건은 최대 이동 폭 증가 없음. 로프·핸들 근접 85,274표본 중 신규 경고 없음(기존 근접 표본 유지). Unity 무릎·몸통 0/44,184, 노즈본 얼굴·팔 관통 0/1,614. Styles50 51,196 검사와 혼합 입력 144,000틱 통과.
- Unity 보트 전면 남녀·마네킹 그랩, 얼굴·목, FS·BS, 블라인드 유지·복귀, 랩·복합기술, 여성 Roll to Blind 연속 캡처 확인. 로컬 390×690 웹 빌드에서 남녀 전면 3배, 토 메소드 본과 노즈 본 2배, BSpin 유지 후 블라인드 착지 및 FSpin 연타 후 주행 복귀를 확인했다. 브라우저 콘솔 오류 0건. 실물 휴대폰의 입력과 프레임 시간은 미측정. 다음은 소유자 피드백 후 상용 반영 여부 결정.
- ASJ는 골반 대비 무릎과 바인딩의 높이·토 엣지 방향, 흉곽 신전, 시점상 가림을 함께 본다. 패스는 손이 바뀌는 순간과 위팔 벌어짐, 블라인드는 등 아래에 남은 손의 위치와 유지·복귀를 구분한다. 랩 해제·재그립과 단순 프레임 유실을 나누어 기록한다. 스킨과 조명에 의한 관절 돌출을 자세 오류로 보지 않는다. 수치는 게임 회귀용이며 실사 판정 기준으로 쓰지 않는다. 대응 실사 대조는 별도다.
- 기본 Mac `~/Repository/wake-ride-unity/Build/WakeRide-Unity-56-source.zip` SHA-256 ee2b0ba4677d6f64df07861daad0da40f6df82dea9cd2143be24f6ccafc54ba6. 구매 에셋 원본과 변환본 제외. 검증 자료는 `BuildLogs/Boat56`, `Proof56`, `Probe56`, `Lines56`에 있다.

## 2026-12-29 18:55 KST · v0.0.3.56 메소드 본과 토 노즈 본, 블라인드 재검토

- 자료조사 및 현행 재현만 수행. 공개 49, 개발 56 유지. 사용자가 확인한 캐릭터와 핸들패스는 보존한다. 검토 자료는 Unity 작업 폴더의 BuildLogs/Boat57/v56, Boat56/ship, ReviewMethod57, ReviewBlind57에 있다.
- 힐·토 메소드 본의 목표는 무릎을 몸 앞에 접고 부츠를 엉덩이 쪽으로 당긴 상태에서 어깨와 골반·데크가 스윙하듯 엇갈렸다 풀리는 모습이다. 토는 정점에서 무릎이 실제로 굽어도 몸 뒤로 빠지고 기본·보트 시점에서 펴진 듯 보인다. 남성 레귤러 첫 자세의 뒷무릎 내각은 3D 98°, 보트 화면에 투영한 관절은 179°이며 일부는 데크에 가린다. [앞무릎과 뒷발의 교차](https://www.wakeboardingmag.com/blog/how-to/higher-learning-wakeboarding/2004/05/19/method-grab/)와 [글라이드와의 구분 및 다리 뻗기 변형](https://alliancewake.com/wake/come-correct-switch-method/) 참고. 정점까지 골반과 부츠가 멀어지지 않게 하고 접힘·비틀림·복귀를 연속으로 확인한다. 같은 각도의 최근 단독 토 본 실사는 미확보.
- 토 노즈 본은 레귤러 기준 뒷다리를 펴는 정도가 힐과 약 170°로 유사하나 골반 기준 바깥 벌어짐은 힐 16.6°, 토 30.8°다. [뒷발을 뻗어 내리는 동작](https://www.wakeboardingmag.com/blog/how-to/higher-learning-wakeboarding/2000/04/02/grab-bagnose-grab/)은 보존하고 무릎 굽힘 축과 바인딩 방향, 골반과 데크의 상대각을 점검한다. 화면 시계방향은 구피에서 반전된다.
- 유지 중 블라인드는 잡은 쪽 팔꿈치가 뒤로 빠져 위팔이 수직에서 약 49° 기운다. 팔꿈치를 어깨 밑 옆구리로 내리고 팔뚝이 허리 뒤로 감기게 하는 안이다. ASJ는 시점 가림과 실제 굽힘, 몸통과 하체의 상대 회전, 핸들 교환과 유지 동작을 구분한다. 게임 수치는 실사 판정에 쓰지 않는다.


## 2026-12-29 19:27 KST · 개발 V2 v0.0.3.57 · 그랩 스윙, 블라인드, 측면 구도와 하강 중 스핀

- [개발 V2](https://wake-ride-v2.parkjongsunfrankie.chatgpt.site) 소유자 전용 1회 배포 성공. 허용 계정 1명, 외부 방문자·그룹 0, Sites #123. 배포 소스 fe06683c2ee8eb4d7e0ca141026acec69b93e780, 버전 appgprj_6b2d26f0cf7481918311bfcdce778b81~appgver_21291ce0c55081918e7779b7d8cbbf72, 배포 appgdep_6b338aeb561481919d14a1ea9b287fe0. 상용 v0.0.3.49, 기존 Three.js, ASJ 앱과 회사 프로젝트는 그대로 두었다.
- 힐·토 Method Bone에서 무릎을 배꼽 쪽으로 접고 부츠를 엉덩이 쪽으로 회수한다. 어깨가 하체보다 먼저 돌아가며 데크와 엇갈린다. 스핀 연계 시 자세를 서서히 해제한다. 토 Nose Bone은 뒷다리 신전을 유지하면서 바깥으로 돌출되는 실루엣을 줄였다. Indy Bone은 무릎 간격을 좁히고 데크를 당겨 잡는 팔을 자연스럽게 편다. 기준 자세 팔꿈치 안쪽 각도 114°→159°, 무릎 간격 약 52→38.5cm. 블라인드에서는 잡은 쪽 위팔을 어깨 밑 옆구리로 붙이고 팔뚝으로 허리 뒤를 감싼다. 유지 표본 위팔 수직 이탈 48.7°→15.7°. 3 to 1 착지 연결 보정.
- 힐 Back Roll은 상체가 옆으로 말린 뒤 앞무릎을 더 접고 Front Flip은 반대로 뒷무릎을 더 접는 강도 두 가지씩을 순환한다. 그랩이나 파생 동작은 고유 접점과 자세를 우선한다. [Red Bull 백롤](https://www.redbull.com/us-en/how-to-backroll-on-a-wakeboard), [Alliance Wake 롤 응용](https://alliancewake.com/wake/july-2018-come-correct-heelside-stalefish-roll-to-blind-with-luca-kidd/), [WAKE.SG 프론트플립](https://www.wake.sg/heelside-front-flip-2/)을 참고했다. 앞무릎을 끌어올리는 프론트플립 사례도 있어 앞뒤 비대칭은 사용자가 선호한 게임 스타일로 기록한다.
- 알리·원웨이크·투웨이크 수동 FS/BS는 마지막 입력을 실제 정점 이후 하강까지 유지하고 짧은 탭 구분용 0.18초를 넘기면 한 손·블라인드·노패스 마무리를 선택한다. 상승 중 놓으면 기본 그립 또는 패스. 하강 중 확정 후 놓으면 착지 마무리를 거쳐 회복하고 계속 누르면 착지 후에도 유지한다. 예약 기술·랩은 각 전환 규칙을 보존했다.
- 측면은 화면 폭·종횡비와 줌에 따라 선미와 라이더 기준 가로 위치, 보트 크기와 선미 물살, 훈련실 빨간 기준선을 맞췄다. 색은 유지했다. 88,320개 투영 표본에서 1× 가로 기준점 변화 0px, 선미 간격 변화 390×690 0.39px, 844×390 0.97px, 1440×900 1.99px. 보트 흔들림과 수직 점프는 남는다. 고배율은 잘림 방지를 위해 측면에서만 실제 확대량에 상한이 있고 공통 줌 표시와 달라질 수 있다. 세로·가로 각 19,134개 측면 표본을 확인했다.
- 56 대비 120Hz 799,256틱 시범 170·수동 1,064회에서 궤적·회전·착지 결과 동일. 차이가 난 78건은 요청한 길게 누르기 상태. 보트 2,694회 699,924프레임, 85개 기술과 랩 18·블라인드 13 포함 순환 프리셋, Styles 72/72, 51,196개 검사 통과. 스킨 무릎 관통 0/44,184, 노즈 본 팔·얼굴 0/1,614. 일부 표본의 틱당 최대 이동은 토 Method→BS360 핸들 8.5→9.6cm, FS180 유지 팔꿈치 4.0→5.5cm로 늘어 실제 체감은 별도다.
- Unity 보트·기본·측면 연속 장면과 웹 로컬 빌드를 확인했다. 내장 브라우저 390×690, 844×390에서 마네킹 측면 슬라럼·알리 FS180 One Hand와 BS180 Blind 착지 확인, 콘솔 오류 0건. 실물 휴대폰 터치와 성능, 동일 선수 영상 계측은 미검증. 다음은 소유자 피드백 후 상용 반영 여부 결정.
- ASJ는 정점 기준 전후의 실제 그립과 교환, 무릎이 골반보다 앞에 있는지, 부츠가 허벅지 뒤로 회수되는지, 흉곽과 데크의 상대 회전 순서를 함께 관찰한다. 위팔과 팔뚝, 시점에 따른 가림을 구분한다. 실사에는 게임 입력 시간과 줌 보정, 관절 각도 수치를 적용하지 않는다.
- 기본 Mac `~/Repository/wake-ride-unity/Build/WakeRide-Unity-57-source.zip` SHA-256 c96a25a21d81e842f16f68e0207bc79462cba91565b3bc9fff52aaf10f4aadad. 유료 모델 원본·변환본은 제외했다. 검증 자료는 `BuildLogs/Boat57`, `Proof57`, `Side57`, `ReviewNose57`에 있다.


## 2026-12-29 20:04 KST · 개발 V2 v0.0.3.58 · 립에서의 팝과 회전, 본, 측면 구도

- [개발 V2](https://wake-ride-v2.parkjongsunfrankie.chatgpt.site) 소유자 전용 1회 배포 성공. 허용 계정 1명, 외부 방문자·그룹 0, Sites #124. 배포 소스 70a19e00fa24cd8469bc96c99101905ee7b37db9, 버전 appgprj_6b2d26f0cf7481918311bfcdce778b81~appgver_14df47826bd48191893b849a0642da75, 배포 appgdep_6b3393934b008191b1e42a59865883d6. 상용 v0.0.3.49와 ASJ 앱 코드는 변경하지 않았다. Unity 작업 원본은 ~/Repository/wake-ride-unity, 로컬 Build/WakeRide-Unity-58-source.zip SHA-256 c534d6a31faeac2a19f2f29d4ce904bf73fcddc676ae196363c9d08d1bb128a9. 유료 모델 원본과 변환본은 소스 ZIP에서 제외했다.
- 립 끝에서의 팝. 베이직 포함 원웨이크 양방향과 투웨이크에서 수면 경사를 타다가 뒷발 하중이 남은 채 노즈가 먼저 올라오고 뒷발이 따라온다. 바인딩 두 개를 같은 데크에 둔 채 상대적인 무게 이동만 표현한다. 그랩을 일찍 입력해도 팔의 실제 도달도에 맞춰 팝을 풀고 본으로 넘어간다. 자동 시범은 wakes와 flightTime이 0일 수 있어 offWake와 hang을 사용했다. 평지 알리, 도크 진입, 중력·착수·판정·조작은 유지.
- 힐 백롤·힐 프론트플립은 두 강도 모두 하중은 테일에 남기고 흉곽이 상반된 방향으로 말린다. 백롤은 앞무릎이, 프론트플립은 뒷무릎이 더 접힌다. 토 프론트롤은 어깨가 회전축을 따라 먼저 들어간다. 스케어크로우·크로모브·스키저·덤덤·랩 덤덤·크로모브 540을 양 스탠스로 확인했다. 상체의 추가 회전은 랩·고급 핸들 이동과 겹칠 때 더 작게 했다.
- 힐·토 메소드 본은 두 무릎을 접고 하체가 골반 및 어깨보다 더 돌아 정점에서 데크 바닥을 보트 쪽 수평에 가깝게 보인다. 풀 때는 스핀 방향과 그립을 우선한다. 인디 본은 가슴을 살짝 접고 뒷발을 높여 사선으로 만든다. 잡는 팔꿈치 159° 이상, 무릎 간격 39.7cm 이내. 힐 멜랑 본은 [멜론 강좌](https://www.wakeboardingmag.com/blog/how-to/higher-learning-wakeboarding/2009/08/24/how-to-grab-with-your-front-hand/)와 사용자 의견을 참고했다. 정점 앞무릎 안쪽 각도를 3D 약 128°에서 156°로 폈다. 기본 시점 투영은 기존에도 173°로 펴져 보였다.
- 측면 카메라의 가로 위치는 화면 크기와 배율에 맞춰 고정한다. 844×390에서 1배일 때 기준점 53.2%→60.5%, 세로 390×690은 61.8%. 좁은 화면에서 데크 여백을 위해 공통 배율 표시와 별도로 측면의 실제 최대 확대 폭을 일부 줄였다. Unity에서 세로와 가로 각 19,134개 시범 표본의 화면 상하 여백과 기준점, 보트·측면 연속 렌더를 확인했다.
- v57 대비 시범 170회·수동 1,064회 포함 799,256틱에서 궤적·회전·착지·결과 차이 0건. 보트 2,694회 699,924프레임에서 손 접점·다리 길이 오차의 추가 증가 0. 랩 후 TS 연속 스핀의 한 틱 최대 팔꿈치 이동량은 일부 조건에서 9.4mm 증가, 패스 구간 최대 이동량 증가는 없다. 72/72 시범 스타일 구분, 51,196개 검사, 그랩 정점 144회·연계 384회, 피부 무릎 관통 0/44,184, 노즈 본 팔·얼굴 0/1,614. 보트·측면 점프 표본 204개의 중력과 정점 앞뒤를 검사했다. 정점 최근접 틱과 인접 1틱의 상승·하강 높이 차이 최대 0.60mm.
- ASJ 관찰. 사용자가 준 웨이크보드 팝업 사진과 스노보드 연속 캡처에서 립에 대한 하체 신전과 흉곽의 회전 시차를 분리했다. 경사 접선과 수평에서의 골반 투영은 다르다. 압력은 사진으로 직접 측정할 수 없고 뒤집힌 U자 궤적만으로 팝 여부를 정할 수도 없다. 실사 연속 영상 계측, 실제 휴대폰 성능은 미검증. 시점·조명·가림과 스타일을 기록하고 게임의 각도·시간·확대율은 실사 판정에 쓰지 않는다.
- Unity 웹 배포용 빌드 참조 파일 8개의 해시와 배포 대상으로 복사한 파일 일치를 확인했다. Mac 내장 브라우저 390×690·844×390에서 마네킹으로 시점 변경, 슬라럼, 알리, 힐 백롤과 주행 복귀 확인. 콘솔 오류 0건. 원격 배포는 Sites 성공·접근 정책으로 확인했다. 다음은 사용자가 개발판을 확인한 뒤 피드백에 맞춰 진행한다.

## 2026-12-29 20:37 KST · 개발 V2 v0.0.3.59 · 투웨이크 팝과 무릎 회수, 인디·뮤트 본, 측면 구도

- [개발 V2](https://wake-ride-v2.parkjongsunfrankie.chatgpt.site) 소유자 전용 1회 배포 성공. Sites #125, 허용 계정 1명, 외부 방문자·그룹 0. wake-ride-lab main 웹 배포물 e8edb721f832ad00865bee4c2af41397109c7335, 버전 appgprj_6b2d26f0cf7481918311bfcdce778b81~appgver_f10127afe5dc8191a4d9d349c2ebde4d, 배포 appgdep_6b339b739af0819195ad07a947bcbed7. 상용 v0.0.3.49, ASJ 앱과 기존 Three.js GitHub는 변경하지 않았다. Unity 작업 원본은 ~/Repository/wake-ride-unity, 로컬 Build/WakeRide-Unity-59-source.zip SHA-256 217aa003a9ac157078855d3dd45efb1c1c5430cc1a847a5ca8a470daf624f29c. 구매 모델 원본·변환본은 소스 ZIP에서 제외했다.
- 투웨이크 전체에 팝 유지 구간을 늘리고 비행의 실제 상승 시간에 따라 무릎을 정점 가까이에서 회수하도록 했다. 베이직 힐·토는 정점 642ms를 유지하며 양 무릎 굴곡량의 95% 도달이 이륙 후 317→567ms, 힐 백롤 217→542ms, 힐 프론트플립 217→558ms. 베이직은 늦게 시작해 조금 더 빠르게 접고, 회전은 흉곽 선행, 그랩은 도달 거리, 랩은 풀림, 글라이드는 신전을 보존한다. 양방향 원웨이크는 립에서 앞발이 먼저 들리는 정도와 지속만 소폭 늘렸다. 평지 알리, 비행 물리, 조작 판정은 유지했다.
- 인디 본은 상체를 양발 가운데로 접고 엉덩이를 데크 쪽으로 당겼다. 정점에서 데크 길이 방향 어깨 중심이 노즈 쪽 16.5~20.3cm에서 중앙 기준 테일 쪽 1.3~1.6cm로 이동했다. 토 뮤트 본은 앞무릎을 토 에지 쪽으로 약 2.2cm, 골반을 데크 면 쪽으로 약 3.6cm 옮겼다. 측면은 화면 폭 기준 약 2%p 오른쪽으로 고정점을 옮겼다. 1배 세로 약 63.8%, 가로 약 62.5%. 메소드 본 정점은 유지했다.
- v58 대비 자동 시범 340건·수동 116건·그랩과 스핀 연계 288건의 122,180틱에서 수직 좌표·웨이크·그랩 상태가 일치했다. 18개 이륙 사례에서 비행 경로 유지. verify-flight 통과, Styles50 51,196개 검사, 72/72 스타일 구분, 1,020회 169,992프레임에서 추가 다리 길이·핸들 오차 0. Unity에서 보트·측면 연속 렌더와 측면 세로·가로 각 19,134개 표본을 검사했다. 무릎 피부 관통 0/44,184, 노즈 본 팔·얼굴 관통 0/1,614. 토 뮤트에서 빠른 FS 연결 시 일부 틱의 이동 폭이 커져 실제 조작 시 체감은 추가 확인 대상이다.
- 로컬 웹 배포물 참조 8개 해시 일치. Mac 내장 브라우저에서 캐릭터 선택, 마네킹 주행·슬라럼 준비 및 양쪽 점프와 인디·뮤트 입력 확인, 콘솔 오류 0건. 원격은 Sites 배포 성공과 접근 정책 확인. 실제 휴대폰 체감과 새 실사 영상 계측은 미검증이다. ASJ에는 위의 구간·관찰축과 예외를 남기고 게임 시간과 거리를 실사 판정값으로 쓰지 않는다. 다음은 개발판에서 사용자 피드백을 받은 뒤 진행한다.


## 2026-12-29 20:44 KST · 개발 V2 v0.0.3.59 견인 팔 피드백과 원인 확인

- 보트 시점 기존 렌더와 현재 Unity 소스의 수동 투웨이크 관절 좌표를 확인했다. 남성 기본 프리셋에서 레귤러·구피 모두 토 뮤트 본 정점의 견인 팔꿈치는 손목보다 21.4cm, 어깨와 손목 중점보다 7.5cm 높았다. 기본 토 뮤트도 각각 15.6cm와 8.5cm 높다. Reach07의 토 뮤트용 팔꿈치 방향 유도와 핸들을 낮추고 앞쪽으로 밀어내는 보정이 겹친다. 토 메소드 본은 정점 팔꿈치 내각 약 166°에 핸들 중심과 골반~어깨 중심선 간 거리가 약 43cm로, 흉곽 스윙 시 팔이 옆으로 뻗는 경로를 검토한다. 게임 합성 좌표이며 실측 인체 기준이 아니다.
- 후속은 핸들 경로·어깨·팔꿈치를 함께 검토하고 두 팔의 역할, 하체와 메소드 스윙, 그랩 접점 및 핸들 전환은 보존한다. 이번에는 진단과 기록만 진행했다. 게임 코드·배포 변경 없음.

- **견인 팔과 핸들**. 사용자가 강조한 기본은 몸통 가까이에서 핸들을 가볍게 거는 자세다. 팔이 자연스럽게 길어지는 경우와 굽어지는 경우를 구분한다. 후자는 어깨에서 손목으로 이어지는 선 아래로 팔꿈치가 편하게 떨어지는지 본다. 겨드랑이를 억지로 조이거나 손목보다 팔꿈치가 항상 낮아야 한다는 규칙은 두지 않는다. 견인 팔·그랩 팔을 구분하고 골반과 흉곽에 대한 핸들·상박의 위치, 몸이 비틀릴 때 그 경로를 함께 본다. 패스·블라인드·랩·글라이드는 구간별 목적이 다르다. 영상만으로 장력·힘 손실·근긴장을 확정하지 않는다.

## 2026-12-29 20:48 KST · v0.0.3.59 피드백 추가 · 팝에서 뒷다리 신전과 인디 연결

- 사용자 의도는 립에서 뒷다리가 강하게 쭉 펴지면서 골반·몸 전체가 함께 위로 올라가는 흐름이다. 팝을 오래 보여준다는 이유로 신전 자세를 멈춰 두지 않는다. 상승 중에 무릎을 빠르게 회수해서 정점 이전부터 이미 접혀 있는 구간이 보여야 한다. 투웨이크 전반에 공통이며 글라이드 등 개별 기술의 신전·회전과 접점은 별도 확인한다. 원웨이크·평지 알리 변경 지시 없음.
- 수동 투웨이크 베이직의 개발판 59 기준 뒷무릎 내각 최대가 힐 약 152°, 토 약 153°. 이륙 약 0.33초에 다리를 접기 시작해 0.57초에 굴곡의 95%에 도달하고 0.64초에 정점이다. 이때 상승 높이는 이미 약 99%다. 별도 계측용 사본에서 회수만 앞당기니 0.41초에 95%에 도달하지만 뒷다리 밀어내기와 실제 상승 속도 개선까지 확인한 것은 아니다. 영상 분석에서는 경사면에 대한 앞발 이탈, 뒷다리 신전 속도, 골반 상승과 데크 회수, 정점 순서를 따로 본다. 숫자는 게임 측정값이다.
- 인디·인디 본은 가슴이 먼저 튀어나왔다가 되돌아오지 않게 팝에서 데크와 상체가 한 번에 만나도록 한다. 이륙 직후 입력한 토 인디의 골반~양어깨 중심선 기울기가 39→30→33°, 인디 본은 다시 약 26°까지 바뀌었다. 상체 선행과 손 도달 시점을 맞추는 분리 실험으로 초반 반동이 감소했지만 본 전환과 해제는 별도 조정 대상이다. 힐·토와 늦은 입력도 검토한다. 원본 코드 수정·배포 없음.


- **사용자 제공 영상 20261115_141014.mov · 립에서 알리처럼 팝**. 보트 시점 30fps, 2.60초 한 장면. 1.00~1.13초 데크가 웨이크 면을 따라가고 노즈부터 올라온다. 1.13~1.27초 노즈가 이미 립을 통과해도 테일은 낮게 남으며 뒷다리 신전과 골반 상승이 겹친다. 1.27~1.45초 뒷무릎을 접으며 테일이 노즈를 따라 빠르게 올라오고 데크 바닥이 넓게 보인다. 1.45~1.63초 이미 접은 다리 위로 몸이 더 올라가며 뒷손은 테일 쪽, 견인 손은 몸통 부근에 있다. 1.70초 전후 양 끝 높이가 화면에서 비슷해지고 이후 노즈가 약간 낮아지며 약 2.1초 반대 웨이크에 착수한다. 물보라에 가린 실제 이탈 시각·하중·3D 각도는 단정하지 않는다. 사용자 설명상 힐·토 공통 원리는 경사 추종, 노즈 선행, 뒷발 밀어내기, 테일 회수의 순서다. 양쪽 어깨·핸들·에지와 그랩 고유의 방향까지 동일하게 만들지 않는다. 이 클립을 양쪽 실사 검증이나 모든 기술의 고정 타이밍으로 쓰지 않는다.


## 2026-12-29 21:23 KST · 개발 V2 v0.0.3.60 · 투웨이크 팝과 견인 팔, 인디 연결

- [개발 V2](https://wake-ride-v2.parkjongsunfrankie.chatgpt.site) v0.0.3.60만 배포 성공. Sites #126, 배포 ID `appgdep_6b33a5d427288191878f44b5b3750de8`, 버전 `appgprj_6b2d26f0cf7481918311bfcdce778b81~appgver_461288cdb2888191bb4189859cf7b7c7`, Sites Git `46699fe00a47a393f24e996ade5eecbc9f68065b`. 소유자 1명, 외부 방문자·그룹 0 확인. 상용 v0.0.3.49와 ASJ 분석 코드는 유지. 로컬 Unity 소스 백업 `~/Repository/wake-ride-unity/Build/WakeRide-Unity-60-source.zip` (유료 모델 제외) SHA-256 `5d40709c808055f601d1c218f219bc26e80a87a6fcf59da2c41c0b9f610206e8`.
- 실사 참고와 사용자 피드백에 맞춰 힐·토 투웨이크에 노즈 선행과 뒷발 신전, 정점 전 테일 회수 순서를 반영했다. 선수 모델의 자세를 바꿨고 시뮬레이션의 가속, 점프 높이, 비거리, 입력 타이밍과 판정은 유지했다. 수동 베이직 표본에서 뒷무릎 신전 최대 약 152~153°에서 약 163°로 증가했다. 정점 642ms 유지, 양 무릎 굴곡 95% 시점은 힐·토 베이직 567→408ms, 힐 백롤 542→375ms, 힐 프론트플립 558→358ms. 회전·활강은 기술별 제약을 따르고 다리를 뻗는 동작에 일괄로 웅크림을 적용하지 않는다.
- 인디와 인디 본은 무릎과 흉곽이 한 흐름으로 움직이게 조정하고, 짧은 그랩과 본의 어깨 회전 차이를 유지했다. 바인딩과 다리 길이를 유지하며 무릎과 의상이 몸통을 뚫지 않게 조정했다. 견인 손은 보트 타워 방향과 기존 장력을 반영하며, 뮤트·메소드 본의 토사이드 뒷팔이 어깨 안으로 접히지 않게 했다. 남성 보트 시점 샘플에서 토 뮤트 본 팔꿈치가 어깨와 손목의 중점보다 7.5cm 위에서 8.1cm 아래로 이동했다. 반대팔이 뻗은 랩 전환과 커프드, 랩 프론트롤 계열에서 팔꿈치 방향 반전을 완화했다.
- v59 대비 자동 시범 340건, 수동 116건, 그랩 후 스핀 288건의 122,180틱에서 수직 위치, 웨이크 수, 그랩 상태 일치. 18개 이륙 비교에서 궤적 동일. 양 스탠스에서 무릎·발목·팔꿈치·핸들·머리의 순간 반전이 비교 기준 이상 새로 늘어난 사례 0건. 기존 동작의 빠른 전환이 모두 없다는 의미는 아니다. 추가 372개 타이밍, 72개 그랩 진입 검사, verify-flight 통과. Hand08 페어 528개 궤적 437,088틱 일치. Styles50 51,196개 검사와 72/72 변형 구분, 169,992프레임 추가 다리 길이·핸들 오차 0. Unity 메시 검사 무릎-몸통 0/44,184, 노즈 본 팔-얼굴 0/1,614, 해제 168회. 보트·측면·기본 시점 연속 렌더 142장 중 대표 장면을 확인했다. 검증 자료는 로컬 BuildLogs/Check60 아래에 있다.
- 웹 빌드 해시 8개 확인. Mac 내장 브라우저에서 배포와 같은 로컬 웹 빌드로 마네킹 선택, HS 인디 본 및 TS 뮤트 본·메소드 본(보트 전면 2배)을 직접 조작해 확인했고 콘솔 오류 0건. 원격은 배포 성공 및 접근 정책 확인. 새 실기기 체감은 미검증. 다음은 실제 기기에서 팝과 견인 팔의 연결에 대한 피드백을 받는다.
- **v0.0.3.60 · 팝과 핸들에 걸리는 힘을 함께 보기**. 립에서 뒷다리가 펴지며 몸이 위로 올라가는 구간과, 보트가 로프와 핸들을 통해 라이더를 계속 끌어가는 방향을 나누어 관찰한다. 데크 기울기와 실제 진행방향은 다를 수 있다. 줄이 팽팽하면 장력 방향은 핸들에서 견인점으로 향한다. 순간 이동방향은 진입 속도와 중력 등에도 영향을 받는다. 힐·토 모두 앞서 기록한 영상의 노즈 선행 → 뒷다리 신전 → 테일 회수 → 정점 전 무릎 접힘 순서를 참고한다. 정점에서 이미 다리가 접힌 것과 올라가는 도중에 몸이 먼저 주저앉은 것을 구분한다.
- **그랩 중에 어느 손이 줄을 받는지 먼저 식별**. 토사이드 뮤트·메소드는 뒷손이 견인을 받는다. 어깨에서 손으로 향하는 선, 실제 로프 방향, 팔꿈치가 떨어지는 쪽, 흉곽과 핸들 사이가 함께 자연스럽게 변하는지 본다. 인디와 인디 본은 뒷손이 데크를 향하며 흉곽과 무릎이 한 흐름으로 가까워지는지, 뒷발을 들어 올리는 동안 몸이 한 번 더 돌출되지 않는지 본다. 그랩을 늦게 잡거나 놓는 순간도 포함한다. 패스·랩·블라인드 및 글라이드에서는 그립과 힘의 방향이 바뀌는 구간을 따로 본다. 사용자 영상 한 장면으로 모든 그랩을 실사 검증하거나 실제 장력, 관절각, 힘의 크기를 확정할 수 없다. 게임 검증값은 ASJ 실사 판정 기준에서 제외한다.


## 2026-12-29 21:53 KST · 개발 V2 v0.0.3.61 · 팝과 견인력에 대한 인체 반응

- [개발 V2](https://wake-ride-v2.parkjongsunfrankie.chatgpt.site) v0.0.3.61만 배포 성공. Sites #127 배포 `appgdep_6b33ad0ad8488191a252800bc5d6a6d7`, 버전 `appgprj_6b2d26f0cf7481918311bfcdce778b81~appgver_5b93c53c45e48191bc8bc856a1382b9f`, Sites Git `4857f3117c19168be08ad13a3f7c9f26ae9f8c04`. 소유자 1명만 접근 가능하며 외부 방문자 및 그룹은 0. 웹 배포 파일 11개와 로컬 검증 빌드가 일치했다. 공개 v0.0.3.49, Three.js GitHub와 ASJ 앱 코드는 이번 작업에서 변경하지 않았다.
- 로컬 Unity 소스 위치는 `~/Repository/wake-ride-unity`. 재빌드 자료 `Build/WakeRide-Unity-61-source.zip` 537개 파일, SHA-256 `0f300b3981a75571c8f71fbe6cfa8cd186c5e97b04b80e40fca9d3d3b9a7c70e`. 구매 모델 원본과 변환본은 소스 백업에서 제외했다. Sites에는 기존 방식대로 배포물만 저장했다. 이번 작업은 웹 빌드이며 Mac용 단독 실행본은 재빌드하지 않았다.
- **변경 범위**. 기존 주행·점프·기술이 관절의 목표 자세를 제공한다. `Ride.BodyLoads.cs`가 120Hz 주행 틱의 동작 시간에 맞춰 다리·상체·팔의 감쇠와 관성을 적분한다. 보트 좌표에서 웨이크 사선과 직교하는 성분, 이전 85ms 경사 상승분을 뺀 이륙 속도 변화와 앞뒤 압력 배분, 착지 시 상대속도를 적용한다. 견인 원호를 따라 얻는 수면 기준 속력과 엣지 반력의 로프 방향 성분, 기존 장력 채널과 회전 구속에 필요한 하중을 이용한다. 바깥 컷 해제와 중립, 반대 엣지 재가압을 구분했다. `BodyResponse07.cs`가 핸들 중심에 작용하는 모멘트로 흉곽을 돌리고 실제 손 접촉에 따라 팔을 나눠 부하시킨다. 로프 간섭 해소 후 정해진 팔꿈치 굽힘 방향을 유지해 불연속을 피했다. 식별 가능한 실측 장력이나 유체·전신 연성 모델은 아니다. 속력과 비행 경로를 힘으로 다시 가속하지 않는다.
- **종전판과 비교**. v60 원본 ZIP과 v61의 동일 입력 810건(기본·고급·시범·연계·스탠스·모델 등) 305,458 스텝의 시뮬레이션 해시 일치, 137,544 자세 프레임. 응답을 제거한 대조군 4,788 프레임에서 v60 대비 최대 0mm, 시점별 관절 차이 0mm. 핸들 접촉 159,223건에서 추가 오차 최대 0.00008mm. 일부 개별 틱의 팔꿈치·어깨 변화량은 증가하나 동작별 최대 변화 비교의 경고선을 넘은 새 사례는 없었다. 모든 기존 자세가 자연스럽다는 보증은 아니다.
- 레귤러 투웨이크 기본 점프 정점 642ms, 무릎 회수 95% 시점 408ms 유지. 뒷무릎 최대 각도 163.10°→164.06°. 노즈와 테일의 최대 높이차는 HS 192.50→200.01mm, TS 173.36→180.09mm. 정점 뒤팔 각도(180°가 완전 신전)는 TS Mute Bone 130.04→135.08°, TS Method Bone 146.12→150.48°. 두 그랩 정점 무릎 각도 유지. 좌우 스탠스·양방향 테스트에서 보트 9m/s 조건의 바깥 최고 속력 14.86~14.87m/s, 준비 9m/s, 복귀 때 추정 견인 하중 385→729N. 기존 조작 모델이 만든 수치이며 실제 선수의 정량 기준이 아니다.
- **검증**. `Tools/verify-flight.sh`, Styles50(72종 프리셋, 1,020회), 최종 Unity 메시 검사 통과. 무릎 관통 검사 0/44,184, Nose와 얼굴 0/1,614, 그랩 해제 168건. 정지화면 묶음 142개를 생성하고 양 버전의 전면 뮤트본, v61 힐 팝·토 메소드본·측면을 표본 확인했다. 내장 브라우저로 캐릭터 선택→마네킹 전면 시점→토사이드 Mute Bone 실행, 콘솔 오류 없음.
- **모바일**. 별도 iPhone 17 iOS 26.5 시뮬레이터 WebKit 402×874에서 마네킹·남성 각 19.8초, 조향·점프·뮤트본 각 3회. HUD 콜백 주파수 v60→61 마네킹 59.75→60.00Hz, 남성 60.00→59.95Hz. v61 점프 구간 최대 20ms. 남성 첫 조향에 39ms 한 번. Android 크기 Chromium 터치 모의(Apple M2 Pro GPU, CPU 4배 감속) p95 세로 10.7→10.3ms, 가로 10.2→10.2ms, v61 전체 5,016 간격 중 25ms 초과 없음. 실행·입력 오류 없음. 시뮬레이터·모의 측정은 실기기 FPS가 아니다. 결과는 `BuildLogs/Check61/`의 `ab/release61-summary`, `ios/comparison.txt`, `mobile-summary.log`, `mesh.log`, `final/`에 있다.
- **다음**. 실제 모바일에서 준비 전환, 힐·토 팝과 토 뮤트·메소드본 견인 팔의 체감 피드백을 기다린다. ASJ에는 위의 ‘엣지, 로딩과 팝’ 가설을 재사용하되 수면과 직전 컷이 보이는 실사 영상 쌍으로 별도 검증한다. 공개판 갱신은 따로 요청할 때만 진행한다.
- **v0.0.3.61 · 엣지, 로딩과 팝을 시간 순서로 비교**. [보드 운동역학 질문](https://chatgpt.com/c/6ac715b4-277c-83e9-94ff-43ad1664d4a0)에서 사용자는 힐컷 이후 토사이드 어프로치가 평소와 달라지고 텐션이 낭창거리는 때를 짚었다. ASJ에서는 같은 사람·스탠스·기술의 잘된 시도와 어색했던 시도를 립 이탈 시점에 맞춰 직전 컷부터 나란히 본다. 손으로 당기거나 골반과 무릎을 더 꼬라는 교정을 자동으로 주지 않는다.
  - **바깥 컷**. 보트 속도, 수면 기준 라이더의 전체 속력, 보트 기준 횡속도, 노즈 방향과 실제 이동 방향을 구분한다. 보트 속도가 일정해도 견인 원호를 따라 바깥으로 나갈 때 라이더는 보트보다 빨라질 수 있다. 엣지를 세우면 물의 반력으로 옆미끄럼을 줄이고 견인 방향과 다른 경로를 유지할 수 있다. 에너지는 보트의 견인과 라이더의 일에서 오며 항력 자체는 이동 에너지를 소모한다. 엣지가 약하면 바깥으로 뻗기 어려운 경험과, 이미 붙은 횡속도로 잠시 미끄러지는 상황은 양립한다. 엣지각 하나로 속력이나 견인력을 단정하지 않는다.
  - **힐컷 해제 → 중립 → 토엣지 재진입**. 사용자가 말한 ‘로딩’과 게임의 ‘준비!’는 바깥에서 복귀를 준비하는 구간에 대응한다. 원호 끝에서 횡속도가 거의 0이면 보트와 비슷한 속력으로 전진할 수 있고 줄은 여전히 팽팽할 수 있다. 교습 자료의 loading the line은 복귀 어프로치 중 장력을 점진적으로 쌓는 과정까지 의미하므로 시점을 따로 기록한다. 바깥 컷을 얼마나 멀리 갔나, 언제 풀었나, 이동 방향이 바뀌는 동안 핸들·몸 간격과 로프 곡률이 어떻게 달라졌나, 줄이 팽팽해지는 단서와 새 엣지를 세우는 순서가 무엇인가를 본다. 단순히 더 기다리거나 더 눕는 것을 정답으로 고정하지 않는다.
  - **토사이드 구분**. 첫 가설은 힐컷을 풀 때 남은 속도나 줄의 여유에 비해 토엣지를 급하게 건 경우, 둘째는 하중이 돌아왔지만 토엣지 지지가 약하거나 립 전에 풀린 경우다. 같은 기울기에서도 다른 감각이 날 수 있다. 흉곽과 골반이 함께 기우는지, 허리만 접히는지, 보트가 어깨를 열려는 힘에 대항해 정렬을 유지하는지 구분한다. 라인에 대한 자연스러운 비틀림과 기술 회전을 위한 의도적인 스윙, 턴을 만들려고 관절을 억지로 돌리는 동작을 분리한다. 수면 요철과 카메라 이동이 크거나 직전 컷이 잘리면 원인을 유보한다.
  - **사선 진입과 이륙**. 화면 수평이나 보트 중심선 하나로 판정하지 않는다. 보트와 같이 움직이는 국소 웨이크 능선에 대한 진행 방향의 접선·법선 성분을 분리한다. 양쪽 웨이크를 거울 대칭으로 확인하며 노즈 진입, 뒷다리 신전, 테일 이탈, 첫 무릎 회수와 정점 순서를 본다. 엣지로 쌓은 하중과 립을 타며 신전하는 팝을 구분한다. 베이직의 점진적 엣지와 트립 계열의 의도적 엣지 해제는 별도다. 핸들을 잡은 팔은 견인 방향과 어깨 간격, 팔꿈치 굽힘, 한 손·양손·패스·랩 상태를 함께 본다.
  - **근거와 검증 한계**. [수상 견인 스포츠의 계측 연구 초록](https://doi.org/10.1007/s12283-023-00432-6)은 10명 예비자료에서 웨이크보더의 속력이 보트 속력을 넘을 수 있음을 보고한다. [Human Kinetics 교재](https://us.humankinetics.com/blogs/excerpt/tips-for-edging-through-a-wake), [Edging & Jumps](https://www.wakeboardingmag.com/blog/how-to/higher-learning-wakeboarding/2000/04/02/edging-jumps/), [Toeside Inverts](https://www.wakeboardingmag.com/blog/how-to/higher-learning-wakeboarding/2015/10/02/how-to-toeside-inverts/), [기술별 어프로치](https://www.wakeboardingmag.com/blog/how-to/higher-learning-wakeboarding/2014/01/23/how-to-do-it-all-with-oli-derome/)는 동작 단서를 제공한다. 개인 대화는 관찰 가설로 분리한다. 이번 검증은 게임의 동일 입력 비교이며 실제 선수의 힘을 측정하지 않았다. 단안 영상의 픽셀 속도, 물보라 크기, 줄 모양만으로 절대 속도·엣지각·장력·충격량을 산출하지 않는다. 보정된 다중 시점이나 GPS·장력계 등의 동기화 전에는 순서와 상대 차이, 가림·신뢰도만 남긴다. 게임의 수치와 ‘준비!’ 문턱은 실사 분석의 합격선으로 쓰지 않는다.

## 2026-12-29 22:17 KST · v0.0.3.61 운동역학 조사와 계산 재현

- [웨이크보드 운동역학 조사와 재현 방법](/Users/parkjongsun/Repository/codex-personal-context/projects/wake-ride-mechanics.md)에 실측 연구, 교습 자료, 기존 실사 관찰, v61 C# 계산값과 후속 제안을 분리했다. 기존 검증 바이너리로 648회 비교했다. 게임·ASJ 앱 수정이나 배포는 하지 않았다. 사용자가 개발판 61을 테스트 중이며 상용은 49다.
- 준비 때 속력 9m/s는 대기 중 관절 모델에서 횡속도를 0으로 처리한 값이다. 자연 감속 검증으로 쓰지 않는다. 힐 입력 42→43%에서 다리 팝 추정이 240.5→276.9 N·s로 달라졌고 동일 립 위치를 사용한 독립 대조는 235.0→235.3 N·s였다. 립 통과 시각 보간과 줄이 다시 당길 때 인체·속도·로프의 연결부터 검토한다.
- 사용자는 현재 줄이 살짝 느슨해 보이는 느낌을 좋게 평가했다. 레이싱 게임처럼 직전 조작의 힘과 속도 차이를 느끼고 싶어 한다. 글라이드 계열은 강한 어프로치와 플랫 착지, 윌리버드는 과장 없이 시간차가 있는 상하체 회전이 핵심이다. 블라인드 착지형 복합기술은 새 버튼 없이 다음 동작까지 유지하는 안을 논의했다. 아직 변경 전이다.


## 2026-12-29 22:54 KST · 개발 V2 v0.0.3.62 · 엣지·팝·착지와 고정 측면 시점

- [개발 V2](https://wake-ride-v2.parkjongsunfrankie.chatgpt.site/) 한 번 배포 성공. Sites #128, 배포 `appgdep_6b33bb538d088191ac7b3115b9808499`, 버전 `appgprj_6b2d26f0cf7481918311bfcdce778b81~appgver_7ba417a7f7848191a78ec78096af93fb`, Sites Git `0e6eebdea7f4bf520d3fb05199763207839526e3`. 배포 직후 custom 소유자 1명, 외부·그룹·편집자 0명. 공개 v0.0.3.49, Three.js GitHub, ASJ 앱은 변경하지 않았다.
- 재현 소스는 `~/Repository/wake-ride-unity/Build/WakeRide-Unity-62-source.zip` 543개 파일 SHA-256 `3959ce0ebb0bb76a7f07d934a22b4019f6221fd328ffd8d2e7355addb7b94235`. 구매 모델 원본과 변환본 제외. Sites 배포물의 활성 파일 11개는 검증한 로컬 빌드와 바이트 일치. 직전 v61의 해시 자원 유지. 이전 배포 #127과 v61 소스 보관.
- `Ride.Contact`와 `Ride.Tow`가 립 접촉 시각과 발별 착지, 부호가 있는 엣지 반력과 항력, 유효 여유 길이, 재결합을 처리한다. 관절 응답과 줄 처짐에 전달한다. 입력 42→43%에서 힐 베이직 팝 충격량의 상대 변화는 15.1%에서 0.43%로 감소했다. 보트 속도, 기본 점프와 조작은 유지한다.
- 사전 선택 글라이드는 립 전에 실린 힘에서만 추가 속도를 얻는다. 최대 입력 표본에서 베이직 / 미리 선택한 랠리 / 이륙 후 랠리의 이륙 횡속력은 7.50 / 8.24 / 7.50m/s, 착수 시 중심선과의 거리는 4.49 / 5.63 / 4.99m. S-Bend와 S-Mobe는 같은 진입과 양손 유지, 패스는 별도. 윌리버드 계열은 상체가 회전을 이끌고 데크가 뒤따르도록 했다. 복합기술에서 실제 블라인드로 착지하면 조향만으로 풀지 않고 다음 점프·기술·그립 변경이 접수될 때 회수한다. 일반 BSpin은 누르는 동안 유지한다.
- 측면은 화면 크기로만 표시할 줄 길이를 정한다. 1배에서 왼쪽에 선미, 중앙 오른쪽에 라이더가 출발한다. 라이더가 움직일 때마다 이동하던 훈련장 원점, 배, 웨이크와 카메라를 고정했다. 경기장의 부표와 전진 흐름은 유지한다. 확대 시 공중 동작이 잘릴 경우에만 세로 보정한다. 측면 웨이크 표시는 높이를 32%로 낮추고 흰 포말 폭을 좁혀 실제 능선 위치를 밝힌다. 지원 브라우저의 선택창·도크·주행·일시정지에 전체화면 제어를 제공하고 입력은 분리했다.
- `Tools/verify-flight.sh`와 Styles50 통과. 72종 1,020회, 170,118프레임과 51,196개 검사. v61과 810개 재생을 비교해 기술명·착지·상태·웨이크 수·스위치 결과가 같았고 46개 글라이드 경로에서만 시뮬레이션 기록이 달랐다. 립 접촉 648건, 윌리버드 864건, 블라인드 16쌍 및 후속 점프 48건 검사. 별도 시험 도중 웹 빌드의 임시 트랙 압축과 겹친 검사 한 건은 원본 복구 후 전체 재실행해 통과했다.
- Unity 390×690, 390×844, 844×390에서 7개 배율·양 방향 슬라럼 동안 시점 고정. 각 화면 2개 배율 총 114,804개 공중·착지 표본의 머리와 데크 경계 검사. Chromium 터치 에뮬레이션에서 남녀·마네킹과 양 방향 슬라럼 및 팝, 세로·가로 전체화면 전환 4단계 확인. iPhone 17 iOS 26.5 시뮬레이터의 WebKit에서 남성·마네킹 각각 19.8초 검사. HUD 콜백 남성 60.00Hz, 마네킹 58.89Hz. 마네킹 첫 실행 중 조향에서 253ms 간격 1회, 별도 재실행 59.85Hz 최대 42ms, 점프 구간 최대 18ms. 지연 원인은 확정하지 않았다. 실기기와 배포 주소에서 직접 플레이 검증은 하지 않았다. 근거는 `BuildLogs/Check62`에 있다.
- 다음은 실제 기기에서 측면의 두 웨이크와 양쪽 팝 식별, 조작 버튼 간섭, 글라이드 가속과 블라인드 유지 체감 피드백을 받는다. 공개판 변경은 별도 요청 때만 한다.

- **v0.0.3.62 · 고정 기준과 실제 접촉**. 보트 선미·웨이크 두 능선을 기준으로 카메라 이동과 라이더의 슬라럼을 구별한다. 유속과 시점, 줌 등으로 변하는 배경·물보라·눈에 보이는 줄 길이만으로 속력이나 장력을 판단하지 않는다.
  - 립을 빠져나가는 노즈, 앞·뒤 바인딩, 테일의 시간차와 팝을 함께 본다. 착수 때 각 발 바로 아래의 경사와 수면에 접근하는 속도, 첫 접촉과 무릎 흡수 순서를 나눠 기록한다. 스탠스와 진입 방향에 따라 달라지며 가려진 발의 순서를 단정하지 않는다.
  - 글라이드는 립 전에 실린 엣지와 횡속도, 반대쪽 능선에서 착수까지의 위치를 본다. 플랫이 필수 조건은 아니다. 윌리버드는 핸들과 상체, 골반, 데크의 회전 시차를 본다. 블라인드는 실제 손 교환과 착지 이후 남은 그립, 조향과 회수 시점을 구분한다.
  - 이번 검증은 게임의 계산·합성 화면에 한정한다. 측면 표시 높이 32%, 화면에 맞춘 견인 거리, 장력 및 충격량 추정값과 회전 시차를 실사 판정 기준으로 쓰지 않는다. 실사에서는 동일 조건 영상과 동기화된 하중·위치 센서로 따로 검증한다.

## 2026-12-29 23:07 KST · v0.0.3.63 작업 재개 계획

- 사용자가 계획을 승인했다. 사용자 부재 중에도 근거 조사부터 구현·비교·재검증을 반복하고 유의미한 개선이 끝난 뒤 최종 **본인 전용 개발 V2에 한 번만** 배포한다. 상용 v49, ASJ 앱, 회사 영역은 건드리지 않는다. 현재 배포는 v62 #128이다. 재개 시 이미 v63이 나갔는지부터 확인해 중복 배포를 막는다.
- 기본 Mac의 `~/Repository/wake-ride-unity`와 직전 v62 재현 압축본(아래 해시 검증 완료)이 기준이다. `~/Repository/wake-ride-lab`은 Sites 전용 Git이다. 측면 가까운 웨이크의 경사면 색·밝은 띠만 로컬에서 1차 조정했다. 전후 장면은 BuildLogs/Check63/side에 있다.
- 순서. ① 기존 wake-ride-mechanics.md와 실측·교습·실사 근거 대조 ② 엣지 반력·항력·횡속도·감속·로딩·재견인, 사선 립과 발별 팝·비행·착수·연속 컷 검증 및 보강 ③ 베이직부터 그랩·본, 롤·플립·텐트럼·글라이드·회전, 패스·블라인드·Wrap·복합기술과 프리셋 전수 검사 ④ 측면 9시 진행, 줌·화면비별 왼쪽 선미와 중앙 오른쪽 라이더, 고정된 장면, 앞쪽 웨이크 가독성, 훈련실 반영 ⑤ 입력 난이도 유지, 캐릭터·스탠스·시점·모바일·성능 회귀 대조 ⑥ 로컬 복구점과 ASJ 관찰·예외·실측 한계를 정리하고 마지막에만 배포한다. 실기기·센서 등 확인 불가 사항을 구분한다.

## 2026-12-29 23:29 KST · v63 로컬 통합 검사 진행 중

- **아직 배포 전**. 개발 #128(v62)에서 아래 계획을 진행했다. `wake-ride-mechanics.md` 5절에 영상 순서, 접촉·힘·회전, ASJ 관찰 예외와 참고 문헌을 남겼다. 측면 7개 화면비·7배율 계산과 Unity 세 가지 비율에서 114,804개 자세를 검사했다. 선미 수평과 웨이크 경계를 보정했다. 복귀 엣지, 힘과 속도, 립과 착지, 회전, 복합기술 중 팔꿈치가 꺾이는 문제를 수정했다. 조향 보조는 유지한다.
- 재개 시 먼저 Sites V2의 버전과 접근권한, Git HEAD를 확인한다. `~/Repository/wake-ride-unity/BuildLogs/Check63` 아래 ab/run.sh, proof.sh, mobile, browser.sh, phones.sh, stage.py가 로컬 검증과 배포 준비용이다. 남은 작업은 그랩+스핀 경계 추가 대조, 최종 통합 회귀·소스 패키지·Web 빌드·모바일 검증, 소유자 한정 개발판 최종 1회 배포, 내역 갱신이다. 상용 v49 유지.

## 2026-12-29 23:42 KST · 개발 V2 v0.0.3.63 · 단일 배포 완료

- [개발 V2](https://wake-ride-v2.parkjongsunfrankie.chatgpt.site/) 1회 배포 성공. Sites #129, 배포 `appgdep_6b33c663cd048191ab2baf0219647cb0`, 버전 `appgprj_6b2d26f0cf7481918311bfcdce778b81~appgver_cb7ddf591e688191a01136294bbcf6ab`, Sites Git `d5e6abca871ceef37a194954e8a965b484cf216e`. 배포 후 active와 custom 소유자 1명, 그룹·외부·편집자 0을 확인했다. 배포 파일 11개는 검증 빌드와 동일하다. 상용 v0.0.3.49와 ASJ 앱, Three.js, 회사 영역은 변경하지 않았다.
- 9시 방향으로 가는 측면 구도. 화면비와 줌에 맞춰 표시 줄 길이를 조정하고 물리 원호, 팝·착지 좌표는 유지했다. 선미·웨이크·마네킹 훈련실은 슬라럼에 따라 이동하지 않는다. 렌즈 기울기를 포함한 선체 원근 보정으로 배가 위로 향해 보이는 문제를 줄였고, 가까운 능선은 38.5%, 먼 능선은 32%로 표시했다. 좌우로 날아갈 때 수면 표시 보정이 급변하지 않게 했다.
- 물에 대한 속도, 엣지 반력, 항력과 줄이 공급하는 동력을 구분했다. 감속·재견인, 글라이드의 초과 속도, 복귀 시 데크 진행각을 보강했다. 최대 입력의 베이직 / 미리 선택한 랠리 / 이륙 후 랠리는 횡속력 7.50 / 8.21 / 7.50m/s, 착수 중심 거리 4.49 / 5.61 / 4.99m였다. 일반 주행 조향 보조와 준비 동작, 공중 입력 여유는 유지했다. 다리를 접고 펴는 시점에 맞춰 이륙부터 시작한 투웨이크 롤과 플립의 회전 속도를 소폭 조정했다. 스핀·핸들 패스의 시간은 유지했다.
- 기울어진 데크의 노즈·앞바인딩·뒷바인딩·테일 시차와 착수 중 회전 성분을 적용했다. 스위치 후 각 다리의 충격 흡수를 이어 주고 아직 닿지 않은 발의 착수 충격을 차단했다. 접촉만 비교한 단독 실험 7,296회 중 위 경계 사례 15건을 고쳤다. 정적 접촉 240개, 힘과 동력 48개, 중립 후 점프 20개, 회전 진행률 7천 표본을 검사했다.
- 보조팔·팔꿈치가 뒤집히는 구간을 인디 텐트럼과 블라인드, Cuffed, Wrapped FS 540, Moby Dick, 그랩+스핀 연계에서 보정했다. v62와 비교한 120Hz 수동 연계 192건의 월드 좌표 기준 최대 팔꿈치 이동이 48.84→32.46cm/틱으로 줄었고 35cm 초과가 5→0건이었다. 힐 뮤트에서 뒤늦게 BSpin 2회를 홀드한 표본은 15.74→16.81cm로 늘었다. 빠른 연계의 잔여 이동은 실제 조작 피드백 때 본다.
- 810가지 v62 대조(305,492틱·137,586자세)에서 프레임 수와 판정은 같았다. 착지 위치가 달라진 글라이드 계열 46건에서 최대 2.8cm 차이. 72개 스타일 대상, 1,020회/170,118프레임, 혼합 입력 144,000틱과 528쌍 445,436틱 비교 통과. 7개 화면비·7개 배율 계산, Unity 390×690·390×844·844×390에서 양쪽 슬라럼 42조합, 기본/최대 배율 114,804개 자세에서 데크와 머리 잘림이 없었다.
- 개인 Mac 복구본 `~/Repository/wake-ride-unity/Build/WakeRide-Unity-63-source.zip`은 템플릿 생성 후 다시 묶은 546개 파일이며 SHA-256은 `e89f3bf0f8af35c1e7ef4263a75be153762a31247520a6e643e37ab34c62fc52`다. 구매 모델 원본·변환본은 포함하지 않았다. 증거는 `BuildLogs/Check63`의 ab/{baseline,complete63}, *.world, lastreview.log, regression.log, styles.log, package-after.log, mobile, ios에 있다. v62 배포 #128과 복구본을 유지했다.
- 실제 Web v63 로컬 빌드로 1920×920에서 전면→측면→기본과 0.5×·3× 확대·슬라럼 점프를 검증했다. 모바일 Chromium 가로·세로 셀렉트·도크·주행·일시정지 전체화면, 남·여·마네킹 측면 확인에서 오류 0건. Mac M2 Pro 모바일 크기 780×1688에서 v62·63 28개씩 터치, 약 120Hz, 프레임 간격 p95 둘 다 10.5ms. iPhone 17 시뮬레이터 iOS 26.5 WebKit 402×874 남성·마네킹 19.8초씩 약 60Hz, p95 18/17ms, 25ms 초과 0. 실기기 성능, 실제 장력·압력 수치는 미검증이다.
- ASJ는 [관찰 근거](wake-ride-mechanics.md) 5절과 위 기준을 참고한다. 다음은 사용자 플레이 피드백이다. 추가 배포·상용 승격은 별도 요청 시만 진행한다.

## 2026-12-30 00:37 KST · v0.0.3.63 상용 승격과 후속 조사

- 사용자가 확인한 [개발 V2](https://wake-ride-v2.parkjongsunfrankie.chatgpt.site/) #129의 게임 파일 11개를 [상용](https://wake-ride.parkjongsunfrankie.chatgpt.site/) #92로 그대로 옮겨 1회 공개 배포 성공. 상용 버전 `appgprj_6b2cd2df79fc8191b0b1c82b131e18e5~appgver_f25ac796fc18819189830b93344732f3`, 배포 `appgdep_6b33d2e4aee081918e24b0c2122a5f29`, Sites Git `0abd123b00174324403f774de69678ddeb49b72c`. 직전 상용 #91(v0.0.3.49)은 복구 기준이다. V2는 소유자 1명 전용, 커밋 `d5e6abca871ceef37a194954e8a965b484cf216e` 그대로다. V2 비교용 페이지, 개인 소스·구매 모델 원본, ASJ 앱은 배포물에서 제외했다.
- 재빌드하지 않았다. 개발 Sites 커밋·로컬 웹 빌드·상용 배포 압축본의 v63 실행 파일 내용이 일치했다. 이전 상용 u49 파일은 열어둔 페이지의 지연 요청을 위해 남겼다. 승인된 빌드의 주소 분기로 상용에서는 DEV 표시가 숨겨진다. 실제 상용 URL은 Sites 성공 응답으로 확인했고 배포 후 별도 실기기 주행은 하지 않았다. 회사 작업, Three.js GitHub, ASJ 앱은 변경하지 않았다.

### 다음 작업 후보 · 조사만 완료

1. **구피 그랩과 스핀을 연결할 때 팔꿈치 확인**. `BuildLogs/Check63/ab/{original,updated}.world`의 192개 수동 연계 중 120Hz 한 틱의 팔꿈치 이동이 월드 기준 30cm를 넘은 3개가 v62와 v63에서 같았다. 구피 HS Tail 후 빠른 FSpin 180과 360은 각각 32.41·32.46cm(39틱, 잡는 팔), 구피 TS Mute 후 늦은 FSpin 360은 31.94cm(107틱, 핸들 팔)다. `Validation/Hand08/Grip63.cs` 58~105행의 8틱 그랩 후 15·27틱 또는 53·65틱 입력을 우선 재현한다. 몸통 이동을 제외한 팔꿈치 변화와 전면·측면 화면상 변위를 남녀·마네킹별로 착지 후까지 확인한다. 30cm는 사례 선별용이며 관절이 튄다는 확정 근거가 아니다.
2. **앞발이 먼저 닿을 때 착지 반응**. `Core/Ride.Contact.cs` 181~189행과 `Rider/BodyResponse07.cs`는 발별 하중을 적용하지만 `Rider/Driver07.cs` 165~171행의 기본 압축은 뒷발이 먼저다. `Rider/Stance07.cs` 128·180행에서 골반에도 반영된다. 기존 접촉 계산만 교체해 비교한 `BuildLogs/Check63/contact/false.csv` 6,000건 중 양발의 접촉을 계산한 5,955건을 재집계했다. 앞발 우선 512건(원웨이크 360, 알리 152) 중 103건은 시차가 1틱보다 컸다. 최대 10.06ms인 `probe.cs`의 n=65, jump, late=0부터 최종 빌드의 접수·무릎·골반 순서를 대조한다. 같은 입력 순간을 반복한 합성 실험이므로 실사용 발생률이나 화면 결함으로 해석하지 않는다.
3. **줄이 다시 팽팽해질 때 손과 로프가 함께 반응하는지**. `Core/Ride.Tow.cs` 43~55행은 추정 여유와 하중을, `Rider/Bridle07.cs` 95~112행은 표시용 거리와 처짐을 별도로 계산한다. Wrap 해제와 랠리·S-Bend에서 견인점–핸들 거리, 줄에 다시 힘이 걸리는 때와 팔의 반응을 같은 시간축에 놓고 확인한다. 측면의 화면상 줄 길이를 실제 계산에 넣지 않는다.
4. **모바일 실기기와 복귀 안정성**. v63의 iPhone 17 시뮬레이터 WebKit 기록은 남성·마네킹 각 약 20초, 평균 60Hz다. [Apple의 시뮬레이터 설명](https://developer.apple.com/videos/play/wwdc2019/418/)과 [Unity Web 메모리 안내](https://docs.unity3d.com/6000.0/Documentation/Manual/webgl-memory.html)를 참고해 iPhone Safari와 중급 Android Chrome에서 첫 로드, 10분 주행 전후의 프레임 간격과 입력 지연, 화면 회전·다른 앱에서 복귀, 동시 터치를 비교한다. `Tools/Web/host.js`의 포커스 복귀와 그래픽 자원 복구는 별개다. [MDN 테스트 방법](https://developer.mozilla.org/en-US/docs/Web/API/WEBGL_lose_context)으로 개발 환경에서만 WebGL 복귀를 검증한 뒤 [리소스 재생성](https://developer.mozilla.org/en-US/docs/Web/API/HTMLCanvasElement/webglcontextrestored_event) 또는 다시 불러오기 안내가 필요한지 판단한다. 장애를 재현한 상태는 아니다.
5. **릴리스 번호 정리**. 사용자 표시 버전은 `Menu.cs`의 v0.0.3.63이고 웹 자산 접두사는 `Tools/Web/version.py`의 u63이다. Unity 내부 `productVersion`은 `Assets/Editor/BuildRide.cs` 및 `BuildDesktop.cs`에서 0.56.0으로 고정돼 있다. 다음 빌드 전에 표시 버전·파일명·내부 번호의 매핑을 한 곳에서 생성하고 결과를 검사하는 방법을 검토한다. 현재 사용자 표기에는 영향이 없다.

ASJ 관찰 기준은 [운동역학 기록](wake-ride-mechanics.md) 5절을 이어간다. [발별 하중·보드 센서 현장 연구](https://pubmed.ncbi.nlm.nih.gov/39566519/)를 참고하되 영상의 최초 접수와 발별 하중 최고점을 구분한다. 팔꿈치는 화면·몸통 기준을 나누고 가림을 기록한다. 조사 뒤 코드 변경이나 추가 배포는 없었다. 다음 구현은 사용자가 요청하면 시작한다.

## 2026-12-30 01:09 KST · v0.0.3.64 개발·상용 배포 완료

- 최신 요청에 따라 이미 검증한 수정과 수동 Wrap 복귀를 먼저 양쪽에 한 번씩 배포했다. 개발 #130 `63aa1863f37bc30c75ac6106a93a6e3277887301`, `appgdep_6b33dadb8ba48191b015e4e0563ddfd9` 소유자 1인. 상용 #93 `e39c42c8819cddabc5ddb42b4e6a2037394544ea`, `appgdep_6b33db19f4248191a16ed8130e333a0b` 공개. 두 배포 모두 succeeded. Sites의 서로 다른 Git 커밋과 압축본이 같은 Unity 웹 빌드 11개 파일과 일치한다. u63을 열어둔 사용자의 지연 요청을 위해 그 파일은 남겼다. 상용에는 개발용 비교 페이지가 없다.
- Wrap 선택 후 기본 주행·단순 점프·Wrap 기술표에서 직접 고른 동작은 선택을 유지한다. 일반 FSpin·BSpin이나 그랩이 실제 성립한 성공 착지에서는 다음 주행을 Normal로 바꾼다. 입력이 같은 이름의 기술로 판정돼도 수동·지정을 구분한다. 꾹 누른 한 손·블라인드는 먼저 유지하고 놓아도 다시 감지 않는다. 두 모드의 페이지는 기억한다. 사용자가 좋다고 확인한 각 손가락별 기술+그랩 동시 입력을 그대로 유지할 것. 자동 기술 중 지정된 손과 늦은 입력은 기존 허용 범위를 따른다.
- `BuildLogs/Check64`에 근거를 보관했다. 432개 공중 스핀과 64개 팝 직전 입력, 24개 그랩과 24개 그랩·스핀, 72개 지정 Wrap, 지정 스핀에 그랩 추가 16건 등을 검사했다. 브라우저에서도 직접 Wrap 상태에서 Indy 후 Normal을 확인했다. 810개 비교에서 물리 해시·판정·착지 차이 0, 발별 착지 비교 6,000건의 기존 판정·궤적 유지. 앞발이 먼저 닿지만 골반 기본 반응이 뒷발 우선이던 512건을 바로잡았다. 69,227개 표시 표본에서 로프가 위쪽으로 5mm 넘게 처지는 사례가 518→0으로 줄었다. 구피 Tail·Mute 및 HS Nose·Mute 연계에서 팔꿈치 방향 급변을 줄였고 810건의 골반 기준 최대 틱 변위는 34.08→26.52cm다. 탭 후 늦은 스핀을 포함한 별도 검사와 모바일 장시간 검증을 이어간다.
- 화면 버전을 기준으로 웹 파일명·Unity 내장 버전을 만들고 빌드 후 확인한다. WebGL 컨텍스트 유실을 강제로 재현해 기존 다시 불러오기로 재시작했다. 일반 복귀는 입력 초기화와 기존 일시정지를 유지한다. 소스 `~/Repository/wake-ride-unity/Build/WakeRide-Unity-64-source.zip` SHA-256 `7775168614a4cb054dae403f12800fe45e24952e03c550f22ac6af3f480d3e73` 548개 파일 대조. 유료 모델 원본과 피팅 파일은 소스 압축에서 제외하므로 복원에는 별도로 보관한 구매 자산이 필요하다. Unity 소스와 배포물은 구분하고 이전 #129·#92와 v63 소스도 보존했다. ASJ 앱·회사·기존 Three.js GitHub 변경 없음.
- **v0.0.3.64 · 착지·줄·팔 관찰**. 물에 먼저 닿는 발, 실제 하중이 실리는 순간, 무릎과 골반의 압축을 별도로 보며 한 발이 수면에서 멀어지거나 가려지면 하중을 단정하지 않는다. 로프는 중력 방향, 보트 견인점·핸들 간 거리와 유격, 다시 당겨지는 시점 및 손의 반응을 분리한다. 회전 중 팔꿈치가 화면에서 크게 움직이면 흉곽에 대한 변위와 어깨·손목 동반 이동을 먼저 비교한다. Wrap 진입, 그립 해제, 착지 후 실제 다시 감는 동작을 구별하고 다이얼·기술명으로 추정하지 않는다. 게임 비교 자료이며 실제 영상·계측으로 판정 한계값을 검증하지 않았다.

## 2026-12-30 01:26 KST · v0.0.3.65 최종 배포와 사용자 피드백 대기

- 개발 #131 `bbf3fdf6870a21a718c6fae1c5dbae57cacce2fd` 배포 `appgdep_6b33dedde54c8191bd246b9bd3da37e1`는 소유자 1인, 상용 #94 `4b7616febda601b8885cec4061dd43036fbcc496` 배포 `appgdep_6b33df1bae488191a085bf6597cef3b3`는 공개다. Sites에서 각각 한 번씩 배포했고 둘 다 succeeded다. 두 환경의 Git 커밋과 업로드 압축본에서 검증한 Unity 웹 파일 11개와 일치하는지 대조했다. 이전 u64 정적 파일은 지연 요청을 위해 양쪽에 유지했다.
- 조작 피드백을 반영해 v64 중간 배포 후의 실제 재현 문제 두 가지를 v65에 묶었다. 사용자가 좋다고 확인한 그랩과 기술 동시 누르기, 순서대로 누르기, 그랩 유지와 조작 시간을 그대로 둔다. `Ride.Input.cs`와 `Ride.Water.cs`가 먼저 들어온 그랩을 건너뛰고 실제 스핀 방향을 확인한다. Wrap에서 점프 후 이륙 전 반대 스핀과 그랩을 함께 예약해도 그랩 접수 순서 때문에 반대 방향으로 다시 감지 않는다. 같은 방향이면 감은 줄을 풀면서 도는 동작을 살리고 반대면 풀고 회전한다. 기본 주행·단순 점프·지정 Wrap 유지와 일반 스핀·그랩 착지 후 Normal 복귀는 v64 기준을 유지한다.
- `LivePose.cs`와 `Limb07.cs`에서 토사이드 Mute를 탭한 뒤 늦게 FSpin을 넣는 전환의 그랩 팔과 손목을 이어준다. 기본 스핀에만 추가한 손목 복귀 보정은 롤·지정 루트·다른 손에 적용하지 않는다. 팔꿈치만 손보면 일부 손목 튐이 남아 손목까지 적용했다. 특정 프레임의 화면 이동은 후보 비교에서 최대 약 2.6px 늘었지만 큰 급변은 줄었다. 게임 내부 120Hz에서 한 틱당 30cm를 넘는 팔꿈치 변위가 576개 연계 중 22→0, 별도의 524개 입력 시점 비교에서 팔꿈치 또는 손목이 기준을 넘던 92→0이었다. `Validation/Hand08/Grip63.cs`에 늦은 스핀과 손목 회귀 검사를 남겼다.
- `Validation/Controls/Dial46Tests.cs`의 1,152개 이륙 전후 순서 조합과 576개 동시 입력 착지가 통과했다. v64 및 v63 각각 810개 비교에서 궤적 해시·판정·프레임·착지 위치 차이 0, 스타일 51,196개 검사와 144,000틱 혼합 입력 통과. WebGL 보트 시점에서 Wrap BS → Mute와 FSpin → 착지 후 Normal 확인. 화면 회전·백그라운드 복귀와 Chromium 강제 컨텍스트 손실 후 재시작 확인. 재시작은 이전 판 이어하기가 아니다. 근거는 `BuildLogs/Check65`, `BuildLogs/Check64/{arm/post,ab,dialcases,simultaneous,android,ios,ios_long,mobile}`에 보관했다.
- v64 장시간 주행은 iPhone 17 시뮬레이터 WKWebView에서 607초 92회 평균 59.82Hz, Android API 36 에뮬레이터 WebView에서 631초 96회 평균 56.14Hz. 두 환경에서 반복된 점프·그랩 입력 누락이 없었다. v65는 각 3회 약 20초 단기 재검사로 iOS 남성 59.80Hz, 마네킹과 Android 여성은 여러 작업 동시 실행 시 53.07Hz와 52.20Hz였다. iOS 마네킹의 최장 프레임 간격 490ms는 단독 재검사에서 재현되지 않았고 단독 평균은 각각 59.90Hz와 60.00Hz였다. 엔진과 브라우저 쪽에서 기록한 값으로 화면 표시 속도나 실물 휴대폰의 체감 보장은 아니다. 실기기 Safari·Chrome의 긴 사용 시 발열·복귀·멀티터치 품질은 사용자 피드백으로 남긴다.
- 소스는 Mac `~/Repository/wake-ride-unity/Build/WakeRide-Unity-65-source.zip` SHA-256 `17d21ee05e61ac01c25553e9eb440440eac64ee954f0dd20ae66eab9e2ec4a79`에 548개 파일을 대조해 보존했다. 유료 원본·피팅 파일은 별도 보관이며 복원할 때 필요하다. 사이트 Git에는 웹 배포물만 있다. v64 소스와 개발 #130·상용 #93으로 되돌릴 수 있다. 개인 ASJ 앱, 회사 소스와 기존 Three.js GitHub는 변경하지 않았다. 점검용 기기와 서버는 종료했다. 추가로 재현된 수정 대상은 없어 여기서 멈춘다. 이후 실사용 피드백이 오면 환경, 시점, 스탠스, 조작 순서와 홀드 시간을 먼저 대조한다.

## 2026-12-30 08:47 KST · v0.0.3.66 블라인드 착지와 글라이드 시선

- 개발 #132 `d8600a7c07fce7590f1ab41da3b628bf4693a559` 배포 `appgdep_6b34465696708191af557fa3fdf1d68a` 소유자 1인, 상용 #95 `9cc34cb4a2231dc12dbca4bb25f9fa488bb8bdc5` 배포 `appgdep_6b34467ef7c481919bebb44e81c6c815` 공개. Sites에서 각각 최종 1회 성공. 웹 실행 파일 11개가 양쪽 모두 로컬 빌드, Git과 배포 묶음에서 바이트 단위로 일치한다.
- HS·TS Roll to Blind, Tantrum to Blind, Indy Tantrum to Blind, Hoochie to Blind는 기본 블라인드로 통일했다. 단축 버튼, 직접 조합, 예약, 점프 후 입력과 기술표에 적용한다. 기술표에서 Pass를 명시하면 패스로 유지한다. Crow Mobe, Blind Judge, KGB 540, Moby Dick 540은 짧게 누르면 패스, 0.18초 이상 누르면 마지막 패스를 생략한다. Crow는 FS 노패스, 나머지는 BS 블라인드로 남는다. 복합기술은 버튼을 놓고 조향해도 유지하고 다음 점프·기술·그립 변경에서 해제한다. 단독 스핀과 Wrap 고유 경로는 기존대로다. 손목이 뒤 허리에서 돌아오는 구간에 그립을 이어줬다. 조작법에서 기술 선택, 연속 스핀과 그랩 설명을 정리하고 기술표의 전체·파생은 All·Combo로 통일했다.
- 배트윙은 어깨가 열리는 방향을 고개가 살짝 뒤따른다. 첫 시험에서 턱이 따라 내려가는 현상이 보여 중력 방향 성분을 줄였다. 후치 계열은 그랩에 맞춰, S-Bend·S-Mobe·양방향 313은 몸의 회전을 뺀 남은 각도에 비례해 반영한다. 머리 보정 유무를 비교한 9,354프레임에서 다른 관절·데크·핸들 차이 0. 기본 랠리 양 엣지는 시선도 동일하다. 정점 배트윙 최대 14.75°, 후치 6.71°, S 계열 4.33° 변화. 패스 중간과 블라인드 착지 자세는 별도 유지한다.
- v65 대비 810건 궤적·결정·착지 위치 동일, 63개 경로, 528쌍 비행 458,334틱, 180건 복합 착지 입력과 180건 Crow 후속, 1,152건 Wrap 동시 입력, 글라이드 정점 216건과 배트윙 162건, 스타일 51,196개 검사 통과. 한글 208자와 85행 기술표 확인. 로컬 WebGL에서 PC 및 모바일 에뮬레이션으로 메뉴와 주요 입력을 확인하고 보트 시점으로 배트윙 전후와 후치를 확대 검토했다. 휴대폰 실기기 확인은 별도다. 구피에서 후속 Tail·Method·Melon 해제 중 손목 최대 0.336m/틱 이동이 일반 패스 대조군에도 있던 현상이라 별도 기록한다. 실사용자 피드백 대기.
- Unity 원본은 Mac의 wake-ride-unity에 유지한다. 원본 에셋을 제외한 Build/WakeRide-Unity-66-source.zip SHA256 `2317fe470cd410b6e6ac88a2c5ff314f0fe0b8d4727cd3471cd6961a0e2d15ec` 550개 파일을 대조했다. Sites의 Git에는 웹 실행 파일만 있다. ASJ 앱·회사 프로젝트·기존 Three.js GitHub 소스는 변경하지 않았다.

## 2026-12-30 09:22 KST · v0.0.3.67 글라이드와 블라인드 복귀, 측면 카메라

- 개인용 Sites 개발 #133 `eef9ac121f1d9e1de9993c09378b87399154e724` 배포 `appgdep_6b344e8ab94c81918a17ea842aecb35c` 소유자 1인, 공개 상용 #96 `6249fe6b50cee0aa006a80b9cfd645f225cfd610` 배포 `appgdep_6b344ead7fc481918f3fbbfb8221d0d3` 각각 1회 succeeded. 같은 WebGL 빌드 11개 파일을 양쪽 패키지와 대조했다. ASJ 앱과 회사 저장소는 변경하지 않았다.
- 복합기술 자동 유지 상태는 기존 입력에 더해 다음 웨이크 진입과 준비!에서 종료한다. 착지한 경사면, 일반 조향, BSpin 직접 홀드는 구분한다. 멈춘 준비 화면은 이동 시계를 유지하고 손 교환과 어깨 복귀만 진행한다. 착지 98개 웨이크·26개 평지, 16개 직접 홀드와 자동 복귀 54건, 일반 주행 수렴 1,566프레임을 확인했다.
- 배트윙 앞무릎 접힘과 골반·데크 간격을 조정하고 세 번째 프리셋의 해제 각도를 줄였다. 윌리버드 계열 4종은 몸을 잠깐 눕히고 두 발을 진행 반대 방향으로 뻗었다가 기존 회전으로 복귀한다. S-Bend는 이륙 장력과 추가 횡속도로 활강 중 회전을 앞당기고 S-Mobe는 첫 회전에서 같은 데크 접힘을 공유한다. 313 양방향은 패스 중심으로 회전력을 집중한다. 계산된 견인 하중을 글라이드 신전과 회수에 반영했다. 후치 계열은 힐 그랩 후 뻗고 Hoochie to Blind는 앞 팔꿈치가 갑자기 뒤집히던 문제를 해결했다.
- 보트 시점 v66/67 수동 S-Bend, 윌리버드, 배트윙을 직접 비교하고 TS Roll to Blind 착지 후 주행과 준비 복귀도 확인했다. 측면 확대 시 관람석 차양의 근거리 가림을 390×663 2배로 재현하고 측면 주행만 near 1m로 수정했다. 125프레임씩 대조한 결과 가림은 사라졌다. 사용자 기기에서 본 정확한 노란색은 확인되지 않았고 정상 부표는 유지한다.
- v66/67 810개 경로 305,492틱의 위치·속도·장력·시계·입력 잠금 및 판정 해시 동일. 별도 전체 상태 차이는 S계열과 양방향 313의 회전 채널 12개 시범에 한정했다. 63개 경로, 72개 데모, 스타일 51,196검사, 새 견인력 비교 328개, 배트윙 162개, 윌리버드 72개, Hoochie to Blind 144개, 가상 브라우저 5개 플레이 통과. 실제 휴대폰 테스트는 미실시. 다음은 실사용자 피드백 확인.
- 전용 Mac 로컬 `~/Repository/wake-ride-unity/Build/WakeRide-Unity-67-source.zip` SHA-256 `47f0b9842a9e81e097b0095ac118adba8528211df9ce4344bc25ee9a3b798603`. 현재 소스와 552개 파일 일치, Licensed 원본 제외. Sites 원격에는 실행 파일만 올린다. 전용 검증 자료는 `BuildLogs/Check67`, 브라우저 화면은 `BuildLogs/Check64/mobile/67-*`.
- **v0.0.3.67 · 글라이드의 장력과 회전 순서**. 팝부터 신전, 정점, 데크 회수, 패스, 재그립까지를 구분한다. 랠리류의 길게 뻗는 구간은 손·어깨와 골반·양발의 상대 운동으로 보고 데크 높이만으로 판정하지 않는다. 윌리버드는 앞손·어깨가 선행하고 발이 관성으로 진행 반대로 뻗는 짧은 구간과 뒤이은 텐트럼 회전을 분리해 본다. 배트윙은 낮은 발 쪽 무릎 접힘, 높은 쪽 다리 신전, 골반과 데크 간격을 함께 본다. 정면 투영에서 잰 각도를 실제 3차원 관절각과 구분한다.
- S-Bend의 머리 위 양손 회전과 S-Mobe의 이어지는 반대 패스, 313의 활강 후 허리 패스를 구분한다. 같은 착지 면을 벗어나는 시점과 다음 웨이크 진입, 블라인드를 풀고 손을 다시 잡는 시점을 각각 기록한다. 준비!에서의 해제는 게임 규칙이다. 참고한 [S-Bend 설명](https://www.wake.sg/s-bend-2/)과 [Raley to Blind 보트 강좌](https://www.wakeboardingmag.com/blog/how-to/higher-learning-wakeboarding/2000/04/02/the-raley-to-blind/)에서 케이블과 보트의 견인 조건을 구분한다. 새 실사 동영상 프레임 대조는 하지 않았다. 장력·타이밍·관절값은 게임 추정치이며 실사 판정 임계치가 아니다.


## 2026-12-30 11:45 KST · 웨이크보드 바이블 초판과 근거 검토

- 사용자 기준. 직접 타며 느낀 감각은 검증 질문으로 보관한다. 실측·일반 역학·교습·경기 관찰·스타일·가설·게임 연출을 분리한다. 스노보드, 스케이트보드, 서핑 외에 BMX·MTB·모터크로스·공중제비 등에서도 진입, 면의 지지, 신전과 회전, 회복의 근거를 찾고 장비와 외력 차이를 명시한다.
- [기준서](/Users/parkjongsun/Repository/codex-personal-context/projects/wakeboard-domain.md)와 [대조표](/Users/parkjongsun/Repository/codex-personal-context/projects/wakeboard-domain-index.md)에 보트 웨이크보드의 핵심 개념과 ASJ 관찰·판단·실제 동작 재현의 경계를 정리했다. v67 압축본 C# 100개 일치, 시범 85개 ID 대조와 과거 설명 차이 5건, 기존 실사 원장 122행의 근거 연결을 확인했다. 과거 영상의 신규 프레임 재판독은 하지 않았다.
- ASJ 지식 규칙 6종을 합성 입력 9건으로 대조했다. 가림과 약한 엣지, 정상·부정문과 지연 표현의 혼동 후보를 기록했다. 전체 분석 경로와 사용자 노출은 미검증이다. 제품 코드·배포·공개 범위 변경 없음.
- 다음에는 새 근거를 원장의 관찰과 연결해 반례와 적용 조건을 함께 갱신한다. 우선 동일 조건 기본 점프와 엣지 가림 사례, 손 교환을 확인할 수 있는 연속 장면부터 본다.
- 개인 Git 기준 56b753b (main과 origin/main 일치). 기존 v0.0.3.67 및 ASJ 앱 상태 유지. 근거별 한계와 종목 간 적용 범위는 위 두 문서를 우선한다.

## 2026-12-30 · 웨이크보드 바이블 후속 보강 (개인 main b5cdcf2)
- 후속 기준. [추진과 견인](/Users/parkjongsun/Repository/codex-personal-context/projects/wakeboard-domain.md#진입-속도는-어디서-얻고-이륙-뒤에는-무엇과-연결되는가)에서 내리막의 중력, 이동하는 파면, 평탄한 수면의 보트 견인을 나눴다. 보트는 라이더를 끌고 웨이크도 만든다. 물에 대한 활주 속도와 능선에 대한 접근 속도, 이탈 후 남는 줄의 힘을 구분한다.
- [바인딩과 접촉](/Users/parkjongsun/Repository/codex-personal-context/projects/wakeboard-domain.md#발을-고정하지-않아도-보드가-따라오는-이유). 견인과 발 고정을 별개 조건으로 본다. 보트 웨이크스케이트의 알리·투웨이크와 비교해 무릎으로 당긴 경우와 올라오는 데크에 공간을 내준 경우를 구분한다.
- [장력과 스윙](/Users/parkjongsun/Repository/codex-personal-context/projects/wakeboard-domain.md#장력을-쓰는-스윙). 골반·허리의 스윙 체감을 일반 스핀, Wrapped BS 360° 후반, HS FS Melon 360° 교습과 대조했다. 바의 이동, 골반의 접근과 회전, 흉곽과 골반의 상대 회전을 따로 본다. 교습 단서로 기록하고 모든 기술의 고정 순서나 척추 회전의 실측으로 해석하지 않는다. 개인 main a13902f. 제품 변경 없음.

## 2026-12-30 · ASJ 웨이크보드 바이블 후속 검증
- 개인 Git main `326c49b` 푸시와 원격 확인 완료. [바이블](/Users/parkjongsun/Repository/codex-personal-context/projects/wakeboard-domain.md) · [근거, 반례와 게임 조치 순서](/Users/parkjongsun/Repository/codex-personal-context/projects/wakeboard-domain-evidence.md). 사용자 본인이 탄 아마추어 영상은 유사한 선수 원자료 탐색용 색인으로만 쓴다. 모범 자세·시각·판정 기준으로 옮기지 않는다. 시범, 교습, 센서 연구의 표본과 질문을 구분한다.
- 기존 미연결 65행 중 핵심 장면 9, 관련 장면 15, 영상 색인 4, 문헌 33, 부분 4. S-Bend 복수 선수 연속사진, 보트 기본 점프와 테일 그랩, 립 통과와 실제 지지, 마무리와 패스 구분. Sander 등의 웨이크보드 계측 표본은 아마추어였다.
- v0.0.3.67 수치 대조에서 트립 진행축과 데크축 차이, 립 경계에서 부하 불연속, 손바꿈과 기록의 불일치를 우선 검토 대상으로 남겼다. ASJ c755d6f 합성 반례는 거짓 역위 필드명, 가림·약함, 지연 부정 및 의도 구별. 실제 사용자 영향 미확인. 게임·ASJ 코드, 빌드·배포 변경 없음. 별도 승인 전 구현하지 않는다.

## 2026-12-30 · Wake Ride 개발판 v0.0.3.68
- 개인 Git main 1fd5a1c 원격 확인. [검증 기록](/Users/parkjongsun/Repository/codex-personal-context/projects/wakeboard-domain-evidence.md#개발판-v00368의-재검증)과 [운영 이력](/Users/parkjongsun/Repository/codex-personal-context/projects/wake-ride.md). V2 소유자 전용 #134만 한 번 배포 성공. 공개판 v0.0.3.67 #96 그대로. ASJ 앱과 서버 미변경.
- 진행축과 데크축·팝 경계·상승 중 수면 접촉과 착수·손 교환 관찰 구분. 810경로 305,492틱 기존 궤적과 조작 해시 일치. 85시범 1,020건과 수동 408건, 스타일 51,196검사. 실사 판정에 게임 수치 사용 금지.
- 실제 녹화 3건에 화면 전체 갱신 지연 관찰. 모바일 웹 렌더 밀도·브라우저 주기·배경과 물의 단계별 반응만 조정. 로컬 WebGL·모의 해상도 확인, 같은 아이폰 실제 성능 미확인. 향후 화질 우선과 성능 우선 선택 검토, 설정 미추가. 새 요청 전 상용 승격 없음.

## 2026-12-30 · Wake Ride v0.0.3.69 모바일 프레임

- 개발 V2 #135 소유자 전용·상용 #97 공개, 각각 1회 배포 성공. v68 포함. 개인 Git main 3dca67b. [기기별 측정](/Users/parkjongsun/Repository/codex-personal-context/projects/wake-ride-performance.md) 및 [운영·ASJ 기록](/Users/parkjongsun/Repository/codex-personal-context/projects/wake-ride.md).
- 로프 후보·문구·수면의 불필요한 연산 축소, 모바일 연속 지연 때 배경 후처리 완화를 앞당김. v69 25ms 초과 공중 갱신 간격은 iOS 모의 0/1292, Android 가상 기기 시스템 WebView 2/1293. 궤적과 입력 회귀 통과. ASJ는 화면 전체 프레임 반복과 실제 선수 동작 정지를 분리. v68 이전 아이폰 녹화 3건의 지연이 새 버전에서 해소됐는지는 실기기 검증 전까지 미확정. 별도 요청 전 재배포 없음.

- 2026-12-30 Wake Ride v0.0.3.70 개인 개발판만 Sites #136 소유자 전용 배포. 상용 #97 v69, ASJ 코드 그대로. 성능 요약 자동 기록은 개발 사이트에서만 사용하며 별도 녹화 불필요. 실기기 확인 요청 시 Sites의 DB segments에서 qa를 빼고 iphone 최신 주행을 비교. 32회 점프 시뮬레이터 평균 60Hz, p95 17ms 양쪽 동일. 실제 아이폰은 아직 미검증. 개발판 public과 Worker D1을 공개로 복사하지 말고 상용은 WAKE_TELEMETRY 없이 별도 빌드. ASJ 실사 기록과 게임 지연 구분. codex-personal-context 035eaa4f79506976c241c8cef1b3a5c9bb81a27d projects/wake-ride.md, projects/wake-ride-performance.md 참고.

- 2026-12-30 Wake Ride 개발판 v70 첫 아이폰 실기기 두 판 측정 완료. 여성 경기장 공중 42.8Hz, 마네킹 훈련실 59.7Hz. 준비 중에도 차이가 있어 동일 환경에서 렌더링과 모델을 분리할 필요가 있다. GPU 원인 미확정, 코드 변경·배포 없음. codex-personal-context 17019719610a2d84d36d58b7a24b1e0c96434e5b projects/wake-ride-performance.md 참고.

- 2026-12-30 Wake Ride v71 개발 V2 소유자 전용 #137 배포. 상용 #97 v69 유지. 모바일 지속 지연 시 수면과 반사만 70% 폭·높이로 계산하고 q3 기록. Mac 고부하 GPU 중앙값 3.592→2.747ms, 물리와 입력 유지. 배포 파일 일치 및 QA 1행 확인. 이후 사용자 요청 시 실제 iPhone 여성 전면 v70 대비 v71 구간 비교, qa 제외. 상세는 codex-personal-context/projects/wake-ride-performance.md와 wake-ride.md 참조.

- 2026-12-30 16시 30분 Wake Ride v71 사용자 아이폰 실측. 여성 보트 시점 공중 v70→71 갱신 41.7→51.6Hz, 25ms 초과 29.5→2.9%. 다음 분리 조사 후보는 착지와 일반 주행. 게임 변경·배포 없이 실측 비교만 기록. codex-personal-context/projects/wake-ride-performance.md 참고.

- 2026-12-30 16시 48분 Wake Ride v0.0.3.72 소유자 전용 개발 V2 #138 1회 배포, 상용 v69 #97 유지. 수면·착지·HUD·터치 버퍼 개선. Mac 고부하 GPU 중앙값 약 7.5% 감소, 공중·착지 콜백 평균은 증가. Safari 시뮬레이터 각 3,112회 갱신, 두 버전 약 60Hz. 실제 배포 파일과 계측 QA 확인. 다음 아이폰 실측에서 v71 대비 착지·일반 주행·공중 지연 비교, QA 제외. 수면 효과로 접수 시각을 판단하지 않음. ASJ 코드 변경과 실사 검증 없음. codex-personal-context/projects/wake-ride.md, wake-ride-performance.md 참조.

- 2026-12-30 17시 29분 Wake Ride v72. 아이폰 여성 53.94Hz, 마네킹 59.18Hz. 데스크탑 여성 59.65Hz. 모바일 19회 중 16회 기술명 첫 기록 시 28~40ms, 데스크탑 0/2. 13건은 팝 이전. 터치 시각·실제 표시 시각은 미측정. 다음은 입력과 프레임 경계 분리. 배포 변경 없음. codex-personal-context/projects/wake-ride-performance.md 참조.

- 2026-12-30 17시 45분 Wake Ride v73 개발판 소유자 전용 #139 7d0cb19, 공개 v69 #97 유지. 터치 중복 작업, 이륙·착지 수평 보간, 모바일 지연시 표시 최대 한 틱 분산. 2880회 물리·착지 불일치 0, 시뮬레이터와 데스크톱 확인. 다음은 v73 아이폰 실사용 D1 timing_ms의 입력·문서·Update 간격 비교, qa 제외. ASJ는 보간을 실제 접촉으로 판단하지 않는다. projects/wake-ride.md, projects/wake-ride-performance.md 참조.

- 2026-12-30 17시 53분 Wake Ride v73 실사용. 첫 기술 프레임 25ms 초과 아이폰 터치 17/17, 데스크톱 키 0/20. 전체 중앙값 33ms와 17ms, 아이폰 입력 읽기 이후 0~1ms. 터치 시 갱신 간격과 경기장 지속 부하를 분리할 것. 확인만 했고 배포는 개발 #139, 공개 #97 유지. projects/wake-ride-performance.md 참조.

- 2026-12-30 18시 15분 Wake Ride v74 개발 V2 소유자 한정 #140 배포. 상용 v69 #97 그대로. iOS 터치 입력 분리, 수면 합성과 관중석 최적화. 시뮬레이터 전면에서 전체 삼각형 수 약 6% 감소, 평균 동기 대기 포함 8.85→8.59ms, p95 11ms 유지. 실기기 미확인. D1 offset 693부터 QA 제외, timing_ms 34개, 첫 터치와 입력 없는 체공을 비교. 개인 기록 c5b65b0 projects/wake-ride-performance.md 참고.

- 2026-12-30 18시 43분 Wake Ride v74 실기기 확인. 여성 약 55.19Hz, 마네킹 59.41Hz. 기술 첫 프레임 중앙값 34ms, 새 누름 35개 중 34개 25ms 초과. 개발 #140 공개 #97 유지. 개인 기록 28318b4 projects/wake-ride-performance.md, 다음 offset 842 확인.

- 2026-12-30 19:00 KST Wake Ride V2 v0.0.3.75 #141 본인 전용만 배포, SHA ff5a560, 상용 69 #97 유지. iOS 시뮬레이터 전면 TS Front Roll·HS Tantrum 자동 16~17ms, OS 탭 26~31ms 후 7~8ms. 웨이크 진입 전 표시 간격 보정과 화면 뒤 선체 렌더 생략. 아이폰은 개발판 /?compare=1로 여성 4회 자동 후 같은 시점·기술 수동 비교 대기. D1 offset 843부터 qa 제외, timing_ms[34] 및 [35..37] 비교. projects/wake-ride-performance.md 참조.

- 2026-12-30 19:06 KST Wake Ride v75 개인 개발판 iPhone 직접·자동 대조 완료. D1 844~946, 여성 전면 1× 자동 4회/직접 6회. 누른 프레임 간격 중앙값 19.5/29.5ms, 4개 간격 합 72/96.5ms. 이륙~하강 25ms 초과 50건 모두 새 누름 없음. 앱 물리 변경 근거 없음. 코드와 배포 그대로. projects/wake-ride-performance.md 참고.

- 2026-12-30 19:25 KST Wake Ride V2 v0.0.3.76 #142 본인 전용만 배포. Sites 84de8491e, 라이브 69 #97 유지. 모바일 수면 색상 계산 약 19% 절감, 기술 진입 지연 시 한시적 추가 표시 분산 최대 4.17ms. iPhone 입력 재생 이동 변화 RMS 16.5% 감소, 실기기 속도 개선 폭은 확인 대기. 개발판 /?compare=2 여성 12회 자동 이후 D1 offset 947, q3·4·5, qa 제외. projects/wake-ride-performance.md 참조.

- 2026-12-30 19:30 KST Wake Ride v76 실기기 한 세션 분석만 진행. 자동 12회·직접 6회, q4 공중 56.28·56.23Hz, 25ms 초과 1.99·2.66%. q4 유지 권장. 새 누름 없는 49ms 갱신 지연이 남고, 33ms 초과 기술 진입 추가 보정은 이번 실행에 해당 없음. 다음 조회 offset 1142, projects/wake-ride-performance.md 참고.

- 2026-12-30 19:48 KST Wake Ride 개발 V2 v0.0.3.77 #143 본인 전용 배포. Sites 3c3b9e66a, 상용 v69 #97 유지. GPU 타이머 및 완료 표식과 Unity 콜백 밖 대기를 분리. 물·HUD 중복 작업을 줄이고 화질·입력·물리 유지. Mac GPU 중앙값 3.15→3.16ms. 아이폰 /?compare=3 여성 8회 자동 후 직접 터치, D1 offset 1143부터 qa 제외, timing_ms[34,38,43~45,59] 확인. projects/wake-ride-performance.md 참조.

- 2026-12-30 20:03 KST Wake Ride v77 소유자 개발판 #143 아이폰 분석만. 자동 12 직접 8, 동일 전면 여성 q4 TS Front Roll 자동 55.31Hz·3.38%, 직접 51.45Hz·6.91%가 25ms 초과. 공중 지연 60/64건은 Unity 콜백 밖 20ms 초과, GPU 표식은 관찰 115개 모두 다음 호출에 완료. 측정 끔 자료 없음. 다음은 /?compare=3 자동 8회, D1 offset 1354부터. projects/wake-ride-performance.md 참조.

- 2026-12-30 20:14 KST Wake Ride V2 v77 #143 아이폰 비교 3 완료. 여성 q4 자동 8회, 표식 끔·켬 공중 57.28·55.56Hz, 25ms 초과 8/307·9/297. 17건 모두 콜백 밖 대기 20ms 초과. GPU 완료 표식이 지연 주원인이라는 근거 부족. 추가 측정 요청 및 코드·배포 변경 없음. 다음 별도 요청 시 D1 offset 1446. projects/wake-ride-performance.md 참조.
- 2026-12-30 20:41 KST Wake Ride 개발 V2 v0.0.3.78 #144 소유자 전용 1회 배포 확인. 모바일 접근 시작·공중·연속 지연 표시 보정, 물리·조작·화질 유지. v77 터치 간격 재생에서 이동량 변화 RMS 30.8% 감소, 시뮬레이터 8회 착지. 사용자 아이폰 직접 확인 후 D1 offset 1447부터, QA id 1447 제외. 상용 v69 #97 유지. projects/wake-ride.md 및 projects/wake-ride-performance.md 참조.
- 2026-12-30 20:51 KST Wake Ride v78 개발 #144 실기기 확인. 여성 아이폰 22회 1배 57.35Hz·1.5배 52.39Hz, 데스크탑 10회 59.98Hz 공중 갱신. 아이폰 양 배율 개선 체감, 1.5배 짧은 지연 반복이 남음. 기본·전면 모두. 상용 #97 유지, 추가 코드·배포 없음. 다음 별도 요청 시 D1 offset 1732. projects/wake-ride-performance.md 참조.
- 2026-12-30 21:12 KST Wake Ride V2 v0.0.3.79 #145 소유자 전용만 배포. 확대 재질 처리·터치 조회·비행 표시 보정, 기존 물리와 조작·화질 유지. 실기기 별도, 터치 지연 개선은 미확인. D1 67필드 offset 1733부터, QA 1733 제외. 상용 v69 #97 유지. projects/wake-ride.md 및 projects/wake-ride-performance.md 참조.

- 2026-12-30 21:25 KST Wake Ride v79 아이폰 22회 직접 주행 확인. v78 대비 1배 57.35→57.08Hz, 1.5배 52.39→53.42Hz. 확대 시 짧은 지연 약 29% 유지. 입력과 겹친 긴 갱신도 유지. 조치·배포 없음. D1 offset 1934 이후. projects/wake-ride-performance.md 참조.
- 2026-12-30 21:48 KST Wake Ride V2 v0.0.3.80 #146 소유자 전용만 배포. 프레임 선예약·일시 정지 수면 재사용·터치 직후 계측 경감. 물리와 조작·화질 유지. 아이폰 실기기 1.5배→1배 새 확인 전이며 D1 71필드 offset 1935부터 QA id 1935 제외. 상용 v69 #97 유지. projects/wake-ride.md 및 projects/wake-ride-performance.md 참조.
- 2026-12-30 21:54 KST Wake Ride v80 실제 아이폰 비교만 진행. 전면 공통 기술 1.5배 54.88→57.09Hz, 1배 55.82→56.54Hz. 진입 시 누름 프레임과 기본 1.5배는 개선 미확인. 초반·후반 순서 효과 분리 필요. v80 개발·v69 상용 유지. 다음 D1 offset 2144. projects/wake-ride-performance.md 참조.
- 2026-12-30 22:18 KST Wake Ride V2 소유자 전용 v81 #147 배포, 상용 v69 유지. 보이지 않는 수면 및 터치 계측 부하 저감, 시범 재사용. 시뮬레이터 309초 48착지·평균 60Hz, OS 탭 4회 모두 27ms. iPhone 실기기 갱신 개선은 미확인. 시간 71~76, D1 offset 2145 이후 확인. projects/wake-ride-performance.md 참조.
- 2026-12-30 22:28 KST Wake Ride v81 아이폰 여성 48점프 비교. 1.5배 전면 v80과 유사, 기본 후반에 짧은 지연 재발, 1배 안정. 터치 포함 갱신 지연 잔존. segments 2573까지 비교만 완료. 상세는 codex-personal-context/projects/wake-ride-performance.md.
- 2026-12-30 22:53 KST Wake Ride V2 private v0.0.3.82 #148 21507fc85b38eb9be46512d3c0d56c8de402ec4a. 기본 확대 수면, 연속 주행 처리·터치 안전영역 최적화. 상용 v69 #97과 ASJ 유지. iPhone v82 실측은 segments 2573 이후 여성 1.5배 시점 교대로 검증. projects/wake-ride-performance.md 참조.
- 2026-12-30 23:01 KST Wake Ride V2 v82 iPhone 여성 42점프, segments 2574–2954. v81과 각 25회 매칭 시 기본 확대 짧은 지연 17.79→24.55%, 전면 8.68→10.98%. 후반 기본 1.5배 없음. projects/wake-ride-performance.md 참고. 조회만, 배포 변경 없음.
- 2026-12-30 23:30 KST Wake Ride 개발 V2 소유자 전용 v0.0.3.83 #149 배포. 상용 v69 유지. 모바일 수면·의상 계산 절약, ?compare=4 16회 교차 주행 + 시뮬레이터 OS 터치 재현. 실기기 체감 개선 미확인. 물리·조작·화질 설정 유지, ASJ 게임 샘플과 실사 판정 구분. codex-personal-context/projects/wake-ride-performance.md 참조.
- 2026-12-30 23:51 KST Wake Ride 개발 V2 v0.0.3.84 #150 소유자 전용 배포 완료. 상용 v69와 ASJ 미변경. 동일 빌드에서 iOS 지연 터치 예약 갱신 켬/끔 비교. 12회씩 갱신 간격 중앙값 27→19ms, 긴 구간 12→1. 실기기 표시 지연은 미확인. projects/wake-ride-performance.md와 Validation/Web/touch-ios 참조. 물리·조작·화질 유지. 관찰 지연과 실제 동작을 구분한다.
- 2026-12-30 23:56 KST Wake Ride V2 v84 실기기 2955–3166 여성 24회 확인. v83은 실기기 자료가 없어 v82와 각 1.5배 12회 비교. 공중 짧은 지연 17.89→8.17%, 접근 터치 이벤트→Unity 갱신 30.42→12.42ms. 1배 포함 앞당긴 22회 모두 2번째 후속 간격이 길어짐. 다음엔 누름 이후 세 간격과 합계까지 비교. 코드·배포 유지. projects/wake-ride-performance.md 참조.
- 2026-12-31 00:18 KST Wake Ride V2 v85 #151 소유자 전용 배포 확인. 상용 v69와 ASJ 유지. iOS 터치 선점 후 처리 시간과 다음 갱신 대기를 분리해 1회 보정하고 복귀. 시뮬레이터 지연 재현 32.5→17.75ms. v85 실기기는 미확인. 다음에는 3166 이후 v85 후속 6개 간격과 t[84..89] 확인. projects/wake-ride-performance.md 참조.
- 2026-12-31 00:24 KST Wake Ride 개발 v85 아이폰 여성 1.5배 v84 대비 같은 기술 기본 4회·전면 6회. 터치 후 두 번째 평균 28.7→17.3ms, 보정 8회 모두 네 번째 27~33ms로 이동해 진입 25ms 초과는 양쪽 10/10. 공중 기본 악화·전면 개선. 다음은 즉시 입력과 전체 렌더 주기를 분리 비교하고 터치 후 100~150ms 전체로 평가한다. segments 3360까지 비교만, 코드·배포 유지.
- 2026-12-31 00:48 KST Wake Ride 개발 전용 v0.0.3.86 Sites #152, 소유자만 접근. 상용 v69 유지. iOS 입력 즉시 기록 및 모바일 rAF 단일 갱신, 150ms 전 구간 관측. 시뮬레이터 여성 1.5배 기본·전면 OS 터치 8회 첫 읽기 반영, 첫 Update 간격 26~28ms로 v85 시뮬보다 악화. 동작 표본 첫 두 간격 16.33~16.67ms. 실기기 v85 마지막 행 3360 이후 v86과 비교 필요. ASJ 영상 판정과 게임 표시 시각 분리. codex-personal-context/projects/wake-ride-performance.md 참조.
- 2026-12-31 00:57 KST Wake Ride 개발 v86 아이폰 비교만 진행. 여성 1.5배 20회 전부 첫 갱신 27~40ms, 후속 164개는 12~21ms. 동일 10회에서 v85→86 터치 수신 후 Update 4.7→19.7ms, 150ms 내 최장 평균 30.9→36.3ms. 시뮬레이터와 달리 즉시 정상 간격으로 복귀. 상용 v69 유지 권장. 개발 DB 마지막 id 3697. codex-personal-context/projects/wake-ride-performance.md.
- 2026-12-31 01:18 KST Wake Ride 소유자 전용 DEV v87 Sites #153. 수동 iOS 첫 누름만 선점하고 뒤 150ms는 브라우저에 맡김. 여성 1.5× 두 시점 시뮬레이터 16회 25ms 초과 창 16 → 1개. 실기기 개선은 미확인. 다음 요청 시 v86 행 3697 이후 v87 비교. 상용 v69·ASJ 변경 없음. codex-personal-context/projects/wake-ride-performance.md 참조.
- 2026-12-31 07:15 KST Wake Ride DEV v88 Sites #154 소유자 전용. v86→v87 실기기 터치 32쌍 150ms 내 지연 32→6. v88은 일시적 프레임 변동 허용 및 진입 표시 보간. 실기기 미확인. 3985 이후 v88 확인. 상용 v69·ASJ 유지. codex-personal-context/projects/wake-ride-performance.md 참조.
- 2026-12-31 07:57 KST Wake Ride 개발 v88 아이폰 3986~4271 비교. 여성 기본·전면 1×·1.5× 32쌍 v87→88 기술 수신 대기 평균 4.78→2.22ms, 150ms 내 25ms 초과 6→1회. 세 번째 간격 및 준비·주행 중 별도 공백 관찰. 개발 v88·상용 v69 유지. projects/wake-ride-performance.md 참고.
- 2026-12-31 08:16 KST Wake Ride v89 V2 소유자 전용 Sites #155 배포 완료. iOS 터치 직후 빈 두 번째 갱신 간격 및 주행 보간. 시뮬레이터 150ms 지연 2/16→1/16, 43ms 예외와 전체 중앙값 8→11ms로 엄격 비교 미통과. 실기기 확인은 4271 이후. 상용 v69와 ASJ 불변. projects/wake-ride-performance.md 참조.
- 2026-12-31 08:23 KST Wake Ride v89 아이폰 4272~4569 분석. 여성 1.5배 16쌍 v88→89 터치 150ms 초과 1→0건(기준 25ms), JS→Update 2.69→4.75ms, 기본 착지 하락·전면 주행 67ms. 보정 직후 2→30ms 주의. 비교만 진행, 다음 4569 이후. projects/wake-ride-performance.md.
- 2026-12-31 08:38 KST Wake Ride v0.0.3.90 소유자 전용 개발 V2 #156 배포 확인. 상용 v69·ASJ 유지. 입력 보정 직후 짧은 갱신 충돌 분산·착지 연산 절감·무조향 감속 공백 보간. 104,713틱 일치. 시뮬레이터 150ms 예외 양쪽 1/16, 주행 지연 증가로 엄격 비교 미통과. 다음 실기기 4569 이후. projects/wake-ride-performance.md 참고.
- 2026-12-31 08:51 KST Wake Ride v90 아이폰 4570~4906 비교. 여성 1.5배 16쌍 첫 반응·착지 소폭 개선, 150ms 내 지연 0→2회. 보정 후 다섯 번째 갱신 공백 우선 검토. 개발 v90·상용 v69 그대로. projects/wake-ride-performance.md.
- 2026-12-31 09:06 KST Wake Ride 소유자 전용 개발 v91 #157 배포. iOS 첫 입력만 조건부 조기 실행, 후속 타이머 제거. 물리·화질 유지. 시뮬레이터 150ms 내 25ms 초과 1/16 유지, 5ms 간격 1건으로 엄격 비교 미통과. 4906 이후 실기기 v91 재비교 시 t[87:90] 새 의미 확인. 상용 v69·ASJ 유지. projects/wake-ride-performance.md 참조.
- 2026-12-31 09:14 KST Wake Ride v91 아이폰 4907~5205 비교만 진행. 1.5배 터치 150ms 내 25ms 초과 5/35→0/34, 1배 첫 갱신 2건 남음. 양 배율 후속 25ms 초과 없음. 전면 착지 지표 혼재. 다음은 5205 이후. 상용 v69 유지. projects/wake-ride-performance.md 확인.
- 2026-12-31 09:27 KST Wake Ride V2 #158 v91 LOW 대조판부터 배포. ?quality=low 가로·세로 ⅓, 일반 주소 원본. 5205 이후 device 크기로 v91 기존 4907~5205와 비교. v92 로컬 후보 보류 및 미배포, 첫 OS 검증은 3/4. 상용 v69 유지. projects/wake-ride-performance.md 참조.
- 2026-12-31 09:35 KST Wake Ride v91 LOW 아이폰 실측 대조. 일반→LOW 매칭 32회 팝~착지 20ms 초과 4.40→0.28%, 입력 평균 13.28→14.22ms. 수면 경로도 바뀜. 다음 5497 이후, v92 미배포. projects/wake-ride-performance.md 확인.

- 2026-12-31 10:05 KST Wake Ride 비공개 V2 v0.0.3.92 Sites #159 성공. 상용 v69 #97과 ASJ 유지. 동일 해상도에서 비가시 수면·반사·분무·관중석·의상 계산을 줄였다. ?compare=layers 1회에 여성 1.5배 양 시점 24착지. 팝~착지 Mac GPU 중앙값 3.073→2.943ms, p95 4.472→3.610ms. 아이폰 LOW 동급 미확인. 다음 실측은 5497 이후 Part 표식. 터치와 자동을 구분한다. 동일하게 앞당긴 기본 시점 시험과 기존 전면 시험으로 재확인했다. v92 최종 8회 모두 첫 읽기에 반영, 중복 없음. 150ms 안에 34ms 간격 3회. v91 기본 첫 입력은 팝에 걸려 전체 쌍 비교가 성립하지 않았다. 같은 구간 7쌍에 한해 이벤트→Update 중앙값 6→10ms, JS 도착→Update 중앙값 0→0ms, 25ms 초과 창 0→2. 표본이 작고 터치 개선 근거 없음. appgdep_6b35aa4b53208191b373d46a4232fc3d / 9548e060e86411ca425bf37af6f47a007ff25a14. 상세는 codex-personal-context/projects/wake-ride-performance.md.
- 2026-12-31 10:09 KST 성능 원인 비교에 사용자 실기기가 필요할 때는 먼저 자동 검증하고, 남은 조건은 가능하면 링크 하나로 일괄 실행·측정한다. 기존 유효한 기록을 재사용하고 판단에 꼭 필요한 최소한의 수동 확인만 요청한다. 자동 입력과 실제 터치 결과는 구분한다. 정본은 codex-personal-context/SESSION_WORKFLOW.md의 Minimizing Manual Performance Tests, 예시는 projects/wake-ride-performance.md의 실기기 비교 절차.
- 2026-12-31 10:13 KST Wake Ride v92 실기기 자동 24착지 통과. 팝~착지 20ms 초과 전체 7.06%, 수면 색·반사 또는 강변·경기장 제외 시 각각 0%, 라이더 제외 0.25%, 분무 제외 10.08%. 직접 주행 보고와 달리 #5780까지 수동 터치 미수신. 같은 입력으로 v91 대비 효과 미확정. 추가 실기기 요청 전 기존 기록부터 확인한다. codex-personal-context/projects/wake-ride-performance.md 참조.
- 2026-12-31 11:00 KST Wake Ride v93 개발 V2 소유자 전용 Sites #160 배포. 상용 v69와 ASJ 앱 유지. 모바일 웹은 실제 부하에 따른 후처리·수면·먼 강변 조절과 회복 우선. 착수 효과 중복 계산 감소. Mac GPU 중앙값 3.4% 단축, 기본 시점 팝~착지와 OS 터치 지연은 남음. 실기기 LOW 수준 미확인. 상세는 codex-personal-context/projects/wake-ride-performance.md.
