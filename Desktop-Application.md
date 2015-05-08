**Creator**: SciFive (Web Science Group Five)

**Class**: ITWS 4500 Web Science Systems Development

**Instructor**: Professor Plotka

**File Name**: Desktop Application Wiki page

**Purpose**: This page describes the functionality and explains the coding structure created to implement the desktop application. 

**Last Modified**: 7 May 2014

The desktop application allows theatre managers to easily save seating configurations.
It provides "Behind the Scenes" functionality to enable the manager to effectively fill the seats in the house.

The manager can make a save a house plot which identifies the seating arrangement of the theater.

Multiple shows can be created, allowing the manager to specify important attributes such as the title, company, and show venue. In addition, the number and types of tickets which are available for each show can be configured.

After a show has been created, the Box Office can be "opened" and tickets can be reserved.

The house plot can be modified to reflect the tickets which are sold. 

Desktop Client
================
The desktop client is designed to be simple to use and integrated with the SQL database for reservations / show storage. It can be run in a browser without local file storage or in an nw.js executable.

NW.js allows for full node access and DOM control inside a native application, as such it is quite useful.

Compilation Instructions
===========================
Download NW.JS (check the repo for a zip as it is actively being developed) and simply drag the desktop/ folder into the nw.exe for a glimpse at what it should like.

For more specific instructions, nw.js provides details on how to compile based on what OS you are using.

We will include links to prepackaged executables upon hitting version 1.x.x and engaging in a professional release.

Usage
=======
This application will present you with a menu that can be used for house plot design and show transaction recording / ticket printing. Using node to exec, the application expects a print function (which you can configure) to exist. Currently we don't have a coverall for printers, as many theaters use different printers (whether it be thermal, digital, or not at all) however we allow you to call your own function with variable arguments using %notation to reference internal variables.

Box Office Management
==========================

The different menu items allow you to create and build a show from the ground up, starting with House Plot design and ending with show transaction management. This is a critical function in the boxoffice and is delegated through separate menu options.

Currently our data management is non-functional, however the primary parts of our application exist and are ready to for use.

As this is a real product intended for real use, improvements will be made to ensure a positive experience for both users and producers.