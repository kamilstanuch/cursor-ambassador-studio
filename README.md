# Ambassador studio (static / GitHub Pages)

Plain **HTML + CSS + JS**—no TypeScript, no server, **no ES modules** in the page.  
Open `index.html` locally or publish this folder (or the repo root) on GitHub Pages.

## Repo layout (required for assets)

Keep this folder **next to** the brand kit at the **repository root**:

```text
your-repo/
  github-pages-site/          ← this folder (index.html, css/, app.bundle.js)
  Cursor Gothic 250822/       ← fonts (used by css/styles.css)
  Cursor_Brand_Assets_Sept_2025/
  photos_guideliness.png
```

- CSS loads fonts via `../../Cursor Gothic 250822/...` (relative to `css/styles.css`).
- The bundled app uses `../Cursor_Brand_Assets_Sept_2025/` and `../photos_guideliness.png` (relative to `index.html`).

If you publish **only** `github-pages-site/` as the site root (no parent folders), copy those asset folders/files beside `index.html` and update paths in `css/styles.css` (and rebuild `app.bundle.js` if any paths are embedded in the JS).

## Minimal upload (HTML + CSS + one JS file)

For hosting, the browser only needs:

| Keep | Purpose |
|------|---------|
| `index.html` | Page |
| `css/styles.css` | Styles |
| `app.bundle.js` | All app logic (already bundled; **no** `import` in the browser) |

You **can delete** from this folder before zipping/uploading (they are only for editing / rebuilding locally):

- `js/` (entire folder)
- `entry.mjs`
- `index.source.html`

Keep them in **git** if you might change the app later—you’d run the esbuild command again after edits to `js/`.

There is **no** `src/` or `.tsx` inside `github-pages-site/`; those live at the **repo root** for the separate React app.

## Rebuild `app.bundle.js`

Dependencies come from the **parent** `node_modules` (`html-to-image` is in the root `package.json`).

From the **repository root** (after `npm install`):

```bash
npx esbuild github-pages-site/entry.mjs --bundle --format=iife --outfile=github-pages-site/app.bundle.js --platform=browser
```

Source modules live in `github-pages-site/js/`; `entry.mjs` is build-only.

## Local preview

- **file://** — double-click `index.html` (works with this layout; some browsers restrict a few APIs—if anything breaks, use a static server).
- **GitHub Pages** — serve over HTTPS; same relative paths if the repo layout above is preserved (e.g. site root = repo root, link to `github-pages-site/index.html` or configure Pages to use `/docs` with this content copied there).
