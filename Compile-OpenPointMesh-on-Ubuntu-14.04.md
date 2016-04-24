**SuperBuild is currently only available in the [SuperBuild branch](https://github.com/ProjectIRoniC/OpenPointMesh/tree/SuperBuild)**

These setup instructions are for building OpenPointMesh using SuperBuild. For instructions on how to build without SuperBuild see [here](https://github.com/ProjectIRoniC/OpenPointMesh/wiki/Compile-OpenPointMesh-on-Ubuntu-14.04-Without-SuperBuild).

For more information on SuperBuild see the [SuperBuild FAQ](https://github.com/ProjectIRoniC/OpenPointMesh/wiki/SuperBuild-FAQ).

If you run into problems compiling OpenPointMesh see [Compiling OpenPointMesh Help](https://github.com/ProjectIRoniC/OpenPointMesh/wiki/Compiling-OpenPointMesh-Help).

-----

### Environment Setup
#### Installation of gcc/g++5, build-essential, freeglut, cmake, git, autoconf, libtool, udev and python
1. Open the Terminal Emulator
2. Enter the following commands:

    `sudo apt-get install software-properties-common`

    `sudo add-apt-repository ppa:george-edison55/cmake-3.x`

    `sudo add-apt-repository ppa:ubuntu-toolchain-r/test`

    `sudo apt-get update`

    `sudo apt-get install gcc-5 g++-5 build-essential freeglut3-dev libxmu-dev libxi-dev cmake git autoconf libtool libudev-dev python3-dev`

    `sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-5 60 --slave /usr/bin/g++ g++ /usr/bin/g++-5`

-----

### Getting and Compiling the source code
1. Open the Terminal Emulator
2. Enter the following commands:

    `git clone git@github.com:ProjectIRoniC/OpenPointMesh.git`

    `cd OpenPointMesh`

    `git checkout SuperBuild`

    `mkdir build`

    `cd build`

    `cmake ..`

    `make`

#### SuperBuild Configuration Options
See the [SuperBuild Configuration Options](https://github.com/ProjectIRoniC/OpenPointMesh/wiki/OpenPointMesh-SuperBuild-Configuration-Options) for more information on customizing your OpenPointMesh build.