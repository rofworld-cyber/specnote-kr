# assets/blog — 공용 이미지 호스팅 (specnote-kr GitHub Pages)

티스토리 에디터의 `첨부 → 사진`이 파일 선택창을 열지 않아, 새 글 사진을 Blogger 미발행 임시 초안에
크로스 호스팅하던 병목을 없애기 위한 **영구 이미지 호스팅 폴더**입니다.
`specnote-kr` GitHub Pages(공개 정적 CDN)가 티스토리 본문과 허브가 함께 참조하는 이미지 원본이 됩니다.

## 경로 규칙

```
assets/blog/<slug>/<file>.jpg
https://rofworld-cyber.github.io/specnote-kr/assets/blog/<slug>/<file>.jpg
```

- `<slug>`: `posts/<slug>/` 의 글 slug와 **같은 값** (예: `kamut-enzyme-units-price-guide`).
- `<file>.jpg`: 영문 소문자·숫자·하이픈만. 가로 1200px로 최적화한 JPEG(긴 변 1200px 이하, 100~200KB).
- 이미지 한 장 = 글 하나의 폴더에만 둡니다. 글 제목을 바꿔도 폴더(slug)는 유지합니다.

## 어디에 쓰나

| 쓰는 곳 | 참조 방식 |
| --- | --- |
| 티스토리 본문 | `<img src="https://rofworld-cyber.github.io/specnote-kr/assets/blog/<slug>/<file>.jpg" alt="...">` (에디터 이미지 URL 입력 또는 HTML 모드) |
| specnote-kr 허브 글 | `../../assets/blog/<slug>/<file>.jpg` (허브 자체 표시용 `assets/` 파일과 같은 이름) |
| 인스타·스레드 카드 | 업로드용 로컬 PNG/JPG를 쓰고, 공개 글에는 이 URL을 쓰지 않음 |

## 새 글 이미지를 올리는 절차

1. 최적화 JPEG를 `specnote-kr/assets/blog/<slug>/<file>.jpg`에 복사한다.
2. `work/affiliate/specnote-kr-build/build_site.py`의 해당 글 cfg에 `"blog_mirror": True`를 넣으면
   `sync_blog_assets()`가 `assets/`의 hero·추가 이미지를 같은 이름으로 `assets/blog/<slug>/`에 자동 복사한다.
3. `python3 build_site.py` → `python3 validate_site.py`(0 오류; `assets/blog` JPEG 시그니처·`<slug>` 폴더 규칙 포함).
4. `main`과 `gh-pages` 두 브랜치를 모두 push한 뒤 `curl -sI <URL>`로 `HTTP 200` + `content-type: image/jpeg` 확인.

## 하지 말 것

- **기존 발행 글(urpapa.tistory.com/17~23)이 참조 중인 Blogger 미발행 임시 초안 이미지 URL은 수정·삭제하지 않는다.**
  (이 폴더는 앞으로 새로 올리는 이미지와 공용 참조용이며, 과거 글의 이미지 경로를 소급 변경하지 않습니다.)
- 허브 빌드가 덮어쓰는 파일(`index.html`, `posts/`, `sitemap.xml`, `robots.txt`) 외에는 이 폴더를 건드리지 않습니다.

## 현재 등록

| slug | 파일 | 용도 |
| --- | --- | --- |
| `kamut-enzyme-units-price-guide` | `kamut-enzyme-cover.jpg` (1200×675) | 카무트 효소 글 대표(커버) 이미지 — 공용 호스팅 실측 대표 |
| `kamut-enzyme-units-price-guide` | `kamut-enzyme-stage.jpg` (1200×720) | 카무트 효소 글 본문 도식 이미지 |
