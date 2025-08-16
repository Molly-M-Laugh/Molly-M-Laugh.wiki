# CIE HW7 Overview

[Home](https://github.com/Molly-M-Laugh/Molly-M-Laugh/wiki)

## Problem Statement

Like in HW4, first fix the formatting of the provided simplified game template, this time to the game of Asteroids. Then add an UFO class derived from the entity class and make modifications to the asteroids class, with additional extra credit available for certain features or on outreach to the professor with suggested features. 

The UFO class should have the following: movement from one edge of the screen to the other side of the screen at a constant horizontal screen (you determine the method of choosing where on the edge); (following a license and size/type restrictions) sound when the UFO is on the screen; (following a license and size restrictions) a picture of your choosing of an UFO; an explosion if hit by the player's starship or a bullet fired from the starship (with a restart if hit by starship); and there only being one UFO at a time with a short interval in between appearances.

Meanwhile, the asteroid class should have the following changes: comment out the asteroid regeneration code (that has a new asteroid generated somewhere on the screen when destroyed); add a variable static int _count_ to track the number of asteroids present; add an increment to _count_ in the constructor for when an asteroid is created and create a destructor to decrement _count_ for when an asteroid is destroyed; and when all asteroids are destroyed, generate the maximum number again.

## Developer Documentation and User Documentation

This project largely served as a continued introduction to SFML structuring, as well as a test for having good coding practices. Description is also limited by the class being in main.cpp and privacy restrictions from the course. However, a general layout will be described of main.cpp. Additional assets used were contained in other folders of cmake_modules, fonts, images, and sounds.

As for the template, a base version of asteroids was used. For background, the user plays as a starship that can move up, down, left, or right, and shoot bullets on a button press. The player earns points by destroying randomly floating asteroids with bullets and not running into them themselves. In addition to asteroids, there are also other obstacles to avoid but that can be destroyed, such as a UFO that travels horizontally across the screen.

Under the include and name space sf statements of the main.cpp file, there are some global constants declared for variables that are not changed, but referred to multiple times. Afterward, there are declarations of classes Animation, Entity, asteroid (child of Entity), bullet (child of Entity), player (child of entity), UFO (child of entity), and Lives (child of entity), before declaration of main. As part of extra credit, this section of code and others following has been refactored to follow best coding practices (all available variables initialized and private with public setter and getter methods).

The class Animation acts as the tracker of an Entity's sprite and Animation, with constructors and methods to set and track the transition of animation frames. The class Entity acts a way to combine common functions of asteroid, bullet, player, UFO, and Lives, with tracking of Animation, update, score and draw for itself and its descendants with its constructor and methods. Entity, as extra credit, also tracks the current level and lives for each entity. Then, the classes asteroid, bullet, player, and UFO tracks the position and movement of the respective entities. UFO also tracks the level to aid its movement updates. As part of the extra credit life system, Lives was added to track when an Entity is active on the screen. Lastly before main, a helper function for checking if two Entity objects have collided is declared.

Now, in main, any overall variables, the SFML window, textures, sounds, fonts, text, sprites, and animations are declared first. 15 basic platforms of the game are then laid out, and the player's starship is initialized roughly in the middle of the screen. Next, a section allows for the game to update until the SFML window is closed. This update pattern includes obtaining keyboard inputs, moving (or removing) the player, asteroids, and any UFOs or bullets according to any motion changes and the current game state, drawing these changes alongside any needed text, and displaying the result to the user. In this section, as the last part of the extra credit, introduction and ending statements were added, alongside game continuation available if the user reaches the last level.

## CodeDocs, Source Code

Due to the restrictions of the course (ENGR:2730), code is allowed to be uploaded to GitHub, but must be a private repository. Thus, both code documents and source code are unable to be provided in this public repository.