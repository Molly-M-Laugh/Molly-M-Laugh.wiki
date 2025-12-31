# Bioinformatics HW 4 Overview

[Home](https://github.com/Molly-M-Laugh/Molly-M-Laugh/wiki)

## Problem Statement

Continue work from [HW2](https://github.com/Molly-M-Laugh/Molly-M-Laugh/wiki/Bioinformatics,-HW2) and [HW3](https://github.com/Molly-M-Laugh/Molly-M-Laugh/wiki/Bioinformatics,-HW3) to finish implementing the Needleman-Wunsch dynamic alignment matching algorithm, but with the gap penalty. To do this, fill out the template code for checking if a gap score from either the left or above cell, or a diagonal match or mismatch score, would result in the highest cell value, and mark the direction for the cell in a D, or direction, matrix. Then, using the B matrix from HW3, this D matrix, and a gap score, fill in the A matrix with the final score solutions.

As an example, let us use 1010 and 10110, with a larger score being more optimal. Thus, let the match score be 2, mismatch score be -1 and gap score be -2. Then, the B matrix as described in HW3 would be:
|   |   | 1  | 0  | 1  | 0  |
| - | - | -  | -  | -  | -  |
| 1 |   | 2  | -1 | 2  | -1 |
| 0 |   | -1 | 2  | -1 | 2  |
| 1 |   | 2  | -1 | 2  | -1 |
| 1 |   | 2  | -1 | 2  | -1 |
| 0 |   | -1 | 2  | -1 | 2  |

Then, the D matrix, initialized so that the first row is only left facing gap scores and the first column as only upward facing gap scores, would be (with ties being broken by priority order of upper (U), diagonal (d), lower (L)):
|   |   |   | 1 | 0 | 1 | 0 |
| - | - |   | - | - | - | - |
|   |   | 0 | L | L | L | L |
| 1 |   | U | d | L | L | L |
| 0 |   | U | U | d | L | L |
| 1 |   | U | d | U | d | L |
| 1 |   | U | d | U | d | d |
| 0 |   | U | U | d | U | d |

And a final A matrix of: 

|   |   |     | 1  | 0  | 1  | 0  |
| - | - |     | -  | -  | -  | -  |
|   |   | 0   | -2 | -4 | -6 | -8 |
| 1 |   | -2  | 2  | 0  | -2 | -2 |
| 0 |   | -4  | 0  | 4  | 2  | 0  |
| 1 |   | -6  | -2 | 2  | 6  | 4  |
| 1 |   | -8  | -4 | 0  | 4  | 5  |
| 0 |   | -10 | -6 | -2 | 2  | 6  |

As, for example in matching the first characters, a match (d) score of 2 beats the gap score of -4 from U or L, while a gap score of 0 for matching either first and other second character beats the other gap score (-6) and the mismatch score (-3). Following this pattern of filling out the table going right and downwards, gives a final optimal alignment of (with | marking matches, - marking gaps): |||-|.

## Developer and User Documentation

Due to restrictions on providing the final code, the user and developer documentation was combined. The files were implemented via Pycharm, creating a new project, and renaming main.py to the associated .py file before copying over the starting template code as directed by the course. To use the file, simply press the Run arrow, and a pre-determined test sequence for associated string and list methods will run and print results to the terminal.

## CodeDocs, Source Code

Due to the restrictions of the course (BME:2210), the project can be discussed, but code is not allowed to be shared. Thus, both code and the direct code instructions are unable to be provided in this public repository.