Gemini uses HDF5 as a primary file format.
HDF5 allows instantaneous access to extremely large datasets, with metadata and [easy visual editors](https://www.scivision.co/view-hdf5-data-gui/).
Gemini works with all currently supported HDF5 versions.

## Linux

* `libhdf5-dev` (Ubuntu)
* `hdf5-devel` (CentOS, available from EPEL)

## MacOS

Homebrew or Macports easily enable HDF5 on MacOS.

* `brew install hdf5`
* `port install hdf5`

## Windows

Windows Subsystem for Linux works well, using Ubuntu 18.04 from the Microsoft App store.
Cygwin is MISSING the Fortran HDF5 drivers.
In general Cygwin has significantly slower performance than WSL, so users should normally be using WSL instead of Cygwin.

MSYS2 HDF5 works with GCC

## Intel oneAPI 

Gemini3D will autobuild the HDF5 library on Windows, Mac or Linux. Other libraries used by Gemini3D also autobuild with Intel oneAPI, GCC or other suitable compilers.