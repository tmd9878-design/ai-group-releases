# AI그룹 배포용 릴리즈

제작자-김승환

AI그룹(데스크톱 AI 협업 프로그램) **배포용**의 0원 자동 업데이트 전용 공개 릴리즈 저장소입니다.
봉인된 배포용 파일(`AI_Group_dist_vX.Y.Z.zip`)과 `latest.json` 만 제공합니다. (소스 코드 없음)

## 최신 버전 — v2.9.22

- **⚡ 설치기 11단계 Enter=건너뛰기 긴급 수정**: `step_api_keys` 에 `windows_nonblocking_key_reader` 자동 연결(실제 Windows 콘솔)
- **⏎ 11단계 시작 질문**: 선택 무료 API 키(Tavily · Exa) 등록을 건너뛸까요? `[Y/n]` — Y·Enter=즉시 건너뛰기(브라우저 미오픈) / n=키 발급 홈페이지 열기 · 대기 중 Enter/Esc/Ctrl+C 즉시 건너뛰기 · 키 입력 0.1초 감지 · 클립보드 1.0초 간격 확인
- **🔗 보유 키 자동 연동(`app/core/key_auto_link.py`)**: 설치 11단계 시작 시 + 앱 시작 시 1회 · 빈 설정에만 · 기존 값 덮어쓰기 금지 · 키 평문 미출력 (배포용은 `update_token`·유료 키 미연동)
- **🧹 Aside 연동 완전 제거**: 검색 순서 ① Open-Meteo(날씨) → ② Exa → ③ Tavily → ④ GitHub·Wikipedia → ⑤ DuckDuckGo(최후 폴백) · 검색 API 탭 토글·경고 박스 제거 · 예전 설정 줄은 조용히 무시
- **🛠 TOP 5 실기기 수리**: uv 없으면 `python -m pip install -U uv` 자동 설치 후 `python -m uv tool install` 폴백 · `agent-reach.exe` `~/.local/bin` 탐색 + `uv tool update-shell` · `[명령 복사]` 명령의 `→` 를 `;` 로 수정
- **🧭 첫 실행 안내 개선**: n 선택 시 재질문 방지(`data/.first_run_skipped`) · Ctrl+C 중단 시 깔끔한 안내(트레이스백 없음)
- **v2.9.21 기능 100% 보존**: moviepy 기본 자동 설치 · CP949 `errors=replace` · MiriCanvas/Obscura 상태 배지와 6단계 `claude.cmd` 안내 · pymupdf 3.12 전용 환경 + PDF→PPTX 위임 · 무료 도구 자동 탐색 · Exa/Tavily 무료 한도 배지 · Google 시트 탭 자동 감지 · 스캔 PDF 전 페이지 OCR + 160 DPI PNG 보존 + 손글씨 직접 판독 안내

## 최신 버전 받기

1. [Releases](../../releases/latest) 페이지에서 최신 `AI_Group_dist_vX.Y.Z.zip` 파일을 내려받습니다.
2. ZIP 을 풀고 `처음_설치하기.bat` (또는 `AI그룹.bat`)을 실행합니다.
3. 이미 v2.9.21 이상을 쓰고 있으면 앱 상단 배너 `✨ vX.Y.Z 업데이트 가능!` → `[지금 업데이트]` 로 자동 업데이트됩니다.

- 100% 무료(0원) 전용 · 개인정보·API 키 없음
- 업데이트는 `data/` · `outputs/` · 로그 · DB · 인증 파일을 절대 건드리지 않으며, 문제가 생기면 이전 버전으로 자동 되돌립니다.
