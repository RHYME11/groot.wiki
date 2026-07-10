# GUI Mode

GUI mode starts the Histomatic window in addition to the ROOT prompt. It provides a browser for ROOT objects, draw controls, placeholder command buttons, and a small interaction information panel.

## Contents

- [Starting GUI mode](#starting-gui-mode)
- [GUI layout](#gui-layout)
- [Buttons](#buttons)
- [Draw mode menu](#draw-mode-menu)
- [Checkboxes](#checkboxes)
- [Tree browser](#tree-browser)
- [Info panel](#info-panel)

## Starting GUI Mode

Start GUI mode with `-g` or `--gui`:

```bash
./build/bin/groot -g
./build/bin/groot -g file.root
```

Canvas hot keys and mouse actions are not GUI-only. They also work on Groot canvases created outside the browser.

## GUI Layout

| Area | Current function |
| --- | --- |
| Button rows | Provide placeholder buttons plus `CloseAll` and `do Draw`. |
| Draw mode controls | Select how tree objects are drawn. |
| Tree browser | Shows ROOT files, directories, live sources, and objects. |
| Info panel | Shows basic interaction information for the selected canvas target. |
| Status bar | Present and initialized, but only lightly used in the current code. |

## Buttons

| Button | Current function |
| --- | --- |
| `button1` | Placeholder. Prints `button ACTION!!!`. |
| `button2` | Placeholder. Prints `button ACTION!!!`. |
| `button3` | Placeholder. Prints `button ACTION!!!`. |
| `CloseAll` | Closes all canvases in `gROOT->GetListOfCanvases()`. |
| `button5` | Placeholder. Prints `button ACTION!!!`. |
| `button6` | Placeholder. Prints `button ACTION!!!`. |
| `button7` | Placeholder. Prints `button ACTION!!!`. |
| `do Draw` | Draws the currently selected tree items. |

## Draw Mode Menu

| Option | Current function |
| --- | --- |
| `new canvas` | Draw selected 1D histograms in separate canvases. Draw a selected 2D histogram in a new canvas. |
| `same canvas` | Reuse the current canvas when possible. For multiple 1D histograms, divide the canvas into pads for up to 5 histograms, or use `THStack` with `pads` for more than 5. |
| `stacked` | Overlay selected 1D histograms in one pad with different line colors and a legend. The current behavior is closer to overlay mode than a filled stacked histogram. |

## Checkboxes

| Checkbox | Current function |
| --- | --- |
| `normalized` | For `GH1D`, normalize before drawing when checked and restore from normalized state when unchecked. |
| `colz` | Present and checked by default. The current draw implementation does not consistently apply it to every 2D drawing path. |
| `lock pads` | Intended to coordinate pad behavior. The clearly implemented effect is shared left/right arrow panning when lock mode is active. Some checkbox feedback code is incomplete. |

## Tree Browser

| Interaction or object | Current function |
| --- | --- |
| ROOT file or directory nodes | Browse object hierarchy. |
| `TH1` | Drawable as a 1D histogram. |
| `TH2` | Drawable as a 2D histogram. |
| `TGraph` | Drawable as a graph. |
| `TF1` | Collected as a drawable function, but drawing support is limited in the current `doDraw()` path. |
| `TCutG` | Drawn as a graph-like object, usually with `same`. |
| Other objects | May appear in the tree, but no specific draw behavior is defined. |

## Info Panel

| Row | Current function |
| --- | --- |
| `Object` | Shows the selected target object name. |
| `Cursor` | Shows the cursor X coordinate as `x = ...`. |
| `Bin` | Created in the panel, but not currently populated by `GInfoPanel::Update()`. |
| `Counts` | Shows `info.counts`; the current interaction builder normally leaves this as `0.000`. |
| `Marker` | Displays `Primary` in the current panel update code. |
| `Mode` | Displays static help text. The current text is stale because Ctrl-click now creates fit or cut markers. |
