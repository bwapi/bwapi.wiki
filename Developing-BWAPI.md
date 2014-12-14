# Developing BWAPI {#develop}
[TOC]

# Prerequisites {#dev-prereq}
* [Git](http://git-scm.com/downloads) (Ensure git is part of your PATH variable)


# Creating a Release {#dev-release}
## Building Binaries (Windows) {#dev-bin}
### Requirements {#dev-bin-req}
* [Microsoft Visual Studio Express 2013 for Windows Desktop](http://www.microsoft.com/en-us/download/details.aspx?id=40787) *(Note: Must say __DESKTOP__)*

### Instructions {#dev-bin-inst}
1. Open the project solution in Visual Studio.
2. Ensure that you have permission to write to the `Starcraft` directory. This can be done by modifying the permissions of the directory or installing the program in the user space.
3. Build for both `DEBUG` and `RELEASE`.

## Generating Documentation (Any OS) {#dev-gen-doc}
### Requirements {#dev-gen-doc-req}
* [Doxygen](http://www.stack.nl/~dimitri/doxygen/) (1.8.6 or newer)
* [Graphviz](http://www.graphviz.org/) (For prettier diagrams)
* [Python](https://www.python.org/) *optional* (For one-command generation)

### Instructions {#dev-gen-doc-instruct}

#### With Python {#dev-gen-doc-instruct-py}
1. Navigate to `bwapi/Documentation`.
2. Change the version information in `Doxyfile`.
3. Run `python generate.py`

#### Without Python {#dev-gen-doc-instruct-npy}
1. Navigate to `bwapi/Documentation`.
2. Run `git clone git@github.com:bwapi/bwapi.wiki.git` (or pull updates into the repository)
3. Change the version information in `Doxyfile`.
4. Run `doxygen`.

Documentation should be created in `bwapi/Release_Binary/documentation` and ready for packaging. The generated log messages should contain no errors.

## Building Installer (Windows) {#dev-install}
In order to build the installer, you must first complete the Building Binaries and Generating Documentation steps.

### Requirements {#dev-install-req}
* [Inno Setup](http://www.jrsoftware.org/isdl.php) (Get the QuickStart package with Inno Script Studio)

### Instructions {#dev-install-ins}
1. Navigate to `bwapi/Installer`.
2. Open `installer.iss`.
3. Change the version information.
4. Click on `Project` and go to `Compile`.
