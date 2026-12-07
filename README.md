# Flyer Maker

Single-file, zero-dependency HTML5 Canvas flyer and document generator.

## Run

No build step or package manager required. Open `index.html` directly in a modern browser, or serve the directory over HTTP:

```sh
python3 -m http.server 8000
```

## Capabilities

- **Styles & Palettes**: 14 design styles (Riso, Swiss, Minimalist, Clip-art, Old Printer, Zine, Quiet Editorial, Mid-Century Print, Painted & Photocopied, Bauhaus, Cinematic, Stick-Figure Sign Holder, Rave '95, 90s Internet Cat), 32 curated palettes + procedural generation, 12 Google Font pairings, and 8 texture overlays.
- **Document Formats**: 41 formats—Freeform, Class Note, Museum Wall Label, Call Sheet, Classifieds, Opening Crawl, Billing Block, Held Sign/Phone, and 33 real-world document layouts (tear-off tabs, redacted files, race bibs, menus, man pages, etc.)—each with tailored field hints and keyed example copy.
- **Layout & Typography**: Direct canvas drag, scale, and tilt; per-element alignment, font, casing, letter-spacing, and line-height overrides; layout density, auto-fit spacing, and layer reordering.
- **Media & Randomization**: Multi-photo and decoration uploads, Riso ink/opaque blend modes, QR code slot, and per-control shuffle dice with locks and deterministic background seeds.
- **Checks & Export**: Live WCAG contrast and overflow lint, Story safe-zone guides, 1-ink B&W preview, `.json` recipe save/load, and PNG export (`1080px`, `1600px`, and 300 DPI print).

## Project Structure

- `index.html` — Complete application (UI, state management, Canvas 2D renderer, and PNG exporter).
- `flyer-maker-icon.svg` — App icon / favicon.
- `ai/` — Planning roadmaps and backlog notes.

## Architecture (`index.html`)

- **State & Persistence**: Central `S` state object (`migrateState()` handles schema upgrades) with an 80-step undo/redo stack. Autosaves to `localStorage` (`fl` for state, `flp_all` / `fld_all` / `flq` for uploaded image data URLs, `theme` for UI theme). Complete designs can be exported/imported as portable `.json` recipe files.
- **Registries**:
  - `ST` (14 style presets), `PL` (32 palettes), `PR` (12 Google Font pairings), `TEXTURES` (8 canvas overlays).
  - `FORMATS`, `EX_FORMATS`, and `DOC_FORMAT_DEFS` (41 document formats with keyed example pools, field labels, and hints).
- **Rendering**: `draw(c, W, H, k, pv, forceOneInk)` renders the active style and format onto a 2D canvas, supporting direct drag/tilt manipulation, layer ordering (`S.layers`), WCAG contrast/overflow linting, Story safe-zone guides, and 1-ink B&W thresholding.
- **Export**: Client-side PNG export at `1080px`, `1600px`, and 300 DPI print widths (`1500px` for 5×7", `2400px` for 4:5 Poster / 1:1 Square, `2550px` for Letter).

## Keyboard Shortcuts

- `Cmd/Ctrl + Z` / `Cmd/Ctrl + Shift + Z` — Undo / Redo
- `Arrow keys` — Nudge selected layer by 4px (`Shift + Arrow` for 16px)
- `Backspace` / `Delete` — Remove selected photo or decoration layer
- `Escape` — Deselect active layer

## Extending

- **Add a style**: Add a palette in `PL` (optional), font pairing in `PR` (optional), entry in `ST`, and ornament/layout handling in `draw()`.
- **Add a document format**: Add an entry to `DOC_FORMAT_DEFS` (auto-registers into `FORMATS` and `EX_FORMATS`), add its ID to `FORMAT_GROUPS` for the `#fmt-select` dropdown, and add its renderer branch in `drawDocFormat()`.

## External Requests

All rendering, image processing, and persistence run locally in the browser. Google Fonts are loaded via `<link>` in `index.html`.
