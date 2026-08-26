# Intro
This project is for compiling the Tangledeep code published at https://github.com/aaversa/tangledeep. That repository does not include all the necessary pieces to actually compile the repository. This project includes some csproj files and instructions for building the project.

There might be platform-specific differences. Building this works for me on Linux with the GOG version.

# Dependencies
* ilspycmd, or your other C# decompilation tool of choice. As of writing, this installs the latest version: `dotnet tool install --global ilspycmd --version 11.0.0.9375`
* The latest dotnet-SDK (10.0 as of writing) works for me, even with uninstalling Mono and all other .NET versions.

# Setup
Some proprietary libraries are apparently embedded in the Assembly-CSharp.dll file that ships with the game. These can't be referred to separately, and the other classes in the file will conflict with the ones we're already compiling (among other problems). Adding a direct reference to that file doesn't really work, since that's the file we're looking to compile ourselves. The only solution thus far is to decompile the dll in order to get the required parts. Note that the legality of decompiling depends on where you live. I understand it to be legal in the EU when done for compatibility reasons - and we're not actually interested in reading any of the code, only to compile it again.

* Copy the contents of the "Managed" directory in the game files, for me it's `Tangledeep/game/Tangledeep_Data/Managed/`, to the Assets/ directory.
* Inside the "Managed"-directory: `ilspycmd Assembly-CSharp.dll -p -o OutDir`
* This creates a decompiled project structure in OutDir/. Copy all the Rewired* directories from here into Assets/Rewired/ (create the directory).
* Check if you need to make changes to the csproj file at `Assets/Assembly-CSharp.csproj`. Currently it hardcodes some constants for build settings.

# Compilation
* `dotnet build` to compile a debug build.
* `dotnet publish --self-contained -r linux-x64 -c Release` to make a release of the game.
You can test your changes easier if you rename the existing "Managed" directory and symlink `Tangledeep/game/Tangledeep_Data/Managed/` in your game directory to the build directory under "Assets/bin/".
