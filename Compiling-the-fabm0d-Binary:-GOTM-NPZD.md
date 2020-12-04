up next : [[Model Inputs and Test Run: GOTM NPZD]]

#### create directories, clone FABM and GOTM github repositories
```console
[~]$ mkdir fabm-demo
[~]$ mkdir -p fabm-demo/git
[~]$ mkdir -p fabm-demo/git/fabm
[~]$ mkdir -p fabm-demo/git/gotm
[~]$ mkdir -p fabm-demo/build/fabm0d

[~]$ git clone https://github.com/fabm-model/fabm.git fabm-demo/git/fabm/
[~]$ git clone https://github.com/gotm-model/code.git fabm-demo/git/gotm/

[~]$ tree -L 2 fabm-demo/
.                                
├── build                        
│   └── fabm0d                   
├── git                          
    ├── fabm                     
    └── gotm                     
```
# 

#### configure model software with CMake

To configure the software in preparation for building:
```
cmake3 \
      <path to FABM's 0d driver source code> \
      -DGOTM_BASE=<path to GOTM source code> \
      -DCMAKE_Fortran_COMPILER=<path to Intel compiler> \
      2>&1 | tee ../log.filename
```

```console
[~]$ cd fabm-demo/build/fabm0d

[~/fabm-demo/build/fabm0d]$ cmake3 \
      ../../git/fabm/src/drivers/0d \
      -DGOTM_BASE=../../git/gotm \
      -DCMAKE_Fortran_COMPILER=/cm/shared/apps/intel/compilers_and_libraries/2017.6.256/linux/bin/intel64/ifort \
      2>&1 | tee ../log.cmake3
```
For details on `2>&1 | tee` see [[Capturing Output Logs and Messages]].  
cmake3 version 3 or higher is required.  
cmake3 arguments are case sensitive.  
See [[More About CMake]].
# 

#### git submodule update required
You may receive an error similar to this:
```console
CMake Error at .../fabm-demo-repo/git/gotm/CMakeLists.txt:51 (message):
  Flexible output manager not found at extern/flexout.  Please retrieve this              
  submodule first by running "git submodule update --init --recursive" within             
  your GOTM source directory.                                                             
```
Follow the direction provided by the error message to update your local GOTM repo:
```console
[~/fabm-demo/build/fabm0d]$ cd ../../git/gotm/                 
[~/fabm-demo/git/gotm]$ git submodule update --init --recursive 
[~/fabm-demo/git/gotm]$ cd ../../build/fabm0d
```

Now, re-configure with `cmake3`:
```console
[~/fabm-demo/build/fabm0d]$ cmake3 \
[~/fabm-demo/build/fabm0d]$ cmake3 \
      ../../git/fabm/src/drivers/0d \
      -DGOTM_BASE=../../git/gotm \
      -DCMAKE_Fortran_COMPILER=/cm/shared/apps/intel/compilers_and_libraries/2017.6.256/linux/bin/intel64/ifort \
      2>&1 | tee ../log.cmake3

-- The Fortran compiler identification is Intel 17.0.6.20171215                                                              
-- Check for working Fortran compiler: /cm/shared/apps/intel/compilers_and_libraries/2017.6.256/linux/bin/intel64/ifort      
-- Check for working Fortran compiler: /cm/shared/apps/intel/compilers_and_libraries/2017.6.256/linux/bin/intel64/ifort -works
-- Detecting Fortran compiler ABI info
-- Detecting Fortran compiler ABI info - done
-- Checking whether /cm/shared/apps/intel/compilers_and_libraries/2017.6.256/linux/bin/intel64/ifort supports Fortran 90
-- Checking whether /cm/shared/apps/intel/compilers_and_libraries/2017.6.256/linux/bin/intel64/ifort supports Fortran 90 - yes
-- Found NetCDF: -L/usr/local/lib -lnetcdff -lnetcdf -lnetcdf
-- Installation prefix: /home/kingdon/local/fabm/0d
-- Configuring done
-- Generating done
-- Build files have been written to: /home/kingdon/projects/fabm-demo-repo/build/fabm0d
```

Note that the default location for the fabm0d binary executable is `$HOME/local/fabm/0d`. You can specify your preferred location for `fabm0d` with:
```
-DCMAKE_INSTALL_PREFIX=~/fabm-demo 
```
This means the binary model executable will be `~/fabm-demo/bin/fabm0d`.
# 

#### use `make install` to create the ***fabm0d*** binary executable
There is not much to do here .. if there are errors then start troubleshooting.

```
make install 2>&1 | tee ../log.make-install
```
# 

#### test the binary with the `-h` argument, sort out unfound static libraries
```console
[~/fabm-demo/build/fabm0d]$ ../../bin/fabm0d -h                                                                                     
../../bin/fabm0d: error while loading shared libraries: libnetcdff.so.6: cannot open shared object file: No such file or directory                                                                                                                        
```
Use [[ldd|Required Software and Useful Tools#ldd]] to check for missing library dependencies.
```console
[~/fabm-demo/build/fabm0d]$ ldd ../../bin/fabm0d                             
        linux-vdso.so.1 =>  (0x00002aaaaaaab000)                      
        libnetcdff.so.6 => not found                                  
        libnetcdf.so.13 => not found                                  
        libm.so.6 => /lib64/libm.so.6 (0x00002aaaaaacd000)            
        libpthread.so.0 => /lib64/libpthread.so.0 (0x00002aaaaadcf000)
        libc.so.6 => /lib64/libc.so.6 (0x00002aaaaafec000)            
        libgcc_s.so.1 => /lib64/libgcc_s.so.1 (0x00002aaaab3ba000)    
        libdl.so.2 => /lib64/libdl.so.2 (0x00002aaaab5d0000)          
        /lib64/ld-linux-x86-64.so.2 (0x0000555555554000)              
```

Shared libraries `libnetcdff.so.6` and `libnetcdf.so.13` can not be found. Use [[locate|Required Software and Useful Tools#locate]] to find them .. they're in `/usr/local/lib`. [[Pre-pend this directory|Required Software and Useful Tools#ld_library_path]] to the shell variable `$LD_LIBRARY_PATH`.

```console
[~/../build/fabm0d]$ LD_LIBRARY_PATH=/usr/local/lib:${LD_LIBRARY_PATH}
```

```console
[~/../build/fabm0d]$ ../../bin/fabm0d -h                                      
 ------------------------------------------------------------------------     
 0D FABM driver (using GOTM infrastructure)                                   
 FABM version:    unknown (unknown branch)                                    
 Started on  20201203 175617.817                                              
 ------------------------------------------------------------------------     
usage: fabm0d [OPTIONS]                                                       
                                                                              
Without further options, fabm0d run using default input filenames.            
                                                                              
fabm0d options:                                                               
                                                                              
  -h, --help        print usage information and exit                          
  -r, --run_nml     namelist file with simualtion settings - default run.nml  
  -y, --yaml file   yaml-formatted file FABM configuration - default fabm.yaml
```


up next : [[Model Inputs and Test Run: GOTM NPZD]]