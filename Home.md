Interactive Walls: Dynamic Windows
==================================

![Project Image Cover](https://raw.githubusercontent.com/wiki/carsanwitt/dynamic_windows/images/cover.png)

by Carlos Sanchez Witt.
Master Semester Project, SINLAB/LDM, EPFL.

The aim of this project is to experiment with the concept of windows and how 
people act in their presence. By having dynamic windows that react to user 
presence, we can create a new type of interaction with architectural structures.
Furthermore, the binary status of walls and windows is no longer the status 
quo.

Video presentation visible on [Vimeo](https://vimeo.com/57203001) and [YouTube](https://youtu.be/nKyu3qlEj_Y).

## Wikimap

- [[Prototype - Behavior]]
- [[Prototype - Technical Description]]
- [[Development Journal]]

## Contents

- src: application code (1 sketch per subfolder)
- doc: extra documentation (images, pdfs, etc)

## Setup and Dependencies

- Virtual simulation requires Kinect for Xbox 360.

- Download and setup:
	- Processing 2.0x (http://processing.org/)
	- simple-openNI (https://code.google.com/p/simple-openni/)
	
- Run the Processing sketch.

Both 32 and 64-bit versions work for the virtual simulation. Physical prototypes
are only supported by 32-bit Processing and require using an older dll for the 
serial library as follows:
- copy: `rxtxSerial.dll`
- from: `processing-1.5.1\modes\java\libraries\serial\library\windows32`
- to: `processing-2.0xx\modes\java\libraries\serial\library\windows32`
  
First physical prototype works with an Arduino 2009.
Final prototype runs using Pololu's Mini Maestro USB Servo Controller and 
receives commands directly from Processing.

## Running Instructions

See README inside application code folder.
