Configuration files: [1d-gotm-nnsa](https://github.com/NOAA-GLERL/FABM-demo/tree/main/1d-gotm-couette) 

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
 
