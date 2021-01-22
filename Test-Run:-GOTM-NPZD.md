## ./fabm0d -h

***Warning***: If you specify no arguments you may **overwrite your output file NetCDF file**. The default behaviour for `fabm0d` (and perhaps for other compiled hydrodynamic host binaries) is to read default file names and run the model. To see the help message be sure to use the `-h` argument. Default input file names are found in `fabm0d.F90` (see section at top)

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
#

#### 
IMO, it is prudent to explicitly specify arguments rather than accepting default settings whenever possible. However, `fabm0d` does not allow the user to specify `output.yaml`. There must be a file named `output.yaml` in your working directory. In the example below, the output netcdf file will be named `gotm-npzd.nc`. See [[this explanation|Model Inputs: 0D GOTM NPZD#outputyaml]] for more details.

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
