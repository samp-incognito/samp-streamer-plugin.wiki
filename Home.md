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

The Windows version requires the [Microsoft Visual C++ 2015 Redistributable Package (x86)](https://www.microsoft.com/en-us/download/details.aspx?id=48145).

## Compilation
Download and install the following:
* [Boost](http://www.boost.org/) (1.63.0+)
* [Eigen](http://eigen.tuxfamily.org/) (3.3.4+)
* [CMake](https://cmake.org/) (3.0+)
* C++ Compiler

Once these are installed, clone this repository recursively. Navigate to the cloned repository and enter these commands:
```
mkdir build && cd build
cmake ..
cmake --build . --config Release --target streamer_unity
```
Note that CMake will attempt to find Boost and Eigen automatically. If one or both cannot be located, then the correct path(s) will need to be specified manually by passing the `BOOST_ROOT` and/or `EIGEN3_INCLUDE_DIRS` option(s) to CMake prior to building. For example, entering this command would provide both of these paths to CMake:
```
cmake .. -DBOOST_ROOT=C:\boost -DEIGEN3_INCLUDE_DIRS=C:\eigen3
```
The compiled `streamer.dll` or `streamer.so` file should be placed in the `build\bin` directory when complete.

## [sampgdk](https://github.com/Zeex/sampgdk) Support

[samp-streamer-plugin-sampgdk-invoke](https://github.com/IstuntmanI/samp-streamer-plugin-sampgdk-invoke) can be used to invoke this plugin's natives as well as hook its callbacks from within another plugin that uses sampgdk.