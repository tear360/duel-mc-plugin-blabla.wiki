# Moderation

## Commands

| Command | Permission | Description |
|---|---|---|
| `/ban <player> [duration] [reason]` | `duelplugin.admin.ban` | Ban a player |
| `/tempban <player> <duration> [reason]` | `duelplugin.admin.tempban` | Temporary ban |
| `/kick <player> [reason]` | `duelplugin.admin.kick` | Kick a player |
| `/mute <player> <duration> [reason]` | `duelplugin.admin.mute` | Mute a player |
| `/unban <player>` | `duelplugin.admin.unban` | Unban a player |
| `/unmute <player>` | `duelplugin.admin.unmute` | Unmute a player |

## Duration format

Durations take a number + suffix: `s` (seconds), `m` (minutes), `h` (hours), `d` or `j` (days), `w` (weeks). A bare number means **minutes**. Empty or invalid duration = **permanent**.

Examples:

```
/ban Notch 30m Cheating
/tempban Notch 2w Cheating
/mute Notch 1h Spam
/ban Notch
```

## Ban behavior

- **Banned players cannot join**: the ban screen shows the reason, who banned them, the duration, the remaining time and the appeal Discord address.
- Bans auto-expire (checked on login).

## Mute behavior

- **Muted players** cannot chat; the mute message shows the remaining time.
- Mutes auto-expire (checked when chatting).

## Storage

- `plugins/DuelPlugin/bans.yml` — per banned UUID: `name`, `reason`, `banner`, `timestamp`, `duration` (`-1` = permanent).
- `plugins/DuelPlugin/mutes.yml` — same layout with `muter`.