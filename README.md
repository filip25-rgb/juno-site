# Juno for Windows — landing page

Static landing page for Juno for Windows, served by GitHub Pages:

https://filip25-rgb.github.io/juno-site/

The page has no JavaScript. It shows both builds (Juno and the Juno Tauri preview), previous versions, and a "What's new" changelog.

`index.html` is generated from the private Juno repo (`site-src/index.html`, `site-src/releases.json` and `scripts/build-site.mjs`) using the live GitHub Releases manifests and API in `filip25-rgb/juno-releases`. `styles.css` and `assets/` are copied with the built page.

Do not edit `index.html` by hand. To change the page, edit the source, run `node scripts/build-site.mjs`, and copy `site/index.html`, `site/styles.css` and `site/assets/` here.
