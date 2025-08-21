# Embedded Systems Lab 2 Overview

[Home](https://github.com/Molly-M-Laugh/Molly-M-Laugh/wiki)

## Problem Statement

This project is an introduction to how assembly landguages if/else-like statements of equalities and branch statements work. With materials provided in a REXQualis Starter Kit for R3 Project, create a program for the Arduino UNO with a partner that, with the kit's push button and seven-digit LED display, allows the user to use the push button and cycle through hexadecimal digits. The button should have two modes, increment and decrement (signed by the LED display dot being unlit or lit), which is switched between when the button is pressed for 1-2 seconds. The present increment/decrement state will move to the next hexadecimal digit when the button is pressed for less than 1 second, and the setup will reset to zero in increment mode if the button is pressed for more than 2 seconds. The hexadecimal digits should wrap around from 15 (F) to 0 and 0 to 15 (F).

## Developer Documentation

This program requires the Arduino UNO, the provided USB cable to download and power the program, the kit (Sn74HC595) shift register, kit push button, 7-segment digit display, 0.1 uF capacitors, and 560/100/10 kOhm resistors and the program itself. Within the program, port slots were assigned to SRCLK, RCLK, and SER for outputs to the seven-digit display and one port slot was an input from the push button. Eight registers were used to keep track of constants and states (increment/decrement mode, underlying hexadecimal value, current time passed, etc.). After initalizations, the program consists to a main loop that calls for a query of the input port for the hardware-debounced button change. On a change, a subroutine is called to determine the new value to be displayed and/or mode to change, before calling an output subroutine to push the values to the display, and returning from both subroutines to the main loop.

## CodeDocs, Source Code

Due to the restrictions of the course (ENGR:3360), the project can be discussed, but code nor schematics are not allowed to be shared. Thus, both code documents and source code are unable to be provided in this public repository.

## User Documentation

Once the Arduino UNO has been connected to a power source (which can be via the USB jack), and the kit (Sn74HC595) shift register, 7-segment digit display, push button, 0.1 uF capacitors, and 560/100/10 kOhm resistors have been set up for the program, download the program to the Arduino UNO. Then, pressing the push button will: increment 0-15 or decrement 15-0 if pushed for less than 1 second; cause increment or decrement modes change if pressed for 1-2 seconds; or cause a reset to 0 in increment mode if pressed for more than 2 seconds. Due to the one display, digits displayed are 0-9, A, b, C, d, E, and F.