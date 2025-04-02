The decay library holds all information provided by the current datapack about when certain blocks in the world should decay, how often, and what happens when they do. The library is composed of individual decay entries, with multiple entries able to refer to the same kinds of block, which are stored inside individual JSON files in the datapack.

# Decay Entry

Decay entries all contain the following information in their JSON file:

* base_chance

A value between 0 and 1 representing the likelihood that a given block will be affected by this entry when it receives a decay update

* catalysts (optional)

A definition of the effect of nearby blocks on the likelihood of this entry applying, including the range away from the initial block to look ("range"), the maximum number of applicable blocks that can contribute to the likelihood ("cap"), and a block predicate ("target") describing which blocks count towards that limit. If a given block has no catalysts nearby, it will always have at least 10% of the normal likelihood defined by base_chance.

* conditions

A set of one or more decay conditions.

* functions

A set of one or more decay functions.

* name (optional)

A purely-descriptive name for ease of user-comprehension.