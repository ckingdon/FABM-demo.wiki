**hydrodynamic model**: **hydrodynamic model**: [GOTM homepage](https://gotm.net/portfolio/) | [GOTM code](https://github.com/gotm-model/code)  
**biogeochemical models**: not yet implemented     
**FABM-demo files**: [1d-gotm-erie-npzd](https://github.com/NOAA-GLERL/FABM-demo/tree/main/1d-gotm-erie-npzd)  

This is an attempt to develop a reasonable model for the Lake Erie central basin. The directory [1d-gotm-nnsa-npzd](https://github.com/NOAA-GLERL/FABM-demo/tree/main/1d-gotm-nnsa-npzd) contains many yaml files that where used to test parameters and settings.

Most of the `in_dat` data files were extracted from the 2018 FVCOM NetCDF grid. Sea surface temperature came from GLSEA. The temperature profile was pulled from the 2018 CHRP 4 mooring. 

The goal is to develop a model using meteorological forcings to make a temperature profile that resembles the observed CHRP mooring data.

### notes:
I've trouble getting a realistic thermal profile, and the GOTM model simulation produces a shallow thermocline.

I recently discovered that GOTM has a lake branch .. maybe this will help in that regard.

https://github.com/gotm-model/code/tree/lake

https://groups.google.com/u/1/g/gotm-users/c/RQjdIa3-kJo/m/Pf0f7LsiAQAJ



#

Note that the files provided by GOTM in their test cases repository seem to be an accumulation of files used in past and current versions of GOTM. That is, ***some*** files are outdated, redundant, unnecessary, and/or refer to past configuration formats (i.e. .nml files). Ideally, only the necessary files for the configurations used in these demonstration scenarios will be preserved in the associated [NOAA-GLERL FABM-demo repo](https://github.com/NOAA-GLERL/FABM-demo).
