# SlamNav Overview

[Home](https://github.com/Molly-M-Laugh/Molly-M-Laugh/wiki)

## Problem Statement

As a 3 member group, come up, propose, and implement a project that should be as difficult as it would take a full 40 hr/week employee to do within a semester.

## Developer and User Documentation

Due to restrictions in publishing the project, the user documentation has been combined with the developer documentation for this file. Also due to the publicity restrictions, not all details of the data processing and graphing methodologies are described to great detail past points seen as key by the author. My role in this project, due to operating system differences for phones and computers I had access to (one member had access to Mac and Windows OS, another had Mac OS access), was project management, unit testing, co-lead on documentation, and partial testing on emulators or late semester physical testing. 

This project was a mobile app on iOS and Android phones for indoor navigation. This cross platform was achieved due to Kotlin Multiplatform using a gradle plugin (8.13.0) having iOS (Swift) and Android (Kotlin) separate logic with access to a set of shared logic (Kotlin), along with mutual access to a C++ Wrapper for open source libraries used. These libraries mainly included a library for SLAM (Simultaneous Localization and Mapping) in order to be able to scan an area and have the app build a mapping in real time, and a library for 2D navigation. This app was built to address the issue of when you're indoors in a new building and you're trying to find your way through a convention hall or to a classroom, 2D maps may not be accessible or accurate, and GPS may not be accurate.

Due to this project being a near-graduate level research project, our project was limited to being able to generate a scan of the space, saving and viewing this map in 2D and 3D, adding labels for key locations, and scanning the space in a selected map to localize (find your location) in the space. This project barely didn't get to implement a share system, and can only map for one floor among a few restrictions introduced via the SLAM library used. Scanning and localization use this library, and are done by slow, panorama style sweeps with the phone camera to obtain the best scans.

Additionally, we tested the shared and Android code and tracked the non-Android-environment-required code coverage via Kover, while our C++ Wrapper code coverage was measured via only Windows with OpenCppCoverage. We didn't implement test types other than unit tests due to an incoming gradle plugin migration (9.0.0) that would've occurred in June, a month after our project, that didn't affect anything other than Android emulation in testing. This migration was solved halfway through the project, but the final code was not provided in a timely manner to implement instrument, screenshot, and other test types versus other project deadlines and not breaking parts of our code or code coverage.

## CodeDocs, Source Code

Due to the restrictions of the course (ECE:5830), code can only be uploaded and discussed in detail if the group agrees. As this was not obtained before the course ended, the choice of no upload even for a private repo and only discussion detail such as what was covered in the public demonstration of ECE Modern Marvels may be discussed.