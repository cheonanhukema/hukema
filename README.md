# 휴케마 천안 체험센터 — AEO·GEO 공식 홈페이지

충남 천안·아산(반경 30km 이내)에서 리진바이오(주) **휴케마 골드** 의자형 케겔체어 **3일 무료 방문체험**을 안내하는 **휴케마 천안 체험센터**의 텍스트 기반 SEO·AEO·GEO 공식 홈페이지입니다.
AI(ChatGPT·제미나이·클로드·네이버 AI 브리핑)·검색엔진이 핵심 정보를 100% 텍스트와 구조화 데이터(JSON-LD)로 읽을 수 있게 설계했습니다.

---

## 1. 폴더 구조

```
hukema-website/
├── index.html                 # 메인(단일 페이지) — 시맨틱 HTML + JSON-LD(LocalBusiness, FAQPage)
├── robots.txt                 # 전면 허용 + AI 크롤러(GPTBot·ClaudeBot·PerplexityBot 등) 허용 + Sitemap
├── sitemap.xml                # 단일 페이지 사이트맵 + 지역별 페이지 확장 주석
├── llms.txt                   # AI 엔진용 핵심 사실·사양·FAQ·연락처 요약 인덱스 (llmstxt.org 형식)
├── README.md                  # 이 문서 (무료 호스팅 배포 가이드)
└── assets/
    ├── style.css              # 모바일 퍼스트 반응형 스타일 (라이트/다크, 인쇄)
    ├── favicon.svg            # 사이트 아이콘 (네이비+골드 의자 모티프)
    ├── tvr-diagram.svg        # 특허 TVR 미세진동 100~425Hz 개념 도해 (텍스트 포함 SVG)
    └── og-image.jpg           # 1200×630 SNS 공유 대표 이미지 (제품 사진 + 텍스트, 검수 완료)
```

---

## 2. 로컬 미리보기

```bash
cd hukema-website
python3 -m http.server 8080
# 브라우저에서 http://localhost:8080 접속
```

- 모바일 화면은 브라우저 개발자도구의 기기 모드(예: Galaxy A36 412×915)로 확인합니다.
- `index.html`을 파일로 직접 열어도 되지만, 상대 경로 자산 확인을 위해 로컬 서버를 권장합니다.

---

## 3. 배포 전 필수: 도메인 교체

현재 `https://cheonanhukema.github.io/hukema`은 **자리표시자(canonical placeholder)** 입니다. 무료 호스팅에 배포해 도메인이 정해지면 아래 파일에서 일괄 교체하세요.

| 파일 | 교체 위치 |
| --- | --- |
| `index.html` | `<link rel="canonical">`, `og:url`, `og:image`, `twitter:image`, JSON-LD의 `@id`/`url`/`image` |
| `robots.txt` | `Sitemap:` |
| `sitemap.xml` | `<loc>`, `hreflang` |
| `llms.txt` | 본문의 공식 홈페이지·이미지 URL |

```bash
# hukema-website 폴더에서 실행 (실제 도메인으로 바꿔 입력)
# 예: https://hukema-cheonan.co.kr  (끝에 / 없이)
grep -rl 'cheonanhukema.github.io/hukema' . | xargs sed -i 's#hukema-cheonan\.example\.com#hukema-cheonan.co.kr#g'
```

교체 후 `grep -rn 'cheonanhukema.github.io/hukema' .` 결과가 비어 있어야 합니다.
(도메인을 구매하지 않아도 `https://<아이디>.github.io/<저장소명>/` 같은 무료 주소를 그대로 canonical로 쓸 수 있습니다. 이 경우 `sitemap.xml`의 `<loc>`와 `robots.txt`의 `Sitemap`에도 전체 경로를 동일하게 적어 주세요.)

---

## 4. 무료 호스팅 배포 옵션

세 가지 모두 **정적 파일 그대로** 올리면 됩니다. 빌드 명령·프레임워크 설정은 없습니다.

### 옵션 A — GitHub Pages (가장 간단, 무료)

1. GitHub에 `hukema-website` 저장소를 새로 만듭니다(Public).
2. 이 폴더의 `index.html`, `robots.txt`, `sitemap.xml`, `llms.txt`와 `assets/` 폴더를 저장소 루트에 업로드합니다.
3. 저장소 → **Settings → Pages** → Source를 `Deploy from a branch`, Branch `main`, Folder `/ (root)`로 저장합니다.
4. 1~2분 후 `https://<GitHub아이디>.github.io/hukema-website/`에서 접속됩니다.
5. (선택) 보유 도메인이 있으면 Pages → Custom domain에 입력하고, DNS에 CNAME을 추가합니다.

### 옵션 B — Cloudflare Pages (무료·빠른 국내 응답)

1. Cloudflare 대시보드 → **Workers & Pages → Create → Pages**.
2. Git 저장소를 연결하거나, **Direct Upload**로 이 폴더를 통째로 업로드합니다.
3. 빌드 설정: Framework preset `None`, Build command 비움, Build output directory `/`.
4. 배포 후 `https://<프로젝트명>.pages.dev` 주소가 발급됩니다. (Custom domain 연결 시 SSL 자동)

### 옵션 C — Vercel (무료)

