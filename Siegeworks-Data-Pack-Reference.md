# Data Pack Reference

Siegeworks loads engine and projectile profiles from server data packs. Files with the same namespace and path override lower-priority resources after `/reload`.

## Engine definitions

```text
data/<namespace>/definitions/siege_engines/<engine_id>.json
```

Example:

```json
{
  "baseDamage": 95.0,
  "projectileSpeed": 155.0,
  "accuracyMultiplier": 0.06,
  "scattershot": {
    "capacity": 16,
    "minPellets": 1,
    "maxPellets": 16,
    "pelletsPerLoadedItemMin": 2,
    "pelletsPerLoadedItemMax": 3,
    "spreadDegrees": 5.5,
    "baseDamagePerPellet": 57.5
  },
  "damageConfig": {
    "entityDamageSources": {
      "siegeworks:tower_crossbow_bolt_projectile": true,
      "minecraft:vindicator": true,
      "*": false
    },
    "itemDamageSources": {
      "minecraft:iron_axe": true,
      "*": false
    },
    "damageTypeSources": {
      "projectile": false,
      "explosion": true,
      "*": false
    },
    "entityDamageMultipliers": {
      "siegeworks:tower_crossbow_bolt_projectile": 0.45,
      "*": 1.0
    }
  }
}
```

| Field | Missing-field default | Meaning |
| --- | ---: | --- |
| `baseDamage` | 25 | Base projectile or melee damage |
| `projectileSpeed` | 140 | Launch speed in blocks per second |
| `accuracyMultiplier` | 1.2 | Random-spread scale; lower is more accurate |
| `scattershot` | built-in generic profile | Capacity, pellet count, spread and pellet damage |
| `damageConfig` | built-in default rules | Sources allowed to damage the machine |

Scattershot rules require positive capacity and pellet counts; maximum values cannot be below their corresponding minimum values.

Damage maps check an exact ID first, then `*`. Supported damage-type keys are `projectile` and `explosion`. `entityDamageMultipliers` scales accepted direct damage but does not make a denied source valid.

Built-in engine IDs are `serpentine`, `culverin`, `mons_meg`, `tower_crossbow`, `arcballista`, `mangonel`, `trebuchet`, `battering_ram`, `mantlet`, `siege_tower`, `siege_ladder` and `hwacha`.

Movement and timing belong to [Server Configuration](Siegeworks-Server-Configuration), not these profiles.

## Projectile physics profiles

```text
data/<namespace>/definitions/projectile_physics/<projectile_entity_id>.json
```

```json
{
  "mass": 52.0,
  "penetration": 0.95,
  "drag": 0.0015,
  "impactFuse": false,
  "blockCostMultiplier": 1.0,
  "blockDamageMultiplier": 1.1,
  "energyLossMultiplier": 0.56,
  "armorPiercing": 0.32,
  "entityDamageMultiplier": 1.3,
  "shockRadius": 3.3,
  "shockDamageMultiplier": 1.0,
  "baseExplosionPower": 0.0,
  "speedExplosionScale": 0.15,
  "shrapnelFragments": 0,
  "shrapnelRadius": 0.0,
  "shrapnelDamage": 0.0
}
```

| Field | Default | Meaning |
| --- | ---: | --- |
| `mass` | 40 | Kinetic-energy mass term; must be greater than zero |
| `penetration` | 0.65 | Converts energy to penetration budget |
| `drag` | 0.0015 | Velocity fraction removed each tick |
| `impactFuse` | `false` | Detonate instead of kinetic continuation |
| `blockCostMultiplier` | 1 | Scales penetration cost |
| `blockDamageMultiplier` | 1 | Scales impact block damage |
| `energyLossMultiplier` | 2 | Energy removed by penetration cost |
| `armorPiercing` | 0 | Armor-compensation scale |
| `entityDamageMultiplier` | 1 | Base entity-damage scale |
| `shockRadius` | 3 | Base impact-shock radius |
| `shockDamageMultiplier` | 0.75 | Shock damage scale |
| `baseExplosionPower` | 0 | Base impact explosion power |
| `speedExplosionScale` | 0.15 | Impact-speed contribution to explosion power |
| `shrapnelFragments` | 0 | Fragment trace count |
| `shrapnelRadius` | 0 | Fragment reach |
| `shrapnelDamage` | 0 | Maximum fragment damage |

The filename must match the projectile entity path, for example `cannon_ball.json` for `siegeworks:cannon_ball`.

## Blueprints

Siegeworks construction definitions use the [Axiomata Blueprint Data](Axiomata-Blueprint-Data) format:

```text
data/siegeworks/blueprints/*.json
```

Every drawing-table entry also needs a matching [drawing outline](Axiomata-Drawing-Outlines).
