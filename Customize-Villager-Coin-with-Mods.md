_This page is a work in progress._

# Villager Coin Library Features

Villager Coin includes several features for add-on mod developers to add their own features while inheriting the existing features.

## Primary Features

Coins can be created by registering them through the associated feature and including your custom assets and data resources in your mod. These features also provide public variables for various values associated with them.

- `CoinFeature` - Coins with a currency value that can be converted through the crafting table.
- `EdibleCoinFeature` - Coins with no currency value and a food component for players to consume.
- `CollectableCoinFeature` - Coins with a currency value that can be converted through the crafting table and have a maximum quantity in the world.
- `InventoryEffectCoinFeature` - Coins that apply a status effect when in a player's inventory with a currency value that can be converted through the crafting table and have a maximum quantity in the world.

These features create the following items for you to extend or reference:

- `CoinItem` - Basic coin with a coin sound, currency value, that can be converted through the crafting table, and provides a heads or tails result on use.
- `CollectableCoinItem` - Decorative coin with a coin sound, currency value, that can be converted through the crafting table but will not show up as a crafting result, has a maximum quantity in the world, and provides a heads or tails result on use.
- `EdibleCoinItem` - Edible coin with a coin sound, no currency value, and can be eaten on use.
- `InventoryEffectCoinItem` - A coin that applies a status effect when in a player's inventory, currency value, that can be converted through the crafting table but will not show up as a crafting result, has a maximum quantity in the world, and provides a heads or tails result on use.

The coin items extend the following abstract classes for their functionality:

- `AbstractCoinItem` - Adds the coin sound.
- `AbstractCollectableCoinItem` - Adds checks for the coins creation, existence, and destruction.
- `AbstractEdibleCoinItem` - Allows the item to be eaten.
- `AbstractFlippableCoinItem` - Allows individual coins to be used by the player for a weighted heads or tails result.
- `AbstractInventoryEffectCoinItem` - Allows coins to apply a status effect when in a player's inventory.

The coin items implement the following data components for their functionality:

- `CoinComponent` - Adds information for rarity and flipping.
- `DropComponent` - Adds information about how a coin drops from mobs.
- `LootTableComponent` - Adds information about how a coin is included in loot tables.
- `CurrencyComponent` - Adds currency information to a coin.
- `CollectableComponent` - Adds information about how many of a coin are in circulation (existence).

_From Minecraft:_
- `SuspiciousStewEffectsComponent` - Provides status effect and duration information for `InventoryEffectCoinItem`.

## Supporting Features

- `CoinCraftingFeature` - Provides the functionality, and calculations, for currency conversion through the crafting table. (aka, "Currency Conversion Crafting" or "C.C.C.".) This feature also holds the registration method for adding coins as recipe results in crafting tables.
- `MobsDropCoinsFeature` - Registers the `ServerLivingEntityEvents.AFTER_DEATH` event for mob drop calculations.
- `StructuresIncludeCoinsFeature` - Registers the `LootTableEvents.MODIFY` event for loot table injection.
- `MerchantCoinTradingFeature` - Provides instructions for replacing trades for Merchants, like Villagers and Wandering Traders.
- `CoinBankBlocksFeature` - Provides registration methods and supporting methods for Coin Banks.
- `CoinStackBlocksFeature` - Provides registration methods and supporting methods for Coin Stacks.

## Implementing Features

- Learn how to create custom **Coins** at https://github.com/VillagerUnknown/VillagerCoin/wiki/Creating-Custom-Coins
- Learn how to create custom **Coin Banks** at https://github.com/VillagerUnknown/VillagerCoin/wiki/Creating-Custom-Coin-Banks
- Learn how to create custom **Coin Stacks** at https://github.com/VillagerUnknown/VillagerCoin/wiki/Creating-Custom-Coin-Stacks