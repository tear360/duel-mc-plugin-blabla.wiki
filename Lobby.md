# Lobby

The lobby is the central hub: spawn, queue, parties, kits and settings are all reachable from there.

## Setting the lobby

- Stand at the spot and run `/da setlobby`.
- The lobby spawn is stored in `plugins/DuelPlugin/lobby.yml` (`world`, `spawn-x`, `spawn-y`, `spawn-z`).
- Players join/teleport to the lobby automatically; on the lobby they get full health, night vision and cannot take damage.

## Lobby hotbar items

| Slot | Item | What it does |
|---|---|---|
| 1 | Netherite Sword | Opens the **Queue GUI** (modes + bot duel) |
| 3 | Nether Star | Opens the **Party GUI** |
| 7 | Crafting Table | Opens the **Kit Editor** mode selector |
| 9 | Grindstone | Opens **/settings** |

**VIP perks**: an Elytra and Wind Charges are also given.

## Build mode

- `/da lobby build` toggles lobby **build mode** (for staff): blocks can be broken/placed in the lobby, and the regular item protections are bypassed.
- Requires `duelplugin.admin.lobby.build`.

## Item protections

- Lobby items cannot be dropped.
- Players in the queue cannot drop items or pick up items.
- Armor slots (hotbar/armor) are locked while in the lobby.

## In the lobby you can...

- Open the queue, join a party, edit kits, tweak settings.
- Duel requests still work normally.

> **Note:** `/duel` works from anywhere. From the lobby the fastest path to a Duel Settings GUI is: `/duel <player>` → "⚙ Duel Settings" button.