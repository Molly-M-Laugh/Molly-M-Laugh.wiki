# CIE HW8 Overview

[Home](https://github.com/Molly-M-Laugh/Molly-M-Laugh/wiki)

## Problem Statement

Create two classes, Node and MyList, and test all their methods within the main function. The Node class should have only three private variables, an int __value__, a Node* __next__, and a Node* __previous__. The Node constructor should take in all three inputs with a default for all. Each variable should have a getter and setter method, and the *print* method should print the __value__ stored in this Node. 

The MyList class should have only one private variable, an int __current__, which acts like the background pointer to a list entry. The MyList constructor should take in NO INPUTS and initialize __current__ to nullptr. MyList should have five methods and a destructor. The methods *printAscending* and *printDescending* print values either in ascending or descending order accordingly, or a statement that the list is empty should be printed. The method *insert* should accept an int __Value__ and insert this number into the list in ascending order. Meanwhile the method *remove* should accept an int __Value__ that removes the number from the list if it exists and print delete or print if the list was empty and/or the action was invalid. For both these methods, make sure to USE and CHECK for the new command to create a new node, and DON'T have __current__ move to the start of the list and then move it to the spot to insert into or to delete from. The last method, *clear* should take in no arguments, delete all nodes from the list, and print the value of each Node that was deleted. The destructor should do the same action as the *clear* method.

## Developer Documentation

- This section will be added shortly

## CodeDocs, Source Code

Due to the restrictions of the course (ENGR:2730), code is allowed to be uploaded to GitHub, but must be a private repository. Thus, both code documents and source code are unable to be provided in this public repository.

## User Documentation

- This section will be added shortly