
The following attributes are used by the [[solver core]]:
Attributes that should be present on the source:
Point:

[[f@density]] = This is the main attribute, f@growth, f@extra_growth & f@advected_growth is added each frame. The amount added is divided by the timestep.

[[f@fuel]]= This is subtracted when [[growth]] is added. Density can not grow if there is no fuel present

[[f@moveable]]= This is the amount of density that can be advected each second. So with a framerate of 25 and moveable of 1 0.04 points of density is moved each frame

[[f@max_density]]= this is the max amount of density a single particle can contain. If the value moves beyond this the solver will (if [[smooth_max_density]] is check) try to smoothen this out

[[i@id]] = Id of each particle

[[i[]@near_points]]= The points used by both the solver as well as most microslvers. The amount can be increased with the "number of points to advect to" under the settings in the infection initialize

Detail:

[[i@has_fuel]]= A boolean telling the solver to use fuel. 

[[i@has_max_dens]]= A boolean telling the solver to use a max value for density.

[[f@pt_average_dist]]= The average distance between points. This is calculated automatically and is used to keep consistency when the scale change. 

[[i@gl_spherepoints]]= A boolean telling the viewport to draw particles as spheres.

The following attibutes are genereated by the solver:

[[f@growth]]= the amount of growth to be added each frame is divided by the timestep so a fps of 25 requires 25 in order to add 1 in one frame.

[[f@temp_growth]]= temporary growth that is added by microsolvers and then added to the growth by the solver core

[[f@advected_growth]]= Growth added by advection this does not effect fuel

[[f@extra_growth]]= Growth added by smoothing etc, does not effect fuel

The following attibutes are used by the post sops

[[f@animation]] Can be either a normalized float ranging from 0-1 or a integer (or float) counting upwards towards the animaiton lenght in frames
 