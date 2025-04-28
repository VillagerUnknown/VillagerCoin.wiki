_This page is a work in progress._

# Creating Coin Stacks

You can use the `CoinStackBlocksFeature` to create Coin Banks or use as a reference to create your own methods.

The `CoinStackBlocksFeature` includes a `registerCoinStackBlock` method to simplify the registration process. This method accepts a value for the stack as the third parameter.

In addition to registering the Block, we need to register an `AbstractCurrencyValueBlockEntity` Block Entity for it's functionality. To make it easier, the `CoinStackBlocksFeature` includes a `registerCoinStackBlockEntities` method you can pass a `BlockEntityType.Builder` containing your custom coin stacks to as the first parameter.

Due to the Block Entity, you will need to extend the abstract classes provided to create your own Block and Block Entity:

- `AbstractCoinStackBlock` for the Block.
- `AbstractCurrencyValueBlockEntity` for the Block Entity.

To wrap it all up you'll need to add the block to the `coin_stack` block tag.

For information on how to create blocks visit https://docs.fabricmc.net/develop/blocks/first-block