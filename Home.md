This plugin streams objects, pickups, checkpoints, race checkpoints, map icons, and 3D text labels at user-defined server ticks. Basic area detection is also included. Because it is written entirely in C++, much of the overhead from PAWN is avoided. This streamer, as a result, is quite a bit faster than any other implementation currently available in PAWN.

## Documentation
* [Natives](/samp-incognito/samp-streamer-plugin/wiki/Natives)
* [Callbacks](/samp-incognito/samp-streamer-plugin/wiki/Callbacks)

## Compilation
#### Windows
Open the solution file (streamer.sln) in Microsoft Visual Studio 2010 (or higher). Build the project.

To generate project files for a different version of Visual Studio, download Premake 5.x (or higher), and type `premake5 vs20xx` (where `xx` completes the version number, as in `vs2010`) in the top directory.

#### Linux
Install the GNU Compiler Collection and GNU Make. Type `make` in the top directory to compile the source code.

To generate the GNU makefiles again, download Premake 4.x (or higher), and type `premake4 gmake` in the top directory.

## Download
The latest binaries for Windows and Linux can be found [here](/samp-incognito/samp-streamer-plugin/releases).