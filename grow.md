Grow adds a constant growth on the edges of the density. This is done with a simple blur and sharpening effect. 
This gives you a very uniform outward growth.

## Amount
This is the amount per second that is added. With 25 fps, a value of 25 will add 1.0 density per frame

## Remap Ramp
This is the sharpening so a more s-shaped ramp will give you a more defined growth while a linear gives a somewhat 
blurred growth.

The default values have some sharpening on them as is very clear if you compare it to a more linear ramp:

### Default
<img src="https://user-images.githubusercontent.com/53443024/218106906-28c5391b-7792-45fc-a919-bc4183d3e037.png" align="center" width=480>

<img src="https://user-images.githubusercontent.com/53443024/218106392-31911baa-d114-49e4-a196-06c17686cbcc.gif" align="center" width=280 height=280>

### Linear
<img src="https://user-images.githubusercontent.com/53443024/218107278-0e23c4ac-a6d7-4415-9493-6867012dd882.png" align="center" width=480>

<img src="https://user-images.githubusercontent.com/53443024/218107134-90f7e248-d032-4c34-8ada-f0e42248bd1b.gif" align="center" width=280 height=280>

### Stepped
<img src="https://user-images.githubusercontent.com/53443024/218107613-e1e4400d-198d-4a1c-b33b-99ca90e92f4c.png" align="center" width=480>

<img src="https://user-images.githubusercontent.com/53443024/218107711-bc0f4b46-8bb2-4676-a3a0-a6848d5d5a3c.gif" align="center" width=280>

## Noise
Before exporting the growth to the solver you may apply a noise to be multiplied with the growth. 

Settings:

<img src="https://user-images.githubusercontent.com/53443024/218120550-8b31332b-acd3-4ba5-9ae4-3a66400fc556.png" align="center" width="480">

Noise Profile:

<img src="https://user-images.githubusercontent.com/53443024/218117308-1c20a56c-8ef5-4cc5-b2f4-e11a881db505.gif" align="center">

Result:

<img src="https://user-images.githubusercontent.com/53443024/218117415-65ef1cb2-6d04-4587-9817-46fbd915508c.gif" width="280" align="center">

### Noise Name
_continue from here_

