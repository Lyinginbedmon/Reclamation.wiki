A block predicate is a flexible data object used in multiple places throughout Reclamation to define what blocks are valid for different checks.

All values in a block predicate are optional, with a completely blank predicate returning false regardless of the block it is given. All values support either a singular entry or a set, and will validate if the given block meets all given criteria. Note that if more than one value is provided for any variable, such as multiple distinct blocks, the tested block only needs to match with one entry.

Where an entry name is given as singular or plural, the singular version refers to a single entry, whereas the plural refers to a set of entries, bounded with square brackets (`[]`) and separated with a comma, eg `"blocks": ["minecraft:stone","mincraft:cobblestone"]` versus `"block": "minecraft:stone"`.

## `block(s)`

One or more block IDs, such as `"minecraft:stone"` or `["reclamation:cracked_stone_brick_slab","minecraft:cracked_stone_bricks"]`

## `state(s)`

One or more block state structures, including the block ID and all values in its properties (waterlogged, facing, age, etc.). For example, the default state of a brick stairs block would be `{"Name": "minecraft:brick_stairs", "Properties":{ "facing": "north", "half": "bottom", "shape": "straight", "waterlogged": "false"} }`

Since most use-cases don't require matching every single property of a block state, it is usually more expedient to use the block in `block` and then specify the only necessary properties and values in `value`.

## `tag(s)`

One or more block tags, such as `"#minecraft:stone"`.

## `property` or `properties`

One or more string values referring to the names of different block properties, all of which must be present for a given block to pass the check. This type of value is typically only used when `block` or `state` is not in use.

## `value(s)`

One or more sets of property names and their corresponding values, such as `{"waterlogged":"true"}`. All entries of at least one set of values must be present and identical to those of the given block to pass the check.