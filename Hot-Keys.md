# Hot Keys

This page lists keyboard and mouse controls currently defined in the Groot canvas interaction code. Most actions require a histogram or frame to be selected in a Groot canvas.

## Contents

- [Mouse controls](#mouse-controls)
- [Keyboard controls](#keyboard-controls)
- [Notes](#notes)

## Mouse Controls

| Input | Context | Current function |
| --- | --- | --- |
| Left click | 1D histogram | Add a primary marker at the cursor position. |
| Left click | 2D histogram | Add a primary marker, or add another cut vertex if a 2D cut is already being built. |
| Ctrl + left click | 1D histogram | Add a fit marker. |
| Ctrl + left click | 2D histogram | Add a cut marker. |
| Shift + left click | Histogram | Draw a clean copy of the current histogram in a new `GCanvas`. |
| Middle click | Histogram | Event is recognized, but no current function is implemented. |
| Right click | Histogram | Event is recognized, but no current function is implemented. |
| Mouse over `GMarker` | Canvas | Use the hand cursor. Existing marker interaction is handled by `GMarker`. |
| Mouse over `TCutG` | Canvas | Use the hand cursor. Existing cut interaction is handled by ROOT/`TCutG`. |

## Keyboard Controls

| Key | Context | Current function |
| --- | --- | --- |
| Space | Canvas with a selected pad | Make the selected pad current and update all pads. |
| Left arrow | 1D histogram | Pan the visible X range left by half of the current window. |
| Shift + left arrow | 1D histogram | Pan all histograms in the canvas left. |
| Right arrow | 1D histogram | Pan the visible X range right by half of the current window. |
| Shift + right arrow | 1D histogram | Pan all histograms in the canvas right. |
| Up arrow | 1D projection from `GH2D` | Draw the next projection from the parent 2D histogram. |
| Down arrow | 1D projection from `GH2D` | Draw the previous projection from the parent 2D histogram. |
| `b` | `GH1D` | Show background. |
| `B` | `GH1D` | Toggle background. |
| `c` | 1D projection from `GH2D` with exactly two primary markers | Convert the two primary markers into a background range for projection. |
| `c` | 2D histogram with markers | Convert primary markers into cut markers and start cut-vertex mode. |
| `e` | Histogram with at least two primary markers | Zoom the X range to the first two markers. For 2D histograms, also zoom the Y range. |
| `f` | 1D histogram with at least two primary markers | Run `PhotoPeakFit(...)` over the marked range. |
| `g` | 1D histogram with at least two primary markers | Run `GausFit(...)` over the marked range. |
| `g` | 2D histogram with cut markers | Create a `TCutG` gate from the cut markers, add it to the histogram, and clear markers. |
| `m` | Histogram | Remove all markers from the current histogram. |
| `n` | Histogram | Clear residuals, remove `TF1` functions, remove markers, clear sum-of-weights errors, remove peaks for `GH1D`, and ask loaded plugins to remove their drawing artifacts. |
| `o` | Histogram | Unzoom the X axis. For 2D histograms, also unzoom the Y axis. |
| `p` | 1D projection from `GH2D` with exactly two primary markers | Draw a projection over the marked range. If a valid background range exists, use it for background-subtracted projection. |
| `r` | `GH1D` | Toggle residual display. |
| `w` | `GH1D` | Rebin by a factor of 2 while preserving the visible X range. |
| `q` | `GH1D` | Unbin by a factor of 2 while preserving the visible X range. |
| `s` | `GH1D` | Show peaks. |
| `x` | `GH2D` | Draw the X projection in a new `GCanvas`. |
| `X` | `TH2` | Enable ROOT's live projection-X display with `SetShowProjectionX(1)`. |
| `y` | `GH2D` | Draw the Y projection in a new `GCanvas`. |
| `l` | Histogram | Toggle log scale. Uses log Z for 2D histograms and log Y for 1D histograms. |
| `z` | Histogram | Same current function as `l`: toggle log Z for 2D or log Y for 1D. |

## Notes

| Item | Status |
| --- | --- |
| Undefined mouse events | Middle and right click are recognized by the event dispatcher but do not currently perform analysis actions. |
| Undefined GUI buttons | Placeholder buttons are listed in [[GUI Mode]]. |
| Older ROI documentation | The current `r` key toggles residual display. It does not create an ROI in the current source. |
