## Gfortran, with MKL

1. in `scivision/fortran-libs`:
   ```sh
   ./build_gnu_MKL.sh
   ```
2. in `gemini/`:
   ```sh
   ./build_gnu_MKL.sh
   ```
3. run tests
   ```sh
   cd objects
   ctest --output-on-failure
   ```

MKL 19.0.0.117

OS            |  Compiler  |  MUMPS  | OpenMPI  | Git rev.
--------------|------------|---------|----------|------------
Ubuntu 18.04  | 7.3.0      | 5.1.2   | 2.1.1    | 8e998aef90

* [Segfaults on **2D**](https://gist.github.com/scivision/59d62f02bc73e84f514a71489ad177ef), even if single process.
* completes on 3D, with larger than desired error (need to evaluate plots


## Intel `ifort`

1. in `scivision/fortran-libs`:
   ```sh
   ./build_intel.sh
   ```
2. in `gemini/`:
   ```sh
   ./build_intel.sh
   ```
3. run tests
   ```sh
   cd objects
   ctest --output-on-failure
   ```

intel 19.0.0.117

OS            |  Compiler  |  MUMPS  |  Git rev.
--------------|------------|---------|------------
Ubuntu 18.04  | Intel 2019 | 5.1.2   | cb8d1a9677

[segfaults](https://gist.github.com/scivision/c751f92af4c1ffa51fd913787b6a87c7) almost immediately on run
