# 02. Instagram_TrailLog 인터페이스 및 프로토콜 명세

## 1. 외부 API · 통신 프로토콜 명세

### 1.1 한국관광공사 두루누비 (`Durunubi`, v4.1) & `KorService2`
- **Durunubi**: `https://apis.data.go.kr/B551011/Durunubi` — `GET /routeList`, `GET /courseList` (`serviceKey=<unquote(DURUNUBI_API_KEY)>`, `MobileOS=ETC`, `MobileApp=TrailLog`, `_type=json`, `timeout=20초`) + `GET <gpxpath>` XML.
- **KorService2**: `https://apis.data.go.kr/B551011/KorService2/searchKeyword2` (`arrange=Q`, 허용 타입 `12/14/25/28`, `timeout=15초`). 실패 시 사진 미연동 5장 모드 폴백.

### 1.2 Google Gemini REST API (`v1beta`)
- `POST https://generativelanguage.googleapis.com/v1beta/models/{model}:generateContent?key={GEMINI_API_KEY}`
- 폴백 모델 체인: `[config.GEMINI_MODEL, "gemini-3.1-flash-lite", "gemini-3.5-flash-lite", "gemini-flash-lite-latest", "gemini-3.5-flash"]` (`temperature=0.7`, `timeout=15초`).

### 1.3 GitHub REST API (`2022-11-28`) & `media-assets` Raw CDN
- `GET /repos/{owner}/{repo}` (Public 검증), `GET/POST /git/ref(s)`, `GET/PUT/DELETE /contents/{path}`.
- `GITHUB_TOKEN` 미설정 또는 403 권한 제한 시 로컬 `git` CLI 고아 브랜치 일괄 푸시 폴백.
- 공개 이미지 URL: `https://raw.githubusercontent.com/{repo}/{branch}/{url_encoded_path}` — 업로드 후 최대 4회(1.5초 간격) HTTP 200 & 이미지 Content-Type 검증.

### 1.4 Meta Instagram Graph API (`v24.0`, `https://graph.facebook.com/v24.0`)
- 인증: `access_token=<IG_ACCESS_TOKEN>` (`instagram_content_publish` 권한)
- 엔드포인트:
  1. `GET /{ig_user_id}?fields=id,username,name,media_count`
  2. `GET /{ig_user_id}/content_publishing_limit?fields=config,quota_usage` (일일 한도 100건 사전 체크)
  3. `POST /{ig_user_id}/media` (자식 `is_carousel_item=true`, 부모 `media_type=CAROUSEL`)
  4. `GET /{creation_id}?fields=status_code,status` (`FINISHED` 폴링: 90초/3초 간격)
  5. `POST /{ig_user_id}/media_publish` (`creation_id`)
  6. `GET /{media_id}?fields=id,permalink,timestamp`
  7. `GET /{ig_user_id}/media?fields=id,caption,permalink,timestamp&limit=5` (자가 복구 역조회)
- **일시 오류 판별 (`_is_transient_graph_error`)**:
  - HTTP `429, 500, 502, 503, 504`, `is_transient === true`, `code` ∈ `{1, 2, 4, 9, 17, 32, 613}`, `error_subcode` ∈ `{2207027, 2207032, 2207051}`.
  - 일반 GET 재시도 3회 `(5, 12, 25)초`, 일반 POST 재시도 3회 `(8, 18, 35)초`.
  - **`media_publish` 특수 제어**: `FINISHED` 후 `3.0초` 대기 → `max_retries=0` 호출 → 실패 시 `4.0초` 대기 후 최근 5개 피드(15분 이내, 코스명/첫줄 36자 일치) 역조회해 이미 게시되었으면 자가 복구 성공 처리 → 미게시일 때만 `(12, 25, 45)초` 대기 후 재시도.
- **Meta 제약**: 캐러셀 최대 `10`장, 캡션 최대 `2,200`자, RGB JPEG(`quality=92`) 필수(PNG 거부).

