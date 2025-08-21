# Embedded Systems Lab 5 Overview

[Home](https://github.com/Molly-M-Laugh/Molly-M-Laugh/wiki)

## Problem Statement

This lab serves as an introduction to using C, analog-to-digital conversion (ADC) and digital-to-analog conversion (DAC). With materials provided in a REXQualis Starter Kit for R3 Project, create a program for the Arduino UNO with a partner that, with a MAX518 IC, a sub-circuit with resistors, and Arduino communication window, allows for the entering and recieving of values of three commands that provides a sampling of voltage. The communication system to use is RS232 with 9600 baud rate and 8N1 formatting. For the commands: 'G' and 'M,n,dt' should generate a ADC input voltage reading, with 'G' having one instantly, and 'M' having 'n' samples with 'dt' second delays; while 'S,c,v' generates a DAC 'v' approximation of MAX518 channel 'c'.

## Developer Documentation

This program requires the Arduino UNO, the provided USB cable to download and power the program, opening of the Arduino command window, the kit (MAX518) IC, kit push button, 0.1 uF capacitors, and 5/1 kOhm resistors and the program itself. Within the program, port slots were assigned to SDA and SCL for outputs to the MAX518 and a port slot was chosen as an input from the sub-circuit sampling line. After library declarations and a helper function for changing flags in order to receive ADC values, the main function contains variable declarations (for output message characters, holding input characters and conversions, BAUD initialization, etc.) before an input buffer routine that checks for communication errors and a proper command format. Then based on the result of validity, a command result or an invalid statement will be printed to the window and/or a DAC value will be set.

## CodeDocs, Source Code

Due to the restrictions of the course (ENGR:3360), the project can be discussed, but code nor schematics are not allowed to be shared. Thus, both code documents and source code are unable to be provided in this public repository. For this particular assignment, numerical requirements for n, dt, c, and v have also been removed.

## User Documentation

Once the Arduino UNO has been connected to a power source (which can be via the USB jack), Arduino command window opened, and the kit (MAX518) IC, 0.1 uF capacitors, and 5/1 kOhm resistors have been set up for the program, download the program to the Arduino UNO. Then, program allows for the user to enter proper syntax into the window to sample one (G) or more (M) ADC voltages from where a sampling line is, or to set (S) a DAC value at one of the MAX518 channels and receive window feedback on the ADC results. The window also displays some sort of indication of improper formatting if an invalid command/syntax is entered.