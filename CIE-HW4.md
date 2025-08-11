# CIE HW4 Overview

[Home](https://github.com/Molly-M-Laugh/Molly-M-Laugh/wiki)

## Problem Statement

To a provided template for a structure called point in main.cpp that uses SFML graphics and namespace sf, first fix the indentation, close any missing brackets, and add comments describing what the class does. Then, change the structure to a class, make variables _x_ and _y_ private, add public getter and setter methods for these variables, and any other changes needed to confirm the class works properly as observed via previous analysis. An additional images and cmake_modules files have been provided.

## Developer Documentation and User Documentation

This project largely served as a simple introduction to SFML structuring, as well as a test for having good coding practices. Description is also limited by the class being in main.cpp and privacy restrictions from the course. However, a general layout will be described. 

As for the template, a base version of Doodle Jump is used. For background, the user plays as a green Doodle that jumps and falls on a cycle, and who the user can move left and right on the screen. To obtain more points, the user must get the Doodle higher, which is done by jumping off of platforms. If the Doodle falls to the bottom of the screen, the game ends. Separate from this assignment, the game also features: wrap around motion; sound effects; the ability to launch projectiles which can be used to defeat and remove monsters (which are about 1-3 the size of the Doodle and appear at various heights. These monsters end the game if the Doodle hits them from below or on their sides, or act as a platform if the Doodle hits them from above); different platform types (platform disappears after one jump off it, platforms move on screen when jump off one, etc.); bonuses (protection from monsters for some time, differing bonuses to jump height); and cosmetics to the Doodle or the background screen.

Under the include statements, class point acts as a global variable that simulates the (x,y) coordinate system, with _x_ and _y_ as private int variables, while **setX**, **setY**, **getX**, and **getY** assigns _x_, _y_ to a passed in int, and return _x_, _y_, respectively.

Then, main is declared, with any overall variables, the SFML window, textures, sprites, and instances of point being declared first. 10 basic platforms of the game are then laid out, and the Doodle is initialized some height above the bottom of the screen. Next, a section allows for the game to update until the SFML window is closed. This update pattern includes obtaining keyboard inputs, moving the Doodle and platforms according to any height or motion changes, drawing these changes, and displaying the result to the user.

## CodeDocs, Source Code

Due to the restrictions of the course (ENGR:2730), code is allowed to be uploaded to GitHub, but must be a private repository. Thus, both code documents and source code are unable to be provided in this public repository.