## ./gotm -h

***Warning***: If you specify no arguments you may **overwrite your output file NetCDF file**. The default behaviour for `gotm` is to read default file names and run the model. To see the help message be sure to use the `-h` argument. Default input file names are found in `fabm0d.F90` (see section at top)

from `gotm.F90`:
```FORTRAN
character(len=1024), public :: yaml_file = 'gotm.yaml' 
```

```CONSOLE
[~/../fabm-demo/1d-gotm-nnsa-npzd]$ ./gotm -h                                                       
Usage: gotm [OPTIONS]                                                                               
                                                                                                    
Options:                                                                                            
                                                                                                    
  -h, --help            print usage information and exit                                            
  -v, --version         print version information                                                   
  -c, --compiler        print compilation options                                                   
  <yaml_file>           read configuration from file (default gotm.yaml)                            
  --output_id <string>  append to output file names - before extension                              
  --read_nml            read configuration from namelist files                                      
  --write_yaml <file>   save yaml configuration to file                                             
  --detail <level>      settings to include in saved yaml file (0: minimum, 1: common, 2: advanced) 
  --write_schema <file> save configuration schema in xml format to file                             
```
#

#### 
It is always good to explicitly specify arguments rather than accepting default settings whenever possible. However, `gotm` does not allow the user to specify `fabm.yaml`. There must be a file named `fabm.yaml` in your working director.


```CONSOLE
tkref: update with gotm + fabm.yaml
[~/../fabm-demo/gotm-npzd]$ head output.yaml
gotm-npzd:
   title: FABM 0d driver model simulation
   time_unit: dt
   time_step: 6
   variables:
      - source: *
```

```CONSOLE
tkref: update with gotm command example

[~/../fabm-demo/gotm-npzd]$ ./fabm0d -r run.nml -y fabm-gotm-npzd.yaml 2>&1 | tee log.gotm-npzd
------------------------------------------------------------------------
 0D FABM driver (using GOTM infrastructure)
 FABM version:    unknown (unknown branch)
 Started on  20201207 214515.623         
 ------------------------------------------------------------------------
    init_run
 ------------------------------------------------------------------------
        reading model setup namelists from run.nml
    clean_up
 ------------------------------------------------------------------------
 Finished on 20201207 214515.911         
 CPU-time was in loop:    0.2874060      seconds
 Sim-time/CPU-time:        109726311.464270     
 ------------------------------------------------------------------------
```

```CONSOLE
tkref: update for gotm run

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
