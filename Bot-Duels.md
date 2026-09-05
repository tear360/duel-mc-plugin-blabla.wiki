# Bot Duels

Bot duels let a player practice alone against a **simulated player**.

## How to start one

In the lobby, right-click the **Netherite Sword** (slot 1) to open the Queue GUI, then click the **Zombie Head** item ("Bot").

Requirements:

- You must not already be in a duel or in the queue.
- A configured **Sword** arena must exist.

## What the bot does

The bot is a real in-game entity simulated to look like a player:

- Invisible **Zombie** with an invisible **NPC player** shown through the protocol layer, using a fixed player skin (fetched from Mojang), carrying a Diamond Sword (Sweeping Edge III) and full Diamond armor (Protection III).
- **Health**: 40 (20 hearts).
- **AI** updates every tick: it chases the player, strafes (changing direction every ~2 seconds), and attacks within range (dealing 8 damage per hit, respecting the player's attack cooldown).
- Player attacks hit the bot; the bot respects an attack cooldown the same way.

## End conditions

- Kill the bot: you win.
- The bot "dies" but the duel is confirmed (kill confirmation).
- Disconnecting ends the duel as a loss.

The duel is a normal **Sword-mode** duel in terms of kits, arena and messages.