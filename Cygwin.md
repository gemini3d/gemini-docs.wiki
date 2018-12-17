While many Windows scientific computing users have transitioned to using the more performant (and reommended) [Microsoft Windows Subsystem for Linux](https://docs.microsoft.com/en-us/windows/wsl/install-win10), some still need to use Cygwin.

## Build

1. install prereqs (from Windows command prompt)
   ```posh
   setup-x86_64.exe -P libopenmpi-devel gcc-gfortran liblapack-devel zlib-devel cmake make git
   ```
   all following commands are from within Cygwin terminal
2. get the MUMPS, Scalapack and BLACS libraries
   ```sh
   cd ~

   git clone https://github.com/scivision/fortran-libs flibs-gnu-nomkl
   
   cd ~/flibs-gnu-nomkl

   ./build_gnu_noMKL.sh
   ```
3. build gemini
   ```sh
   cd ~
   git clone https://github.com/mattzett/gemini

   cd gemini
   ./build_gnu_noMKL.sh
   ```
4. test gemini
   ```sh
   cd ~/gemini/objects
   
   ctest --output-on-failure
   ```

## Accuracy
At the time of this writing, the numerical accuracy of GEMINI in Cygwin is being evaluated.
Some unknown discrepancies exist between Cygwin results and Linux/Mac results.