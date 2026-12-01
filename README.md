# AIESEC in Amaravati — ICX Strategic Feasibility & Market Entry

A deployable static website: an interactive infographic and market-entry briefing for the **AIESEC Incoming Exchange (ICX)** programme in Amaravati, Andhra Pradesh.

Live content: [AIESEC in Amaravati — ICX Strategic Feasibility & Market Entry Infographic (Dec 2026)](index.html)

## What's in this folder

- `index.html` — the complete single-page website (HTML + Tailwind CSS via CDN + Chart.js via CDN, charts rendered on HTML5 Canvas).
- `vercel.json` — Vercel project config for a zero-build static deploy (framework preset: `other`).
- `README.md` — this file.

## Deploy

The site is a **pure static site** — no build step required.

### Option 1: Any static host (recommended quick deploy)

1. Create a new site on [Netlify](https://netlify.com), [Vercel](https://vercel.com), [Cloudflare Pages](https://pages.cloudflare.com), or GitHub Pages.
2. Drag & drop the contents of this folder (or point the publish directory at the folder) — it only needs the `index.html` file at the root.
3. Done.

### Option 2: GitHub Pages

1. Push this repository to GitHub.
2. In the repo settings, enable **GitHub Pages** with the source set to the branch root (or `/ (root)`).
3. The site will be live at `https://<username>.github.io/<repo>/`.

### Option 3: Vercel

The repo is pre-configured for a zero-build static deploy via `vercel.json` (framework preset: `other`, output directory: repo root).

1. Push this repository to GitHub.
2. In the [Vercel dashboard](https://vercel.com/new), click **Add New → Project**.
3. Import the Git repository.
4. Framework Preset should auto-detect as **Other** — leave it as-is (no build command, no output directory override needed).
5. Click **Deploy**.

The site will be live at `https://<project>.vercel.app/` (and can be assigned a custom domain later).

### Local preview

```bash
# from this folder
python -m http.server 8000
# then open http://localhost:8000
```

## Tech notes

- Styling: Tailwind CSS (via CDN) + custom CSS overrides.
- Charts: Chart.js (via CDN), rendered on `<canvas>` elements — no SVG or Mermaid graphics.
- Inter typography via Google Fonts.
- All content is self-contained in a single file; charts and interactive filters (top-20 host directory, compliance tabs, financial scenarios) run client-side.
