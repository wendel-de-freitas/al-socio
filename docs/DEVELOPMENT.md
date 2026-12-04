# Al Socio: developer notes

Build, run and deploy details moved here from the README.

## URL options

URL options: `?lang=es`, `?embed` (frameless for iframes), `?screen=home|find|plumbing|pro|book|track|rate|chat|apply`. The app also accepts `postMessage({as:'lang',v:'es'})` and `postMessage({as:'go',v:'track'})` from a parent page.

## Tech
Each surface is a single HTML file with no framework or build step. Photos come from [Unsplash](https://unsplash.com). `scripts/build_site.py` generates the trilingual case page. Screenshots in `docs/` were rendered with headless Chrome.

## Deploy notes
- `site/case.html` → `public_html/al-socio/case.html`, served at `/cases/al-socio` by `deploy/cases/.htaccess` (placed at `public_html/cases/.htaccess`; all other `/cases/*` routes fall back to the site app).
- `app/` and `ops/` → `public_html/al-socio/app/` and `/ops/` (embedded by the case page). `/al-socio/` redirects to `/cases/al-socio`.
