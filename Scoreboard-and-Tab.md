# Scoreboard & Tab

## Scoreboard

Configured in `config.yml`:

```yaml
scoreboard:
  title: "&5&l%server_name% &d&lDuels"
scoreboard-update-interval: 20
```

### Lobby scoreboard

Lines (top to bottom): server name, a blank line, `» <player>`, use-queue hint, use-duel hint, current date, server IP.

### Duel scoreboard

During a duel: `⚔ <name>`, `vs <opponent>`, the mode, kills counter (from `players.yml`), date, server IP.

- Refreshed on the interval set by `scoreboard-update-interval` (in ticks, default 20 = 1 second).
- Long lines are truncated to 40 characters.

## Tab list

Configured in `config.yml`:

```yaml
tab:
  header: "&5%server_name%"
```

### Header & footer

- Header: your `tab.header` between `▬` borders.
- Lobby footer: the server IP (`server-info.ip`).
- Duel footer: `player vs opponent`, mode and spectator count.

### Player names

- In-duel players get a `⚔` prefix; spectators `👁`.
- **Ranks**: prefix + colored name by rank tag (see [VIP & Ranks](VIP-and-Ranks)).
- **VIP**: chosen color + badge prefix.
- **Party members**: `👑` (leader) / `»` (member) prefix.
- No rank / no VIP: gray name.

### Visibility rules

- Players in a duel are hidden from players not in the same duel, and vice versa.
- Spectators are shown only to the duel participants.

### Friend mode

Sneaking toggles a **friends-only tab** (see [Friends](Friends)).