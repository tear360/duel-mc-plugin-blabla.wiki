# Arenas

Arenas are per-mode. A duel or a queue match in a given mode requires at least one **configured** arena for that mode.

## Creating an arena

1. **Create** it:
   ```
   /da arena create myArena sword
   ```
2. **Set spawn 1**: stand at player 1's position and run:
   ```
   /da arena setspawn myArena 1
   ```
3. **Set spawn 2**: stand at player 2's position and run:
   ```
   /da arena setspawn myArena 2
   ```
4. *(Only for block modes — UHC, DiaSMP, Vanilla)* define the protected area:
   ```
   /da arena setmin myArena   # stand at the minimum corner (lowest x,y,z)
   /da arena setmax myArena   # stand at the maximum corner (highest x,y,z)
   ```
5. Verify:
   ```
   /da arena info myArena
   ```

## Arena commands

| Command | Permission | Description |
|---|---|---|
| `/da arena create <name> <mode>` | `duelplugin.admin.arena` | Create an arena (modes: sword, axe, uhc, pot, nethpot, mace, smp, diasmp, vanilla) |
| `/da arena delete <name>` | `duelplugin.admin.arena` | Delete an arena (restores a running snapshot first) |
| `/da arena setspawn <name> <1\|2>` | `duelplugin.admin.arena` | Set spawn 1 or 2 |
| `/da arena setmin <name>` | `duelplugin.admin.arena` | Set the minimum corner |
| `/da arena setmax <name>` | `duelplugin.admin.arena` | Set the maximum corner |
| `/da arena info <name>` | `duelplugin.admin.arena` | Show name, mode, spawns and corners |
| `/da arena list` | `duelplugin.admin.arena` | List every arena |
| `/da arena tp <name>` | `duelplugin.admin.arena` | Teleport to spawn 1 |

## How arenas are used

- **Arena selection is automatic**: the plugin picks the first configured arena matching the mode (`getAvailableArena`).
- A duel starts only if the players get teleported to **spawn 1 / spawn 2** of the chosen arena.
- In **block modes**, the area between `min` and `max` is the play zone:
  - players cannot move outside it (teleported back),
  - the boundary blocks (walls) cannot be broken,
  - a block **snapshot** is taken at duel start and restored at the end.

## Storage

Arenas are saved in `plugins/DuelPlugin/arenas.yml`, section `arenas.<name>` with keys `gamemode`, `spawn1`/`spawn2` and `min`/`max` (`world`, `x`, `y`, `z`, `yaw`, `pitch`).