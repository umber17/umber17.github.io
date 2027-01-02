# 경조사 도우미 — 배포용 정적 웹 패키지

경조사비 추천 금액 계산, 봉투 문구 미리보기, 카톡 축하·위로·답례 문구, 장례식 절·조문 예법을 제공하는 **무료 정적 웹사이트** 패키지입니다. 서버나 백엔드가 필요 없으며, 모든 계산과 저장은 방문자의 브라우저에서만 이뤄집니다.

- 배포 주소: <https://umber17.github.io/>
- 저장소: <https://github.com/umber17/umber17.github.io> (`main` 브랜치 루트)
- 문의 메일: `paulocoel@naver.com` (도메인·메일 치환 완료)

## 폴더 구성

| 파일 | 설명 |
|---|---|
| `index.html` | 메인 서비스 (4개 탭: 금액 · 봉투 · 카톡 · 절·예법 + FAQ + 마인드랩 소개 + 가이드 12편 안내) |
| `about.html` | 사이트 소개 (경조사 도우미·마인드랩 소개, 운영 원칙, 그림 출처, 건강 정보 안내) |
| `contact.html` | 문의 안내 (이메일, 문의 유형, 답변 기준, 긴급 도움 기관) |
| `guide/index.html` | 가이드 모음 (어르신 두뇌 체조 5편 + 경조사·생활 예법 7편) |
| `guide/senior-brain-routine.html` | 하루 15분 어르신 두뇌 체조 루틴 |
| `guide/dementia-prevention-habits.html` | 일상에서 실천하는 치매 예방 생활 습관 7가지 |
| `guide/art-observation-guide.html` | 명화 감상과 틀린 그림 찾기가 관찰력·집중력에 도움이 되는 이유 |
| `guide/memory-training-guide.html` | 기억력·회상 활동 가이드 (카드 짝 맞추기·옛이야기) |
| `guide/traditional-games-for-seniors.html` | 어르신과 가족이 함께하는 전통놀이 (윷놀이·화투·제기차기) |
| `guide/wedding-money.html` | 결혼식 축의금 기준 총정리 (관계별 금액표·봉투 작성법) |
| `guide/funeral-etiquette.html` | 장례식 조문 예절·절하는 법·부의금 기준 |
| `guide/family-events.html` | 돌잔치·칠순·팔순 축의금과 답례 문자 가이드 |
| `guide/wedding-attendance-tips.html` | 결혼식 하객 예절 총정리 (복장·도착 시간·봉투·인사 멘트) |
| `guide/funeral-condolence-messages.html` | 상황별 조문 위로 문자·카톡 문구 모음과 피해야 할 표현 |
| `guide/first-birthday-and-70th.html` | 돌잔치·칠순·팔순 축의금과 감사 인사·준비 체크리스트 |
| `guide/celebrations-gifts.html` | 집들이·개업·승진·합격 축하 선물과 문구 |
| `guide/guide.css` | 가이드 공통 스타일 (계산기의 파스텔 테마와 동일한 색감) |
| `mindlab/index.html` | 마인드랩 — 어르신 두뇌 체조 16종 (웹 배포본, 정적 소개·게임 구성표 포함) |
| `favicon.svg` / `favicon.ico` / `apple-touch-icon.png` / `icon-192.png` | 파비콘·홈화면 아이콘 (더스티 로즈 봉투 + 금색 씰) |
| `privacy.html` | 개인정보처리방침 |
| `terms.html` | 이용약관 |
| `ads.txt` | Google AdSense 게시자 확인 파일 |
| `robots.txt` | 검색 로봇 허용 + 사이트맵 위치 |
| `sitemap.xml` | 19개 URL(메인·마인드랩·가이드 12편·소개·문의·약관) 사이트맵 |
| `README.md` | 이 문서 (배포 체크리스트) |

## 검색엔진·광고 확인 태그 (이미 적용됨)

- `index.html`: `naver-site-verification`, `google-site-verification`, `google-adsense-account` 메타 태그
- 모든 페이지: `google-adsense-account` (`ca-pub-1041233674089639`)
- `ads.txt`: `google.com, pub-1041233674089639, DIRECT, f08c47fec0942fa0`

## 배포하기

`public-web/gyeongjosa-helper/` 안의 파일 전체를 `repos/umber17.github.io/` 루트로 복사한 뒤 `main`에 커밋·푸시하면 GitHub Pages에서 자동 배포됩니다.

### 배포 후 빠른 점검

