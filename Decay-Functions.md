Decay Functions control what happens to a block and its immediate surroundings when a decay entry is applied to it. In most cases, this is converting it to a different block, but a wide variety of other functions are available.

When used in a decay entry, decay functions can be described as just their ID name (such as `"reclamation:to_air"`) or as an object with an `id` entry as well as other values for greater configuring (such as `{"id": "reclamation:convert", "convert_to":{"block": "minecraft:cobblestone"}}`).

# Available Functions

## bonemeal

Applies bonemeal to the block, as if a player had done so, causing crops to grow and grass & flowers to appear, depending on the affected block.

## cycle_blockstate_value
* `properties`

Increments one or more given blockstate properties (such as type, facing, waterlogged, etc.) in its `properties` list to their next logical value. This can for example be used to make horizontally-facing blocks like chests, stairs, furnaces, etc. spin by using `"properties": ["facing"]` or to make redstone repeaters change their delay by using `"properties": ["delay"]`.

## convert
* `convert_to`

Changes the affected block into whatever is provided by a [block provider](https://github.com/Lyinginbedmon/Reclamation/wiki/Block-Providers) in its `convert_to` value. If declared without a block provider, this function doesn't do anything.

## copy_blockstate_value
* `properties`

Similar to `cycle_blockstate_value`, but copies one or more blockstate values from the original state of the block being affected to its current state. This can be used to retain properties like orientation or waterlogging after changing the block with `convert`.

## dehydrate

Dries the block if it is waterlogged. Has no effect on blocks that cannot be waterlogged.

## drop
* `dropped_block`

Spawns a falling block entity below the block if it is possible to do so. The block dropped is provided by a [block provider](https://github.com/Lyinginbedmon/Reclamation/wiki/Block-Providers) in its `dropped_block` value. Unlike `fall`, this function does not interrupt further decay functions, as the block being decayed is not actually affected.

## fall

If there is space to fall through below the block, this function causes it to turn into a falling block entity and fall. If this function succeeds at doing so, all later functions are prevented from firing (because the decay system no longer knows where the block is).

## macro
* `macro(s)`
* `randomise`

Applies the given [macro](https://github.com/Lyinginbedmon/Reclamation/wiki/Decay-Library#decay-macro) to the block if possible. If multiple macros are provided, applies the first valid macro from the list. If `randomise` is set to true, also randomises the order of the macro list before testing.

## randomise_blockstate_value
* `properties`

Similar to `cycle_blockstate_value`, but randomises the given properties instead of changing their values logically. This can be used to make non-uniform changes after using `convert` rather than providing it with every potential blockstate of the same block.

For greater control, the properties can be provided as either a list (eg. `"properties":["type","waterlogged"]`) or with a set of discrete values to choose from (eg. `"properties":[{"name":"type","values":["bottom","top"]},"waterlogged"]`). This is especially useful for blocks with complex non-binary (true or false) properties such as stairs or slabs.

## set_blockstate_value
* `properties`

Sets all available values in the affected block to those given in the `properties` object (such as `{ "waterlogged": "true" }`).

## shuffle

Nudges the block in a random horizontal direction, provided there is an adjacent open space.

## sprout
* `count`
* `ignore_contents`
* `sprouted`
* * `growth`
* * `face`
* * `growth_by_face`

Places one or more blocks supplied by a [block provider](https://github.com/Lyinginbedmon/Reclamation/wiki/Block-Providers) in available spaces adjacent to the affected block.

Extremely configurable, this function can accept a `count` number to limit how many blocks are placed, and a true/false `ignore_contents` value to place blocks in positions they ordinarily wouldn't allow.

Additionally, its products can be described in the `sprouted` value with a single `growth` block provider, a set of directions in `face` will change where the function attempts to place things (such as `"face": ["up"]` for most flowers), and a `growth_by_face` object containing individual block providers per direction (such as `"up": {"block": "minecraft:poppy"}`) can be provided for extreme precision control. If `growth_by_face` is provided, the function will only attempt to place blocks in directions from the object (ie. if a provider is not included for the North direction, it will not place anything North of the affected block).

## to_air

Replaces the block with air, functionally causing it to vanish.

## waterlog

Waterlogs the block if it can be waterlogged.