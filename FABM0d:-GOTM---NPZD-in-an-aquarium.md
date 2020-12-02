physical model: [GOTM](link)
aquatic biogeochemical model: [NPZD](link to fabm src)

In this scenario GOTM is the physical host model, and NPZD is a built-in generic [NPZD](link) biogeochemical model. The binary executable fabm0d will be created.

The instructions for organizing and naming directories names are only suggestions. If you would like to arrange your directories differently then feel free to do so.

create directory tree:
```
[~]$ mkdir fabm-demo
[~]$ mkdir -p fabm-demo/git
[~]$ mkdir -p fabm-demo/git/fabm
[~]$ mkdir -p fabm-demo/git/gotm
[~]$ mkdir -p fabm-demo/build/fabm0d
```
clone FABM and GOTM repos into respective directories:
```
[~]$ git clone https://github.com/fabm-model/fabm.git fabm-demo/git/fabm/
[~]$ git clone https://github.com/gotm-model/code.git fabm-demo/git/gotm/
```
configure and make to create the fabm0d binary:
note: cmake3 is required
```
[~]$ cd fabm-demo/build/fabm0d
```
note that switches to cmake3 are case sensitive
```
[~/fabm-demo/build/fabm0d]$ cmake3 \
      ../../git/fabm/src/drivers/0d \
      -DGOTM_BASE=../../git/gotm \
      -DCMAKE_Fortran_COMPILER=/cm/shared/apps/intel/compilers_and_libraries/2017.6.256/linux/bin/intel64/ifort \
      2>&1 | tee ../log.cmake3
```
what's happening here:
cmake3 <path to FABM's 0d driver source code> -DGOTM_BASE=<path to GOTM source code> -DCMAKE_Fortran_COMPILER=<path to Intel compiler>
```
2>&1 | tee ../log.filename
```
This has nothing to do with cmake3. It is a linux/unix "trick" to capture all output (i.e. STDOUT and STDERR) from a command that doesn't make it obvious if/where its native log files are placed, while allowing output to screen. This can be appended to almost any shell command to capture output.

You may receive an error similar to this:
```
CMake Error at .../fabm-demo-repo/git/gotm/CMakeLists.txt:51 (message):
  Flexible output manager not found at extern/flexout.  Please retrieve this              
  submodule first by running "git submodule update --init --recursive" within             
  your GOTM source directory.                                                             
```
```
[~/fabm-demo/build/fabm0d]$ cd ../../git/gotm/                 
[~/fabm-demo/git/gotm]$ git submodule update --init --recursive 
[~/fabm-demo/git/gotm]$ cd ../../build/fabm0d
```
```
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

Note that the default location for the fabm0d binary executable is $HOME/local/fabm/0d. You can change this by specifying the path to the directory with 
```
-DCMAKE_INSTALL_PREFIX=~/fabm-demo 
```
This will create the binary file  ~/fabm-demo/bin/fabm0d

Now, run the binary with the -h switch
```
[~/fabm-demo/build/fabm0d]$ ../../bin/fabm0d -h                                                                                     
../../bin/fabm0d: error while loading shared libraries: libnetcdff.so.6: cannot open shared object file: No such file or directory                                                                                                                        
```
```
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

More on library linking:
https://www.unidata.ucar.edu/support/help/MailArchives/netcdf/msg13001.html
https://www.hpc.dtu.dk/?page_id=1180

Notes:
cmake version 3.0+ required
modules are:
[~/../build/fabm0d]$ module list -t
Currently Loaded Modulefiles:      
intel/compiler/64/2017/17.0.6      
mvapich2/intel/64/2.2rc1         
