# CIE HW8 Overview

[Home](https://github.com/Molly-M-Laugh/Molly-M-Laugh/wiki)

## Problem Statement

Create two classes, Node and MyList, and test all their methods within the main function. The Node class should have only three private variables, an int _value_, a Node* _next_, and a Node* _previous_. The Node constructor should take in all three inputs with a default for all. Each variable should have a getter and setter method, and the **print** method should print the _value_ stored in this Node. 

The MyList class should have only one private variable, an int _current_, which acts like the background pointer to a list entry. The MyList constructor should take in NO INPUTS and initialize _current_ to nullptr. MyList should have five methods and a destructor. The methods **printAscending** and **printDescending** print values either in ascending or descending order accordingly, or a statement that the list is empty should be printed. The method **insert** should accept an int _Value_ and insert this number into the list in ascending order. Meanwhile the method **remove** should accept an int _Value_ that removes the number from the list if it exists and print delete or print if the list was empty and/or the action was invalid. For both these methods, make sure to USE and CHECK for the new command to create a new node, and DON'T have _current_ move to the start of the list and then move it to the spot to insert into or to delete from. The last method, **clear** should take in no arguments, delete all nodes from the list, and print the value of each Node that was deleted. The destructor should do the same action as the **clear** method.

## Developer Documentation

The Node and MyList classes were created in separate .cpp and .h files from the main.cpp file. The declarations of all variables and methods stated in the problem statement are in the .h files and the .cpp files have the implementation, with all files containing using namespace std. However, my MyList implementation also consisted of an added method of **setCurrent** which accepts one int _Value_ and moves the _current_ variable to the first instance of the number in the list, purely for testing list order based on the position of _current_.

- More Node, MyList detail will be added shortly

The main.cpp file consists of printed string tests for the Node and then MyList methods, constructors, and destructors. Node methods were tested once, and the constructor was tested for no inputs and all inputs used. The MyList constructor was tested once, and as the doubly-linked lists were built to test both the **clear** method and destructor, **printAscending** and **printDescending** were called repeatedly. 

The first list build up consisted of adding 3, 1, 5, 0, (then before each following inserts, move to 3) 2, 4, 6, 3, 2, 0, 4, and 6, while the second list build up consisted of adding 5, 3, 1, 0, (then before each following inserts, move to 1) 2, 4, and 6, the third list build up consisted of adding 1, 3, 5, 0, (then before each following inserts, move to 5) 2, 4, and 5. The list were then tested for the remove function, with the first list _current_ being set to 3 before each removal of -1, 7, 0, 6, 2, 1, 4, 5, and 3, the second list _current_ being set to 1 before each removal of 0, 4, 6, 2, and 1, and the third list _current_ being set to 5 before each removal of 6, 2, 0, 4, and 5. 

The final tests consisted of creating a list with multiple instances of the same value before calling **remove** and checking the list was empty. Another list of three elements was created before calling **clear** on it. Lastly, a different list of three elements was created, had delete called, and was declared successful if the destructor confirmation message was seen on this delete and after for the other lists previously created.

## CodeDocs, Source Code

Due to the restrictions of the course (ENGR:2730), code is allowed to be uploaded to GitHub, but must be a private repository. Thus, both code documents and source code are unable to be provided in this public repository.

## User Documentation

- This section will be added shortly