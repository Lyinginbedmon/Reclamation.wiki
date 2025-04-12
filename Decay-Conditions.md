Conditions are used to test if a given decay entry can be applied to a given block. This does not need to be representative of what functions will be applied to the block, and can simply be used to more-tightly constrain what blocks are affected, such as to ensure only iron blocks become rusted iron blocks.

In addition to being representable by either their id or a complete object, just like [decay functions](https://github.com/Lyinginbedmon/Reclamation/wiki/Decay-Functions), decay conditions can also optionally be given a `inverted` value to reverse their logic (making them succeed whenever their criteria are not met, as opposed to when they are). For instance `{"id":"reclamation:air_above","inverted":"true"}` would only succeed if there was no empty space above the affected block.

For ease of comprehension, individual conditions can also be given a `name` value. This is purely cosmetic.

# Available Conditions

## or
* `set`

Contains a set of other decay conditions in `set` and succeeds if any of them succeeds. Note that the conditions inside of `set` can themselves be `or` or `and` conditions, allowing for flexible boolean logic to be assembled.

## and
* `set`

Identical to `or`, but only succeeds if all of its enclosed conditions succeeds.

## adjacent_to
* `at_least`
* `faces`
* `look_for`

Succeeds if the affected block has blocks matching the `look_for` [block predicate](https://github.com/Lyinginbedmon/Reclamation/wiki/Block-Predicates) on any of its adjacent positions. The exact minimum number of matching neighbour positions can be defined with `at_least` and the directions checked can be specified with `faces`. For instance, `{"id":"reclamation:exposed","at_least":3,"faces":["north","south","east","west"],"look_for":{"block":"minecraft:stone"}}` would succeed if any 3 horizontal neighbours are stone.

## air_above

Succeeds if there is air or a replaceable block (such as short grass or glow lichen) above the affected block.

## exposed
* `at_least`
* `faces`

Similar to `adjacent_to` but lacking a specifiable block predicate, succeeds if the affected block has air on any of its faces.

## has_property
* `properties`

Succeeds if the affected block has all properties of matching values in the `properties` object, for instance `{"facing":"north","waterlogged":"true"}` would isolate all waterlogged North-facing blocks.

## in_rain

Succeeds if there is currently rain on top of the block, including with respect to humidity in the biome it is located within.

## is_block
* all values available to [block predicates](https://github.com/Lyinginbedmon/Reclamation/wiki/Block-Predicates)

Succeeds if the affected block meets the criteria of the block predicate. This is usually the first condition in any given [decay entry](https://github.com/Lyinginbedmon/Reclamation/wiki/Decay-Library#decay-entry), as it is used to specify the block(s) that the decay entry affects.

## on_ground

Succeeds if there is a non-replaceable block with a solid upwards face beneath the affected block.

## sky_above

Succeeds if the area directly above the block has unobstructed sky view, similar to how a daylight sensor works.

## supported
* `at_least`
* `faces`

Similar to `exposed`, Succeeds if enough neighbouring blocks are non-replaceable and have a full solid face towards the affected block, like a torch on a wall.

## unsupported
* `at_least`
* `faces`

The opposite of `supported`, provided as its own decay condition for convenience.