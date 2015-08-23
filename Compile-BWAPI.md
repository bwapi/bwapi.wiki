# Creating a Release
## Building Binaries (Windows)
### Requirements
* [Microsoft Visual Studio Express 2013 for Windows __Desktop__](https://www.visualstudio.com/downloads/download-visual-studio-vs)
* [Git](http://git-scm.com/downloads) (Ensure git is part of your PATH variable)

### Instructions
1. Open the project solution in Visual Studio.
2. Ensure that you have permission to write to the `Starcraft` directory. This can be done by modifying the permissions of the directory or installing the program in the user space.
3. Build for both `DEBUG` and `RELEASE`.

## Generating Documentation (Any OS)
### Requirements
* [Doxygen](http://www.stack.nl/~dimitri/doxygen/) (1.8.6 or newer)
* [Graphviz](http://www.graphviz.org/) (For prettier diagrams)

### Instructions
1. Navigate to `bwapi/Documentation`.
2. Change the version information in `Doxyfile`.
3. Run `doxygen`

Documentation should be created in `bwapi/Release_Binary/documentation` and ready for packaging. The generated log messages should contain no errors.

## Building Installer (Windows)
In order to build the installer, you must first complete the Building Binaries and Generating Documentation steps.

### Requirements
* [Inno Setup](http://www.jrsoftware.org/isdl.php) (Get the QuickStart package with Inno Script Studio)

### Instructions
1. Navigate to `bwapi/Installer`.
2. Open `installer.iss`.
3. Change the version information.
4. Click on `Project` and go to `Compile`.

# Server/Full Stack Setup
These are the steps to compile EVERYTHING. You typically don't need to do this, unless you're working on all of the components. Usually you can leave the installer compilation to the BWAPI build server.

1. [Install Microsoft Visual Studio Express 2013 for Windows __Desktop__](https://www.visualstudio.com/downloads/download-visual-studio-vs)
2. [Install Microsoft Build Tools 2013](http://www.microsoft.com/en-us/download/details.aspx?id=40760) (?)
2. Download the [Cygwin Installer](https://cygwin.com/install.html)
3. Run the following command on the Cygwin installer: `setup-x86_64.exe -q -P git cppcheck doxygen graphviz bash pngcrush`
4. [Install Java](https://java.com/en/download/)
5. [Install Inno Setup](http://www.jrsoftware.org/isdl.php#stable)
6. Add the location of msbuild, Cygwin `/bin`, Java, and Inno Setup to your PATH variable

# Versioning
BWAPI versioning is categorized as follows: `major.minor.patch [Beta]`

The major version is increased when massive structural changes are being made.

The minor version is increased when changes are made that would otherwise cause a module compiled for the previous version to not work correctly in some cases (known as breaking changes).

The patch version is increased when any non-breaking changes are made.

The `Beta` tag is appended to a major version increase until stability has been verified and the release is considered acceptable for use.