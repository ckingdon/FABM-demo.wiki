This page is referenced by several of the 1D model scenario wiki pages. FABM is included in the `cmake3` command below, but is not necessary for the non-BGC-linked GOTM scenarios in this wiki (e.g. For [[1D: GOTM Couette flow]], the `-DFABM_BASE` argument could be omitted).  

```CONSOLE
[~/fabm-demo/build/gotm]$ cmake3 ../../git/gotm \
      -DFABM_BASE=../../git/fabm \
      -DCMAKE_INSTALL_PREFIX=../../bin \
      -DCMAKE_Fortran_COMPILER=/cm/shared/apps/intel/compilers_and_libraries/2017.6.256/linux/bin/intel64/ifort \
       2>&1 | tee ../log.gotm.cmake3

[~/fabm-demo/build/gotm]$ make install 2>&1 | tee ../log.gotm.make-install
```

This creates a binary executable in `../../bin/bin/gotm`.  

There are several ways to access the executable created above. One convenient way is to make a symbolic link in the directory where you are working, then call directly to it with `./gotm`.

```CONSOLE
[~/fabm-demo]$ mkdir yourworkingdir

[~/fabm-demo]$ cd yourworkingdir/

[~/fabm-demo/yourworkingdir]$ ln -s ../bin/gotm .

[~/../fabm-demo/yourworkingdir]$ ls -l gotm                        

lrwxrwxrwx 1 kingdon kingdon 15 Dec 20 19:49 gotm -> ../bin/bin/gotm

[~/../fabm-demo/yourworkingdir]$ ./gotm -h                                                        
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

