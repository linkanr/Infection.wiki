The solver core works with the given [[attributes]] that is initialized in combination with the [[microsolvers | list of microsolvers]]. 

The following settings can be altered:

**[[smooth_max_density]]** will try to smooth out values over [[f@max_density]]
**Smoothing iterations** is the number of times it tries to smooth out each frame.

**[[Dissipation]]**
Dissipation amount is the amount of density loss as a fractional value over 1 second. A value of .1 will make a make a partice of density 1.0 loose 10% of its value in a second. 

**Constant dissipation**
If this is check the dissipation value is absolute. 

**Ramp dissipation**
This is a ramp where the min and max values can be set to make high or low density values dissipate more or less.

**Advect Velocity**
This is a value ranging from 0-1 that determines how much velocity that should move when the density moves. A value of 1 moves all the velocity while 0 moves none. 

**Max Velocity** This is a hard clamp on speed. 

**Visualization** 
Here you can set pscale and a color ramp over density. You also have the option of scaling the particles with your density. This is useful if you are doing infections inside a particle field. 

**Collisions** 
With [[collisions]] enabled you can use standard static objects with a volume represenation. The collider mass can be increased to make density and velocity more bouncy. 