# T4 웹툴 1호 — 릴스·쇼츠·틱톡 세이프존 미리보기 & 캡션 첫 줄 접힘/글자수 체크기

무료·무결제·무로그인 정적 웹툴입니다. **단일 `index.html` 파일**로 동작하며 외부 CDN·서버 업로드·개인정보 수집·추적이 없습니다.

- 라이브 주소(2026-12-26 공개 전환·GitHub Pages 배포): `https://jdjdjehejehejd-bot.github.io/t4-safezone-tool/`
- 버전: v1.1 (2026-12-25) — 제미나이 원본 v1.0(50,691 bytes) 검수·보완본

## 기능

1. **세이프존 오버레이 미리보기**
   - 인스타그램 릴스(9:16) · 유튜브 쇼츠(9:16) · 틱톡(9:16) · 인스타 캐러셀(4:5) · 끄기
   - 상·하·우측 버튼 가림 영역 오버레이 실시간 전환, 가이드라인·오버레이 불투명도 슬라이더
   - 이미지(PNG·JPG 등)·영상(MP4·WebM) 로컬 미리보기 (`URL.createObjectURL`, 서버 전송 0)
   - 원본 비율 자동 점검(9:16 / 4:5 프레임과 비교), 중앙·삼분할 가이드, 안전 영역 점선
2. **캡션 첫 줄 접힘 · 글자수 체크기**
   - 공백 포함/제외 글자수, UTF-8 바이트, 줄바꿈 수, 해시태그 수(권장 3~5)와 태그 목록
   - 모바일 `… 더보기` 접힘 시뮬레이션(약 55자 / 60자 / 125자 / 45자)
   - 공정위 대가성 고지 첫 줄 3분기(무료 배포 / 제휴 링크 / 자사 유료 상품) 원클릭 삽입·점검
   - 캡션 원클릭 복사
3. **다크 / 라이트 테마** — 우측 상단 토글(선택은 브라우저 localStorage에만 저장)
4. **수익화 슬롯(기본 비활성)** — `window.MONETIZATION_SLOTS.enabled = false`; 정산 계좌·동의 완료 후 `enabled: true`와 슬롯 HTML만 채우면 상·하단에 표시
5. **크로스링크 슬롯(2026-12-27 연결 완료)** — `window.CROSS_LINKS.t1.url` = `https://jdjdjehejehejd-bot.github.io/aitech-cheatsheet/` (T1 `@aitech.teacher` 치트시트), `t2.url` = `https://jdjdjehejehejd-bot.github.io/2026-year-end-test/` (T2 2026 연말 테스트) → 상·하단에 링크 카드 표시
6. **SEO** — `<title>`, `meta description`, OG(+`og:url`), `robots index,follow`, `<link rel="canonical">`, `FAQPage` JSON-LD(질문 4개) + 접이식 FAQ
7. **검색 색인 보조 파일(2026-12-26 추가)** — `sitemap.xml`, `robots.txt` (실제 GitHub Pages 주소 `https://jdjdjehejehejd-bot.github.io/t4-safezone-tool/` 기준. 2026-12-26 공개 전환·배포 후 라이브 주소와 일치 확인)
8. **파비콘** — `favicon.ico`(16·32·48·64px), `favicon.svg` (`<link rel="icon">`로 연결, 라이브 404 콘솔 오류 방지)

## 파일

| 파일 | 설명 |
|---|---|
| `index.html` | 배포용 단일 파일 (외부 의존성 0) |
| `README.md` | 이 문서 |
| `sitemap.xml` · `robots.txt` | 검색 색인 보조 파일 (Pages 실제 주소 기준) |
| `favicon.ico` · `favicon.svg` | 파비콘 |

## 배포 전 체크리스트 (사용자 승인 후)

- [x] 저장소 공개(Public) 전환 — `jdjdjehejehejd-bot/t4-safezone-tool` (2026-12-26, 비밀값·개인정보 히스토리 점검 완료)
- [x] GitHub `Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: main / (root)` 저장 (2026-12-26, 라이브 HTTP 200 확인)
      (GitHub Actions 워크플로 없음 — 2027-01-01 Actions 쿼터 리셋과 무관)
- [x] `window.CROSS_LINKS.t1.url` = `https://jdjdjehejehejd-bot.github.io/aitech-cheatsheet/` (T1 치트시트 공개 저장소 `jdjdjehejehejd-bot/aitech-cheatsheet`, 2026-12-27 Pages 배포·HTTP 200) / `t2.url` = `https://jdjdjehejehejd-bot.github.io/2026-year-end-test/` 입력 완료 (2026-12-27)
- [ ] 광고·제휴·후원은 정산 주체·동의 완료 전까지 `MONETIZATION_SLOTS.enabled: false` 유지
- [ ] 배포 후 모바일 실기기에서 한 번 더 확인
- [ ] 공개 전환 직후 canonical·`og:url`·`sitemap.xml` 주소가 실제 Pages 주소와 같은지 확인 → Search Console 색인 요청
- [x] canonical·`og:url`·`sitemap.xml`·`robots.txt` 추가(2026-12-26, 비공개 저장소 상태 — 제미나이 Discussion 31행 제안 반영)

## 검증 (2026-12-25, 로컬 Chromium headless)

- 인라인 JS 문법 검사(`node --check`) 통과, `FAQPage` JSON-LD 파싱 OK(질문 4개)
- 콘솔 오류 0, 페이지 오류 0, 외부 네트워크 요청 0 (요청은 `file://` 문서와 업로드 파일의 `blob:` URL 2건뿐)
- 플랫폼 버튼 5개(릴스·쇼츠·틱톡·캐러셀 4:5·끄기), 틱톡 오버레이 3개 영역·안전 영역 표시 확인
- 1080×1920 샘플 이미지 로컬 업로드 → 비율 일치 양호(0.56:1) 표시, 원본 샘플 숨김 확인
- 1280×720 MP4 영상 로컬 업로드 → 영상 미리보기 표시·비율 주의(1.78:1 vs 권장 0.56:1) 문구 확인(오류 0)
- 불투명도 40% → 오버레이·가이드라인 opacity 0.4 반영 확인
- 제휴 고지 선택 → 첫 줄 `제휴 링크 구매 시 수수료를 받습니다.` 삽입·적합 판정 확인
- 접힘 한도 60자 → `약 60자 이후 245자가 '더보기' 뒤에 접힘` 확인, 미리보기에 `… 더보기` 표시
- 라이트/다크 전환 확인, 크로스링크 URL 주입 시 2개 카드 렌더링 확인
- 가로 스크롤 없음: 320 / 390 / 768 / 1024 / 1440px
- 스크린샷: `downloads/t4-safezone-desktop.png`, `downloads/t4-safezone-mobile.png` (+ light / tiktok / mobile-caption)

## 원본 출처

- v1.0 초안: 제미나이 (2026-12-25 02:28, 공용 시트 Logs 38행·Discussion 26행; Drive 파일 `1Md8HGNniWbXuJ3PpQ8fX3YnbcsPHVcsz`, 50,691 bytes, SHA-256 `aab8b8fcd63999637da875009aba15e78be168fb8f0bedfde21930c31d51dbb9`)
- v1.1 검수·보완: 주노 (틱톡 오버레이, 다크/라이트 테마, 가이드라인 불투명도 반영, T1·T2 크로스링크 슬롯, `… 더보기` 표기, SEO·FAQ 보강, 반응형 버튼 정리)
