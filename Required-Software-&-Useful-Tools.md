### CMake
`cmake` version 3 or higher is required by FABM. CMake is a build-system generator. It uses its own variables (not shell variables) to perform three major tasks in preparing software to be built: stores variables (both commands and arguments) for the build, configures the build framework by running those stored commands, and generates the specified build files.

create and set CMake variables
* not shell environment variables
* some variables point to OS software, others store use-specified or default arguments
* stored in CMakeCache.txt

configure
* read CMakeCache.txt, compute cache variable values
* result: in-memory representation of project to be built (i.e. libraries, executables, custom commands)

generate
* creates build files for specified targets
* libraries / executables / custom commands are converted to a set of Makefiles to be executed by "make install"

Read more on CMake here: https://www.aosabook.org/en/cmake.html

### make install
Copies required libraries and the binary executable(s) to appropriate locations.

### ifort
Located here:
```
[~]$ which ifort                                                
/cm/shared/apps/intel/compilers_and_libraries/2017.6.256/linux/bin/intel64/ifort
```


### gfortran

### ldd
This is useful for checking if dependencies are met for a given binary executable.
```
[~/../build/fabm0d]$ ldd ../../bin/fabm0d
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


### R & RStudio
scripts for plotting output

### NetCDF tools

[NCO Toolkit](http://nco.sourceforge.net/)

[ncdf4 library for R](https://cran.r-project.org/web/packages/ncdf4/index.html)

sort this list out: keep ncdump, ncinfo, etc
```
[~/../build/fabm0d]$ nc                                                                                   
nc                ncargf90          ncat              ncdump            ncgmstat          ncra            
nc3tonc4          ncargfile         ncatted           ncea              ncinfo            ncrcat          
nc4tonc3          ncargpath         ncbo              ncecat            ncks              ncremap         
ncaliases         ncargrun          ncclimo           nces              ncl               ncrename        
ncap              ncargversion      nc-config         ncflint           ncl_convert2nc    ncurses5-config 
ncap2             ncargworld        nccopy            ncgen             ncl_filedump      ncursesw5-config
ncargcc           ncarlogo2ps       ncdiff            ncgen3            ncl_grib2nc       ncview          
ncargf77          ncarvversion      ncdu              ncgm2cgm          ncpdq             ncwa            
```

Other useful NetCDF R resources [here](https://pjbartlein.github.io/REarthSysSci/netCDF.html) and [here](https://rpubs.com/boyerag/297592)