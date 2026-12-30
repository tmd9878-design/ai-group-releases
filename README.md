# AI그룹 v3.0.5 — 공개 1개 피드(토큰 불필요) 단일 통합본

- 산출물: `AI그룹_통합본_v3.0.5.zip` (게시 자산명 `AI_Group_v3.0.5.zip`, 같은 바이트)
- 크기: 2594925 bytes · SHA-256: `a2a99243db2ce6d9f2f70b6c3008f29774586de4b1d0101082212a7174b8d7c2`
- 봉인 구성: `app/__init__.py`(부트스트랩) · `app_core.dat`(봉인 항목) · `integrity_manifest.json` · `run_app.py` · 자산 · 문서/런처
- 매니페스트: edition `배포용` · version `3.0.5` · creator `제작자-김승환` · anchors `app/config.py`, `app/web_main.py`, `app/web/index.html`


## v3.0.5 핵심 변경 (요약)
- ⚡ **확장 도구 원클릭 자동 설치기**: `app/core/ext_oneclick_installer.py` · `tools/setup_extensions_oneclick.py` · `확장도구_원클릭설치.bat` — 공통 런타임(Git·Node.js 22+·uv·Bun) + 6개 도구(headroom-ai·serena-agent·markitdown·repomix·gstack·archify) · 이미 설치된 항목 자동 스킵 · 관리자 권한 불필요 · 실행 직후 PATH 즉시 갱신 · `claude mcp add-json --scope user` + `claude mcp list` 검증 · 실패해도 다음 단계 계속 · 완료 후 3초 카운트다운 자동 재시작(취소 가능) · 상태 `data/ext_oneclick_state.json`.
- **실기기 버그 수정 13건**: 보관함 저장 창 미오픈(`file_types=None` 제거) · 보관함 내부/임시 파일 제외 · `markitdown-mcp` 가짜 오류(MCP 전용 설치 판정) · `"안녕"` 40초 지연(casual_group FreeLLMAPI 직통·`CASUAL_GROUP_MAX_TOKENS=1600`) · QA 스트리밍 문장 반복 루프 가드 · 문서실 양식 중첩(교체 방식) · 좌측 대화방 방 제목/행 전체 클릭 · 상단 중복 `[+ 대화방 개설]` 제거 · 관리부 `[← 사무실]` · 회의실 업데이트팀→관리부 통합 · 자율학습 무료 5단 체인+실패 사유 · 승격/무시 마스터키 없이 본인 PC 원칙판 반영 · 반복 승격 제안 Google Sheet 비동기 기록.
- **PPT 품질 대수술**: `app/core/pptx_quality.py`(`audit_pptx_quality`) · `app/assets/pptx_helpers.py` · AI그룹 실제 팩트 시트 · workflow 실물 PPTX 품질 게이트 연결(불량 시 issues 재작업 반려).

## 게시 대상 (GitHub 공식 게시 완료)
1) 공개 저장소 `tmd9878-design/ai-group-releases` · 릴리스 `v3.0.5`
   - 자산: `AI_Group_v3.0.5.zip`, `latest.json`
   - 4개 키(dist·laptop·personal·unified) 모두 같은 단일 자산(같은 크기·SHA-256)을 가리킴
   - dist 키는 구버전 정규식 호환용 `filename: AI_Group_dist_v3.0.5.zip` + `download_url` → `AI_Group_v3.0.5.zip`
   - `rules.json` 은 변경 없음
2) 비공개 다리 저장소 `tmd9878-design/ai-group` · 릴리스 `v3.0.5` (기존 비공개 앱 1회 이사용)
   - 자산: 같은 `AI_Group_v3.0.5.zip`, `latest.json`
   - 구버전 개인/노트북 클라이언트는 `editions.<에디션>.edition` 값이 자신과 같아야 받으므로 bridge 매니페스트는 에디션별 `edition` 필드를 포함

## v3.0.4 핵심 변경 (이전 버전 누적 기능 요약)
- **5건 수리**
  - 유료 API 모달 `적용 범위` 체크박스 → 현행 6팀(분석팀 · 기획팀 · 개발팀 · 크리에이티브 · QA/검토팀 · 관리부). 저장된 구 부서 키(image/media/evolver) 호환 유지, v30 모달도 6팀 체크로 복원.
  - 외부 AI(뮤즈) 고정 역할 문구 → `분석팀 · 크리에이티브 작업에 상시 협업합니다.`
  - `QA/검토팀` 하단 입력창 버튼 순서 → 다른 부서와 동일하게 `[■ 중단] → [▶ 보내기]`.
  - `내 대화방` 헤더 정리: `고른 N팀만 참여` 제거, 헤더는 `💬 <방 제목>` 한 줄, `[← 사무실]` 은 참여 팀 줄 오른쪽 끝(좁은 860×640 도 flex-wrap).
  - `규칙 · 키` 3단 압축 → **큰 탭 4개**로 각각 한 페이지 전체: `🧠 핵심 원칙판` · `💎 API 키 자동 인식 · 우선순위` · `🔑 마스터키 (5종)` · `📝 오답노트·자율학습`.
