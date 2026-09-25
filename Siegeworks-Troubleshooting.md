# Troubleshooting

## Construction will not start

- Use a blueprint in the off hand and a construction hammer in the main hand.
- Aim at a block, not empty space.
- Ground construction needs a sturdy top face on the targeted support block and support under at least 40% of the finished engine's footprint.
- Clear the finished engine's actual bounds.
- Move entities and other unfinished machines out of those bounds.

## Construction says to strike the highlighted part

Right-click the current highlighted machine section. Hits on another section are rejected.

## Loading stops

Stay within nine blocks and keep the required item in the same hand until the timed stage ends. Death, changing the engine stage or moving too far cancels the current action.

## An engine will not move

- Ballista, trebuchet and siege ladder are stationary by default.
- Check that `playerSpeed` or `horseSpeed` and the corresponding turn rate are above zero in `siegeworks-server.toml`.
- A horse must be saddled and attached with a lead.
- A braced mantlet cannot be moved.
- An engine being dismantled cannot be operated.

## A weapon will not fire

- Complete every loading stage in order.
- Wait for both winding and cooldown to finish.
- Ballista and arcballista fire with `Space` while mounted.
- Cannon, Mons Meg and ribauldequin fire when the flint-and-steel priming stage completes.
- Mangonel and trebuchet fire with empty-hand right-click after winding.

## The siege tower bridge will not operate

Only an interior passenger on the third floor can open, close or change the bridge preset. Use `Space` to climb floors. Exit onto the bridge is performed from the second floor after the bridge is open.

## An engine ignores damage

This is expected for sources not allowed by its `damageConfig`. Built-in definitions accept vanilla axes, vindicators and explosions. Use a data pack to change the accepted sources.

## Config changes affect the wrong world

`siegeworks-server.toml` is stored in each world's `serverconfig` directory. Edit the file for the active world, preferably while the server is stopped, then restart it.
