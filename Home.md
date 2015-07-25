## Reference
* [Natives](Natives)
* [Callbacks](Callbacks)
* [Definitions](Definitions)
* [Enumerator](Enumerator)
* [Tags](Tags)

More information can be found in the [SA-MP forum thread](http://forum.sa-mp.com/showthread.php?t=102865).

## Server Instructions
* Create a directory called `plugins` inside of the server directory if one does not already exist.
* Place the plugin file (`streamer.dll` or `streamer.so`) inside of this directory.
* Add the following line to server.cfg so that the plugin will load the next time the server starts:
 * `plugins streamer.dll` (Windows)
 * `plugins streamer.so` (Linux)
* On Windows, add `streamer.inc` to the `pawno\include folder`.
* Include this file in any of the scripts the server is running:
 * `#include <streamer>`
* Recompile the scripts with any desired natives and callbacks provided by the include file.
* Start the server.

## Binary Compilation
#### Windows
Open the solution file (`streamer.sln`) in Microsoft Visual Studio 2010 (or higher). Build the project.

To generate project files for a different version of Visual Studio, download Premake 5.x (or higher), and type `premake5 vs20xx` (where `xx` completes the version number, as in `vs2010`) in the top directory.

#### Linux
Install the GNU Compiler Collection and GNU Make. Type `make` in the top directory to compile the source code.

To generate the GNU makefiles again, download Premake 4.x (or higher), and type `premake4 gmake` in the top directory.