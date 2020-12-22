up next: [[Outputs: GOTM NPZD]]

## fabm/src/drivers/0d/fabm0d.F90
[`fabm0d.F90`](https://github.com/fabm-model/fabm/blob/master/src/drivers/0d/fabm0d.F90) reads the the input files (below), initializes the model (as a whole), then begins the process of coordinating interaction between hydrodynamic and biogeochemical models.

This page explains `fabm0d` command usage, inputs, format of the environmental forcing data file, etc. Though it is fortran code, it is fairly obvious where and how inputs are ingested.

required files: `<fabm-model-config>.yaml`, `run.nml`, `output.yaml`, `env_nns_annual.dat`

_**Note:**_ The `fabm0d` binary uses the configuration files listed below (run.nml, fabm-gotm-npzd.yaml, input.yaml [not here yet], output.yaml). [Setting up a simulation with FABM support](https://github.com/fabm-model/fabm/wiki/GOTM#setting-up-a-simulation-with-fabm-support) implies that you need to create and use a `gotm.yaml` file. I believe this is only the case if running a biogeochemical model via the `gotm` binary (i.e. for 1D models; not the `fabm0d` binary). It appears that the `famb0d.F90` approach for handling configuration is based on a past version of GOTM and `gotm.F90`.
#

#### prepare working directory and inputs
Make a working directory and create a symbolic link to `fabm0d` in it. Copy input and configuration files from [01-gotm-npzd](https://github.com/NOAA-GLERL/FABM-demo/tree/main/01-gotm-npzd) to this directory. The [FABM-demo zip file](https://github.com/NOAA-GLERL/FABM-demo/archive/main.zip) contains all example data and configuration files.

```console
[~/fabm-demo]$ mkdir gotm-npzd

[~/fabm-demo]$ cd gotm-npzd/

[~/fabm-demo/gotm-npzd]$ ln -s ../bin/fabm0d .

[~/../fabm-demo/gotm-npzd]$ ls -Ggh

-rwxr-xr-x 1 394K Dec  1 20:21 env_nns_annual.dat
lrwxrwxrwx 1   13 Dec  1 20:27 fabm0d -> ../bin/fabm0d
-rwxr-xr-x 1 1.7K Dec  1 20:25 fabm-gotm-npzd.yaml
-rwxr-xr-x 1  376 Dec  1 20:20 output.yaml
-rwxr-xr-x 1  814 Dec  1 22:00 run.nml
```

#
#### run.nml
This text file follows the fortran namelist syntax convention. 

```FORTRAN
&model_setup
title='test'
start="1998-01-01 00:00:00"
stop="1999-01-01 00:00:00"
dt=1800
ode_method=3
repair_state=.false.
/

!-------------------------------------------------------------------
! swr_method: 0 - calculate from cloud,time,lon,lat
!             1 - read from file, but calculate PAR incl. extinction
!             2 - read from file, assume values to be PAR
! ------------------------------------------------------------------

&environment
env_file='env_nns_annual.dat' ! ignored if using input.yaml
swr_method=0
albedo_correction=.true.
latitude=54.0
longitude=9.0
cloud=0.0
par_fraction=1.0
depth=10.
par_background_extinction=0.05
apply_self_shading=.false.
/

&output
output_format=1
output_format=2          ! can't find explanation of difference between 1 and 2
output_file='output.dat' ! ignored if using output.yaml
nsave=6
add_environment=.true.
add_conserved_quantities=.false.
add_diagnostic_variables=.true.
/
```
tkref: how much detail is needed here?
* `&model_setup` and `&environment` namelists are read by `./fabm/src/drivers/0d/fabm0d.F90`
* `&output` namelist is read by `/fabm/src/drivers/0d/output.F90`
* `swr` is shortwave radiation
* `dt` is time step for integration in seconds
* `ode_method` is used by `gotm/src/util/ode_solvers.F90` to specify Ordinary Differential Equation methodt
* though output.dat is not created, you must provide value for `output_file` or model will error out
* changing `nsave` appears to have no affect on output NetCDF file (i.e. file size and number of records in NetCDF does not change)
#

#### fabm-gotm-npzd.yaml
[fabm-gotm-npzd.yaml](https://github.com/NOAA-GLERL/FABM-demo/blob/main/01-gotm-npzd/fabm-gotm-npzd.yaml) is a YAML-formatted text file that contains the configuration for biogeochemical models to be used. Each biogeochemical model falls immediately beneath the `instances` level and is given an arbitrary name (e.g. `npzd:`). Biogeochemical models are linked to a single host hydrodynamic model, and this very simple example demonstrates how one could parameterize and initialize a `gotm/npzd` model instance.
```YAML
instances:
  npzd:
    model: gotm/npzd
    parameters:
      p0: 0.0225       # background phytoplankton concentration (mmol m-3), default = 0.0225
      z0: 0.0225       # background zooplankton concentration (mmol m-3), default = 0.0225
      kc: 0.03         # specific light extinction of phytoplankton and detritus (m2 mmol-1), default = 0.03
      i_min: 25.0      # minimum light intensity in euphotic zone (W m-2), default = 25.0
      rmax: 1.0        # maximum specific growth rate of phytoplankton (d-1), default = 1.0
      gmax: 0.2        # maximum specific grazing rate of zooplankton (d-1), default = 0.5
      iv: 1.1          # Ivlev grazing constant (m3 mmol-1), default = 1.1
      alpha: 1.35      # half-saturation nutrient concentration for phytoplankton (mmol m-3), default = 0.3
      rpn: 0.01        # loss rate of phytoplankton to nutrients (d-1), default = 0.01
      rzn: 0.01        # loss rate of zooplankton to nutrients (d-1), default = 0.01
      rdn: 0.003       # detritus remineralization rate (d-1), default = 0.003
      rpdu: 0.02       # phytoplankton mortality in euphotic zone (d-1), default = 0.02
      rpdl: 0.1        # phytoplankton mortality below euphotic zone (d-1), default = 0.1
      rzd: 0.02        # zooplankton mortality (d-1), default = 0.02
      w_p: -1.0        # vertical velocity of phytoplankton (<0 for sinking) (m d-1), default = -1.0
      w_d: -5.0        # vertical velocity of detritus  (<0 for sinking) (m d-1), default = -5.0
    initialization:
      nut: 4.5         # nutrients (mmol m-3)
      phy: 1e-15       # phytoplankton (mmol m-3)
      zoo: 1e-15       # zooplankton (mmol m-3)
      det: 4.5         # detritus (mmol m-3)
```
Key YAML configuration sections presented in this example are `model`, `parameters`, and `initialization`. Other keywords that can be used include `long_name`, `coupling`, `use`, and `check_conservation`.

The FABM developers provide [further explanation](https://github.com/fabm-model/fabm/wiki/Setting-up-a-simulation) of how and why YAML files are used. More complex YAML model configurations will be explored in subsequent sections of this wiki.
#

#### env_nns_annual.dat
This file contains hourly observations of the local environment.
```CONSOLE
[~/../fabm-demo/gotm-npzd]$ head env_nns_annual.dat && echo .. && tail env_nns_annual.dat 
1998-01-01 00:00:00     0.0     8.07    35.14
1998-01-01 01:00:00     0.0     7.89    35.14
1998-01-01 02:00:00     0.0     7.84    35.14
1998-01-01 03:00:00     0.0     7.68    35.14
1998-01-01 04:00:00     0.0     7.51    35.14
1998-01-01 05:00:00     0.0     7.35    35.14
1998-01-01 06:00:00     0.0     7.27    35.14
1998-01-01 07:00:00     0.0     7.54    35.14
1998-01-01 08:00:00     0.0     7.69    35.14
1998-01-01 09:00:00     0.3     7.69    35.14
..
1998-12-31 15:00:00     0.0     7.46    35.14
1998-12-31 16:00:00     0.0     7.46    35.14
1998-12-31 17:00:00     0.0     7.46    35.14
1998-12-31 18:00:00     0.0     7.46    35.14
1998-12-31 19:00:00     0.0     7.46    35.14
1998-12-31 20:00:00     0.0     7.46    35.14
1998-12-31 21:00:00     0.0     7.46    35.14
1998-12-31 22:00:00     0.0     7.46    35.14
1998-12-31 23:00:00     0.0     7.46    35.14
1999-01-01 00:00:00     0.0     7.46    35.14
```

Columns 1 and 2 are data and time, respectively. Columns 3, 4, and 5 are shortwave radiation (light), temperature, and salinity.
#

#### output.yaml
```CONSOLE
output:
   title: FABM 0d driver model simulation
   time_unit: dt
   time_step: 6
   variables:
      - source: *
#      - source: par
#      - source: temp
#      - source: salt
#      - source: fasham_phy
#      - source: fasham_zoo
#      - source: fasham_bac
#      - source: fasham_det
#      - source: fasham_nit
#      - source: fasham_amm
#      - source: fasham_ldn
```

`output:`
* is the output filename prefix and will create a NetCDF named `output.nc`
* change to suit your file naming requirements
* below, `gotm-npzd:` is used to create `gotm-npzd.nc`

`- source *`
* indicates that all diagnostic variables should be written to the output NetCDF file
* under `variables:`, comment/uncomment lines to specify desired outputs

`time_unit:`
* can be second hour day month year or dt
* in `run.nml`, `dt` is time step for integration in seconds
* my guess is that if `time_unit: dt` here then the value for dt from run.nml is used for time_unit, but not sure???

`time_step:`
* integer value that represents the number of steps of time unit to skip/keep
* number of time units between output
#

#### `fabm0d` test run
Warning: if you specify no arguments you may overwrite your output file NetCDF file. The default behaviour for the executable binary `fabm0d` (and perhaps for other compiled hydrodynamic host binaries) is to read default file names and run the model. To see the help message be sure to use the `-h` argument. Default input file names are found in `fabm0d.F90` (see section at top)

```CONSOLE
[~/../fabm-demo/gotm-npzd]$ ./fabm0d -h
 ------------------------------------------------------------------------
 0D FABM driver (using GOTM infrastructure)
 FABM version:    unknown (unknown branch)
 Started on  20201207 210603.465         
 ------------------------------------------------------------------------
usage: fabm0d [OPTIONS]

Without further options, fabm0d run using default input filenames.

fabm0d options:

  -h, --help        print usage information and exit
  -r, --run_nml     namelist file with simualtion settings - default run.nml
  -y, --yaml file   yaml-formatted file FABM configuration - default fabm.yaml
```

IMO, it is prudent to explicitly specify arguments rather than accepting default settings whenever possible. Note that `fabm0d` does not allow the user to specified name for `output.yaml` (i.e. it must be named 

```CONSOLE
[~/../fabm-demo/gotm-npzd]$ head output.yaml
gotm-npzd:
   title: FABM 0d driver model simulation
   time_unit: dt
   time_step: 6
   variables:
      - source: *
```

```CONSOLE
[~/../fabm-demo/gotm-npzd]$ ./fabm0d -r run.nml -y fabm-gotm-npzd.yaml 2>&1 | tee log.gotm-npzd
------------------------------------------------------------------------
 0D FABM driver (using GOTM infrastructure)
 FABM version:    unknown (unknown branch)
 Started on  20201207 214515.623         
 ------------------------------------------------------------------------
    init_run
 ------------------------------------------------------------------------
        reading model setup namelists from run.nml
        Simulation: test
        
 Surface photosynthetically active radiation will be calculated from time,
        cloud cover, and the simulated location at (lat,long)
           54.0000000000000        9.00000000000000     
        Local PAR will be calculated from the surface value,
        depth, and light extinction coefficient.
        albedo_correction = T
        initializing modules....
    init_time
        Time step:         1800.00000000000       seconds
        Time format:               2
        Start:          1998-01-01 00:00:00
        Stop:           1999-01-01 00:00:00
         ==>          365  day(s) and                      0  seconds ==> 
                 17520  micro time steps
    init environment
        reading local environment data from:
            env_nns_annual.dat
    init_input
        done
        Reading shortwave radiation from:
            env_nns_annual.dat
        Reading temperature from:
            env_nns_annual.dat
        Reading salinity from:
            env_nns_annual.dat
    initialize FABM
        reading configuration from:
            fabm-gotm-npzd.yaml
Initializing npzd...
   model type: gotm/npzd
   initialization succeeded.
    output_manager
    field_manager
    init_output
 Processing output category /:
   - lon
   - lat
   - par
   - temp
   - salt
   - npzd_nut
   - npzd_phy
   - npzd_zoo
   - npzd_det
   - npzd_PPR
   - npzd_NPR
   - npzd_PAR
   - total_nitrogen_calculator_result
   - attenuation_coefficient_of_photosynthetic_radiative_flux_calculator_result
   - int_change_in_total_nitrogen
 ------------------------------------------------------------------------
    time_loop
           0 %
          10 %
          20 %
          30 %
          40 %
          50 %
          60 %
          70 %
          80 %
          90 %
         100 %
 ------------------------------------------------------------------------
    clean_up
 ------------------------------------------------------------------------
 Finished on 20201207 214515.911         
 CPU-time was in loop:    0.2874060      seconds
 Sim-time/CPU-time:        109726311.464270     
 ------------------------------------------------------------------------
```

```CONSOLE
[~/../fabm-demo/gotm-npzd]$ ls -Ggh

-rwxr-xr-x 1 394K Dec  4 20:21 env_nns_annual.dat
lrwxrwxrwx 1   13 Dec  4 20:27 fabm0d -> ../bin/fabm0d
-rwxr-xr-x 1 1.7K Dec  4 20:25 fabm-gotm-npzd.yaml
-rw-r--r-- 1 176K Dec  7 21:45 gotm-npzd.nc
-rw-r--r-- 1 2.6K Dec  7 21:45 log.gotm-npzd
-rwxr-xr-x 1  379 Dec  7 21:28 output.yaml
-rwxr-xr-x 1  814 Dec  4 22:00 run.nml
```
#
up next: [[Outputs: GOTM NPZD]]
