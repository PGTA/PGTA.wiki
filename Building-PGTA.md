## Clone PGTA Repositories 

1. `git clone git@github.com:kt2davie/PGTA.git`
1. `git submodule update --recursive --init`

## Windows VS2013 (requires Update 4)
1. The PGTA build chain has a step that builds SDL2 which requires DirectX SDK
1. Download and install DirectX SDK June 2010 release from [here](http://www.microsoft.com/en-ca/download/details.aspx?id=6812)
1. Ensure the latest Visual Studio 2013 update is installed (currently Update 4).
1. `cd PGTA/src/premake/`
1. Run vs2013.bat to generate a VS2013 solution
1. Open the VS2013 solution found in `PGTA/src/premake/vs2013/PGTA.sln`
1. Build PGTA with Visual Studio

## Linux and Mac OSX
1. Ensure all SDL dependencies are installed prior to building.
  * Information about Linux dependencies can be found on the [SDL FAQ](http://wiki.libsdl.org/FAQLinux) 
  * Information for both OS X and LINUX can be found in `PGTA/src/external/SDL2/docs/README-macosx.md` and   `PGTA/src/external/SDL2/docs/README-linux.md`
1. Run `linux_gmake.sh` or `osx_gmake.sh`
1. These scripts will build PGTA and all of the dependencies.

## PGTA Binaries 
1. PGTA binaries will be stored in `PGTA/bin/`