# Intro to Software Design Recursive Maze Overview

[Home](https://github.com/Molly-M-Laugh/Molly-M-Laugh/wiki)

## Problem Statement

Write a recursive method to navigate a 12x12 array of characters and a location, that in the end will return an edited maze with a solution path, or an unedited array if no such path can be found. One character represents an unpassable wall, another character represents paths yet to explore, a different character can optionally mark dead ends, and a final character will mark the current solution path. Movement is restricted to adjacent directions, the recursive method must be called as part of backtracking, and print the array after each method call to track the progress.

## Developer and User Documentation

Due to restrictions on sharing project contents publicly, the developer and user documentation has been combined. The code documents are split into a class file for the Maze, and a test file of Maze. The Maze file contains a 2D array to hold the character maze, with a setter, getter, and the recursive maze methods. To use the recursive maze method, the setter is used to assign the Maze class object a specific maze made up of at least valid characters for a path yet to explore, before the method is called with starting coordinates. As given in the problem statement, the current solution path will be marked with one character, and past failed paths are marked with another character. Each completed call prints to the screen, further calls of adjacent characters happen in a set order and only the first solution found according to this order is marked, as well the final call will return True or False. The test file demonstrates five examples.

## CodeDocs, Source Code

Due to the restrictions of the course (ECE:3330), the project can be discussed, but code, files nor schematics of the implementing structure should be shared. Thus, both code-related documents and source code are unable to be provided in this public repository. 