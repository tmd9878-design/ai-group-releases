# AI그룹 v3.0.1 — 공개 1개 피드(토큰 불필요) 단일 통합본

- 산출물: `AI그룹_통합본_v3.0.1.zip` (게시 자산명 `AI_Group_v3.0.1.zip`, 같은 바이트)
- 크기: 2459461 bytes · SHA-256: `009e3ffc05d9ca1e0e6cd62c3ad6846108162abcdcb1ad40ca773d09e7fdf9fa`
- 봉인 구성: `app/__init__.py`(부트스트랩) · `app_core.dat`(봉인 97개 항목) · `integrity_manifest.json` · `run_app.py` · 자산 · 문서/런처
- 매니페스트: edition `배포용` · version `3.0.1` · creator `제작자-김승환` · anchors `app/config.py`, `app/web_main.py`, `app/web/index.html`

## 게시 대상 (GitHub 공식 게시 완료)
1) 공개 저장소 `tmd9878-design/ai-group-releases` · 릴리스 `v3.0.1`
   - 자산: `AI_Group_v3.0.1.zip`, `latest.json`(= `verify/latest_public_v301.json`)
   - 4개 키(dist·laptop·personal·unified) 모두 같은 단일 자산(같은 크기·SHA-256)을 가리킴
   - dist 키는 구버전 정규식 호환용 `filename: AI_Group_dist_v3.0.1.zip` + `download_url` → `AI_Group_v3.0.1.zip`
2) 비공개 다리 저장소 `tmd9878-design/ai-group` · 릴리스 `v3.0.1` (기존 비공개 앱 1회 이사용)
   - 자산: 같은 `AI_Group_v3.0.1.zip`, `latest.json`(= `verify/latest_private_bridge_v301.json`)
   - 구버전 개인/노트북 클라이언트는 `editions.<에디션>.edition` 값이 자신과 같아야 받으므로 bridge 매니페스트는 에디션별 `edition` 필드를 포함

## 부가 파일
- `rules.json`(= `verify/rules_v1.json`): 공개 `main` 브랜치용 원격 핵심 원칙판 v1(기본 14줄) — 앱이 실행 시 + 10분마다 토큰 없이 조회해 버전이 높을 때만 반영
- `release_notes_v301.txt`: 릴리스 본문
- 검증 기록: `VERIFY_SUMMARY.md`, `audit_v301_result.json`, `migration_v301_result.json`, `e2e_v301_result.json`, `build_unified_v301_info.json`
- 최종 갱신(2026-12-30): 좌측 상단 공식 AI그룹 아이콘 · 팀 공용 아이콘(패널/답변 카드/대화방 헤더) · 설정 앱 정보 2줄(버전·제작자) · 860px 관리부 부제/계산기 [값 넣기] 잘림 수정 반영
