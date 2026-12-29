# 온기 — 대전·충청 어르신 방문 미용 랜딩페이지

- 단일 HTML 파일(`index.html`), 외부 라이브러리 없음
- 폰트: Pretendard(CDN) 본문, Noto Serif KR(Google Fonts) 제목
- 이미지: `assets/hero-tools.jpg` (Unsplash, Lera Kogan — https://unsplash.com/photos/eAlcaMVJYNg), `assets/facility-room.jpg` (Pexels, Helena Jankovičová Kováčová — https://www.pexels.com/photo/lounge-area-with-vintage-design-10576704/) — 사람 얼굴 없는 도구·공간 실사 사진, 상업적 무료 라이선스(출처 표기 불필요)
- 상담 폼 연결: `index.html` 하단 `CONFIG.formEndpoint`에 Formspree / Google Apps Script POST 주소를 넣고 `formReady: true`로 바꾸면 바로 접수됩니다. 비어 있으면 준비 중 안내만 표시합니다.
- 브랜드명·사업자 정보는 헤더 로고 영역과 푸터의 `○○○` 자리표시자를 교체하세요.
- 방문 추적: GA4 `G-275HFJ6Q5D` (page_view 자동 수집, 신청서 제출 시 `apply_submit` 이벤트)
