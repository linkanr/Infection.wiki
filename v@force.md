Works the same as in any other solver that uses v@force. The difference here is that [[f@density]] is advected instead of @P. When converted to velocity, the amount is multiplied with the timestep. Therefore a force of 1 will move will move density 1 unit each second. 

Note: The amount of density advected each second is affected by the [[f@moveable]] attribute.