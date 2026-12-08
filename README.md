# QR Pro Studio

Offline-ready, zero-dependency vector & print QR code generator built in a single self-contained HTML file.

## Deploy to Vercel via GitHub

1. Push the contents of this folder to a new GitHub repository.
2. In [Vercel](https://vercel.com), click **Add New Project** and import your repository.
3. Leave **Framework Preset** as **Other**, **Build Command** empty, and **Output Directory** empty (root `.`).
4. Click **Deploy**.

## Included Files

- `index.html` — Complete self-contained application (HTML, CSS, ISO/IEC 18004 QR encoder, ZIP & PDF builders).
- `vercel.json` — Static headers (`camera=(self)` for live scan validator) and cache policy.
- `sw.js` — Network-first HTML / cache-first asset service worker for offline PWA support.
- `manifest.webmanifest` — Installable PWA metadata.
- `icon.svg`, `icon-192.png`, `icon-512.png` — App and PWA icons.
- `.gitignore` — Clean Git ignore rules.
