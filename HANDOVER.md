# HANDOVER: app pages (GitHub Pages)

**Goal:** one free public website for the store pages of all of Lukman's apps (privacy policy, help, later app-ads.txt).
**Git:** `/home/lukman/projects/app-pages`, PUBLIC repo github.com/seiflukman1992-ctrl/seiflukman1992-ctrl.github.io, branch `main`.
GitHub Pages serves it at https://seiflukman1992-ctrl.github.io/ (user site, from `main`, root folder).

## Rules
- PUBLIC: only website pages. Never app code, keys, phone numbers or other private data.
- Support email for all apps: apps@deskario.com.

## How to update Bayt Money's pages
In ~/projects/bayt-money: `node scripts/site.js`, then copy `docs/index.html` and `docs/privacy.html` to `bayt-money/` here,
commit and push. Pages update within a minute or two.

## Done
- 2026-12-04: repo made; Bayt Money help + privacy pages online; small home page listing the apps.

## Next
- AdMob app-ads.txt goes at the site root (`app-ads.txt`) once AdMob shows the line to use.
- New app: add a folder `<app>/` with its pages and a line on index.html.
