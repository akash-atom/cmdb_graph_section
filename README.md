# @aw-webflow/cmdb_graph_section

## Usage via jsDelivr CDN

Webflow HTML Embed (replaces the old two-column visual and checklist; keep the section heading and subheading native):

```html
<div id="cmdb-graph"></div>
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@aw-webflow/cmdb_graph_section@1.1.1/style.css">
<script src="https://cdn.jsdelivr.net/npm/@aw-webflow/cmdb_graph_section@1.1.1/script.min.js"></script>
```

Layout switches at 767px: above it the single animated graph, at or below it the stacked mobile cards (also reflows live on resize). Fonts inherit from the Webflow page.

Do not add `defer` or `async` to the script tag; it reads its own URL to find `img/`. To override the image location set `data-base="https://.../"` on the div.

## Deployment Workflow

1. Push to GitHub
2. Bump the version in `package.json`
3. `npm publish --access public`
4. Update the version in the Webflow embed (both URLs)

## Local Development

```bash
npm install
npm start
```

## Architecture panel (second mount)

The same `script.min.js` and `style.css` also drive the five-step "How the Atomicwork CMDB works" panel (flower background, L1-L5 steps, status chips, logo marquee). Add a second mount anywhere on the page; the heading and intro copy stay native Webflow:

```html
<div id="cmdb-architecture"></div>
```

Desktop (>=768px) is a 1200px panel scaled to fit; mobile (<=767px) is the vertical timeline. Images live in `img/arch-*`.
