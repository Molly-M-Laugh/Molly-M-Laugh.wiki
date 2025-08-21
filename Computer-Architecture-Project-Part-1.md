# Computer Architecture Project Part 1 Overview

[Home](https://github.com/Molly-M-Laugh/Molly-M-Laugh/wiki)

## Problem Statement

From provided template files and schematics of a simplified computation system, use Verilog (by oneself or with a partner), to make a finite state machine to implement some simple computational commands (add, subtract, or, and, etc.), similar how it is implemented in a real computer. The included files include a completion file, a testbench file, and files for the alu, control module, a mux, a register file and a status register. Changes for this part only occur in the control and compilation file, where after some seconds to initialize conditions throughout the whole system, changes should be made to raise or lower control variables to other modules and modules should be connected, in order to ensure command execution in parts of the ideal command pipeline (fetch, decode, compute, memory, and write).

## Developer and User Documentation

Due to the restrictions on the description of the Verilog files, developer and user documentation sections have been combined. This project was done with a partner.

Once all the files are obtained and initialized in a Verily-compatible compiler, running the compiler file will cause the system to simulate a simplified, ideal computer architecture system executing simple functions like simple calculations, nop, shifts, and simple logical operations from the testbench file. Changes to the control file were done to cause these commands to execute properly according to the provided trigger conditions and control variables we were allowed to manipulate. Meanwhile, changes to the compilation file were done to allow for changes in one module's output variables to cascade as inputs to their proper modules.

## CodeDocs, Source Code

Due to the restrictions of the course (ECE:3350), the project can be discussed, but code, files nor schematics of the implementing structure are not allowed to be shared. Thus, both code documents and source code are unable to be provided in this public repository. Also, due to the professor having written the templates specifically for this project, the Verilog structure in each file is not allowed to be discussed past that it follows formal Verilog module structuring.