# 01. Instagram_TrailLog 시스템 아키텍처

## 1. 프로젝트 개요
- **목적**: 한국관광공사 **두루누비 정보 서비스(`Durunubi`, v4.1)** Open API, 실측 **GPX 경로·고도 XML**, **국문 관광정보(`KorService2`) 실사 사진·GPS**, **Gemini REST API**를 결합해 **4:5(`1080×1350px`) 인스타그램 캐러셀 카드뉴스(5~10장)**를 Pillow로 렌더링하고, GitHub 공개 브랜치(`media-assets`) 호스팅 + **Meta Instagram Graph API(`v24.0`)**로 `@trailllog` 계정에 자동 발행하는 파이프라인.
- **클라우드 무인 스케줄러**: 외부 `Slack_AutoBot`의 **Cloudflare Workers Cron(`0 0,2,4,6,8 * * *` = 매일 KST 09/11/13/15/17시, 5회/일)** → GitHub Actions `workflow_dispatch` 트리거(`.github/workflows/auto_publish.yml`) + 19:30 KST 워치독.
- **GitHub 저장소**: `https://github.com/kkubunge/Instagram_TrailLog.git` (기본 브랜치: `main`, **반드시 Public 유지**)

## 2. 실행 및 빌드 환경

| 항목 | 구성 / 버전 |
| :--- | :--- |
| 런타임 | Python `3.12.10` (로컬 `.venv`) / GitHub Actions `ubuntu-latest` Python `3.12` |
| 이미지 렌더링 | `pillow==13.0.0` (Playwright/Chromium 미사용) |
| HTTP / TLS / 설정 | `requests==2.34.2`, `urllib3==2.8.0`, `certifi==2026.10.23`, `charset-normalizer==3.5.2`, `idna==3.20`, `python-dotenv==1.2.4` |
| 한글 폰트 | 로컬 `fonts/`/`C:/Windows/Fonts` 탐색, Actions `Pretendard v1.3.9` 캐싱(`actions/cache@v4`, 실패 시 `fonts-nanum`) |

### 주요 실행 명령어
```powershell
# 카드뉴스 생성 & 로컬 미리보기 (업로드 없음)
.\.venv\Scripts\python.exe main.py --brd 걷기 --count 1
.\.venv\Scripts\python.exe main.py --brd 걷기 --keyword "해파랑길 1코스" --count 1
.\.venv\Scripts\python.exe main.py --brd 걷기 --style all --count 1     # forest+ocean 비교
.\.venv\Scripts\python.exe main.py --brd 걷기 --no-photos --count 1     # 기본 5장 모드

# 운영 동일 원스톱 명령 (노선 순환 + 중복 제외 + 일일 상한 5건 + 게시)
.\.venv\Scripts\python.exe main.py --brd 걷기 --style auto --skip-published --round-robin --max-daily 5 --count 1 --publish

# 독립 게시기 / 연결 점검 (실제 게시 없는 --check / --dry-run)
.\.venv\Scripts\python.exe instagram_publisher.py --check
.\.venv\Scripts\python.exe instagram_publisher.py --dir output\<코스폴더> --dry-run
```

## 3. 디렉터리 트리
```text
Instagram_TrailLog/
├── .github/workflows/auto_publish.yml  # 클라우드 발행·폰트 캐시·이력 커밋·Slack 보고 (259줄)
├── config.py                           # .env, @trailllog 상수, 코드 매핑, SSL/폰트 탐색 (240줄)
├── durunubi_api.py                     # 두루누비 routeList/courseList 및 GPX XML 파서 (304줄)
├── tour_photo_api.py                   # KorService2 키워드 추출·GPX 근접도·사진 수집 (462줄)
├── theme_selector.py                   # 텍스트 가중치 기반 forest vs ocean 자동 판별 (303줄)
├── caption_writer.py                   # Gemini 카피/캡션/해시태그 및 규칙 폴백 (210줄)
├── card_common.py                      # 1080×1350 상수, FontSet, GPX 지도, 콜아웃, 고도차트 (736줄)
├── card_renderer.py                    # 스타일 레지스트리 및 forest 렌더러 (745줄)
├── style_ocean.py                      # ocean 브리즈 렌더러 (705줄)
├── preview_builder.py                  # 모바일 미리보기/스타일 비교 HTML (671줄)
├── instagram_publisher.py              # GitHub media-assets 호스팅 & Meta v24.0 발행기 (1,024줄)
├── main.py                             # 통합 CLI, 노선 순환 회전, 일일 상한/간격 가드 (438줄)
├── published_history.json              # 게시 완료 코스 이력 (Git 추적, 현재 135건)
├── requirements.txt                    # 고정 의존성 7개
├── .env.example / .gitignore           # .env, token.txt, _Doc/, output/, fonts/ 제외
└── output/ / _Doc/                     # (.gitignore) 생성 산출물 및 매뉴얼
```

