# Languages & Messages

The plugin ships with **4 languages**:

| Code | File | Name |
|---|---|---|
| `EN` | `lang/en_us.yml` | English (default) |
| `FR` | `lang/fr_fr.yml` | Français |
| `DE` | `lang/de_de.yml` | Deutsch |
| `ES` | `lang/es_es.yml` | Español |

## Default language

New players get the default language from `config.yml`:

```yaml
messages:
  default-language: "EN"
```

## Per-player language

- Each player's language is stored in `settings.yml` under `players.<uuid>.language`.
- The `/settings` GUI language toggle switches between **Français** and **English** (the two skill heads).
- The remaining languages are selected through the language subcommand/menu keys.

## Editing messages

Every message in the plugin is a **key** in these flat files. You can translate or reword anything:

- Color codes (`&a`, `&c`, ...) are supported.
- Placeholders are supported per key (`%player%`, `%mode%`, `%count%`, `%max%`, `%server_name%`, ...).

### Key groups (from `en_us.yml`)

| Prefix | Count | Group |
|---|---|---|
| `gui_*` | ~128 | GUIs (kit editor, party, settings, queue, arenas, ...) |
| `party_*` | ~51 | Parties |
| `duel_*` | ~33 | Duels |
| `vip_*` | ~31 | VIP |
| `arena_*` | ~29 | Arenas |
| `friend_*` | ~29 | Friends |
| `lobby_*` | ~16 | Lobby |
| `settings_*` | ~12 | Settings |
| `bot_*` | ~10 | Bot duels |
| `queue_*` | ~9 | Queue |
| `spec_*` | ~7 | Spectating |
| `report_*` | ~7 | Reports |
| `sb_*` | ~6 | Scoreboard lines |
| `tab_*` | ~5 | Tab list |
| `title_*` | ~4 | Big screen titles |
| misc | ~25 | Common messages (`no_permission`, `player_not_found`, `status_enabled`, `status_disabled`, `command_only_players`, `language_changed`, `bugreport_*` ...) |

## How languages are loaded

1. The bundled `lang/<file>.yml` is used as the base.
2. On first run the plugin copies the files into `plugins/DuelPlugin/lang/`; **your edits there take precedence** over the bundled keys.
3. Missing keys fall back: player language → default language → the bundled `fr_fr.yml` → `&cMissing: <key>`.

## Message format

- `messages.prefix` (config) is prepended to most chat messages.
- `%server_name%` and `%server_ip%` placeholders are replaced from `config.yml`.