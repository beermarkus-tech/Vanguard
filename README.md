# Starfall Vanguard

An installable, offline-capable PWA arcade shooter: 36 levels across 6 worlds, 12 bosses, 6 weapons, 15 ship upgrades, Endless mode and 28 medals.

## Files
- `index.html`: the game (single canvas, no dependencies)
- `manifest.webmanifest`: app name, icons, fullscreen portrait display
- `sw.js`: service worker that precaches everything so the game runs offline
- `fonts/orbitron.woff2`: bundled Orbitron font (no Google Fonts request needed)
- `icons/`: app icon (`icon.svg` source, `icon-maskable.svg` with safe-zone padding) and rendered PNGs

## Run / install
PWAs must be served over HTTPS (or `localhost`). Locally:

    python3 -m http.server 8000
    # open http://localhost:8000 and use the browser's "Install app" / "Add to Home Screen"

To host it, enable GitHub Pages for this repo (Settings → Pages → deploy from branch, root folder).
All paths are relative, so it works from a sub-path like `https://<user>.github.io/Vanguard/`.

When you change the game, bump `CACHE` in `sw.js` (e.g. `starfall-v2`) so installed copies pick up the update.
