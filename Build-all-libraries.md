This pages describes how to build all libraries (everything except the compiler) from scratch.
In general, we recommend NOT installing under system directories like `/usr/` in case of mistake.
Consider installing under `/opt/`, `$HOME/.local/`, `%HOMEPATH%` or similar, without `sudo` or Admin privileges.

## Install Git
Git is very widely used for software project management.

* Linux / Windows Subsystem for Linux:  `apt install git`
* MacOS `brew install git`
* Windows (native) https://git-scm.com/download/win

## Install CMake
CMake is one of the most popular build systems, used to quickly build programs of all sizes on any operating system.

* Linux: use [cmake_setup.sh](https://github.com/scivision/cmake-utils/blob/master/cmake_setup.sh)
* MacOS: `brew install cmake`
* Windows: Download [CMake](https://cmake.org/download/)

## Install compiler

GNU Fortran 6, 7, 8, 9, etc. are fine, but not older versions.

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
* Windows (native) https://www.scivision.co/windows-gcc-gfortran-cmake-make-install/

## OpenMPI
To install OpenMPI without compiling:
* Ubuntu / Debian: `apt install libopenmpi-dev openmpi-bin` 
* CentOS:  `yum install openmpi-devel`
* MacOS: `brew install open-mpi`

---
If you need to build OpenMPI, it takes about 10 minutes.
At this time, it appears that OpenMPI 4.0 and BLACS/Scalapack may be incompatible due to obsolete Scalapack syntax. Try OpenMPI 3.1.

Otherwise, 
[install OpenMPI](https://www.scivision.co/build-openmpi-fortran/)
under `$HOME/.local/openmpi-3.1` by:
1. Download OpenMPI [source](https://www.open-mpi.org/software/ompi/)
2. configure OpenMPI for your compiler. Be sure `which gcc` etc. points to the desired compiler.
   ```sh
   ./configure --prefix=$HOME/.local/openmpi-3.1 CC=gcc CXX=g++ FC=gfortran
   ```
3. build and install
   ```sh
   make -s -j -l 2
   
   make install   # no sudo
   ```

## LAPACK
To install LAPACK without compiling: 
* Ubuntu / Debian: `apt install liblapack-dev` 
* CentOS:  `yum install lapack-devel`
* MacOS: `brew install lapack`

Otherwise, install `libblas.a` and `liblapack.a` under `$HOME/.local/lapack/` by:
```sh
git clone https://github.com/Reference-LAPACK/lapack
mkdir build
cd build
cmake -DCMAKE_INSTALL_LIBDIR=$HOME/.local/lapack ..
cmake --build -j . --target install -- -l 2
```

## ScalaPACK

To install LAPACK without compiling: 
* Ubuntu / Debian: `apt install libscalapack-openmpi-dev` 
* CentOS:  `yum install scalapack-openmpi-devel`
* MacOS: `brew install scalapack`

Scalapack requires that OpenMPI and LAPACK be working first.

```sh
git clone https://github.com/scivision/fortran-libs
cd fortran-libs/scalapack/build

cmake -Wno-dev -DCMAKE_INSTALL_PREFIX=$HOME/.local/scalapack -DMPI_ROOT=$HOME/.local/openmpi-4.0 -DLAPACK_ROOT=$HOME/.local/lapack ..

cmake --build -j . --target install -- -l 2
```

## MUMPS


MUMPS `make` can't use the `-j` option due to the Makefile.
Ensure `mpif90` and `mpicc` point to the desired compiler--you may need to use the full path to the compiler executable.
```sh
git clone https://github.com/scivision/fortran-libs
cd fortran-libs/MUMPS/build

export FC=mpif90
export CC=mpicc

make d FC=$FC FL=$FC CC=$CC \
LSCOTCHDIR= ISCOTCH= \
LMETISDIR= IMETIS= \
SCALAPDIR=../../scalapack \
SCALAP='-L$(SCALAPDIR) -lscalapack' \
ORDERINGSF=-Dpord

make install
```