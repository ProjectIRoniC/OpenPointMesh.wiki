This page contains information and links for troubleshooting common problems faced while compiling OpenPointMesh from source.

-----

#### General Tips
- Some problems can be caused by altering the cmake configuration between builds. Deleting the file *CMakeCache.txt* in build folders will make CMake go through the setup configuration again. This is true for both OpenPointMesh and any dependencies OpenPointMesh is building.
- When deleting the CMake Cache file doesn't work, deleting the *build* folder and recompiling can sometimes fix issues. This trick also works on dependencies in the *build* folder (ex. *zlib-build*) if you need to rebuild a dependency.

#### Helpful git links
- If you have not installed git before you should follow the [first time setup directions](https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup).
- Using git to download sources might cause a "Permission denied public key error", see [permission denied public key troubleshooting](https://help.github.com/articles/error-permission-denied-publickey/).