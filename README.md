# 경조사 도우미 — 배포용 정적 웹 패키지

경조사비 추천 금액 계산, 봉투 문구 미리보기, 카톡 축하·위로·답례 문구, 장례식 절·조문 예법을 제공하는 **무료 정적 웹사이트** 패키지입니다. 서버나 백엔드가 필요 없으며, 모든 계산과 저장은 방문자의 브라우저에서만 이뤄집니다.

## 폴더 구성

| 파일 | 설명 |
|---|---|
| `index.html` | 메인 서비스 (4개 탭: 금액 · 봉투 · 카톡 · 절·예법 + FAQ) |
| `privacy.html` | 개인정보처리방침 |
| `terms.html` | 이용약관 |
| `robots.txt` | 검색 로봇 허용 + 사이트맵 위치 |
| `sitemap.xml` | `/`, `/privacy.html`, `/terms.html` 사이트맵 |
| `README.md` | 이 문서 (배포 체크리스트) |

---

## 1. 배포 전에 반드시 바꿀 것 (치환 2개)

### ① `YOUR_DOMAIN` → 실제 도메인

`sitemap.xml`·`robots.txt`의 형식을 맞추기 위해 **끝에 `/`를 붙인 기본 주소**로 생각하고 치환하세요. (예: `https://gyeongjosa.example.com`)

치환 대상 파일:

- `index.html` — canonical, `og:url`, JSON-LD(`WebApplication`.url) → `https://YOUR_DOMAIN/`
- `privacy.html` — canonical, `og:url` → `https://YOUR_DOMAIN/privacy.html`
- `terms.html` — canonical, `og:url` → `https://YOUR_DOMAIN/terms.html`
- `robots.txt` — `Sitemap: https://YOUR_DOMAIN/sitemap.xml`
- `sitemap.xml` — `<loc>` 3곳 (`https://YOUR_DOMAIN/`, `https://YOUR_DOMAIN/privacy.html`, `https://YOUR_DOMAIN/terms.html`)

> **참고:** GitHub Pages의 프로젝트 주소(`https://아이디.github.io/저장소이름/`)처럼 하위 경로에 배포하면 canonical·sitemap 주소가 어긋납니다. 커스텀 도메인을 연결하거나 사용자 사이트(`https://아이디.github.io/`) 루트에 배포하는 것을 권장합니다. 하위 경로에 배포하려면 `YOUR_DOMAIN` 자리에 `https://아이디.github.io/저장소이름`을 넣고, `sitemap.xml`의 `<loc>` 앞부분도 같은 경로로 맞추세요.

### ② `your-email@example.com` → 운영자 이메일

치환 대상 파일:

- `index.html` — 푸터 `운영·문의:` (표시 텍스트 + `mailto:` 링크)
- `privacy.html` — 제7항 문의처 (`mailto:` 링크)
- `terms.html` — 제10항 문의처 (`mailto:` 링크)

간단히 확인하는 명령 (README.md 제외):

```bash
grep -rn "YOUR_DOMAIN\|your-email@example.com" public-web/gyeongjosa-helper/ \
  --include='*.html' --include='robots.txt' --include='sitemap.xml'
```

치환 후에는 위 명령의 결과가 **비어 있어야** 합니다.

---

## 2. 배포하기

폴더 전체(`public-web/gyeongjosa-helper/` 안의 파일 6개)를 정적 호스팅의 문서 루트에 올리면 됩니다.

### GitHub Pages

1. 새 저장소(예: `gyeongjosa-helper`)를 만듭니다.
2. 이 폴더의 파일 6개(`index.html`, `privacy.html`, `terms.html`, `robots.txt`, `sitemap.xml`, `README.md`는 올려도 됨)를 저장소 루트에 업로드합니다.
3. 저장소 → **Settings → Pages** → Build and deployment에서 **Deploy from a branch** → `main` / `/(root)` 선택 → Save.
4. 몇 분 뒤 `https://<아이디>.github.io/<저장소>/` (또는 연결한 커스텀 도메인)에서 열리는지 확인합니다.

### Cloudflare Pages

1. Cloudflare 대시보드 → **Workers & Pages → Create → Pages → Connect to Git** (또는 **Direct Upload**로 폴더를 그대로 업로드).
2. Git 연결 시: Framework preset **None**, Build command 비움, Build output directory는 해당 사이트 파일이 들어 있는 경로(저장소 루트에 파일을 두면 `/`).
3. 배포 후 **Custom domains**에서 도메인을 연결합니다.

### 배포 후 빠른 점검

- [ ] `https://도메인/` — 4개 탭(금액·봉투·카톡·절·예법) 전환이 모두 동작
- [ ] ‘복사하기’ 클릭 시 “복사됐어요!” 토스트가 뜨고 붙여넣기가 됨
- [ ] 다크 모드에서 색·대비가 정상
- [ ] 푸터의 개인정보처리방침 / 이용약관 링크 이동
- [ ] `https://도메인/robots.txt`, `https://도메인/sitemap.xml` 접속 가능

