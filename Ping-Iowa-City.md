# Ping Iowa City Overview

[Home](https://github.com/Molly-M-Laugh/Molly-M-Laugh/wiki)

## Problem Statement

As a 3-4 member group, come up and propose a project that is similar difficulty to 1-2 labs for approval before implementing. You can use your lab materials, as well as a cumulative budget (~$100 per group from the course fees), for parts.

## Developer and User Documentation

Due to restrictions in publishing the project, the user documentation has been combined with the developer documentation for this file. Also due to the publicity restrictions, not all details of the data processing and graphing methodologies are described to great detail past points seen as key by the author. My role in this project was the firmware of the of the Pi including the gathering of data and automation of the script.

This project consisted primarily of a Raspberry Pi configured for automating a Python virtual environment and associated script, a GPS module, a battery pack (to power the physical system), a Pi touch screen (to access Pi files directly), a Firebase Realtime Database, and Vercel website. The script would call the Pi's Linux command line in order to scan the nearby WiFi networks that are available, and for each network's one or more available channels, it would return the channel's statistics. This includes public or private, signal, quality, bit rate, etc. Additionally, it accesses the GPS module to obtain the current latitude and longitude when outside, and for public networks it will obtain the latency, download speed, and upload speed if not blocked. This data plus the current time will then be sent by a private key-secured connection to the Firebase Realtime database every minute (due to the GPS connectivity difficulties). To automate for better user experience, a service was setup on the pi so only one command rather than file navigation is needed to run the program upon start up.

The Vercel website will then read from Firebase, record in a PostgreSQL database, and display analytics according to the recorded location when in run mode. This is determined from five, pre-coded coordinate areas or by manually selecting that you are in that area. For each location, an overall score for it and its networks will be displayed based on the first detected highest-scoring channel for that network. Each of this site's networks will then be broken down according to the statistics of signal strength, channel competition, encryption type, latency, upload speed, and download speed. Given applications of the network you would want to use for purposes of remote work, casual use, etc. are also displayed. One other page displays the last recorded GPS location and another page explains the analyzed network statistics for what values are better. Lastly, a user can then access the website via their device such as a laptop or phone.

## CodeDocs, Source Code

Due to the restrictions of the course (ECE:5550), code can only be uploaded and discussed in detail if the group agrees. As this was not obtained before the course ended, the choice of no upload even for a private repo and only discussion detail such as what was covered in the public demonstration of ECE Modern Marvels may be discussed.