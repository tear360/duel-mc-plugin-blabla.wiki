# VIP & Ranks

## Ranks

Ranks are assigned with `/da rank` (permission `duelplugin.admin.rank`):

```
/da rank <admin|manager|moderateur|vip> add <player>
/da rank <admin|manager|moderateur|vip> remove <player>
```

| Rank ID | Tab / Chat color |
|---|---|
| `admin` | Dark red (`&4ADMIN`) |
| `manager` | Aqua (`&bMANAGER`) |
| `moderateur` | Yellow (`&eMODERATEUR`) |
| `vip` | Light purple (`&dVIP`) |

- Ranks color the player's **name in the tab list and chat** (prefixed with the tag).
- Ranked staff with `duelplugin.admin.report` are notified when a report is submitted.
- Players without a rank get a gray tab name.

Ranks are stored in `plugins/DuelPlugin/ranks.yml` (`players.<uuid>` = rank id).

## VIP

VIP is a specific rank (`vip`) plus settings, and can also be handled by rank migration from the legacy `vip.yml`.

### What VIP gives

| Feature | Detail |
|---|---|
| Name color | `/vip color <name>` — one of: Rouge (red), Or (gold), Jaune (yellow), Vert (green), Aqua, Rose (pink), Violet (purple), Blanc (white), Gris (gray), Noir (black) |
| Badges | `/vip badges` — GUI with 5 badges (`★ ❤ ✦ ⚡ 🏆`), selected shows as prefix in tab/chat |
| Party size | Up to **20** members instead of 10 |
| Public party | `/party pub` |
| Armor trims | In the Kit Editor (see [Kits & Kit Editor](Kits-and-Kit-Editor)) |
| Lobby gear | Elytra + Wind Charges in the lobby |

### Commands

| Command | Description |
|---|---|
| `/vip color <name>` | Set name color (VIP) |
| `/vip badges` | Open badge selector (VIP) |
| `/vip info` | Show VIP status, color and badge |

> **Note:** the `/vip set`/`/vip remove` lang keys historically exist, but the implemented way to grant VIP is `/da rank vip add <player>`.

VIP data (name color, badge) is stored in `plugins/DuelPlugin/vip.yml`.