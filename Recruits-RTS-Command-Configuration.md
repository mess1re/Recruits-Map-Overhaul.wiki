# Recruits RTS Command Server Configuration

Per-world file:

```text
world/serverconfig/recruitsrtscommand-server.toml
```

Section: `[rts]`

| Key | Default | Range | Meaning |
| --- | ---: | ---: | --- |
| `commandRadiusBlocks` | 512 | 32–4096 | Maximum horizontal command distance from player to squad anchor |
| `arrivalDistanceBlocks` | 5.0 | 1–32 | Squad-centre distance that advances a queued route |
| `repathIntervalTicks` | 80 | 20–400 | Interval for reissuing active movement paths |
| `continueMoveInCombat` | `true` | boolean | Keep map movement active during combat |
| `scoutingEnabled` | `true` | boolean | Hide foreign recruits unless seen by the player or owned units |
| `sightRangeBlocks` | 96 | 8–1024 | Scouting visibility range |
| `strangerHealthVisible` | `false` | boolean | Send foreign-recruit health to the map |

Minecraft runs at 20 ticks per second. Restart the world or server after editing the file.
