# Commands

## Player commands

| Command | Description |
|---|---|
| `/duel <player>` | Open the mode selector and send a duel request. `/duel leave` leaves the queue |
| `/acceptduel [player]` | Accept a pending duel request (requires `duelplugin.acceptduel`) |
| `/denyduel [player]` | Decline a pending duel request |
| `/spec <player>` | Spectate a player currently in a duel. `/spec` with no args stops spectating |
| `/f add <player>` | Send a friend request |
| `/f accept` | Accept the last friend request |
| `/f deny` | Decline the last friend request |
| `/f remove <player>` | Remove a friend |
| `/f list` | List your friends (online = green, offline = gray) |
| `/party create` | Create a party |
| `/party invite <player>` | Invite a player (leader) |
| `/party join` | Join the party you were invited into |
| `/party leave` | Leave the party |
| `/party kick <player>` | Kick a member (leader) |
| `/party disband` | Disband the party (leader) |
| `/party list` | List party members |
| `/party info` | Show party information |
| `/party pub` | Make the party public (VIP, leader) |
| `/party pubjoin <leader>` | Join a public party |
| `/vip color <name>` | Set your name color (VIP) |
| `/vip badges` | Open the badge menu (VIP) |
| `/vip info` | Show your VIP status |
| `/report <player> <reason>` | Report a player |
| `/bugreport <bug>` | Report a bug (posted to Discord if configured, has a cooldown bypassed by `duelplugin.bugreport.bypass`) |
| `/settings` | Open the settings GUI (aliases: `friends`, `duels`, `lang` toggle) |
| `/leave` | Leave the current duel immediately |

## Admin commands (permission `duelplugin.admin`)

### Lobby

| Command | Description |
|---|---|
| `/da setlobby` | Set the lobby spawn at your position |
| `/da lobby build` | Toggle lobby build mode |

### Arenas (permission `duelplugin.admin.arena`)

| Command | Description |
|---|---|
| `/da arena create <name> <mode>` | Create an arena for a mode |
| `/da arena delete <name>` | Delete an arena |
| `/da arena setspawn <name> <1\|2>` | Set spawn 1 or 2 at your position |
| `/da arena setmin <name>` | Set the minimum corner (block modes) |
| `/da arena setmax <name>` | Set the maximum corner (block modes) |
| `/da arena info <name>` | Show arena information |
| `/da arena list` | List all arenas |
| `/da arena tp <name>` | Teleport to an arena |

### Reports (permission `duelplugin.admin.report`)

| Command | Description |
|---|---|
| `/da report` | Open the reports GUI |
| `/da report close <id>` | Close a report |
| `/da report delete <id>` | Delete a report |

### Ranks (permission `duelplugin.admin.rank`)

| Command | Description |
|---|---|
| `/da rank <admin\|manager\|moderateur\|vip> add <player>` | Grant a rank |
| `/da rank <admin\|manager\|moderateur\|vip> remove <player>` | Remove a rank |

### Moderation

| Command | Permission | Description |
|---|---|---|
| `/ban <player> [duration] [reason]` | `duelplugin.admin.ban` | Ban permanently or for a duration |
| `/tempban <player> <duration> [reason]` | `duelplugin.admin.tempban` | Temporary ban |
| `/kick <player> [reason]` | `duelplugin.admin.kick` | Kick a player |
| `/mute <player> <duration> [reason]` | `duelplugin.admin.mute` | Mute a player |
| `/unban <player>` | `duelplugin.admin.unban` | Unban a player |
| `/unmute <player>` | `duelplugin.admin.unmute` | Unmute a player |

### Other

| Command | Permission |
|---|---|
| `/da reload` | `duelplugin.admin.reload` |

## Duration format

Moderation commands accept a suffix: `s` (seconds), `m` (minutes), `h` (hours), `d` or `j` (days), `w` (weeks). A bare number means minutes. An empty/invalid duration means **permanent**.

## Aliases

| Command | Aliases |
|---|---|
| `duel` | `duels`, `fight` |
| `da` | `dueladmin` |
| `spec` | `spectate`, `spect` |
| `vip` | `vipcolor` |
| `f` | `friends` |
| `party` | `p` |
| `settings` | `options` |