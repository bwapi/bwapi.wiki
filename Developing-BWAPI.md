# Developing BWAPI {#develop}
[TOC]

# Creating a Release {#dev-release}


## Generating Documentation (Any OS) {#dev-gen-doc}
### Requirements {#dev-gen-doc-req}
* [Doxygen](http://www.stack.nl/~dimitri/doxygen/) (1.8.6 or newer)
* [Graphviz](http://www.graphviz.org/) (For prettier diagrams)

### Instructions {#dev-gen-doc-instruct}
1. Navigate to `bwapi/Documentation`.
2. Run the `doxygen` application/command.

Documentation should be created in `bwapi/Release_Binary/documentation` and ready for packaging. The generated log messages should contain no errors.
