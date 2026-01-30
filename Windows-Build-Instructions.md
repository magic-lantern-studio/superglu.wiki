This page provides information on how to build superglu library for the Windows 11 platform.

# Resources

* [Wikipedia Overview](https://en.wikipedia.org/wiki/OpenGL_Utility_Library)

# Visual Studio SuperGLU Build

To build and install superglu using the Visual Studio Environment, do the following:

`````
(1) git clone --recurse-submodules https://github.com/magic-lantern-studio/superglu.git superglu
(2) cmake -Hsuperglu -Bsuperglu_build -G "Visual Studio 17 2022" -A x64 -DCMAKE_INSTALL_PREFIX=C:\Coin3D
(3) cmake --build superglu_build --target ALL_BUILD --config Release -- /nologo /verbosity:minimal /maxcpucount
(4) cmake --build superglu_build --target INSTALL --config Release -- /nologo /verbosity:minimal /maxcpucount
`````

To build Coin with superglu you need to add the prefix path of its installation directory -DCMAKE_PREFIX_PATH=C:\Coin3D and -DUSE_SUPERGLU=ON to the CMake command line, e.g.

`````
cmake -Hcoin -Bcoin_build -G "Visual Studio 17 2022" -A x64 -DCMAKE_INSTALL_PREFIX=C:\Coin3D -DCMAKE_PREFIX_PATH=C:\Coin3D -DBOOST_ROOT=C:\Data\Boost-1.56.0 -DCOIN_BUILD_DOCUMENTATION=OFF -DUSE_SUPERGLU=ON
`````

# MYSYS2 SuperGLU Build

To build and install superglu using the MSYS2 Environment, do the following:

`````
(1) git clone --recurse-submodules https://github.com/magic-lantern-studio/superglu.git superglu
(2) cmake -Hsuperglu -Bsuperglu_build -G "MSYS Makefiles" -DCMAKE_INSTALL_PREFIX=/c/Coin3D
(3) cd superglu_build
(4) make install
`````

To build Coin with superglu you need to add the prefix path of its installation directory -DCMAKE_PREFIX_PATH=/c/Coin3D and -DUSE_SUPERGLU=ON to the CMake command line, e.g.

`````
cmake -Hcoin -Bcoin_build -G "MSYS Makefiles" -DCMAKE_INSTALL_PREFIX=/c/Coin3D -DCMAKE_PREFIX_PATH=/c/Coin3D -DCOIN_BUILD_DOCUMENTATION=OFF -DUSE_SUPERGLU=ON
`````
