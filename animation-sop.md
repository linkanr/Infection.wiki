The animation sop is a [[post sops]] built to output a few things.
f@animation is by default a normalized attribute ranging from one to zero. But can also if frame animation is ticked instead be a int ranging from 1 to the animation lenght.

Pscale can be used either for instances or just for the particles as is. There is both a temporal control as well as a global randomization.

Orient can be built either from existing normals or if they dont exist the nodes tries to rebuild them. There are also some options for randomization 

See [[animation and copy workflow]] for an example of the workflow involving animated geo, the animation node and the copy sop