Gemini is shifting to HDF5 as the primary I/O.
HDF5 allows instantaneous access to extremely large datasets, with metadata and [easy visual editors](https://www.scivision.co/view-hdf5-data-gui/).
Gemini works with HDF5 library versions 1.12, 1.10 and 1.8.

## Linux

* `libhdf5-dev` (Ubuntu)
* `hdf5-devel` (CentOS, available from [EPEL](https://centos.pkgs.org/7/epel-x86_64/hdf5-devel-1.8.12-10.el7.x86_64.rpm.html))

## MacOS

Homebrew or Macports easily enable HDF5 on MacOS.

* `brew install hdf5`
* `port install hdf5`

## Windows

Windows Subsystem for Linux works well, using Ubuntu 18.04 from the Microsoft App store.
Cygwin is MISSING the Fortran HDF5 drivers.
In general Cygwin has significantly slower performance than WSL, so users should normally be using WSL instead of Cygwin.

The HDF5 binary download for Windows works with Intel ifort on Windows.