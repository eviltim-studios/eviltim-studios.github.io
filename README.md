# eviltim-studios.github.io

The eviltim studios website, served by GitHub Pages at https://eviltim-studios.github.io/. Plain HTML and CSS, no build step.

| Path | What it is |
| --- | --- |
| `index.html`, `assets/style.css` | Home page |
| `assets/img/`, `assets/fonts/` | Logos and font (from the `brand` repo), game screenshots |
| `assets/img/badge-*.svg` | Official store badges, copied from `brand/templates/store-sticker/badges/`. Use as-is: Apple and Google forbid recolouring, redrawing or cropping them. Keep both at the same height (48 px). |
| `assets/img/qr-clogger-*.svg` | Store QR codes, copied from `clogger/marketing/sticker/`. Transparent background: CSS gives them a white tile. Shown only on desktop (mouse and 768 px+), where scanning with a phone makes sense. |
| `404.html` | Not-found page. GitHub Pages serves it for any missing path, so its links are root-absolute (`/assets/...`), not relative |
| Screenshot file names | Give a replaced screenshot a new name (e.g. `-v2`, `-v3`) instead of overwriting it: Pages and browsers cache images, so a file with the same name can keep showing the old picture |
| `clogger-privacy/` | Clogger privacy policy. Google Play links here: don't move it |

`/tether/` is not in this repo: it is the `tether` repo's own Pages site.

## Preview locally

`python3 -m http.server`, then open http://localhost:8000/ (the Tether demo link only works on the live site).

## Adding a custom domain

1. Verify the domain in the organization's Pages settings.
2. Add it in this repo's Pages settings, then point DNS at GitHub.
3. Change the `og:image`, `og:url` and `twitter:image` URLs in `index.html`.
4. Update the website and privacy policy links in Play Console.

Links within the site are relative (or root-absolute in `404.html`), so nothing else needs to change apart from the `og:url`, `og:image` and `twitter:image` URLs in `index.html`.
