Position predicates define a list of comparisons of different axises of a given coordinate to target values. The predicate only succeeds if the given coordinates meet all defined comparisons.

Each comparison is defined with the following three data entries:
* `axis`
* `operation`
* `value`

Axis can be `x`, `y`, or `z`, and refers to the successive components of a 3D position in the world. The player's exact position coordinates are displayed in the debug screen (F3) on the left-hand side near the middle next to "XYZ". Specifically, position predicates only accept whole values, such as those next to "Block" directly under those coordinates.

The value is self-explanatory, it's the other half of the comparison against which the value of the axis will be compared.

# Comparisons

The `operation` field of a position predicate entry can be any standard comparison operator value. These include:
* `=` for when the two values are equal
* `!=` for when the two values aren't equal
* `>` for when the coordinate value is greater than the target value
* `>=` for when the coordinate value is equal to or greater than the target value
* `<` for when the coordinate value is lower than the target value
* `<=` for when the coordinate value is lower than or equal to the target value

For example, consider the following position predicate:

`[{"value": 6, "axis": "x", "operation": ">="}, {"value": 12, "axis": "x", "operation": "<"}]`

This predicate would succeed only if the X value of the coordinate was at least 6 and less than 12. By combining comparisons like these, we can precisely define any 3D region within a given world.