# Ammunition and Loading

## Timed loading

Right-click with the requested item. A stage completes only while:

- the same player remains alive and within nine blocks;
- the machine remains on the same loading stage;
- the required item stays in the same hand.

Leaving range or changing the held item cancels only the current timed action. Completed stages remain loaded. Consumables are removed as they are inserted; ramrods and flint and steel lose one durability when their stage completes.

Only one loader can perform a timed stage at once. Supported artillery can also be loaded from its operator seat.

## Loading sequences

| Machine | Sequence |
| --- | --- |
| Serpentine | 7 Black Powder -> Ramrod -> Cannon Ball or up to 16 iron nuggets -> Ramrod -> Flint and Steel |
| Culverin | 5 Black Powder -> Ramrod -> Cannon Ball or up to 12 iron nuggets -> Ramrod -> Flint and Steel |
| Mons Meg | 20 Black Powder -> Ramrod -> Giant Cannon Ball or up to 24 iron nuggets -> Ramrod -> Flint and Steel |
| Tower Crossbow | Tower Crossbow Bolt -> winding |
| Arcballista | Short Tower Crossbow Bolt -> winding |
| Mangonel | stone, Incendiary Projectile, Stone Grapeshot or saddle/living payload -> winding |
| Trebuchet | stone, Incendiary Projectile or Stone Grapeshot -> winding |
| Hwacha | 1-70 Singijeons or Explosive Singijeons -> Flint and Steel |

## Ammunition effects

| Ammunition | Used by | Effect |
| --- | --- | --- |
| Cannon Ball | Serpentine, Culverin | Kinetic penetration, block damage and impact shock |
| Giant Cannon Ball | Mons Meg | Highest mass, penetration and shock radius; heavy terminal blast |
| Iron nuggets | All three guns | Variable-size short-range pellet volley |
| Tower Crossbow Bolt | Tower Crossbow | Heavy kinetic bolt with high penetration |
| Short Tower Crossbow Bolt | Arcballista | Faster, lighter bolt |
| Supported stone block | Mangonel, Trebuchet | Uses the loaded block as the projectile texture and damages terrain |
| Stone Grapeshot | Mangonel, Trebuchet | 48-64 stone pellets in a wide volley |
| Incendiary Projectile | Mangonel, Trebuchet | Spreads fire at impact |
| Singijeon | Hwacha | Rocket-assisted direct projectile |
| Explosive Singijeon | Hwacha | Direct hit followed by a small blast and fire |

Supported stone blocks are stone, cobblestone, mossy cobblestone, deepslate, cobbled deepslate, blackstone, andesite, diorite, granite, tuff, calcite and dripstone block.

## Fire arrows

Fire Arrows work as bow ammunition and launch at 70% of normal arrow velocity. If the shooter carries flint and steel anywhere in the inventory, the arrow burns for 20 seconds.

## Shot power

Tower Crossbow, Arcballista, Mangonel and Trebuchet store a power value from `0.2` to `1.1`.

```text
velocity in blocks/tick = projectileSpeed / 20 * shotPower
```

Higher power changes range and the speed-dependent parts of penetration, entity damage, shock and explosion strength.

## Crafting outputs

| Output | Recipe summary |
| --- | --- |
| 4 Black Powder | 1 gunpowder + 2 charcoal |
| 1 Cannon Ball | 4 iron ingots in a 2x2 square |
| 1 Giant Cannon Ball | 9 iron ingots |
| 1 Stone Grapeshot | Cobblestone surrounded on four sides by rope |
| 2 Short Tower Crossbow Bolts | Iron nugget, stick, feather vertically |
| 1 Tower Crossbow Bolt | Iron ingot, stick, feather vertically |
| 4 Singijeons | Paper, stick, iron nugget and gunpowder |
| 4 Explosive Singijeons | 4 Singijeons and 1 Black Powder |

Use a recipe viewer for the remaining component and ammunition recipes.
