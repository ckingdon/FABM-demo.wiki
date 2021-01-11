```CONSOLE
[~/fabm-demo/build/gotm1d]$ cmake \
   ../../git/gotm/src \
   -DFABM_BASE=../../git/fabm \
   -DFABM_ERSEM_BASE=../../git/ersem \
   -DCMAKE_INSTALL_PREFIX=../../bin \
   -DCMAKE_Fortran_COMPILER=/cm/shared/apps/intel/compilers_and_libraries/2017.6.256/linux/bin/intel64/ifort \
    2>&1 | tee ../log.gotm1d.cmake3
```