The NPZD biogeochemical model ([Burchard et al, 2005](References)) demonstrated here is included with FABM. A brief description can be found in the comments at the top of `npzd.F90`.

The model employs four state variables (nutrients, phytoplankton, zooplankton, detritus) while considering nutrient availability (nutrient uptake by phytoplankton), light availability, grazing of zooplankton on phytoplankton, phytoplankton excretion, zooplankton excretion, remineralization of detritus to nutrients, phytoplankton mortality, and zooplankton mortality (eqs 28-35, respectively).
#

#### /drivers/fabm0d.F90 reads external dependencies (env_nns_annual.dat)

```FORTRAN
! Open the file with observations of the local environment.
LEVEL1 'init environment'
LEVEL2 'reading local environment data from:'
LEVEL3 trim(env_file)
call init_input()
call light%configure(method=2, path=env_file, index=1, name='shortwave radiation')
call temp%configure(method=2, path=env_file, index=2, name='temperature')
call salt%configure(method=2, path=env_file, index=3, name='salinity')
call register_input(light)
call register_input(temp)
call register_input(salt)
```
#

#### general notes on FABM biogeochemical models
* biogeochemical models are listed in each respective research group’s `*_model_library.F90` file
* the group's model code files are contained in their directory
```COLSOLE
[~]$ tree ../git/fabm/src/models/gotm/

gotm/
├── gotm_model_library.F90
├── ergom.F90
├── fasham.F90
├── light.F90
└── npzd.F90
```
* GOTM is an exception: it is a hydrodynamic host model, but it is tied to several FABM built-in models, including NPZD
* preprocessor populates .F90
* `#include fabm_driver.h` points to `fabm.h`
* "do" subroutines contain a spatial wrapper loop; this is used when the physical host model has higher dimension than the 0D aquarium scenario
* most biogeochemical models are structured similarly to `npzd.F90` in that they have subroutines and functions that do the work, handle source and sink terms (production and destruction matrices), and calculate fluxes between state variables

```FORTRAN
subroutine initialize(self, configunit)
  ! sets initial conditions for model(s) by
  ! getting parameters from .yaml file
subroutine do(self, cache)
  ! uses type_interior_cache
  ! sets some one-time reusable variables then updates cache array for each spatial "unit"
subroutine do_ppdd(self, cache,pp,dd)
  ! same as do(), but considers production and destruction matrices
function fnp(rmax, alpha, n, p, par, iopt)
  ! phytoplankon growth limited by light and nutrients
function fpz(gmax, iv, p, z)
  ! zooplankton grazing on phytoplankton
```
* `cache` 
  * is type_*_cache and defined by `fabm_types.F90`
  * is an array with dimensions dictated by physical host model
  * contains biogeochemical state variables and environmental conditions 
  * used only internally by FABM

More details below ...
#

