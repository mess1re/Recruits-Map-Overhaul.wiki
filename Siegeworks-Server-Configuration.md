# Server Configuration

The per-world config is:

```text
world/serverconfig/siegeworks-server.toml
```

Durations are ticks; 20 ticks equal one second. Stop the server before editing the file, then restart it.

## Movement

Every `[engines.<id>.movement]` section contains:

| Key | Meaning | Range |
| --- | --- | ---: |
| `playerSpeed` | Maximum forward speed under direct control | 0-10 |
| `horseSpeed` | Maximum forward speed while horse-drawn | 0-10 |
| `playerAcceleration` | Direct-control acceleration per tick | 0-10 |
| `horseAcceleration` | Horse-drawn acceleration per tick | 0-10 |
| `playerDeceleration` | Direct-control braking per tick | 0-10 |
| `horseDeceleration` | Horse-drawn braking per tick | 0-10 |
| `reverseSpeedMultiplier` | Reverse maximum as a fraction of forward speed | 0-1 |
| `playerTurnDegreesPerTick` | Direct-control steering rate | 0-180 |
| `horseTurnDegreesPerTick` | Horse-drawn steering rate | 0-180 |

`[movement].geometryTerrainCollision` defaults to `true`. It uses authored model geometry when moving large machines past terrain; disabling it falls back to bounding-box movement.

## Default speed and recovery

`recoveryTicks` is stored under `[engines.<id>.operation]`. Loading cannot begin during recovery.

| Engine ID | Player speed | Horse speed | Recovery |
| --- | ---: | ---: | ---: |
| `serpentine` | 0.045 | 0.19 | 105 |
| `culverin` | 0.065 | 0.23 | 75 |
| `mons_meg` | 0.018 | 0.11 | 600 |
| `tower_crossbow` | 0 | 0 | 95 |
| `arcballista` | 0.075 | 0.21 | 48 |
| `mangonel` | 0.055 | 0.17 | 10 |
| `trebuchet` | 0 | 0 | 60 |
| `battering_ram` | 0.03 | 0.09 | 80 |
| `mantlet` | 0.085 | 0.21 | 0 |
| `siege_tower` | 0.022 | 0.12 | 0 |
| `siege_ladder` | 0 | 0 | 0 |
| `hwacha` | 0.055 | 0.19 | 100 |

Battering Ram recovery has a minimum of 80 ticks. Serpentine and Culverin use a 60-tick minimum, Mangonel 4 and Trebuchet 16 so fixed animation events can complete.

## Loading durations

Settings are under `[engines.<id>.operation.loading]`.

| Engine | Defaults |
| --- | --- |
| Serpentine | `powderTicks=115`, `ramChargeTicks=82`, `ammunitionTicks=80`, `ramProjectileTicks=70`, `primingTicks=30` |
| Culverin | `powderTicks=90`, `ramChargeTicks=65`, `ammunitionTicks=65`, `ramProjectileTicks=55`, `primingTicks=25` |
| Mons Meg | `powderTicks=190`, `ramChargeTicks=145`, `ammunitionTicks=160`, `ramProjectileTicks=130`, `primingTicks=50` |
| Tower Crossbow | `boltTicks=115`, `windingTicks=100` |
| Arcballista | `boltTicks=72`, `windingTicks=60` |
| Mangonel | `stoneTicks=95`, `fireProjectileTicks=105`, `windingTicks=170` |
| Trebuchet | `stoneTicks=150`, `fireProjectileTicks=165`, `windingTicks=320` |
| Hwacha | `rocketTicks=10`, `primingTicks=24` |

`rocketTicks` is the interval between inserted rockets. Winding durations also scale their reload animations.

## Siege Tower crew

Settings are under `[engines.siege_tower.crew]`.

| Key | Default | Meaning |
| --- | ---: | --- |
| `minimumCrew` | 2 | Active crew required before movement starts; the driver counts |
| `fullSpeedCrew` | 6 | Active crew required for full configured player speed |
| `minimumCrewSpeedMultiplier` | 0.30 | Speed fraction at minimum crew |

The tower has one driver and five pushing positions. Speed scales linearly between minimum and full crew.

## Deployment limits

`[rules.deploymentLimits]` contains one entry for every machine ID in the speed table. Limits apply per scoreboard team; players without a team are counted separately. `0` means unlimited.

## Block debris

| Key | Default | Range |
| --- | ---: | ---: |
| `[performance.blockDebris].enableFlyingBlockDebris` | `true` | boolean |
| `[performance.blockDebris].maxFlyingBlockDebrisPerTick` | 32 | 0-512 |

Disabling debris does not change trajectories, penetration, damage or block destruction.

## Recruits integration

`[integrations.recruits].maxFireZoneRadius` defaults to `64` and accepts `1-256`. It applies only when the optional 1.20.1 Recruits integration is active.
