The uv export sop has the capability of upressing the sim and export it as a uv map. Plug the sim in the first input and the uv mapped object in the second. 
One important thing to notice is that you currently need to have an input on the first frame for the chops network to not set the resolution to zero. 
If this is the case just clamp the time so that you have something on the first frame