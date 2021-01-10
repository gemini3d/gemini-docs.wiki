An ionospheric simulation necessarily must address ionization processes.
The Gemini3D executable that's used to run simulations is named "gemini.bin".
`gemini.bin` is run from the command line, Python or Matlab like other executable programs one might run.
`gemini.bin` has a built-in command line parser, help text output, etc.

## Ionization state variables

gemini.bin contains the key ionospheric state variables and passes the variables to modules for computation of ionospheric state at each time step.
The important ionospheric state variables include:

* `ns`: ionized species density and electron density. There are six ions plus electrons in `ns`.
* `nn`: neutral species density. Ion interactions with neutrals is important, including for neutral perturbations.
* `Ts`: ion and electron temperatures
* `Tn`: neutral temperatures
* `vs1`, `vs2`, `vs3`: ion and electron velocities
* `v1`, `v2`, `v3`: neutral velocities


Additional electrodynamic state variables include: E1,E2,E3; J1,J2,J3; Phi

## Ionization: Dependers

The Gemini3D `ionization` module depender graph depicts modules that depend on it.

![ionization depender graph](https://github.com/gemini3d/GEMINI-docs/blob/master/cmake_graph/gfx/ionization.dependers.svg)

`multifluid` contains fluid advection routines encompassing ionization and other plasma physics.
gemini.bin uses multifluid:fluid_adv at each simulation time step to update the plasma state for every grid point.

## Ionization: Dependees

In turn, `ionization` depends on numerous modules, including those external to Gemini3D to compute ionization at every grid point.
The ionization dependee graph is large--one might view it full screen by right clicking the graphic below and picking "open image in new tab" or similar.
The ionization module directly depends on modules:

* MPI / mpimod: parallelization routines that send/receive data across CPU cores -- no physics
* timeutils: time conversions -- no physics
* grid / mesh: coordinate transformation and configuration -- no ionization physics
* [neutral](#neutral): implements self-consistent neutral background of the ionosphere. `ionization` module only gets exospheric boundary temperature (a scalar `Tnmsis`) from `neutral` module.
* fang: implements Fang 2008 (Maxwellian precipitation) and Fang 2010 (monoenergetic precipitation) papers that model ionization profiles vs. energetic particle precipitation.
* GLOW: NCAR GLOW model (described in [GLOW](#ncar-glow) subsection below)

![ionization dependee graph](https://github.com/gemini3d/GEMINI-docs/blob/master/cmake_graph/gfx/ionization.svg)

### NCAR GLOW

The [GLOW module](https://github.com/gemini3d/glow) has slight modifications from NCAR code to make GLOW work across compilers and operating systems.
GLOW models photoionization and particle precipitation kinetics, including IR/visible/UV spectrum for the following wavelengths (Angstrom):

* infrared: 7320 10400 7774 8446   
* UV: 1356 1493 1304 3726 3644 3371 LBH(1400...1800)
* visible: 4278 5200 5577 6300

### Neutral

The Gemini3D [neutral](https://github.com/gemini3d/gemini3d/tree/master/src/neutral) module and submodules use [MSIS](https://github.com/gemini3d/gemini3d/tree/master/src/vendor/msis00)  (the new MSIS v2 is planned feature in near future) to initialize the neutral ionospheric species.


 

## Other Gemini3D modules

The lower two rows of the ionization dependee graph describe the external libraries MPI and HDF5, which are generally useful for many type of programs.
The third row from the bottom shows the dependency on 
[h5fortran](https://github.com/geospace-code/h5fortran), 
[nc4fortran](https://github.com/geospace-code/nc4fortran) 
and `pathlib` modules developed under NASA HDEE funding.
They provide object-oriented Fortran interfaces to the HDF5, NetCDF4 and filesystem that are easier for scientists to use than the complex low-level functional interfaces intended for use by software engineers.
The `const` module is a structure that holds numerous physical numerical constants and other program parameters.