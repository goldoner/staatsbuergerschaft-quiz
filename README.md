# Staatsbürgerschaftsprüfung Übungstest

A personal project built to better prepare for the Austrian Citizenship Test (*Staatsbürgerschaftsprüfung*).

**Live:** [staatsbuergerschaftstest.at](https://staatsbuergerschaftstest.at/)

---

## What it does

Interactive quiz covering all 9 Austrian federal states (*Bundesländer*) with realistic exam simulation — official passing conditions, error tracking, and result summaries.

Topics include Austrian history, democracy, federal structure, and state-specific questions.

## Features

- All 9 Bundesländer question sets
- Exam-mode simulation with real pass/fail thresholds
- Wrong-answer memory for targeted practice
- Playful cartoon-style UI with light / dark switch (follows the system until toggled), fully responsive
- No cookies, no tracking — results stay in the browser's localStorage
- Fonts self-hosted in `fonts/` (no requests to Google)
- 12 languages (German + English, Turkish, BKS, Romanian, Polish, Hungarian, Albanian, Ukrainian, Russian, Arabic, Persian) with right-to-left layout for Arabic/Persian; each language has its own URL (`?lang=xx`) and hreflang tags
- Optional question translations shown under the original German text (`i18n/questions/<code>.json`, German text → translation)
- Impressum & Datenschutz page at `#rechtliches`
- No backend — one HTML file plus fonts, works offline

## Usage

Open `index.html` in any browser, or visit the live site above.

Fonts: Lilita One and Rubik, both under the SIL Open Font License (see `fonts/`).

## Deployment & SEO

Deployed on Netlify from this repo. `netlify.toml` sets security headers (CSP etc.) and caching;
`404.html` is served for unknown paths. Search: `robots.txt`, `sitemap.xml`, canonical URL,
Open Graph share image (`img/og-image.png`), JSON-LD structured data and a web app manifest.
If the domain changes, update the URLs in `index.html` (canonical, og:*, JSON-LD), `robots.txt`
and `sitemap.xml`.

## License

MIT
