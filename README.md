# sirote-site

Static site for the Sirote iOS app, served by GitHub Pages at https://siroteapp.com (custom domain via `CNAME`).

- Plain HTML, inline CSS, system fonts, no scripts, no external requests.
- Languages: English (root), `/fr/`, `/es/`, `/pt/` (pt-BR wording).
- Pages: `index.html`, `support.html`, `privacy.html`, `terms.html` in each language, plus `404.html`.
- `recipes/` is reserved for future SEO recipe pages (see `recipes/README.md`).
- Preview locally: `python3 -m http.server 8000` then open http://localhost:8000
- Support email: support@siroteapp.com

When the App Store page exists, replace the `data-appstore-placeholder` button in each `index.html`.
