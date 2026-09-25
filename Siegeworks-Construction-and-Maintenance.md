# Construction and Maintenance

## Construction stages

Siegeworks uses Axiomata field construction. Stages follow the explicit order in each blueprint.

- The highlighted model section is the only valid hammer target.
- The complete material kit for a stage is removed on its first accepted hit.
- Later hits advance the same stage without consuming the kit again.
- Drawing quality changes both material totals and hammer work.
- Sneak-right-click clears partial current-stage work first, then removes completed stages and refunds their materials.

See [Axiomata Field Construction](Axiomata-Field-Construction) for placement and undo rules.

## Repair

Right-click a completed machine with a construction hammer to open maintenance.

```text
item cost = ceil(full blueprint item count * missing health ratio)
```

Every blueprint material with a non-zero count costs at least one item whenever repair is needed. Repair restores full durability and damages the hammer once.

Installed Siege Tower leather is included in the repair recipe. Each completed layer adds 50 maximum durability and immediately adds the same amount of current durability when first completed.

## Dismantling

Open maintenance, select **Dismantle**, then attack the empty machine with the construction hammer.

- All passengers must leave first.
- Required hits are half the blueprint's construction work, rounded up.
- Accepted hits have a five-tick cooldown and damage the hammer once.
- Dismantling can be cancelled from maintenance before completion.

```text
refund = floor(full blueprint item count * health ratio * 0.5)
```

Zero-count refunds are omitted. Siege Tower leather is included. To recover installed leather without the dismantling penalty, sneak-right-click the tower with shears.

## Engine damage

Built-in profiles accept explosions, vindicator attacks, vanilla axes and direct Tower Crossbow, Arcballista and Singijeon hits. Tower Crossbow and Arcballista bolts apply a default `0.45` damage multiplier against siege machines. Other ordinary player attacks and projectiles are rejected unless a data pack changes `damageConfig`.

Creative players can remove a machine directly. See [Data Pack Reference](Siegeworks-Data-Pack-Reference#engine-definitions) for damage rules.
