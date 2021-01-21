**hydrodynamic model**: [GOTM homepage](https://gotm.net/portfolio/) | [GOTM code](https://github.com/gotm-model/code)  
**biogeochemical models**:  none   
**FABM-demo files**: [1d-gotm-couette](https://github.com/NOAA-GLERL/FABM-demo/blob/main/1d-gotm-couette)  

[Couette flow](https://gotm.net/cases/couette/) is the simplest of several [idealized test cases](https://gotm.net/portfolio/idealized/) provided by GOTM for demonstration purposes. GOTM provides [configuration files](https://github.com/gotm-model/cases/tree/master/couette) in their repo. 

Here, `gotm.yaml`, an R script for plotting the data, and other relevant files are provided in [1d-gotm-couette](https://github.com/NOAA-GLERL/FABM-demo/tree/main/1d-gotm-couette).

The purpose of this scenario is to get a "clean" GOTM model run, better understand the [[GOTM yaml configuration file|GOTM configuration: cross walk to gotm.yaml from input.yaml, output.yaml, run.nml]], and understand the dimensionality of the associated NetCDF file.

This page shows the entire process of running this scenario: model setup, run, and reviewing the resulting NetCDF file.
#

Only the `gotm` binary executable and `gotm.yaml` file are required. No input data files are required. All necessary parameters (e.g. start/stop times, location, time step, depth and layers, etc) are specified in `gotm.yaml`.

#### `gotm.yaml`
Review [`gotm.yaml`](https://github.com/NOAA-GLERL/FABM-demo/blob/main/1d-gotm-couette/gotm.yaml) for all details. Here are some important excerpts:

````YAML
...
location:
   name: equator                   # station name used in output [default=GOTM site]
   latitude: 0.0                   # latitude [degrees North; min=-90.0; max=90.0; default=0.0]
   longitude: 0.0                  # longitude [degrees East; min=-360.0; max=360.0; default=0.0]
   depth: 10.0                     # water depth [m; min=0.0; default=100.0]
time:
   start: 2005-01-01 00:00:00      # start date and time [yyyy-mm-dd HH:MM:SS; default=2017-01-01 00:00:00]
   stop: 2005-01-02 00:00:00       # stop date and time [yyyy-mm-dd HH:MM:SS; default=2018-01-01 00:00:00]
   dt: 10.0                        # time step for integration [s; min=0.0; default=3600.0]
grid:
   nlev: 100                       # number of layers [min=1; default=100]
...
```
The model runs for 24 hours, for a depth of 10 m divided into 100 layers.

```YAML
...
output:
   couette-flow:                        # path of output file, excluding extension
      format: netcdf               # format [text, netcdf; default=netcdf]
      time_unit: dt                # time unit [second, hour, day, month, year, dt=model time step; default=day]
      time_step: 360               # number of time units between output [min=1; default=1]
      time_method: point           # treatment of time dimension [point=instantaneous, mean, integrated; default=point]
      variables:
      - source: *                  # variable name in model
...
```
The time between output is 360 s (1 h), so the NetCDF will record 25 (0 h to 24 h) time steps.

#### run the model
```CONSOLE
[~/fabm-demo/1d-gotm-couette]$ ./gotm gotm.yaml 2>&1 | tee log.couette-flow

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

#### couette-flow.nc header
```CONSOLE
[~/fabm-demo/1d-gotm-couette]$ ncdump -h couette-flow.nc | head

netcdf couette-flow {
dimensions:
        time = UNLIMITED ; // (25 currently)
        lon = 1 ;
        lat = 1 ;
        z = 100 ;
        zi = 101 ;
variables:
        double time(time) ;
                time:long_name = "time" ;
```

#### explore data with R
[[plot_couette.R]](https://github.com/NOAA-GLERL/FABM-demo/blob/main/1d-gotm-couette/plot_couette.R) shows how to parse and plot data. Plots from this script mimic those provided in the GOTM Idealized Case. 

#### example output
u: x-velocity profile  
<img src="https://github.com/NOAA-GLERL/FABM-demo/blob/main/1d-gotm-couette/variable_plots/couette-flow-u.png" width="600">  

num: turbulent diffusivity of momentum profile  
<img src="https://github.com/NOAA-GLERL/FABM-demo/blob/main/1d-gotm-couette/variable_plots/couette-flow-num.png" width="600">  

taux: turbulent flux of momentum (x) profile  
<img src="https://github.com/NOAA-GLERL/FABM-demo/blob/main/1d-gotm-couette/variable_plots/couette-flow-taux.png" width="600">
























Note that the files provided by GOTM in their test cases repository seem to be an accumulation of files used in past and current versions of GOTM. That is, ***some*** files are outdated, redundant, unnecessary, and/or refer to past configuration formats (i.e. .nml files). Ideally, only the necessary files for the configurations used in these demonstration scenarios will be preserved in the [NOAA-GLERL FABM-demo repo](https://github.com/NOAA-GLERL/FABM-demo).



