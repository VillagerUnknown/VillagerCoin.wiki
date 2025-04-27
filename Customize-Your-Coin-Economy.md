_This page is a work in progress._

# Including Emerald and Netherite Coins in Loot Tables and Mob Drops

By default, Villager Coin includes Copper, Iron, and Gold coins in the loot tables and mob drops with lower value coins being more common.

_Unless configured otherwise, Emerald and Netherite coins are only available through currency conversion crafting due to their high values. This includes any Emerald or Netherite coins included by addon mods._

## Loot Tables

To include Emerald and Netherite coins in Loot Tables you will need to configure these options:

- emeraldLootTableWeight - Weight for Emerald coins. (Set this above 0, 1 for lowest)
- netheriteLootTableWeight - Weight for Netherite coins. (Set this above 0, 1 for lowest)

## Mob Drops

To include Emerald and Netherite coins in Mob Drops you will need to configure these options:

- emeraldDropMinimum - Minimum amount to drop for Emerald coins, if the chance is successful. (Set this above 0, 1 for lowest)
- netheriteDropMinimum - Minimum amount to drop for Netherite coins, if the chance is successful. (Set this above 0, 1 for lowest)
- emeraldDropMaximum - Maximum amount to drop for Emerald coins, if the chance is successful. (Set this above 0, 1 for lowest)
- netheriteDropMaximum - Maximum amount to drop for Netherite coins, if the chance is successful. (Set this above 0, 1 for lowest)
- emeraldDropChance - Chance that Emerald coins will drop on mob death. (Set this above 0, 1 for guaranteed drop)
- netheriteDropChance - Chance that Netherite coins will drop on mob death. (Set this above 0, 1 for guaranteed drop)
- emeraldDropMultiplier - Amount multiplier for Emerald coins, if dropped. (Set this above 0, 1 for lowest)
- netheriteDropMultiplier - Amount multiplier for Netherite coins, if dropped. (Set this above 0, 1 for lowest)
- emeraldCollectableDropChance - Drop chance of collectable Emerald coins. (Set this above 0, 1 for guaranteed drop)
- netheriteCollectableDropChance - Drop chance of collectable Netherite coins. (Set this above 0, 1 for guaranteed drop)
