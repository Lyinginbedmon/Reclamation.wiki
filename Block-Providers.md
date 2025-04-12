Block providers, like [block predicates](https://github.com/Lyinginbedmon/Reclamation/wiki/Block-Predicates), are a reusable data structure for specifying information that different parts of Reclamation use to determine what block(s) to place during the decay process. Just as with block predicates, block providers have a variety of optional values that can be left out of their definitions in JSON files if not needed.

When more than one option is provided, composed of any combination of blocks or block states, the provider will choose one at random when requested.

## `block(s)`

One or more block IDs, such as `minecraft:stone` or `["minecraft:stone", "minecraft:cobblestone"]`. Entries in this value are given to other systems as their default blockstate, so it is best used for blocks that are largely static, like most blocks placed during world generation (stone, grass, etc.) instead of more complex blocks like stairs and chests.

## `state(s)`

One or more blockstate definitions, such as `{"Name": "minecraft:stone_brick_slab", "Properties": { "type": "top", "waterlogged": "false" }}`. Entries in this value are given to other systems as the specific blockstate described.