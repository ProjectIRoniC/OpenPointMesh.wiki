These setup instructions are for building OpenPointMesh without using SuperBuild. For instructions on how to build with SuperBuild see [here](https://github.com/ProjectIRoniC/OpenPointMesh/wiki/Compile-OpenPointMesh-on-Ubuntu-14.04).

If you run into problems compiling OpenPointMesh see [Compiling OpenPointMesh Help](https://github.com/ProjectIRoniC/OpenPointMesh/wiki/Compiling-OpenPointMesh-Help).

-----

### Environment Setup
#### Installation of PCL 1.7 for Ubuntu 
1. Navigate to the [Point Cloud Library Linux Download Page](http://www.pointclouds.org/downloads/linux.html) and download the prebuilt binary for Ubuntu.
2. Follow the instructions on the webpage for installation.

#### Installation of Qt 4 Library for Ubuntu 
1. Navigate to the [Qt download site](http://www.qt.io/download/).
2. Choose licensing option according to your needs.
3. Choose distribution options for the project.
4. Choose Open Source usage options.
5. Download the installation executable and follow the prompts for installation.

#### Installation of C++ 4.8.4 
1. Open the Terminal Emulator
2. Enter the following command to install C++:

    `sudo apt-get install g++`

#### Google Test 1.7.0 (GTest)
1. At the command line type `sudo apt-get install libgtest-dev`
2. Install cmake if you have not already: `sudo apt-get install cmake`
3. Navigate to the directory where the source files were downloaded: `cd /usr/src/gtest`
4. Setup the cmake project: `sudo cmake CMakeLists.txt`
5. Compile the gtest source code: `sudo make`
6. Copy the compiled libraries into the default destination: `sudo cp *.a /usr/lib`

-----

### Getting and Compiling the source code
1. Open the Terminal Emulator
2. Enter the following commands:

     `git clone git@github.com:ProjectIRoniC/OpenPointMesh.git`

     `cd OpenPointMesh`

     `mkdir build`

     `cd build`

     `cmake ..`

     `make`