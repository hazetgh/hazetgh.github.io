# Hubert Zembrowski — Personal Homepage

[Polski](https://zembrowski.net/) · [English](https://zembrowski.net/en/)

Hubert Zembrowski is co-founder and CEO of Dream Factory Solutions and a researcher and lecturer at the Institute of Computer Science at UKSW in Warsaw. This site brings together his professional background, selected machine learning publications and talks on philosophy.

## How the site works

The site uses static HTML, shared CSS and a small amount of vanilla JavaScript. It requires no package installation or build step.

- **Languages** — Polish is the default at `/`. The English version lives at `/en/`. The PL/EN links work without JavaScript.
- **Appearance** — Both pages share a responsive layout and use IBM Plex Sans and IBM Plex Mono from Google Fonts. The theme follows the system setting by default. Choosing Light or Dark saves the preference in `localStorage` across both languages.
- **Search and sharing** — Each page has its own canonical URL, reciprocal `hreflang` links, Open Graph metadata and a Twitter Card. Schema.org JSON-LD connects the profile to the website, the author and selected scholarly articles.

## Project structure

| File | Purpose |
| --- | --- |
| [`index.html`](index.html) | Polish homepage and metadata |
| [`en/index.html`](en/index.html) | English homepage and metadata |
| [`style.css`](style.css) | Shared layout, typography and themes |
| [`avatar.jpg`](avatar.jpg) | Profile photo and social preview image |
| [`robots.txt`](robots.txt) | Crawler rules and sitemap location |
| [`sitemap.xml`](sitemap.xml) | Canonical URLs for both languages |
| [`CNAME`](CNAME) | Custom domain for GitHub Pages |
| [`.nojekyll`](.nojekyll) | Disables Jekyll processing on GitHub Pages |

## Local preview

With Python 3 installed, run this command from the repository root.

```bash
python -m http.server 8000 --bind 127.0.0.1
```

Open [Polish](http://127.0.0.1:8000/) or [English](http://127.0.0.1:8000/en/) in your browser. Press `Ctrl+C` to stop the server.

The [presentation archive](https://zembrowski.net/slides/) is maintained in the [slides repository](https://github.com/hazetgh/slides). Links under `/slides/` only work locally if you also serve that repository at the same path.

## Updating and publishing

1. Edit both HTML files. The translations are maintained separately.
2. When adding a publication, update the visible list and the `ScholarlyArticle` entries in both JSON-LD graphs. Use the same article ID in both languages.
3. Update each affected page’s `lastmod` in `sitemap.xml` after significant content changes.
4. Preview both languages on narrow and wide screens. Check the language links and the system, light and dark themes.
5. Push the changes to `main`. Once GitHub Pages finishes deploying, verify both versions at [zembrowski.net](https://zembrowski.net/).
