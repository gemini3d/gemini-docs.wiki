Intel oneAPI compilers works with Gemini3D. 
Build [external](https://github.com/gemini3d/external) libraries on Windows, Mac and Linux.

## Windows

On Windows, you may find things work better with oneAPI by:

* use Windows Store Python instead of Miniconda/Anaconda Python. The oneAPI vs. Python library conflicts upon `conda activate` that go away on `conda deactivate`.
* Use [external](https://github.com/gemini3d/external) HDF5 instead of installing HDF5 manually. h5fortran complains about missing zlib.dll, while we use static linking zlib.lib.