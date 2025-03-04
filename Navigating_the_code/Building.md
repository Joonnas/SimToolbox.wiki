The project uses CMake as build system. Since it also uses GLFW for window management there is no difference in building for different operating systems.

For testing the project during production there is the "run.bat" batch file (windows only for linux it might be enough to simply turn it into an .sh file). It will run cmake to generate the build files, run cmake using the --build tag and then run the resulting .exe file.

If you want to specify your own build configuration you can use the following commands:

```cmake
cmake -S .\code -B .\path\to\build\folder -DCMAKE_BUILD_TYPE=Release
# or -DCMAKE_BUILD_TYPE=Debug
cmake --build .\path\to\build\folder
```

There is, however, no special build type configured and the builds will likely be very similar to each other.