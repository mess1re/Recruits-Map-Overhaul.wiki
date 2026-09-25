# Orders

## Movement

Right-clicking terrain replaces the current route. Hold `Shift` to add waypoints instead. The route is drawn on the map.

Orders only work in the commander's current dimension and while the selected squad is within the server's command radius. The target must also be inside the world border.

## Formations

Available formations are line, square, triangle, hollow circle, hollow square, V, circle and movement formation. Select **None** to use normal Recruits movement.

- **Tight** reduces formation spacing by 50%.
- **Hold formation** keeps recruits in their assigned places after forming.
- The face tool (`R`) turns the selected formation without moving it. It requires a formation other than **None**.

## Attack

1. Select your recruits.
2. Right-click another squad or map object.
3. Choose **Attack**.

Allied units and factions covered by a treaty cannot be attacked. Melee recruits pursue their assigned targets; ranged recruits stop at firing distance.

## Behaviour

The command bar can change the selected recruits' aggression, ranged-fire permission and shield state.

| Setting | Options |
| --- | --- |
| Aggression | Neutral, Aggressive, Raid, Passive |
| Ranged fire | Fire at will, Hold fire |
| Shields | Raised, Lowered |

`H` cancels the active route and halts the selection when it includes a recruit. For an object-only selection, use **Halt** on the command bar.

## Strategic fire

Select bow users or the crew of a supported siege engine, enable the fire-zone tool with `F`, then right-drag a zone. Bow users receive points inside the selected shape. Nomads advance toward its center. Integrated siege engines receive the whole zone.

Right-drag a zone to move it. Right-click it to select its assigned units. Use **Cease fire** on the command bar or `Alt` + left-click the zone to stop fire. `K` is the shortcut when at least one recruit is selected.

## Map objects

Other mods can place controllable objects on the map. Left-click an owned object to select it; right-click it to open the actions supplied by that mod. Objects may support movement, queued movement, halt, crew orders or actions that require a target point.

Siegeworks uses this system for siege engines, crews, artillery zones and carried ladders. Its machine-specific actions and range rules are listed in [Controlling Siegeworks from the RTS Map](Siegeworks-RTS-Control).

## Map visibility

Your own recruits and objects are always visible. With scouting enabled, other players' and patrol units only appear near you or your recruits.

- Normal sight range uses `sightRangeBlocks`.
- Mounted recruits see 1.5 times farther.
- Scouts see 2.5 times farther.
- Other players' recruit health is hidden unless `strangerHealthVisible` is enabled.

Object strips and infantry dots use Recruits diplomacy colors: green for yours, cyan for allies, yellow for neutral and red for enemies. Ranged dots are gold and cavalry dots are blue.
