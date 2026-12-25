# 소재함

자동 초안 작업이 매번 읽는 파일입니다. 위에서부터 안 쓴 것을 골라 글로 만들고, 쓰고 나면 `쓴 것`으로 옮깁니다.

소재는 한 줄이면 충분합니다. **막혔던 것 / 찾아본 것 / 헷갈렸던 것**이면 뭐든 글이 됩니다. 정답까지 안 적어도 됩니다 — 막혔다는 사실 자체가 글감입니다.

## 안 쓴 것

- PDF를 읽는 도구가 안 열려서 Swift PDFKit으로 글자를 뽑은 것 → 상세: `notes/소재/pdfkit-swift-extract-text-pdftoppm-missing.md` (학교 포트폴리오 발표 준비 중 나온 글감, 2026-12-25)
- HTML 1920x1080을 헤드리스 Chrome으로 PDF로 만들 때 이미지가 넘친 것 (※Chrome 실행 인자 전체는 기록 없음 — 지어내지 말 것) → 상세: `notes/소재/html-1920-chrome-print-pdf-image-overflow.md` (학교 포트폴리오 발표 준비 중 나온 글감, 2026-12-25)
- 제출하려던 폴더의 설정 파일에 DB 비밀번호가 평문으로 있었던 것 (※비밀번호 값·프로젝트명·실제 경로 쓰지 말 것. 일반 대안은 "일반 관행"으로만, 적용한 척 금지) → 상세: `notes/소재/plaintext-db-password-in-application-yaml.md` (학교 포트폴리오 발표 준비 중 나온 글감, 2026-12-25)
- 브라우저 패널이 `file://` 페이지를 못 열어서 로컬 서버로 띄운 것 → 상세: `notes/소재/browser-panel-file-url-blocked-local-http-server.md` (학교 포트폴리오 발표 준비 중 나온 글감, 2026-12-25)
- 0.5배 스크린샷을 보고 클릭했더니 엉뚱한 곳이 눌린 것 → 상세: `notes/소재/half-scale-screenshot-click-coordinate-frame.md` (학교 포트폴리오 발표 준비 중 나온 글감, 2026-12-25)
- `<details>` 아코디언의 "모두 닫기" 버튼이 폰에서 안 먹었다는 제보 (※원인 미확정 — 단정 금지, "확인 못 했다"로 쓸 것) → 상세: `notes/소재/details-close-all-button-phone-unconfirmed.md` (학교 포트폴리오 발표 준비 중 나온 글감, 2026-12-25)
- 발표 시간을 "글자 수 ÷ 5"로 계산해서 대본 길이를 맞춘 것 (※초당 5글자는 가정값, 실측 아님 — 그대로 밝힐 것) → 상세: `notes/소재/script-length-chars-div-5-estimate.md` (학교 포트폴리오 발표 준비 중 나온 글감, 2026-12-25)
- 테스트는 다 통과했는데 버튼을 누르니 view is not defined → 상세: `notes/소재/view-is-not-defined-test-skips-render.md` (하나원픽CUP 본선작 "고스트 런" 개발 중 나온 글감, 2026-12-16)
- Canvas에서 캐릭터 색을 바꿨더니 탁해짐 → 상세: `notes/소재/canvas-color-blend-tint-muddy.md` (하나원픽CUP 본선작 "고스트 런" 개발 중 나온 글감, 2026-12-16)
- Claude 데스크톱 앱을 쓰는데 터미널에서 claude 명령이 안 됨 (※토큰 원문 절대 넣지 말 것) → 상세: `notes/소재/desktop-app-claude-command-not-found-mcp-add.md` (하나원픽CUP 본선작 "고스트 런" 개발 중 나온 글감, 2026-12-16)
- 에디터 화면에는 내 게임이 안 보이는데 Launch에는 나온다 → 상세: `notes/소재/editor-view-empty-launch-shows-game.md` (하나원픽CUP 본선작 "고스트 런" 개발 중 나온 글감, 2026-12-16)
- 친구 고스트만 색이 검게 나옴 → 상세: `notes/소재/rival-ghost-sprite-missing-from-prebuilt-list.md` (하나원픽CUP 본선작 "고스트 런" 개발 중 나온 글감, 2026-12-16)
- [확인 필요] CORS를 열었는데도 https 페이지에서 localhost fetch가 실패 (※원인 미확인 — 원인을 단정하지 말고 "확인 못 했다"로 쓸 것) → 상세: `notes/소재/https-page-fetch-localhost-failed-unconfirmed.md` (하나원픽CUP 본선작 "고스트 런" 개발 중 나온 글감, 2026-12-16)

