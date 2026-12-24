# 정식 오픈(www.ahn-rm.co.kr) 전환 체크리스트 — 영통비전재활의학과의원 시안

> 시안 배포: `https://appsintoss.github.io/yeongtong-vision/` — **검색 차단(noindex, nofollow) 유지**
> 운영 도메인: `https://www.ahn-rm.co.kr/` — 현재 운영 중인 사이트는 손대지 않았습니다(호스팅 권한 없음).

## 1. 시안 → 운영 도메인으로 옮길 때 (한 번에)

1. **robots 메타 전환** — 아래 모든 HTML의
   `<meta name="robots" content="noindex, nofollow">` 를
   `<meta name="robots" content="index, follow, max-image-preview:large">` 로 바꿉니다.
   - `index.html`
   - `about.html`, `fees.html`, `visit.html`, `faq.html`, `privacy.html`
   - `treatment/*.html` (6개), `condition/*.html` (6개)
   - `guide/turtle-neck.html`
   - `info.html` 은 **바꾸지 않습니다**(비공개 페이지 — noindex 유지, robots.txt `Disallow: /info.html`).
2. **운영 도메인 루트에 파일 업로드**: `index.html`, `privacy.html`, `about.html`, `fees.html`,
   `visit.html`, `faq.html`, `treatment/`, `condition/`, `guide/`, `assets/`, `img/`,
   `robots.txt`, `sitemap.xml`, `llms.txt`, `holidays.json`, `og-image.jpg`, `favicon.ico`,
   `icon.svg`, `apple-touch-icon.png` (그리고 `reports/` PDF).
3. **robots.txt·sitemap.xml·llms.txt** 는 이미 `https://www.ahn-rm.co.kr/` 절대 주소 기준으로 작성되어 있습니다.
   도메인이 바뀌면 세 파일의 주소를 일괄 치환해야 합니다.
4. 기존 운영 사이트의 `http://` → `https://` 301 리다이렉트가 없습니다(현재 http도 200).
   호스팅에서 http→https 301 리다이렉트를 켜 주세요.
5. 카카오톡 공유 디버거·네이버 공유 미리보기에서 `og-image.jpg` 캐시를 초기화하고 확인합니다.
6. 네이버 서치어드바이저·Google Search Console에 `sitemap.xml`을 제출합니다.
7. 시안 저장소(`appsintoss/yeongtong-vision`)를 Private으로 전환하거나 Pages를 내립니다.

## 2. 병원(원장님) 확인이 꼭 필요한 항목

- **현재 운영 사이트 `www.ahn-rm.co.kr` 에 `noindex, nofollow` 가 걸려 있습니다.** 의도한 설정인지 확인 후
  정식 오픈 때 위 1번으로 해제합니다(정보 확인 페이지 7번 항목).
- `36년 차` 기준 연도, 도수치료 관리급여 문구, 비급여 가격표·기준일(2026-08-14), 진료시간·접수 마감·주차, 경력·학회.
- 헤더 메뉴 구성: 이번에 `교정클리닉`·`공지사항`은 맞는 내용이 없어 내리고, `건강 칼럼`·`오시는 길`을 넣었습니다(정보 확인 4번).
- `holidays.json` 의 공휴일 목록(음력 공휴일·임시공휴일 추가).
- 개인정보처리방침(`privacy.html`)은 병원 확인 전 초안입니다.

## 3. 이번에 만든 파일 지도

| 파일 | 내용 |
|---|---|
| `index.html` | 메인(히어로·내 몸 체크·특별함·진료 분야·의료진·특화 클리닉·오시는 길·진료시간·비급여·질환·시술·FAQ) |
| `about.html` | 병원 소개 · 의료진 |
| `treatment/manual.html`·`eswt.html`·`prolo.html`·`c-arm.html`·`spray.html`·`iv.html` | 시술 6개 주제별 페이지 |
| `condition/neck-back.html`·`shoulder.html`·`knee.html`·`foot.html`·`elbow-wrist.html`·`post-op.html` | 질환 6개 주제별 페이지 |
| `fees.html` | 비급여 진료비용 · 도수치료 관리급여 |
| `visit.html` | 진료시간 · 오시는 길 · 주차 |
| `faq.html` | 자주 묻는 질문 |
| `guide/turtle-neck.html` | 건강 칼럼 (일자목과 목디스크) |
| `privacy.html` | 개인정보처리방침(병원 확인 전 초안) |
| `info.html` | 비공개 정보 확인 페이지 (병원 전달용 링크 — `?k=` 키 필요) |
| `reports/ahn-rm-site-diagnosis-2026-12-24.pdf` | 현재 운영 사이트 진단 리포트 |
