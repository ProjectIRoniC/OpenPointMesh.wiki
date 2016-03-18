**What is SuperBuild?**

SuperBuild is part of the OpenPointMesh build process that downloads and build the dependencies of OpenPointMesh with minimal setup.

**How do I build OpenPointMesh using SuperBuild?**

Instructions for building OpenPointMesh using SuperBuild are currently available for [Ubuntu 14.04](https://github.com/ProjectIRoniC/OpenPointMesh/wiki/Compile-OpenPointMesh-on-Ubuntu-14.04) and [Windows](https://github.com/ProjectIRoniC/OpenPointMesh/wiki/Compile-OpenPointMesh-on-Windows).

**Can I build OpenPointMesh without SuperBuild?**

Instructions for building OpenPointMesh without using SuperBuild are currently available for [Ubuntu 14.04](https://github.com/ProjectIRoniC/OpenPointMesh/wiki/Compile-OpenPointMesh-on-Ubuntu-14.04-Without-SuperBuild) and [Mac 10.11 El Capitan](https://github.com/ProjectIRoniC/OpenPointMesh/wiki/Compile-OpenPointMesh-on-Mac-10.11-El-Capitan-Without-SuperBuild).

**Is SuperBuild configurable?**

SuperBuild configuration options can be seen on the [SuperBuild Configuration Options Wiki Page](https://github.com/ProjectIRoniC/OpenPointMesh/wiki/OpenPointMesh-SuperBuild-Configuration-Options).

**What are the dependencies built?**

On default settings SuperBuild currently builds:
- [Boost](http://www.boost.org/) 1.60
- [BZip2](http://www.bzip.org/) 1.0.6
- [Eigen](http://eigen.tuxfamily.org/) 3.2.7
- [FLANN](http://www.cs.ubc.ca/research/flann/) master
- [FontConfig](https://www.freedesktop.org/wiki/Software/fontconfig/) 2.11.1
- [Freetype](http://www.freetype.org/) 2.6.3
- [GraphViz](http://www.graphviz.org/) master
- [JPEG](https://jpeg.org/) 8.4.0
- [LCMS](http://www.littlecms.com/) 1.19
- [LibUSB](http://www.libusb.org/) master
- [MNG](http://www.libpng.org/pub/mng/) 1.0.10
- [Point Cloud Library](http://pointclouds.org/) 1.7.2
- [PNG](http://www.libpng.org/pub/png/) 1.5.10
- [Qhull](http://www.qhull.org/) master
- [Qt4](http://www.qt.io/) 4.8.6
- [TIFF](http://www.remotesensing.org/libtiff/) 3.8.2
- [VTK](http://www.vtk.org/) 6.3.0
- [ZLIB](http://www.zlib.net/) 1.2.8

**Can I use SuperBuild to build dependencies from the latest sources?**

Yes, this is typically done by editing the configuration files in the *\<OpenPointMeshRoot\>/SuperBuild* folder. Each dependency has a cmake file named *External_\<dependency name\>.cmake* where you can change the setting from where the sources are downloaded. An example for using zlib from the master repository swap the URL download for GIT like this:

    # SET( ${proj}_URL https://github.com/madler/zlib/archive/v1.2.8.tar.gz )
    # SET( ${proj}_MD5 1eabf2698dc49f925ce0ffb81397098f )
    SET( ${proj}_REPOSITORY "${git_protocol}://github.com/madler/zlib" )
    SET( ${proj}_GIT_TAG "v1.2.8" )

And also edit the *ExternalProject_Add* configuration to look like this:

    # URL               ${${proj}_URL}
    # URL_MD5           ${${proj}_MD5}
    GIT_REPOSITORY      ${${proj}_REPOSITORY}
    GIT_TAG             ${${proj}_GIT_TAG} 

**Why do the *Find\<package\>.cmake* modules just call `find_package()` and `pkg_check_modules()`?**

CMake ships with many *Find\<package\>.cmake* modules, but these generally only find libraries and include paths. Since we are building the dependencies, we can make use of the [CMake Package Configuration Files](https://cmake.org/cmake/help/v3.4/manual/cmake-packages.7.html#package-configuration-file) and [pkg-config Files](https://www.freedesktop.org/wiki/Software/pkg-config/) which will give us more information in the form of [Imported Targets](https://cmake.org/cmake/help/v3.4/manual/cmake-buildsystem.7.html#imported-targets). For example, when building static libraries we need the packages upstream to tell the packages downstream what other static libraries are needed at link time and include them where needed.

**Why are some *Find\<package\>.cmake* modules missing like *FindPNG.cmake*?**

The [CMake Package Configuration Files](https://cmake.org/cmake/help/v3.4/manual/cmake-packages.7.html#package-configuration-file) and [pkg-config Files](https://www.freedesktop.org/wiki/Software/pkg-config/) are not always supplied when compiling since their creation is based on the maintainers of the library.

**How much hard disk space does SuperBuild take up?**

Depending on set [SuperBuild Configuration Options](https://github.com/ProjectIRoniC/OpenPointMesh/wiki/OpenPointMesh-SuperBuild-Configuration-Options) the compilation can take up 7+ GB of hard disk space.

**How long does it take to build?**

SuperBuild on an Intel i5 3.40GHz with parallel builds can take 2+ hours to complete. An AMD Athlon 1.60GHz single threaded build can take 6+ hours to complete.