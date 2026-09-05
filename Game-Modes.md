# Game Modes

There are **9 game modes**. Each has its own default kit (see [Kits & Kit Editor](Kits-and-Kit-Editor)) and its own block rules.

| Mode | Weapon(s) | Armor | Blocks | Special |
|---|---|---|---|---|
| **Sword** | Diamond Sword (Sweeping Edge 3) | Diamond Prot 3 | No | Rounds |
| **Axe** | Diamond Sword + Diamond Axe + Bow + Crossbow | Diamond (base) | No | Rounds |
| **UHC** | Diamond Sword Sharp 3 + Diamond Axe Eff 3 + Bow Power 1 + Crossbow Piercing 1 + Pickaxe Eff 3 | Diamond Prot 2-3 | **Break & place** | No natural regen |
| **Pot** | Diamond Sword Sharp 5 Unb 3 + healing/speed/strength splashes | Diamond Prot 4 Unb 3 | No | — |
| **NethPot** | Netherite Sword Sharp 5 Unb 3 + pots | Netherite Prot 4 Unb 3 Mending | No | — |
| **Mace** | Mace Breach 4 + Mace Density 5 / Wind Burst 1 + Netherite Sword/Axe Sharp 5 | Netherite Prot 4 | No | — |
| **SMP** | 2x Netherite Swords Sharp 5 Fire Aspect 2 (one with Knockback 1) + Axe | Netherite Prot 4 Unb 3 Mending | No | — |
| **DiaSMP** | Diamond Axe Sharp 5 + Diamond Sword Sharp 5 Fire Aspect 2 | Diamond Prot 4 Unb 3 Mending | **Break & place** | — |
| **Vanilla** | Netherite Sword Sharp 5 + Pickaxe + Crossbow + anchor/crystal kit | Netherite Prot 4 Unb 3 Mending | **Break & place** | Sandbox |

## Mode behavior flags

Every mode is **arena-restricted**: a configured arena must exist for the mode or the duel/queue cannot start.

| Flag | Modes |
|---|---|
| Break & place blocks | UHC, DiaSMP, Vanilla |
| No natural regeneration | UHC |
| Potion-based (food locked) | Pot, NethPot |
| Netherite armor | NethPot |
| Sandbox (Vanilla-style) | Vanilla |
| Best-of rounds | Sword, Axe |

## Block modes (UHC / DiaSMP / Vanilla)

In these modes players can **break and place blocks** during the duel:

- A **snapshot** of the arena area is taken when the duel starts and everything is **restored automatically** when it ends.
- The **outer walls** of the arena (the boundary of the `min`/`max` corners) are unbreakable.
- In Vanilla (sandbox), any block inside the arena can be broken; in UHC/DiaSMP only blocks **placed by a player** during the duel can be broken.

## Rounds (Sword & Axe)

Sword and Axe duels are played as **best-of-N** with `N` = the higher of the two players' `round-count` settings (default 2, editable 1–5 in [Player Settings](Player-Settings)). On each round win both players are reset (inventory re-applied, health/food restored) and next round starts after 3 seconds. The match ends when a player reaches `N` round wins.