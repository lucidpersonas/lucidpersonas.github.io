# Lucid Persona — lucidpersonas.github.io

Multi-page Lucid Persona site hosted on GitHub Pages.

- `/` — homepage with collections (gold jewelry, December birthstone, designer fragrance) and a Guides & Spotlights section.
- `/white-gold-earrings/` — "White Gold Earrings: A Simple Guide".
- `/assets/` — official Lucid Persona logos and shared `style.css`.
- `/sitemap.xml`, `/robots.txt`

The shop is at [lucidpersona.com](https://lucidpersona.com/).

## Adding a new guide
1. Create `/<slug>/index.html`, copying `white-gold-earrings/index.html` as the template (update title, description, canonical/og URLs and the article body).
2. Add a card to the Guides & Spotlights section in `/index.html` (see the `<!-- Add future guide cards here -->` marker).
3. Add the new URL to `/sitemap.xml`.
