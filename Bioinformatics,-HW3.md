# Bioinformatics HW 3 Overview

[Home](https://github.com/Molly-M-Laugh/Molly-M-Laugh/wiki)

## Problem Statement

Building on the empty m x n 2D matrix created as part of [HW2](https://github.com/Molly-M-Laugh/Molly-M-Laugh/wiki/Bioinformatics,-HW2), create a method to fill in the B matrix of the Needleman-Wunsch dynamic sequence alignment algorithm. More detail to as how it would be used alongside other matrices is found in [HW4](https://github.com/Molly-M-Laugh/Molly-M-Laugh/wiki/Bioinformatics,-HW4).

As a separate example of the B matrix, let match = 2 and mismatch = 1. Then for sequences 1010 and 1011, the B matrix would look like:

|   |   | 1 | 0 | 1 | 0 |
| - | - | - | - | - | - |
| 1 |   | 2 | 1 | 2 | 1 |
| 0 |   | 1 | 2 | 1 | 2 |
| 1 |   | 2 | 1 | 2 | 1 |
| 1 |   | 2 | 1 | 2 | 1 |

## Developer and User Documentation

Due to restrictions on providing the final code, the user and developer documentation was combined. The files were implemented via Pycharm, creating a new project, and renaming main.py to the associated .py file before copying over the starting template code as directed by the course. To use the file, simply press the Run arrow, and a pre-determined test sequence for associated string and list methods will run and print results to the terminal.

## CodeDocs, Source Code

Due to the restrictions of the course (BME:2210), the project can be discussed, but code is not allowed to be shared. Thus, both code and the direct code instructions are unable to be provided in this public repository.