Configuration files: [1d-gotm-nnsa-npzd](https://github.com/NOAA-GLERL/FABM-demo/tree/main/1d-gotm-nnsa-npzd) 

This is a extension of [[Model Inputs: 1D GOTM NNSA]]. Refer to that wiki page for more information. 

## prepare working directory and inputs
Create a workspace as in earlier examless. Make a working directory and create a symbolic link to `gotm` in it. Download input and configuration files from [1d-gotm-nnsa](https://github.com/NOAA-GLERL/FABM-demo/tree/main/1d-gotm-nnsa) and copy/move them to this directory. 

```console
[~/fabm-demo]$ mkdir 1d-gotm-nnsa-npzd

[~/fabm-demo]$ cd 1d-gotm-nnsa-npzd/

--> copy requisite files from repo to this directory <--

[~/fabm-demo/1d-gotm-nnsa-npzd]$ ln -s ../bin/bin/gotm .

[~/fabm-demo/1d-gotm-nnsa-npzd]$ ls -Ggh

[~/fabm-demo/1d-gotm-nnsa-npzd]$ ls -Ggh --group-directories-first

drwxr-xr-x 2 4.0K Mar 18 14:17 in_dat
drwxr-xr-x 2 4.0K Mar 18 18:49 variable_plots
-rwxr-xr-x 1 1.7K Mar 18 14:18 fabm.yaml
-rwxr-xr-x 1  30K Mar 18 18:44 gotm-nnsa-npzd.yaml
-rw-r--r-- 1 2.7K Mar 18 18:52 plot_nnsa-npzd.R
-rwxr-xr-x 1 1.4K Mar 18 14:18 README_from_gotm
```
#

## gotm-nnsa-npzd.yaml
Review [gotm-nnsa-npzd.yaml](https://github.com/NOAA-GLERL/FABM-demo/blob/main/1d-gotm-nnsa-npzd/gotm-nnsa-npzd.yaml). Here are some key sections.

#### `output:`
```yaml
output:
   out_netcdf/nnsa:                                   # path of output file, excluding extension
      format: netcdf                         # format [text, netcdf; default=netcdf]
      time_unit: hour                        # time unit [second, hour, day, month, year, dt=model time step; default=day]
      time_step: 1                           # number of time units between output [min=1; default=1]
      time_method: point                     # treatment of time dimension [point=instantaneous, mean, integrated; default=point]
      sync_interval: 0                       # number of output steps between sychronization to disk (<= 0: sync on close only) [default=1]
      variables:
      #- source: *                            # variable name in model
      - source: temp                            # variable name in model
      - source: salt                            # variable name in model
      - source: rho
      #- source: u
      #- source: v
      #- source: num
      #- source: tke
      #- source: avh
      #- source: sst
      - source: npzd_nut
      - source: npzd_phy
      - source: npzd_zoo
      #- source: npzd_det
      #- source: npzd_PAR
      - source: npzd_PPR
      - source: npzd_NPR
```
A NetCDF file named `nnsa-npzd.nc` will be created in the directory `out_netcdf`. 

Note that `#- source: *` prevents output of all variables. `- source: temp` etc list specific variables to be included in the NetCDF. 
#

#### section `fabm:`
```yaml

fabm:                                    # Framework for Aquatic Biogeochemical Models
  use: true                             # enable FABM [default=false]
  freshwater_impact: true               # enable dilution/concentration by precipitation/evaporation [default=true]
  feedbacks:                            # feedbacks to physics
     shade: false                       # interior light absorption [default=false]
     albedo: true                       # surface albedo [default=false]
     surface_drag: true                 # surface drag [default=false]
  repair_state: false                   # clip state to minimum/maximum boundaries [default=false]
  numerics:
     ode_method: 3                      # time integration scheme applied to source terms [1=Forward Euler, 2=Runge-Kutta 2, 3=Runge-Kutta 4, 4=first-order Patanker, 5=second-order Patanker, 7=first-order modified Patanker, 8=second-order modified Patanker, 10=first-order extended modified Patanker, 11=second-order extended modified Patankar; default=1]
     split_factor: 1                    # number of substeps used for source integration [min=1; max=100; default=1]
     w_adv_discr: 6                     # vertical advection scheme for settling/rising [1=first-order upstream, 3=third-order upstream-biased polynomial, 4=third-order TVD with Superbee limiter, 5=third-order TVD with MUSCL limiter, 6=third-order TVD with ULTIMATE QUICKEST limiter; default=6]
     cnpar: 1.0                         # "implicitness" of diffusion scheme [fraction; min=0.0; default=1.0]
```
If FABM has been compiled with GOTM support, a `fabm:` section can be appended to `gotm.yaml`. This section indicates that a FABM-integrated biogeochemical model will be incorporated (`use: true`) and a file named `fabm.yaml` must be placed in the working directory.
#

## `fabm.yaml`
This [`fabm.yaml`](https://github.com/NOAA-GLERL/FABM-demo/blob/main/1d-gotm-nnsa-npzd/fabm.yaml)
is the same as the one used in the [0D GOTM NPZD](https://github.com/NOAA-GLERL/FABM-demo/blob/main/1d-gotm-nnsa-npzd/fabm.yaml) example. Further explanation is provided there.




















