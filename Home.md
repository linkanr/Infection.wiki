Welcome to the Infection wiki!

We will try to add more stuff here as soon as we have time. 

Please see the following playlist of tutorials for a basic understanding:
https://vimeo.com/showcase/9648101

The [[solver core]] works with density as a main attribute. 
It will both advect as well as grow density. 

The advection is done with force(v@force) that turns into velocity(v@v) just like the pop solver. 
The growth is handled by an attribute called f@growth that the solver adds to the current density. 

See [[attributes]] for a more detailed info on attributes

