# Hoof Harmony landing page — design reference

This is a design mockup created in a visual design tool, exported as a
standalone page. Treat it as a REFERENCE MOCKUP, not production code:
the markup and inline styles carry the design's precise values — colors,
font sizes, spacing, radii, shadows, layout — which an implementation
should replicate faithfully in its own components and styling system
rather than copy wholesale.

## Contents

- `Main.dc.html` — the artboard (a Design Component: an `<x-dc>`
  template + a small logic class). The values to replicate live in its
  inline `style="…"` attributes and the `<helmet><style>` block.
- `assets/` — files uploaded to the design (images, fonts, media)
- `support.js`, `vendor/` — what the page needs to run in a browser; not part
  of the design.

## Uploaded files

Images, fonts and media uploaded to the design are written once each under
`assets/` — 7 in this export — and the exported files refer to them there. A
reference a script puts together while the page runs (for example
`"/_blob/" + id`) is not rewritten and does not load from this folder.

## Google Fonts

Packed under `vendor/google-fonts/`, with their licenses in `LICENSES.txt` there: Poppins.

Loaded from Google while online only (offline, text in them uses a fallback
font): DM Serif Display.

## Viewing

Extract the .zip, then double-click `Main.dc.html`. What it links on the web
loads only while online. Files ending in .jsx need a compiler from the web, so
parts of the page built from them work only while online.

Opened that way, the page shows the design as it was exported. If part of it
stays blank, it may load module scripts, a script over 2 MB, or files of its
own. To see those, or your own edits to these files, open it through a local
web server: for example, run `python3 -I -m http.server --bind localhost` in
this folder, open http://localhost:8000 and click `Main.dc.html`.
