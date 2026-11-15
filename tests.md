# Tests — Docs wiki

Build and QA checks for **this documentation site**. Latest run:
**2026-11-15** (Node 22, Linux).

## Results

| Check | Result |
|---|---|
| Production build (`node build.js ../wiki-src`) | ✅ 70 pages generated, 0 errors |
| Internal links | ✅ 0 broken links across all generated HTML |
| Live routes | ✅ 146 HTML and Markdown paths return 200 |
| Markdown twins | ✅ 0 relative internal links, 0 malformed metadata |
| Sidebar | ✅ 0 empty navigation groups |
| Heading anchors | ✅ every in-page link resolves to a heading ID |
| Metadata | ✅ titles, descriptions and Open Graph tags escaped and unique |
| Deployment | ✅ GitHub Actions `deploy-wiki` and Cloudflare Worker deploy green |

## Reproduce

```bash
cd wiki-site
node build.js ../wiki-src
```

The build fails if an internal link cannot be resolved, so link regressions
are caught before deployment.
