# 03. Instagram_TrailLog 의사결정 기록(ADR) 및 함정/제약 (Do Not Touch)

## 1. 기술적 의사결정 (ADR)

### ADR-1. Pillow 순수 파이썬 렌더링 채택 (헤드리스 브라우저 미사용)
- Playwright/Chromium 없이 `pillow==13.0.0`만으로 1~2초 내 결정론적 `1080×1350px` PNG 생성, GPX 경로, 충돌 회피 콜아웃, 고도 차트, 벡터 북마크 아이콘을 정밀 제어.

### ADR-2. GitHub Public `media-assets` 브랜치 호스팅 + `git` CLI 폴백
- Meta Graph API는 공개 HTTPS URL 크롤링만 허용하므로 별도 S3/Cloudinary 비용 없이 공개 저장소 `media-assets` 고아 브랜치를 무료 이미지 호스트로 사용. Fine-grained PAT 403 시 로컬 `git` CLI로 자동 폴백(커밋 `dc8237e`).

### ADR-3. GitHub `schedule` → Cloudflare Workers Cron(`Slack_AutoBot`) 이관
- 커밋 `064b0a2` → `e4e3458`: GitHub 자체 `schedule` cron 정각 드롭 회피를 위해 `Slack_AutoBot` Cloudflare Workers Cron(`0 0,2,4,6,8 * * *`) → `workflow_dispatch`로 완전 이관.

### ADR-4. Meta API `code=4` / `subcode=2207051` 자가 복구 및 3초 쿨다운
- 커밋 `a58293f`: `FINISHED` 직후 즉시 `media_publish` 호출 시 오류를 반환하면서도 실제 피드에는 게시가 완료되는 현상 대응. 3초 대기 + 오류 시 최근 5개 피드 역조회로 중복 게시 원천 차단 및 이력 자가 복구.

### ADR-5. 노선 순환 회전(Rotation) 도입
- 초기 `--round-robin`은 항상 `DMZ`부터 시작해 단발 `--count 1` 실행 시 `DMZ`만 연속 발행되었음(`forest` 쏠림 원인). `published_history.json` 직전 게시 코스의 **다음 노선**부터 회전하도록 수정(커밋 `a58293f`).

### ADR-6. GPX 근접도 2단계 임계값 (`5.0km` 수집 / `3.5km` 지도 표기)
- 동명 타 지역 오매칭 방지를 위해 사진 수집은 5km 이내 우선, 지도/고도 차트 마커는 궤적 왜곡 방지를 위해 3.5km 이내만 표기.

## 2. 건드리면 안 되는 제약 (Do Not Touch)

1. **`media_publish` 순서 및 자가 복구 로직 생략 금지**:
   - `FINISHED` → `time.sleep(3.0)` → `media_publish(max_retries=0)` → 오류 시 `_find_recently_published_media()` 확인 → 미게시일 때만 재시도.
   - Meta Graph API는 게시물 삭제 엔드포인트가 없으므로 중복 업로드 시 수동 삭제만 가능!
2. **PNG → RGB JPEG(`quality=92`) 변환 필수**: Meta API가 PNG를 거부하므로 변환 로직 제거 금지.
3. **GitHub 저장소 `Public` 상태 유지 필수**: Private 전환 시 `raw.githubusercontent.com`을 Meta 크롤러가 못 읽어 `verify_repo()`에서 즉시 차단됨. (시크릿 절대 커밋 금지!)
4. **Actions Pretendard 압축 해제 경로 유지** (커밋 `62aec1c`): ZIP 내 `public/static/alternative/*.ttf`를 `unzip -o -j`로 `fonts/`에 평탄화 추출해야 함.
5. **테스트 시 `--dry-run` / `--dry-run-publish` 필수 사용**: 실제 게시 시 API 삭제 불가.
6. **슬라이드 파일명 2자리 제로패딩(`slide_01_`~`slide_10_`) 유지**: 사전순 정렬로 캐러셀 순서가 결정됨.
7. **`auto_publish.yml` 표준에러 캡처(`2>&1 | tee /tmp/traillog_run.log`) 및 `GITHUB_ACTIONS=true` 로컬 중복 알림 방지 유지**: 실패 원인 누락 및 성공 알림 2중 발송 방지.

## 3. 해결된 트러블슈팅 이력

| 증상 | 원인 | 해결책 |
| :--- | :--- | :--- |
| Meta `code=190` 오류 | `IG_ACCESS_TOKEN` 만료/무효화 | 장기 토큰/시스템 사용자 토큰 재발급 후 `.env` 및 GitHub Secret 갱신 |
| Meta `code=4` / `subcode=2207051` (`a58293f`) | `FINISHED` 직후 게시 호출 Rate Limit/불일치 | 3초 쿨다운 + 최근 피드 역조회 자가 복구 + 백오프 재시도 |
| GitHub Actions 폰트 미발견 (`62aec1c`) | Pretendard ZIP 하위 경로 불일치 | `public/static/alternative/*.ttf`를 `fonts/`로 평탄화 추출 |
| `_Doc/` 매뉴얼 5장 구버전 설명 잔존 | GitHub `schedule` 기준 과거 문서 | 실제 운영은 Cloudflare Workers Cron + `workflow_dispatch` (`README.md`, `auto_publish.yml`) |
| 공개 저장소 `README.md` 내 계정/DM ID 노출 | 초기 문서 작성 시 예시로 실ID 기재 | 2026-12-21 `178414xxxxxxxxxxx` / `D0XXXXXXXXX`로 익명화 마스킹 완료 |
