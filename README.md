# AI그룹 v3.0.6 — 공개 1개 피드(토큰 불필요) 단일 통합본

- 산출물: `AI그룹_통합본_v3.0.6.zip` (게시 자산명 `AI_Group_v3.0.6.zip`, 같은 바이트)
- 크기: 2617553 bytes · SHA-256: `8e5357705ffcb2bf1d116c98ae9fd451b51fb3284d2a43415eb8e62366c50e49`
- 봉인 구성: `app/__init__.py`(부트스트랩) · `app_core.dat`(봉인 항목) · `integrity_manifest.json` · `run_app.py` · 자산 · 문서/런처
- 매니페스트: edition `배포용` · version `3.0.6` · creator `제작자-김승환` · anchors `app/config.py`, `app/web_main.py`, `app/web/index.html`

## v3.0.6 핵심 변경 (요약)
- **8건 통합 수리**
  1. 좌측 파란 메뉴 8개 화면(보관함 · 일정 · 규칙 · API · 게시판 · 메모장 · 계산기 · 설정) 상단 `[← 사무실]` 제거. 사무실 안쪽 6개 팀 · 내 대화방 · 관리부의 `[← 사무실]`은 유지하고 모두 같은 짙은 회색 슬레이트 스타일·크기로 통일. 작업실 상단 `[작업실 | 사무실]` 토글 알약 제거 → `💼 작업실` 제목만 표시.
  2. 앱을 켜 둔 동안 **20분 주기** 조용한 자동 업데이트 재확인(최소화 · 업데이트 모달 · 같은 버전 중복 알림 스킵, 새 버전이면 상단 띠 · 🔔 알림 갱신).
  3. 보관함 차단 강화: 보안 파일(`client_secret*.json` · `credentials*.json` · `token*.json` · `*secret*.json` · `.env` · `.env.*` · `*.pem` · `*.key`) · 앱 기본/설치/가이드 파일(`uninstall_aigroup.*` · `사용설명서*.html` · `노트북_처음세팅_가이드.md` · `무료_API_발급_주소_안내.txt` · `처음_설치하기.bat` · `확장도구_원클릭설치.bat` · `setup_*.py` · `install_claude_plugins.py` · `_session_dirs.json`) · 완성 문서와 짝인 보조 스크립트(`generate_*` · `report_*` · `build_*` · `make_*.py`) 자동 제외 + `[🧹 테스트·임시 정리]`로 기존 인덱스 안전 제거. 작업실 `.bat`/`.exe`/`.py` 결과물과 정상 완성 문서는 100% 보호, 삭제·정리는 보관함 사본·인덱스만 지우고 앱 루트 원본 파일은 절대 미변경.
  4. 무료 API 키 상태 **제공자 1개당 1줄** 분리(`Gemini` · `Groq` · `OpenRouter` · `NVIDIA NIM` · `Cloudflare` · `Exa` · `Tavily`) — `✓ 연결됨 (••••끝4자리)` / `미등록`, Cloudflare 부분 등록(`◐ 토큰만 등록 … 계정 ID 필요`) 구분, 줄 클릭 시 해당 제공자 탭 모달 바로 열림.
  5. 자율학습 예산 수리: LLM 응답·JSON 파싱 **성공 시에만** `calls_today`·시나리오 인덱스 증가(실패·파싱 오류는 예산 미차감, `failed_attempts_today`·짧은 쿨다운/백오프만 기록) · 무료 제공자 타임아웃 20→40초 · OpenRouter `:free` 폴백 보강 · `최근 학습 실패:` 중복 접두사와 200자 잘림 제거.
  6. 폴더를 바꿔도 키·일정·연동 유지: 무료 키를 앱 `.env`와 `~/.aigroup_free.env` 공용 경로에 함께 원자적 저장(POSIX 0600) · 첫 실행/빈 DB면 같은 상위 폴더의 형제 `AI그룹*` 폴더에서 `data/company_gui.db` · `client_secret*.json`을 체크해서 가져오는 모달(자동 덮어쓰기 금지 · `.bak.{시각}` 백업 · 보관함 원본 보호).
  7. `앱 정보 · 제작자`를 설정 화면에서 제거 → 좌측 파란 줄 맨 위 `AI` 로고 클릭 팝업(`버전: AI그룹 v3.0.6` · `제작자: 제작자-김승환` · ESC/배경 클릭/닫기). 창 제목 `AI그룹 · 제작자-김승환` 유지.
  8. 버전 상수·`edition.json`·매니페스트·문서 일관 `v3.0.6`.
