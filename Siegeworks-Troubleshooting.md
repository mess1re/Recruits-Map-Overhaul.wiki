# Troubleshooting

## Construction will not start

- Hold the blueprint in the off hand and a construction hammer in the main hand.
- Aim at a block rather than empty space.
- Use a support block with a sturdy top face.
- Support at least 40% of the finished machine's footprint.
- Clear entities, blocks and other unfinished machines from its actual bounds.

## A hammer hit is rejected

Right-click the highlighted model section. A hit on another section does not advance construction.

## Loading stops

Remain within nine blocks and keep the required item in the same hand. Death, moving away, changing the item or changing the machine's stage cancels only the active timed action.

## A machine will not move

- Tower Crossbow, Trebuchet and Siege Ladder are stationary.
- Check `playerSpeed`, `horseSpeed` and the corresponding turn settings.
- Draft horses must be saddled, leashed and attached at the hitch.
- A Siege Tower needs at least two active crew by default.
- A machine under dismantling cannot move.

## A weapon will not fire

- Complete every loading stage and wait for winding and recovery.
- Tower Crossbow, Arcballista and an operated Mangonel fire with `Space`.
- Serpentine, Culverin and Mons Meg fire when flint-and-steel priming completes.
- Trebuchet and an unmounted Mangonel fire with empty-hand right-click.
- Hwacha needs at least one loaded rocket before it accepts flint and steel.

## Mantlet controls do not work

Take its rear operator position first. Hold `Space` to raise the shutter, hold `Shift` to lower it and double-tap `Shift` to dismount.

## The Siege Tower bridge will not operate

Stand on the third floor and use an empty hand on the tower. Normal use toggles the bridge; sneak-use cycles the angle preset. The bridge may stop early when it finds a valid supporting surface.

## A machine ignores damage

This is expected for sources denied by its `damageConfig`. Built-in profiles accept vanilla axes, vindicators, explosions and selected Siegeworks projectiles. See [Data Pack Reference](Siegeworks-Data-Pack-Reference#engine-definitions).

## Config changes affect the wrong world

`siegeworks-server.toml` is stored in each world's `serverconfig` directory. Edit the file for the active world while the server is stopped, then restart it.

## Recruits or RTS controls are missing

These integrations are available only in the 1.20.1 Forge build. Villager Recruits supplies crews and the command-screen category; Recruits RTS Command supplies map objects, contextual actions and area-fire zones.
