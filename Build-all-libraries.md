Gemini3D autobuilds all libraries used.
However, if you prefer to manually build and install these libraries to speed up rebuilds, this page describes how to build all libraries (everything except the compiler) from scratch.
Consider installing under user home directory, without `sudo` or Admin privileges.
## Tested versions

Tested versions include:

* OpenMPI 1.10, 2.1 - 4.0  | IntelMPI 2019 | MS-MPI 10.0
* MUMPS 4.10, 5.1, 5.2, 5.3
  * Mumps &ge; 5.2 recommended to have vastly less verbose console output
* SCALAPACK 2.0 / 2.1
* LAPACK95 3.0  (optional)
* HDF5 1.8.16 / 1.10 / 1.12

## Git

Git is very widely used for software project management.

* Linux / Windows Subsystem for Linux:  `apt install git`
* MacOS: `brew install git`
* [Windows](https://git-scm.com/download)

## CMake

CMake is one of the most popular build systems, used to quickly build programs of all sizes on any operating system.

```sh
python -m pip install cmake
```

Alternative for MacOS: `brew install cmake`

## Compiler

GNU Fortran 7 or newer (newer Gfortran versions are faster and generally better).

* Linux
  * Ubuntu / Debian: `apt install gfortran`
  * CentOS 8 has sufficiently new GCC built-in, and simply needs `yum install gcc-gfortran`
  * CentOS 7 has too old GCC, and needs to use `devtoolset` as follows:
    ```sh    
    yum install centos-release-scl
    yum install devtoolset-7-gcc devtoolset-7-gcc-gfortran
    ```
    Use the new compiler by
    ```sh
    scl enable devtoolset-7 bash
    ```

* MacOS `brew install gcc`
* Windows - MSYS2, Intel oneAPI or Windows Subsystem for Linux

## OpenMPI

To install OpenMPI without compiling:
* Ubuntu / Debian: `apt install libopenmpi-dev openmpi-bin` 
* CentOS:  `yum install openmpi-devel`
* MacOS: `brew install open-mpi`

---
If you need to build OpenMPI, it takes about 10-20 minutes.
OpenMPI 4.0 requires Scalapack 2.1. OpenMPI 4.0 may require HPC IT staff help if currently using OpenMPI 3.1 as the interfaces changed.

Otherwise, install OpenMPI using PyGemini by:

```sh
gemini_prereqs gcc openmpi
```

which installs MPI under ~/lib_gcc/openmpi.

Finally, set environment variable `MPI_ROOT=~/lib_gcc/openmpi`.

## HDF5

To install HDF5 without compiling:
 
* Ubuntu / Debian: `apt install libhdf5-dev` 
* CentOS:  `yum install hdf5-devel`
* MacOS: `brew install hdf5`

Otherwise, install OpenMPI using PyGemini by:

```sh
gemini_prereqs gcc hdf5
```

which installs HDF5 under ~/lib_gcc/hdf5.

Finally, set environment variable `HDF5_ROOT=~/lib_gcc/hdf5`.

## LAPACK

To install LAPACK without compiling:
 
* Ubuntu / Debian: `apt install liblapack-dev` 
* CentOS:  `yum install lapack-devel`
* MacOS: `brew install lapack`

Otherwise, install `libblas.a` and `liblapack.a` by:

```sh
git clone https://github.com/scivision/lapack

cd lapack

cmake -B build -DCMAKE_INSTALL_PREFIX=~/lib/lapack

cmake --build build --parallel

cmake --install build
```

Finally, set environment variable `LAPACK_ROOT=~/lib/lapack`.

Note that Intel oneAPI includes Lapack.

## ScalaPACK

To install ScalaPACK without compiling: 

* Ubuntu / Debian: `apt install libscalapack-openmpi-dev libmumps-dev` 
* CentOS:  `yum install scalapack-openmpi-devel mumps-devel`
* MacOS: `brew install scalapack mumps`

```sh
git clone https://github.com/scivision/scalapack

cd scalapack

cmake -B build -DCMAKE_INSTALL_PREFIX=~/lib/scalapack

cmake --build build --parallel

cmake --install build
```

Finally, set environment variable `SCALAPACK_ROOT=~/lib/scalapack`.

Note that Intel oneAPI includes Scalapack.

## MUMPS

To install MUMPS without compiling: 

* Ubuntu / Debian: `apt install libmumps-dev` 
* CentOS:  `yum install mumps-devel`

```sh
git clone https://github.com/scivision/mumps

cd mumps

cmake -B build -DCMAKE_INSTALL_PREFIX=~/lib/mumps

cmake --build build --parallel

cmake --install build
```

Finally, set environment variable `MUMPS_ROOT=~/lib/mumps`.
