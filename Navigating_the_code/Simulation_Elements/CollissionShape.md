> **! CollissionShapes are WIP !**

CollissionShapes should be moved either like particles, through external forces, or by the user using keyboard inputs (not yet implemented). The update function first moves the collission shapes, updates the bounding volumes, invokes the broad phase collission detection on the PhysicsServer and, if this returns true, invokes the narrow phase collission detection on the PhysicsServer. If this also returns true the CollissionShape tries to compute the distance it needs to travel back so that no collission occurs anymore.


# Broad phase collission
For broad phase collission detection the CollissionShape.h defines AABBs and OBBs in 2D.

# Narrow phase collission
There is no narrow phase collission implemented yet.