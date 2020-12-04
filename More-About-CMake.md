create and set CMake variables
* uses its own internal variables .. not shell environment variables
* some variables point to OS software, others store use-specified or default arguments
* stored in CMakeCache.txt

configure
* read CMakeCache.txt, compute cache variable values
* result: in-memory representation of project to be built (i.e. libraries, executables, custom commands)

generate
* creates build files for specified targets
* libraries / executables / custom commands are converted to a set of Makefiles to be executed by "make install"

Read more on CMake here: https://www.aosabook.org/en/cmake.html  
Learn about differences between Make and CMake here: https://prateekvjoshi.com/2014/02/01/cmake-vs-make/

