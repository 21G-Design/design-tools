# Lost Signal Pixelizer

A browser tool that converts vector icons (SVG or Illustrator `.ai`) into 50×50 pixel-art icons in the Lost Signal style, lets you touch them up by hand, and exports them as clean vector SVG or `.ai` files for the icon library.

![Lost Signal Pixelizer](docs/screenshot.png)

It's a single self-contained HTML file. There's no build step, no install and no server: open `index.html` in a browser and it works.

---

## Using it

1. **Add icons.** Drag SVG or `.ai` files onto the Source panel, click it to browse, or paste SVG code with ⌘V / Ctrl+V. You can add several at once; they appear in the Icons tray.
2. **Check the result.** The **Auto** box shows the automatic conversion. Turn on **Source** (O) to overlay the original artwork for comparison.
3. **Adjust only if needed.** The team standard settings load automatically (see below). If you change them, a note tells you you've drifted from the standard; **Reset** puts them back.
4. **Touch up pixels** in the **Editor** box. What you see there is exactly what gets exported.
   - **Select (V):** drag a box around pixels, then drag inside it to move them. Arrow keys nudge 1 pixel (Shift: 5). Delete / Backspace removes them. ⌘A / Ctrl+A selects everything. Esc deselects.
   - **Pen (B):** click or drag to add pixels.
   - **Erase (E):** click or drag to remove pixels.
   - Hold ⌥ / Alt with Pen or Erase to do the opposite. **Undo** is ⌘Z / Ctrl+Z.
5. **Export.** **Export SVG**, **Export Illustrator (.ai)**, **Copy SVG code**, or **Export all icons** (a `.zip` with `svg/` and `ai/` folders).

The Background and Icon color rows under the canvas use the brand palette. Icon color is used in exports; background is preview only.

## Team standard

Every time the tool opens, it starts with the same settings so icons stay consistent across designers:

| Setting   | Value   |
|-----------|---------|
| Grid      | 50 × 50 (fixed, 1 px per pixel) |
| Weight    | Regular |
| Threshold | 25%     |
| Padding   | 0 px    |

Designers can change Weight, Threshold and Padding for a session, but the tool always reopens at the standard. Background and icon color choices are remembered per browser.

## Export details

- **SVG:** one merged `<path>` on a 50×50 artboard, all coordinates on whole pixels, `shape-rendering="crispEdges"`. Tick **Use currentColor in SVG** for icons that will be colored by CSS in code.
- **.ai:** a PDF-based Illustrator file. Illustrator opens it as editable vector paths. On a machine without Illustrator it opens in Preview or Acrobat instead.
- File names follow the source file (`bell.svg` → `bell.svg` / `bell.ai`).

## Input notes

- **SVG:** exports from Illustrator, Figma and most other tools work. Missing namespaces, undeclared prefixes and stray `&` characters are repaired automatically.
- **.ai:** the file must have been saved with **Create PDF Compatible File** checked (Illustrator's default). Opening `.ai` files loads pdf.js from cdnjs, so it needs an internet connection.

## Where your work is kept

Everything runs in the browser; no files are uploaded anywhere. Loaded icons and pixel edits are saved in the browser's local storage (IndexedDB) so a refresh doesn't lose work. They're per browser and per address, so a copy opened from a different location starts empty.

## Hosting on GitHub Pages

1. Push this folder to a GitHub repository.
2. In the repository, go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select your main branch and the `/ (root)` folder, and save.
4. After a minute the tool is live at `https://<your-username>.github.io/<repository-name>/`.

Share that link with designers; everyone gets the same version and the same team standard.

## Changing the standard

All of these are near the top of the `<script>` in `index.html`:

```js
const GRID = 50;                                            // artboard size in pixels
const TEAM = { weight:'normal', threshold:25, pad:0 };      // team standard settings
const PALETTE = [ /* brand colors */ ];
```

`weight` is `'thin'`, `'normal'` (Regular) or `'bold'`. Commit the change and GitHub Pages republishes automatically.

## Browser support

Current versions of Chrome, Edge, Safari and Firefox. Open the file in a real browser tab: previews inside Slack, Teams, email or Quick Look may block downloads.
