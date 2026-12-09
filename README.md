# @aw-webflow/cmdb_graph_section

## Usage via jsDelivr CDN

Webflow HTML Embed (replaces the old two-column visual and checklist; keep the section heading and subheading native):

```html
<div id="cmdb-graph"></div>
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@aw-webflow/cmdb_graph_section@1.0.0/style.css">
<script src="https://cdn.jsdelivr.net/npm/@aw-webflow/cmdb_graph_section@1.0.0/script.min.js"></script>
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
