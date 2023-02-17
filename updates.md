2023-02-17
Version 2.1

Core:
- Update to how the solver core handles force so its more stable with increased substeps
- New advanced options for the solver core that makes it easier to integrate with other solvers.

Micro solvers:
- Added Thumbs for minisolvers
- Help buttons with links to wikipage and explanatory gifs
- Option to visualize noise for microsolvers
- New algorithm for cell splitt making it more stable
- Update to Build sharp so it also has unsharp mask option

Post nodes:
- Complete rework of copy node to support animated alembics
- Complete rework of the uv node to support manually added cops and
support for dithering and more resolution in uv-distorted areas.

Other changes:
- Example hips available for download
- Rework of the cofigure nodes so that they now use the sop solver.
- Lots of bug-fixes





2022-12-16
Version 2.0
New sop solver
Group support for all microsolves
Complete rework of visualiztion
2 new microsolvers - Cell split and Ice growth
Fast configure setups for a fast workflow
Tons of minor changes and bugfixes

2022-09-30
Added support for custom vectors to be used in Ray Transfer on [[emit from geo]].

2022-09-29
Added support for velocity transfer on Inside Placement on [[emit from geo]].

2022-09-21
V1.1 Update to the [[copy sop]] and [[animation sop]] node. The copy node now has an input animation length that can be used to set how long the incoming animation should be.

Update to [[attribute copy]] with the option of multiplying instead of adding from an external sop. This lets you clear density mid-simulation.

2022-08-31
Update to [[spread out]] that now works a bit more intuitively. Fix to [[emit from geo]] that had problems with sub steps. Added
[[attribute copy]] that uses point number for adding density. 


2022-08-26
Initial release 
