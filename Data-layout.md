AOS attempt:
Create different buffers for each possible particle layout.
Eg. one for the kind that has position and color, and a different one that has position, color and velocity.

Have different compute shaders for the different generators that will emit new particles for given positions.
Will we need different generators for each kind of particle? Maybe we just need to know the offset to the position data in the struct from a cbuffer.

We can have multiple updaters for color, position, etc. 

All these compute shaders will run one after another.

SOA attempt:
Let's have a position buffer, a color buffer, a velocity buffer, so on...
The generation becomes quite simple, we just set a new position.

Updating for example the color would be hard though. What if not all kinds of particles have color? What will the layout be like?
I think in the SOA case we'd need a separate SET of buffers for each possible particle layout.
