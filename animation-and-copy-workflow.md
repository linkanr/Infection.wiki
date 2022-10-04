When using [[animation sop]] and [[copy sop]] there are few things to consider. All of the examples below uses the tag system for driving animation set in the [[animation sop]]

Here is a short tutorial explaining the workflow: [Animation Workflow](https://vimeo.com/756793822)

The [[animation sop]] has a default of just outputing a normalize [[f@animation]] attribute that can be used to drive animated geo.
This can i turn be tweaked by changing the animation lenght as well as the animation ramp. 

This is then feed into the [[copy sop]] second input and combined with an animated geo in the first input. 

The input animation lenght is the amount of frames you want to use in your first input. THIS DOES NOT CHANGE THE LENGHT OF THE FINAL ANIMATION. 
This is instead completly driven by the animation lenght set by the animation sop. 

Since this workflow requires a loop over every point it is really slow. A faster option is to let the [[animation sop]] put out an integer frame animation
this is then used directly to offset the input animation in the [[copy sop]] This is a lot faster but does not align the input animation to the animtion lenght so if you do this you will either have to sync the animation lenght with the input animation without any randomness or you will end up with a endframe that is not in sync with your endframe in the input animation. 