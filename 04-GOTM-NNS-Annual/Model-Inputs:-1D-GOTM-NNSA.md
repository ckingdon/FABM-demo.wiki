Configuration files: [1d-gotm-nnsa](https://github.com/NOAA-GLERL/FABM-demo/tree/main/1d-gotm-nnsa) 

## prepare working directory and inputs
Create a workspace as in earlier examless. Make a working directory and create a symbolic link to `gotm` in it. Download input and configuration files from [1d-gotm-nnsa](https://github.com/NOAA-GLERL/FABM-demo/tree/main/1d-gotm-nnsa) and copy/move them to this directory. 

```console
[~/fabm-demo]$ mkdir 1d-gotm-nnsa

[~/fabm-demo]$ cd 1d-gotm-nnsa/

--> copy requisite files from repo to this directory <--

[~/fabm-demo/1d-gotm-nnsa]$ ln -s ../bin/bin/gotm .

[~/fabm-demo/1d-gotm-nnsa]$ ls -Ggh

[~/fabm-demo/1d-gotm-nnsa]$ ls -Ggh --group-directories-first  

drwxr-xr-x 2  135 Jan 21 18:37 in_dat                             
drwxr-xr-x 2    6 Jan 21 18:36 out_netcdf                         
lrwxrwxrwx 1   15 Jan 21 18:35 gotm -> ../bin/bin/gotm            
-rwxr-xr-x 1  28K Jan 15 16:30 gotm.yaml                          
-rw-r--r-- 1 4.2K Jan 18 22:06 plot_nnsa.R                        
-rwxr-xr-x 1 1.4K Jan 13 19:37 README_from_gotm                   
```
#

## gotm.yaml
Review [gotm.yaml](https://github.com/NOAA-GLERL/FABM-demo/blob/main/1d-gotm-nnsa/gotm.yaml). Here are some key sections.

#### `temperature:` and `salinity:`
```yaml
temperature:                                 # temperature profile used for initialization and optionally relaxation
   method: 2                                 # method [0=off, 1=analytical, 2=from file; default=0]
   file: in_dat/t_prof_file.dat                     # path to file with series of profiles [default=]
   column: 1                                 # index of column to read from [default=1]
   analytical:
      method: 3                              # type of analytical initial temperature profile [1=constant, 2=two layers, 3=from salinity and buoyancy frequency; default=1]
      z_t1: 30.0                             # upper layer thickness [m; min=0.0; default=0.0]
      t_1: 20.0                              # upper layer temperature [Celsius; min=0.0; max=40.0; default=0.0]
      z_t2: 40.0                             # lower layer thickness [m; min=0.0; default=0.0]
      t_2: 15.0                              # lower layer temperature [Celsius; min=0.0; max=40.0; default=0.0]
      obs_NN: 2.56000000E-04                 # constant buoyancy frequency [s^-2; min=0.0; default=0.0]
   relax:                                    # relax model temperature to observed/prescribed value
      tau: 1.00000000E+15                    # time scale for interior layer [s; min=0.0; default=1.00000000E+15]
```
Method is `2=from file` specifies that a file will provide observations and the analytical subsection will be ignored. However, `relax: tau:` will be used. A large value for `tau` ensures that the model will be maximally relaxed to the observed temperatures provided in the specified `.dat` file.

The same holds true for the `salinity:` section.

Optionally, the method `1=analytical` can be used. In this case the file specification for observed data is ignored and the parameters specified under the `analytical:` subsection are used to set initial conditions for the simulation.
#

#### `surface: fluxes:`
```yaml
surface:
   fluxes:                                   # heat and momentum fluxes
      method: 1                              # method to calculate fluxes from meteorology [0=use prescribed fluxes, 1=Kondo (1975), 2=Fairall et al. (1996); default=0]
      heat:                                  # prescribed total heat flux (sensible, latent and net back-radiation)
         method: 0                           # method [0=constant, 2=from file; default=0]
         constant_value: 0.0                 # value to use throughout the simulation [W/m^2; default=0.0]
         file:                               # path to file with time series [default=]
         column: 1                           # index of column to read from [default=1]
      tx:                                    # prescribed momentum flux in West-East direction
         method: 0                           # method [0=constant, 2=from file; default=0]
         constant_value: 0.0                 # value to use throughout the simulation [Pa; default=0.0]
         file:                               # path to file with time series [default=]
         column: 1                           # index of column to read from [default=1]
      ty:                                    # prescribed momentum flux in South-North direction
         method: 0                           # method [0=constant, 2=from file; default=0]
         constant_value: 0.0                 # value to use throughout the simulation [Pa; default=0.0]
         file:                               # path to file with time series [default=]
         column: 1                           # index of column to read from [default=1]
```
Surface fluxes will be calculated from the meteorological data provided below and according to the `method:` specified. Optionally, surface fluxes can be provided in this section and meteorological forcing data could be omitted from the `meteo:` section below.
#

#### `meteo:`
```yaml
meteo:
      u10:                                   # wind speed in West-East direction @ 10 m
         method: 2                           # method [0=constant, 2=from file; default=0]
         constant_value: 0.0                 # value to use throughout the simulation [m/s; default=0.0]
         file: in_dat/meteo_file.dat                # path to file with time series [default=]
         column: 1                           # index of column to read from [default=1]
      v10:                                   # wind speed in South-North direction @ 10 m
         method: 2                           # method [0=constant, 2=from file; default=0]
         constant_value: 0.0                 # value to use throughout the simulation [m/s; default=0.0]
         file: in_dat/meteo_file.dat                # path to file with time series [default=]
         column: 2                           # index of column to read from [default=1]
```
Like the temperature and salinity sections above, meteorological data is provided here. If the `surface: fluxes:` section above specifies a `method:` other than `0` then `file:` or `constant_value:` must be specified for the inputs in the `meteo:` section.
#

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
      - source: *                            # variable name in model
```
A NetCDF file named `nnsa.nc` will be created in the directory `out_netcdf`. `- source: *` designates that all model variables will be written to the output file. `- source: temp` would result in the inclusion of only the `temp` variable.
#

#### Input `.dat` Data Files
These files are referenced in `gotm.yaml` and contain presrcribed chronological data. 

##### t_prof_file.dat and s_prof_file.dat
GOTM can use [depth-dependent variables](https://github.com/fabm-model/fabm/wiki/GOTM#depth-dependent-variables) to set initial conditions (i.e. a single profile for the start time) or relax the model to prescribed or observed values over the time of the model run (i.e. profiles for times throughout/across the model simulation).

##### meteo_file.dat, sst_file.dat, ext_press_file.dat, zeta_file.dat
These are [depth-independent variables](https://github.com/fabm-model/fabm/wiki/GOTM#depth-independent-variables) that drive the physical model. They need to be in chronological order and exceed the model's time window.
zeta_file.dat, surface elevation, is not used by the model but is included in the repository


