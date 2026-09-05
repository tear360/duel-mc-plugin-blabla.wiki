# Data Files

All files are stored in the `plugins/DuelPlugin/` folder.

## Configuration

| File | Purpose |
|---|---|
| `config.yml` | Main configuration (see [Configuration](Configuration)) |
| `lang/en_us.yml`, `fr_fr.yml`, `de_de.yml`, `es_es.yml` | All messages (see [Languages & Messages](Languages-and-Messages)) |
| `filter.yml` | Banned words for the chat filter (see [Chat Filter](Chat-Filter)) |

## Runtime data

| File | Purpose |
|---|---|
| `arenas.yml` | Arenas: `arenas.<name>` with `gamemode`, `spawn1`, `spawn2`, `min`, `max` |
| `lobby.yml` | Lobby spawn: `world`, `spawn-x`, `spawn-y`, `spawn-z` |
| `players.yml` | Player stats: `players.<uuid>.{kills,deaths,winstreak,bestwinstreak}` + per-mode `players.<uuid>.modes.<mode>.*` |
| `settings.yml` | Per-player settings: `players.<uuid>.{accept-friends,accept-duels,discord-notifications,round-count,language}` |
| `friends.yml` | Friends lists: `players.<uuid>` → list of friend UUIDs |
| `parties.yml` | Partieersistence: `parties.<leaderUuid>{.leader,.members}` |
| `ranks.yml` | Ranks: `players.<uuid>` = `admin`/`manager`/`moderateur`/`vip` |
| `vip.yml` | Legacy VIP storage: `players.<uuid>.{true,name-color,badge}` (migrated to ranks on load) |
| `bans.yml` | Bans: `<uuid>.{name,reason,banner,timestamp,duration}` (`-1` = permanent) |
| `mutes.yml` | Mutes: `<uuid>.{name,reason,muter,timestamp,duration}` |
| `reports.yml` | Reports: `reports.<id>.{reporter,reported,reason,timestamp,status}` |
| `kits/` | Custom kits: `<uuid>_<MODE>.yml` with `contents.`, `armor.`, `offhand`, `trims.` |

## Backup & reset

- **Back up** the whole `DuelPlugin/` folder to keep every setting, arena, kit and stat.
- **Reset a feature**: delete the corresponding file (and restart) — e.g. delete `arenas.yml` to wipe arenas, delete `kits/` to wipe custom kits, delete `settings.yml` to reset player settings to defaults.