- [ ] `https://umber17.github.io/` — 4개 탭(금액·봉투·카톡·절·예법) 전환이 모두 동작
- [ ] ‘복사하기’ 클릭 시 “복사됐어요!” 토스트가 뜨고 붙여넣기가 됨
- [ ] 다크 모드에서 색·대비가 정상
- [ ] 푸터의 경조사 가이드 / 개인정보처리방침 / 이용약관 링크 이동
- [ ] `https://umber17.github.io/guide/` 와 가이드 12개 페이지 정상 표시
- [ ] `about.html` · `contact.html` · `mindlab/` · `privacy.html` · `terms.html` 링크 이동
- [ ] `https://umber17.github.io/favicon.ico`, `/favicon.svg`, `/robots.txt`, `/sitemap.xml`, `/ads.txt` 접속 가능

## 검색엔진 등록

### Google Search Console (등록 완료)

1. <https://search.google.com/search-console> 에서 **속성 추가 → URL 접두어**로 `https://umber17.github.io/` 입력.
2. 소유권 확인은 `index.html`의 `<meta name="google-site-verification" ...>` 태그로 완료.
3. **Sitemaps** 메뉴에서 `sitemap.xml` 제출.
4. 새 가이드 페이지가 추가되면 **URL 검사**로 색인 생성을 요청합니다.

### Naver Search Advisor (등록 완료)

1. <https://searchadvisor.naver.com> 에서 사이트 등록 (`https://umber17.github.io/`).
2. 소유 확인은 `index.html`의 `<meta name="naver-site-verification" content="49c20d9f76f43dd404427560373595d277193245" />` 로 완료.
3. `robots.txt`와 `sitemap.xml`이 그대로 접근 가능한지 확인(네이버는 `robots.txt`의 `Sitemap:` 항목도 인식합니다).

> 색인이 완성되기까지 보통 며칠~2주 정도 걸릴 수 있습니다. AdSense 심사는 검색 색인과 사이트 신뢰도에 영향을 받습니다.

## Google AdSense

1. `<meta name="google-adsense-account" content="ca-pub-1041233674089639">` 가 모든 페이지 `<head>`에 들어 있습니다.
2. <https://adsense.google.com> 에서 **사이트 → 사이트 추가** → `https://umber17.github.io/` 입력 → **사이트 심사 요청**.
3. 승인되면 광고를 넣을 자리가 `index.html`에 주석으로 표시되어 있습니다. 아래 주석을 찾아 그 자리에 AdSense 광고 코드를 붙여넣으세요.

   ```html
   <!-- AdSense Slot: 금액 결과 박스 하단 (승인 후 광고 코드 삽입) -->
   <!-- AdSense Slot: FAQ 상단 (승인 후 광고 코드 삽입) -->
   <!-- AdSense Slot: 본문 하단 (승인 후 광고 코드 삽입) -->
   ```

   - 광고는 결과 박스 바로 아래 / FAQ 바로 위 / 본문 하단의 3곳만 두었습니다. 콘텐츠를 가리는 팝업·전면 광고나 조작을 유도하는 배치는 넣지 마세요.
4. `ads.txt`가 루트에 있고 `https://umber17.github.io/ads.txt`로 열리는지 확인합니다.

### 심사 전 체크리스트

- [ ] 미치환 placeholder(`YOUR_DOMAIN`, `your-email@example.com`)가 남아 있지 않음
- [ ] 개인정보처리방침(`privacy.html`)·이용약관(`terms.html`)·문의처가 푸터에서 접근 가능
- [ ] 사이트가 HTTPS로 정상 접속되고, 모바일에서 레이아웃이 깨지지 않음
- [ ] FAQ·가이드 등 본문 콘텐츠가 충분히 보이고, 광고 자리에 가짜 광고 상자가 없음
- [ ] Google Search Console·Naver Search Advisor에 사이트맵 제출
- [ ] AdSense 스크립트 외에 불필요한 추적 스크립트·외부 링크 없음
- [ ] 승인 후에도 본인의 광고를 직접 클릭하지 않기

## 참고

- 이 패키지는 Pickle 미니앱(`mini-apps/gyeongjosa-helper/index.html`)을 공개 웹용으로 업그레이드한 것입니다. 미니앱 원본은 수정하지 않았습니다.
- 추천 금액은 2026년 기준 일반적인 국내 관례를 정리한 참고값입니다. 운영하며 기준을 바꾸고 싶으면 `index.html`의 `EVENTS` 객체(각 이벤트의 `matrix`)를 수정하고, 가이드 페이지의 금액표도 함께 맞춰 주세요.
- 파비콘을 다시 만들려면 `public-web/gyeongjosa-helper-tools/make_icons.py` (Python Pillow)를 실행합니다.
