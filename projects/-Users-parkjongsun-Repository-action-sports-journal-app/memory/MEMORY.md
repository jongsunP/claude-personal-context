## 2026-12-24 ASJ 메인세션 · Action Sports Journal

- 사용자 결정으로 ASJ 메인세션(01a2a67f-a070-75b0-bad8-61e18ff533bd) 한 곳에서 기획, 기술 판단, 승인된 개발과 QA, 기록을 맡습니다. 병행 작업이 필요할 때만 세션 분리를 논의합니다. ASJ 개발세션(01a2a68f-f3a3-7863-8bd3-e04270e8b40a)은 보관했습니다.
- 정본은 기존 ~/Repository/codex-personal-context/projects/action-sports-journal-app.md 입니다. 재개 시 원격을 먼저 확인하고 제품 문서는 ASJ 저장소의 README 순서를 따릅니다.
- 현재 메인의 작업 경로는 ~/Repository/action-sports-journal-app 입니다. 프로젝트에 상위 ~/Repository도 연결된 상태입니다. 회사 업무, 계정, 서명, 환경 및 실행은 분리합니다. 앱 코드 변경, 빌드, 배포, DB 쓰기, 비용 발생 및 제품 Git 반영은 기존 승인 범위를 지킵니다.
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
