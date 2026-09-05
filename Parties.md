# Parties

Parties allow a group of players to play together, duel other parties and run **Party FFA**.

## Commands

| Command | Description |
|---|---|
| `/party create` | Create a party |
| `/party invite <player>` | Invite a player (leader only) |
| `/party join` | Join the party you were invited into |
| `/party leave` | Leave the party |
| `/party kick <player>` | Kick a member (leader only) |
| `/party disband` | Disband the party (leader only) |
| `/party list` | List members |
| `/party info` | Party information |
| `/party pub` | Make the party public (leader, VIP only) |
| `/party pubjoin <leader>` | Join a public party |

Alias: `/p`.

## Size limits

- **Normal party**: up to **10** members.
- **VIP party**: up to **20** members (leader is VIP).

## Invite & join

1. `/party invite <player>` sends a clickable invitation.
2. The invitee runs `/party join` to accept.

Invitations are **in-memory** (they are lost on restart) and expire.

## Leadership

- Leaving as leader **auto-transfers** leadership to the first member.
- Leadership can also be transferred from the Party GUI (Trident button).

## Party GUI

Right-click the **Nether Star** (slot 3) in the lobby to open the Party GUI:

- **No party**: create party item (and join/decline if you have a pending invite).
- **Leader**: leader head, invite, **FFA**, transfer, disband, leave, member list.
- **Member**: leader head, leave, member list.

## Party FFA

From the leader GUI click the **FFA** button, pick a mode, and the party starts a **Free-For-All** on that mode's arena:

- Requires **at least 3 online members**.
- All members spawn in a circle, get the mode kit, 3-2-1 countdown.
- Removing order is last-man-standing: when ≤1 remains, the FFA ends and the winner is announced.

## Public parties

- `/party pub` broadcasts a clickable "[Join]" message to all online players for a **VIP** leader.
- Anyone can click to join via `/party pubjoin <leader>`.

## Storage

Parties are persisted in `plugins/DuelPlugin/parties.yml`.

> **Note:** there is no party chat command. Party identity is shown in the **tab list** (leader = gold crown `👑`, members = gray `»` prefix).