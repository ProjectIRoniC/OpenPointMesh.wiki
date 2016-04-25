**SuperBuild is currently only available in the [SuperBuild branch](https://github.com/ProjectIRoniC/OpenPointMesh/tree/SuperBuild)**

These setup instructions are for building OpenPointMesh using SuperBuild. For instructions on how to build without SuperBuild see [here](https://github.com/ProjectIRoniC/OpenPointMesh/wiki/Compile-OpenPointMesh-on-Mac-10.11-El-Capitan-Without-SuperBuild).

For more information on SuperBuild see the [SuperBuild FAQ](https://github.com/ProjectIRoniC/OpenPointMesh/wiki/SuperBuild-FAQ).

If you run into problems compiling OpenPointMesh see [Compiling OpenPointMesh Help](https://github.com/ProjectIRoniC/OpenPointMesh/wiki/Compiling-OpenPointMesh-Help).

-----

### Environment Setup
#### Installation of Xcode
1. Install [Xcode from the Mac App Store](https://itunes.apple.com/au/app/xcode/id497799835?mt=12)

#### Installation of Python 3
1. Install [Python 3](https://www.python.org/downloads/) by downloading and running the installer

#### Installation of Homebrew
1. Navigate to the [Homebrew website](http://brew.sh/) and follow the setup instructions.

#### Installation of cmake, autoconf, automake, libtool
1. Open the Terminal Emulator
2. Enter the following commands:

    `brew install cmake autoconf automake libtool`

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