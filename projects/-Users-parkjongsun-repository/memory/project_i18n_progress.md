---
name: project-i18n-progress
description: dentlink-client-i18n — Lab i18n 시스템 구현 현황 및 이어서 작업할 때 필요한 컨텍스트
metadata: 
  node_type: memory
  type: project
  originSessionId: 7af44387-e0c6-4bab-b140-732615ecd17e
  modified: 2026-07-27T02:19:35.980Z
---

## 2026-12-18 · DL-18035 기공소 웹 개별 배송 라벨 안내 누락

- [슬랙 제보](https://innovaidhq.slack.com/archives/C04T5SU6A2U/p1797574384964759)와 중복되는 카드가 없어 DL-17321 아래 Frankie 담당 [DL-18035](https://innovaid.atlassian.net/browse/DL-18035)를 생성했다. #5095의 일괄 출고 개편에서 개별 팝업도 쓰는 `shipping:policy.description`이 빠졌다. 한·영 모두 MISSING 재현 후 master 문구를 복원했다. 건수가 포함되는 일괄 출고 문구와 요청 로직은 유지했다.
- 사용자 요청으로 같은 유형도 점검했다. 기공소에서 쓰는 비밀번호·드롭다운 아이콘 접근성 번역을 추가하고 설비 수량은 영문에서 빈 단위를 조회하지 않도록 했다. 치과 전용 분기, 공용 라이브러리, 앱은 변경하지 않았다.
- `dentlink-client`의 `feat/DL-18035`는 QA 대상 `release/v1.97.0@b76f3a5d5`에서 분기했다. `ee011b4d7` 커밋·푸시, [#5110](https://github.com/Innvoaid/dentlink-client/pull/5110). 개별 팝업 한·영 안내와 1회 제출 회귀 테스트 추가. 배송·설비 Jest 14개 묶음 148건 통과, 보조 렌더링 검사로 아이콘·수량을 확인했다. 누락된 로컬 jszip은 잠금 파일 기준으로 복구했다. 세 서비스 타입과 push 검사 통과(기존 lint 경고), E2E 정적 검토 NO_IMPACT. 실서버에서 배송을 생성하지 않았다.
- #5110은 동료 승인과 CodeRabbit 검사 후 관리자 강제 병합 없이 release/v1.97.0에 스쿼시 병합(2ee291c16)했다. 이전 배포 6건 성공 및 동시 배포 없음 확인. 첫 요청에서는 STG만 배포했다. 기존 stage 0caeda15a를 refs/recovery/stage-before-v1.97.0-dl18035-20261218로 보존하고 원격 stage 삭제 후 최신 master d77c0b80d에서 재생성했다.
- [#5112](https://github.com/Innvoaid/dentlink-client/pull/5112) 일반 병합으로 stage e63bf6d50에 반영했다. 릴리즈와 트리 일치, 직전 STG 대비 기공소 웹 6개 파일만 변경. 해당 SHA의 STG 배포 3건 성공 확인 [기공소 50262254000](https://github.com/Innvoaid/dentlink-client/actions/runs/50262254000)·[치과 50262254019](https://github.com/Innvoaid/dentlink-client/actions/runs/50262254019)·[어드민 50262253990](https://github.com/Innvoaid/dentlink-client/actions/runs/50262253990). 기존 치과 ISV E2E 영향은 이전과 동일하다. Jira 기록 45882 유지.
- 사용자가 정상 확인과 상태 변경을 알린 시점에 완료된 Frankie 담당 건은 메인 세션에서 직접 처리한 DL-18035다. 사용자가 언급한 [DL-18003](https://innovaid.atlassian.net/browse/DL-18003)은 Tom 담당 일괄 출고 팝업 디자인 변경([#5095](https://github.com/Innvoaid/dentlink-client/pull/5095))으로 별개이며 두 변경 모두 stage에 포함됐다. Jira는 변경하지 않았다.
- STG 로그인 화면에서 비밀번호 표시·숨기기 문구를 확인했다. 배송 화면은 재로그인이 필요해 팝업을 직접 재검증하지 않았다.
- 사용자 추가 요청으로 DEV에도 같은 릴리즈를 배포했다. 기존 develop a8fe3d32a의 단독 변경이 없음을 확인하고 refs/recovery/develop-before-v1.97.0-dl18035-20261218로 보존했다. 원격 develop을 삭제하고 master d77c0b80d에서 재생성한 뒤 [#5113](https://github.com/Innvoaid/dentlink-client/pull/5113) 일반 병합으로 develop 0e47f3ce4에 반영했다. 릴리즈 2ee291c16 및 확인한 STG와 트리 일치. DEV 배포 대기열 등록 확인 [기공소 50271485333](https://github.com/Innvoaid/dentlink-client/actions/runs/50271485333)·[치과 50271485283](https://github.com/Innvoaid/dentlink-client/actions/runs/50271485283)·[어드민 50271485249](https://github.com/Innvoaid/dentlink-client/actions/runs/50271485249). DEV 최종 결과는 추적하지 않았다.
- 사용자가 직접 정상 동작을 확인했고, 메인 세션의 DL-18035는 완료로 마감했다. Jira 완료 유지. 원본 checkout은 clean master, 제품 브랜치는 월요일 상용 배포 전까지 보존한다. 상용과 앱 배포는 이번 작업에 포함되지 않았다.

## 작업 위치

- 워크트리: `~/Repository/dentlink-client-i18n`
- 브랜치: `feature/i18n`
- 기준 브랜치: `origin/master`

## 구현 완료된 것

### 핵심 스크립트
- `lab/scripts/i18n/sheets-client.js` — Google Sheets API 연동. 서비스 계정 키 우선순위: 환경변수 → 로컬 키 파일 → ADC
- `lab/scripts/i18n/generate-locales.js` — Sheets에서 읽어 en/ko JSON 생성. 스프레드시트 key 컬럼(namespace.key 형식)에서 직접 추출. `--check` 플래그로 최신 여부 검증 가능

### 스프레드시트 구조
- Google Sheets URL: https://docs.google.com/spreadsheets/d/1iuncwk8EIi8ycbc36a0dMn-ZkxaqqMHy1jvyT6ubpq0
- 시트명: `화면 문구 수집` (단일 시트)
- PM 입력 컬럼(6개): 서비스, 화면/기능, 위치·UI, 영문, 한글, 의미
- 개발자 입력 컬럼(1개): key — `namespace.key` 형식 (맨 오른쪽, 예: `orders.columns.orderStatus`)
- ID 컬럼 없음 (이전 설계에서 제거)
- 행 포함 기준: key·영문·한글 모두 채워진 행. key 미입력 행은 조용히 건너뜀

### namespace 구조 (4개)
- `common` — 공통 네비게이션, 계정, 언어 설정
- `dashboard` — 대시보드
- `orders` — 주문 목록·상세·생성
- `sharedUi` — shared/ui 공통 컴포넌트

### 생성되는 파일
- `lab/src/i18n/locales/{en,ko}/{common,dashboard,orders,sharedUi}.json`
- Git에 포함 — generate 후 JSON을 코드와 같은 커밋에 포함해 배포. 번역 추가 시 반드시 JSON도 함께 커밋

### i18n 런타임 설정
- `lab/src/i18n/i18n.ts` — i18next 초기화
- `lab/src/i18n/i18n.resources.ts` — JSON import + TypeScript 타입 추론
- `lab/src/i18n/i18next.d.ts` — `t()` 자동완성 타입 정의
- `lab/src/i18n/LocaleProvider.tsx` — 전역 Provider (localStorage 기반 언어 저장)

### 인증
- 서비스 계정: `i18n-reader@i18n-503406.iam.gserviceaccount.com`
- 로컬 키 파일: `lab/scripts/i18n/service-account.json` (gitignore됨)
- CI: `GOOGLE_SERVICE_ACCOUNT_KEY` 환경변수에 JSON 전체 내용 주입

### package.json 스크립트
- `pnpm generate:i18n` — 루트에서 실행 (lab/.env.local 사용)
- JSON check: `node --env-file=lab/.env.local lab/scripts/i18n/generate-locales.js --check` — CI 연결 전 직접 실행용

## 언어 추가 시 필요한 작업 (NOTE 주석으로 위치 표시됨)
1. `sheets-client.js` COLUMN_HEADERS에 `{ locale코드: "컬럼명" }` 추가
2. `generate-locales.js` SUPPORTED_LOCALES 배열에 locale 코드 추가
3. 스프레드시트에 해당 언어 컬럼 추가
4. `lab/src/i18n/i18n.resources.ts`에 새 locale JSON import 추가

## 코드 사용 패턴 (3가지)

```tsx
// 1. 기본
const { t } = useTranslation('orders');
t('title')

// 2. 변수 보간 — sharedUi는 defaultValue 필수 (clinic 등 미적용 서비스 대응)
t('pagination.showRows', { defaultValue: 'Show {{count}} rows', count: size })

// 3. <Trans> — React 컴포넌트 삽입 필요 시만 (현재 허용 태그: <highlight>)
// 스프레드시트: "Click <highlight>here</highlight> to continue"
<Trans i18nKey="someKey" ns="orders">
  Click <Highlight>here</Highlight> to continue
</Trans>
```

## 아직 안 된 것 / 향후 과제
- Clinic·Admin 서비스 i18n 확장 (현재 Lab만 구현)
- namespace 지연 로딩 (현재는 앱 시작 시 전체 로드 — 규모 커지면 검토)
- 서버 문구 현지화 (현재는 프론트 정적 문구만)
- React PDF 한글 폰트 등록
- CI 파이프라인에 check:i18n 연결

**How to apply:** i18n 관련 작업 시작 시 이 파일과 함께 `~/Repository/dentlink-client-i18n` 워크트리 상태 확인.
