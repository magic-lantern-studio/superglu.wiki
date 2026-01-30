Welcome to the superglu wiki!

GLU is the **OpenGL Utility Library**. This is a set of functions to create texture mipmaps from a base image, map coordinates between screen and object space, and draw quadric surfaces and NURBS.

* GLU 1.2 is the version of GLU that goes with OpenGL 1.1.
* GLU 1.3 is available and includes new capabilities corresponding to new OpenGL 1.2 features.
* The GLU specification was last updated in 1998, and it depends on features which were deprecated with the release of OpenGL 3.1 in 2009.

NURBS rendering in Coin relies heavily on GLU 1.3. As Windows does not provide a proper GLU 1.3 implementation in its glu32.lib, you need to build and install superglu before building Coin. Otherwise, you will see tessellation artifacts.

# Documentation

You can find the GLU 1.3 API documentation in the "magiclantern" branch under the _docs_ directory.
