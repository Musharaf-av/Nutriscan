# NutriScan — Installable PWA (Netlify Package)

This ZIP archive is ready to deploy to Netlify as an installable Progressive Web App (PWA).

## Included Files
- `index.html` — NutriScan web application (single-file HTML with Upload Photo picker fix + PWA support)
- `manifest.webmanifest` — Web app manifest enabling Chrome/Android "Install"
- `sw.js` — Lightweight network-first service worker required for PWA installability
- `icon-192.png`, `icon-512.png`, `icon-512-maskable.png` — App icons for home screen installation
- `_redirects` — Single-page app fallback routing for Netlify
- `netlify.toml` — Publish settings, manifest MIME type, service worker cache header, and security headers

## Deploy / Update on Netlify
1. Go to your Netlify site dashboard (Deploys tab) or https://app.netlify.com/drop.
2. Drag and drop `nutriscan-netlify.zip` onto the upload area.
3. Open the live HTTPS URL in Chrome on Android and tap **Install** from the browser menu.
