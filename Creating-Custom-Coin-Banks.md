_This page is a work in progress._

# Creating Coin Banks

You can use the `CoinBankBlocksFeature` to create Coin Banks or use as a reference to create your own methods.

The `CoinBankBlocksFeature` includes a `registerCoinBankBlock` method to simplify the registration process.

In addition to registering the Block, we need to register an `AbstractCurrencyValueBlockEntity` Block Entity for it's functionality. To make it easier, the `CoinBankBlocksFeature` includes a `registerCoinBankBlockEntities` method you can pass a `BlockEntityType.Builder` containing your custom coin banks to as the first parameter.

Due to the Block Entity, you will need to extend the abstract classes provided to create your own Block and Block Entity:

- `AbstractCoinBankBlock` for the Block.
- `AbstractCurrencyValueBlockEntity` for the Block Entity.

To wrap it all up you'll need to add the block to the `coin_bank` block tag.

For information on how to create Blocks visit https://docs.fabricmc.net/develop/blocks/first-block