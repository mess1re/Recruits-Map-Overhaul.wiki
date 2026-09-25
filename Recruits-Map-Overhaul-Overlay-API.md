# Recruits Map Overhaul Overlay API

Register a client overlay once during client setup:

```java
WorldMapOverlayRegistry.register(new MyOverlay());
```

Implement only the callbacks the overlay needs:

| Callback | Purpose |
| --- | --- |
| `renderMap` | Draw in map space before UI chrome |
| `renderUi` | Draw screen-space controls |
| `mouseClicked`, `mouseReleased`, `mouseDragged` | Consume pointer input |
| `mouseScrolled`, `mouseMoved` | Handle zoom-like or hover input |
| `keyPressed` | Handle keys while the map is open |
| `isMouseBlockingMap` | Prevent the base map from acting under overlay UI |

`WorldMapView` exposes the screen size, player, map scale and offsets, surface-height lookup and world/screen coordinate conversion.

Return `true` from an input callback only when the overlay consumed that input. Registered overlays run in registration order.
