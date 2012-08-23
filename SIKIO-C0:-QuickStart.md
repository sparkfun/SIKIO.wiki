# SIKIO C0: QuickStart
## This circuit confirms that you have the Android SDK, IOIO library, and everything else you need properly set up to do the rest of the circuits in the SIKIO. If you've skipped the installation guide, go back now, and read it carefully before proceeding. 

If all is working correctly, this will blink the onboard LED on the IOIO board (no wiring required, though your IOIO board does need to be powered).

## Code Walkthrough

All of our sketches in the SIKIO consist of two main tabs. One tab, which we'll call our 'Main' tab, contains our setup() and draw() functions, and code that affects the Processing-in-Android aspects of each circuit (what appears on your phone screen).  The other tab, called 'IOIOThread', will deal with all the functions that affect the IOIO board - connecting to the board, opening hardware pins, and Digital and Analog I/O.

Before we get to writing code, we need to do some set up. 

First, import the IOIO library into your sketch.  You should see something like:

    //Import IOIO library - this is from the link in the install section of your SIKIO guide
    import ioio.lib.util.android.*;
    import ioio.lib.spi.*;
    import ioio.lib.util.*;
    import ioio.lib.impl.*;
    import ioio.lib.api.*;
    import ioio.lib.api.exception.*;

At the top of your sketch.

Next, go to the 'Android' menu, and select 'Sketch Permissions'.  You need to enable 'INTERNET' permissions for all of your IOIO sketches in order for the IOIO board to be able to communicate with your phone. Check the 'INTERNET' box and hit 'OK'. 

How we can start adding code.  *Note* - this guide does not include the complete code, only the most relevant parts for you to pay attention to.  The complete code can be found in the examples folder in the code section.

We need to set up a few things in our Main tab, below our import statements and above our setup function.

First off, we need to create an instance of our IOIO object, which will act as our way of communicating with the functions in the IOIO library.

`IOIO ioio = IOIOFactory.create(); //create a IOIO instance`

