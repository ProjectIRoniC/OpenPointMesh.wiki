**SuperBuild is currently only available in the [SuperBuild branch](https://github.com/ProjectIRoniC/OpenPointMesh/tree/SuperBuild)**

For more information on SuperBuild see the [SuperBuild FAQ](https://github.com/ProjectIRoniC/OpenPointMesh/wiki/SuperBuild-FAQ).

If you run into problems compiling OpenPointMesh see [Compiling OpenPointMesh Help](https://github.com/ProjectIRoniC/OpenPointMesh/wiki/Compiling-OpenPointMesh-Help).

-----

### Environment Setup
#### Installation of MSYS2
1. Download MSYS2 [here](https://sourceforge.net/projects/msys2/files/latest/download)
2. Perform one time MSYS2 setup instructions [here](https://msys2.github.io/)

#### Installation of CMake, FreeGLUT, git, mingw-w64, and mingw-w64 debugger for MSYS2
1. Open the MSYS2 shell: either use the Windows Start menu or open the file ‪c:\msys64\msys2_shell.bat
2. In the MSYS2 shell enter the command:

    `pacman -S base-devel git mingw-w64-x86_64-cmake mingw-w64-x86_64-toolchain mingw-w64-x86_64-freeglut mingw-w64-x86_64-python3`

3. After installation close the MSYS2 shell

### Getting and Compiling the source code
1. Open the mingw64 shell: either use the Windows Start menu or open the file c:/msys64/mingw64_shell.bat
2. Enter the following commands in the mingw64 shell:

    `cd /c/`

    `git clone git@github.com:ProjectIRoniC/OpenPointMesh.git`

    `cd OpenPointMesh`

    `git checkout SuperBuild`

    `mkdir build`

    `cd build`

    `cmake .. -G “MSYS Makefiles”`

    `make`

#### SuperBuild Configuration Options
See the [SuperBuild Configuration Options](https://github.com/ProjectIRoniC/OpenPointMesh/wiki/OpenPointMesh-SuperBuild-Configuration-Options) for more information on customizing your OpenPointMesh build.