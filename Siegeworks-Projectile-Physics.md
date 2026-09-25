# Projectile Physics

Profiles are server data. See [Data Pack Reference](Siegeworks-Data-Pack-Reference#projectile-physics-profiles) for the JSON format.

## Motion

Engine `projectileSpeed` is measured in blocks per second.

```text
initial speed = projectileSpeed / 20 * shotPower
velocity after each tick = velocity * max(0, 1 - drag)
```

Default siege-projectile gravity is `0.05` blocks/tick squared. Tower Crossbow bolts use `0.032`; Arcballista bolts use `0.026`.

## Penetration

```text
kinetic energy = 0.5 * max(0.01, mass) * speed^2
penetration power = kinetic energy * max(0, penetration)
```

A block is penetrated only when the remaining penetration power covers its hardness-, blast-resistance- and material-based cost. The projectile then loses energy according to the distance travelled through that block. Unbreakable blocks have infinite cost.

Living-entity cost depends on body size, armor and armor toughness. A projectile that exits a block or entity keeps its reduced speed and scales stored base damage by the same speed ratio.

## Entity damage

```text
speed multiplier = clamp(0.78 + log1p(speed) * 0.24, 0.65, 1.75)
raw damage = baseDamage * entityDamageMultiplier * speed multiplier
```

`armorPiercing` interpolates between normal post-armor damage and the unarmored result. Siege machines receive structural impact damage instead of living-entity armor handling.

When friendly fire is disabled, projectiles ignore allied entities and siege machines deployed by the operator's team.

## Shock, explosions and structural damage

Shock radius and damage scale logarithmically with impact speed. `impactFuse=true` detonates on impact instead of attempting kinetic continuation. Explosions use distance and line-of-sight exposure; shrapnel fields control the secondary fragment burst.

Impacts and the Battering Ram can accumulate damage on a block without destroying it immediately:

```text
progress += damageFactor / blockHardness
```

Break stages are shown from 0 through 9 and the block breaks at `1.0`. Records expire over time and clear when the block state changes.

## Built-in profiles

| Projectile | Mass | Penetration | Drag | Block damage | Entity damage | Shock radius | Explosion |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Arcballista bolt | 16 | 0.85 | 0.0007 | 0.25 | 1.10 | 0 | 0 |
| Tower Crossbow bolt | 28 | 1.25 | 0.0009 | 0.45 | 1.35 | 0 | 0 |
| Cannon Ball | 52 | 0.95 | 0.0015 | 1.10 | 1.30 | 3.3 | 0 |
| Giant Cannon Ball | 220 | 1.55 | 0.0020 | 1.60 | 1.43 | 6.3 | 3.8 |
| Scattershot pellet | 1.5 | 0.06 | 0.0060 | 0.08 | 0.90 | 0 | 0 |
| Mangonel projectile | 60 | 0.35 | 0.0030 | 0.80 | 1.55 | 4.9 | 1.0 |
| Trebuchet projectile | 90 | 0.55 | 0.0025 | 1.90 | 1.50 | 5.7 | 2.6 |
| Singijeon | 1.2 | 0.08 | 0.0015 | 0 | 1.10 | 3.2 | 0 |

Physical debris has a shared per-world, per-tick budget and is visual only. See [Server Configuration](Siegeworks-Server-Configuration#block-debris).
