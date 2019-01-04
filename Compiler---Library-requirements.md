The CMake build system is used to manage the large number of dependencies and external libraries needed to compile GEMINI.  
CMake &ge; 3.12 is required.
If needed, CMake is easily installed in a minute *without* sudo/admin on:

* Linux: use [cmake_setup.sh](https://github.com/scivision/cmake-utils/blob/master/cmake_setup.sh)
* MacOS: `brew install cmake`
* [Windows](https://cmake.org/download)

### Compilers

Compiler wrappers `mpifort` or `mpiifort` can be used.  Fortran 2008 `submodule` and other Fortran 2008 throughout GEMINI requires a Fortran 2008 compliant compiler.  Such compilers include:

* gfortran &ge; 6
* Intel `ifort` &ge; 16
* Cray `ftn`
* IBM XL

It is anticipated in Spring 2019 some of the following compilers will also be working:

* Flang
* NAG
* PGI

### Libraries

Tested versions include:

* HDF5 1.8 or 1.10 
* OpenMPI 1.10, 2.1, 3.1, 4.0
* MUMPS 4.10, 5.1
* SCALAPACK 2.0
* LAPACK95 3.0  (optional)
* NCAR GLOW (optional)   enabled by `cmake -DUSEGLOW=yes ..` option
