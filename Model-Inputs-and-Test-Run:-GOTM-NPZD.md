#### create a working directory
Make symbolic link to fabm0d, then copy files from [01-gotm-npzd](https://github.com/NOAA-GLERL/FABM-demo/tree/main/01-gotm-npzd) to your working directory.

```console
[~/fabm-demo]$ mkdir gotm-npzd
                                        
[~/fabm-demo]$ cd gotm-npzd/

[~/fabm-demo/gotm-npzd]$ ln -s ../bin/fabm0d .

[~/../fabm-demo/gotm-npzd]$ ls -Gg

-rwxr-xr-x 1 403006 Dec  4 20:21 env_nns_annual.dat
lrwxrwxrwx 1     13 Dec  4 20:27 fabm0d -> ../bin/fabm0d
-rwxr-xr-x 1   1710 Dec  4 20:25 fabm-gotm-npzd.yaml
-rwxr-xr-x 1    376 Dec  4 20:20 output.yaml
-rwxr-xr-x 1    814 Dec  4 22:00 run.nml
```
To download the files you could clone the [FABM-demo repository](https://github.com/NOAA-GLERL/FABM-demo) to another location then copy the files to your working directory. Another way is to [download the a zip file](https://github.com/NOAA-GLERL/FABM-demo/archive/main.zip) of the repository.

#

#### copy files from [01-gotm-npzd](https://github.com/NOAA-GLERL/FABM-demo/tree/main/01-gotm-npzd) to your working directory.
```console
