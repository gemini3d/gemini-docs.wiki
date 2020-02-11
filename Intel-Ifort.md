Intel ifort for Linux segfaults for 3D simulations. An experiment to disable output file writing let Gemini run to completion without segfault. We haven't yet tried HDF5 to see if that works. 

Intel ifort for Windows did run with HDF5, but then around early Feb 2020 I noticed it would crash as well. This issue may be unrelated to Linux ifort. 


with commit `5bb10bcc05eda`:

```
$ ./build_intel.sh -d
-- The C compiler identification is Intel 19.0.0.20181018
-- The Fortran compiler identification is Intel 19.0.0.20181018
-- Check for working C compiler: ~/intel/compilers_and_libraries_2019.1.144/linux/mpi/intel64/bin/mpiicc
-- Check for working C compiler: ~/intel/compilers_and_libraries_2019.1.144/linux/mpi/intel64/bin/mpiicc -- works
-- Detecting C compiler ABI info
-- Detecting C compiler ABI info - done
-- Detecting C compile features
-- Detecting C compile features - done
-- Check for working Fortran compiler: ~/intel/compilers_and_libraries_2019.1.144/linux/mpi/intel64/bin/mpiifort
-- Check for working Fortran compiler: ~/intel/compilers_and_libraries_2019.1.144/linux/mpi/intel64/bin/mpiifort  -- works
-- Detecting Fortran compiler ABI info
-- Detecting Fortran compiler ABI info - done
-- Checking whether ~/intel/compilers_and_libraries_2019.1.144/linux/mpi/intel64/bin/mpiifort supports Fortran 90
-- Checking whether ~/intel/compilers_and_libraries_2019.1.144/linux/mpi/intel64/bin/mpiifort supports Fortran 90 -- yes
-- Found LAPACK: ~/intel/compilers_and_libraries_2019.1.144/linux/mkl/lib/intel64/libmkl_intel_lp64.so;~/intel/compilers_and_libraries_2019.1.144/linux/mkl/lib/intel64/libmkl_intel_thread.so;~/intel/compilers_and_libraries_2019.1.144/linux/mkl/lib/intel64/libmkl_core.so;~/intel/compilers_and_libraries_2019.1.144/linux/compiler/lib/intel64/libiomp5.so;pthread;dl;m  found components:  IntelPar 
-- Found MPI_Fortran: ~/intel/compilers_and_libraries_2019.1.144/linux/mpi/intel64/bin/mpiifort (found version "3.1") 
-- Found MPI: TRUE (found version "3.1") found components:  Fortran 
-- Found SCALAPACK: ~/intel/compilers_and_libraries_2019.1.144/linux/mkl/lib/intel64/libmkl_scalapack_lp64.so;~/intel/compilers_and_libraries_2019.1.144/linux/mkl/lib/intel64/libmkl_intel_lp64.so;~/intel/compilers_and_libraries_2019.1.144/linux/mkl/lib/intel64/libmkl_intel_thread.so;~/intel/compilers_and_libraries_2019.1.144/linux/mkl/lib/intel64/libmkl_core.so;~/intel/compilers_and_libraries_2019.1.144/linux/mkl/lib/intel64/libmkl_blacs_intelmpi_lp64.so;~/intel/compilers_and_libraries_2019.1.144/linux/compiler/lib/intel64/libiomp5.so;pthread;dl;m  found components:  IntelPar 
-- Found MUMPS: ~/flibs-intel/MUMPS/lib/libdmumps.a  
-- Found Octave: ~/.local/octave/bin/octave (found version "4.4.1") found components:  Interpreter 
-- Configuring done
-- Generating done
-- Build files have been written to: ~/code/gemini/objects
```