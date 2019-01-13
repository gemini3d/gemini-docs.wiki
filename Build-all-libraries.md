For those that want to or choose to build all libraries (everything except the compiler) from scratch, here's how.
In general, we recommend NOT installing under system directories like `/usr` in case of some mistake.
Consider installing under `/opt` or `$HOME/.local` or similar, without `sudo`.

## Install Git
Git is very widely used for software project management.

* Linux / Windows Subsystem for Linux:  `apt install git`
* MacOS `brew install git`
* Windows (native) https://git-scm.com/download/win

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

## Install CMake
CMake is one of the most popular build systems, used to quickly build programs of all sizes on any operating system.

* Linux: use [cmake_setup.sh](https://github.com/scivision/cmake-utils/blob/master/cmake_setup.sh)
* MacOS: `brew install cmake`
* Windows: Download [CMake](https://cmake.org/download/)

## Lapack
This procedure results in `libblas.a` and `liblapack.a` under `$HOME/.local/lapack/`
```sh
git clone https://github.com/Reference-LAPACK/lapack
mkdir build
cd build
cmake -DCMAKE_INSTALL_LIBDIR=$HOME/.local/lapack ..
cmake --build -j . --target install
```