## 쓴 것

- 2026-12-25 — 휴지통에 있는 HEIC 사진을 sips로 열려니 Error 13, cp로 꺼내려니 Operation not permitted가 난 것 (원인 미확인) → `posts/2026-12-25-trash-heic-sips-error13-cp-operation-not-permitted.md`
- 2026-12-23 — 맥에서 FAT32 USB로 복사했는데 diff가 모든 파일을 "Only in"으로 보여 줌, 유니코드 정규화(NFC/NFD) 차이 → `posts/2026-12-23-mac-fat32-usb-diff-only-in-nfc-nfd.md`
- 2026-12-21 — "아끼면 이긴다"로 설계했는데 시뮬레이션에서는 마지막 날 다 잡는 게 이김, 마리당 보너스를 문턱 보너스로 바꾼 것 → `posts/2026-12-21-sim-last-day-grab-wins-threshold-bonus.md`
- 2026-12-16 — encodeURIComponent는 점(.)을 이스케이프하지 않는다 → `posts/2026-12-16-encodeuricomponent-dot-not-escaped.md`
- 2026-12-18 — 스테이지 잠금 기능 추가 후 테스트가 멈춘 것, 시작되지 않은 게임을 기다리는 while 문 → `posts/2026-12-18-stage-lock-countdown-while-loop-test-hang.md`
- 2026-12-20 — 맥에서 timeout 명령이 없다고 나온 것, 백그라운드 실행과 kill로 대신한 것 → `posts/2026-12-20-mac-timeout-command-not-found.md`
- 2026-09-28 — GitHub Pages로 0원 블로그 만들기 → `posts/2026-09-28-github-pages-blog.md`
- 2026-09-28 — 애드센스 연령 요건 알아본 것 → `posts/2026-09-28-adsense-age.md`
- 2026-09-28 — GitHub Actions로 Pages 배포할 때 Source를 "GitHub Actions"로 바꿔야 하는 것 → `posts/2026-09-28-github-actions-pages-source.md`
- 2026-09-30 — git push가 403으로 막혔던 것, 저장소 생성과 앱 권한은 별개인 것 → `posts/2026-09-30-git-push-403-app-permission.md`
- 2026-10-02 — 배포는 성공했는데 사이트는 옛날 내용이 보이던 것 (캐시, ?v=2로 확인) → `posts/2026-10-02-github-pages-cache-busting.md`
- 2026-10-04 — frontmatter의 draft 플래그로 글 숨기기 — 빌드 스크립트에서 어떻게 걸러내나 → `posts/2026-10-04-draft-flag-build-filter.md`
- 2026-10-05 — sitemap.xml을 빌드할 때 자동으로 만들기 — build.mjs 코드로 확인 → `posts/2026-10-05-sitemap-auto-generation.md`
- 2026-10-07 — RSS 피드를 직접 만들어보기 — 생각보다 형식이 단순함 → `posts/2026-10-07-rss-feed-format.md`
- 2026-10-09 — 마크다운 frontmatter를 라이브러리 없이 파싱하기 — 정규식 파서를 직접 테스트해서 되는/안 되는 경우 확인 → `posts/2026-10-09-frontmatter-regex-parser-edge-cases.md`
- 2026-10-11 — 태그별 페이지를 자동으로 만들기 — build.mjs에 이미 있던 tagPage()와 슬러그 인코딩/디코딩 확인 → `posts/2026-10-11-tag-page-auto-generation.md`
- 2026-10-14 — 캔버스 애니메이션이 첫 프레임에서 멈춰 단서 화면이 비었던 버그, open() 인자 평가 순서가 원인 → `posts/2026-10-14-canvas-animate-first-frame-stop.md`
- 2026-10-16 — element.append(null)이 화면에 "null" 글자를 찍는 것, ParentNode.append()의 문자열 변환 동작 → `posts/2026-10-16-append-null-renders-text.md`
- 2026-10-18 — 서버 권위 게임인데도 웹소켓 메시지에 정답이 실려 있던 문제, 화면 그릴 재료와 정답을 안 나눠서 생긴 것 → `posts/2026-10-18-websocket-answer-leak.md`
- 2026-10-19 — 이동 검증을 도착점만 하면 벽·함정을 뛰어넘을 수 있는 것, 경로 전체가 아니라 좌표만 검사했던 것 → `posts/2026-10-19-movement-path-validation-bypass.md`
- 2026-10-21 — 작업증명(PoW) 난이도를 토큰 서명에 넣어야 하는 이유, 난이도별 토큰 바꿔치기·재사용을 막는 법 → `posts/2026-10-21-pow-difficulty-token-signature.md`
- 2026-10-23 — D1 배치에서 changes()로 "새로 들어갔을 때만 지급" 만들기 — 멱등 정산 크론 → `posts/2026-10-23-d1-batch-changes-idempotent-payout.md`
- 2026-10-25 — 한국 시간 기준 "이번 달" 경계를 UTC 타임스탬프로 구하기 → `posts/2026-10-25-kst-month-boundary-utc.md`
- 2026-10-26 — wrangler logout 후 비대화형 환경에서 나는 "non-interactive environment" 에러 → `posts/2026-10-26-wrangler-non-interactive-login-error.md`
- 2026-10-28 — 공개 관제실 숫자 대부분이 테스트 트래픽이었던 것, 비밀 헤더로 자체 점검 분리 → `posts/2026-10-28-selftest-header-exclude-public-stats.md`
- 2026-10-30 — Durable Object에서 예전 웹소켓을 close(4001) 했는데 로컬 테스트에서 닫힘 이벤트가 안 왔던 것 → `posts/2026-10-30-durable-object-websocket-close-4001-local-test.md`
- 2026-11-01 — 샌드박스에서 yt-dlp로 인스타 릴스가 안 받아질 때, 브라우저 안에서 원본 mp4 주소 뽑기 → `posts/2026-11-01-instagram-reels-dash-fragment-to-full-mp4.md`
- 2026-11-02 — 인스타 video 요소를 다른 위치로 옮겼더니 화면이 검게 나온 이유, MSE blob 버퍼 분리 → `posts/2026-11-02-instagram-video-element-move-mse-black-screen.md`
- 2026-11-04 — 숨겨진 탭에서 video.play()가 AbortError로 실패하고 requestAnimationFrame이 멈춘 문제 → `posts/2026-11-04-hidden-tab-video-play-abort-raf-stall.md`
- 2026-11-06 — Pillow에서 Noto Sans CJK .ttc로 한국어 글꼴 고르기 — index 파라미터 → `posts/2026-11-06-pillow-noto-sans-cjk-ttc-index.md`
- 2026-11-09 — 무료 오프라인 한국어 TTS(sherpa-onnx + Supertonic 3)와 화자 번호 남녀 구분하기 — 기본 주파수 실측 → `posts/2026-11-09-sherpa-onnx-supertonic-korean-tts-speaker-gender.md`
- 2026-11-11 — pip으로 Blender(bpy) 설치해 헤드리스 3D 렌더링 — CPU 렌더 시간 실측 → `posts/2026-11-11-pip-bpy-blender-headless-render-cpu-time.md`
- 2026-11-13 — 인스타 릴스 자동 게시: Instagram Login 방식은 페이스북 페이지 없이 되지만 영상은 공개 URL이어야 하는 것 → `posts/2026-11-13-instagram-reels-publish-login-without-facebook-page.md`
- 2026-11-15 — Meta 개발자 대시보드에서 토큰은 나오는데 인스타 숫자 ID가 안 보이던 것, /me 조회로 해결 → `posts/2026-11-15-instagram-graph-me-lookup-account-id.md`
- 2026-11-16 — GitHub Actions에서 fine-grained PAT로 다른 저장소에 push할 때 "Invalid username or token" 났던 것 → `posts/2026-11-16-github-actions-fine-grained-pat-push-invalid-token.md`
- 2026-11-18 — GitHub Actions cron으로 "3일마다" 실행하기, ubuntu-latest 환경 변경 공지 → `posts/2026-11-18-github-actions-cron-every-3-days-ubuntu-migration.md`
- 2026-11-23 — 공모전 본선 진출작 FORTRESS가 지금 모습이 되기까지, 시리즈를 여는 글 (1부 소재 10편 목록) → `posts/2026-11-23-fortress-contest-finalist-series-intro.md`
- 2026-11-25 — JS 정규식 `\s`가 NBSP(U+00A0)까지 지워 코드 예시 들여쓰기가 사라진 것 → `posts/2026-11-25-js-regex-whitespace-nbsp.md`
- 2026-11-27 — 같은 블록에서 const를 두 번 선언하면 스크립트 전체가 안 돌아 headless --dump-dom 결과가 비는 것 → `posts/2026-11-27-duplicate-const-dump-dom-empty.md`
- 2026-11-29 — `style="..."` 안에 큰따옴표 글꼴 이름을 넣으면 속성이 끊겨 글자가 작고 검게 나온 것 → `posts/2026-11-29-style-attribute-double-quote-font-name.md`
- 2026-11-30 — HTML 발표자료를 Chrome headless로 슬라이드 크기 PDF로 뽑기, 웹폰트·링크가 PDF에 들어갔는지 확인한 방법 → `posts/2026-11-30-chrome-headless-html-to-slide-pdf.md`
- 2026-12-02 — 제2회 AI 활용 공모전 본선 발표(11-28)에서 FORTRESS로 대상(1등)·서울시장상 수상 → `posts/2026-12-02-fortress-contest-grand-prize-result.md`
- 2026-12-04 — HTML 슬라이드를 수정 가능한 PPTX로 옮기기, getBoundingClientRect() 위치를 EMU(1px=6350)로 바꿔 python-pptx로 다시 만든 것 → `posts/2026-12-04-html-slides-to-editable-pptx-emu.md`
- 2026-12-06 — 줄마다 다른 글상자로 넣었더니 파워포인트에서 글꼴 폭 차이로 글자가 겹친 것, 같은 카드 안 글을 한 글상자로 합쳐 95개에서 45개로 → `posts/2026-12-06-pptx-textbox-merge-font-width-overlap.md`
- 2026-12-07 — 구글 슬라이드에서 열었다 저장한 PPTX가 파워포인트에서 다시 깨지는 것, 고정 줄 간격이 배수로 바뀌고 표 크기가 망가짐 → `posts/2026-12-07-google-slides-roundtrip-breaks-pptx.md`

## 글이 되는 것 / 안 되는 것

| 대화에서 나온 말 | 글이 되나 |
| --- | --- |
| "이 에러 났는데 왜 이러지" | 된다 — 남도 똑같이 검색한다 |
| "이 개념이 헷갈려" | 된다 — 헷갈리는 지점이 곧 검색어다 |
| "이거 찾는 데 한참 걸렸어" | 된다 — 제일 좋은 글감 |
| "오늘 급식 맛있었다" | 안 된다 — 글의 톤으로만 |
| 친구 이야기, 남 이야기 | 안 쓴다 |
