# Intro to Software Design Multithreading Between Different Classes Overview

[Home](https://github.com/Molly-M-Laugh/Molly-M-Laugh/wiki)

## Problem Statement

Create a multithreaded project that auto-runs and auto-stops once all processing is done. Contents of a csv file of a specified layout will be read by the input layer, formatted as packages, and passed down a chain of class nodes for a total of four other layers, of which the fifth layer processes groups of the packages with a print message for a short amount of time. Each layer is connected to associated nodes of adjacent layers via a type of queue serving as a buffer. The number of nodes of adjacent layers only decreases or increases by a factor of two at most. Packages only advance in one direction. Lastly, each layer will look at a different part of a package's contents to decide which of an upcoming node to send the package to, alongside any other functions of the node with the package such as a node id. 

In order to condense information and to respect assignment privacy, further details on how each of the five layers function will not be provided.

## Developer and User Documentation

Due to restrictions on sharing project contents publicly, the developer and user documentation has been combined. The project is made up of nine Java files: Two are for implementing the queue buffer, one is for a class to act as a package, five are for the five processing layers, and the last is a test file creating and demonstrating the layout specified in the original prompt. Additionally, a csv file with a specified file layout is required to act as the incoming orders. 

For future reuse, all current nodes expect only the number of inputs or outputs in one direction and will do certain logic to them (mainly adding ids) as given in the original prompt, and the first and fifth layers must still be the how packages enter and exit the thread. Otherwise, so long as the buffering system is used, possibly expanded if a larger input file is used, and either the second through fourth layer's nodes or new nodes are used, new systems to pass packages along can be made.

## CodeDocs, Source Code

Due to the restrictions of the course (ECE:3330), the project can be discussed, but code, files nor schematics of the implementing structure should be shared. Thus, both code-related documents and source code are unable to be provided in this public repository. 