# Computer Architecture Project Part 2 Overview

[Home](https://github.com/Molly-M-Laugh/Molly-M-Laugh/wiki)

## Problem Statement

Building on the work done in part 2 and with additional files, use Verlilog to implement more complex commands (different types of load and store operations) while adding modules that represent data memory and some additional muxes. The alu, control module, a mux, a register file, status register, a branching decider, a full adder, a pc, an instruction register, and an instruction memory module should still function in this system with simple computation, logical and shift operations, and simple branches, on top of the new register storage and load instructions. With a partner or by oneself, edit the control and compilation file to add the new modules and raise or lower control variables to the correct modules to ensure proper instruction execution in parts of the ideal command pipeline (fetch, decode, compute, memory, and write). Additionally, write two .data files to have the system execute the provided sorting algorithm and the given multiplication scenarios.

## Developer and User Documentation

Due to the restrictions on the description of the Verilog files, developer and user documentation sections have been combined. This project was done with a partner.

Once all the files are obtained and initialized in a Verily-compatible compiler, running the compiler file will cause the system to simulate a simplified, ideal computer architecture system executing simple functions like simple calculations, nop, shifts, simple logical operations, simple branch operations, and load and store operations from the provided and produced data file. Changes to the control file were done to cause these commands to execute properly according to the provided trigger conditions and new control variables we were allowed to manipulate. Meanwhile, changes to the compilation file were done to allow for changes in one module's output variables to cascade as inputs to the proper, new modules. Commands were written in the provided 32-bit hex format and based on past command set patterns, as well as additional instruction set descriptions that were provided.

## CodeDocs, Source Code

Due to the restrictions of the course (ECE:3350), the project can be discussed, but code, files nor schematics of the implementing structure are not allowed to be shared. Thus, both code documents and source code are unable to be provided in this public repository. Also, due to the professor having written the templates specifically for this project, the Verilog structure in each file is not allowed to be discussed past that it follows formal Verilog module structuring.