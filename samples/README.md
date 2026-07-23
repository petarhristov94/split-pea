# Sample images

Demo image pairs for trying out Split Pea. Every image here is **procedurally
generated** by [`../scripts/make_samples.py`](../scripts/make_samples.py), so
they're original work with no licensing or attribution concerns — regenerate or
tweak them freely.

Open either image in a pair and use **Open in Split Pea** (or right-click both →
*Compare with Selected*), then try the different modes.

| Pair | Files | Good for |
| --- | --- | --- |
| **UI screenshot** | `login-expected.png`, `login-actual.png` | Highlight/difference modes; also the Playwright `expected ↔ actual` auto-pairing. |
| **Spot the difference** | `spot-the-difference/park-a.png`, `park-b.png` | Finding several small scattered changes — great for Highlight and Difference. Eight changes: sun color, a missing cloud, a tree's shade, the door, a window, chimney smoke, an added bird, and a flower. |
| **Watermark** | `watermark/landscape-clean.png`, `landscape-watermarked.png` | Detecting an overlay — the diff lights up exactly where the tiled watermark sits. Try Onion and Swipe too. |
| **Photo retouch** | `photo-retouch/desk-original.png`, `desk-edited.png` | Region edits: the screen recolored, the coffee cup removed, the notebook recolored. |
| **Size mismatch** | `size-mismatch/chart-700x440.png`, `chart-760x520.png` | Comparing images of different dimensions — exercises the union-canvas comparison and the size-mismatch warning in the metrics panel. |

Regenerate with:

```bash
python3 scripts/make_samples.py
```
