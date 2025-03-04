The ParticleEmitter manages Particles that can be configured with an initial velocity or a constant acceleration.

The update function updates the particles, stops the emitting if the emitter is set to oneshot and the lifecycle is over and spawns new particles.

The render method renders all particles that are alive.

# Particles
The particle class stores the position, velocity and lifetime of the particle. Its update function updates the velocity and position using the explicit Euler method and tests whether its lifetime is over.