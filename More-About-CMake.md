create and set CMake variables
* uses its own internal variables .. not shell environment variables
* locates necessary OS software and maps them internal variables
* assigns user-specified and default settings to internal variables
* each time `cmake` is run the settings are stored in CMakeCache.txt
* CMakeCache.txt can be edited to update configuration settings prior to running `make install`, or user can re-run `cmake` with new arguments

configure
* read CMakeCache.txt, compute cache variable values
* result: in-memory representation of project to be built (e.g. libraries, executables, custom commands)

generate
* creates build files for specified targets
* libraries / executables / custom commands are converted to a set of Makefiles to be executed by `make install`


Read more on CMake [here](https://www.aosabook.org/en/cmake.html#:~:text=How%20CMake%20Is%20Implemented)  
Learn about differences between Make and CMake [here](https://stackoverflow.com/questions/25789644/difference-between-using-makefile-and-cmake-to-compile-the-code) and [here](https://prateekvjoshi.com/2014/02/01/cmake-vs-make/)

