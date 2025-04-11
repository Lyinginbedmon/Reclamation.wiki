A block predicate is a flexible data object used in multiple places throughout Reclamation to define what blocks are valid for different checks.

All values in a block predicate are optional, with a completely blank predicate returning false regardless of the block it is given. All values support either a singular entry or a set, and will validate if the given block meets any one criteria. For instance, specifying a block and a value will validate true if the given block only has the value.

* `block(s)`

One or more block IDs (such as `minecraft:stone` or `reclamation:cracked_stone_brick_slab`)

* `state(s)`

One or more block state structures, including the block ID and all values in its properties (waterlogged, facing, age, etc.)

* `tag(s)`

One or more block tags, such as `#minecraft:stone`.

* `property` or `properties`

One or more string values referring to the names of different block properties, all of which must be present for a given block to pass the check.

* `value(s)`

One or more sets of property names and their corresponding values (such as `{ waterlogged: true }`). All entries of at least one entry must be present and identical in a given block to pass the check.