- **Ponytail · Karpathy 원칙 — 6개 팀 역할 맞춤 1~2줄**: 분석(기존 자료 재사용 · 가정/근거 분리) · 기획(기존 기능 재사용 설계 · 범위 밖 확장 금지) · 개발(기존 함수/유틸 재사용 및 최소 코드 · 먼저 생각·단순 수정·실제 실행 검증) · 크리에이티브(템플릿·팔레트·헬퍼 재사용 · 실물 확인) · QA/검토(과잉·중복 수정 지적 · 실행·산출물 근거 검증) · 관리부(기존 설정·일정·도구 재사용 · 영향 확인·완료 재확인).
- **마스터키 해제 + 작업실 전용 고급 분석 도구(REA MCP · JDK 25+ · Ghidra 12.2)**: 작업실 안 깔끔한 상태 카드(각 `✓` / `미설치`)와 `[설치/연결]`(이미 설치된 항목 100% 스킵 · 없는 항목만 PowerShell 자동 설치·연결 — `EclipseAdoptium.Temurin.25.JDK`, Ghidra 12.2 공식 zip SHA-256 `2c2cd776db3c1f6a097ba418922378ac3649cadd5e844a6f5f088ae628a7be67` → `C:\tools\ghidra_12.2_PUBLIC`, `setx GHIDRA_INSTALL_DIR`/`JAVA_HOME`, `npx.cmd -y rea-agents@latest doctor --provider ghidra --json`, `npx.cmd rea-agents setup`, `Refresh-ProcessPath`). 마스터키 잠금 상태에서는 화면·설정·플러그인·원클릭 설치기 어디에도 노출 0, API 거부, 프롬프트 0줄. 해제 + 작업실 + 실제 설치 감지일 때만 기획팀·개발팀·QA/검토팀 3팀에 지침 1줄 자동 주입.
- **긴급 실기기 버그 2건**: ① 스트리밍 반복 루프 감지기 오탐 수리(같은 폴더 경로 2줄 진행 중 1회차 부분 접두사 매칭으로 정상 작업을 강제 종료하던 문제 — 완전 일치·2회 연속 동일 줄·3회차 진입에만 감지, 정상 정리 시 `반복 출력 감지로 중단 · 앞부분 보존됨` 상태 표시) ② v3.0 UI `[▶ 이어하기]` 버튼(하단 입력 바 + 실패/중단 상태 배너 · `S.resumeAvailable && !S.running`일 때만 활성 · 클릭 시 기존 `resume_task` 호출).

## 게시 대상 (GitHub 공식 게시 완료)
1) 공개 저장소 `tmd9878-design/ai-group-releases` · 릴리스 `v3.0.6`
   - 자산: `AI_Group_v3.0.6.zip`, `latest.json`
   - 4개 키(dist · laptop · personal · unified) 모두 같은 단일 자산(같은 크기·SHA-256)을 가리킴
   - dist 키는 구버전 정규식 호환용 `filename: AI_Group_dist_v3.0.6.zip` + `download_url` → `AI_Group_v3.0.6.zip`
   - `rules.json` 은 변경 없음 · 기존 릴리스(v2.9.18 ~ v3.0.5) 보존
