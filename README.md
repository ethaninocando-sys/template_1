# template_1

Static HTML prototypes for prospect outreach websites. No build step, no dependencies to
install — open a file in a browser and it runs.

## Files

| File | What it is |
| --- | --- |
| `Prospect Template.dc.html` | The reusable prospect site template. All prospect-specific content lives in one config block in the `<script data-dc-script>` tag at the bottom. |
| `Flora.dc.html` | A built example — Flora Brunch & Cafe, McAllen TX. |
| `Flora Draft 2.dc.html` | Earlier draft of the Flora build. |
| `support.js` | Shared runtime the `.dc.html` files load via `<script src="./support.js">`. Generated — do not edit by hand. |
| `SOP - Prospect Website Template.md` | The process doc: intake, content rules, asset prep, design system, page architecture, pre-send checklist. |

## Running

Relative paths matter. Keep the files where they are and serve the folder root:

```
python3 -m http.server 8000
```

Then open `http://localhost:8000/Prospect%20Template.dc.html`.

Opening via `file://` works too, but a local server is more reliable for the
`assets/` image references.

## Assets

The templates reference images at `assets/*.jpg` (and `assets/flora-hero.mp4`).
That folder is **not currently in this repo** — drop the prepared image set in at
`assets/` alongside the HTML files and the pages render complete.

Follow Section 3 of the SOP when preparing them: crop the chrome, cap the long edge
around 1400px, export JPEG at ~85%, and rename semantically.

`uploads/` is gitignored — use it as the scratch folder for raw client photos before
they are processed into `assets/`.

## Making a new prospect site

Copy `Prospect Template.dc.html`, then edit only the config block at the bottom —
brand, palette, type, CTA, navigation, hero images, story copy, catalog, promo,
gallery, reviews, location. The layout above it should not need to change.

Keep the four-hero switcher intact so the prospect can still pick a treatment
after handoff.
