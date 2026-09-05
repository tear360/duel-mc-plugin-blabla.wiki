# Kits & Kit Editor

## Default kits

Every game mode has a default kit applied when the duel starts (see [Game Modes](Game-Modes) for the summary). Default kits include:

- **Sword**: Diamond Sword (Sweeping Edge 3), full Diamond armor Prot 3.
- **Axe**: Diamond Sword + Diamond Axe + Bow + Crossbow + Arrows, full Diamond armor, Shield (offhand).
- **UHC**: Diamond Sword Sharp 3, Diamond Axe Eff 3, Bow Power 1, Crossbow Piercing 1, Diamond Pickaxe Eff 3, 8 Golden Apples, Player Heads, Water/Lava buckets, Oak Planks, Diamond armor Prot 2-3, Shield.
- **Pot**: Diamond Sword Sharp 5 Unb 3, Cooked Beef, splash Healing/Strength/Speed/Regeneration, Diamond armor Prot 4 Unb 3.
- **NethPot**: Netherite Sword Sharp 5 Unb 3, Experience Bottles, Golden Apples, splash Strength/Speed, Totem, Netherite armor Prot 4 Unb 3 Mending.
- **Mace**: Netherite Sword/Axe Sharp 5, Mace (Breach 4), Mace (Density 5 + Wind Burst 1), Golden Apples, Ender Pearls, Wind Charges, Elytra, splash Strength/Speed + Shulker, Shield, Totems.
- **SMP**: 2x Netherite Swords Sharp 5 Fire Aspect 2 (KB on one), Netherite Axe, Golden Apples, XP Bottles, Ender Pearls, splash Strength/Speed/Fire Resistance, Netherite armor Prot 4 Unb 3 Mending.
- **DiaSMP**: Diamond Axe/Sword Sharp 5, Diamond Pickaxe Eff 5 Silk Touch, Golden Apples, XP Bottles, Ender Pearls, Totem, Logs/Cobweb/Chorus, splash Strength, Diamond armor Prot 4 Unb 3 Mending, Shield.
- **Vanilla**: Netherite Sword Sharp 5, Pickaxe Eff 5, Crossbow (Quick Charge 3 + Multishot), Respawn Anchors, Glowstone, Obsidian, End Crystals, Ender Pearls, Shulker of Totems + 20 Totems, Netherite armor Prot 4 Unb 3 Mending, Shield.

## Custom kits

Each player can create a **custom kit per mode** that replaces the default when the duel starts.

1. Open the kit editor: **Crafting Table** in the lobby hotbar, or the `/da` menu.
2. Pick a game mode.
3. Arrange your items in the 36-slot inventory (armor slots on the right, offhand bottom-right).
4. Click the green **Save** pane (or close the inventory) to save.
5. Click the red **Reset** pane to delete your custom kit and go back to the default.

### Storage

Custom kits are stored per player per mode in `plugins/DuelPlugin/kits/<uuid>_<MODE>.yml` with keys `contents.`, `armor.`, `offhand` and (VIP) `trims.`.

## VIP armor trims

Players with **VIP** can apply **armor trims** to their kits via the Kit Editor (Armor Stand button):

1. Click the Armor Stand button (VIP only).
2. Choose an armor piece (Boots, Leggings, Chestplate, Helmet).
3. Choose a **trim pattern** (18 available).
4. Choose a **trim material** (Iron, Copper, Gold, Diamond, Emerald, Lapis, Netherite, Amethyst).

Trims are saved with the kit and applied when the duel starts.