# Embedded Systems Lab 4 Overview

[Home](https://github.com/Molly-M-Laugh/Molly-M-Laugh/wiki)

## Problem Statement

This project is an introduction to how pulse width modulation (PWM) and duty cycles (DC), interrupts, and multi-character LCD displays function. With materials provided in a REXQualis Starter Kit for R3 Project, create a program for the Arduino UNO that, with a 16 MGhz frequency, causes a fan to change in speed with the rotation of a rotary pulse generator (RPG) when the system is in an on state. On and off states are toggled by a push button input. The LCD should either display the DC value and the current state being on, or a DC of 0 and the current state being off. The DC values should change by 1% except for the on state when the DC would become 0% or 100% (0.5% change rather here).

## Developer Documentation

This program requires the Arduino UNO, the provided USB cable to download and power the program, the kit (RC1602A) shift register, kit push button, LCD display, RPG, a provided min-fan, 0.1 uF capacitors, and 100/10 kOhm resistors and the program itself. Within the program, port slots were assigned to LCD display, RS and LCD enable for outputs to the LCD display and two port slots was an input from the push button and an input from the RPG. 17 registers were used to keep track of constants and states (division values for LCD numerical characters, underlying DC value, current time passed, lookup table position etc.). After initalizations which include timer values for the 16MHz frequency, the program consists to a main loop that continuously loop while interrupts monitors the input port sections for a software-analyzed notch shift of the RPG and the hardware-debounced button change. On the completion of a full input change, the appropriate subroutine is called to determine the new value for the fan/displayed and/or mode to change. Then an output subroutine is called to push the values to the display with subroutine branches for LCD numerical value calculations, before returning from the subroutine sequences to the main loop.

## CodeDocs, Source Code

Due to the restrictions of the course (ENGR:3360), the project can be discussed, but code nor schematics are not allowed to be shared. Thus, both code documents and source code are unable to be provided in this public repository.

## User Documentation

Once the Arduino UNO has been connected to a power source (which can be via the USB jack), and the kit (RC1602A) shift register, LCD display, push button, RPG, a provided mini-fan, 0.1 uF capacitors, and 100/10 kOhm resistors have been set up for the program, download the program to the Arduino UNO. Then, program allows for the push button to toggle between on/off states for the fan to allow for changing the fan speed via the RPG or not. The LCD displays these DC changes in spans of 1% (except for 0.5% and 99.5% rather than 0% and 100%) when on, or 0% when off, alongside the current on or off state.