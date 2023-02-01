Uses an external sop to add growth and or force

Short tutorial: [Emit from geo](https://vimeo.com/743065234)


***
## Emission Placement

### Point Based:

Transfers density/force per point. Useful if you have preexisting attributes to affect the growth.

<img src="https://user-images.githubusercontent.com/53443024/194008480-207c1610-998a-44d0-9440-0925e6c9f1da.png" align="center" width="480">

<img src="https://media.giphy.com/media/yMIJGPDpBSGKMAJd49/giphy.gif" align="center" width="400">

# 

### Outside:

Emits density/force outside the geometry's boundaries. 

<img src="https://user-images.githubusercontent.com/53443024/194008709-0c3005ec-f5e2-4607-a7fc-52d54de1c16d.png" align="center" width="480">

<img src="https://media.giphy.com/media/Bcd5CQd1DwH1ORIysK/giphy.gif" align="center" width="400">

> Options:

> In the advanced tab you can set the blur iterations of the outside emission.
> You can also choose whether or not the density inside the geometry's boundaries should be cleared.

<img src="https://user-images.githubusercontent.com/53443024/194008931-fc0ea210-83ca-4aa1-a732-be3e99c6a153.png" align="center" width="480">

<img src="https://media.giphy.com/media/XtszeILAq0pmbd9eUj/giphy.gif" align="center" width="400">

# 

### Inside:

Fills density/force inside the geometry's boundaries.

<img src="https://user-images.githubusercontent.com/53443024/194009705-1d64bf5c-2a6e-4350-bf66-e3d48b9bb70b.png" align="center" width="480">

<img src="https://media.giphy.com/media/0WtrpqkJL9oTqd3PVq/giphy.gif" align="center" width="400">

***

## Transfer Method

### Contact:

Emits density/force by proximity from the source's points. (Based on the Attribute Transfer sop)

<img src="https://user-images.githubusercontent.com/53443024/194008480-207c1610-998a-44d0-9440-0925e6c9f1da.png" align="center" width="480">

<img src="https://media.giphy.com/media/XHMsQqXZCAYIRjm73d/giphy.gif" align="center" width="400">

# 

### Ray:

Rays density/force from a distance. (Based on the Ray sop)

<img src="https://user-images.githubusercontent.com/53443024/194009804-eceeb9dd-2fac-49fb-b7aa-2c52b171fdd9.png" align="center" width="480">

<img src="https://media.giphy.com/media/I9N0uiD7FTM2vQmenO/giphy.gif" align="center" width="400">

> Options:

> You can enable Scale Emission by Distance to create a falloff based on the distance from the emission geo.
> Points under Min Distance will be multiplied with 1.
> Points over Max distance will be multiplied with 0.

<img src="https://user-images.githubusercontent.com/53443024/194010028-be0cf2c3-65e1-42be-827a-2b96f43db2a5.png" align="center" width="480">

<img src="https://media.giphy.com/media/0RA53JfZyuVoluNcMv/giphy.gif" align="center" width="400">

***




