Uses an external sop to add growth and or force

Short tutorial: [Emit from geo](https://vimeo.com/743065234)


***
**Emission Placement**

* Point Based:

Transfers density/force per point. Useful if you have preexisting attributes to affect the growth.

![pointBased](https://media.giphy.com/media/yMIJGPDpBSGKMAJd49/giphy.gif)

* Outside:

Emits density/force outside the geometry's boundaries. 

![Outside](https://media.giphy.com/media/Bcd5CQd1DwH1ORIysK/giphy.gif)

> Options:

> In the advanced tab you can set the blur iterations of the outside emission.
> You can also choose whether or not the density inside the geometry's boundaries should be cleared.

> Clear Density ON:

![Outside_ClearDensity](https://media.giphy.com/media/XtszeILAq0pmbd9eUj/giphy.gif)


* Inside:

Fills density/force inside the geometry's boundaries.

![Inside](https://media.giphy.com/media/0WtrpqkJL9oTqd3PVq/giphy.gif)

***

**Transfer Method**

* Contact:

Emits density/force by proximity from the source's points. (Based on the Attribute Transfer sop)

![Contact](https://media.giphy.com/media/XHMsQqXZCAYIRjm73d/giphy.gif)

* Ray:

Rays density/force from a distance. (Based on the Ray sop)

![Ray](https://media.giphy.com/media/I9N0uiD7FTM2vQmenO/giphy.gif)

> Options:

> You can enable Scale Emission by Distance to create a falloff based on the distance from the emission geo.
> Points under Min Distance will be multiplied with 1.
> Points over Max distance will be multiplied with 0.

![Ray_ScaleDist](https://media.giphy.com/media/0RA53JfZyuVoluNcMv/giphy.gif)


***




