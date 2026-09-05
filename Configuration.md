# Configuration

Everything is configured in `plugins/DuelPlugin/config.yml`.

```yaml
# Server name / IP used in scoreboard, tab and Discord embeds
server-info:
  name: "My Server"           # %server_name% placeholder
  ip: "play.example.com"      # %server_ip% placeholder

# Default language for new players: EN, FR, DE, ES
messages:
  default-language: "EN"
  prefix: "&8[&6Duel &ePlugin&8] &r"

# Scoreboard title (%server_name% supported)
scoreboard:
  title: "&5&l%server_name% &d&lDuels"

# How often (in ticks) scoreboard numbers refresh
scoreboard-update-interval: 20

# Tab list header (%server_name% supported)
tab:
  header: "&5%server_name%"

# Auto-update: "owner/repo" used to check GitHub for new releases.
# Leave empty to disable the update checker.
github-repo: ""
github-token: ""    # ONLY needed for private repositories

# Legacy webhook (optional, kept for backward compatibility).
# The JDA bot below is preferred.
discord-webhook-url: ""

# Discord JDA bot
discord:
  bot-token: ""               # leave empty to disable the bot
  bug-report-channel-id: ""   # forum channel used by /bugreport
  duel-result-channel-id: ""  # channel receiving duel results
  report-channel-id: ""       # forum channel used by /report
```

## Color codes

Minecraft color codes (`&a`, `&c`, `&5`, ...) are supported in the prefix, scoreboard title, tab header and in every message key.

## Placeholders

| Placeholder | Replaced by |
|---|---|
| `%server_name%` | `server-info.name` |
| `%server_ip%` | `server-info.ip` |
| `%player%` | a player name (in messages) |
| `%mode%` | a game mode name (in messages) |

## Reloading

Run `/da reload` to reload arenas, the lobby and the chat filter **without a full restart**.