These setup instructions are for building OpenPointMesh without using SuperBuild. For instructions on how to build with SuperBuild see [here](https://github.com/ProjectIRoniC/OpenPointMesh/wiki/Compile-OpenPointMesh-on-Ubuntu-14.04).

If you run into problems compiling OpenPointMesh see [Compiling OpenPointMesh Help](https://github.com/ProjectIRoniC/OpenPointMesh/wiki/Compiling-OpenPointMesh-Help).

-----

### Environment Setup
#### Installation of PCL 1.7 for Ubuntu 
1. Navigate to the [Point Cloud Library Linux Download Page](http://www.pointclouds.org/downloads/linux.html) and download the prebuilt binary for Ubuntu.
2. Follow the instructions on the webpage for installation.

#### Installation of Qt 4 Library for Ubuntu 
1. Open the Terminal Emultor
2. Enter the following command to install Qt4

    `sudo apt-get install qt4-default libqt4-dev qtchooser qt4-designer`

#### Installation of C++ 4.8.4 and CMake
1. Open the Terminal Emulator
2. Enter the following commands to install C++ and CMake:

    `sudo add-apt-repository ppa:george-edison55/cmake-3.x`

    `sudo apt-get update`

    `sudo apt-get install g++ cmake`

#### Installation of FreeGLUT 
1. Open the Terminal Emulator
2. Enter the following command to install FreeGLUT packages:

    `sudo apt-get install freeglut3-dev libxmu-dev libxi-dev`

#### Google Test 1.7.0 (GTest)
#####Steps
1. `sudo apt-get install libgtest-dev`
2. `sudo apt-get install cmake`
3. `cd /usr/src/gtest`
4. `sudo cmake CMakeLists.txt`
5. `sudo make`
6. `sudo cp *.a /usr/lib`

#####Explanation
1. We download the libraries for Google Test
2. Make sure cmake is installed, because we will use it to build the GTest libraries from source
3. All the source files were downloaded to this location and need to be compiled to create the libraries
4. We need to setup the cmake project so we can automate the build process
5. Now we actually build the GTest libraries. After this is finished the ".a" files are the compiled libraries.
6. We need to copy these ".a" files into the "/usr/lib" directory, so that they are accessible for our testing      applications elsewhere.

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
4. Optional additional steps to build viewer source code. Enter the following commands:

     `cd ../viewer`

     `mkdir build`

     `cd build`

     `cmake ..`

     `make`