#### fabm-gotm-npzd.yaml
The `parameters:` and `initialization:` blocks of [[fabm-gotm-npzd.yaml|Model Inputs: GOTM NPZD#fabm-gotm-npzdyaml]] are explained in [Burchard et al, 2005](References). Table 3 describes the `initialization:` block where the initial concentrations of the four state variables are set.
|Table 3 |
|:------:|
|<img src="https://github.com/NOAA-GLERL/FABM-demo/blob/main/99-graphics/Burchard-et-al-2005-Tab03.png" width="500">|
|[[/images/Burchard-et-al-2005-Tab03.png]]|
|![Table 3](/images/Burchard-et-al-2005-Tab03.png)|
|<img src="https://github.com/NOAA-GLERL/FABM-demo/wiki/images/Burchard-et-al-2005-Tab03.png" width="500">|
|<img src="images/Burchard-et-al-2005-Tab03.png" width="500">|

Table 4 describes the `parameters:` block that sets empirical constants for the model.

Table 4 | Equations 28 - 35
:------:|:---------:
<img src="https://github.com/NOAA-GLERL/FABM-demo/blob/main/99-graphics/Burchard-et-al-2005-Tab04.png" width="400">|<img src="https://github.com/NOAA-GLERL/FABM-demo/blob/main/99-graphics/Burchard-et-al-2005-eq28-35.png" width="400">
#

#### fabm/src/models/gotm/npzd.F90
The seven processes that are represented by equations 28-35 (above) comprise the model and are found in `npzd.F90`. Preprocessor variables are used extensively. Interpreting the source code is made easier by expanding the preprocessor macros.
#

#### header files and fortran preprocessor macros
`npzd.F90` points to `#include "fabm_driver.h"`, and `fabm_driver.h` subsequently points to `#include "fabm.h`.  

Both `.h` header files are expanded behind the scenes when `make` is run and the `fabm0d` model executable is created. The macro-expanded code is not preserved, so in order to view it the fortran preprocessor (`fpp` command) can be used to write the file to disk. There is no manpage for `fpp`. Use `fpp -help` to see options.  

```CONSOLE
[~]$ fpp -P -I/full/path/to/git/fabm/src/drivers/0d \
            -I/full/path/to/fabm-demo/git/fabm/include npzd.F90 npzd_fpp.F90
```
This will create a preprocessor macro-expanded version of [`npzd.F90`](https://github.com/NOAA-GLERL/FABM-demo/blob/main/99-src_examples/npzd.F90) named [`npzd_fpp.F90`](https://github.com/NOAA-GLERL/FABM-demo/blob/main/99-src_examples/npzd_fpp.F90). ***Note that you must specify a new file name, otherwise the input file will be overwritten.***  
`-I` is used to point to the directories that hold the `.h` files referenced by `npzd.F90`. 
#

#### fabm/include/fabm.h
Here are some macros that are used in `npzd.F90` as they are defined by [`fabm.h`](https://github.com/fabm-model/fabm/blob/master/include/fabm.h):

```C
#define _ARGUMENTS_INTERIOR_ cache
...
! For BGC models: FABM arguments to routines implemented by biogeochemical models.
#define _ARGUMENTS_DO_ _ARGUMENTS_INTERIOR_
...
! For BGC models: read/write variable access.
#define _GET_(variable,target) target = cache%read _INDEX_SLICE_PLUS_1_(variable%index)
...
#define _ADD_(variable,value) cache%write _INDEX_SLICE_PLUS_1_(variable%sum_index) = cache%write _INDEX_SLICE_PLUS_1_(variable%sum_index) + (value)
...
! For BGC models: Expressions for setting space-dependent FABM variables defined on the full spatial domain.
#define _ADD_SOURCE_(variable,value) _ADD_(variable%sms,(value)*self%rdt__)
```

`_ARGUMENTS_DO_` expands to `_ARGUMENTS_INTERIOR_`  
`_ARGUMENTS_INTERIOR_` expands to `cache`  

`_GET_(variable,target) target` expands to `cache%read _INDEX_SLICE_PLUS_1_(variable%index)`  

`_ADD_SOURCE_(variable,value)` expands to ` _ADD_(variable%sms,(value)*self%rdt__)`  

`_ADD_(variable,value)` expands to `cache%write _INDEX_SLICE_PLUS_1_(variable%sum_index) = cache%write _INDEX_SLICE_PLUS_1_(variable%sum_index) + (value)`  

**`cache`** is an array of biogeochemial state variables + environmental conditions in a given "cell" with dimensions dictated by the hydrodynamic host model (0D: aquarium, 1D: vertical column, 3D: XYZ)

All of this is only to explain that in order to better understand functions and subroutines like `do()`, it is helpful to track macros through the referenced `.h` files. This is made significantly easier by using the `fpp` command explained above.  
#

#### use diff to compare npzd.F90 and npzd_fpp.F90
`|` character marks lines that are different between the two files. Both files are shown in sections below for better readability. Preprocessor variables are `_IN_ALL_CAPS_`.

```FORTRAN
[~/../models/gotm]$ diff -W 140 -y npzd.F90 npzd_fpp.F90

subroutine do(self, _ARGUMENTS_DO_)                               |     subroutine do(self, cache)                                       
   class (type_gotm_npzd), intent(in) :: self                              class (type_gotm_npzd), intent(in) :: self                    
   _DECLARE_ARGUMENTS_DO_                                         |        type (type_interior_cache),intent(inout) :: cache;            
                                                                                                                                         
   real(rk)            :: n, p, z, d, par, I_0                             real(rk)            :: n, p, z, d, par, I_0                   
   real(rk)            :: iopt, rpd, primprod, g, dn                       real(rk)            :: iopt, rpd, primprod, g, dn             
   real(rk), parameter :: secs_pr_day = 86400.0_rk                         real(rk), parameter :: secs_pr_day = 86400.0_rk               
                                                                                                                                         
   ! Enter spatial loops (if any)                                 |  ! Enter spatial loops (if any)                                      
   _LOOP_BEGIN_                                                   |                                                                      
                                                                                                                                         
      ! Retrieve current (local) state variable values.           |  ! Retrieve current (local) state variable values.                   
      _GET_(self%id_n,n) ! nutrient                               |           n = cache%read (self%id_n%index) ! nutrient                
      _GET_(self%id_p,p) ! phytoplankton                          |           p = cache%read (self%id_p%index) ! phytoplankton           
      _GET_(self%id_z,z) ! zooplankton                            |           z = cache%read (self%id_z%index) ! zooplankton             
      _GET_(self%id_d,d) ! detritus                               |           d = cache%read (self%id_d%index) ! detritus                
                                                                  |                                                                      
      ! Retrieve current environmental conditions.                |  ! Retrieve current environmental conditions.                        
      _GET_(self%id_par,par)          ! local photosynthetically  |           par = cache%read (self%id_par%index)          ! local photo
      _GET_SURFACE_(self%id_I_0,I_0)  ! surface photosyntheticall |           I_0 = cache%read_hz (self%id_I_0%horizontal_index)  ! surfa
                                                                                                                                         
      ! Light acclimation formulation based on surface light inte |  ! Light acclimation formulation based on surface light intensity.   
      iopt = max(0.25*I_0,self%I_min)                                         iopt = max(0.25*I_0,self%I_min)                            
                                                                                                                                         
      ! Loss rate of phytoplankton to detritus depends on local l |  ! Loss rate of phytoplankton to detritus depends on local light inte
      if (par >= self%I_min) then                                             if (par >= self%I_min) then                                
         rpd = self%rpdu                                                         rpd = self%rpdu                                         
      else                                                                    else                                                       
         rpd = self%rpdl                                                         rpd = self%rpdl                                         
      end if                                                                  end if                                                     
                                                                                                                                         
      ! Define some intermediate quantities that will be reused m |  ! Define some intermediate quantities that will be reused multiple t
      primprod = fnp(self%rmax, self%alpha, n, p + self%p0, par,              primprod = fnp(self%rmax, self%alpha, n, p + self%p0, par, 
      g = fpz(self%gmax, self%iv, p, z + self%z0)                             g = fpz(self%gmax, self%iv, p, z + self%z0)                
      dn = - primprod + self%rpn*p + self%rzn*z + self%rdn*d                  dn = - primprod + self%rpn*p + self%rzn*z + self%rdn*d     
                                                                                                                                         
      ! Set temporal derivatives                                  |  ! Set temporal derivatives                                          
      _ADD_SOURCE_(self%id_n,dn)                                  |           cache%write (self%id_n%sms%sum_index) = cache%write (self%i
      _ADD_SOURCE_(self%id_p,primprod - g - self%rpn*p - rpd*p)   |           cache%write (self%id_p%sms%sum_index) = cache%write (self%i
      _ADD_SOURCE_(self%id_z,g - self%rzn*z - self%rzd*z)         |           cache%write (self%id_z%sms%sum_index) = cache%write (self%i
      _ADD_SOURCE_(self%id_d,rpd*p + self%rzd*z - self%rdn*d)     |           cache%write (self%id_d%sms%sum_index) = cache%write (self%i
                                                                  |                                                                      
      ! If an externally maintained DIC pool is present, change t |  ! If an externally maintained DIC pool is present, change the DIC po
      ! the change in nutrients (assuming constant C:N ratio)     |  ! the change in nutrients (assuming constant C:N ratio)             
      if (_AVAILABLE_(self%id_dic)) _ADD_SOURCE_(self%id_dic,self |           if (self%id_dic%index/=-1) cache%write (self%id_dic%sms%sum
                                                                  |                                                                      
      ! Export diagnostic variables                               |  ! Export diagnostic variables                                       
      _SET_DIAGNOSTIC_(self%id_dPAR,par)                          |           cache%write (self%id_dPAR%write_index) = par               
      _SET_DIAGNOSTIC_(self%id_PPR,primprod*secs_pr_day)          |           cache%write (self%id_PPR%write_index) = primprod*secs_pr_da
      _SET_DIAGNOSTIC_(self%id_NPR,(primprod - self%rpn*p)*secs_p |           cache%write (self%id_NPR%write_index) = (primprod - self%rp
                                                                                                                                         
   ! Leave spatial loops (if any)                                 |  ! Leave spatial loops (if any)                                      
   _LOOP_END_                                                     |                                                                      
end subroutine do                                                       end subroutine do                                                
```
#


#### npzd.F90
The "do()" subroutine does much of the model work. It performs the flux calculations described in Burchard et al 2005, and subsequently writes results from each time step to the output NetCDF.

<details><summary>click to see npzd.F90</summary>
<p>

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

</p>
</details>

#

#### npzd_fpp.F90: macro-expanded
Preprocessor macros in `npzd.F90` above are expanded here. 

<details><summary>click to see npzd_fpp.F90</summary>
<p>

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

</p>
</details>

#




