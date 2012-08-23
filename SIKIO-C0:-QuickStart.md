# SIKIO C0: QuickStart
## This circuit confirms that you have the Android SDK, IOIO library, and everything else you need properly set up to do the rest of the circuits in the SIKIO.  If all is working correctly, this will blink the onboard LED on the IOIO board.

## Code Walkthrough

All of our sketches in the SIKIO consist of two main tabs. One tab, which we'll call our 'Main' tab, contains our setup() and draw() functions, and code that affects the Processing-in-Android aspects of each circuit (what appears on your phone screen).  The other tab, called 'IOIOThread', will deal with all the functions that affect the IOIO board - connecting to the board, opening hardware pins, and Digital and Analog I/O.

 