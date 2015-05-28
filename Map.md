The game is played on a 3-dimensional Cartesian grid composed of **voxels**. Each voxel represents a cubic area of space measuring one meter on all sides.
Voxels are identified with an integer triple coordinate `(x, y, z)`. The coordinate system obeys the right-hand rule.
When the map is drawn graphically, voxels with increasing x-coordinates are drawn from left to right
and voxels with increasing y-coordinates are drawn from bottom to top.

A voxel may have zero or more occupants. Occupants include solid blocks of material (e.g. stone walls), robots, tools, and machines.

Occupants have the following properties which determine how they interact with the voxel they are in and the surrounding voxels:
- whether the occupant impedes movement through the voxel
- whether the occupant impedes the flow of fluids through the voxel
- whether the occupant is resting on the floor (if this is the case and the voxel underneath it is removed, the occupant may fall)
- whether the occupant can support an object resting on it from above

A given object (such as a very large machine) may occupy more than one voxel.
