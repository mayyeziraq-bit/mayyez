# MAYYEZ | ميّز — Website

Static website, ready for GitHub Pages or any static host. No build step.

## Pages

| File | Page |
|---|---|
| `index.html` | Homepage, desktop. Phones (≤ 760px wide) are sent to `mobile.html` automatically. |
| `mobile.html` | Homepage, mobile. Wide screens (≥ 1024px) are sent back to `index.html`. |
| `loyalty.html` | Mayyez Loyalty explainer |
| `people.html` | Mayyez People explainer |
| `perks.html` | Mayyez Perks explainer |
| `details.html` | «كل التفاصيل» detail page |
| `en/` | Short link that opens the site in English |

## Arabic / English

Every page has the عربي / EN switch, and the choice is remembered across pages.
To link straight to a language, add `?lang=en` or `?lang=ar` to any page, e.g. `index.html?lang=en`, or use `/en/`.
To force a layout while testing: `index.html?desktop` or `mobile.html?mobile`.

## Publish on GitHub Pages

1. Create a repository and upload the **contents** of this folder (not the folder itself) to the root.
2. Settings → Pages → Build and deployment → Source: **Deploy from a branch**, Branch: `main`, folder `/ (root)`.
3. The site appears at `https://<username>.github.io/<repo>/`. For a custom domain, add it under Settings → Pages.

Open the pages through a web server, not by double-clicking the files.

## Files

- `support.js` — the page runtime (includes React 18, MIT). Keep it next to the HTML files.
- `assets/cards/` — the six illustrated wallet cards.
- `assets/faces/` — the face cards used across the site.
- `assets/fonts/` — KO Sans (all weights) and Kufam.
- `brand/` — logo and wordmark files.

## Editing

- WhatsApp number: search for `9647866500095` in the HTML files.
- Loyalty sign-up / merchant links: search for `loyalty.oppairaq.com`.
