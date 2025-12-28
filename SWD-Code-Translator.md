# Intro to Software Design Code Translator Overview

[Home](https://github.com/Molly-M-Laugh/Molly-M-Laugh/wiki)

## Problem Statement

Create a project that is a multithreaded server that allows networking between two windows. Each window should represent a user, with one field for inputting a code, in this case, a Morse code message, that is sent on pressing _Enter_, and the other for displaying received decoded messages. Input and output fields should follow the type specified and Morse code characters and words will be distinguished by the specified whitespace pattern. 

For those unfamiliar with Morse code, it encodes the 26 letters of the English alphabet and 10 numerical characters as:

| Character | Code | Character | Code | Character | Code  |
| :-------: | ---- | :-------: | ---- | :-------: | ----- |
| A         | .-   | N         | -.   | 1         | .---- |
| B         | -... | O         | ---  | 2         | ..--- |
| C         | -.-. | P         | .--. | 3         | ...-- |
| D         | -..  | Q         | --.- | 4         | ....- |
| E         | .    | R         | .-.  | 5         | ..... |
| F         | ..-. | S         | ...  | 6         | -.... |
| G         | --.  | T         | -    | 7         | --... |
| H         | .... | U         | ..-  | 8         | ---.. |
| I         | ..   | V         | ...- | 9         | ----. |
| J         | .--- | W         | .--  | 0         | ----- |
| K         | -.-  | X         | -..- |           |       |
| L         | .-.. | Y         | -.-- |           |       |
| M         | --   | Z         | --.. |           |       |

## Developer and User Documentation

Due to restrictions on sharing project contents publicly, the developer and user documentation has been combined. The java part of the project is split up into six files: One acts as the server control, one acts as the user controls, two are test files for either the server or the user, and the other two aid in parts of the project prompt. 

To use the project, all java files (minus the two test files) need to be together, the library of JFrame needs to be accessible, and the server file must run to launch its window before doing the same for any number of user windows. In the scope of implementation, the server receives all messages and can send messages to all users, as the paired auto-linking was only partially implemented. Otherwise, the combination of files for the server, user, and helper classes make it so messages are sent properly by users, and are properly decoded (or indicated as invalid syntax) for each user.

## CodeDocs, Source Code

Due to the restrictions of the course (ECE:3330), the project can be discussed, but code, files nor schematics of the implementing structure should be shared. Thus, both code-related documents and source code are unable to be provided in this public repository. 