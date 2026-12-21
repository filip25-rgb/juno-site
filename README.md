# Juno landing page

Static landing page for Juno for Windows, served by GitHub Pages at <https://filip25-rgb.github.io/juno-site/> from the public repo `filip25-rgb/juno-site` (branch `main`, root, `.nojekyll`).

It is plain HTML and CSS with no JavaScript. It shows both builds: Juno (the stable Electron app, recommended) and Juno Tauri (the Rust preview), plus previous versions and a "What's new" changelog.

## Preview locally

From the repository root:

```bash
python3 -m http.server 3000 --directory site
```

Then open <http://localhost:3000>. All asset paths are relative, so the folder works on any static host as-is.

## Build

The page source is `site-src/index.html`. It has `{{...}}` placeholders for versions, installer file names, sizes, links, the previous version numbers, the previous-versions list and the changelog. Run this from the repo root to generate `site/index.html`:

```bash
node scripts/build-site.mjs
```

The script needs Node 18 or newer and no packages. It does these steps:

1. Reads the two live manifests in `filip25-rgb/juno-releases`:
   - Electron: `https://github.com/filip25-rgb/juno-releases/releases/download/electron-latest/latest.yml`
   - Tauri: `https://github.com/filip25-rgb/juno-releases/releases/download/tauri-preview/latest.yml`
2. Checks that both current installer links serve the file at the size in the manifest.
3. Asks the GitHub Releases API for the assets in `filip25-rgb/juno-releases`. For every older version in `site-src/releases.json`, it takes the real asset name, size and upload date from the API and checks that the link serves the file. It stops with an error if any link is dead or the size differs.
4. Renders the Previous versions list and the What's new changelog (newest first) from `site-src/releases.json`.
5. Writes `site/index.html`. If anything fails, the script stops and leaves the old page in place.

Do not edit `site/index.html` by hand. Set `GITHUB_TOKEN` in the environment if the API rate limit is hit (it is optional).

## What is in this folder

- `index.html` — the generated page. Do not edit by hand.
- `styles.css` — layout, type, responsive rules and the glass styling. Edited directly, not generated.
- `assets/fonts/` — Instrument Sans and Instrument Serif, subset to the characters the page uses.
- `assets/img/juno-*.webp` — real UI screenshots from the Juno 1.1.1 built-in browser preview, converted to WebP and compressed.
- `assets/icon-128.png`, `assets/favicon.png` — Juno app icon.

## What the page shows

- Hero, shortcuts, answers, tools, providers, voice and desktop, and "Before you install" sections.
- Download cards for the current Juno and Juno Tauri versions, with a warning that older versions may need one manual install. The warning names the previous versions from the newest older changelog entry; set `warning.electron` and `warning.tauri` at the top of `site-src/releases.json` to name a version that has no changelog entry.
- Previous versions: older installers for both builds with date, size and a download link, plus the note that the newest version is the only one that fully works.
- What's new: one block per version, newest first.

The page does not show an update-files or feed section.

## Screenshot notes

The product images are not mockups. They were captured from the built-in browser preview inside the Juno 1.1.1 installer. That preview uses demo data and simulated replies; only the preview-only caption was hidden for the captures. The home, chat, provider menu, Voice & desktop settings and collapsed bar states are shown. Retake them if the UI changes.

## Updating for a new release

1. Publish the new installers and `latest.yml` manifests to `filip25-rgb/juno-releases` (tags `electron-latest` and `tauri-preview`), and keep older installers as assets in those releases.
2. Add one entry at the top of each build in `site-src/releases.json` (`product`, `version`, `date`, `notes`). The newest entry for each build must match the version in its manifest, or the build stops with an error. Older entries move into Previous versions automatically, and Electron 1.0.0 / Tauri 0.1.0 stay out because they have no entry.
3. Run `node scripts/build-site.mjs`, then copy `site/index.html`, `site/styles.css` and `site/assets/` to `filip25-rgb/juno-site` on `main`.

Edit `site-src/index.html` by hand only when the wording needs to change, for example when the installers become signed, the Tauri preview status changes, or the features on the page change.
