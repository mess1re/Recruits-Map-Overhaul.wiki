# Recruits Map Overhaul Controls

| Input | Action |
| --- | --- |
| Left-drag empty map | Pan |
| Mouse wheel | Zoom around the pointer |
| `WASD` or arrow keys | Pan |
| `+` / `-` | Zoom at screen centre |
| `C` | Centre on the player |
| `R` | Reset zoom |
| Right-click | Open the Recruits context menu at the selected position |
| `Esc` | Close a popup or the map |

## Routes

- Select an existing route from the route list or create a new one.
- Add waypoints through the map context menu.
- Left-drag a waypoint to move it. The new position is accepted only in explored, currently loaded terrain.
- Open a waypoint or route popup to rename or remove it.

## Admin teleport

The original Recruits teleport context action remains permission-controlled. The overhaul centres X/Z coordinates and resolves a surface Y when the chunk is available. For an unloaded destination it first teleports above the target, then corrects the height after the chunk loads.
