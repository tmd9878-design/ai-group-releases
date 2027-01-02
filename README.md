# AI그룹 v3.0.8 — 공개 1개 피드(토큰 불필요) 단일 통합본

> ✅ **GitHub 공식 게시 완료** — 공개 저장소 `tmd9878-design/ai-group-releases` 릴리스 `v3.0.8` 및 비공개 다리 저장소 `tmd9878-design/ai-group` 릴리스 `v3.0.8` 에 게시했습니다.
- 산출물: `AI그룹_통합본_v3.0.8.zip` (게시 자산명 `AI_Group_v3.0.8.zip`, 같은 바이트)
- 크기: 2707044 bytes · SHA-256: `66e6d272956bc73b9ea316263c492418d23dbfcc00b7b18bbefa417d314f977d`
- 봉인 구성: `app/__init__.py`(부트스트랩) · `app_core.dat`(봉인 항목 111 · 1510825 bytes) · `integrity_manifest.json`(20 files) · `run_app.py` · 자산 · 문서/런처
- 매니페스트: edition `배포용` · version `3.0.8` · creator `제작자-김승환` · anchors `app/config.py`, `app/web_main.py`, `app/web/index.html`

## v3.0.8 핵심 변경 — 8종 통합 (0원 · 필수 API 키 0개)
1. **Firecrawl 무료·로컬 전환** — `search_chain.py` 에서 `firecrawl` 을 `PAID_ONLY_SEARCH_KEYS` → `FREE_QUOTA_SEARCH_KEYS = ("exa","tavily","firecrawl")` 로 이동, 라벨·배지 `Firecrawl (선택 · 월 1,000크레딧 무료)` / `키 없음 — 무료 MCP/로컬 지원 (월 1,000크레딧 무료 키 선택)`. 키 없이 **원격 무료 MCP `https://mcp.firecrawl.dev/v2/mcp`**(initialize→notifications/initialized→tools/call, SSE/JSON 파싱) 와 **로컬 무료 서버**(`FIRECRAWL_API_URL` 또는 `http://127.0.0.1:3002` 자동 감지·health probe) 지원. `FIRECRAWL_API_KEY` 가 있으면 공식 `https://api.firecrawl.dev/v2/search` 를 사용하고, `~/.aigroup_free.env` 의 FIRECRAWL_API_KEY 도 `key_auto_link.py` 가 자동 인식합니다. UI API 탭에 별도 Firecrawl 행과 배지 추가.
2. **ICM (`CONTEXT.md` 목차 계층)** — CLAUDE.md 핵심 원칙판(14/30줄)은 그대로 두고, 루트 `CONTEXT.md`(21줄) + 6개 팀 `teams/<analyst|planner|developer|creative|qa|mgmt>/CONTEXT.md`(각 21~22줄 · 20~35줄 이내: 역할 · 먼저 읽을 파일 · 산출물 위치)를 `app/core/icm_context.py` 로 자동 생성·동기화(사용자 작성 파일은 보존, 마커 있는 자동 파일만 갱신). Claude CLI 프롬프트에 "폴더에 `CONTEXT.md`가 있으면 전체 탐색 전에 먼저 읽어라" 1줄 추가.
3. **Autocompact (`autoCompactWindow`)** — `app/core/autocompact.py`. 기본 200000 · `0`=CLI 기본값(끄기) · 범위 50000~1000000 검증. `~/.claude/settings.json` 의 다른 키를 보존하며 `settings.json.aigroup.bak` 백업 후 원자적 병합(깨진 JSON 은 건드리지 않음). 설정 화면에서 저장 · 끄기(0) · 기본값 버튼 제공.
4. **Browser-Use MCP (선택 · 0원 가드)** — `claude mcp add browser-use -- uvx --from browser-use==1.0.12 browser-use --cli-mcp` 를 `default_install=False`(기본 OFF)로 등록. uvx 미설치 PC 에서도 설치기는 실패하지 않고, 유료 클라우드 키(`BROWSER_USE_API_KEY`) 요구·유도 없이 로컬 Chrome 연결(`chrome://inspect/#remote-debugging`) 안내만 표시합니다.
5. **MengTo/Skills (선택 · 얕게)** — `https://github.com/MengTo/Skills` (MIT, 310개 UI/모션/3D SKILL.md) 전체 클론·전체 프롬프트 덤프 금지. `default_install=False`, `fetch_mengto_skill(name)` 로 필요한 SKILL.md 1개만 raw.githubusercontent.com 에서 256KB 이내로 받고 script/외부 네트워크/셸 명령/비밀값 패턴 경고를 함께 반환. `list_mengto_skills()` 로 목록만 조회.
6. **JARVIS 핵심 모듈 4종 역이식** — `pc_indexer.py` · `dpapi_vault.py` · `browser_profile.py` · `learned_commands.py` 를 `app/core/` 에 역이식(JARVIS 전용 import 제거, 개인 경로 0건). 웹브리지 API `v30_pc_indexer_status/search/start` · `v30_browser_profiles` · `v30_dpapi_vault_status` · `v30_learned_commands_list/delete` 배선 + 설정 화면 상태 표시.
7. **통신관로 매설공사 5팀 프리셋** — `app/core/team_presets.py`. 기본 6팀(분석팀·기획팀·개발팀·크리에이티브·QA/검토팀·관리부)은 절대 깨지 않고 유지. 설정 화면에서 `업종 프리셋: 통신관로 매설공사 (5팀)`(인허가팀·회계팀·관로설계팀·관로시공팀·법률대응팀)으로 전환/복귀. 법률대응팀 `사전 참고 검토용이며 최종 법률 자문은 전문가 확인 필요`, 전 팀 공통 `법령·품셈·요율은 실제 신청·계약·정산 전 현행본 재확인 필요` 문구 포함. 활성 프리셋이면 워크플로 프롬프트에 지침 2줄 주입.
8. **Workers (Haiku/Sonnet/Opus 모델 티어) 안전 가드** — `app/core/worker_tiers.py`. `~/.claude/agents/*.md` 템플릿 생성기(haiku 2 · sonnet 2 · opus 2). **0원 FreeLLMAPI 모드에서는 기본 OFF**이며 켜기 시도는 `blocked=True, needs_force=True` 로 차단, 사용자가 명시적으로 `force=True`(확인창에서 직접 켜기) 또는 유료 Anthropic Claude 구독/API 감지(`ANTHROPIC_API_KEY` + 비로컬 base, `~/.claude/.credentials.json`)일 때만 활성화·생성합니다.

