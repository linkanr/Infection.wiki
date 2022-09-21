One of the [[post sops]]
 
The uv export sop has the capability of upressing the sim and export it as a uv map. Plug the sim in the first input and the uv mapped object in the second. 

One important thing to notice is that you currently need to have an input on the first frame for the chops network to not set the resolution to zero. 
If this is the case just clamp the time so that you have something on the first frame.

The relative resolution looks at the total point count and adjusts the size of the texture based on that. So if you have a million points and and relative
resolution of 1 you get a 1000 by 1000 map. With a resolution of 2 that amount is doubled, giving you a 2000 by 2000 map