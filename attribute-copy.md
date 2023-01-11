Uses an external sop to add [[f@growth]] or [[v@force]] based on the [[f@density]] and/or velocity of that object. The attributes used for adding/multiplying is matched by point numbers (as opposed to [[emit from geo]], that uses distance).


***

**Example**

![layout](https://user-images.githubusercontent.com/53443024/193785017-17432228-763e-45b4-9fd5-6c4c346d69db.png)

The points used for Infection is split into two parts. The first is initialized and sourced as the Infection Object. The second stream recieves an animated noise and is then connected to the second input.

Animated noise:
<img src="https://media.giphy.com/media/JEafMWngQhm6NYnHH9/giphy.gif" align="center">

Inside the dop network we add the Attribute Copy dop and get the path to the second input.

![settings](https://user-images.githubusercontent.com/53443024/193785040-d8426a6b-eb6e-4a4e-a9bf-7d32d881816a.png)

**Result:**
<img src="https://media.giphy.com/media/0ayPN2Zd9dXITkETTC/giphy.gif" align="center">