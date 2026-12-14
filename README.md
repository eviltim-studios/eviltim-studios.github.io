# eviltim-studios.github.io

The eviltim studios website, served by GitHub Pages at https://eviltim-studios.github.io/. Plain HTML and CSS, no build step.

| Path | What it is |
| --- | --- |
| `index.html`, `assets/style.css` | Home page |
| `assets/img/`, `assets/fonts/` | Logos and font (from the `brand` repo), game screenshots |
| `assets/img/badge-*.svg` | Official store badges, copied from `brand/templates/store-sticker/badges/`. Use as-is: Apple and Google forbid recolouring, redrawing or cropping them. Keep both at the same height (48 px). |
| `assets/img/qr-clogger-*.svg` | Store QR codes, copied from `clogger/marketing/sticker/`. Transparent background: CSS gives them a white tile. Shown only on desktop (mouse and 768 px+), where scanning with a phone makes sense. |
| `clogger-privacy/` | Clogger privacy policy. Google Play links here: don't move it |

`/tether/` is not in this repo: it is the `tether` repo's own Pages site.

## Preview locally

`python3 -m http.server`, then open http://localhost:8000/ (the Tether demo link only works on the live site).

## Adding a custom domain

1. Verify the domain in the organization's Pages settings.
2. Add it in this repo's Pages settings, then point DNS at GitHub.
3. Change the `og:image` URL in `index.html`.
4. Update the website and privacy policy links in Play Console.

Links within the site are relative, so nothing else needs to change.
