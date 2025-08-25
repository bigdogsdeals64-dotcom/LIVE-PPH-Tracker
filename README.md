# PPH Live Tracker (GitHub Pages build)

## Publish to GitHub Pages
1. Create a public repo (e.g., `pph-tracker`).
2. Upload all files in this ZIP to the **repo root**.
3. In the repo, go to **Settings → Pages** and set:
   - Source: **Deploy from a branch**
   - Branch: `main` (or `master`) and **/(root)**
4. Open: `https://<your-username>.github.io/<your-repo>/`

On iPhone: open the URL in Safari → **Share → Add to Home Screen** to install. Works offline via the service worker.

### Files
- `index.html` – app (single-file)
- `manifest.webmanifest` – PWA manifest
- `sw.js` – offline caching
- `icons/icon-192.png`, `icons/icon-512.png` – icons

### Notes
- Local data is saved in `localStorage` (per domain).
- Time parsing accepts `HH:MM`, `HH:MM:SS`, or `H:MM AM/PM`.
- Decimal hours rounded to two decimals.
