This page contains information on SuperBuild configuration options for OpenPointMesh. Typically these options are set when executing the `cmake ..` command. OpenPointMesh can be configured with default options by not adding any additional arguments, but these options can be overwritten by passing the following command line options to cmake at configure time. An example configuration command is: `cmake -DBUILD_SHARED_LIBS:BOOL=OFF -DEP_LOG_INSTALL=ON ..` **<-- Notice how the `..` comes after the options**

| Option  | Default Setting | Description | Notes |
| ------- | --------------- | ----------- | ----- |
| -D\<option\>:BOOL=\<value\> | | The template for turning configuration options on or off |
| \<value\> | | Should the option be used or not | Possible values: `ON` \| `TRUE` \| `YES` \| `OFF` \| `FALSE` \| `NO` |
| OpenPointMesh_WITH_SUPERBUILD | ON | Set to use SuperBuild, Disable to use System Libraries instead | |
| CMAKE_INCLUDE_DIRECTORIES_BEFORE | ON | Set to prepend include directories | |
| CMAKE_POSITION_INDEPENDENT_CODE | ON | Set to use Position Independent Code | |
| BUILD_SHARED_LIBS | ON | Build Shared Libraries | |
| BUILD_WITH_STATIC_STANDARD_LIBRARIES | OFF | Build using static standard c/cxx libraries | |
| LINK_TIME_OPTIMIZATION | OFF | Use Link Time Optimization (only affects Release and RelWithDebInfo builds) | ***Warning Experimental*** This feature is still under development and is likely to make builds fail |
| EP_LOG_DOWNLOAD | OFF | Wrap External Projects download in script to log output | |
| EP_LOG_UPDATE | OFF | Wrap External Projects update in script to log output | |
| EP_LOG_CONFIGURE | OFF | Wrap External Projects configure in script to log output | |
| EP_LOG_BUILD | OFF | Wrap External Projects build in script to log output | |
| EP_LOG_TEST | OFF | Wrap External Projects test in script to log output | |
| EP_LOG_INSTALL | OFF | Wrap External Projects install in script to log output | |