The decay library holds all information provided by the current datapack about when certain blocks in the world should decay, how often, and what happens when they do. The library is composed of individual decay entries, with multiple entries able to refer to the same kinds of block, which are stored inside individual JSON files in the datapack.

As a point of optimisation, it is generally recommended to have as few entries in the library as possible, as decay usually has to check every entry in the library for every decay update enacted. Macros in specific were added to allow the centralisation of different behaviours affecting similar blocks into fewer decay entries. In short, the smaller the library, the lower its impact on CPU and memory usage.

For demonstration of how to organise a decay library in your datapack, refer to the [default entries supplied by the mod](https://github.com/Lyinginbedmon/Reclamation/tree/main/fabric/src/main/generated/data/reclamation).

# Decay Entry

Decay entries all contain the following information in their JSON file, with all elements being optional unless specified otherwise:

## `name`

A purely-descriptive name for ease of user-comprehension, usually also the file name.

## `chance`

This section determines the likelihood of a valid decay entry being acted upon from a given decay event, whether natural or artificial. If it is left unspecified, the chance is treated as 100%.

### `base_chance`

A value between 0 and 1, which generally represents the minimum chance that the block will decay. If absent, the base chance is treated as 1 (100%)

### `modifier(s)`

A set of one or more chance modifiers that can affect the overall chance of decay, both positively (for conditions that make decay more likely) or negatively (for conditions that inhibit decay).

Each modifier has the following information:

#### `amount`

A number that is added to the base chance according to the operation

#### `operation`

One of three options: add_value, add_multiplied_base, add_multiplied_total. These function identically to vanilla attribute modifiers.

#### `multiplier`

A calculator that looks for nearby blocks according to a predicate, converts the tally into either a percentage of a maximum count or a flat value, and raises it to a given power. This then affects the overall value of this modifier when applied to the decay chance. This is frequently used to elevate the decay chance based on factors such as the presence of blocks nearby that this block decays into (like iron into exposed iron when there are more rusted blocks in the vicinity).

Multipliers are extremely versatile, with a wide variety of optional variables.
* `minimum` - The lowest value the multiplier can return, usually 0
* `maximum` - The highest value the multiplier can return, usually 1
* `result` - An overriding value that is always returned by the multiplier regardless of any other details
* `use_tally_as` - Either flat_value (to use the tally itself) or percent_of_capacity (to use the tally as a percent of the search function's `capacity`)
* `power` - The power the result is raised to, usually 1 for linear calculations (1, 2, 3, etc.) but can be adjusted for more specific results
* `search` - A search function for identifying relevant blocks in the vicinity
* * `capacity` - How many valid blocks the search can find at most, also used by `use_tally_as` when set to percent_of_capacity, defaults to 10
* * `range` - How far away from the original block (in all directions) the function should look, defaults to 4
* * `area` - A 3D vector version of `range`, allowing the function to only search vertically or horizontally or any variation inbetween
* * `looking_for` - A standard [block predicate](https://github.com/Lyinginbedmon/Reclamation/wiki/Block-Predicates) and the only mandatory value within the search function

## `condition(s)`

A set of one or more [decay conditions](https://github.com/Lyinginbedmon/Reclamation/wiki/Decay-Conditions). In order for a decay entry to be valid for a given block, all of the conditions must be met. Conditions can be grouped together using the `and` and `or` conditions, inverted to fail when they would succeed (and vice-versa), and given descriptive names for readability.

If unspecified, every block is treated as valid regardless its context or circumstances.

## `function(s)`

A set of one or more [decay functions](https://github.com/Lyinginbedmon/Reclamation/wiki/Decay-Functions). These are applied to a given block in order, which can result in different effects depending on how they are ordered. For instance, the Fall function will prevent later functions from operating if it successfully makes the block fall, unless it was already on the ground.

# Decay Macro
A decay macro is identical in all respects to a regular decay entry, save that it lacks a chance value or calculation. It is used by other features to reduce the need to write the same things repeatedly or to collect behaviours together into centralised files (such as with placing ivy on a valid block face)