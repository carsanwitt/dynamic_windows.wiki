Setup and Dependencies
----------------------

* Virtual simulation requires Kinect for Xbox 360.

* Download and setup:
	- Processing 2.0x (http://processing.org/)
	- simple-openNI (https://code.google.com/p/simple-openni/)
	
* Run the Processing sketch.

Both 32 and 64-bit versions work for the virtual simulation. Physical prototypes
are only supported by 32-bit Processing and require using an older dll for the 
serial library as follows:
* copy:
`rxtxSerial.dll`
* from:
`processing-1.5.1\modes\java\libraries\serial\library\windows32`
* to:
`processing-2.0xx\modes\java\libraries\serial\library\windows32`
  
First physical prototype works with an Arduino 2009.
Final prototype runs using Pololu's Mini Maestro USB Servo Controller and 
receives commands directly from Processing.