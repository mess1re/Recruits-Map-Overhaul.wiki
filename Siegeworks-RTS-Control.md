# Controlling Siegeworks from the RTS Map

Siegeworks machines and carried ladders appear as map objects when Villager Recruits and Recruits RTS Command are installed with the Forge build of Siegeworks.

## Range and ownership

- Siegeworks sends machines within 512 blocks of the player to the map.
- Machine actions are accepted only while the player is within 200 blocks of the machine.
- The 200-block Siegeworks limit is separate from `commandRadiusBlocks` in the RTS server config.
- Only machines owned or deployed by you can be selected for routes. Visible foreign machines can be attacked by selected recruits, but their condition is hidden.

An owned marker shows the operator, condition, operating state and current route. Siege Towers also show how many recruits are inside and how many are pushing. A gray pip means that the machine has no operator; a yellow pip means that an operated machine is still working rather than ready.

## Assign a crew

1. Select the recruits that should work the machine.
2. Right-click the machine marker.
3. Choose **Man it**.

A Siege Engineer takes the controls. Other selected recruits fill available pushing positions, interior seats or the saddles of attached draft horses. Engineers are considered first, then the nearest eligible recruits.

**Get off** removes the commandable crew tied to the machine, including its operator, pushers, draft riders and recruits still walking toward it. If they have not boarded yet, the same action appears as **Call them back**.

## Movement

Left-click an owned mobile machine, then right-click terrain to replace its route. Hold `Shift` while right-clicking to append a waypoint. A route can contain up to 16 points. Use **Halt** on the command bar to clear the route, stop the operator and order the weapon to hold fire. The `H` shortcut does the same when the selection also contains a recruit.

If the machine has no operator, a movement order assigns the nearest free Siege Engineer automatically. That engineer does not have to be selected. The commander must remain online and the engineer must remain commandable. A route expires if its next waypoint is not reached within five minutes and is not saved across a server restart.

| Machine | Map movement | Fire control | Selectable ammunition | Extra actions |
| --- | --- | --- | --- | --- |
| Serpentine | Yes | Yes | — | — |
| Culverin | Yes | Yes | — | — |
| Mons Meg | Yes | Yes | — | — |
| Tower Crossbow | No | Yes | — | — |
| Arcballista | Yes | Yes | — | — |
| Mangonel | Yes | Yes | Auto, Standard, Incendiary | — |
| Trebuchet | No | Yes | Auto, Standard, Incendiary | — |
| Hwacha | Yes | Yes | Auto, Standard, Explosive | — |
| Battering Ram | Yes | No artillery controls | — | — |
| Mantlet | Yes | No | — | Shutter up or down |
| Siege Tower | Yes | No | — | Crew, passengers and bridge policy |
| Siege Ladder | No | No | — | Pick up and place |

Tower Crossbows, Trebuchets and Siege Ladders have no map movement action. Setting a machine's `playerSpeed` to `0` also removes that action.

## Artillery

An artillery machine needs a commanded Siege Engineer at its controls before its fire or ammunition options become available.

- **Fire at will** searches for visible hostile targets.
- **Hold fire** stops the current automated attack and keeps an already loaded shot.
- **Auto** uses compatible ammunition from the available supplies.
- **Standard**, **Incendiary** and **Explosive** restrict loading to the selected type.

The engineer loads from its own inventory first, followed by its assigned supply container if that container is within 48 blocks of the machine.

### Fire zones

Select a recruit, then hold `Ctrl` or `Shift` and left-click the artillery so both remain selected. Press `F`, then right-drag a circle, oval or rectangle. The machine's operator receives the complete zone rather than a single point. Siegeworks samples positions inside it and fires only when it finds a reachable trajectory.

The RTS map limits a drawn radius to 48 blocks on each axis. Siegeworks then applies `[integrations.recruits].maxFireZoneRadius`; its default of 64 does not enlarge the map tool, but a lower value further restricts the zone.

Move a zone by right-dragging it. Use **Cease fire** on the command bar or `Alt` + left-click the zone to clear it. The `K` shortcut also works when the selection contains a recruit.

## Siege Tower

**Man it** assigns an engineer to drive and uses the remaining selected recruits as pushers, passengers or draft riders. By default the tower needs at least two active crew members to move, and reaches full configured speed with six.

- **Return** calls assigned recruits back aboard.
- **Unload** lowers the bridge and sends interior passengers across it when there is a safe surface. Otherwise they leave at the foot of the tower.
- **Bridge: down** keeps the bridge down while stationary. It still closes for movement.
- **Bridge: up** keeps it raised.
- **Bridge: driver's judgement** raises it while moving and lowers it on arrival.

Bridge policy requires a commanded engineer at the controls.

## Mantlet

Use **Shutter: up** to let recruits fire from behind the shield and **Shutter: down** to protect them while moving. The Mantlet still needs an engineer to follow a map route.

## Siege Ladder

1. Select an available recruit.
2. Right-click an owned, unused Siege Ladder and choose **Carry it off**.
3. Select the recruit's carried-ladder marker and right-click it.
4. Choose **Set it against**, then click the solid block that should support the ladder.

A non-engineer is preferred when several selected recruits can carry it. The relocated ladder keeps its section count, condition and custom name. Placement needs a solid support block, free space above it and permission to use the location.

## Repair and dismantling

Select a free Siege Engineer carrying a Construction Hammer, right-click the machine and choose **Repair** or **Dismantle**.

- Repair is disabled at full condition. Materials come from the engineer, then an assigned supply container within 48 blocks.
- Dismantling requires the machine to be empty. Returned materials go to the supply container first, then the engineer.
- **Call off the work** appears while an engineer is repairing or dismantling that machine.

## RTS map and Recruits command screen

The two interfaces do not expose exactly the same commands.

| RTS map | Villager Recruits **Siege Commands** |
| --- | --- |
| Machine markers, condition and routes | Direct commands while looking at a machine or block |
| Multi-point movement and halt | Build from a blueprint |
| Circle, oval and rectangle fire zones | Attack one block position |
| Carried-ladder markers | Assign a supply container |

Crew, leave or return, bridge, shutter, fire policy, ammunition, ladder relocation, repair and dismantling are available through both interfaces where the target machine supports them.
