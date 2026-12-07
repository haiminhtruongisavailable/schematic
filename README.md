# RTL schematic editor

An offline, in-browser editor for nested digital-block schematics. Open the [live app](https://haiminhtruongisavailable.github.io/schematic/) — no account, no install. Three built-in designs are in the dropdown: **CORDIC chip** (top, pu, cu), **D2D hop adapter** (11 views), and **BP+OSD receiver**. Your work stays in *your* browser (`localStorage`) or in a `.schematic.json` file you save yourself. Nothing is sent to a server.

## Main controls

| Do | How |
|---|---|
| Switch design | Dropdown at the top; **Reset** restores the built-in copy |
| Open a nested block | Double-click a blue-framed block, or click its corner; **↑ Parent** or the breadcrumb goes back up |
| Move a block | Select tool (`V`), drag it (10 px grid); arrow keys nudge |
| Draw a wire | Wire tool (`W`): click an output pin, optional bend points, then an input pin or a wire; `Esc` cancels |
| Move / delete a wire | Click it, drag a segment or bend squares; `Del` deletes the selected piece |
| Add a label | Label tool (`T`), click, type, Enter |
| New / edit a block | **+ New block**, or click a block and use the **Edit** tab |
| Check the drawing | **Check** panel: missing drivers, width mismatches, unconnected pins, and similar issues |
| Save / open | **Save JSON** (`Ctrl+S`) / **Load JSON**; also **Export SVG / PNG** |
| Undo / redo | `Ctrl+Z` / `Ctrl+Y` |

## Update later

Replace `index.html` in this repo with a new copy of the app and push to `main`. GitHub Pages will republish automatically once it is enabled.
