> Language: **English**, [Russian](Home-RU).

## Reference
* [Natives](Natives)
* [Callbacks](Callbacks)
* [Definitions](Definitions)
* [Enumerator](Enumerator)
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
#### Windows
Open the solution file (`streamer.sln`) in Microsoft Visual Studio 2015 (or higher). Build the project.

To generate project files for a different version of Visual Studio, download Premake 5.x (or higher), and type `premake5 vs20xx` (where `xx` completes the version number, as in `vs2015`) in the top directory.

#### Linux
Install the GNU Compiler Collection and GNU Make. Type `make` in the top directory to compile the source code.

To generate the GNU makefiles again, download Premake 5.x (or higher), and type `premake5 gmake` in the top directory.