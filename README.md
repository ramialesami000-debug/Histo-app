# HistoQuest — GitHub Pages package (flat files)

All files belong in the repository root. No folders are required.

Upload every file in this package together:
- `index.html` — game page
- `manifest.json` — installable web app metadata
- `service-worker.js` — app shell caching
- `icon-192.png`, `icon-512.png`, `icon-1024.png` — app icons
- `favicon.ico`, `favicon-32.png` — browser icons
- `apple-touch-icon.png` — iOS home-screen icon

Then enable GitHub Pages from Settings → Pages → Deploy from a branch → `main` → `/(root)`.

The manifest and HTML use root-relative filenames (`./icon-192.png`, etc.), so no `icons/` folder is needed.
