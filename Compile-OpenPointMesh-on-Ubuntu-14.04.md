# Environment Setup
### Installation of gcc/g++5, freeglut, cmake, git and python
1. Open the Terminal Emulator
2. Enter the following commands:

    `sudo apt-get install software-properties-common`

    `sudo add-apt-repository ppa:george-edison55/cmake-3.x`

    `sudo add-apt-repository ppa:ubuntu-toolchain-r/test`

    `sudo apt-get update`

    `sudo apt-get install gcc-5 g++-5 freeglut3-dev cmake git python3-dev`

    `sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-5 60 --slave /usr/bin/g++ g++ /usr/bin/g++-5`

# Getting and Compiling the source code
1. Open the Terminal Emulator
2. Enter the following commands:

    `git clone git@github.com:ProjectIRoniC/OpenPointMesh.git`

    `cd OpenPointMesh`

    `mkdir build`

    `cd build`

    `cmake ..`

    `make`

### Build Configuration Options
See the [Build Configuration Options](https://github.com/ProjectIRoniC/OpenPointMesh/wiki/OpenPointMesh-Build-Configuration-Options) for more information on customizing your OpenPointMesh build.