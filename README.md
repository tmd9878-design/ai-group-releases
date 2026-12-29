# AI그룹 배포용 릴리즈

제작자-김승환

AI그룹(데스크톱 AI 협업 프로그램) **배포용**의 0원 자동 업데이트 전용 공개 릴리즈 저장소입니다.
봉인된 배포용 파일(`AI_Group_dist_vX.Y.Z.zip`)과 `latest.json` 만 제공합니다. (소스 코드 없음)

## 최신 버전 — v2.9.21

- **🎬 moviepy 기본 자동 설치**: `--skip-moviepy` 선택 · 실패 시 `WARN` + 2줄 안전 설치 명령 + `[설치 명령 복사]` 버튼
- **🈶 한글 Windows PowerShell CP949 오류 전수 수정**: `UnicodeDecodeError` 누락 0건 (`subprocess` `errors=replace`)
- **🟢 MiriCanvas · Obscura 컬러 상태 배지**: ● 연결됨 / ● 로그인 필요 / ● 미등록 + 6단계 `claude.cmd` 안내 + `[↻ 연결 확인]` · 백틱 제거 · needs sign-in 판별
- **📄 pymupdf Python 3.12 전용 환경(`ocr_venv`) 인식**: PDF→PPTX 자동 위임 · Python 3.13+ 미설치 시 `setup_ocr_venv.py` 안내
- **🔎 무료 도구 자동 탐색 확대**: WinGet/사용자 폴더에서 ffmpeg · yt-dlp · Deno · uv 찾기
- **💳 Exa · Tavily 무료 한도 키 배지**: `무료 한도 키 연결됨 (카드 미등록 시 0원)` 구분 · 유료 전용 키만 `본인 유료 API 연결됨`
- **📊 Google 시트 연결 마법사**: 기본 탭 `AI그룹` 자동 감지 (없으면 Tasks)
- **📷 스캔/손글씨 PDF 처리 보강**: 전 페이지 자동 OCR(2쪽 제한 제거 · 12쪽 청크) + 전 페이지 160 DPI PNG 보존 + 손글씨 직접 판독 안내 + OCR 미설치 시 `setup_ocr_venv.py` 안내
- **📐 문서·버전 정합**: `사용설명서.html` · 알림창 v2.9.21 · 단계 표기 `0단계 (1/16)` 통일

## 최신 버전 받기

1. [Releases](../../releases/latest) 페이지에서 최신 `AI_Group_dist_vX.Y.Z.zip` 파일을 내려받습니다.
2. ZIP 을 풀고 `처음_설치하기.bat` (또는 `AI그룹.bat`)을 실행합니다.
3. 이미 v2.9.20 이상을 쓰고 있으면 앱 상단 배너 `✨ vX.Y.Z 업데이트 가능!` → `[지금 업데이트]` 로 자동 업데이트됩니다.

- 100% 무료(0원) 전용 · 개인정보·API 키 없음
- 업데이트는 `data/` · `outputs/` · 로그 · DB · 인증 파일을 절대 건드리지 않으며, 문제가 생기면 이전 버전으로 자동 되돌립니다.
