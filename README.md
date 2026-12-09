# Cadence site

Public website, privacy policy and terms for [Cadence](https://github.com/BDC-adam-nugraha/Cadence), served by GitHub Pages:

- Home: https://bdc-adam-nugraha.github.io/Cadence-site/
- Privacy policy (the URL for Play Console): https://bdc-adam-nugraha.github.io/Cadence-site/privacy.html
- Terms: https://bdc-adam-nugraha.github.io/Cadence-site/terms.html

Plain HTML and CSS, with no build step. `.nojekyll` tells Pages to serve the files as they are.

| File | What |
|---|---|
| `index.html` | Landing page |
| `privacy.html` | Privacy policy. Update it if the app gains permissions, network access or new stored data. |
| `terms.html` | Terms of service |
| `style.css` | Shared styles, using the app's green and yellow palette |
| `assets/` | Icon (SVG version of the launcher icon) and screenshots, copied from the app repo's `docs/screenshots/` |
| `assets/art/` | The public-domain paintings, copied from `app/src/main/res/drawable-nodpi/` |

**Before publishing:** replace every `[SUPPORT-EMAIL]` (all three pages) and `[COUNTRY]` (in `terms.html`).

**Enable Pages (once):** Settings → Pages → Build and deployment → Source: *Deploy from a branch* → Branch: `main`, folder `/ (root)` → Save.

**When the app is live on Play:** in `index.html`, replace the "Coming soon" badge with the commented-out Google Play link.
