Regions define a segment of 3D space around a block being evaluated. They can be defined in one of three ways: Scaled cuboids, bounded positions, and spherical radii. If a region would check any position outside the boundaries of the world, either below or above where blocks can exist, that position is ignored.

# Bounds
* `min`
* `max`

Bounded positions define two discrete XYZ positions relative to the evaluated block. For example, a block being evaluated at world position [6, 84, -12] by a region of `{"min": [-1, -1, -1], "max": [4, 4, 4]}` would check all positions between [5, 83, -13] and [10, 88, -8].

# Scale
* `size`

A scaled cuboid uses a single 3D vector at which the evaluated block is placed in the centre. For instance, a region of `{"size": [6, 1, 6]}` would check all positions between [-3, 1, -3] and [3, 1, 3] relative to the block's position in the world.

# Spheres
* `radius`

Spherical regions check all blocks within a given radius from the evaluated block, placing it at the centre of regular sphere.