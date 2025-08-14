# CIE HW5 Overview

[Home](https://github.com/Molly-M-Laugh/Molly-M-Laugh/wiki)

## Problem Statement

This homework assignment builds on the work done in HW4. To this work, add: Sound when the Doodle sprite falls off the bottom of the screen; A way to keep score; Logic to end and restart the game; And 2 or more new and unique features. Take inspiration from the full game of Doodle Jump, or another game feature with permission from the professor. For fonts, see the website "1001 Free Fonts", be mindful of the licensing, and include attribution in your comments to the font creator and source.

## Developer Documentation and User Documentation

This project largely served as a simple introduction to SFML structuring, as well as a test for having good coding practices. Description is also limited by the class being in main.cpp and privacy restrictions from the course. However, a general layout will be described.

As for the template and background information on the game of Doodle Jump, see [CIE HW4](https://github.com/Molly-M-Laugh/Molly-M-Laugh/wiki/CIE-HW4). The additional features to sound, score tracking, and game end/restart include: introduction instructions, end of game top five scores and total high score, and a projectile being thrown alongside an animation (as a side note, I had a lot of fun with this last feature). To restate the structure of the program with the new additions, a new summary of the layout from HW4 will be described.

Under the include statements and namespace sf, a class called point is declared in main.cpp. point contains private variables _x_ and _y_ that represent an xy-coordinate system. Meanwhile, there are four public methods in point, **setX**, **setY**, **getX**, and **getY** to assign and retrieve the value of _x_ and _y_ respectively. 

In main, there is HW4 and new overall variables, textures, sprites, sound, font, text, and point initially declared alongside the SFML window declaration. 10 basic platforms of the game are then laid out, and the Doodle is initialized some height above the bottom of the screen. Then, a section allows for the game to update until the SFML window is closed. This update pattern includes obtaining keyboard inputs based on the current game state, moving the Doodle with any launched projectiles and platforms according to any allowed height or motion changes, deciding the appropriate game state and text, drawing these changes, and displaying the result to the user.

## CodeDocs, Source Code

Due to the restrictions of the course (ENGR:2730), code is allowed to be uploaded to GitHub, but must be a private repository. Thus, both code documents and source code are unable to be provided in this public repository.