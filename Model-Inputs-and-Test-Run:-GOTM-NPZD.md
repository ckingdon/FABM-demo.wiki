#### prepare working directory and inputs
Make a working directory and create a symbolic link to `fabm0d` in it. Copy input and configuration files from [01-gotm-npzd](https://github.com/NOAA-GLERL/FABM-demo/tree/main/01-gotm-npzd) to this directory. The [FABM-demo zip file](https://github.com/NOAA-GLERL/FABM-demo/archive/main.zip) contains all example data and configuration files.

```console
[~/fabm-demo]$ mkdir gotm-npzd
                                        
[~/fabm-demo]$ cd gotm-npzd/

[~/fabm-demo/gotm-npzd]$ ln -s ../bin/fabm0d .

[~/../fabm-demo/gotm-npzd]$ ls -Gg

-rwxr-xr-x 1 403006 Dec  1 20:21 env_nns_annual.dat
lrwxrwxrwx 1     13 Dec  1 20:27 fabm0d -> ../bin/fabm0d
-rwxr-xr-x 1   1710 Dec  1 20:25 fabm-gotm-npzd.yaml
-rwxr-xr-x 1    376 Dec  1 20:20 output.yaml
-rwxr-xr-x 1    814 Dec  1 22:00 run.nml
```

#

#### 
