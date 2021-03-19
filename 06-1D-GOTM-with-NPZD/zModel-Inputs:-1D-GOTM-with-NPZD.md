Configuration files: [1d-gotm-nnsa-npzd](https://github.com/NOAA-GLERL/FABM-demo/tree/main/1d-gotm-nnsa-npzd) 

#### prepare working directory and inputs
The workspace will be created as it was in earlier examples. Make a working directory and create a symbolic link to `gotm` in it. Download input and configuration files from [1d-gotm-nnsa-npzd](https://github.com/NOAA-GLERL/FABM-demo/tree/main/1d-gotm-nnsa-npzd) them to this directory. 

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

#### gotm-nnsa-npzd.yaml
link to repo file
explain generalities with snippets

#### input `.dat` files
link to repo folder/files
explain each file with `gotm.yaml` snippets

#### fabm.yaml
must be named `fabm.yaml`
`gotm` binary can not point to this file .. it just looks for any file named `fabm.yaml`
#

### Data Files
Each of the files listed below are referenced in `gotm.yaml`. contain respective Chronological depth profile data are provided in `t_prof` and `s_prof`. 

#### t_prof_file.dat and s_prof_file.dat
GOTM can use [depth-dependent variables](https://github.com/fabm-model/fabm/wiki/GOTM#depth-dependent-variables) to set initial conditions (i.e. a single profile for the start time) or relax the model to prescribed or observed values over the time of the model run (i.e. profiles for many times).

#### meteo_file.dat, sst_file.dat, ext_press_file.dat, zeta_file.dat
These are [depth-independent variables](https://github.com/fabm-model/fabm/wiki/GOTM#depth-independent-variables) that drive the physical model. They need to be in chronological order and exceed the model's time window.
zeta_file.dat, surface elevation, is not used by the model but is included in the repository


