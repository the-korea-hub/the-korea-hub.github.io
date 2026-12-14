# The Korea Hub

English-language guides and data-driven stories on Korean local businesses, neighborhoods, and city life.

- **Stack**: Hugo + GitHub Pages (Actions deploy). No heavy JS, semantic HTML (GEO-first).
- **Publishing**: content under `content/posts/` is written exclusively by the
  [Syndicator](https://github.com/This-HW/syndicator) pipeline (single-writer invariant —
  see `PUBLISHING_CONTRACT.md` §6 in the syndicator repo).
- **Registry**: `data/publish_registry.json` maps `content_id ↔ canonical URL` for published posts.
- **JSON-LD**: `layouts/partials/jsonld.html` renders exactly one schema object per page,
  branched on front matter `media_type` (`article`→BlogPosting, `news`→NewsArticle,
  `local_business`→LocalBusiness).

Manual edits to `content/posts/` are not allowed; site chrome (layouts/css) is maintained here.

## Dormant (보류) 상태

이 매체는 보류 중이다. `hugo.toml`의 `[params] dormant = true` 한 줄이 다음을 켠다.

- 전 페이지에 `<meta name="robots" content="noindex,follow">`를 넣는다(`layouts/baseof.html`).
- `sitemap.xml`은 빈 urlset으로 나간다(`layouts/sitemap.xml`).
- `robots.txt`에서 `Sitemap:` 줄을 뺀다(`layouts/robots.txt`).

**재개할 때는 `dormant = false`로 바꾸기만 하면 된다.** 그러면 출력이 보류 이전과 같아진다.
