# CIE HW3 Overview

[Home](https://github.com/Molly-M-Laugh/Molly-M-Laugh/wiki)

## Problem Statement

This assignment is to be done across two weeks, with three required sections and one optional, all to create a simplified version of the online game Mathler. As background, this game is like Wordle, but guessing equations of five characters rather than five-letter words, over six guesses. The only characters normally are 0-9, +, -, *, and /, with guesses inputted on a press of enter. An entered guess would show characters in the correct spot as green, characters in the incorrect spot as yellow, and gray characters as completely incorrect to the equation. They also have some other rules, such as a character can appear multiple times, division and multiplication occur before addition and subtraction, and that commutative answers are acceptable and are auto-corrected for their proper order.

The first section of the class implementation consists of creating a Mathler class using .h and .cpp files separate from main.cpp. The Mathler class should include and have documentation for a private string _secretEquation_ (which is a five character string that the user's tries to guess), getter and setter methods for _secretEquation_, a constructor that calls the _secretEquation_ setter, and a method **printEquation**. Two helper functions should also be in these files, with **isValidEquation** and **evaluateEquation** both taking in a string and returning a boolean or int evaluation accordingly. Main.cpp should include tests for all these methods and the constructor.

Next, the second section of the class implementation should see that the Mathler class has an additional function of **generateRandomEquation**, which returns a randomly generated int value. Add documentation and tests for this function as well.

Following up, the third section of the class implementation should contain and document two new variables and three new methods in the Mathler class, and one outside variable. These class variables should be a private int _guessNum_ to track the number of guesses made so far, and a vector<string> _guess_ to track the past equation guesses made. Outside the class should be const int _MAX\_GUESS\_NUM_ = 6. For methods inside the class, there should be: a getter method for _guessNum_; a **makeGuess** method that, if the equation is valid, makes changes to _guess_ and _guessNum_ on an incorrect equation, or there will be a statement if run out of guesses or got match; and **printFeedback** of all past guesses. 

Within Main.cpp, edge cases should be tested for these three new methods. Specifically, **printFeedback** should be additionally be tested after all other tests, in which a list of instructions for playing game should be printed to the user, a Mathler object should be instantiated, and a while loop should run so that the user can guess up to 6 times. A user in this time should be able to make guesses, see the number of guesses made, and have printed to them each guess made overall after a guess is declared. This loop should  end if the user gets the correct equation, or they ran out of guesses. Both options should have feedback at the end if they won or lost the game.

Finally, there are some optional implementations to the Mathler class if so desired. They include: a private vector<string> _feedback_, to track correctness of the last made guess; modifying _makeGuess_ so that users are told what positions matched, mismatched, or are wrong; modifying _printGuess_ so the feedback vector is printed after the previous guesses made are; boolean arrays _availableDigit_[10] and _availableOperation_[3] to track the available characters; modifying original constructor so that all entries of _availableDigit_ and _availableOperation_ are true; modifying _makeGuess_ again,  to change _availableDigit_ and _availableOperation_ to false if an invalid character is guessed; a method _printAvailableDigitsAndOperations_ of _availableDigit_ and _availableOperation_ items still left to guess; and within the game's while loop, call _printAvailableDigitsAndOperations_ after each guess.

## Developer Documentation

For specifics of the class, the variable outside the class is the int _MAX\_GUESS\_NUM_, which tracks the number of guesses allowed to the user, and is where 6 is currently stored and should match any **getGuessNum** check for the end of the game. 

-Will add shortly

## CodeDocs, Source Code

Due to the restrictions of the course (ENGR:2730), code is allowed to be uploaded to GitHub, but must be a private repository. Thus, both code documents and source code are unable to be provided in this public repository.

## User Documentation

The Mathler class represents a simplified version of the game, Mathler, that contains the methods and variables needed to run the game in another class or main.cpp. This version of Mathler gives the user 6 tries to guess the equation, which should be a string of five characters (with no spaces) containing only 0-9, +, -, and * that form a valid equation. This means a number must begin and end the string, though 00-09 are not valid random generations in this implementation. After each guess, previous guesses will appear, along with a ! if the character was in the correct spot, @ if the character is in the incorrect spot, and . if the character is incorrect/doesn't appear in the equation.

To implement the Mathler class, main.cpp should have #include "Mathler.h" and the program folder should contain both Mathler.h and .cpp files. Namespace std is used. The .h file contains the declarations, while the .cpp file contains the Mathler class implementation. To start a game, declare a Mathler object and either continue (as a random equation is automatically generated on object creation), or call **setSecretEqu** with a valid equation string that someone has to input. Then have a while loop that checks for the Mathler object has reached the max numbers of guesses and the equation hasn't been found. This should consist of **getGuessNum** being checked for while it is not 6, with guesses counting from 0, and **getSecretEqu** being compared to an input string. The while loop should have a call of cin to receive user input, with afterward **makeGuess** 

If additional features of the Mathler file is desired to be accessed, Mathler has three helper methods and one constant helper variable, while the Mathler class has a constructor, eight public methods, and five private variables. The constant helper method, _MAX\_GUESS\_NUM_, defines the maximum amount of guesses for a Mathler object and will not allow more guesses once this value is reached. The helper methods act as follows: **isValidEquation** takes in a string pointer, checks for only valid characters, is of valid length, and has a operator not as the first or last character, and returns a bool based on the string passing all checks or not; **evaluateEquation** takes in a string pointer, checks the equation is valid, and if so, it does the operation, and then some int value is returned; and **digitCount** takes in an int pointer and calculates its number of digits that is returned as an int.



- Will continue shortly