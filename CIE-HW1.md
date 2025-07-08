# CIE HW1 Overview

[Home](https://github.com/Molly-M-Laugh/Molly-M-Laugh/wiki)

## Problem Statement

Read in data from the txt file (which occur between the 2nd [ and the last ], and type is redacted for public display), from one of the five files. Each data is interpreted as a given reading per second. Compute the mean, standard deviation, maximum and minimum of the data, and graph to a sixth, svg-type file with the following specifications:
- X (time in seconds) and y (data) axises drawn along the bottom and left margin without crossing over into any margin, and labeled with min and max, and mean and sd graphed undernearth.
- Define variables for width and height and use them, with good plot if changed
- Define variables for each corner margin value, with displaying room if changed

There can be some margin hardcoded for a small left and bottom margin between the axises and edge of the image. Another txt file has been provided with fewer data points to test file-reading code.

## Developer Documentation

Namespace std was used, along with the iostream, fstream, string, vector, and cmath libraries. The method **ifstream fin** is used to gain access to the data file, with a check occurring for confirming the file opened corectly. To parse for the [, the method **getLine** is used along with stops for " ". 
- Will add more shortly

## CodeDocs, Source Code

Due to the restrictions of the course (ENGR:2730), code is allowed to be uploaded to GitHub, but must be a private repository. Thus, both code documents and source code are unable to be provided in this public repository.

## User Documentation

- Will add shortly