# Player Settings

The settings GUI lets every player tune a few personal options.

## Opening

- `/settings` (alias: `/options`) opens the GUI.
- From the lobby: right-click the **Grindstone** (slot 9) item.

The GUI has 3 toggles:

| Slot | Setting | Effect |
|---|---|---|
| 11 | **Friends** | Accept/ignore friend requests |
| 13 | **Language** | Switch between **Français** and **English** |
| 15 | **Duels** | Accept/ignore duel requests |

> **Note:** the language toggle switches the *server language file* between the two bundled flag heads. With the `language` subcommand the four languages are available per-player. Check [Languages & Messages](Languages-and-Messages) for details.

## Subcommands

| Command | Description |
|---|---|
| `/settings friends` | Toggle friend requests |
| `/settings duels` | Toggle duel requests |
| `/settings lang` | Re-open the language menu |

## Duel Settings GUI

The **Mode Selector** (opened with `/duel <player>`) has a "⚙ Duel Settings" (Redstone) button. It offers:

| Slot | Setting |
|---|---|
| 11 | **Discord notifications** toggle (on = your duel results are posted to Discord) |
| 15 | **Rounds (Sword & Axe)** — best-of count, default **2**, left-click +1 up to 5, right-click -1 down to 1 |

## Stored settings

Per-player settings are stored in `plugins/DuelPlugin/settings.yml` under `players.<uuid>`:

| Key | Default |
|---|---|
| `accept-friends` | `true` |
| `accept-duels` | `true` |
| `discord-notifications` | `true` |
| `round-count` | `2` (1–5) |
| `language` | `messages.default-language` in config.yml |

## Effect of toggling "Duels" off

- `/duel <player>` on a player with duels disabled → "duel requests are disabled" message.
- They are also excluded from automatic queue match requests? **No** — the queue only matches players who joined it, so the toggle only affects manual requests.