- **0원 사후 학습 · 무한 발전 엔진** (`app/core/dept_learning.py`)
  - 저장: `data/dept_lessons/<team>.json` 6팀 + `_meta.json` — 개수 제한 없음 · 업데이트/정리 시 100% 보존.
  - 작업 완료 직후 백그라운드 데몬 사후 리뷰(즉시 반환 · 흐름 지연 0) · 일상 대화/단답 자동 스킵 · 치명 결함만 🔔 1줄.
  - 유휴 자율 교차 피드백(기본 ON · 유휴 10분 후 25분 간격 · 작업 중 즉시 양보 · 하루 무료 예산 30회 · 429/오프라인 조용한 백오프).
  - 콜드 스타트: 과거 산출물·노트가 0건이어도 6개 팀 실전 시나리오 30개를 순환하며 학습.
  - 전 부서 자유 교차 피드백(6팀 상호 · 고정 짝 없음): 리뷰어 부서는 라운드마다 순환, 나머지 5개 팀 전부를 자유롭게 피드백.
  - 폐루프: 주입한 노트 `applied_count` 추적 → 사후 리뷰에서 `resolved` 2회 연속이면 `보완 완료(verified_fixed)`, `recurred` 면 `hits+1 · fixed_streak=0` → 승격 제안.
  - 승격 제안(반복 2회 이상): 마스터키 해제 상태에서만 `[핵심 원칙판에 추가]`/`[무시]` — 자동 반영 0건 · CLAUDE.md 30줄 상한.
  - LLM 위키식 선택 주입: 현재 프롬프트 키워드와 매칭되는 상위 최대 3줄만 주입(노트 1,000개도 토큰 안전).
  - 무료 AI(Gemini · Groq)만 사용 — 유료 API 자동 호출 금지.
- **신규 도구 3종 실제 설치·배선 + 조건부 3종 정직 표시**
  - `archify`(스킬 · git clone subpath `archify` → `~/.claude/skills/archify`) · `markitdown-mcp`(uvx · `claude mcp add --scope user`) · `repomix`(npx + Node 22+ · Windows PowerShell 버그 회피 `add-json`).
  - `headroom` · `gstack` · `serena` 는 사전 조건(런타임 검사) 미충족 시 `[설치 불가 · 사전 조건 필요]` 로 정직 표시(가짜 성공 0건), 설치 감지 시에만 담당 부서 프롬프트에 자동 사용 지침.
  - 플러그인 배선 감사 45종 전부 배선(미배선 0건).

## 보존된 v3.0.3 기능
- Claude Code CLI 메인 + 플러그인 백그라운드 자동 동기화 · 공개 1개 피드 자동 업데이트 · 마스터키 5종 · 유료 API 전용 팝업 · 사무실 통일 · 상단바 호칭 버튼 · 기본 브라우저 강제 · API 안내 정밀화.

## 부가 파일
- 검증 기록: `audit_v305_result.json`, `migration_v305_result.json`, `e2e_v305_result.json`, `build_unified_v305_info.json`, `v30_button_audit.json`, `live_v305_result.json`, `live_smoke_v305_result.json`
- 검수 캡처: `AI그룹_v3.0.5_원클릭설치_진행모달.png`, `AI그룹_v3.0.5_원클릭설치_완료재시작카운트.png`, `AI그룹_v3.0.5_설정_원클릭설치버튼.png`, `AI그룹_v3.0.5_플러그인모달_원클릭상태.png`, `AI그룹_v3.0.5_유료API모달_6팀.png`, `AI그룹_v3.0.5_외부AI연동팝업_6개부서.png`, `AI그룹_v3.0.5_QA대화방_하단버튼순서.png`, `AI그룹_v3.0.5_내대화방_헤더정리.png`, `AI그룹_v3.0.5_좌측대화방_방제목.png`, `AI그룹_v3.0.5_관리부_사무실복귀버튼.png`, `AI그룹_v3.0.5_관리부_통일화면.png`, `AI그룹_v3.0.5_규칙키_탭1_핵심원칙판.png`, `AI그룹_v3.0.5_규칙키_탭1_860.png`, `AI그룹_v3.0.5_규칙키_탭2_API키.png`, `AI그룹_v3.0.5_규칙키_탭3_마스터키.png`, `AI그룹_v3.0.5_규칙키_탭4_오답노트자율학습.png`, `AI그룹_v3.0.5_규칙키_탭4_승격버튼.png`, `AI그룹_v3.0.5_계산기_사각형면적.png`
