For those that want to or choose to build all libraries (everything except the compiler) from scratch, here's how.
One example that needs this is using `devtoolset` GNU compilers on CentOS.
Remember if using GNU Fortran, that `gfortran` 6, 7, 8, 9, etc. are fine, but not older versions.
In general, we recommend NOT installing under system directories like `/usr` in case of some mistake.
Consider installing under `/opt` or `$HOME/.local` or similar, without `sudo`.
These procedures work across operating systems, including:
* Linux (CentOS, Ubuntu, et al)
* MacOS
* Windows (incl. native Windows, Cygwin and Windows Subsystem for Linux).
  For native Windows, MinGW is recommended in general.

These procedures assume you have already installed:
* Git client
  * Linux / Windows Subsystem for Linux:  `apt install git`
  * MacOS `brew install git`
  * Windows (native) https://git-scm.com/download/win
* GNU GCC and Gfortran 6 or newer
  * Linux / Windows Subsystem for Linux:  `apt install gfortran`
  * MacOS `brew install gcc`
  * Windows (native) https://www.scivision.co/windows-gcc-gfortran-cmake-make-install/

## Lapack
This procedure results in `libblas.a` and `liblapack.a` under `$HOME/.local/lapack/`
```sh
git clone https://github.com/Reference-LAPACK/lapack
mkdir build
cd build
cmake -DCMAKE_INSTALL_LIBDIR=$HOME/.local/lapack ..
cmake --build -j . --target install
```