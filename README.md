<p align="center">
  <img src="media/logo-lockup.png" alt="Split Pea" />
</p>

<h1 align="center">Split Pea</h1>

<p align="center"><b>Image diff &amp; visual regression, right inside VS Code.</b></p>

<p align="center">
  <a href="https://marketplace.visualstudio.com/items?itemName=petarhristov94.split-pea"><img alt="Marketplace version" src="https://img.shields.io/visual-studio-marketplace/v/petarhristov94.split-pea?color=2f9e68&amp;label=Marketplace"></a>
  <a href="https://marketplace.visualstudio.com/items?itemName=petarhristov94.split-pea"><img alt="Installs" src="https://img.shields.io/visual-studio-marketplace/i/petarhristov94.split-pea?color=2f9e68"></a>
  <a href="https://marketplace.visualstudio.com/items?itemName=petarhristov94.split-pea"><img alt="Rating" src="https://img.shields.io/visual-studio-marketplace/r/petarhristov94.split-pea?color=2f9e68"></a>
</p>

<p align="center">
  <img src="docs/images/hero.gif" alt="Split Pea comparing two screenshots across highlight, difference, onion, swipe, and side-by-side modes" width="820">
</p>

Compare two images — side-by-side, as a Photoshop-style *difference* blend, or a
Playwright-style pixel highlight — with live diff metrics, right in the editor.
Built for visual-regression workflows (Playwright, screenshot testing, committed
baselines) but works on any two PNG/JPG/WebP/BMP/GIF files.

VS Code has no built-in image diff, and git image-diff just stacks the two
versions. Split Pea gives you the overlap-and-highlight view you actually want,
plus the numbers: how many pixels changed and what percentage.

## Supported files &amp; where it shows up

**Works on:** `.png` · `.jpg` · `.jpeg` · `.webp` · `.bmp` · `.gif`

Open any of those in VS Code and Split Pea is one click — or one keystroke —
away:

| Where | How to open a diff |
| --- | --- |
| **Editor title bar** | The **Open in Split Pea** button (the Split Pea icon) appears whenever an image is the active editor. |
| **Keyboard** | `Ctrl+K Ctrl+D` (`Cmd+K Cmd+D` on macOS) with an image focused. |
| **Explorer** | Right-click an image → **Split Pea: Select for Compare**, then right-click another → **Compare with Selected**. |
| **Command Palette** | **Split Pea: Compare Two Images…** (pick any two) · **Split Pea: Compare with Git HEAD**. |

**What it compares against, automatically:** a git-tracked image diffs against
its **staged / HEAD** version; a Playwright screenshot pairs
**`expected ↔ actual`**; otherwise it opens and asks you to pick the second
image.

## Features

- **Five comparison modes**
  - **Side by side** — both images with synced zoom & pan.
  - **Difference** — Photoshop "difference" blend: matching pixels go dark
    (toggle **Invert** to make matches light and deviations stand out).
  - **Highlight** — Playwright-style: changed pixels painted over a dimmed base,
    using [pixelmatch](https://github.com/mapbox/pixelmatch) (the same library
    Playwright uses).
  - **Onion-skin** — overlay B on A with an opacity slider.
  - **Swipe** — drag a divider to wipe between the two images.
