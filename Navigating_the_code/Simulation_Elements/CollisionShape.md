> **! CollisionShapes are WIP !**

CollisionShapes should be moved either like particles, through external forces, or by the user using keyboard inputs (not yet implemented). The update function first moves the collision shapes, updates the bounding volumes, invokes the broad phase collision detection on the PhysicsServer and, if this returns true, invokes the narrow phase collision detection on the PhysicsServer. If this also returns true the CollisionShape tries to compute the distance it needs to travel back so that no collision occurs anymore.


# Broad phase collision
For broad phase collision detection the CollisionShape.h defines AABBs and OBBs in 2D.

# Narrow phase collision
There is no narrow phase collision implemented yet.