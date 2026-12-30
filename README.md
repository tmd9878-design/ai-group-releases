# AI그룹 v3.0.7 — 공개 1개 피드(토큰 불필요) 단일 통합본

- 산출물: `AI그룹_통합본_v3.0.7.zip` (게시 자산명 `AI_Group_v3.0.7.zip`, 같은 바이트)
- 크기: 2621282 bytes · SHA-256: `f321ac4ec54ab5dc63714b97632764b5ba0b1361b2bb08c94b8baf04ab0f3d2d`
- 봉인 구성: `app/__init__.py`(부트스트랩) · `app_core.dat`(봉인 항목 103) · `integrity_manifest.json` · `run_app.py` · 자산 · 문서/런처
- 매니페스트: edition `배포용` · version `3.0.7` · creator `제작자-김승환` · anchors `app/config.py`, `app/web_main.py`, `app/web/index.html`

## v3.0.7 핵심 변경 — 보관함 임시물 4종 원천 차단
실기기 캡처(`전체 45 · 문서 8 · 프로그램 5 · 이미지 32`)에서 PDF 페이지 렌더링 PNG · 문서 추출 `.txt` · 내부 캐시 `.json` · 업로드 원본 사진이 보관함으로 쏟아져 들어온 문제를 고쳤습니다.

1. **PDF 스캔 페이지 렌더링 PNG 차단** — 문서를 첨부할 때 읽기용으로 만드는 `<이름>_p001.png` ~ `<이름>_p006.png` 는 파일명 규칙(`^YYYYMMDD_HHMMSS_.+_pNNN.(png|jpg|jpeg|webp)$`)으로 걸러 자동 수집·정리 대상에서 제외합니다.
2. **문서 추출 임시 텍스트 차단** — `20261230_164937_12월 1팀 작업일보.txt` 처럼 자동 추출된 `YYYYMMDD_HHMMSS_*.txt` 는 제외하고, 사용자가 만든 일반 텍스트 문서(`요약.txt`)와 작업실 제작 결과물은 그대로 둡니다.
3. **내부 캐시·인덱스 JSON 차단** — `20261230_165038_업무자료.d2b50677.json` 같은 `.<8자리 해시>.json`(첨부 zip 원본 기준선 캐시)은 `프로그램`으로 올라오지 않습니다.
4. **업로드·첨부 원본 사진 차단(기준선 대조)** — 첨부 zip 을 풀자마자 `_attachment_baselines/` 에 남는 원본 목록(상대경로 → 크기·SHA-256)과 대조해 **원본만** 제외합니다. AI 가 새로 만든 이미지·문서와 사용자가 고쳐 저장한 파일(크기/해시가 달라진 파일)은 계속 정상 수집됩니다.
5. **업로드·추출 폴더 통째로 제외** — `uploads` · `attachments` · `ocr_pages` · `pdf_pages` · `extracted` · `_attachments_extracted` · `_attachment_baselines` · `_evolver` 등 자동 생성 임시 폴더는 탐색 자체를 건너뜁니다.
6. **`[🧹 테스트·임시 정리]` 동일 규칙 적용** — 이미 인덱스에 들어간 4종 항목을 한 번에 정리하고, 작업실 결과물(`.bat`/`.exe`/`.py`)과 정상 완성 문서·이미지는 100% 보존합니다. 삭제는 보관함 사본(`data/vault_artifacts/`)과 목록(`data/vault_index.json`)만 지우며 `outputs/` 원본은 절대 건드리지 않습니다.
7. **버전 일관 반영** — 앱 표기 `AI그룹 v3.0.7` · `app/config.py` · `edition.json` · `integrity_manifest.json` · `setup_notices.py` · `README` · `사용설명서` · 설치 bat · PPT 팩트시트까지 v3.0.7.

### 함께 고친 내부 결함(같은 원인)
- `_vault_rel_parts()` 가 `base` 를 함께 받은 상대경로를 **파일 이름 한 조각으로 줄여** 폴더 제외 규칙이 무력해지던 문제 수정 → 이제 상대경로 파트를 그대로 검사합니다.
- `register()` 가 `base` 없이 호출될 때 절대경로 앞부분(`/tmp` 등)을 제외 폴더로 오판하던 문제 수정 → 파일이 `outputs/` 안이면 상대경로 기준으로 검사합니다.

## 게시 대상 (GitHub 공식 게시 완료)
1) 공개 저장소 `tmd9878-design/ai-group-releases` · 릴리스 `v3.0.7`
   - 자산: `AI_Group_v3.0.7.zip`, `latest.json`
   - 4개 키(dist · laptop · personal · unified) 모두 같은 단일 자산(같은 크기·SHA-256)을 가리킴
   - dist 키는 구버전 정규식 호환용 `filename: AI_Group_dist_v3.0.7.zip` + `download_url` → `AI_Group_v3.0.7.zip`
   - `rules.json` 은 변경 없음 · 기존 릴리스(v2.9.18 ~ v3.0.6) 보존
2) 비공개 다리 저장소 `tmd9878-design/ai-group` · 릴리스 `v3.0.7` (기존 비공개 앱 1회 이사용)
   - 자산: 같은 `AI_Group_v3.0.7.zip`, `latest.json`(에디션별 `edition` 필드 포함)
   - 기존 릴리스 보존 · 비인증 접근 404 유지

