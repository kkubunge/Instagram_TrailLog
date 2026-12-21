# 04. Instagram_TrailLog 작업 인계서 (기준일: 2026-12-21)

## 1. 완료된 기능 및 실운영 누적 현황
- **원격 동기화 완료 기준(`e89b9af`) `published_history.json` 실측**:
  - **총 게시 완료**: **135건** (기간: `2026-11-23` ~ `2026-12-21T00:02:43+0000`)
  - **최근 게시 코스**: `해파랑길 47코스`
  - **스타일 분포**: `ocean` **96건** / `forest` **39건**
  - *(※ 걷기 `DNWW` 174개 코스 중 135개 완료 — **잔여 약 39코스**, 5회/일 기준 약 8일 이내 소진 예정!)*
- 두루누비 v4.1 + GPX 파싱 + `KorService2` 실사 사진 + `forest`/`ocean` 자동 판별 + Pillow 5~10장 카드뉴스 + GitHub `media-assets` 호스팅 + Meta v24.0 발행(2207051 자가 복구) + 노선 순환 회전 + Cloudflare Cron/GitHub Actions/Slack 보고 전체 완료.

## 2. 미완성 / 알려진 한계 / TODO
- **걷기(`DNWW`) 174개 코스 소진 임박**: 잔여 약 39코스 소진 시 `courses`가 비어 `return 1` 실패 발생 → 자전거(`DNBW`) 전환 또는 리마인드 재발행 정책 결정이 시급함.
- **자동화된 단위 테스트(`tests/`) 부재**: 현재 pytest 스위트 없음(`--check`/`--dry-run` 수동 검증).
- **`_Doc/TrailLog_시스템_및_개발_매뉴얼.md` 5장 구버전 설명 잔존**: GitHub Actions `schedule` 기준으로 적혀 있어 Cloudflare Workers Cron 구조로 현행화 필요.
- **`media-assets` 브랜치 누적**: `auto_publish.yml`에 `--cleanup-media` 미포함으로 게시 이미지 JPEG가 누적 중.

## 3. 테스트 검증 방법
```powershell
cd d:\99_MyPJT\GoogleAI_PJT\Instagram_TrailLog

# 1) 계정·일일 한도·GitHub Public 상태 점검 (게시 없음)
.\.venv\Scripts\python.exe instagram_publisher.py --check

# 2) 로컬 카드뉴스 & 2종 스타일 비교 생성 (게시 없음)
.\.venv\Scripts\python.exe main.py --brd 걷기 --keyword "남파랑길 2코스" --style all --count 1

# 3) 기존 폴더 업로드 드라이런 (게시 없음)
.\.venv\Scripts\python.exe instagram_publisher.py --dir output\<코스폴더> --dry-run --force
```
- **기대 출력**: `--check`는 `@trailllog`, 일일 게시 한도(`X / 100`), `Public=True` 출력. `--dry-run`은 `status: "dry_run"`, `slide_count`, `total_jpeg_kb`, `caption_length` JSON 출력.
- **클라우드 점검**: GitHub Actions `Auto Publish TrailLog Carousel` 수동 실행 시 `dry_run: true`로 검증.

## 4. 다음 개발 시작점 (Next Steps)
1. **최우선: 걷기 코스 소진 대비**: 잔여 ~39코스 소진 전 자전거(`DNBW`) 자동 폴백 또는 재발행/리마인드 정책 추가.
2. `tests/` 단위 테스트 스위트 추가 (`select_theme_style`, `extract_spot_keywords`, `extract_map_spots`, `_interleave_courses_by_route`, `_is_transient_graph_error`).
3. `_Doc/TrailLog_시스템_및_개발_매뉴얼.md` 5장을 Cloudflare Workers Cron 아키텍처에 맞게 현행화.
4. `media-assets` 브랜치 용량 관리 정책 수립(Meta 발행 완료 후 `--cleanup-media` 안전성 1회 테스트 후 적용 검토).
