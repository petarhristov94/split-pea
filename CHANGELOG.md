# Changelog

All notable changes to the "Split Pea" extension are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and
this project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added

- Split Pea brand mark: new extension icon, a monochrome variant, and a
  wordmark lockup (`media/icon.svg`, `media/icon-mono.svg`,
  `media/logo-lockup.svg`). Marketplace banner recolored to slate.
- Keyboard shortcuts: `Ctrl/Cmd+K Ctrl/Cmd+D` opens the diff for the focused
  image; `Ctrl/Cmd+K Ctrl/Cmd+Shift+D` opens "Compare Two Images…".
- A notification when the editor button auto-compares against the staged/HEAD
  version (or a Playwright baseline), naming what it's comparing against.
- When there's no git/Playwright match, the diff panel now opens with a
  "choose an image to compare against" prompt instead of firing the OS file
  dialog directly.
- Settings cog in the toolbar that opens VS Code settings filtered to Split Pea.
- `splitPea.onionOpacity` setting (default `0.5`) — the Onion mode default.
- Editable values with reset buttons for the Highlight threshold, Onion opacity
  (shown as a percentage), and Swipe position (percentage; resets to 50/50).
- An info note in the metrics panel when A and B are literally the same file.
- Sample image pairs (spot-the-difference, watermark, photo-retouch,
  size-mismatch) under `samples/`, plus a generator script.

### Changed

- Default `splitPea.highlightColor` is now `#f50fff` to match the magenta
  diff-pixel in the logo.
- The editor-title button (now labelled "Open in Split Pea") uses the Split Pea
  mark (`media/icon.svg`) instead of a generic codicon.
- Zoom controls (−, %, +, Fit) moved out of the toolbar into a floating panel
  at the bottom-right; the percentage is clickable to reset to 100%.
- Switching into or out of side-by-side now auto-fits the view; toggling among
  the overlay modes keeps the current zoom/pan.
- Reset buttons use a clearer rotate-back icon.
- Relicensed from MIT to a proprietary "All Rights Reserved" license.
- The extension now runs on the workspace/remote side (`extensionKind:
  workspace`) so it works correctly in Dev Containers and SSH remotes, where the
  images and Git live.

### Fixed

- The metrics size-mismatch warning now spans the full width of the panel.

## [0.2.0] - 2026-07-23

### Added

- The editor-title button now auto-compares an image against its **staged
  (index)** version, or **HEAD** when there are no unstaged changes — mirroring
  the built-in Git "Open Changes". Manual image picking is the fallback.
- `splitPea.autoCompareGit` setting to toggle the git-first behavior.
- Swipe mode shows a left-right resize cursor (`col-resize`) over the divider.

### Changed

- Replaced the editor-title icon (was the git-compare glyph, which read as Git
  history) with `$(color-mode)`.

## [0.1.0] - 2026-07-23

### Added

- Initial pre-release.
- Five comparison modes: side-by-side, difference blend (with invert), pixel
  highlight (pixelmatch), onion-skin, and swipe.
- Live metrics panel: dimensions, changed pixels, changed %, match %, threshold,
  and a size-mismatch warning.
- Zoom & pan with fit / actual-size, cursor-anchored wheel zoom, and keyboard
  shortcuts.
- Playwright auto-pairing for `*-actual` / `*-expected` / `*-diff` sibling files.
- "Compare with Git HEAD" for tracked images.
- Explorer "Select for Compare" / "Compare with Selected" and a
  "Compare Two Images…" palette command.
- Editor-title button on image files.
- Configurable default mode, match threshold, highlight color, anti-aliasing
  handling, and Playwright detection toggle.
