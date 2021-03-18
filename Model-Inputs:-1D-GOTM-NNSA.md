Configuration files: [1d-gotm-nnsa](https://github.com/NOAA-GLERL/FABM-demo/tree/main/1d-gotm-nnsa) 

#### prepare working directory and inputs
The workspace will be created as it was in earlier examples. Make a working directory and create a symbolic link to `gotm` in it. Download input and configuration files from [1d-gotm-nnsa](https://github.com/NOAA-GLERL/FABM-demo/tree/main/1d-gotm-nnsa) and copy/move them to this directory. 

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

#### gotm.yaml
link to repo file
explain generalities with snippets

#### input `.dat` files
link to repo folder/files
explain each file with `gotm.yaml` snippets

#### fabm.yaml
The file must be named `fabm.yaml`. The `gotm` binary looks for any file named `fabm.yaml` in the current directory. There is no way to point to fabm.yaml via an argument.
#

### Data Files
Each of the files listed below are referenced in `gotm.yaml`. contain respective Chronological depth profile data are provided in `t_prof` and `s_prof`. 

#### t_prof_file.dat and s_prof_file.dat
GOTM can use [depth-dependent variables](https://github.com/fabm-model/fabm/wiki/GOTM#depth-dependent-variables) to set initial conditions (i.e. a single profile for the start time) or relax the model to prescribed or observed values over the time of the model run (i.e. profiles for many times).

#### meteo_file.dat, sst_file.dat, ext_press_file.dat, zeta_file.dat
These are [depth-independent variables](https://github.com/fabm-model/fabm/wiki/GOTM#depth-independent-variables) that drive the physical model. They need to be in chronological order and exceed the model's time window.
zeta_file.dat, surface elevation, is not used by the model but is included in the repository


