This page shows the entire process of running this scenario: model setup, run, and reviewing the resulting NetCDF file.

Only the `gotm` binary executable and this [[`gotm.yaml`]](https://github.com/NOAA-GLERL/FABM-demo/blob/main/1d-gotm-couette/gotm.yaml) file are required. No input data files are required. All necessary parameters (e.g. start/stop times, location, time step, depth and layers, etc) are specified in `gotm.yaml`.

## `gotm.yaml`



## run the model
```console
[~/fabm-demo/1d-gotm-couette]$ ./gotm gotm.yaml 2>&1 | tee log.couette

 ------------------------------------------------------------------------
 GOTM started on 2021/01/13 at 20:29:22                                  
 ------------------------------------------------------------------------
    init_gotm                                                            
 ------------------------------------------------------------------------
        Reading yaml configuration from: gotm.yaml                       
        configuring modules ....                                         
 ......
 ......
         70 %                                                           
         80 %                                                           
         90 %                                                           
        100 %                                                           
------------------------------------------------------------------------
   clean_up                                                             
   clean_meanflow                                                       
       de-allocation meanflow memory ...                                
       done.                                                            
   clean_turbulence                                                     
       de-allocating turbulence memory ...                              
       done.                                                            
   clean_observations                                                   
       de-allocate observation memory ...                               
       done.                                                            
   clean_tridiagonal                                                    
------------------------------------------------------------------------
GOTM finished on 2021/01/13 at 20:29:22                                 
------------------------------------------------------------------------
CPU time:                      0.4295760      seconds                   
Simulated time/CPU time:        201128.564167863                        
------------------------------------------------------------------------
GOTM:    v5.3-323-g9b80b810-dirty (master branch)                       
YAML:    0.1.0 (unknown branch)                                         
flexout: 0.1.0 (unknown branch)                                         
FABM:    v1.0.2-27-g3a0a3e8-dirty (master branch)                       
NetCDF:  4.5.0 of Apr 25 2018 15:35:52 $                                
------------------------------------------------------------------------
Compiler: Intel 17.0.6.20171215                                         


````

## couette-flow.nc header

## explore data with R

## example output

<img src="https://github.com/NOAA-GLERL/FABM-demo/blob/main/1d-gotm-couette/variable_plots/couette-flow-u.png" width="600">
<img src="https://github.com/NOAA-GLERL/FABM-demo/blob/main/1d-gotm-couette/variable_plots/couette-flow-num.png" width="600">
<img src="https://github.com/NOAA-GLERL/FABM-demo/blob/main/1d-gotm-couette/variable_plots/couette-flow-taux.png" width="600">






















**hydrodynamic model**: [GOTM homepage](https://gotm.net/portfolio/) | [GOTM code](https://github.com/gotm-model/code)  
**biogeochemical models**:  none   
**FABM-demo files**: [1d-gotm-couette](https://github.com/NOAA-GLERL/FABM-demo/blob/main/1d-gotm-couette)  

[Couette flow](https://gotm.net/cases/couette/) is the simplest of several [idealized test cases](https://gotm.net/portfolio/idealized/) provided by GOTM for demonstration purposes. GOTM provides [configuration files](https://github.com/gotm-model/cases/tree/master/couette) in their repo. `gotm.yaml`, an R script for plotting the data, and other relevant files are provided in [1d-gotm-couette](https://github.com/NOAA-GLERL/FABM-demo/tree/main/1d-gotm-couette).

The purpose of this scenario is to get a "clean" GOTM model run and to better understand the [[GOTM yaml configuration file|GOTM configuration: cross walk to gotm.yaml from input.yaml, output.yaml, run.nml]] and the format of the associated NetCDF file.
#

Note that the files provided by GOTM in their test cases repository seem to be an accumulation of files used in past and current versions of GOTM. That is, ***some*** files are outdated, redundant, unnecessary, and/or refer to past configuration formats (i.e. .nml files). Ideally, only the necessary files for the configurations used in these demonstration scenarios will be preserved in the [NOAA-GLERL FABM-demo repo](https://github.com/NOAA-GLERL/FABM-demo).



