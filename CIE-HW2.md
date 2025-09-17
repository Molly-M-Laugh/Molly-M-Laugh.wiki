# CIE HW2 Overview

[Home](https://github.com/Molly-M-Laugh/Molly-M-Laugh/wiki)

## Problem Statement

Create a Fraction class with 2 integer (int) attributes, _numerator_ and _denominator_. This should also have the methods: **setFraction**, which evaluates as a "setter" method, for valid input and sets the numerator and denominator variables to either the input passed in, the denominator to a nonzero number if division by 0 occurs, or placement of any final - signs being in the numerator; **getNumerator** and **getDenominator**, which retrieve or act as "getter" methods, for the _numerator_ and _denominator_ values respectively; **toFloat**, which returns the fraction as a float(decimal form); **print**, which prints the Fraction in fractional (/) form; and **add** and **subtract**, which take in another Fraction object and adds or subtracts it respectively to/from the current Fraction. The Fraction class should have a private constructor that initializes the numerator and denominator. For extra credit, three additional methods can be added: **multiplication** and **division**, which take in another Fraction object and multiplies or divides it with/from the current Fraction; and **simplification**, which checks and changes the numerator and denominator to be in the most simplified form.

Additionally, it is required to test the class. Make sure to create several Fraction objects with different values, including edge cases of the overall number being equal or less than 0. These tests should be done via unit tests strings printed, with both expected and actual values, to the user of the main file that contains both the class and main program.

## Developer Documentation and User Documentation

Due to this homework not having a further level of abstraction via a separate class file, in addition to the restrictions in publishing the homework assignment, the user documentation has been combined with the developer documentation for this file. 

The Fraction class declaration and implementation, and main function are implemented in main.cpp and use the std namespace. The declaration has all methods and the constructor listed as public, while the two int variables, _numerator_ and _denominator_, are declared private. All required methods with associated inputs, as described in the problem statement, are implemented, with the additions of the optional **multiply** and **divide** methods, and the following methods were declared const, as they should not lead to changes in any underlying variables: **getNumerator**, ** getDenominator**, **toFloat**, and **print**.

The Fraction constructor takes in no arguements and sets both the **numerator** and **denominator** to one. The methods or "getters" **getNumerator** and **getDenominator**, returns the respective _numerator_ or _denominator_ value of the fraction. **toFloat** takes care to avoid integer division and returns a double, while **print** prints the number in fractional form without simplifications. 

Meanwhile, the Fraction can be changed in a few ways. **setFraction** takes in two int values for setting both sides of the fraction, and makes a series of checks for if the _denominator_ would become positive or negative, if it would be equal to 0, or if some error occurred with the passed in int values. The methods **add** and **subtract** both take in a Fraction object, make checks for if the _denominator_ values of the present and passed in Fractions are the same, and performs fraction addition or subtraction on the present Fraction accordingly. As additional methods, **multiply** and **divide** both take in a Fraction object as well. However, **multiply** makes no checks during performing fractional multiplication on the present Fraction, while **divide** makes checks post-fractional division on the present fraction such that the _denominator_ isn't set to 0 or a negative value.

Lastly, within the main function, a series of string tests were done for each method of the Fraction class, with multiple being done for all but toFloat, as all other cases had a series of internal test cases, numerical bounds, or uses to aid in running the string tests. For example, **setFraction** and **divide** were always check in a no-issues case, a _denominator_ becoming 0 case, the _denominator_ being only negative case, and both variables of the Fraction being negative case. 

## CodeDocs, Source Code

Due to the restrictions of the course (ENGR:2730), code is allowed to be uploaded to GitHub, but must be a private repository. Thus, both code documents and source code are unable to be provided in this public repository.