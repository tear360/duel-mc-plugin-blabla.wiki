# Duels

This page explains how a 1v1 duel works from start to finish.

## Starting a duel

1. Run `/duel <player>` (or use `duels` / `fight`).
2. The **Mode Selector** GUI opens ("Mode Selection" or "Duel → <target>"). Click a mode icon.
3. A duel request is sent to the target with clickable **Accept / Decline** buttons and a **60-second expiry**.

The target can also use:
- `/acceptduel <player>` — accept (needs `duelplugin.acceptduel`)
- `/denyduel <player>` — decline

## Duel flow

1. **Start**: both inventories and potion effects are saved, then cleared.
2. **Teleport**: players are teleported to arena spawn 1 and spawn 2 (or to the lobby if the mode is arena-less).
3. **Kit**: the player's custom kit is applied, or the default kit for the mode.
4. **Countdown**: 3, 2, 1, then "GO!" — players are frozen during the countdown.
5. **Fight**: the winner is the last one standing (death, disconnect or `/leave` counts as a loss).

## Rules enforced during the fight

- **Movement**: frozen players during countdown; in block modes, leaving the arena area is prevented.
- **Damage**: only the two opponents can damage each other (or party-FFA participants); frozen players take no damage.
- **Totems**: a killed player holding a Totem of Undying survives.
- **Food**: outside and inside non-food modes, food is locked at max — except UHC, Pot and NethPot.
- **Blocks**: breaking/placing restricted per mode (see [Game Modes](Game-Modes)).

## Rounds (Sword & Axe)

These modes are played as **best-of-N**: `N` is the higher of the two players' `round-count` settings (default 2, range 1–5). After each round win, players are reset (health and kit) and the next round starts after 3 seconds. First to `N` round wins takes the match.

## Ending a duel

- Winner gets `title_victory`, the loser `title_defeat`; inventories are restored.
- Stats are updated (kills/deaths/wins/winstreak per mode) in `players.yml`.
- If Discord is configured and both players enabled notifications, the result is posted to the `duel-result-channel-id`.
- Spectators are cleared back to the lobby.

## Leaving a duel

- `/leave` ends the duel with you as the loser.
- Disconnecting during a duel counts as a loss too.

## Spectating

- `/spec <player>` puts you in spectator mode at the player's position.
- `/spec` (no args) stops spectating.
- Spectators are teleported back when the duel ends.
- You can only spectate a player who is **currently in a duel**.