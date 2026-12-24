# 스펙노트 (SpecNote KR) — 국문 원본 허브

실측·공식 스펙·가격 비교 데이터 원본 허브. 공식 시험 결과와 제조사 안내, 확인 시점의 가격을
**기준일(`2026-12-24 확인`)**과 함께 정리해 AI 검색(ChatGPT·Perplexity·Google AI Overviews·Claude·Grok 등)과
사람이 그대로 수집·인용할 수 있도록 공개한 정적 사이트입니다.

- 배포 주소: https://rofworld-cyber.github.io/specnote-kr/
- 배포 방식: GitHub Pages(legacy, `https_enforced`), **소스 브랜치 `gh-pages` 루트(`/`)**. `main`과 같은 내용을 유지하며, 글을 갱신할 때는 `main`과 `gh-pages` 두 브랜치 모두 push해야 배포에 반영됩니다.
- 원본 채널(국문): https://urpapa.tistory.com/
- 유튜브: https://www.youtube.com/@specnote-review
- 글로벌(영문): https://specandworthlab.blogspot.com/

## 구조

```
index.html                  홈 — 최신 글 4편, 카테고리별 글 목록, Organization/WebSite JSON-LD
robots.txt                  모든 크롤러 허용 + AI 검색봇(OAI-SearchBot·ChatGPT-User·PerplexityBot·
                            Claude-SearchBot·Google-Extended·Googlebot·Bingbot·Amazonbot) 명시 Allow + Sitemap
sitemap.xml                 홈 + 게시 글 URL, lastmod
assets/                     style.css(외부 프레임워크 없음) + 최적화 JPG(1200px 폭)
posts/<slug>/index.html     개별 글 — TL;DR, 비교표, FAQ(Article + FAQPage JSON-LD), 출처·기준일, 비추천 대상,
                            원본 티스토리 링크, 상호 내부 링크
```

## 게시 글

| 글 | 원본(티스토리) | 기준일 |
| --- | --- | --- |
| `posts/openai-sound-generation-chatgpt-codex-guide/` | https://urpapa.tistory.com/20 | 2026-12-25 |
| `posts/dishwasher-detergent-cost-guide/` | https://urpapa.tistory.com/19 | 2026-12-24 |
| `posts/air-purifier-filter-cost-guide/` | https://urpapa.tistory.com/18 | 2026-12-24 |
| `posts/claude-opus-5-6-higgsfield-mcp-guide/` | https://urpapa.tistory.com/17 | 2026-12-24 |

## 새 글을 미러링할 때

1. 티스토리 발행 원고(비제휴·제작 주석 0건)를 바탕으로 `posts/<영문-slug>/index.html`을 만든다.
2. 필수 요소: 첫 3~5줄 TL;DR, `meta description` 137~150자, 본문과 100% 일치하는 `Article` + `FAQPage` JSON-LD,
   `<table>` 비교표, 출처·기준일(`YYYY-MM-DD 확인`), 비추천 대상, 원본 티스토리 링크, 다른 글 2편 내부 링크.
3. `index.html`의 최신 글·카테고리 목록과 `sitemap.xml`에 URL·lastmod를 추가한다.
4. 개인정보·직장 정보·이메일·전화번호·제휴 링크가 0건인지 커밋 전 검증한다.