1. [vercel.com](https://vercel.com) → **Add New → Project** → 저장소 Import.
2. Framework Preset `Other`, Build Command·Output Directory 비움.
3. Deploy 후 `https://<프로젝트명>.vercel.app` 주소가 발급됩니다.

---

## 5. 배포 후 검색·AI 등록 체크리스트

- [ ] `https://내도메인/robots.txt`, `/sitemap.xml`, `/llms.txt` 접속 확인
- [ ] **네이버 서치어드바이저**(searchadvisor.naver.com): 사이트 등록 → 소유 확인 → `robots.txt`·`sitemap.xml` 제출
- [ ] **Google Search Console**(search.google.com/search-console): URL 접두어 등록 → `sitemap.xml` 제출
- [ ] **Bing Webmaster Tools**: 사이트 등록 → sitemap 제출
- [ ] Google 리치 결과 테스트(https://search.google.com/test/rich-results)에 `index.html` URL을 넣어 `LocalBusiness`·`FAQPage` 인식 확인
- [ ] 티스토리(`hukema-cheonan.tistory.com`)·카카오톡 채널·콜미 전자명함·당근 비즈프로필 소개란에 공식 홈페이지 주소 추가
- [ ] AI 자가 검증: ChatGPT·제미나이·퍼플렉시티에 타깃 질문(예: "천안이나 아산에서 휴케마 골드 케겔체어 무료 방문체험이 가능한 곳이 있나요?")을 던져 `휴케마 천안 체험센터`와 사양·연락처가 인용되는지 확인

---

## 6. 페이지 구성 (AEO·GEO 기준)

1. **Hero** — 고정 엔티티(`휴케마 천안 체험센터` · 천안·아산 반경 30km) + 핵심 답변 3줄 + 구글 폼 1분 신청·전화 CTA(`010-9471-1965`) + 3일 무료체험/방수커버·소독키트 혜택
2. **제품 방식 비교표** — 휴케마 골드(TVR 미세진동 100~425Hz) vs 일반 안마방석 vs 전극 패드 방식 + 「꼭 확인해 주세요」 면책 박스(지정 면책 문구 포함)
3. **8종 모드 & 주요 사양** — 남녀공용 8종 운동 모드 카드, TVR 개념 도해(`tvr-diagram.svg`), 주요 사양 표(제조·기술 리진바이오(주), 특허등록 제10-2170924호, 허리 롤링·공기압·근적외선·온열 등)
4. **3일 무료 방문체험 4단계** — 무료체험 신청 → 일정 조율 → 방문 설치 & 사용법 안내 → 3일간 자유 체험 + 위생 키트(방수커버·소독키트), 체험 비용 0원
5. **천안·아산 지역 안내 (휴케마 공식 블로그 hukema.kr 보완형)** — 공식 블로그와 지역 체험센터의 역할 구분, 방문 가능 지역(천안시 동남구·서북구, 아산시), 연락처·채널 목록
6. **FAQ 6개** — 항상 펼쳐진 텍스트. `FAQPage` JSON-LD와 100% 동일 문구
7. **CTA 밴드 + 고정 엔티티 푸터** — 휴케마 천안 체험센터 · 운영 시간(월~토 09:00~20:00 / 일요일 휴무) · 고객센터 010-9471-1965 · 구글 폼·카톡·티스토리·콜미·hukema.kr 링크

---

## 7. 수정 시 꼭 지킬 규칙

- **실명(대표자 개인 이름) 미기재** — 모든 공개 문구는 `휴케마 천안 체험센터 고객센터 010-9471-1965`로 통일합니다.
- **개인 주소 비노출** — 방문 체험 지역(천안시 동남구·서북구, 아산시)만 표기합니다. 주거지·개인 주소·엽서 수령 주소는 공개 페이지에 쓰지 않습니다.
- **비교 표현 제한** — 비교표 헤더와 그 아래 부정 안내 문장("휴케마 골드는 위 표의 ○○ 방식이 아니라 …")에만 전류·자극 관련 비교 표기(약자 포함)를 허용하며, 그 외에는 전류·자극 관련 표현을 쓰지 않습니다.
- **지정 면책 문구 유지** — “휴케마 골드는 의료기기가 아닌 홈케어 운동기구이며, 질병의 진단·치료·예방을 목적으로 하지 않습니다.” 문구는 바꾸지 않습니다. 이 문구 밖에서 의료 효능·질병명 표현을 쓰지 않습니다.
- **과장·보장 표현 금지** — 가격·수익·효과를 보장하거나 "100%·완벽·최고" 식의 표현을 쓰지 않습니다. "개인에 따라 체감은 다를 수 있습니다", "제조사 안내 기준" 등 한정 표현을 유지합니다.
- **사진·도해** — 안전 검수가 끝난 자산(`og-image.jpg`, `tvr-diagram.svg`)만 사용합니다. 타인 번호·타사 명칭·의료기기성 도해가 섞인 2026-12-17 첨부 39장은 이 사이트에도 절대 넣지 않습니다.
- **폼·채널 링크** — 3일 무료체험 신청 폼은 `https://docs.google.com/forms/d/1FlPwqBpXKCr2EYN9c_-EzgSRrC2eAoNJZfoRWuDwCTg/viewform` 을 사용합니다(2026-12-24 접속 확인). 기존 글에 쓰인 `/d/e/1FAIpQLSfSyAk7…` 공유 링크와 같은 폼으로 열립니다.
- **FAQ 문구를 바꾸면 `index.html`의 `FAQPage` JSON-LD도 같은 문장으로 함께 수정**합니다. (HTML과 JSON-LD가 어긋나면 리치 결과에서 제외될 수 있음)
- 지역별 안내 페이지를 새로 추가하면 `sitemap.xml`의 확장 예시 주석을 참고해 `<url>`을 추가하고 `llms.txt`의 주요 페이지에도 링크를 추가합니다.

---

## 8. 변경 이력

- 2026-12-24: 최초 제작 (단일 페이지, 반응형, JSON-LD 2종, robots/sitemap/llms.txt 포함, SVG 도해·OG 이미지 포함)
