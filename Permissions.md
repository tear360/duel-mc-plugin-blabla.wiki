# Permissions

## Main permissions

| Permission | Description | Default |
|---|---|---|
| `duelplugin.admin` | Full admin permission (grants every `duelplugin.admin.*` children) | OP |
| `duelplugin.play` | Permission to play | **true** (everyone) |
| `duelplugin.vip` | VIP permission | OP |
| `duelplugin.acceptduel` | Allow accepting duel requests | OP |
| `duelplugin.bugreport.bypass` | Remove the `/bugreport` cooldown | OP |

## Admin children

`duelplugin.admin` grants all of the following by default:

| Permission | Description |
|---|---|
| `duelplugin.admin.reload` | Reload the configuration |
| `duelplugin.admin.setlobby` | Set the lobby spawn |
| `duelplugin.admin.arena` | Manage arenas |
| `duelplugin.admin.lobby` | Manage the lobby |
| `duelplugin.admin.lobby.build` | Build mode in the lobby |
| `duelplugin.admin.report` | Manage reports |
| `duelplugin.admin.ban` | Ban players |
| `duelplugin.admin.kick` | Kick players |
| `duelplugin.admin.tempban` | Temporarily ban players |
| `duelplugin.admin.mute` | Mute players |
| `duelplugin.admin.unban` | Unban players |
| `duelplugin.admin.unmute` | Unmute players |
| `duelplugin.admin.vip` | Manage VIP (set/remove) |
| `duelplugin.admin.rank` | Manage ranks (admin/manager/moderateur/vip) |

## Notes

- `/duel`, `/denyduel`, `/spec`, `/leave`, `/party`, `/f`, `/report`, `/bugreport`, `/settings`, `/vip` have **no permission requirement** beyond being a player.
- A player with any `duelplugin.admin.*` child permission is notified about new `/report` submissions.
- Ranks (not permissions) configure what staff sees: see [VIP & Ranks](VIP-and-Ranks).