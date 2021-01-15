

```CONSOLE
[~/fabm-demo/build/gotm1d]$ cmake3 ../../git/gotm \
      -DFABM_BASE=../../git/fabm \
      -DCMAKE_INSTALL_PREFIX=../../bin \
      -DCMAKE_Fortran_COMPILER=/cm/shared/apps/intel/compilers_and_libraries/2017.6.256/linux/bin/intel64/ifort \
       2>&1 | tee ../log.gotm1d.cmake3  
```

tkref CK's Notes:
- this version of the binary omits FABM and and any link-able biogeochem model
- to link to "higher" level biogeochem models (i.e. not NPZD or other FABM built-in examples), you'll need to include FABM and the respective bgc model while cmake3ing