# Troubleshooting

## Construction will not start

- Hold the blueprint in the off hand and a construction hammer in the main hand.
- Aim at a block rather than empty space.
- Use a support block with a sturdy top face.
- Support at least 40% of the finished machine's footprint.
- Clear blocks, entities and unfinished machines from the preview.

## A hammer hit is rejected

Right-click the highlighted model section. A hit on another section does not advance construction.

## Loading stops

Remain within nine blocks and keep the required item in the same hand. Death, moving away, changing the item or changing the machine's stage cancels only the active timed action.

## A machine will not move

- Tower Crossbow, Trebuchet and Siege Ladder are stationary.
- Check the speed and turn settings for player and horse movement.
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

The machine's `damageConfig` controls what can hurt it. By default, axes, vindicators, explosions and some Siegeworks projectiles work. See [Data Pack Reference](Siegeworks-Data-Pack-Reference#engine-definitions).

## Config changes affect the wrong world

`siegeworks-server.toml` is stored in each world's `serverconfig` directory. Edit the file for the active world while the server is stopped, then restart it.

## Recruits or RTS controls are missing

Recruits integration is only included in the Forge build. Villager Recruits adds crews and siege commands; Recruits RTS Command adds map controls and fire zones. See [RTS Control](Siegeworks-RTS-Control) for its separate range and crew requirements.
