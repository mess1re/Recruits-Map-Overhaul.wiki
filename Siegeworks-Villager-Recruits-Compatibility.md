# Recruits Integrations

Recruits integration is available in the Forge build. It is not included in the NeoForge build.

## Villager Recruits command screen

When Villager Recruits is installed, its command screen gains a **Siege Commands** category.

### Crew and movement

- **Man it** assigns a siege engineer to the controls and fills available pushing, draft or interior positions from the selected groups.
- **Leave engine** removes selected operators, pushers, passengers and draft riders from their assigned machine.
- **Return** sends selected recruits back to their assigned machine.
- Siege Tower commands can board, unload, return and force the bridge down, up or automatic.
- Mantlet commands raise or lower the shutter.

### Artillery

| Command | Effect |
| --- | --- |
| **Attack position** | Repeatedly engage the targeted block position |
| **Stop attack** | Hold fire and keep the current load |
| **Fire at will** | Automatically engage visible hostile targets |
| **Ammo: Auto** | Use the first compatible ammunition available |
| **Standard** | Use stone in a Mangonel or Trebuchet, or normal Singijeons in a Hwacha |
| **Explosive** | Use Explosive Singijeons in a Hwacha |
| **Incendiary** | Use Incendiary Projectiles in a Mangonel or Trebuchet |

An engineer checks its inventory first, then its assigned supply container. The container must remain loaded and within 48 blocks of the machine.

### Construction and maintenance

1. Hold a Siegeworks blueprint in the off hand.
2. Select a group containing a free siege engineer with a construction hammer.
3. Aim at the build position and choose **Build**.

One blueprint assigns one engineer and starts construction. Materials are taken from the engineer first, then from the assigned supply container.

To assign a supply container, select the engineers, aim at a chest or another inventory and choose **Set supplies**. The same container supplies construction, repairs and automated loading while it remains within 48 blocks of the work.

**Repair**, **Dismantle** and **Cancel work** use the same material, refund and empty-machine rules as manual maintenance.

### Siege ladders

Recruits use deployed ladders when their target is above or below them. Traffic is queued by direction. **Pick up ladder** assigns a free recruit to carry an unused ladder; **Place ladder** keeps its section count, durability and name.

## Recruits RTS Command

Recruits RTS Command adds machine markers, routes, crew actions and artillery zones to the tactical map. See [Controlling Siegeworks from the RTS Map](Siegeworks-RTS-Control) for the complete controls and per-machine support.
