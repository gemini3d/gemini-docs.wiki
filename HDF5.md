Gemini uses HDF5 as a primary file format.
HDF5 allows instantaneous access to extremely large datasets, with metadata and [easy visual editors](https://www.scivision.co/view-hdf5-data-gui/).
Gemini works with HDF5 >= 1.8.7.

If HDF5 is not detected to be working, CMake will auto-download and build HDF5 library via the h5fortran interface.

## Linux

* `libhdf5-dev` (Ubuntu)
* `hdf5-devel` (CentOS, available from EPEL)

## MacOS

Homebrew or Macports easily enable HDF5 on MacOS.

* `brew install hdf5`
* `port install hdf5`

## Windows

* MSYS2 (recommended) HDF5 works with GCC
* Windows Subsystem for Linux from the Microsoft App store works well.
* Cygwin (not recommended) is MISSING the Fortran HDF5 drivers.

## Intel oneAPI 

Gemini3D will auto-build the HDF5 library on Windows, Mac or Linux. Other libraries used by Gemini3D also auto-build with Intel oneAPI, GCC or other suitable compilers.