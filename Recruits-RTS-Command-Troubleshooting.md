# Troubleshooting

## The RTS button is disabled

The addon must be installed on the server. A client-only installation can open the map, but cannot enable command mode.

## A squad is missing

- The group must be active and in the same dimension.
- Its recruits must be alive and loaded.
- Foreign squads are hidden outside friendly sight range when scouting is enabled.
- Recruits operating a registered map object appear as its crew instead of separate unit markers.

## Selection does not work

Only owned units and objects can be selected. Hold `Shift` before left-dragging a selection box. Use `Ctrl` to add or `Alt` to remove.

## A move order is ignored

- The squad must be in the player's current dimension.
- Its center must be within `commandRadiusBlocks` of the player.
- The target must be inside the world border.
- Registered objects only move when their provider exposes a `MOVE` action.

## The face tool does nothing

Choose a formation first. The face order is ignored when formation is set to **None**.

## A fire zone produces no shots

Select recruits holding bows or the crew of a supported siege engine. Siege engines also need an integration that listens for fire-zone orders.

## Enemy health is missing

Health for foreign recruits is hidden by default. Set `strangerHealthVisible=true` in the server config to show it.