- **Live metrics panel** — image dimensions, pixels changed, changed %, overall
  match %, and the comparison threshold. Warns when the two images differ in
  size (they're compared on a union canvas).
- **Zoom & pan** — scroll to zoom around the cursor, drag to pan, `Fit` / `100%`,
  double-click to fit. Pixel-crisp when zoomed in.
- **Git-first auto-compare** — hit the diff button on a tracked image and it
  compares against the **staged (index)** version, or **HEAD** if there are no
  unstaged changes — just like the built-in Git "Open Changes", but for images.
- **Playwright auto-pairing** — for an untracked screenshot, open a
  `*-actual.png`, `*-expected.png`, or `*-diff.png` and hit the diff button; it
  finds the matching sibling and opens `expected ↔ actual` automatically.
- **Compare with Git HEAD** — an explicit command to diff the working-tree image
  against its last committed version.
- **Threshold control** — tune pixelmatch sensitivity and (optionally) ignore
  anti-aliasing noise.

## Screenshots

<p align="center">
  <img src="docs/images/swipe.png" width="80%" alt="Swipe mode — drag a divider to wipe between the two images">
  <br><em>Swipe — drag the divider to wipe between baseline and current.</em>
</p>

<p align="center">
  <img src="docs/images/side-by-side.png" width="80%" alt="Side-by-side mode with the live metrics panel">
  <br><em>Side-by-side, with the live metrics panel.</em>
</p>

## Install

In VS Code, open the Extensions view, search **"image diff"** or **"Split Pea"**,
and click **Install** — or from a terminal:

```bash
code --install-extension petarhristov94.split-pea
```

Also on **Open VSX** for Cursor, VSCodium, Windsurf, and Gitpod — search
"Split Pea" in the editor's extensions panel.

> Working in a Dev Container or SSH remote? Install into that window (the
> extension runs on the workspace side, where your images and Git live).

## Usage

Want to try it on something? Grab the demo pairs in the [`samples/`](samples)
folder — spot-the-difference, a watermark, a UI screenshot, and more. Open one
image and hit **Open in Split Pea**; Playwright auto-pairing opens its
`expected ↔ actual` counterpart.

(Every way to open a diff is in the **Supported files & where it shows up** table
near the top; the notes below cover the shortcuts and the in-view controls.)

**Shortcuts:** with an image focused, `Ctrl+K Ctrl+D` (`Cmd+K Cmd+D` on macOS)
opens the diff — same as the button. `Ctrl+K Ctrl+Shift+D` (`Cmd+K Cmd+Shift+D`)
opens *Compare Two Images…*. Rebind either in Keyboard Shortcuts (search "Split
Pea").

Inside the diff view: switch modes from the toolbar; drag to pan; scroll to zoom.
Highlight's threshold, Onion's opacity, and Swipe's position each have a slider
and an editable value with a reset button (threshold/opacity reset to your
configured defaults; swipe resets to 50/50). Zoom controls float at the
bottom-right; the metrics legend at the top-right. The **⚙ settings** button
opens VS Code's settings filtered to Split Pea, where the per-mode defaults live.
Switching in or out of side-by-side auto-fits; toggling the overlay modes keeps
your zoom and pan.

**In-view keys:** `0` fit · `1` actual size · `+` / `-` zoom · `S` swap A/B.

## Settings

| Setting | Default | Description |
| --- | --- | --- |
| `splitPea.defaultMode` | `highlight` | Mode a diff opens in (`sideBySide`, `difference`, `highlight`, `onion`, `swipe`). |
| `splitPea.matchThreshold` | `0.1` | Highlight default: pixelmatch color-distance threshold, `0` (strict) → `1` (tolerant). |
| `splitPea.onionOpacity` | `0.5` | Onion default: opacity of image B overlaid on A (0–1). |
| `splitPea.highlightColor` | `#f50fff` | Color for changed pixels in highlight mode. |
| `splitPea.ignoreAntialiasing` | `true` | Ignore anti-aliased pixels to cut false positives. |
| `splitPea.autoCompareGit` | `true` | Diff against the staged/HEAD version first (like Git "Open Changes"). |
| `splitPea.playwrightDetection` | `true` | Auto-suggest the sibling image for Playwright screenshots. |

## How it works

Images are read in the extension host and passed to a sandboxed webview as data
URIs. The webview decodes them to a canvas, and all comparison happens there:
blend modes use the canvas `globalCompositeOperation`, and the highlight/metrics
come from `pixelmatch` run on the raw RGBA buffers. Images of different sizes are
aligned top-left on a union-size canvas so they can still be compared.

## Issues & feedback

Found a bug or have an idea? Please [open an
issue](https://github.com/petarhristov94/split-pea/issues) — bug reports and
feature requests are very welcome. See the [changelog](CHANGELOG.md) for what's
new.

This repository is Split Pea's home for documentation and issues; the extension
is proprietary and its source isn't public.

## License

Split Pea is proprietary software — copyright © 2026 Petar Hristov, all rights
reserved. It is licensed, not sold: you may install and use the published
extension, but may not copy, redistribute, modify, reverse-engineer, or remove
its licensing features. See [LICENSE](LICENSE).
