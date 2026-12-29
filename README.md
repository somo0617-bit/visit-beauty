# 온기 — 대전·충청 어르신 방문 미용 랜딩페이지

- 단일 HTML 파일(`index.html`), 외부 라이브러리 없음
- 폰트: Pretendard(CDN) 본문, Noto Serif KR(Google Fonts) 제목
- 이미지: `assets/hero-tools.jpg` (Unsplash, Lera Kogan — https://unsplash.com/photos/eAlcaMVJYNg), `assets/facility-room.jpg` (Pexels, Helena Jankovičová Kováčová — https://www.pexels.com/photo/lounge-area-with-vintage-design-10576704/) — 사람 얼굴 없는 도구·공간 실사 사진, 상업적 무료 라이선스(출처 표기 불필요)
- 검색 노출: `index.html`에 canonical·Open Graph·JSON-LD(LocalBusiness + FAQPage) 포함, `robots.txt` 전체 허용 + `sitemap.xml` 등록 (정식 주소 `https://somo0617-bit.github.io/visit-beauty/`)
- 상담 연결(2026-12-29 오픈): `CONFIG.formReady: true`
  - `이메일로 상담 신청` — 입력값을 모아 `mailto:loveboy1000@naver.com`으로 제목·본문을 채워 메일 앱 열기
  - `내용 복사하기` — 같은 내용을 클립보드로 복사(메일 앱이 없을 때 `loveboy1000@naver.com`으로 붙여넣기)
  - `전화·문자로 바로 상담` — `tel:042-522-6268`, `tel:010-9723-0867`, `sms:010-9723-0867`(작성 중인 문의 내용을 문자 본문에 자동 포함)
  - 나중에 Formspree / Google Apps Script POST 주소를 `CONFIG.formEndpoint`에 넣으면 자동으로 POST 접수로 전환됩니다.
- 방문 추적: GA4 `G-275HFJ6Q5D` (page_view 자동 수집, `apply_submit`·`apply_mailto_open`·`apply_copy` 이벤트)
