# Developing BWAPI {#develop}
[TOC]

# Creating a Release {#dev-release}
## Building Binaries (Windows) {#dev-bin}
### Requirements {#dev-bin-req}
* [Git](http://git-scm.com/downloads) (Ensure git is part of your PATH environment)
* [Visual C++ 2010 Express](http://www.visualstudio.com/downloads/download-visual-studio-vs)


## Generating Documentation (Any OS) {#dev-gen-doc}
### Requirements {#dev-gen-doc-req}
* [Git](http://git-scm.com/downloads)
* [Doxygen](http://www.stack.nl/~dimitri/doxygen/) (1.8.6 or newer)
* [Graphviz](http://www.graphviz.org/) (For prettier diagrams)
* [Python](https://www.python.org/) *optional* (For one-command generation)

### Instructions {#dev-gen-doc-instruct}

#### With Python {#dev-gen-doc-instruct-py}
1. Navigate to `bwapi/Documentation`.
2. Run `python generate.py`

#### Without Python {#dev-gen-doc-instruct-npy}
1. Navigate to `bwapi/Documentation`.
2. Run `git clone git@github.com:bwapi/bwapi.wiki.git` (or pull updates into the repository)
3. Run `doxygen`.

Documentation should be created in `bwapi/Release_Binary/documentation` and ready for packaging. The generated log messages should contain no errors.

## Building Installer {#dev-install}
