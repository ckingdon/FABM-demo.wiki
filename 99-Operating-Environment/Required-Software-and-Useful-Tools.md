### CMake

Version 3 or above is required by FABM. Version 3+ is named **`cmake3`** (to differentiate from lower `cmake` versions) and it is used throughout this wiki.

CMake is a build-system generator. It uses its own variables to perform three major tasks in preparing software to be built: stores variables for the build, configures the build framework with those stored variables, and generates the specified build files.

See [[More About CMake]] for more.
#

### make install
Copies required libraries and the binary executable(s) to appropriate locations.
#

### ifort
Located here:
```CONSOLE
[~]$ which ifort                                                
/cm/shared/apps/intel/compilers_and_libraries/2017.6.256/linux/bin/intel64/ifort
```
#

### gfortran
Another compiler. tkref: Provide details on IEEE_ARITHMETIC agrument.
#

### ldd
Check if dependencies are availabe for a given binary executable.

```CONSOLE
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
#

### locate
Useful for finding files system wide. Above, shared libraries `libnetcdff.so.6` and `libnetcdf.so.13` can not be found.
```CONSOLE
[~/../build/fabm0d]$ locate libnetcdff.so.6 | grep -v home         
/cm/shared/apps/netcdf-fortran/gcc/64/4.4.5/lib/libnetcdff.so.6    
/cm/shared/apps/netcdf-fortran/gcc/64/4.4.5/lib/libnetcdff.so.6.2.1
/usr/local/lib/libnetcdff.so.6                                     
/usr/local/lib/libnetcdff.so.6.1.1                                 

[~/../build/fabm0d]$ locate libnetcdf.so.13 | grep -v home
/usr/local/lib/libnetcdf.so.13                            
/usr/local/lib/libnetcdf.so.13.0.0                        
```
`grep -v home` ignores output that contains 'home' (i.e. don't show files in users' home directories)
#

### $LD_LIBRARY_PATH
```CONSOLE
[~/../build/fabm0d]$ echo $LD_LIBRARY_PATH                                                                                   
/cm/shared/apps/mvapich2/intel/64/2.2rc1/lib:/cm/shared/apps/intel/compilers_and_libraries/2017.6.256/linux/compiler/lib/intel64:/cm/shared/apps/intel/compilers_and_libraries/2017.6.256/linux/mpi/intel64/lib                                           
                                                                                                                             
[~/../build/fabm0d]$ LD_LIBRARY_PATH=/usr/local/lib:${LD_LIBRARY_PATH}                                                       
                                                                                                                             
[~/../build/fabm0d]$ echo $LD_LIBRARY_PATH                                                                                   
/usr/local/lib:/cm/shared/apps/mvapich2/intel/64/2.2rc1/lib:/cm/shared/apps/intel/compilers_and_libraries/2017.6.256/linux/compiler/lib/intel64:/cm/shared/apps/intel/compilers_and_libraries/2017.6.256/linux/mpi/intel64/lib                            
```
More on library linking [here](https://www.unidata.ucar.edu/support/help/MailArchives/netcdf/msg13001.html) and [here](https://www.hpc.dtu.dk/?page_id=1180)
#

### R & RStudio
scripts for plotting output
#

### NetCDF tools

[NCO Toolkit](http://nco.sourceforge.net/)

[ncdf4 library for R](https://cran.r-project.org/web/packages/ncdf4/index.html)

tkref: sort this list out: keep ncdump, ncinfo, etc

```CONSOLE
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
