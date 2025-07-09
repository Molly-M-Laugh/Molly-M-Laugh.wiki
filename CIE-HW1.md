# CIE HW1 Overview

[Home](https://github.com/Molly-M-Laugh/Molly-M-Laugh/wiki)

## Problem Statement

Read in data from the txt file (which occur between the 2nd [ and the last ], and type is redacted for public display), from one of the five files. Each data is interpreted as a given reading per second. Compute the mean, standard deviation, maximum and minimum of the data, and graph to a sixth, svg-type file with the following specifications:
- X (time in seconds) and y (data) axises drawn along the bottom and left margin without crossing over into any margin, and labeled with min and max, and mean and sd graphed undernearth.
- Define variables for width and height and use them, with good plot if changed
- Define variables for each corner margin value, with displaying room if changed

There can be some margin hardcoded for a small left and bottom margin between the axises and edge of the image. Another txt file has been provided with fewer data points to test file-reading code.

## Developer and User Documentation

Due to this homework not having a further level of abstraction via a class, in addition to the restrictions in publishing the homework assignment, the user documentation has been combined with the developer documentation for this file. Also due to the publicity restrictions, not all details of the data processing and graphing methodologies are described to great detail past points seen as key by the author.

Namespace std was used, along with the iostream, fstream, string, vector, and cmath libraries. The method **ifstream fin** is used to gain access to the data file, with a check occurring for confirming the file opened correctly. To parse for the [, the method **getLine** is used along with stops for " ". A vector is then used to gather the datapoints until end of file or the last ], while summing and counting the data points seen. For best file practice, the file access is closed before moving to the data processing and graphing.

Then, average (aka mean), maximum, minimum, standard deviation and axis scales are found or calculated before opening an ofstream (and checking that it opened correctly). Setup file outputs include svg version, width, height, xmlns (http://www.w3.org/2000/svg), and R settings of: polyline, fill, stroke, stroke-width, and points; Before data scaled is iterated out to the graph file. Lastly, settings for the axises, maximum and minimum x and y values, standard deviation, axis labels, and the graph title are sent as file R outputs, with < and > starting and ending each of these output string sections. To close the process, <\svg> is sent to signify the end of file and the ofstream is closed.

## CodeDocs, Source Code

Due to the restrictions of the course (ENGR:2730), code is allowed to be uploaded to GitHub, but must be a private repository. Thus, both code documents and source code are unable to be provided in this public repository.