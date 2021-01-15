
```CONSOLE
[~/fabm-demo/build/gotm1d]$ cmake3 ../../git/gotm \
      -DFABM_BASE=../../git/fabm \
      -DCMAKE_INSTALL_PREFIX=../../bin \
      -DCMAKE_Fortran_COMPILER=/cm/shared/apps/intel/compilers_and_libraries/2017.6.256/linux/bin/intel64/ifort \
       2>&1 | tee ../log.gotm1d.cmake3  
```

tkref CK's Notes:
- in my local working directory I renamed the `gotm` binary to `gotm1d` after it was compiled .. this was to keep binaries separate .. though I don't think this is necessary
- this version of the binary omits any link-able biogeochem model, but includes FABM
- FABM is included in cmake3, but is not necessary for the non-bgc-linked GOTM demonstration scenarios in this wiki (i.e. the `-DFABM_BASE` argument could be omitted)
- to link to "higher" level biogeochem models (i.e. not NPZD or other FABM built-in examples), you'll need to include FABM and the respective bgc model while cmake3ing