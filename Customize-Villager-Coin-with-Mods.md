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

# Creating Coins

You can use these primary features to create coins or use their code as a reference to create your own methods.

- `CoinFeature`
- `EdibleCoinFeature`
- `CollectableCoinFeature`
- `InventoryEffectCoinFeature`

These features include two types of registration methods for coins. The notable one being, "Craftable," which allow us to indicate that a coin can be accepted as a crafting ingredient and should be converted to it's value when placed in a crafting table. _This is not the same as a crafting result._

If you want your coin to be available as a crafting result, you'll need to indicate it as such with the `CoinCraftingFeature`: `CoinCraftingFeature.registerCraftingResultCoin( coinItem, value );`

## Registering Currency Coins

For the Copper Villager Coin I register it using the following method:

`CoinFeature.registerCraftableCoinItem( "copper_" + CoinFeature.COIN_STRING, COPPER_VALUE, COPPER_RARITY, MobsDropCoinsFeature.COPPER_DROP_MINIMUM, MobsDropCoinsFeature.COPPER_DROP_MAXIMUM, MobsDropCoinsFeature.COPPER_DROP_CHANCE, MobsDropCoinsFeature.COPPER_DROP_MULTIPLIER, StructuresIncludeCoinsFeature.COPPER_LOOT_TABLE_WEIGHT, StructuresIncludeCoinsFeature.COPPER_LOOT_TABLE_ROLLS, COPPER_FLIP_CHANCE, StructuresIncludeCoinsFeature.COPPER_LOOT_TABLES, MobsDropCoinsFeature.COPPER_MOB_DROPS );`

Let's break this down: We're using the `registerCraftableCoinItem` method of `CoinFeature` and passing in values from other features as parameters. You can choose to use these predefined variables, which can include values from the config, or pass in your own values.

## Registering Collectable Coins

In Collectable Coins, I register the Collectable Copper Cat Coin using the following method:

`CollectableCoinFeature.registerCraftableCollectableCoinItem( "collectable_copper_cat_coin", CollectableCoinFeature.COPPER_VALUE, CoinFeature.COPPER_RARITY, CollectableCoinFeature.COPPER_DROP_CHANCE, 1, 1, 1, CoinFeature.COPPER_FLIP_CHANCE, CollectableCoinFeature.COPPER_MAXIMUM_IN_CIRCULATION, Set.of(LootTables.VILLAGE_PLAINS_CHEST,LootTables.VILLAGE_DESERT_HOUSE_CHEST,LootTables.VILLAGE_SAVANNA_HOUSE_CHEST,LootTables.VILLAGE_SNOWY_HOUSE_CHEST,LootTables.VILLAGE_TAIGA_HOUSE_CHEST,LootTables.FISHING_TREASURE_GAMEPLAY), Set.of(EntityType.CAT) );`

Here we're using the `registerCraftableCollectableCoinItem` from the `CollectableCoinFeature` to pass in the lowest drop multiplier, loot table values, maximum number in circulation, the loot tables to be included in, and the mobs to drop from.

## Registering Inventory Effect Coins

In Lucky Coins, which utilizes the Inventory Effect Coins, I register the Lucky Copper Sheep Coin using the following method:

`InventoryEffectCoinFeature.registerCraftableInventoryEffectCoinItem( "lucky_copper_sheep_coin", CollectableCoinFeature.COPPER_VALUE, CoinFeature.COPPER_RARITY, CollectableCoinFeature.COPPER_DROP_CHANCE, 1, 1, 1, CoinFeature.COPPER_FLIP_CHANCE, CollectableCoinFeature.COPPER_MAXIMUM_IN_CIRCULATION, Set.of(LootTables.VILLAGE_SHEPARD_CHEST), Set.of(EntityType.SHEEP), List.of(StewEffects.ABSORPTION) );`

The `registerCraftableInventoryEffectCoinItem` method in `InventoryEffectCoinFeature` is like a Collectable coin but accepts 1 additional parameter of `StewEffect` objects. I use the `StewEffect` class because it already tracks the status effect and duration. To make this simpler, I created a `StewEffects` class that provides some default duration's for every effect in Lucky Coins and Cursed Coins.

## Registering Edible Coins

In Edible Coins, I register the Edible Copper Villager Coin using the following method:

`EdibleCoinFeature.registerEdibleCoinItem( "edible_copper_" + CoinFeature.COIN_STRING, EdibleCoinFeature.COPPER_FOOD, CoinFeature.COPPER_RARITY, 0, EdibleCoinFeature.COPPER_DROP_MAXIMUM, EdibleCoinFeature.IRON_DROP_CHANCE, 1, 1, 1, StructuresIncludeCoinsFeature.COPPER_LOOT_TABLES, MobsDropCoinsFeature.COPPER_MOB_DROPS );`

The `registerEdibleCoinItem` method in `EdibleCoinFeature` is one of the simpler registration methods. An additional parameter after the `mobDrops` parameter allows you to provide a `List` of `StewEffect` objects. In addition to that, I don't register Edible Coins using a `Craftable` method so they won't do anything when placed in the crafting table and I set their currency value to 0.