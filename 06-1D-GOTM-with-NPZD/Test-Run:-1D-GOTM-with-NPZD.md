## ./gotm -h

***Warning***: If you specify no arguments you may **overwrite your output file NetCDF file**. The default behaviour for `gotm` is to read default file names and run the model. To see the help message be sure to use the `-h` argument.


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
It is good to explicitly specify arguments rather than accepting default settings whenever possible. However, `gotm` does not allow the user to specify `fabm.yaml`. There must be a file named `fabm.yaml` in your working director.


```CONSOLE
[~/../fabm-demo/1d-gotm-nnsa-npzd]$ ./gotm gotm-nnsa-npzd.yaml 2>&1 | tee log.nnsa-npzd

------------------------------------------------------------------------     
GOTM started on 2021/01/18 at 15:07:57                                       
------------------------------------------------------------------------     
   init_gotm                                                                 
------------------------------------------------------------------------     
       Reading yaml configuration from: gotm-nnsa-npzd.yaml                  
       configuring modules ....                                              
       ....
   Initializing npzd...                                                         
   model type: gotm/npzd                                                     
   initialization succeeded.                                                 
       GOTM Simulation                                                       
       Using          110  layers to resolve a depth of   110.000000000000   
       The station PROVESS Northern Experiment 1998 is situated at (lat,long)
  59.3333300000000        1.28333300000000                                   
       PROVESS Northern Experiment 1998                                      
       initializing modules....                                              
   init_input                                                                
       done                                                                  
   init_time                                                                 
       Time step:         3600.00000000000       seconds                     
       Time format:               2                                          
.
.
.
```