### 마감 2건 수정 (공식 게시본 반영)
1. **`.bat` 3종 CRLF 줄바꿈 통일** — `처음_설치하기.bat`(단독 LF 175개) · `확장도구_원클릭설치.bat`(63개) · `tools/apply_update.bat`(11개)을 UTF-8(BOM 없음) + 엄격한 CRLF(`\r\n`)로 변환했습니다. 패키지 내 `.bat`/`.cmd` 9종 전수 검사: `bom=False` · `lone_lf=0` · `lone_cr=0` · 이스케이프 안 된 `%` 0건(모두 `%%` · `%VAR%` · `%~dp0` · `%%i` 등 허용 형식).
2. **설정 화면 `🔄 업데이트 · 앱 관리` 제목 아래 ~150px 빈 여백 정리** — 원인은 `.v30-settings-foot { margin-top: auto; }`였습니다. 왼쪽 열에 `업종 프리셋`(버튼 2개 + 팀 알약)이 추가되며 카드 높이가 커지자, 오른쪽 카드의 flex 자동 여백이 제목과 `[유료 API 설정 (선택)]` 버튼 줄 사이에 ~150px의 흰 공간을 만들었습니다. `margin-top: auto`를 제거해 제목 바로 아래(8px)에 버튼 줄이 오도록 고쳤습니다. 버튼·기능·내용 삭제 없음, `.v30-settings-foot`는 설정 화면에서만 쓰여 다른 화면 무영향. Playwright 재캡처(`AI그룹_v3.0.8_설정.png` · `AI그룹_v3.0.8_설정_Autocompact_Workers.png` · `AI그룹_v3.0.8_설정_원클릭설치버튼.png`)로 여백 소멸 확인.

### 플러그인 배선
- 등록 47종(기존 28 + v3.0.8 2종: `browser-use`, `mengto-skills`, 둘 다 선택 설치 · 기본 제외) · `plugin_audit` **unwired 0 / total 47** · 기본 자동 설치 22개 유지 · `claude-mem@thedotmack` 기본 제외 유지.

