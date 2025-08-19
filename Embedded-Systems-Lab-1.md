# Embedded Systems Lab 1 Overview

[Home](https://github.com/Molly-M-Laugh/Molly-M-Laugh/wiki)

## Problem Statement

This project is an introduction to how labs for this class and coding with assembly language will function. With materials provided in a REXQualis Starter Kit for R3 Project, create a program for the Arduino UNO that, with a 16 GGhz frequency, causes an LED to be on for a given amount of time, and be off for the same amount of time, while only using nop and rjmp statements to control the delays.

## Developer Documentation

This program only requires the Arduino UNO, the provided USB cable to download and power the program, and the program itself. Within the program, main program calls a delay routine in between setting of the LED port's state. The delay routine has a flash memory register loaded with a value, before a subsection decrements, waits for a time of nop operations, and jumping back to the subsection start until the register reaches zero. At zero being reached, the program will jump back to the main program.

## CodeDocs, Source Code

Due to the restrictions of the course (ENGR:3360), the project can be discussed, but code nor schematics are not allowed to be shared. Thus, both code documents and source code are unable to be provided in this public repository.

## User Documentation

Once the Arduino UNO has been connected to a power source (which can be via the USB jack), download the program to the Arduino UNO. Once it has been downloaded, then the designated LED on the Arduino UNO should immediately start to "blink", or be on and off, for the assigned amount of time, until a new program has been downloaded or the Arduino UNO is disconnected from power.