# 스펙노트 (SpecNote KR) — 국문 원본 허브

실측·공식 스펙·가격 비교 데이터 원본 허브. 공식 시험 결과와 제조사 안내, 확인 시점의 가격을
**기준일(`2026-12-25 확인`)**과 함께 정리해 AI 검색(ChatGPT·Perplexity·Google AI Overviews·Claude·Grok 등)과
사람이 그대로 수집·인용할 수 있도록 공개한 정적 사이트입니다.

- 배포 주소: https://rofworld-cyber.github.io/specnote-kr/
- 배포 방식: GitHub Pages(legacy, `https_enforced`), **소스 브랜치 `gh-pages` 루트(`/`)**. `main`과 같은 내용을 유지하며, 글을 갱신할 때는 `main`과 `gh-pages` 두 브랜치 모두 push해야 배포에 반영됩니다.
- 원본 채널(국문): https://urpapa.tistory.com/
- 유튜브: https://www.youtube.com/@specnote-review
- 글로벌(영문): https://specandworthlab.blogspot.com/

## 구조

```
index.html                  홈 — #번호·키워드 실시간 검색창 + 카테고리 필터 + 번호 배지(#17~#28) 카드 12편 + 공개 준비 중 카드 2편,
                            카테고리별 글 목록, Organization/WebSite JSON-LD (검색은 인라인 JS, 외부 CDN 없음)
robots.txt                  모든 크롤러 허용 + AI 검색봇(OAI-SearchBot·ChatGPT-User·PerplexityBot·
                            Claude-SearchBot·Google-Extended·Googlebot·Bingbot·Amazonbot) 명시 Allow + Sitemap
sitemap.xml                 홈 + 게시 글 URL, lastmod
assets/                     style.css(외부 프레임워크 없음) + 최적화 JPG(1200px 폭)
assets/blog/<slug>/<file>.jpg  공용 이미지 호스팅 — 티스토리·허브가 함께 참조하는 영구 이미지 URL (assets/blog/README.md)
posts/<slug>/index.html     개별 글 — 결론 요약("먼저 볼 결론"), 비교표, FAQ(Article + FAQPage JSON-LD), 출처·기준일, 비추천 대상,
                            원본 티스토리 링크, 상호 내부 링크
```

## #번호 실시간 검색 허브

카드의 번호는 **티스토리 원문 번호와 같습니다**(`#23` = `urpapa.tistory.com/23`).