## 4. 핵심 데이터 흐름

```mermaid
flowchart TD
  CRON["Cloudflare Workers Cron (KST 09/11/13/15/17시)"] --> GHA["GitHub Actions: auto_publish.yml"]
  GHA --> MAIN["main.py (일일 상한 5건 + 노선 순환 회전)"]
  MAIN --> DUR["durunubi_api.py (routeList/courseList + GPX XML)"]
  DUR --> THEME["theme_selector.py (forest vs ocean 자동 판별)"]
  DUR --> PHOTO["tour_photo_api.py (KorService2 실사 사진, GPX 5km 이내 우선)"]
  THEME --> RENDER["card_common / card_renderer / style_ocean (Pillow 1080x1350 PNG 5~10장)"]
  PHOTO --> RENDER
  DUR --> COPY["caption_writer.py (Gemini 4모델 폴백 / 규칙 폴백)"]
  RENDER --> HOST["GitHub media-assets 브랜치 (JPEG q=92, REST + git CLI 폴백)"]
  COPY --> PUB["instagram_publisher.py (Meta Graph v24.0)"]
  HOST --> PUB
  PUB --> RECOV["FINISHED 후 3초 대기 -> media_publish -> 오류 시 피드 역조회 자가복구"]
  RECOV --> HIST["published_history.json 갱신 및 [skip ci] 커밋"]
  HIST --> SLACK["Slack DM 결과 보고"]
```

## 5. 핵심 파일 · 클래스 · 함수 1줄 매핑표

| 파일 | 핵심 심볼 | 1줄 역할 |
| :--- | :--- | :--- |
| `config.py` | `resolve_brd_div()`, `create_http_session()`, `get_font_paths()` | 걷기/자전거·시도코드 매핑, OS SSL 어댑터, 크로스플랫폼 한글 폰트 탐색 |
| `durunubi_api.py` | `DurunubiClient`, `clean_text()`, `parse_bullet_lines()` | 두루누비 API 조회 및 `gpxpath` XML 좌표·고도 통계 파싱 |
| `tour_photo_api.py` | `extract_spot_keywords()`, `TourPhotoClient.collect_course_photos()` | 서술형 스팟명 키워드 추출, `KorService2` 검색, GPX 5km 근접 정렬 및 저장 |
| `theme_selector.py` | `select_theme_style()` | 가중치·비중복 스팬·산 이름 정규식 기반 `forest`/`ocean` 자동 판별 |
| `caption_writer.py` | `generate_instagram_copy()`, `_call_gemini()`, `_generate_fallback_copy()` | Gemini 4개 모델 폴백, `#두루누비` 보장, 최종 캡션 조립 |
| `card_common.py` | `FontSet`, `fit_wrapped_text()`, `extract_map_spots()`, `draw_elevation_chart()` | 자동 폰트 축소, GPX 3.5km 스팟 투영, 겹침방지 콜아웃, 고도 차트 |
| `card_renderer.py` | `STYLE_META`, `STYLE_REGISTRY`, `render_forest_slides()`, `render_carousel_cards()` | 스타일 디스패처 및 `forest` PNG 슬라이드 생성 |
| `style_ocean.py` | `render_ocean_slides()` | `ocean` 브리즈 PNG 슬라이드 생성 |
| `preview_builder.py` | `build_instagram_preview()`, `build_style_compare_page()` | `@trailllog` 모바일 목업 HTML 및 2종 동기화 비교 HTML 생성 |
| `instagram_publisher.py` | `GitHubMediaHost`, `InstagramCarouselPublisher`, `count_published_today_kst()` | `media-assets` 호스팅, Meta v24.0 캐러셀 발행, 2207051 자가 복구, 이력 관리 |
| `main.py` | `_interleave_courses_by_route()`, `notify_slack_published()`, `main()` | 노선 순환 회전(`DMZ→해파랑길→남파랑길→서해랑길`), 일일 상한·간격 가드 |
