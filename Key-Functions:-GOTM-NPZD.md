The NPZD biogeochemical model used here is included with the FABM and is described in comments at the top of the npzd.F90 source file. It is based on [Burchard et al, 2005](References).

Briefly, the model considers four state variables (nutrients, phytoplankton, zooplankton, detritus) while calculating nutrient availability (nutrient uptake by phytoplankton), light availability, grazing of zooplankton on phytoplankton, phytoplankton excretion, zooplankton excretion, remineralization of detritus to nutrients, phytoplankton mortality, and zooplankton mortality (eqs 28-35, respectively).

#
#### fabm-gotm-npzd.yaml
The `parameters:` section of fabm-gotm-npzd.yaml are decribed in Table 4 of Buchard et al 2005.
#

#### fabm/src/models/gotm/npzd.F90
Each of the seven processes represented by equations 28-35 are found in `npzd.F90`. Preprocessor variables are used, so it is easier to interpret the source code after 'filtering' through the preprocessor.
#

#### header files and fortran preprocessor macros
`npzd.F90` begins with `#include "fabm_driver.h"`.  
`"fabm_driver.h"` contains `#include "fabm.h"`.  
Both `.h` header files are expanded while `make`ing the `fabm0d` model executable. To capture the macro-expanded version of an `.F90` file, use the fortran preprocessor `fpp` command.

```CONSOLE
fpp -help

fpp -P -I/full/path/to/git/fabm/src/drivers/0d -I/full/path/to/fabm-demo/git/fabm/include npzd.F90 npzd_fpp.F90
```
This will create a preprocessor macro-expanded version of `npzd.F90` named `npzd_fpp.F90`. **Note that you must specify a new file name, othewise the input file will be overwritten.** `-I` is used to point to the directories that hold the `.h` files referenced by `npzd.F90`. There is no manpage for `fpp`.


#### npzd.F90
The "do()" subroutine does much of the model work. It performs the flux calculations described in Burchard et al 2005, and subsequently writes them to the output NetCDF file for each time step. The preprocessor macro variables (in caps) make this subroutine difficult to understand.

```FORTRAN
   subroutine do(self, _ARGUMENTS_DO_)
      class (type_gotm_npzd), intent(in) :: self
      _DECLARE_ARGUMENTS_DO_

      real(rk)            :: n, p, z, d, par, I_0
      real(rk)            :: iopt, rpd, primprod, g, dn
      real(rk), parameter :: secs_pr_day = 86400.0_rk

      ! Enter spatial loops (if any)
      _LOOP_BEGIN_

         ! Retrieve current (local) state variable values.
         _GET_(self%id_n,n) ! nutrient
         _GET_(self%id_p,p) ! phytoplankton
         _GET_(self%id_z,z) ! zooplankton
         _GET_(self%id_d,d) ! detritus

         ! Retrieve current environmental conditions.
         _GET_(self%id_par,par)          ! local photosynthetically active radiation
         _GET_SURFACE_(self%id_I_0,I_0)  ! surface photosynthetically active radiation

         ! Light acclimation formulation based on surface light intensity.
         iopt = max(0.25*I_0,self%I_min)

         ! Loss rate of phytoplankton to detritus depends on local light intensity.
         if (par >= self%I_min) then
            rpd = self%rpdu
         else
            rpd = self%rpdl
         end if

         ! Define some intermediate quantities that will be reused multiple times.
         primprod = fnp(self%rmax, self%alpha, n, p + self%p0, par, iopt)
         g = fpz(self%gmax, self%iv, p, z + self%z0)
         dn = - primprod + self%rpn*p + self%rzn*z + self%rdn*d

         ! Set temporal derivatives
         _ADD_SOURCE_(self%id_n,dn)
         _ADD_SOURCE_(self%id_p,primprod - g - self%rpn*p - rpd*p)
         _ADD_SOURCE_(self%id_z,g - self%rzn*z - self%rzd*z)
         _ADD_SOURCE_(self%id_d,rpd*p + self%rzd*z - self%rdn*d)

         ! If an externally maintained DIC pool is present, change the DIC pool according to the
         ! the change in nutrients (assuming constant C:N ratio)
         if (_AVAILABLE_(self%id_dic)) _ADD_SOURCE_(self%id_dic,self%dic_per_n*dn)

         ! Export diagnostic variables
         _SET_DIAGNOSTIC_(self%id_dPAR,par)
         _SET_DIAGNOSTIC_(self%id_PPR,primprod*secs_pr_day)
         _SET_DIAGNOSTIC_(self%id_NPR,(primprod - self%rpn*p)*secs_pr_day)

      ! Leave spatial loops (if any)
      _LOOP_END_
   end subroutine do
```
#### npzd_fpp.F90
The all-caps preprocessor macros in `npzd.F90` above are expanded here. fpp macros can be tracked through `fabm.h`, for example ...   

