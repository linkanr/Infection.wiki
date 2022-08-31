Force adds force to the particles, this is later passed on to the [[solver core]] and is multiplied by the timestep before its added to the velocity.

**Activation**
This turns the micro solver on and off.

**Add force to empty cells**
If this is checked all particles will get a force each frame if unchecked only particles containing density will get a force

**Force** 
This is linear force added to all particles. 

**Add noise**
This option adds a noise to the force. The noise is an anti-aliased noise with a time parameter that can be edited in order to animate it. $T/$F is a simple option for adding animation 


