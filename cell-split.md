The cell split tries to create clusters of points and when these reach the size threshold moves them apart by injecting [[v@force]]
It also tries to keep created cluster apart. 
You need a quite even distribution of points for the split to work really well. Its recommended that if you do a scatter try to keep the relax itterations
at a high amount and not use the default 10. 

Parameters

Size Threshold:
Sets the max size a cluster can be. Since the size is calculated as a volume a good starting point can be 0.01 multiplied by size . So for a 1 by 1 grid a good starting size can be 0.01 while for a 10 by 10 it would rather be at 1. 

Split size = 0.03 <BR>
<img src="https://media.giphy.com/media/kg2OG87fcGjQNnVCHm/giphy.gif" align="center">

Split size = 0.01 <BR>
<img src="https://media.giphy.com/media/zxsjNObez2BVOg49Nw/giphy.gif" align="center">

Split force amount:
This is the amount of force that is injected a the split frame. A higher value will make the cells shoot out further from its neighbors.

Separation amount:
A constant force that moves it aways from other cells that are within the Avoid max threshold.

Avoid max distance:
The max distance to look for other clusters. The value i a multiplicator on the average separation distance. So a value of 30 equals the size of 30 particles.

Separtion amount 0.02 Max avoidance 30 <BR>
<img src="https://media.giphy.com/media/jUw9nL2s2na1qKxIud/giphy.gif" align="center">

Separtion amount 0.2 Max avoidance 30 <BR>
<img src="https://media.giphy.com/media/hUpe0a2fN0ql6VSCSI/giphy.gif" align="center">

Separtion amount 0.2 Max avoidance 80 <BR>
<img src="https://media.giphy.com/media/MmqE6HsNFx7tp7KQ0s/giphy.gif" align="center">


Relative resolution:
This is a downsample in order to make the solver run faster. It lowers precision a bit but can give a little speed boost.

Maintain shape:
This is a experiential gradiant advection that tries to keep the cells shape a little better and give it a little bit more organic look. This should probably be kept quite low 