# Construction and Maintenance

## Construction stages

Siegeworks uses Axiomata field construction. Stages follow the explicit order in each blueprint definition.

- The highlighted position shows where to strike.
- The displayed items are the complete material kit for the current stage.
- That kit is removed on the first accepted hit; later hits advance the same stage without consuming it again.
- Work is accepted only on the current machine section.
- Drawing quality changes both material totals and hammer work.

Sneak-right-click with the hammer to undo construction. Partial current-stage work is cleared and its committed materials are returned first. Repeated use removes completed stages and refunds them. Before the first stage is built, the unfinished machine is removed.

## Repair

Right-click a completed engine with a construction hammer to open maintenance.

Repair cost is calculated from the engine's blueprint and current missing-health ratio:

```text
item cost = ceil(full blueprint item count * missing health ratio)
```

Every material with a non-zero blueprint count costs at least one item when any repair is needed. Repair restores full durability and damages the hammer once.

Installed siege tower leather is included in the repair recipe. A completed layer adds 50 maximum durability but does not restore current durability when installed.

## Dismantling

Open maintenance, select **Dismantle**, then attack the empty engine with the construction hammer.

- All passengers must leave before dismantling starts.
- Required hits are half the blueprint's normal construction work, rounded up.
- Hits have a five-tick cooldown.
- Each accepted hit damages the hammer once.
- Dismantling can be cancelled from the maintenance screen before completion.

The refund depends on current durability:

```text
refund = floor(full blueprint item count * health ratio * 0.5)
```

Items whose calculated refund is zero are omitted.

Siege tower leather is included in the refund calculation. It does not increase the required dismantling hits. To recover the exact materials without the dismantling penalty, sneak-right-click the tower with shears; the upper layer is removed before the lower layer.

## Siege engineer automation

With Villager Recruits installed, the **Siege Commands** category can assign one selected siege engineer to **Repair** or **Dismantle** the targeted engine.

- The engineer must have a construction hammer.
- Repair materials are taken from the engineer inventory, then from its assigned supply container when available.
- Dismantling requires an empty engine.
- **Cancel work** stops the current construction or maintenance assignment.

See [Villager Recruits Compatibility](Siegeworks-Villager-Recruits-Compatibility#engineer-maintenance) for the command workflow.

## Engine damage

By default, siege engines accept explosions, vindicator attacks, attacks made with vanilla axes, and direct hits from Siegeworks ballista bolts. Ballista and arcballista bolts deal 45% of their normal direct damage to siege engines. Ordinary player attacks with other items and other normal projectiles are ignored. Creative players can remove an engine directly.

The accepted damage sources are data-driven; see [Data Pack Reference](Siegeworks-Data-Pack-Reference#engine-definitions).
