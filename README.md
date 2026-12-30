# mini-apps

A lightweight, zero-build GitHub Pages hub hosting standalone HTML/CSS/JS companion utilities for personal 3D-printing, hardware, and software projects.

**Live site:** https://nazmul057.github.io/mini-apps/

## Hosted Mini-Apps

- **[Status Wheel v2 — Label Maker](https://nazmul057.github.io/mini-apps/status-wheel/)** (`status-wheel/`) — Customize 6 status labels (text, emojis, font size, colors) and export an exact-scale A4 or US Letter printable PDF (`Ø109.5 mm` disc, `16.5 mm` center hexagon, `50 mm` calibration line). Includes a one-click offline HTML download for local use without internet.

## Structure

```text
mini-apps/
├── .nojekyll              # Serves static files directly without Jekyll
├── README.md              # Repository overview and instructions
├── index.html             # Minimal landing page driven by tools.json
├── tools.json             # Registry of mini-apps ({ slug, title, summary })
└── status-wheel/
    └── index.html         # Status Wheel v2 Label Maker
```

## Adding a New Mini-App

1. Create a new kebab-case folder with an `index.html` entry point (e.g., `<app-slug>/index.html`). Keep folder slugs stable once published so external links stay valid.
2. Use **relative paths** (`./...`, `../`) for all internal links and assets—never root-relative paths (`/...`)—so everything works under `/mini-apps/`.
3. Register the app in `tools.json` with `{ "slug", "title", "summary" }` (and optionally mirror it in the static fallback list in `index.html`).
4. Test locally with any static HTTP server:
   ```bash
   python3 -m http.server 8000
   ```
   Then open `http://localhost:8000/` and `http://localhost:8000/<app-slug>/`.

## GitHub Pages Deployment

In GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch → `main` / `/ (root)`**.
