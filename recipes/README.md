# /recipes/ — reserved for future SEO recipe pages

Not published yet. Planned structure (one static HTML page per drink or syrup, per language):

    /recipes/index.html                  English index (all recipes)
    /recipes/<slug>.html                 e.g. /recipes/iced-vanilla-latte.html
    /fr/recipes/<slug>.html              same slug, French content
    /es/recipes/<slug>.html              Spanish
    /pt/recipes/<slug>.html              Portuguese (pt-BR wording)

Rules for when we build them:
- Generate from the app's catalog.json (same 60 drinks, 9 syrups, cold brew base) so the site and the app never disagree.
- Same layout, inline CSS, system fonts and no scripts as the rest of the site.
- Each page: hreflang for the 4 languages, canonical, Open Graph, `Recipe` JSON-LD (type application/ld+json is data, not a script), and an App Store button.
- Add every new URL to /sitemap.xml.
