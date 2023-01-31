The animation sop is a [[post sops]] built to output animation applied to pscale or as an attribute called @animation. Change "Animation Type" to switch between the different output-modes.

Pscale can be used either for instances or just for the particles as is. There is both a temporal control as well as a global randomization.

Use "Animation Attribute" to append an @animation attribute, that can be used with the [[copy sop]] to offset the source geometry's animation. f@animation is by default a normalized attribute ranging from one to zero. If you toggle "Output Frame Animation", the @animation attribute will be converted to integer frames ranging from 1 to the animation length. Toggle "Float Frame Animation" to turn the frame animation into float, thus enabling interpolation between frames.

Orient can be built either from existing normals or estimated normals if none is provided. There are also some options for randomization.

See [[animation and copy workflow]] for an example of the workflow involving animated geo, the animation node and the copy sop.