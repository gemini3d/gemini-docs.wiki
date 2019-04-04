Issue:  checkerboarding (grid scale random oscillations) in equilibrium runs (usually open dipole grids)

Possible fixes:  

1)  Decrease resolution (increase grid viscosity and may wipe out artifacts)
2)  Increase artificial viscosity (xicon in phys_consts.f90).  This could impact stability so needs to be done with dare
3)  Recommended:  switch to first-order solver (for eq only; I've never see this to be necessary for disturbance runs).  In multifluid.f90 replace this:

!      param=backEuler3D(param,A,B,C,D,E,dt,x%dx1,x%dx1i)    !1st order method, likely deprecated but needs to be kept here for debug purposes, perhaps?
  param=TRBDF23D(param,A,B,C,D,E,dt,x)

with this:

      param=backEuler3D(param,A,B,C,D,E,dt,x%dx1,x%dx1i)    !1st order method, likely deprecated but needs to be kept here for debug purposes, perhaps?
!  param=TRBDF23D(param,A,B,C,D,E,dt,x)