An ionospheric simulation necessarily must address ionization processes.
The Gemini3D executable that's used to run simulations is named "gemini.bin".
`gemini.bin` is run from the command line, Python or Matlab like other executable programs one might run.
`gemini.bin` has a built-in command line parser, help text output, etc.

The Gemini3D `ionization` module "depender" graph depicts modules that depend on it.

![ionization depender graph](https://github.com/gemini3d/GEMINI-docs/blob/master/cmake_graph/gfx/ionization.dependers.svg)

`multifluid` contains fluid advection routines encompassing ionization and other plasma physics.
gemini.bin uses multifluid:fluid_adv at each simulation time step to update the plasma state for every grid point.

In turn, `ionization` depends on numerous modules, including those external to Gemini3D to compute ionization at every grid point.
The ionization "dependee" graph is large--one might view it full screen by right clicking the graphic below and picking "open image in new tab" or similar.

![ionization dependee graph](https://github.com/gemini3d/GEMINI-docs/blob/master/cmake_graph/gfx/ionization.svg)

The lower two rows of the dependee graph describe the external libraries MPI and HDF5.
These internal details are not relevant to this discussion.
The third row from the bottom shows the dependency on 
[h5fortran](https://github.com/geospace-code/h5fortran), 
[nc4fortran](https://github.com/geospace-code/nc4fortran) 
and `pathlib` modules developed under NASA HDEE funding.
They provide object-oriented Fortran interfaces to the HDF5, NetCDF4 and filesystem that are easier for scientists to use than the complex low-level functional interfaces intended for use by software engineers.