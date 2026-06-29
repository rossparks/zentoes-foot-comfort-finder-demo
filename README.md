# ZenToes Foot Comfort Finder Prototype

This is a dependency-light local prototype for a clickable 3D Foot Comfort Finder page.
The current flow is:

1. Select a broad foot area on the 3D model.
2. Select a comfort concern in the side panel.
3. View conservative product guidance.

## Run Locally

From this folder:

```sh
python3 -m http.server 4173
```

Then open:

```txt
http://127.0.0.1:4173/
```

## Model Placement

The prototype expects the model at:

```txt
assets/foot.glb
```

For the local prototype, `foot.glb` was copied from:

```txt
/Users/rossparks/Downloads/human_foot_base_mesh.glb
```

For Shopify, upload the GLB file to **Content > Files** or the theme assets folder, then update the `src` on `<model-viewer>` to the final CDN asset URL.

## Hotspot And Concern Notes

The prototype now uses fewer broad area hotspots to keep the model cleaner:

- heel
- arch
- ball of foot
- big toe side
- little toe side
- toes
- top of foot

The pasted `notes/hotspot-export.html` coordinates are still used where they map cleanly:

- heel uses the original heel-bottom coordinate
- ball of foot uses the original ball-of-foot coordinate
- big toe side uses the original big-toe-side coordinate
- little toe side uses the original outside-edge coordinate

The toes, arch, and top-of-foot area coordinates are approximate MVP positions in `index.html` and should be refined by exporting final hotspot positions from `<model-viewer>`.

Comfort recommendations live in `product-zone-map.json` under:

```txt
area -> concerns -> products
```

Example: selecting `heel` first presents choices such as walking pressure, dryness, or back-of-heel rubbing before showing products.

## Shopify Embed Notes

Standalone page option:

1. Create a Shopify page template or custom liquid section.
2. Add the `<script type="module" src="https://unpkg.com/@google/model-viewer/dist/model-viewer.min.js"></script>` line once in the page or theme.
3. Paste the Foot Comfort Finder HTML from `index.html` into the template.
4. Upload `assets/foot.glb` to Shopify Files or theme assets and update the model `src`.
5. Paste the contents of `product-zone-map.json` into the inline product map or host it as a theme asset and update the fetch URL.

Embedded section option:

1. Move the `.comfort-finder` markup into a Shopify section.
2. Move the `<style>` block into the section or theme CSS.
3. Move the `<script>` block into the section or theme JS.
4. Keep product URLs relative, such as `/products/fabric-metatarsal-gel-pads-pair`, so they resolve on `zentoes.com`.

On smaller screens, selecting an area updates the page marker to `#comfort-options` and smoothly scrolls the options panel into view. Selecting a concern updates the marker to `#comfort-products` and brings the product guidance into view.

## Analytics Hooks

The prototype emits:

- `comfort_finder_started`
- `foot_side_selected`
- `foot_area_selected`
- `comfort_concern_selected`
- `recommended_product_clicked`

Each event is sent to:

- `window.dataLayer.push(...)` when `dataLayer` exists
- `window.Shopify.analytics.publish(...)` when available
- `window.dispatchEvent(new CustomEvent("zentoes:foot-comfort-finder:event", ...))`
- `console.debug(...)` for local testing

## Claim Language Boundary

The panel copy is intentionally conservative. It uses "may help", avoids medical-condition language, and includes a disclaimer for severe, persistent, worsening, or unexplained symptoms.
