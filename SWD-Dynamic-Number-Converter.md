# Intro to Software Design Dynamic Number Converter Overview

[Home](https://github.com/Molly-M-Laugh/Molly-M-Laugh/wiki)

## Problem Statement

Create a program that launches a window in which numbers 1-3999 in Arabic form can be typed and displayed in one area and in Roman numeral form in another area. Typing in one field should update the other in real-time, and a lookup table can't be used for conversion.

For reference on how conversion between Arabic numerals (AN) and Roman numerals (RN), an additional chart and explanation separate from the original prompt is provided below:

| AN   | RN  |
| :-:  | :-: |
| 1    | I   |
| 5    | V   |
| 10   | X   |
| 50   | L   |
| 100  | C   |
| 500  | D   |
| 1000 | M   |

To form remaining numbers, RN are stacked in the same manor as AN, with lesser digits to the right of larger digits, with the exception of the equivalent of a _4_ or _9_ digit, at which case one instance of a lesser digit, representing that digit's 1, is to the left of upcoming digit. So for example, _1_, _2_, and _3_ would be represented as _I_, _II_, _III_, in the stacking pattern, while _4_ would be represented as _IV_, where _5_ is represented by _V_. This pattern continues for _6_ - _10_ and onward, with these respective next digits being: _VI_, _VII_, _VIII_, _IX_ and _X_.

## Developer and User Documentation

Due to restrictions on sharing project contents publicly, the developer and user documentation has been combined. This program contains two files: one in which the window interior is laid out and the conversion paradigm is set, and the other file is a test file that sets and launches the window. Alternative window sizing can be used from what was done with the test file for the used JFrame package (which should also be accessible alongside the base window setup/conversion), but a minimum size was recommended based on implementation. Either way, to use the program, an object instance of the window setup/conversion file must be declared.

For the extent of edge cases run in live-testing, conversion or a message of invalid does appear correctly, but only after enter is pressed as real-time updating was only halfway implemented by time of submission. 

## CodeDocs, Source Code

Due to the restrictions of the course (ECE:3330), the project can be discussed, but code, files nor schematics of the implementing structure should be shared. Thus, both code-related documents and source code are unable to be provided in this public repository. 