## v3.0.6 핵심 변경 (누적 요약)
- 좌측 파란 메뉴 8개 화면 상단 `[← 사무실]` 제거 · 사무실 안쪽 6개 팀·내 대화방·관리부 `[← 사무실]` 짙은 회색 통일 · 작업실 상단 토글 알약 제거
- 20분 주기 조용한 자동 업데이트 재확인(최소화·모달·같은 버전 중복 알림 스킵)
- 보관함 보안 파일·앱 기본 파일·보조 스크립트 차단 + `[🧹 테스트·임시 정리]`(작업실 결과물 100% 보호)
- 무료 API 키 제공자 1개당 1줄(`Gemini` · `Groq` · `OpenRouter` · `NVIDIA NIM` · `Cloudflare` · `Exa` · `Tavily`) · Cloudflare 부분 등록 구분
- 자율학습 예산 수리(성공 시에만 차감) · 무료 제공자 타임아웃 20→40초 · OpenRouter `:free` 폴백 보강
- 무료 키 `~/.aigroup_free.env` 동시 저장 · 형제 `AI그룹*` 폴더 데이터 선택 가져오기(`.bak` 백업)
- 앱 정보 · 제작자 → 좌측 AI 로고 클릭 팝업 · Ponytail/Karpathy 6개 팀 원칙 · 마스터키 해제 전용 작업실 분석 도구 · 긴급 버그 2건(반복 루프 오탐 · `[▶ 이어하기]`)

## 보존된 이전 기능 (v3.0.5 이하 요약)
- 확장 도구 원클릭 자동 설치기(Git · Node.js 22+ · uv · Bun + headroom-ai · serena-agent · markitdown · repomix · gstack · archify, 설치된 항목 자동 스킵 · 완료 후 자동 재시작)
- 규칙·키 4개 큰 탭 · 0원 사후 학습·유휴 자율 교차 피드백 · 유료 API 전용 팝업 · 기본 브라우저 강제 · 공개 1개 피드 자동 업데이트 · 마스터키 5종 · Claude Code CLI 메인 + 플러그인 45종 전부 배선

## 검증 기록 (이번 실행 실측)
- 전수 감사 `audit_v307.py`: `hard_ok true` · `hits []` · 12px 미만 폰트 0 · 웹 UI 저장소 아이디 노출 0 · 변조 차단 3/3 · 새 설치 스모크 rc 0 (`unwired 0 / total 45`)
- 버튼 감사 `button_audit_v307.py`: `api_missing []` · `flagged_v30 0` (API 이름 v30 81 / app 210, v3.0.6과 동일)
- 단위 테스트: 신규 `tests/test_v307_integration.py` **17/17 PASS** · 현행 버전 회귀 세트(보관함·버전·E2E 대상 모듈) **208/208 PASS**
- 전체 `unittest` 2703개 실행: 실패 113건은 **v3.0.6 에서도 똑같이 실패하던 구버전 고정값 테스트**(예: `APP_VERSION == "3.0.2"` 고정)로 이번 변경과 무관, **신규 실패 0**
- 마이그레이션 `verify_migration_v307.py`: 12개 조합(2.9.26 dist/laptop/personal · 3.0.0 dist/laptop · 3.0.1 ~ **3.0.6** → 3.0.7 + fresh) 전부 PASS
- Playwright 실클릭 E2E `e2e_v307.py`: **242/242 PASS** · 눈 검수 캡처 33장 · 콘솔/페이지/API 오류 0
- 라이브 스테이징 스모크: **5/5 통과** — 실제 `auto_updater.py` 로 실측 (fresh v3.0.7 → `up_to_date` · v3.0.6→v3.0.7 · v3.0.5→v3.0.7 · v2.9.26 dist→v3.0.7 · v3.0.0 laptop→v3.0.7 비공개 다리 모두 감지·다운로드·스테이징 `staged`)

## 검수 캡처 (v3.0.7, `/workspace/downloads/`)
- 필수: `AI그룹_v3.0.7_보관함_정리전_검수.png`(임시물 4종이 보이는 상태) · `AI그룹_v3.0.7_보관함_검수.png`(정리 후 정상 결과물·작업실 도구만 남음) · `AI그룹_v3.0.7_설정_검수.png`(버전 AI그룹 v3.0.7 · 제작자-김승환)
- 그 외 30장: 설정 · 보관함 · API키 · 규칙 · 관리부 · 앱 정보 팝업 · 자율학습 · 형제폴더 가져오기 · 마스터키 잠금/해제 · 이어하기 버튼 · 주기 업데이트 알림띠 등 (목록은 `VERIFY_SUMMARY.md`)

## 미검증 한계 (정직 기록)
- 모든 검증은 Linux 샌드박스 + Playwright headless Chromium 기준이며 Windows 11 실기기 실행은 확인하지 못했습니다.
- 실제 사용 PC 의 `outputs/` · `data/vault_index.json` 을 직접 열어 정리한 결과가 아니라, 실기기 캡처와 **같은 파일 이름·폴더 구조**로 재현한 픽스처로 검증했습니다.
- v3.0.6 이전에 첨부 zip 을 풀어 기준선(`_attachment_baselines`)이 남지 않은 작업 폴더의 원본 사진은 폴더/파일명 규칙만으로 구분할 수 없어 이론상 수집될 수 있습니다(신규 첨부는 항상 기준선을 남기므로 해당 없음).
