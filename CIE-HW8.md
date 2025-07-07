# CIE HW8 Overview

[Home](https://github.com/Molly-M-Laugh/Molly-M-Laugh/wiki)

## Problem Statement

Create two classes, Node and MyList, and test all their methods within the main function. The Node class should have only three private variables, an int _value_, a Node* _next_, and a Node* _previous_. The Node constructor should take in all three inputs with a default for all. Each variable should have a getter and setter method, and the **print** method should print the _value_ stored in this Node. 

The MyList class should have only one private variable, an int _current_, which acts like the background pointer to a list entry. The MyList constructor should take in NO INPUTS and initialize _current_ to nullptr. MyList should have five methods and a destructor. The methods **printAscending** and **printDescending** print values either in ascending or descending order accordingly, or a statement that the list is empty should be printed. The method **insert** should accept an int _Value_ and insert this number into the list in ascending order. Meanwhile the method **remove** should accept an int _Value_ that removes the number from the list if it exists and print delete or print if the list was empty and/or the action was invalid. For both these methods, make sure to USE and CHECK for the new command to create a new node, and DON'T have _current_ move to the start of the list and then move it to the spot to insert into or to delete from. The last method, **clear** should take in no arguments, delete all nodes from the list, and print the value of each Node that was deleted. The destructor should do the same action as the **clear** method.

## Developer Documentation

The Node and MyList classes were created in separate .cpp and .h files from the main.cpp file. The declarations of all variables and methods stated in the problem statement are in the .h files and the .cpp files have the implementation, with all files containing using namespace std. However, my MyList implementation also consisted of an added method of **setCurrent** which accepts one int _Value_ and moves the _current_ variable to the first instance of the number in the list, purely for testing list order based on the position of _current_.

The Node class .h file has all methods and constructors declared public and all variables declared private. Additional specifics include that the constructor has _previous_ and _next_ default to nullptr and value default to 0. The print and getter methods and the value passed in for the _value_'s setter are also declared const.

The Node class .cpp file contains the implementation of the constructor and methods. There is only one constructor method, with the variables assigned directly to what is passed in. The associated variables are assigned directly to whatever value is passed to their setter method, and are returned exactly as assigned in their getter methods. The print statement prints a combination of a string and a call to _value_'s getter method.

Next, the MyList class .h file has all methods, constructors, and destructors declared public and the one variable declared private. Further specifics include that unlike the Node class, the one getter method is not declared const, as stated before, an additional method **setCurrent** was added for the purpose of simplified testing, and there is only one constructor and destructor declared, both with no arguments.

The MyList class .cpp file contains the implementation of the constructor, destructor, and methods. There is only one constructor method, with _current_ set to nullptr. The getter method returns the value of _current_. 

- Further method specifics will be added shortly.

Lastly, the main.cpp file consists of printed string tests for the Node and then MyList methods, constructors, and destructors. Node methods were tested once, and the constructor was tested for no inputs and all inputs used. The MyList constructor was tested once, and as the doubly-linked lists were built to test both the **clear** method and destructor, **printAscending** and **printDescending** were called repeatedly. String statements stating the expected outcome and the actual outcome were used for debegging and showing proper function.

## CodeDocs, Source Code

Due to the restrictions of the course (ENGR:2730), code is allowed to be uploaded to GitHub, but must be a private repository. Thus, both code documents and source code are unable to be provided in this public repository.

## User Documentation

- This section will be added shortly