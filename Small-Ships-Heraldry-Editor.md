# Small Ships Heraldry Editor

## Modes

| Mode | Use |
| --- | --- |
| Paint | Brush, eraser, colour picker, fill and rectangular selection |
| Parts | Select, isolate or hide sail elements |
| View | Front/back/left/right views and camera reset |

## Shortcuts

| Key | Action |
| --- | --- |
| `B` / `E` / `I` / `F` / `M` | Brush / eraser / picker / fill / selection |
| `Ctrl+Z` / `Ctrl+Y` | Undo / redo |
| `Ctrl+C` / `Ctrl+X` / `Ctrl+V` | Copy / cut / paste selection |
| `Delete` | Clear selected pixels |
| Arrow keys | Move a pasted fragment by one pixel |
| `Shift` + arrow keys | Move a pasted fragment by eight pixels |
| `Enter` / `Esc` | Apply / cancel paste |
| `1` ... `5` | Select sail construction stage |
| `[` / `]` | Previous/next preview ship type |
| `G` | Toggle grid |
| `L` | Open local library |
| `F1` | Open the in-editor guide |

Right-drag rotates the preview, `Shift` + right-drag pans it and the mouse wheel zooms. Middle-drag also pans.

## Local pattern library

The library stores `.sshpattern` files in:

```text
<game directory>/smallshipsheraldry/patterns/
```

Patterns can be saved, loaded, renamed or deleted. Dropping valid `.sshpattern` files onto the library imports them. Library files are local and are not installed on a ship until a pattern item is printed.