## 검증 기록 (이번 실행 실측 · Linux 샌드박스)
- `audit_v308.py`: `hard_ok true` · `hits []` · 12px 미만 폰트 0 · 웹 UI 저장소 아이디 노출 0 · 변조 차단 3/3 · 새 설치 스모크 rc 0 (`unwired 0 / total 47`) · `v308_anchors` 전항목 true
- `button_audit_v308.py`: `api_missing []` · `flagged_v30 0` (API 이름 v30 87 / app 210)
- `py_compile` 전체 OK · `pyflakes` undefined name(F821) **0건**(app · tests · 루트 스크립트)
- 전체 `unittest discover -s tests`: **Ran 2744 tests** → `FAILED (failures=109, errors=1, skipped=29)`. v3.0.7 기준선(failures=117, errors=1, skipped=29)과 비교해 **신규 실패 0**, `.bat` 3종 CRLF 통일로 기존 `.bat` 검사 실패 8건이 해소됐습니다(= v3.0.7 에서 똑같이 실패하던 구버전 고정값 테스트만 남음).
- `.bat`/`.cmd` 9종 전수: `bom=False` · `lone_lf=0` · `lone_cr=0` · 이스케이프 안 된 `%` 0건(zip 내 원문 기준 재확인)
- 신규 `tests/test_v308_integration.py` **40/40 PASS** (8종 각각 · FreeLLMAPI Workers OFF · Firecrawl 무료/로컬/유료 분기 · ICM 스캐폴드 · Autocompact 병합 · 4모듈 · 5팀 프리셋 · plugin_audit unwired 0)
- Playwright E2E `e2e_v308.py`: **263/263 PASS** (기존 242 + v3.0.8 GUI 21) · 캡처 39장 · 콘솔/페이지/API 오류 0
- 마이그레이션 `verify_migration_v308.py`: **13/13 PASS** (2.9.26·3.0.0·3.0.1~3.0.7 → 3.0.8 + fresh)
- 봉인 스모크: `sealed_vault_smoke_v308.py` ok · `sealed_features_smoke_v308.py` ok (ZIP 압축 해제본에서 8종 기능 동작 확인)
- 게시 전 교차 검수 `precheck_v308_result.json`: `PRECHECK_OK true` · PII 0건
- 라이브 스테이징 스모크: **통과** — 공식 게시 직후 비인증 공개 피드 실측(`latest.json` HTTP 200 · version 3.0.8 · creator 제작자-김승환 · ZIP HTTP 200 · 크기/SHA-256 일치 · 51 엔트리 · `testzip=None` · `.bat`/`.cmd` 9종 CRLF/무BOM) 및 실제 `auto_updater.py` 로 `v3.0.7 → v3.0.8` 감지·다운로드·스테이징(SHA-256 일치) → `apply_update.py --no-relaunch` 적용 후 v3.0.8 반영 · 가짜 사용자 데이터 무손상 확인
- `.ps1` 2종(`uninstall_aigroup.ps1`, `tools/rea_master_setup.ps1`)은 v3.0.7 과 바이트 동일(무수정 · BOM+CRLF 유지). 이 환경에 `pwsh` 바이너리가 없어 PowerShell 파서 검증은 미실행.

## 게시 대상 (GitHub 공식 게시 완료)
- 게시 자산 원본: `work_v308/verify/latest_public_v308.json` · `latest_private_bridge_v308.json` · `build_unified_v308_info.json`
1) 공개 저장소 `tmd9878-design/ai-group-releases` · 릴리스 `v3.0.8`
   - 자산: `AI_Group_v3.0.8.zip`, `latest.json`
   - 4개 키(dist · laptop · personal · unified) 모두 같은 단일 자산(같은 크기·SHA-256)을 가리킴
   - dist 키는 구버전 정규식 호환용 `filename: AI_Group_dist_v3.0.8.zip` + `download_url` → `AI_Group_v3.0.8.zip`
   - `rules.json` 은 변경 없음 · 기존 릴리스(v2.9.18 ~ v3.0.7) 보존
2) 비공개 다리 저장소 `tmd9878-design/ai-group` · 릴리스 `v3.0.8` (기존 비공개 앱 1회 이사용)
   - 자산: 같은 `AI_Group_v3.0.8.zip`, `latest.json`(에디션별 `edition` 필드 포함)
   - 기존 릴리스 보존 · 비인증 접근 404 유지

## 검수 캡처 (`/workspace/downloads/AI그룹_v3.0.8_*.png`, 39장)
- v3.0.8 신규: `AI그룹_v3.0.8_설정_신규7종_검수.png` · `AI그룹_v3.0.8_설정_통신관로5팀_프리셋.png` · `AI그룹_v3.0.8_기본6팀_사무실_무회귀.png` · `AI그룹_v3.0.8_설정_Autocompact_Workers.png` · `AI그룹_v3.0.8_Workers_안전가드_확인창.png` · `AI그룹_v3.0.8_API키_Firecrawl무료배지.png`
- 기존 회귀 33장은 같은 이름 규칙(v3.0.8)으로 재촬영.

## 미검증 한계 (정직 기록)
- 모든 검증은 Linux 샌드박스 + Playwright headless Chromium 기준입니다. Windows 11 실기기 실행(WebView2 · PowerShell · 실제 Claude Code CLI · `claude plugin/mcp` · `uvx` · `firecrawl-local` 바이너리 · Windows DPAPI `CryptProtectData` · 숨김 Chrome 프로필 탐지)은 확인하지 못했습니다.
- Firecrawl 원격 무료 MCP(`https://mcp.firecrawl.dev/v2/mcp`)와 로컬 서버는 실제 네트워크 호출 대신 모의 transport 로 요청 형식(initialize → notifications/initialized → tools/call, SSE 파싱, 세션 헤더)을 검증했습니다. 살아있는 엔드포인트의 속도 제한·응답 스키마 변경은 미검증입니다.
- `~/.claude/settings.json` 병합과 `~/.claude/agents/*.md` 생성은 샌드박스 홈/임시 경로에서 검증했습니다(실제 사용자 홈 파일은 건드리지 않음).
- Workers 활성 시 모델명(haiku/sonnet/opus) 매핑은 유료 Claude CLI 에서만 실제 동작하며, FreeLLMAPI 모드에서는 기본 OFF·차단을 테스트로 확인했습니다.
