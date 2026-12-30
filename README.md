# AI그룹 v3.0.2 — 공개 1개 피드(토큰 불필요) 단일 통합본

- 산출물: `AI그룹_통합본_v3.0.2.zip` (게시 자산명 `AI_Group_v3.0.2.zip`, 같은 바이트)
- 크기: 2473870 bytes · SHA-256: `5bd9446b493b11ce0754d54b86de0191eb08d0b79c659790896f321ef843f500`
- 봉인 구성: `app/__init__.py`(부트스트랩) · `app_core.dat`(봉인 98개 항목) · `integrity_manifest.json` · `run_app.py` · 자산 · 문서/런처
- 매니페스트: edition `배포용` · version `3.0.2` · creator `제작자-김승환` · anchors `app/config.py`, `app/web_main.py`, `app/web/index.html`

## 게시 대상 (GitHub 공식 게시 완료)
1) 공개 저장소 `tmd9878-design/ai-group-releases` · 릴리스 `v3.0.2`
   - 자산: `AI_Group_v3.0.2.zip`, `latest.json`(= `verify/latest_public_v302.json`)
   - 4개 키(dist·laptop·personal·unified) 모두 같은 단일 자산(같은 크기·SHA-256)을 가리킴
   - dist 키는 구버전 정규식 호환용 `filename: AI_Group_dist_v3.0.2.zip` + `download_url` → `AI_Group_v3.0.2.zip`
2) 비공개 다리 저장소 `tmd9878-design/ai-group` · 릴리스 `v3.0.2` (기존 비공개 앱 1회 이사용)
   - 자산: 같은 `AI_Group_v3.0.2.zip`, `latest.json`(= `verify/latest_private_bridge_v302.json`)
   - 구버전 개인/노트북 클라이언트는 `editions.<에디션>.edition` 값이 자신과 같아야 받으므로 bridge 매니페스트는 에디션별 `edition` 필드를 포함

## v3.0.2 핵심 변경
- 설정 [업데이트 확인] → 업데이트 안내 모달 → [지금 업데이트] → `download_update` → `install_downloaded_update` 실제 동작
- 새 버전 알림 3곳(설정 카드 · 상단 슬림 띠 · 🔔 알림 팝업) + 최신 버전이면 완전 숨김(설정 2줄 유지)
- 모달·UI 저장소 아이디 0건(외부 릴리스 링크 제거)
- 반쪽 버튼 수리([핵심 압축] · 작업실 [승인] · [앱 완전 삭제] · 부서 카드 [승인]/[반려])
- 업데이트 후 백그라운드 자동 정리: Claude Code CLI 본체 설치·갱신 + 공식 플러그인 추가·변경·폐지 정리(비차단 · custom_plugins 보호 · claude-mem 자동 설치 금지)
- v3.0.0 · v3.0.1 사용자 1회 수동 교체 도우미: `AI그룹_업데이트.bat` · `powershell_oneliner_v302.txt` · `manual_upgrade_note.txt`

## 부가 파일
- `release_notes_v302.txt`: 릴리스 본문
- `manual_upgrade_note.txt`: v3.0.0·v3.0.1 사용자 1회 수동 교체 안내
- `AI그룹_업데이트.bat`: AI그룹 폴더에 넣고 더블클릭하는 원클릭 업데이트 도우미(Windows 내장 PowerShell · SHA-256 검증 · data/.env/outputs/logs 보존)
- `powershell_oneliner_v302.txt`: AI그룹 폴더에서 붙여넣는 1줄 PowerShell 업데이트 명령(추가 설치 0)
- 검증 기록: `audit_v302_result.json`, `migration_v302_result.json`, `e2e_v302_result.json`, `build_unified_v302_info.json`, `v30_button_audit.json`, `audit_stdout.txt`
- 검수 캡처 5장: `AI그룹_v3.0.2_업데이트모달_검수.png`, `AI그룹_v3.0.2_회의실_업데이트알림띠_검수.png`, `AI그룹_v3.0.2_설정_최신상태_검수.png`, `AI그룹_v3.0.2_설정_새버전있음_검수.png`, `AI그룹_v3.0.2_알림팝업_업데이트_검수.png`
- `rules.json` 변경 없음(공개 `main` 브랜치의 v1 그대로 — 이번 초안에는 포함하지 않음)
