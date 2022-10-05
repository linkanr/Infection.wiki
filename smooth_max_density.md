By checking this parameter on the [[solver core]] the solver will try to smooth out areas with a [[density]] over [[f@max_density]]
A higher number of iterations makes this more efficient but will also be slower.


***
To visualize how smooth_max_density works, we assigned a few points with @density = 5 and colored values over 1 as red:
![ColorRamp](https://user-images.githubusercontent.com/53443024/194005918-b8ef1c92-2e85-4b0c-89d0-5ad8ff664dc4.png)
# 


![smoothingOFF](https://user-images.githubusercontent.com/53443024/194003383-036157ee-171f-4f34-9b9c-75cb7f453d8f.png)

<img src="https://media.giphy.com/media/Up4k4f5bMXMjyVoZCr/giphy.gif" width="480">

# 
![smoothingON](https://user-images.githubusercontent.com/53443024/194003450-38a7e259-b347-4f81-9f7c-e75a817931cc.png)

<img src="https://media.giphy.com/media/zwVp89tj97b1hiq82T/giphy.gif" width="480">