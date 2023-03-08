# The workflow
The core elements to get the animation workflow going are three nodes:

[[tag]]

[[animation sop]]

[[copy sop]]

## Tag
Start by adding the [[tag]] microsolver in your infection system (or enable "Tag" under the "Output" tab if you're using the Infection SOP Solver). The tag node has a threshold parameter, and when a particle's density value exceeds the threshold, the particle will be tagged and the `@tag_time` attribute will be stored to drive the offset animation. 
Here's a visualization of the tagged particles:

<img src="https://media.giphy.com/media/8s5z5bpZqLCmH9kVvT/giphy.gif">

## Animation
Jump to the sop context and add an [[animation sop]]. Under "Method" you're given two ways to drive the animation: tag or density. If density is used, the animation will be purely driven by the density attribute. This means that if the [[animation sop]] outputs `@pscale`, the final pscale is therefore scaled by the particle's density value, which is useful if you want the animation to be continuously driven by the changing density, instead of having one single animation instance, which is the case for "tag" (here's an example where the pscale need to be driven by density: https://www.instagram.com/p/Cl6IQkigs8O/). However, if the density spreads too quickly and density grows from 0-1 in two frames, the whole animation range will be confined within those two frames. This can look very stiff so we recommend the "tag" method for most uses. One final note here about density driven animation is that we only recommend it for driving pscale, since the animation attribute it outputs might end up at unexpected values and is generally harder to control. For this reason we'll use the "tag" method in this walkthrough.

"Tag" is more mograph friendly, and offers more options for adjusting the timing and speed of the animation. The node reads the `@tag_time` of each particle and the animation is offset to the `@tag_time`. If you go to the "Animation" tab you will be greeted with a couple of friendly parameters: 

* Animation Length is pretty self explanatory: it drives the duration of the animation.

* Animation Random Length is the amplitude of a zero centered random value that's added to the animation length. This means an animation length of 24 frames and a random length of 12, a particle's animation length is either added or subtracted by a maximum of 12.

* Animation Ramp is really fun, it drives the animation curve. Need I say more?

If you're satisfied with your animation you may now choose the "Animation type" under "Settings". "Pscale" just writes out the animation on `@pscale`, while "Animation Attribute" (`@animation`) is used to drive the animation and timing of the source geometry in the [[copy sop]]. You may use two [[animation sop]] to have both `@pscale` and `@animation` driven.

In this example, we use two [[animation sop]]s with these settings:

Pscale Animation: 
<img src="https://user-images.githubusercontent.com/53443024/215774022-daf4b094-e350-44c8-8e10-32b2c95433d2.png" align="center">

Animation Attribute: 
<img src="https://user-images.githubusercontent.com/53443024/215774044-2137fad9-9d52-4245-acb8-c5b01ca57085.png" align="center">


## Copy

Next up we will add the [[copy sop]]. Start by changing the parameters: "Copy Mode" we set to "Alembic" (I'll explain why in a bit) and since we're manipulating the source geometry's animation, let's toggle "Input Animation" and set the "Input Animation Length" which is the duration of the source geometry's animation. The parameters should look like this:

<img src="https://user-images.githubusercontent.com/53443024/215776991-e3c3f715-70d7-4d1a-99ae-f98ba56c0a96.png">

Speaking of source geometry, let's prepare one right now! In this example we'll use a simple cube with a bend sop animation. 

<img src="https://media.giphy.com/media/uo7DXomFQA5CD4EkbI/giphy.gif">

The recommended process requires you to first export the source geometry as an alembic. Import the geometry with the alembic sop (Load As: Alembic Delayed Load Primitives) and connect it to the [[copy sop]]'s first input. Connect the infection particles in the second input and change the "Copy Mode" to "Alembic". A more thorough explanation as to why we add these extra steps to use alembics can be found on the wiki page for [[copy sop]], but the short and sweet version is that it's a lot faster and less resource heavy this way. By default, the node only reads `@pscale`, and "Input Animation" needs to be toggled if you want the `@animation` attribute to be used. 

I mentioned this at [[copy sop]], but it's important to note when using the alembic workflow, that the copied geometry's animation might seem to have unexpected timing:

<img src="https://media.giphy.com/media/hlZMCLWv4lprWEbC5m/giphy.gif">

You can debug this by appending an unpack sop. If the issue resolves, you're good to go and may keep the primitives packed. It'll look normal in the render, no worries :)

_Note: When rendering packed alembics in Redshift, you need to turn on "Enable Alembic Procedural" in the Redshift ROP._

# Result
<img src="https://media.giphy.com/media/JpB6qqtvEHumeIJRUZ/giphy.gif">