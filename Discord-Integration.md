# Discord Integration

The plugin integrates Discord two ways: a **JDA bot** (recommended) and a legacy **webhook**.

## Configuration

In `plugins/DuelPlugin/config.yml`:

```yaml
discord-webhook-url: ""           # legacy webhook (optional)

discord:
  bot-token: ""                   # JDA bot token — leave empty to disable
  bug-report-channel-id: ""       # forum channel for /bugreport
  duel-result-channel-id: ""      # channel for duel results
  report-channel-id: ""           # forum channel for /report
```

- Leave `discord.bot-token` empty to disable the bot.
- The bot needs the permission to send messages, manage threads and add reactions.

## What the bot does

### Duel results

After each non-FFA duel where **both players have Discord notifications enabled** (see [Player Settings](Player-Settings)), an embed is posted to `duel-result-channel-id`:

- Winner 🏆, Loser 💀, Mode 🎮, Duration ⏱, server name + timestamp.

### Bug reports

`/bugreport <bug>` creates a forum **thread** in `bug-report-channel-id`:

- Thread name `bug-<player>-<timestamp>`
- Embed with player + bug description + ✅ reaction.

### Player reports

`/report <player> <reason>` creates a forum **thread** in `report-channel-id`:

- Thread name `report-<reported>-<id>`
- Embed with reported/reporter/reason + ✅ reaction.

### Handling reports from Discord

When a moderator reacts with ✅ on a bug/report thread:

- The bot posts `🚫 Report handled by <moderator>`,
- locks the thread and deletes it after a few seconds.

## Legacy webhook

If only `discord-webhook-url` is set (no bot token), the plugin posts **duel result embeds** to that webhook with the same fields. This mode is kept for backward compatibility — the bot is the preferred option.

> **Permissions for the bot** on your Discord server: Send Messages, Send Messages in Threads, Create Public Threads, Create Private Threads, Manage Threads, Read Message History, Add Reactions, Manage Channels (to lock/delete threads when handled).