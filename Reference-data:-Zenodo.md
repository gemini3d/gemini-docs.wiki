Any simulation should have reference cases so that a check can be made that the executables and libraries are generally working OK.
Gemini reference data is automatically downloaded as part of the build my Meson or CMake.
If for some reason the reference data becomes unavailable, Gemini will work but won't have the ability to check its correctness until reference data is again provided.

The cmake/*.cmake and meson.build have the URLs to this data.

* 2D: https://zenodo.org/record/2520780
* 3D: https://zenodo.org/record/2520920