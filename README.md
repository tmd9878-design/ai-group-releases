# AI그룹 v3.0.3 — 공개 1개 피드(토큰 불필요) 단일 통합본

- 산출물: `AI그룹_통합본_v3.0.3.zip` (게시 자산명 `AI_Group_v3.0.3.zip`, 같은 바이트)
- 크기: 2505861 bytes · SHA-256: `24da62889304d1fdca3894b5347f9b24114ab3ec3ee18fa762839a2f91b7647b`
- 봉인 구성: `app/__init__.py`(부트스트랩) · `app_core.dat`(봉인 98개 항목) · `integrity_manifest.json` · `run_app.py` · 자산 · 문서/런처
- 매니페스트: edition `배포용` · version `3.0.3` · creator `제작자-김승환` · anchors `app/config.py`, `app/web_main.py`, `app/web/index.html`

## 게시 대상 (GitHub 공식 게시 완료)
1) 공개 저장소 `tmd9878-design/ai-group-releases` · 릴리스 `v3.0.3`
   - 자산: `AI_Group_v3.0.3.zip`, `latest.json`(= `verify/latest_public_v303.json`)
   - 4개 키(dist·laptop·personal·unified) 모두 같은 단일 자산(같은 크기·SHA-256)을 가리킴
   - dist 키는 구버전 정규식 호환용 `filename: AI_Group_dist_v3.0.3.zip` + `download_url` → `AI_Group_v3.0.3.zip`
2) 비공개 다리 저장소 `tmd9878-design/ai-group` · 릴리스 `v3.0.3` (기존 비공개 앱 1회 이사용)
   - 자산: 같은 `AI_Group_v3.0.3.zip`, `latest.json`(= `verify/latest_private_bridge_v303.json`)
   - 구버전 개인/노트북 클라이언트는 `editions.<에디션>.edition` 값이 자신과 같아야 받으므로 bridge 매니페스트는 에디션별 `edition` 필드를 포함

## v3.0.3 핵심 변경 (28건 통합 수리)
- **사무실 통일**: 좌측 레일·상단바(`💬 사무실 [👤 대표님]`)·`← 사무실` 버튼·토스트·문서 전체를 `사무실`로 통일. 대화창 안쪽 탭 제목 `회의실` · 메모장 `[회의실로 보내기]` · 통합 문서실 안내 문구만 유지.
- **상단바 호칭 버튼**: 클릭 → 작은 호칭 수정 팝업(Enter 저장 · 비우면 `대표님` · 설정과 실시간 동기화).
- **기본 브라우저 강제**: `https://` 공식 발급 페이지와 `file:///…사용설명서.html#…` 를 Windows 기본 브라우저(레지스트리 UserChoice → 실행 파일)로 직접 엽니다.
- **API 키 안내**: `비상 백업 ✓ (Groq · Gemini · OR)` 개별 표시 · 제공자별 안내 문구 분리 · Cloudflare `partial` · 접두사 자동 판별 시 탭·단계·URL·입력칸 즉시 동기 전환 · `Exa · Tavily` 줄바꿈 0건.
- **마스터키 5종**: ① 작업실 ② 게시판 관리 ③ 내부 상태/진단 리포트 ④ 릴리스·무결성 점검 ⑤ 고급 설정 열람/초기화 — 전부 실제 클릭 팝업/이동 연결, 잠김 상태 호출 거부, 잠김 시 전용 버튼 DOM 미렌더.
- **외부 AI(호두/호빵)**: 마스터키 없이 좌측 버튼으로 연동 설정 팝업 · 상태 문구 정상(연동 ON ↔ 연동 대기).
- **유료 API (선택) 전용 팝업**: 키 접두사 자동 판별(겹치는 `sk-`는 직접 선택 안내) · 모델 프리셋/직접 입력 · 추론 강도 · 적용 범위(전체/선택 부서) · 웹 검색·이미지/비전 · 기본 OFF·과금 0원 · 키 평문 재노출 0.
- **대화방**: 관리부·내 대화방 입력 도구 통일 · 목록 아래 큰 `[+ 개설]` · `[멤버 관리]`·`[← 사무실]` 위치 정리 · `💬 <방 제목>` 표시 · 🗑 대화방 삭제(확인 모달 + 목록/방 안).
- **기타**: 6개 부서 대화방 `[+ 새 세션]`·중복 상단 `← 사무실` 제거 · 아이콘 인라인 SVG 교체 · `[영상 요약]`·`[🎨 이미지]` 2줄 템플릿 · `사각형 면적` · 관리부 일정 0건 정확 표시 · 플러그인 실제 `claude plugin install/uninstall` + 설명으로 찾기 · 사무실↔작업실 초안 분리.

## 보존된 v3.0.2 기능
- Claude Code CLI 본체 + 플러그인 백그라운드 자동 동기화(`plugin_sync.py`)
- 공개 1개 피드 자동 업데이트(설정 카드 · 상단 슬림 띠 · 🔔 알림 3곳 입구) · `apply_update.py` `unified` 지원

## 부가 파일
- `release_notes_v303.txt`: 릴리스 본문
- 검증 기록: `audit_v303_result.json`, `migration_v303_result.json`, `e2e_v303_result.json`, `build_unified_v303_info.json`, `v30_button_audit.json`, `audit_stdout.txt`, `button_audit_stdout.txt`
- 검수 캡처 10장: `AI그룹_v3.0.3_회의실_호칭버튼_검수.png`, `AI그룹_v3.0.3_규칙_잠김상태_검수.png`, `AI그룹_v3.0.3_규칙_마스터키해제_검수.png`, `AI그룹_v3.0.3_외부AI연동팝업_검수.png`, `AI그룹_v3.0.3_계산기_사각형면적_검수.png`, `AI그룹_v3.0.3_관리부_통일화면_검수.png`, `AI그룹_v3.0.3_내대화방_통일화면_검수.png`, `AI그룹_v3.0.3_QA대화방_깔끔헤더_검수.png`, `AI그룹_v3.0.3_좁은화면860_검수.png`, `AI그룹_v3.0.3_유료API모달_검수.png`
