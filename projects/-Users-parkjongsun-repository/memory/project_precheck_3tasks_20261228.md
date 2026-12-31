---
name: project_precheck_3tasks_20261228
description: 12/28 사전 검토 3건(DL-17442·DL-18001·DL-17426)을 사무실 Claude 메인이 이어받아 조사만 함 — 구현·세션 생성 전
metadata:
  type: project
---

12/28 Codex 메인이 검토하고 "다른 에이전트에서 진행"으로 넘긴 3건을 사용자가 사무실 Claude 메인에 가져왔다. 사용자 지시는 "전체 싱크 후 3건 조사"이고, 작업 세션은 아직 만들지 않는다(사용자가 "아직 파악부터").
- 싱크: 원본 checkout 웹 master·치과앱 main·기공소앱 main으로 맞춤(clean). 열린 본인 PR 없음.
- DL-17442(어드민 정산 기공소명 검색): `admin/src/lib/Settlement/useSettlementFields.tsx`의 labId 필터를 `type:"search"` + `searchFilterType:"LAB"`로 바꾸면 됨. BE 불필요, 낮음. DL-17443도 지금은 Frankie 담당.
- DL-18001(기공소앱 Android 키보드): 댓글 45849 = 포커스 아웃 시 공통으로 자연스럽게 내리기, 필요하면 입력 전수조사. `SearchTextInput` 사용처 6곳, 공통 dismiss 없음. 공통 규칙 하나로 설계(중간).
- DL-17426(알림센터 E2E): 웹 E2E에 알림센터 spec 없음. 환경·계정·데이터·실푸시 결정이 먼저(중간~높음).

**How to apply:** 구현은 사용자 승인 후 진행하고, 승인되면 전용 워크트리와 작업 세션으로 넘긴다. 정본은 codex `projects/dentlink-fe.md` 12/28 항목.

사용자 정리(12/28): 3건은 보류하고, 사용자가 시키면 그때 워크트리·작업 세션을 준비한다.

사용자 결정(12/28): DL-17426 알림센터 E2E는 제외한다(사용자가 아카이빙, 에이전트는 무시). 남은 대상은 DL-17442, DL-18001.

12/28 배정: DL-17442는 `worktrees/dentlink-client-dl-17442` + 세션 local_7db48057…, DL-18001은 `worktrees/dentlink-lab-app-dl-18001` + 세션 local_8bc70544…(둘 다 top-level). 조사·보고만 하고 구현은 승인 후.

DL-17442 조사 결과(12/28, 작업 세션): 처리 가능, 낮음, BE 불필요. 정산 목록 API는 labId만 받아 자유 텍스트는 BE가 필요하므로, 다른 관리자 목록과 같은 "이름 검색 후 선택" 방식으로 `useSettlementFields.tsx` 한 곳만 바꾼다. 같은 ID 입력 필터가 있는 정산 상세·공휴일·추가비용 화면의 포함 여부는 사용자가 정한다. `/admin/filters`가 ID 숫자 키워드와도 맞는지(URL 복원 표시)는 관리자 DEV 계정이 키체인에 없어 확인하지 못했다. 승인 대기.

DL-17442 구현(12/28): PR #5156 `feat/DL-17442` → release/v1.98.0(사용자 지정), 정산 목록·정산 상세 목록 2파일. 공휴일·추가금 내역은 이름 입력 필터가 이미 있어 대상 아님(앞선 보고 정정). master 기반 브랜치에 1.97.3 핫픽스가 섞이지 않게 push 전 release 위로 옮김. DL-17443 Ready for Deploy·댓글 45988. 남은 것: 리뷰·병합, STG에서 `?labId=` 진입 시 입력칸 표시 확인.

- 12/28 후속: DL-18001은 전용 세션이 구현해 PR #100(→ release/v1.1.2) 리뷰 대기 → 12/31 배포 예정으로 마감, 로컬 정리 완료. 상세는 [[project_dl18000_lab_keyboard]].

DL-17442 마감(12/28, 12/31 정정): 사용자가 #5156을 release/v1.98.0에 병합(a88bc22c1). 스테이징 배포는 아직이고 예정(사용자: 문제없음). DL-17443은 12/31 사용자 지시로 Ready for Deploy 복원(CHECK REQUEST→진행 중 경유). 작업 세션 보관. 워크트리·로컬/원격 feat/DL-17442·임시 파일 삭제. STG 화면 확인은 QA 몫.
