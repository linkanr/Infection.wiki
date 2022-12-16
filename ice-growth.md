Ice Growth spreads density in a way that resembles crystallization.

<img src="https://user-images.githubusercontent.com/53443024/208129046-84909b63-12c8-4b7f-bc74-37ceca2a79b2.png" align="right" height="200" width="200">
To get the growth to start you need a background density value on the points that the Ice Growth to appear (around 0.4 should work). This is necessary because the microsolver needs density to remove and blur around the ice-formation to be able to avoid growth in concave areas.
Try this out by scattering points on a grid, give all points density=0.4, then select one point and give it density=1.


The point distribution, as well as "number of points to advect to" (under the settings in the infection initialize) plays a huge role in the resulting shape of the ice-growth.

To emulate the shape of a snowflake, you need to distribute the points hexagonally (to match ice's crystalline structure). You can do this with the "divide" SOP and "compute dual" enabled, and then extract centroid on the primitives. It should look like the image on the right. Then you need to set "number of points to advect to" to 7 (1 self + 6 neighboring points).



***


Examples:

***

Constant Growth: 0.0002

Own Weight: 0.2

Amount: 150

<img src="https://media.giphy.com/media/suR3vuDSB3hD2oBL5R/giphy.gif">

***

Constant Growth: 0.0002

Own Weight: 0.2

**Amount: 50**

<img src="https://media.giphy.com/media/Q4Vz8OPckbZJfni3dO/giphy.gif">

***

Constant Growth: 0.0002

**Own Weight: 0.05**

Amount: 150

<img src="https://media.giphy.com/media/1fUM9ph7OqbY2Wf1lg/giphy.gif">


***

Constant Growth: 0.0002

**Own Weight: 0.5**

Amount: 150

<img src="https://media.giphy.com/media/DOUhS99poCYbcnaWyP/giphy.gif">


***

**Constant Growth: 0.01**

Own Weight: 0.2

Amount: 150

<img src="https://media.giphy.com/media/aVUQOqNlgIyVriDTez/giphy.gif">


***

**Constant Growth: 0.00005**

Own Weight: 0.2

Amount: 150

<img src="https://media.giphy.com/media/tEBBDcOl1NWF9dYe6v/giphy.gif">



***

Constant Growth: 0.0002

Own Weight: 0.2

Amount: 150

_Uneven point distribution_

<img src="https://media.giphy.com/media/rvBVWsENc8qHxYZgxu/giphy.gif">