### 1.5 Slack Web API 및 `Slack_AutoBot` 연동 계약
- **로컬 실행 보고 (`main.py` `notify_slack_published()`)**: `GITHUB_ACTIONS=true`일 때는 중복 알림 방지를 위해 생략하고, 로컬 수동 발행 시에만 Slack DM 본문(`thread_ts` 미전송)으로 게시 결과를 보고.
- **클라우드 실행 로그 캡처 (`auto_publish.yml`)**: `set -o pipefail` + `python main.py "${ARGS[@]}" 2>&1 | tee /tmp/traillog_run.log`로 표준에러(traceback)까지 캡처해 실패 시 Slack 보고서에 실제 원인을 포함(커밋 `a58293f`).
- **`Slack_AutoBot` 원격 연동**: 한글 별칭(`!실행 인스타`, `!실행 트레일로그 드라이런`), `inputs.slack_channel_id` 자동 주입, 매일 19:30 KST 워치독의 `published_history.json` 당일 목표 5건 미달 감지 연동.

## 2. 데이터 구조 · 상태 저장 스키마
- **`published_history.json`**:
  ```json
  {
    "published": [
      {
        "crs_idx": "T_CRS_MNG0000004239",
        "course_name": "해파랑길 1코스",
        "style": "ocean",
        "media_id": "18500601427107939",
        "permalink": "https://www.instagram.com/p/DgED7vej9uu/",
        "slide_count": 9,
        "published_at": "2026-11-23T00:10:46+0000"
      }
    ]
  }
  ```
- **코스 산출물 (`output/<crs_idx>_<코스명>/`)**: `slide_01_cover.png` ~ `slide_10_info.png` (2자리 제로패딩), `photos/`, `caption.txt`, `course_data.json`, `instagram_preview.html`, `publish_result.json`.

## 3. 모듈 경계 (Boundary) 시그니처
- `DurunubiClient.get_course_bundle(course_item: dict, route_map: dict|None=None) -> dict[str, Any]`
- `TourPhotoClient.collect_course_photos(bundle: dict, photos_dir: Path) -> dict[str, Any]`
- `select_theme_style(bundle: dict) -> tuple[str, dict[str, Any]]`
- `generate_instagram_copy(bundle: dict) -> dict[str, Any]`
- `render_carousel_cards(bundle: dict, copy: dict, out_dir: Path, style: str="forest") -> list[Path]`
- `InstagramCarouselPublisher.publish_slides(slide_paths, caption, *, course_key, course_name="", style="", crs_idx="", dry_run=False, force=False, cleanup_media=False) -> dict[str, Any]`

## 4. 필요 API 키 · 토큰 · 시크릿 참조표 (평문 금지)

| 환경변수 / Secret명 | 필수 여부 | 용도 | 저장 위치 / 공통 참고 |
| :--- | :--- | :--- | :--- |
| `DURUNUBI_API_KEY` | 필수 | 두루누비 API v4.1 (`TOUR_API_KEY` 미설정 시 사진 API 공용) | `.env` / GitHub Secrets / `GoogleAI_PJT\token.txt` |
| `IG_USER_ID` / `IG_ACCESS_TOKEN` | 게시 필수 | Instagram `@trailllog` Graph API v24.0 인증 | `.env` / GitHub Secrets / `GoogleAI_PJT\token.txt` |
| `GEMINI_API_KEY` / `GEMINI_MODEL` | 선택 | 카피/캡션 생성 (미지정 시 규칙 폴백) | `.env` / GitHub Secrets / `GoogleAI_PJT\token.txt` |
| `GITHUB_TOKEN` | 선택 | `media-assets` 업로드 (Actions 자동 주입, 로컬 미설정 시 git 폴백) | GitHub Actions / `.env` |
| `SLACK_BOT_TOKEN` / `SLACK_REPORT_CHANNEL_ID` | 선택 | 게시 결과 Slack DM 보고 | `.env` / GitHub Secrets / `GoogleAI_PJT\token.txt` |

## 5. 타 프로젝트 이식 및 재사용 가이드
- **변경할 Config**: `config.py`의 `BRAND_NAME`, `BRAND_HANDLE`, `BRAND_AVATAR_TEXT`, `MOBILE_APP_NAME`, `GITHUB_REPO`, `GITHUB_MEDIA_BRANCH`.
- **하드코딩 제약**: `card_renderer.py`/`style_ocean.py` 헤더 문구(`"TRAILLOG · FOREST/OCEAN GUIDE"`), `1080×1350` 캔버스 규격, `main.py`의 `route_keywords = ("DMZ", "해파랑길", "남파랑길", "서해랑길")`, `caption_writer.py`의 `#두루누비` 필수 해시태그.
