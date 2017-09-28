<img src="https://raw.githubusercontent.com/eclufsc/ophidian/master/logo.png" width="200">

## What is Ophidian?
Ophidian is an open source library for physical design research and teaching.

## Ophidian Modules
* **Geometry**: Defines geometry-related classes (e.g., point, polygon, Manhattan distance);
* **[Entity](https://github.com/eclufsc/openeda/wiki/Entity-Property-System)**: Entity-property system used in almost all modules;
* **Standard Cell**: Entity system that defines the Standard-Cells and its pins;
* **Netlist**: Defines a super-hypergraph of cells (supernodes), pins (nodes) (including pads) and nets (hyperedges);
* **Interconnection**: Defines the RC-Tree structure and provides functions for wirelength estimation;
* **Timing**: Provides functions for delay calculation (e.g., Elmore Delay) and classes for storing timing information read from timing libraries;
* **Placement**: Stores placement-related properties for Netlist's entities (e.g., position, geometry);
* **Timing-Driven Placement**: Provides a function for generating RC-Trees from Steiner Trees (using Flute algorithm), based on Placement information;
* **Design**: Creates a design of a system using input files;

## Compiling he project
1. Run the command `git clone --recursive git://github.com/eclufsc/ophidian.git`. It will creates a new folder, "ophidian".
2. `cd ophidian`
3. Create a build folder and go inside: `mkdir build`, `cd build`
4. Run cmakewith the right parameters: `cmake .. -DCMAKE_BUILD_TYPE=Release`
5. Run the Makefile: `make`
6. It creates an executable that you can launch: `./test/ophidian_tests`

You will probably need some libraries such as boost, glog and flex.

## How to use?
Create a new class that includes **"ophidian/design/DesignBuilder.h"**. You can now create a new ICCAD2017ContestDesignBuilder or ICCAD2015ContestDesignBuilder object. In the constructor of these objects, you have to give the three files of the contest in this order:
```c++
ICCAD2017ContestDesignBuilder DesignBuilder("path/to/cells_modified.lef", "tech.lef", "placed.def");
```
or
```c++
ICCAD2015ContestDesignBuilder ICCAD2015DesignBuilder("lef_file", "def_file", "verilog_file");
```
Finally, use the build() method to build the system. You can see an example in ophidian/test/design/design_test.cpp.