---

## 3. 검색엔진 등록

### Google Search Console (필수)

1. <https://search.google.com/search-console> 에서 **속성 추가 → URL 접두어**로 `https://도메인/` 입력.
2. 소유권 확인 — 호스팅별 방법 중 하나:
   - **HTML 파일 업로드**: 제공된 인증 파일을 사이트 루트에 올리기 (가장 간단)
   - **HTML 태그**: 제공된 `<meta name="google-site-verification" ...>` 를 `index.html`의 `<head>`에 추가
   - **DNS 레코드**: 도메인 DNS에 TXT 레코드 추가
3. 확인 후 **Sitemaps** 메뉴에서 `sitemap.xml` 제출.
4. **URL 검사**로 메인 페이지를 조회한 뒤 **색인 생성 요청**.

### Naver Search Advisor (권장)

1. <https://searchadvisor.naver.com> 에서 **사이트 등록** → `https://도메인/`.
2. 소유 확인 — **HTML 파일 업로드** 또는 `<meta name="naver-site-verification" content="...">` 를 `index.html`의 `<head>`에 추가.
3. 등록 후 **요청 → 웹페이지 수집**에서 메인 페이지 수집 요청.
4. `robots.txt`와 `sitemap.xml`이 그대로 접근 가능한지 확인(네이버는 `robots.txt`의 `Sitemap:` 항목도 인식합니다).

> 색인이 완성되기까지 보통 며칠~2주 정도 걸릴 수 있습니다. AdSense 심사는 검색 색인과 사이트 신뢰도에 영향을 받으므로, 검색엔진 등록을 먼저 마치는 것을 권장합니다.

---

## 4. Google AdSense 신청

1. `YOUR_DOMAIN`·`your-email@example.com` 치환과 배포가 끝나고, 사이트가 실제로 접속 가능한 상태인지 확인합니다.
2. <https://adsense.google.com> 에서 **사이트 → 사이트 추가** → `https://도메인/` 입력 → 소유권 확인(AdSense가 준 스크립트를 `<head>`에 넣거나 사이트 연결 방식 사용).
   - 스크립트는 `index.html`의 `</head>` 직전에 넣으면 됩니다.
3. **사이트 심사 요청**을 보냅니다. 심사에는 보통 며칠~2주가 걸립니다.
4. 승인되면 광고를 넣을 자리가 미리 주석으로 표시되어 있습니다. `index.html`에서 아래 주석을 찾아 그 자리에 AdSense 광고 코드를 붙여넣으세요.

   ```html
   <!-- AdSense Slot: 금액 결과 박스 하단 (승인 후 광고 코드 삽입) -->
   <!-- AdSense Slot: FAQ 상단 (승인 후 광고 코드 삽입) -->
   <!-- AdSense Slot: 본문 하단 (승인 후 광고 코드 삽입) -->
   ```

   - 광고는 결과 박스 바로 아래 / FAQ 바로 위 / 본문 하단의 3곳만 두었습니다. 콘텐츠를 가리는 팝업·전면 광고나 조작을 유도하는 배치는 넣지 마세요.
5. (권장) 루트에 `ads.txt` 파일을 추가합니다. AdSense 대시보드가 안내하는 한 줄을 그대로 넣으면 됩니다.

   ```text
   google.com, pub-XXXXXXXXXXXXXXXX, DIRECT, f08c47fec0942fa0
   ```

   `pub-...` 값은 AdSense 계정의 게시자 ID로 바꾸세요.

### 심사 전 체크리스트

- [ ] `YOUR_DOMAIN`, `your-email@example.com` 이 남아 있지 않음 (grep 결과 비어 있음)
- [ ] 개인정보처리방침(`privacy.html`)·이용약관(`terms.html`)·문의처가 푸터에서 접근 가능
- [ ] 사이트가 HTTPS로 정상 접속되고, 모바일에서 레이아웃이 깨지지 않음
- [ ] FAQ·예절 안내 등 본문 콘텐츠가 충분히 보이고, 광고 자리에 가짜 광고 상자가 없음
- [ ] Google Search Console·Naver Search Advisor에 등록하고 사이트맵 제출
- [ ] AdSense 스크립트 외에 불필요한 추적 스크립트·외부 링크 없음
- [ ] 승인 후에도 본인의 광고를 직접 클릭하지 않기

---

## 5. 참고

- 이 패키지는 Pickle 미니앱(`mini-apps/gyeongjosa-helper/index.html`)을 공개 웹용으로 업그레이드한 것입니다. 미니앱 원본은 수정하지 않았습니다.
- 추천 금액은 2026년 기준 일반적인 국내 관례를 정리한 참고값입니다. 운영하며 기준을 바꾸고 싶으면 `index.html`의 `EVENTS` 객체(각 이벤트의 `matrix`)를 수정하세요.
- 문의 이메일을 바꾸면 `privacy.html`·`terms.html`의 시행일과 내용도 실제 운영 상황에 맞게 검토하세요.
