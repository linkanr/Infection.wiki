Disspation controls the amount of density lost each second. 
The default is set to relative this means that with a value of 1 the cell will loose 100% of its density. This is however executed each subframe 
and its always based on the current density, this means that it will never really reach zero. If you rather want a constant dissipation check the checkbox for that. 
With constant dissipation you instead control the absolute amount lost each second. 

By default the amount is set to zero 


![dissipation1](https://user-images.githubusercontent.com/40108832/193565903-81a88065-bd92-45a2-8e51-38d68bd618d4.png)
![](https://media.giphy.com/media/8I7EtQHsXcFYwTd6LJ/giphy.gif)


***

When adding density the control ramp is set to a linear curve from 0-1. The ramp control how much density is lost in the high
respectively low density areas. To the left you have a value of zero and furthest to the right you have your [[f@max_density]] value.

![dissipation2](https://user-images.githubusercontent.com/40108832/193566181-acc2f8b8-ea9a-47d1-808a-e69c4f50a96b.png)
![](https://media.giphy.com/media/Sb2BSu8m5yg8KKqy5Y/giphy.gif)


***


With a straight ramp you will loose the same relative amount in both the high and low areas.
![dissipation3](https://user-images.githubusercontent.com/40108832/193566675-57f1d607-161d-4797-9173-82cc5881e1d8.png)
![](https://media.giphy.com/media/95aUdeHXBAzeYFilvq/giphy.gif)


***


With a ramp that ends i zero furhter to the right you will not loose any density in the low areas 
![dissipation4](https://user-images.githubusercontent.com/40108832/193567227-d60fdb27-bfa1-498a-a1db-19ae6f9bf599.png)
![](https://media.giphy.com/media/lujbs8Yg7AQXP3bW6l/giphy.gif)
