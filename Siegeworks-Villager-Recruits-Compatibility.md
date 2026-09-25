# Recruits Integrations

The 1.20.1 Forge build can integrate with Villager Recruits and Recruits RTS Command. These integrations are not included in the 1.21.1 NeoForge build.

## Villager Recruits command screen

When Villager Recruits is installed, its command screen gains a **Siege Commands** category.

### Crew and movement

- **Man it** assigns a siege engineer to the controls and fills available pushing, draft or interior positions from the selected groups.
- **Leave engine** removes selected engineers and pushers from their assigned machine.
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
| **Standard** | Use solid shot or stone ammunition |
| **Explosive** | Use explosive ammunition |
| **Incendiary** | Use incendiary ammunition |

An engineer checks its inventory first, then its assigned supply container. The container must remain loaded and within 16 blocks of the machine.

### Construction and maintenance

1. Hold a Siegeworks blueprint in the off hand.
2. Select a group containing a free siege engineer with a construction hammer.
3. Aim at the build position and choose **Build**.

One blueprint assigns one engineer and places the real machine in its unfinished Axiomata state. Materials come from the engineer inventory, then the assigned supply container.

**Repair**, **Dismantle** and **Cancel work** use the same material, refund and empty-machine rules as manual maintenance.

### Siege ladders

Recruits automatically route across deployed ladders when an order requires a meaningful height change. Traffic is queued by direction. **Pick up ladder** assigns a free recruit to carry an unused ladder; **Place ladder** deploys it without losing its section count, durability or name.

## Recruits RTS Command

With Recruits RTS Command installed, nearby siege machines appear as map objects. Owned machines show durability, crew, operating state and available contextual actions.

From the map you can:

- assign or recall crews;
- issue move, queued-move and halt orders to movable machines;
- repair, dismantle or cancel work;
- control Siege Tower passengers and bridge policy;
- raise or lower a Mantlet shutter;
- set fire policy and ammunition mode;
- pick up or place carried Siege Ladders.

RTS area-fire orders are forwarded to the selected siege crews and support both circular and rectangular zones. See [RTS Controls](Recruits-RTS-Command-Controls) and [RTS Orders](Recruits-RTS-Command-Orders).
