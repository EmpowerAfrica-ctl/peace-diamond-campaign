# Peace Diamond Trade Mission — Campaign Package

A tabbed website presenting the full Peace Diamond campaign package. `index.html`
is the entry point; each tab loads one section in an iframe.

## Sections
- Campaign System
- Meta Templates
- Google Templates
- Carousels
- Video Storyboards
- Image Audit
- QA Report

## Deploy to GitHub Pages
1. Create a new repo (e.g. `peace-diamond-campaign`).
2. Upload **all files and folders** in this directory to the repo root
   (keep `support.js`, `assets/`, `uploads/`, the `.dc.html` files, `.nojekyll`
   and `index.html` together — do not rename them).
3. Repo → **Settings → Pages** → Source: **Deploy from a branch** →
   Branch: `main`, Folder: `/ (root)` → **Save**.
4. Your site goes live at
   `https://<username>.github.io/peace-diamond-campaign/` after ~1 minute.

## Notes
- `.nojekyll` is included so GitHub serves the folders as-is.
- The section pages render via `support.js`, which loads React from a CDN
  (unpkg.com) in the visitor's browser, so an internet connection is required
  to view — this is normal and works on GitHub Pages.
