# KIYG 2026 · ICT Command Centre

Game-day ICT page for the 8th Khelo India Youth Games, Telangana (11 – 22 Dec 2026): who to call, venue status,
daily reports with photos, venue layouts and the venue tracker with its Excel export.

Live: https://merry-rugelach-864932.netlify.app

## How it is published

- `site/` is the whole website (plain HTML, no build step). `index.html` holds the page and its data.
- Netlify is linked to this repo and publishes `site/` on every push to `main` (see `netlify.toml`).
- Pushes that do not touch `site/` or `netlify.toml` are skipped, so they cost no Netlify credits.

## Making an update

Change files under `site/`, commit, and push to `main`. Group a day's changes into one push:
each production deploy uses 15 Netlify credits.
