
# Custom scripting 
- let the user write its own simulation algorithms
- Basic C style programming language
- Flow control (if, for, while, do while)
- predefined variables (PI, TAU, ...)

# Simulations
- CollisionShapes
- ForceFields
- Rigidbodies (needs elaboration on how to combine them with collissionshapes)
- Shallow water simulations
- SPH Simulation
- Lattice Boltzmann Simulation
- Add implicit simulation calculations (e.g. implicit Euler for ParticleEmitter)
- Boids: Add different viewing areas (especially circle and arcs)

# Tech
- dedicated 2D renderer (instead of creating shapes for every instance)
- 3D renderer
- Render the viewport onto an FrameBufferObject (FBO) and let ImGUI render the FBO
- More drawing capabilities in the DrawPen (e.g. drawing circles)

# Design
- Better UI

# Other
- Predefined setups for exercises

# Known bugs
- The IDs for DearImGUI have duplicates