# Friends

## Commands

| Command | Description |
|---|---|
| `/f add <player>` | Send a friend request |
| `/f accept` | Accept the last received request |
| `/f deny` | Decline the last received request |
| `/f remove <player>` | Remove a friend |
| `/f list` | List friends (green = online, gray = offline) |

Alias: `/friends`.

## How it works

- Requests are sent with a clickable **[ACCEPT]** / **[DECLINE]** message and are **in-memory** (one outstanding request at a time, lost on restart).
- Accepting adds both directions in `plugins/DuelPlugin/friends.yml` under `players.<uuid>`.
- The target can disable requests entirely in `/settings` → the sender gets a "requests disabled" message.

## Friend-only tab

- **Sneak** to toggle your tab list to **Friends only**. Only friends (plus the offline ones listed in gray) remain visible.
- This only works when you are **not** in a duel, not spectating and not in the queue; the tab header shows "Friend Mode".

## Notifications

- When a friend joins or leaves, friends see a `+` / `-` message; other players see nothing.