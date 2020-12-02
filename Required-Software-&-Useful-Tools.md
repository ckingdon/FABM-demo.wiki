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