> **! The PhysicsServer is WIP !**

The PhysicsServer stores every collidable object (currently only CollisionShapes) and is responsible to compute the collisions between objects. For this the collidable objects call the calculate_broad_phase_collision() and the calculate_narrow_phase_collision() functions with the useed collision type. These functions in turn call the corresponding private collision functions (e.g _broad_phase_collision_aabb()).

To detect collisions between two collidable objects the objects have to be registered in the PhysicsServer first using register_collision_shape() and can be unregistered using unregister_collision_shape().

# WIP
- Except for AABB collision detection every form of detection still needs to be implemented.
- QuadTree or Grid needs to be implemented