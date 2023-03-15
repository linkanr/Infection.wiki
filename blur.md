Blur blurs the density by using the [[i[]@near_points]]
When using a higher number of neighbor points the blur size increase but also takes a longer time to compute

***

### Amount
<img src="https://user-images.githubusercontent.com/53443024/225257103-64af61b8-1254-4dd8-a790-5cc09086bf4d.png" align="center" width="480">

<img src="https://user-images.githubusercontent.com/53443024/223760656-b1597bf6-6949-4e48-a753-1ec3d0049d97.gif" align="center">

The stability of the blur is highly affected by substeps. In this case we use Amount=50 and 1 substeps, which causes the blur to start oscillating in a reaction-diffusion pattern.

<img src="https://user-images.githubusercontent.com/53443024/225265466-85dbcf5c-8951-418e-8b28-7c4b679506da.png" align="center" width="480">

<img src="https://user-images.githubusercontent.com/53443024/225262951-00e48eeb-2d45-48ee-9bc7-e56ddd87b6a8.gif" align="center" width="480">

Here we increased the substeps to 2.

<img src="https://user-images.githubusercontent.com/53443024/225266412-6e64a8c4-017e-4fca-9e82-fdce65f271b1.png" align="center" width="480">

<img src="https://user-images.githubusercontent.com/53443024/223760715-bcb3a138-02dd-4888-a0c4-36fe5360b1f1.gif" align="center">

***
### Blur affects fuel

Dictates if the underlying fuel gets blurred with the density. 

<img src="https://user-images.githubusercontent.com/53443024/225267200-044cdce5-cc9d-4e56-b428-1f9765d5f748.png" align="center" width="480">

<img src="https://user-images.githubusercontent.com/53443024/223761505-32a21363-a2f4-40fa-bf10-ab7042a7e843.gif" align="center">

***

### Number of points to advect to

The `Number of points to advect to` setting affects the propagation of the blur. Increasing the number causes the blur to affect a larger area.

<img src="https://user-images.githubusercontent.com/53443024/225268515-b8ae674f-6650-4223-852b-48dcb775da7f.png" align="center" width="480">

<img src="https://user-images.githubusercontent.com/53443024/223760919-3350f2ce-bdae-4f3a-a81f-529ad8cb9bd2.gif" align="center">
