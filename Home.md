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