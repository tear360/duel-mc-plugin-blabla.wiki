# Queue

The queue gives players fair automatic 1v1 matches in their chosen mode (no arena pick needed).

## Joining the queue

1. Right-click the **Netherite Sword** (slot 1) in the lobby hotbar to open the **Queue GUI** ("Join a Queue").
2. Click the **game mode** you want to play.
3. You are now queued; an action bar shows the mode, your position and the elapsed time.

Clicking the mode icon again (or running `/duel leave`) **leaves** the queue.

## Matchmaking

- One **FIFO queue per mode**, checked **every second**.
- When 2 players are queued in the same mode, they are matched and teleported to an available configured arena for that mode.
- Offline players and players who started a duel are removed from the queue automatically.

## Bot duels

In the Queue GUI there is a **Zombie Head** item (slot) labeled "Bot". Clicking it starts a [Bot Duel](Bot-Duels) immediately (requires a configured Sword arena).

> **Note:** you cannot be in the queue and in a duel at the same time — joining one leaves the other automatically.