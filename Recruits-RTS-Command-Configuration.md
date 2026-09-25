# Server Configuration

Per-world file:

```text
world/serverconfig/recruitsrtscommand-server.toml
```

Section: `[rts]`

| Key | Default | Range | Effect |
| --- | ---: | ---: | --- |
| `commandRadiusBlocks` | 512 | 32-4096 | Maximum horizontal distance from the player to the selected squad |
| `arrivalDistanceBlocks` | 5.0 | 1-32 | Distance at which a squad advances to its next waypoint |
| `repathIntervalTicks` | 80 | 20-400 | How often normal movement is issued again |
| `continueMoveInCombat` | `true` | boolean | Keep map movement active when recruits enter combat |
| `scoutingEnabled` | `true` | boolean | Hide foreign recruits and objects outside friendly sight range |
| `sightRangeBlocks` | 96 | 8-1024 | Base sight range for the player and owned recruits |
| `strangerHealthVisible` | `false` | boolean | Show health for recruits owned by other players or patrols |

Minecraft runs at 20 ticks per second. Restart the world or server after editing the file.