- **공개가 확인된 글에만 번호를 붙입니다**(2026-12-27 실측: `/27`=부모님 건강식품, `/28`=유산균, `/29`·`/30`=404). 티스토리에 아직 공개되지 않은 원고(알라딘·인텔 맥)는 번호·라이브 URL(`urpapa.tistory.com/N`) 없이 **‘공개 준비 중’** 배지(`card-draft`, `num-pill-draft`)로만 표시하고, `isBasedOn` 같은 원문 URL도 넣지 않습니다. 티스토리 공개 후 RSS·HTTP 실측으로 실제 번호를 확인해 `build_site.py`의 `tistory`/`tistory_no`를 채우고 다시 빌드하면 그때부터 #번호 카드가 됩니다.
- 검색창: `#28`, `28`(번호), `유산균`, `카무트`, `집들이`, `돌선물`, `사운드`, `식세기`, `공기청정기`, `오푸스` 등 번호·키워드 입력 시 카드가 즉시 필터링됩니다.
- 카테고리 필터 버튼: 전체 / 건강·식품 / 선물·시즌 / 주방·홈카페 / 가전·생활 / AI·테크 — 검색어와 함께 조합됩니다.
- 바로 진입: `https://rofworld-cyber.github.io/specnote-kr/#23`(해시) 또는 `?q=23`(쿼리)로 열면 해당 번호로 자동 필터·강조됩니다. 스레드·인스타 CTA에 그대로 쓸 수 있습니다.
- 현재 미러링 글 14편(#17~#28 12편 + 공개 준비 중 2편)은 모두 **비제휴 순수 정보형**이라 광고 고지 바를 출력하지 않습니다. 제휴 링크 글이 추가될 때만 빌더의 `cfg["affiliate"] = True` 플래그로 상단 고정 안내 바가 켜집니다.

## 게시 글

| 번호 | 글 | 원본(티스토리) | 카테고리 | 기준일 |
| --- | --- | --- | --- | --- |
| #28 | `posts/probiotics-cfu-cost-guide/` | https://urpapa.tistory.com/28 | 건강·식품 | 2026-12-27 |
| #27 | `posts/parents-health-gifts-guide/` | https://urpapa.tistory.com/27 | 건강·식품 | 2026-12-27 |
| #26 | `posts/office-supplements-timing-cost-guide/` | https://urpapa.tistory.com/26 | 건강·식품 | 2026-12-26 |
| #25 | `posts/cold-wave-winter-gear-guide/` | https://urpapa.tistory.com/25 | 가전·생활 | 2026-12-26 |
| #24 | `posts/plantar-fasciitis-gear-guide/` | https://urpapa.tistory.com/24 | 건강·식품 | 2026-12-26 |
| #23 | `posts/kamut-enzyme-units-price-guide/` | https://urpapa.tistory.com/23 | 건강·식품 | 2026-12-25 |
| #22 | `posts/housewarming-gift-guide-budget-top5/` | https://urpapa.tistory.com/22 | 선물·시즌 | 2026-12-25 |
| #21 | `posts/baby-gift-guide-100days-first-birthday/` | https://urpapa.tistory.com/21 | 선물·시즌 | 2026-12-25 |
| #20 | `posts/openai-sound-generation-chatgpt-codex-guide/` | https://urpapa.tistory.com/20 | AI·테크 | 2026-12-25 |
| #19 | `posts/dishwasher-detergent-cost-guide/` | https://urpapa.tistory.com/19 | 주방·홈카페 | 2026-12-24 |
| #18 | `posts/air-purifier-filter-cost-guide/` | https://urpapa.tistory.com/18 | 가전·생활 | 2026-12-24 |
| #17 | `posts/claude-opus-5-6-higgsfield-mcp-guide/` | https://urpapa.tistory.com/17 | AI·테크 | 2026-12-24 |
| 공개 준비 중 | `posts/aladin-used-books-guide/` | — (티스토리 미공개 · `/28`은 유산균 글) | 가전·생활 | 2026-12-27 |
| 공개 준비 중 | `posts/chatgpt-codex-intel-mac-support-end/` | — (티스토리 미공개 · `/29`·`/30` 404) | AI·테크 | 2026-12-27 |

## 공용 이미지 호스팅 (`assets/blog/`)

- 새 발행물 이미지는 `assets/blog/<slug>/<file>.jpg`에 두고 `https://rofworld-cyber.github.io/specnote-kr/assets/blog/<slug>/<file>.jpg` URL을 티스토리·허브에서 공용 참조합니다. 자세한 규칙은 `assets/blog/README.md`.
- 기존 발행 글(urpapa.tistory.com/17~23)이 참조 중인 Blogger 미발행 임시 초안 이미지 URL은 수정·삭제하지 않습니다.

## 새 글을 미러링할 때

1. 티스토리 발행 원고(비제휴·제작 주석 0건)를 바탕으로 `work/affiliate/specnote-kr-build/build_site.py`에 글 설정을 추가한다(번호는 `tistory_no`). `posts/<영문-slug>/index.html`이 생성된다.
2. 필수 요소: 첫 3~5줄 결론 요약(화면 제목은 "먼저 볼 결론"으로 쓰고 TL;DR은 표기하지 않음), `meta description` 137~150자, 본문과 100% 일치하는 `Article` + `FAQPage` JSON-LD,
   `<table>` 비교표, 출처·기준일(`YYYY-MM-DD 확인`), 비추천 대상, 원본 티스토리 링크, 다른 글 2편 내부 링크.
3. `SEARCH_TERMS`(검색 동의어)와 `CARD_DESC`·`HERO_ALT`에 새 글 항목을 넣는다.
4. `python3 build_site.py` → `python3 validate_site.py`(0 오류) → `main`·`gh-pages` 두 브랜치에 push.
5. 개인정보·직장 정보·이메일·전화번호·제휴 링크가 0건인지 커밋 전 검증한다(validate_site.py의 PII grep).
