The copy sop is basically a Copy To Points tailored for the Infection toolset. This node is intended to be used in conjunction with [[animation sop]].

Toggle "Input Animation" to have the source geometry's animation driven by @animation (provided in [[animation sop]]).

The "Copy Mode" dictates which of the two copy processes is used. 

"Copy To Points" uses the regular workflow for copy to points with animation offset: Copy To Points sop inside a foreach loop and a timeshift for the input geometry. For a floating animation attribute, this is very resource heavy. Use "integer frame animation" to enable points with the same rounded integer value to be processed simultaneously, which yields a performance boost at the cost of losing frame-interpolation.

It is highly recommended to use the "Alembic" Copy Mode. It's the fastest method performance-wise and you're free to use floating animation attributes without any performance hits. 
To use this mode: start by exporting your source-geometry as an alembic. Add an "alembic" sop (Alembic Delayed Load Primitives) and connect it to "infection copy". That's it!

_Note: The viewport tends to bug when viewing the copied alembics and it might look like the animation offset only works for a few objects, or none at all. Add an "Unpack" sop to check if the issue resolves. If the alembics look normal unpacked, they will be rendered correctly as packed so no worries.
Also, when rendering in Redshift, you need to turn on "Enable Alembic Procedural" in the Redshift ROP._

See [[animation and copy workflow]] for an example of the workflow involving animated geo, the animation node and the copy sop.