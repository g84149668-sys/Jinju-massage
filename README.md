# 진주 출장마사지 홈타이 — 홍보용 정적 웹사이트

SEO 최적화된 단일 페이지 정적 사이트입니다. 서버나 빌드 과정 없이 그대로 올리면 됩니다.

## 파일 구성

```
darling-site/
├── index.html          메인(유일한) 페이지 — 내용·디자인·구조화 데이터 모두 포함
├── robots.txt          검색 로봇 허용 + 사이트맵 위치
├── sitemap.xml         사이트맵 (페이지 1개)
├── assets/
│   └── og-image.png    카카오톡·SNS 공유 시 뜨는 미리보기 이미지 (1200×630)
└── .tmp/               제작용 임시 파일(폰트, 이미지 생성 스크립트) — 배포 시 빼도 됩니다
```

## 사이트 주소

현재 주소는 **https://g84149668-sys.github.io/Jinju-massage/** 입니다. 주소를 바꿀 때는 아래 **6곳**을 한 번에 바꿔 주세요.

| 파일 | 위치 |
|---|---|
| `index.html` | `<link rel="canonical">` |
| `index.html` | `og:url` |
| `index.html` | `og:image` (2곳: og, twitter) |
| `index.html` | JSON-LD `LocalBusiness`의 `@id`, `url`, `image` |
| `robots.txt` | `Sitemap:` 줄 |
| `sitemap.xml` | `<loc>` |

## 자주 고칠 내용

- **전화번호**: `01065773338`(tel/sms 링크, 숫자만) / `010-6577-3338`(화면 표시) 두 형태로 들어 있습니다. 통째로 바꾸려면 `index.html`에서 두 문자열을 각각 일괄 치환하면 됩니다.
- **코스·가격**: `<!-- 코스 및 가격 -->` 섹션의 카드 5개를 고치면 됩니다. 카드마다
  - 코스명: `<h3>타이 마사지 <span class="en">THAI MASSAGE</span></h3>`
  - 설명: `<p class="desc">…</p>`
  - 가격 줄: `<div class="prow"><span class="t">60분</span><span class="p">60,000원</span></div>`
  형태입니다. 가격을 바꾸면 `index.html` 맨 아래 JSON-LD(`hasOfferCatalog`)와 FAQ의 "가격은 얼마인가요?" 답변도 같이 맞춰 주세요. (검색 결과·SNS에 표시되는 정보라 서로 다르면 안 됩니다.)
- **지역**: `<!-- 출장 지역 -->` 섹션의 `chips` 목록(동 이름)만 수정하면 됩니다.
- **운영시간·상호**: 푸터와 헤더, `<title>`, `meta description`, JSON-LD `name`에 나뉘어 있습니다.

## SEO 요소 (이미 들어가 있음)

- `<title>`: 진주 출장마사지 홈타이 | 진주·사천 출장안마 24시 연중무휴
- `meta description`, `keywords`, `robots(index, follow, max-image-preview:large)`, `canonical`
- Open Graph + Twitter 카드 (og-image.png 포함)
- JSON-LD `LocalBusiness` + `HealthAndBeautyBusiness`: 상호·전화·24시간 영업시간·서비스 지역·코스 11개 가격
- JSON-LD `FAQPage`: 화면에 보이는 FAQ와 같은 내용
- 모바일 우선 반응형, 상·하단 고정 전화/문자 바, `tel:` `sms:` 링크, Pretendard 웹폰트(CDN)

## 검증

`python3 .tmp/validate.py` 를 실행하면 태그 구조, 필수 메타태그, JSON-LD 문법·가격 일치, 내부 링크, 전화 링크를 자동으로 확인합니다.

## 배포 (GitHub Pages 예정)

1. GitHub 저장소에 `darling-site` 폴더 내용을 올립니다. (이미 `g84149668-sys/jinju-massage` 저장소에 올라가 있습니다.)
2. Settings → Pages → Branch `main` / root 지정.
3. 발급된 주소로 위 "사이트 주소" 6곳을 교체합니다.
4. Google Search Console·네이버 서치어드바이저에 사이트 등록 후 `sitemap.xml` 제출.
