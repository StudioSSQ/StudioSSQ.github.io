# StudioSSQ official site

Static website for StudioSSQ — a hub for released and upcoming applications, with ZENTRA Control Center in focus.

**Public URL:** https://studiossq.github.io/

## Pages

- `index.html` — English (primary)
- `index.pt.html` — Português (Brasil)

Language is switched with the `EN | PT` link in the header. Both pages are self-contained static HTML and share the same CSS and assets.

## Run locally

No build step is required.

1. Open `index.html` directly in a browser, or
2. Serve the folder locally:

   ```powershell
   python -m http.server 8000
   ```

   Then open http://localhost:8000/.

## How to update

1. Edit the HTML/CSS/assets in this repository.
2. Commit and push to `main`:

   ```powershell
   git add .
   git commit -m "Describe the change"
   git push
   ```

3. GitHub Pages rebuilds the site automatically in about one minute.
4. Verify the result at https://studiossq.github.io/ (check `index.pt.html` too).

## Structure

```text
StudioSSQ.github.io/
├── index.html                  English landing page
├── index.pt.html               Portuguese (Brazil) landing page
├── style.css                   Shared styles (dark + violet theme)
├── assets/
│   ├── logo.svg                StudioSSQ / ZENTRA mark (vector)
│   ├── logo.png                Mark (raster)
│   ├── zentra-banner.png       Hero banner
│   └── screenshots/
│       ├── 01-overview-dark.png
│       ├── 03-settings.png
│       ├── 04-providers.png
│       ├── 05-diagnostics.png
│       └── 06-backups.png
├── .nojekyll                   Tells GitHub Pages to serve files as-is (no Jekyll)
└── README.md
```

## Notes

- Static only: no login, no database, no backend. No JavaScript is required.
- Branding and screenshot assets are copied from the ZENTRA Control Center repository.
- ZENTRA Control Center is released under the Apache License 2.0.
