# Ascend 90 — Install on Your Home Screen

**Ascend 90** is a 100% offline-capable Progressive Web App (PWA) with zero external dependencies.

## Quickest Way to Get It on Your Phone (2 Minutes)

A phone's browser requires an **HTTPS link** before it can install a home-screen app icon with offline support:

1. **Upload the folder (`ascend-90/`) or `ascend-90-pwa.zip`** to any free static HTTPS host:
   - **Netlify Drop**: Go to https://app.netlify.com/drop and drag & drop the `ascend-90` folder.
   - **Cloudflare Pages** or **Vercel**: Upload the folder as a static site.
   - **GitHub Pages**: Push the files inside `ascend-90/` to a repository and enable Pages in Settings.
2. **Open the HTTPS URL on your phone:**
   - **iPhone / iPad (Safari)**: Tap **Share** → **Add to Home Screen** → **Add**.
   - **Android (Chrome)**: Tap **Install App** (inside Ascend 90) or **⋮** → **Install app / Add to Home screen**.
   - **Desktop (Chrome / Edge)**: Click the **Install** icon in the address bar.

## Files Included

- `index.html` — Complete standalone app (pure embedded CSS + JS, light/dark themes, safe-area support)
- `manifest.webmanifest` — App name, colors, standalone display mode, and icon definitions
- `sw.js` — Service worker enabling full offline caching after first open
- `icons/` — High-res PNG icons (`icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png`, `favicon-32.png`)
