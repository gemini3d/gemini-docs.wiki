Currently, PORD-based MUMPS is adequate.
PORD is included with MUMPS.
Scalapack is also required.

## Building libraries

While these libraries are available from most Linux distributions, if you desire to build the libraries, scripts are available for [MUMPS / Scalapack](https://github.com/scivision/fortran-libs).

## MUMPS verbosity
MUMPS initialization ICNTL flags are set in `numerical/potential/potential_mumps.f90`.
ICNTL 1-4 concern print output unit and verbosity level, see MUMPS 
[User Manual](http://mumps.enseeiht.fr/index.php?page=doc)

Until MUMPS 5.2, MUMPS ignored the verbosity flags, producing 100+ MB of console text per Gemini run.
To avoid this printout, upgrade to MUMPS &ge; 5.2.