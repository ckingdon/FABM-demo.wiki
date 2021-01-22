## fabm/src/models/pml/carbonate/carbonate.F90
The form of the carbonate model demostrated here is included with FABM as a legacy example only. Comments from `carbonate.F90` explain this:
```CONSOLE
 ! !MODULE: fabm_pml_carbonate --- shell around carbonate chemistry model by
 ! Jerry Blackford (Plymouth Marine Laboratory), adapted for FABM by Jorn Bruggeman
 !
 ! This code is maintained as example and to support old model setups.
 ! New simulations should use the updated version of this code distributed with
 ! ERSEM (http://ersem.com).
```

As was the case with [[npzd.F90|Key Functions: 0D GOTM NPZD#npzdF90]], `carbonate.F90` has key subroutines and utilizes [[header files and fortran preprocessor macros|Key Functions: 0D GOTM NPZD#header files and fortran preprocessor macros]]

```FORTRAN
subroutine initialize(self, configunit)
  ! sets initial conditions for model(s) by
  ! getting parameters from .yaml file
subroutine do(self, cache)
  ! uses type_interior_cache
  ! sets some one-time reusable variables then updates cache array for each spatial "unit"
subroutine do_surface(self,_ARGUMENTS_DO_SURFACE_)
  ! Air-sea exchange for the carbonate system model
```

initialize() sets up dependencies (i.e. coupling), and state variables