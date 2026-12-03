# eviltim-studios.github.io

The eviltim studios website, served by GitHub Pages at https://eviltim-studios.github.io/. Plain HTML and CSS, no build step.

| Path | What it is |
| --- | --- |
| `index.html`, `assets/style.css` | Home page |
| `assets/img/`, `assets/fonts/` | Logos and font (from the `brand` repo), game screenshots |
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
