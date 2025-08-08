Conditions are used to test if a given decay entry can be applied to a given block. This does not need to be representative of what functions will be applied to the block, and can simply be used to more-tightly constrain what blocks are affected, such as to ensure only iron blocks become rusted iron blocks.

In addition to being representable by either their id or a complete object, just like [decay functions](https://github.com/Lyinginbedmon/Reclamation/wiki/Decay-Functions), decay conditions can also optionally be given a `inverted` value to reverse their logic (making them succeed whenever their criteria are not met, as opposed to when they are). For instance `{"id":"reclamation:air_above","inverted":"true"}` would only succeed if there was no empty space above the affected block.

For ease of comprehension, individual conditions can also be given a `name` value. This is purely cosmetic.

# Available Conditions

## or
* `set`

Contains a set of other decay conditions in `set` and succeeds if any of them succeeds. Note that the conditions inside of `set` can themselves be `or` or `and` conditions, allowing for flexible boolean logic to be assembled.

## and
* `set`

Identical to `or`, but only succeeds if all of its enclosed conditions succeed.

## adjacent_to
* `at_least`
* `faces`
* `look_for`

Succeeds if the affected block has blocks matching the `look_for` [block predicate](https://github.com/Lyinginbedmon/Reclamation/wiki/Block-Predicates) on any of its adjacent positions. The exact minimum number of matching neighbour positions can be defined with `at_least` and the directions checked can be specified with `faces`. For instance, `{"id":"reclamation:adjacent_to","at_least":3,"faces":["north","south","east","west"],"look_for":{"block":"minecraft:stone"}}` would succeed if any 3 horizontal neighbours are stone.

## air_above

Succeeds if there is air or a replaceable block (such as short grass or glow lichen) above the affected block.

## altitude
* `operation`
* `threshold`

Succeeds if the number of blocks without a solid upward face below the current block meets the given comparison. See [light](https://github.com/Lyinginbedmon/Reclamation/wiki/Decay-Conditions#light).

## current_weather
* `weather`

Succeeds if the weather at the block's position is actively `clear`, `rain`, `snow`, or `thunder`. Differs to in_rain, in_snow, etc. in that it does not check if the weather is actually _on_ the block itself.

## depth
* `operation`
* `threshold`

Similar to [altitude](https://github.com/Lyinginbedmon/Reclamation/wiki/Decay-Conditions#altitude), but searching upwards for the last full block.

## dimension
* `target`

Succeeds if the block is within the given dimension, such as `minecraft:the_end` or `minecraft:overworld` or `minecraft:the_nether`.

## exposed
* `range`

Succeeds if the block has an unbroken path through adjacent and connecting block faces to any position that can access the sky. A maximum search range can be specified, otherwise the range is 32 blocks. This is most commonly used to distinguish "inside" and "outside". As one of the more computationally-expensive conditions, it is always checked last in any evaluation.

## has_property
* `properties`

Succeeds if the affected block has all properties of matching values in the `properties` object, for instance `{"facing":"north","waterlogged":"true"}` would isolate all waterlogged North-facing blocks.

## in_biome
* `biome(s)`
* `tag(s)`

Succeeds if the biome the block is in is either amongst those specified or has at least one of the specified biome tags.

## in_rain

Succeeds if there is currently rain on top of the block, including with respect to humidity in the biome it is located within.

## in_snow

Succeeds if there is currently snow on top of the block, including with respect to humidity in the biome it is located within.

## in_storm

Succeeds if there is currently rain on top of the block, including with respect to humidity in the biome it is located within, during a thunderstorm.

## is_air

Succeeds if the block is empty space.

## is_block
* all values available to [block predicates](https://github.com/Lyinginbedmon/Reclamation/wiki/Block-Predicates)

Succeeds if the affected block meets the criteria of the block predicate. This is usually the first condition in any given [decay entry](https://github.com/Lyinginbedmon/Reclamation/wiki/Decay-Library#decay-entry), as it is used to specify the block(s) that the decay entry affects.

## is_humid
* `value`
* `operation`

Succeeds if the biome humidity at the block's position meets the given comparison. See [light](https://github.com/Lyinginbedmon/Reclamation/wiki/Decay-Conditions#light).

## is_replaceable

Succeeds if the block can be replaced with a new one, such as short grass, air, or any liquid.

## is_solid_block
* `faces`

Succeeds if all faces of the block are solid (such as a block of stone or a barrier block) or if all given faces are solid (such as the back and underside of a stairs block)

## light
* `operation`
* `threshold`
* `type`

Succeeds if the light level at the block meets a given value and comparison. Type can be "sky", "block", or "all". Operation can be "=" for equal values, "!=" for unequal values, ">" for greater values, ">=" for greater or equal values, "<" for lower values, or "<=" for equal or lower values. For example, for a condition that succeeds when the block light is at least 8, the condition would be written `{"id":"reclamation:light", "operation":">=", "threshold":8, "type":"block"}`.

## macro
* `macro(s)`

Succeeds if all given macros are valid for the given block.

## near_entity
* `bounds`
* `predicate`
* `threshold`

Similar to [near_to](https://github.com/Lyinginbedmon/Reclamation/wiki/Decay-Conditions#near_to), but instead of blocks looks for enough entities that match the given [entity predicate](https://github.com/Lyinginbedmon/Reclamation/wiki/Entity-Predicates). This is useful for simulating behaviours of mobs that either operate too slowly (such as sheep eating grass) or not at all (such as livestock producing manure) as desired.

## near_to
* `bounds`
* `predicate`
* `threshold`

Succeeds if enough blocks within the [boundary area](https://github.com/Lyinginbedmon/Reclamation/wiki/Regions) around the block meet the given [block predicate](https://github.com/Lyinginbedmon/Reclamation/wiki/Block-Predicates).

## on_ground

Succeeds if there is a non-replaceable block with a solid upwards face beneath the affected block.

## position
* all values available to [position predicates](https://github.com/Lyinginbedmon/Reclamation/wiki/Position-Predicates)

Succeeds if the block's world position meets the criteria specified in the predicate.

## sky_above

Succeeds if the area directly above the block has unobstructed sky view, similar to how a daylight sensor works.

## supported
* `at_least`
* `faces`

Similar to `uncovered`, succeeds if enough neighbouring blocks are non-replaceable and have a full solid face towards the affected block, like a torch on a wall.

## temperature
* `value`
* `operation`

Succeeds if the biome temperature at the block's position meets the given comparison. See [light](https://github.com/Lyinginbedmon/Reclamation/wiki/Decay-Conditions#light).

## uncovered
* `at_least`
* `faces`

Similar to `adjacent_to` but lacking a specifiable block predicate, succeeds if the affected block has air on any of its faces.

## unsupported
* `at_least`
* `faces`

The opposite of `supported`, provided as its own decay condition for convenience.