2) 비공개 다리 저장소 `tmd9878-design/ai-group` · 릴리스 `v3.0.6` (기존 비공개 앱 1회 이사용)
   - 자산: 같은 `AI_Group_v3.0.6.zip`, `latest.json`(에디션별 `edition` 필드 포함)
   - 기존 릴리스 보존 · 비인증 접근 404 유지

## v3.0.5 핵심 변경 (누적 기능 요약)
- ⚡ 확장 도구 원클릭 자동 설치기(`app/core/ext_oneclick_installer.py` · `tools/setup_extensions_oneclick.py` · `확장도구_원클릭설치.bat`): 공통 런타임(Git · Node.js 22+ · uv · Bun) + 6개 도구(headroom-ai · serena-agent · markitdown · repomix · gstack · archify) · 이미 설치된 항목 자동 스킵 · 관리자 권한 불필요 · 실행 직후 PATH 즉시 갱신 · 완료 후 3초 카운트다운 자동 재시작(취소 가능).
- 실기기 버그 수정 13건(보관함 다운로드 저장 창 · 보관함 내부/임시 파일 제외 · markitdown-mcp 가짜 오류 · "안녕" 지연 · QA 문장 반복 루프 · 문서실 양식 중첩 · 좌측 대화방 방 제목 · 중복 [+ 대화방 개설] 제거 · 관리부 [← 사무실] · 업데이트팀→관리부 통합 · 자율학습 무료 5단 체인 · 오답노트 승격/무시 본인 PC 원칙판 허용 · 반복 승격 제안 Google Sheet 1줄 기록) + PPT 품질 게이트(`app/core/pptx_quality.py`).

## 보존된 이전 기능 (v3.0.4 이하 요약)
- 규칙·키 4개 큰 탭(핵심 원칙판 · API 키 자동 인식 · 마스터키 5종 · 오답노트·자율학습), 0원 사후 학습·유휴 자율 교차 피드백(6개 팀 · 하루 무료 예산 30회), 유료 API 전용 팝업(적용 범위 6팀), 사무실 통일, 상단바 호칭 버튼, 기본 브라우저 강제, 공개 1개 피드 자동 업데이트, 마스터키 5종, Claude Code CLI 메인 + 플러그인 백그라운드 동기화(45종 전부 배선 · 미배선 0).

## 검증 기록 (실측)
- 전수 감사 `audit_v306.py`: `hard_ok true` · `hits []` · 12px 미만 폰트 0 · 웹 UI 저장소 아이디 노출 0 · 변조 차단 3/3 · 새 설치 스모크 rc 0
- 버튼 감사 `button_audit_v306.py`: `api_missing []` · `flagged_v30 0`
- 단위 테스트: 351개 전부 PASS (기존 311 + v3.0.6 신규 40)
- 마이그레이션 `verify_migration_v306.py`: 11개 조합 + fresh 전부 PASS
- Playwright 실클릭 E2E `e2e_v306.py`: 210/210 PASS · 눈 검수 캡처 30장
- 라이브 스테이징 스모크: fresh v3.0.6 · v3.0.5→v3.0.6 · v3.0.4→v3.0.6 · v2.9.26 dist→v3.0.6 · v3.0.0 laptop→v3.0.6

## 검수 캡처 (v3.0.6)
- `AI그룹_v3.0.6_설정.png`, `AI그룹_v3.0.6_보관함.png`, `AI그룹_v3.0.6_API키.png`, `AI그룹_v3.0.6_규칙.png`, `AI그룹_v3.0.6_관리부.png`, `AI그룹_v3.0.6_AI아이콘_앱정보팝업.png`, `AI그룹_v3.0.6_자율학습_탭4.png`, `AI그룹_v3.0.6_형제폴더_가져오기_모달.png`, `AI그룹_v3.0.6_마스터키잠금_REA숨김_검수.png`, `AI그룹_v3.0.6_작업실_마스터키해제_REA표시_검수.png`, `AI그룹_v3.0.6_실패카드_이어하기버튼_검수.png`, `AI그룹_v3.0.6_주기업데이트_알림띠.png`
