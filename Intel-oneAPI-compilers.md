Intel oneAPI compilers works with Gemini3D, autobuilding the necessary libraries on Windows, Mac and Linux.

The autobuild libraries include:

* HDF5
* MUMPS

## Windows

On Windows, you may find things work better with oneAPI by:

* use Windows Store Python instead of Miniconda/Anaconda Python. There are what look like ifort library conflicts upon `conda activate` that go away on `conda deactivate`.
* Allow HDF5 to auto-build instead of installing HDF5 manually. h5fortran complains about missing zlib.dll, while we use static linking zlib.lib.