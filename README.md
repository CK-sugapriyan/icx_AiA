# AIESEC in Amaravati — ICX Strategic Feasibility & Market Entry

A deployable static website for AIESEC in Amaravati: a page chooser plus two interactive pages — the ICX Strategic Feasibility Infographic and the 2027 Partnership Leads Explorer.

Live content: open `index.html` and choose a page.

## What's in this folder

- `index.html` — the entry page: asks which page to go, with links to the two pages below.
- `icx-infographic.html` — the ICX Strategic Feasibility Infographic (previously `index.html`).
- `leads-explorer.html` — the 2027 Partnership Leads Explorer (added from `aiesec_amaravati_2027_leads_explorer.html`).
- `vercel.json` — Vercel project config for a zero-build static deploy (framework preset: `other`).
- `robots.txt` — allows search engines to index the site.
- `README.md` — this file.

## Deploy

The site is a **pure static site** — no build step required.

### Option 1: Any static host (recommended quick deploy)

1. Create a new site on [Netlify](https://netlify.com), [Vercel](https://vercel.com), [Cloudflare Pages](https://pages.cloudflare.com), or GitHub Pages.
2. Drag & drop the contents of this folder (or point the publish directory at the folder) — keep the three HTML files (`index.html`, `icx-infographic.html`, `leads-explorer.html`) at the root.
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

- Styling: Tailwind CSS (via CDN) + a small custom CSS layer (flat surfaces, one border radius, one shadow).
- Charts: Chart.js (via CDN), rendered on `<canvas>` elements.
- Icons: inline SVG (no emoji), sized with a shared `.icon` class.
- Inter typography via Google Fonts.
- Each page is self-contained; charts, filters and interactions (top-20 host directory, compliance tabs, financial scenarios, leads explorer) run client-side.
- Accessibility: every page scores 100 on Lighthouse accessibility, best practices and SEO (checked Dec 2026).
