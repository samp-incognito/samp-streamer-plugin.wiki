> Language: **English**, [Russian](Home-RU)

## Reference
* [Natives](Natives)
* [Callbacks](Callbacks)
* [Definitions](Definitions)
* [Enum](Enum)
* [Tags](Tags)

More information can be found in the [SA-MP forum thread](http://forum.sa-mp.com/showthread.php?t=102865).

## Instructions
* Create a directory called `plugins` inside of the server directory if one does not already exist.
* Place the plugin file (`streamer.dll` or `streamer.so`) inside of the directory that was just created.
* Add the following line to `server.cfg` so that the plugin will load the next time the server starts:
  * `plugins streamer.dll` (Windows)
  * `plugins streamer.so` (Linux)
* On Windows, add `streamer.inc` to the `pawno\include` folder.
* Add the following line to any of the scripts the server is running:
  * `#include <streamer>`
> Note that the Windows version requires the [Microsoft Visual C++ 2015 Redistributable Package (x86)](https://www.microsoft.com/en-us/download/details.aspx?id=48145).

## Compilation
Download and install the following:
* [Boost](http://www.boost.org/)
* [Eigen](http://eigen.tuxfamily.org/)
* [CMake](https://cmake.org/) (3.0+)
* C++ Compiler

Once these are installed, clone this repository recursively. Navigate to the cloned repository and enter these commands:
```
mkdir build && cd build
cmake ..
cmake --build . --config Release
```
Note that CMake will attempt to find Boost and Eigen automatically. If they cannot be located, then their paths will need to be specified manually with the `BOOST_ROOT` and `EIGEN3_INCLUDE_DIRS` options. For example, entering this command would provide both of these paths to CMake (these would be altered depending on where they are actually located):
```
cmake .. -DBOOST_ROOT=C:\boost DEIGEN3_INCLUDE_DIRS=C:\eigen3
```
The compiled `streamer.dll` or `streamer.so` file should be placed in the `build\bin` directory when complete.

## [sampgdk](https://github.com/Zeex/sampgdk) Support

[samp-streamer-plugin-sampgdk-invoke](https://github.com/IstuntmanI/samp-streamer-plugin-sampgdk-invoke) can be used to invoke this plugin's natives as well as hook its callbacks from within another plugin that uses sampgdk.