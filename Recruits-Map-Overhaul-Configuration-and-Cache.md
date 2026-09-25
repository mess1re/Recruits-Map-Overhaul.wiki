# Recruits Map Overhaul Configuration and Cache

## Client config

File:

```text
config/recruitsmapoverhaul-client.toml
```

Section: `[map]`

| Key | Default | Meaning |
| --- | --- | --- |
| `playerArrowStyle` | `OVERHAULED` | `OVERHAULED` or the original Recruits `VANILLA` icon |
| `showCoordinates` | `true` | Show X/Y/Z in the bottom readout |
| `showFpsOverlay` | `true` | Show map FPS in the upper-right corner |

## Terrain cache

Cached map tiles are stored under:

```text
<game directory>/recruits/worldmap/<world-or-server-id>/
```

Singleplayer worlds and multiplayer servers receive separate generated IDs. Base tiles are PNG files; lower-detail overview levels are stored in versioned subdirectories.

Deleting one cache directory only forces that world or server map to be rebuilt from terrain the client sees again. It does not modify the world.
