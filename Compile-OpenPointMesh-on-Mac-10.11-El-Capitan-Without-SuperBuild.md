These setup instructions are for building OpenPointMesh without using SuperBuild. Currently there are no instructions on how to build with SuperBuild for Mac.

If you run into problems compiling OpenPointMesh see [Compiling OpenPointMesh Help](https://github.com/ProjectIRoniC/OpenPointMesh/wiki/Compiling-OpenPointMesh-Help).

-----

### Environment Setup
#### Installation of PCL 1.8 for Mac 
1. Navigate to the [Homebrew website](http://brew.sh/) and follow the setup instructions.
2. Open a Terminal Window and enter the following commands:

    `brew tap homebrew/science`

    `brew update`

    `brew install pcl --HEAD --with-openni2`

    `brew update`

-----

### Getting and Compiling the source code
1. Open the Terminal Emulator
2. Enter the following commands:

    `git clone git@github.com:ProjectIRoniC/OpenPointMesh.git`

    `cd OpenPointMesh`

    `mkdir build`

    `cd build`

    `cmake -DOpenPointMesh_WITH_SUPERBUILD:BOOL=OFF ..`

    `make`

3. When `make` is finished, OpenPointMesh will be located in **build/bin**