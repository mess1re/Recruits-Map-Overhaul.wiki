# Developer API

The API can add map objects, listen for fire-zone orders or draw another overlay on the Recruits map.

## Registration

```java
RecruitsRTSCommandApi.registerObjectProvider(provider);
RecruitsRTSCommandApi.registerOrderListener(listener);
WorldMapOverlayRegistry.register(overlay); // client only
```

Register object providers and order listeners during common setup. Register overlays only on the client.

## Map objects

Implement `MapObjectProvider` and return a `MapObjectSnapshot` from `collect(ServerPlayer)`.

| Field | Use |
| --- | --- |
| `id` | Stable object UUID |
| `icon` | Texture, smoothly filtered drawing or item icon |
| `ownerId` | Owner UUID; may be `null` |
| `position`, `dimension` | Current map position |
| `condition` | `0-100`, or `CONDITION_UNKNOWN` |
| `pipColor` | Optional ARGB marker; use `NO_PIP` to hide it |
| `lines` | Display text; the first line is the action-menu title |
| `actions` | Current actions; usually supplied through `actionsFor` |
| `route` | Waypoints drawn from the object's current position |
| `crew` | Recruit UUIDs operating or riding the object |
| `orders` | Map from `MapOrder` to the provider's action IDs |

`MapIcon.sprite`, `MapIcon.drawing` and `MapIcon.item` create the supported icon types.

Use the `orders` map to support the standard controls:

```java
Map.of(
    MapOrder.MOVE, "example:move",
    MapOrder.MOVE_APPEND, "example:move_append",
    MapOrder.HALT, "example:halt"
)
```

`MOVE_APPEND` is optional. If it is missing, queued movement uses the normal `MOVE` action.

## Object actions

Return selection-dependent actions from `actionsFor`. Handle them in `performAt`. A provider must ignore object IDs it does not own because action callbacks are sent to every registered provider.

| Factory | Result |
| --- | --- |
| `MapObjectAction.of` | Clickable action |
| `MapObjectAction.blocked` | Disabled action with a reason |
| `MapObjectAction.at` | Asks the player to choose a map position |
| `MapObjectAction.blockedAt` | Disabled point action |
| `MapObjectAction.option` | One value in a cycling option group |
| `MapObjectAction.blockedOption` | Disabled value in an option group |

The server rebuilds the visible object and offered actions before running an action. Providers must still check ownership, range and object state in `performAt`.

## Fire-zone listener

Implement `MapOrderListener` to receive `areaFireOrdered` and `areaFireCleared`. `MapFireZone` contains the center, X/Z radii and shape. `contains` tests whether an offset lies inside it.

## Map overlays

Implement `WorldMapOverlay` for custom rendering or input. `renderMap` runs before `renderUi`. Return `true` from a mouse or keyboard method to consume that event.

`WorldMapView` exposes screen size, zoom, map offsets, coordinate conversion, surface-height lookup and panning.
