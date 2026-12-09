# CLAUDE.md - @aw-webflow/cmdb_graph_section

## Project overview
Animated CMDB connection graph for the Webflow `/features/cmdb` page, published to npm as `@aw-webflow/cmdb_graph_section` and consumed via jsDelivr. Source design: `CMDB page - interactive preview.html` (graph section only).

- `script.js` builds the graph into `<div id="cmdb-graph">` and runs the draw/pop-in animation. Images load from `img/` relative to the script's own URL, so a versioned jsDelivr URL loads matching images.
- `style.css` is scoped under `.aw-cmdb-graph` so it cannot clash with Webflow classes.
- The graph is a fixed 1232x1332 canvas, scaled down with a CSS transform on narrower containers.
- At <=767px the script renders the mobile design (stacked cards, per-card cropped graph, network card swipes sideways) instead of the desktop graph.
- The big heading and subheading were removed from the dark center tile (`img/gbase.webp` was edited; logo re-centred). They live as native Webflow text.
- `index.html` is a local test page (`npm start`).

## Code style
Convention is `var` and ES5. Exception: the animation code (`GraphAnim`) was lifted from the approved preview and uses const/arrow functions/async-await. Supported by all current browsers; do not rewrite without re-testing the animation.

## Deployment
Push to GitHub -> bump version in `package.json` -> `npm publish --access public` -> jsDelivr serves `https://cdn.jsdelivr.net/npm/@aw-webflow/cmdb_graph_section@<version>/script.min.js` -> update the version in the Webflow embed.