`_ARGUMENTS_DO_` --> `_ARGUMENTS_INTERIOR_`
`_ARGUMENTS_INTERIOR_` --> `cache`

`_GET_(variable,target) target` --> `cache%read _INDEX_SLICE_PLUS_1_(variable%index)`

`_ADD_SOURCE_(variable,value)` --> ` _ADD_(variable%sms,(value)*self%rdt__)`
`_ADD_(variable,value)` --> `cache%write _INDEX_SLICE_PLUS_1_(variable%sum_index) = cache%write _INDEX_SLICE_PLUS_1_(variable%sum_index) + (value)`

All of this is to indicate that in order to decode key functions or subroutines like `do()`, it is helpful to track macros through the referenced `.h` files. This is made significantly easier by using the `fpp` command (above).


array of biogeochemial state variables + environmental conditions in a given "cell" with dimensions dictated by the hydrodynamic host model|

```FORTRAN
   subroutine do(self, cache)
      class (type_gotm_npzd), intent(in) :: self
      type (type_interior_cache),intent(inout) :: cache;

      real(rk)            :: n, p, z, d, par, I_0
      real(rk)            :: iopt, rpd, primprod, g, dn
      real(rk), parameter :: secs_pr_day = 86400.0_rk

! Enter spatial loops (if any)
      

! Retrieve current (local) state variable values.
         n = cache%read (self%id_n%index) ! nutrient
         p = cache%read (self%id_p%index) ! phytoplankton
         z = cache%read (self%id_z%index) ! zooplankton
         d = cache%read (self%id_d%index) ! detritus

! Retrieve current environmental conditions.
         par = cache%read (self%id_par%index)          ! local photosynthetically active radiation
         I_0 = cache%read_hz (self%id_I_0%horizontal_index)  ! surface photosynthetically active radiation

! Light acclimation formulation based on surface light intensity.
         iopt = max(0.25*I_0,self%I_min)

! Loss rate of phytoplankton to detritus depends on local light intensity.
         if (par >= self%I_min) then
            rpd = self%rpdu
         else
            rpd = self%rpdl
         end if

! Define some intermediate quantities that will be reused multiple times.
         primprod = fnp(self%rmax, self%alpha, n, p + self%p0, par, iopt)
         g = fpz(self%gmax, self%iv, p, z + self%z0)
         dn = - primprod + self%rpn*p + self%rzn*z + self%rdn*d

! Set temporal derivatives
         cache%write (self%id_n%sms%sum_index) = cache%write (self%id_n%sms%sum_index) + ((dn)*self%rdt__)
         cache%write (self%id_p%sms%sum_index) = cache%write (self%id_p%sms%sum_index) + ((primprod - g - self%rpn*p - rpd*p)*self%rdt__)
         cache%write (self%id_z%sms%sum_index) = cache%write (self%id_z%sms%sum_index) + ((g - self%rzn*z - self%rzd*z)*self%rdt__)
         cache%write (self%id_d%sms%sum_index) = cache%write (self%id_d%sms%sum_index) + ((rpd*p + self%rzd*z - self%rdn*d)*self%rdt__)

! If an externally maintained DIC pool is present, change the DIC pool according to the
! the change in nutrients (assuming constant C:N ratio)
         if (self%id_dic%index/=-1) cache%write (self%id_dic%sms%sum_index) = cache%write (self%id_dic%sms%sum_index) + ((self%dic_per_n*dn)*self%rdt__)

! Export diagnostic variables
         cache%write (self%id_dPAR%write_index) = par
         cache%write (self%id_PPR%write_index) = primprod*secs_pr_day
         cache%write (self%id_NPR%write_index) = (primprod - self%rpn*p)*secs_pr_day

! Leave spatial loops (if any)
      
   end subroutine do
```

be sure to include:
* pointers to key code base locations for functions/inputs/outputs in that are linked to models/papers/equations
* point directly to FABM repo, and others if possible
* unpack pre-processor macros/variables
