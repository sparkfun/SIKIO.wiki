To proceed with the quickstart circuit you must successfully complete the [Software Installation Guide](https://github.com/sparkfun/SIKIO/wiki/Software-Installation).

The quickstart will go through the simplest example, the classic blink sketch. If all is working correctly, this example will blink the onboard LED on the IOIO board (no wiring required, though your IOIO board does need to be powered).

We will also explain the foundational knowledge you'll need for creating a sample Android application that interacts with electronics with the IOIO-OTG. The following projects will start introducing new hardware and Android concepts increasing in complexity as we go along.

## Circuit Diagram

You do not need to build a circuit, you will be using the on-board LED. If you want to look at the schematic for the IOIO-OTG, go [here](https://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/SIKIO/IOIO-OTG-v20-sch.pdf). 

## Code Walkthrough

All of our sketches in the SIKIO consist of two main tabs. One tab, which we'll call our 'Main' tab, contains our setup() and draw() functions, and code that affects the Processing-in-Android aspects of each circuit (what appears on your phone screen).  The other tab, called 'IOIO_Tab', will deal with all the functions that affect the IOIO board - connecting to the board, opening hardware pins, and Digital and Analog I/O.

Before we get to the meat of the code, we need to walk through some set up. *Note* These wiki guides may not include the complete code, only the most relevant parts for you to pay attention to.  The complete code can be found in the examples folder in the code section.

First, import the IOIO libraries into your sketch.  These allow you to interact with the IOIO hardware, in this case allowing you to interact with a digital pin attached to an onboard led.

You should see something like at the top of your sketch:

```java
import ioio.lib.spi.*;
import ioio.lib.api.*;
import ioio.lib.util.*;
import ioio.lib.util.android.*;
import ioio.lib.android.bluetooth.*;
import ioio.lib.impl.*;
import sikio.*;
import ioio.lib.android.accessory.*;
import ioio.lib.api.exception.*;
```

Before any functions, we set up any global variables needed for the experiment, in this case, just one to hold the status of the LED:

```java
    boolean lightOn = false;
```

While this global variable is declared in our main tab, it can also be used by our 'IOIO_Tab'. This is convenient as it allows the code that controls the screen and the code that controls the hardware to interact through the setting of these global variables as we will see. 

In our `setup()` method, we need to instantiate and start our SikioManager. Without this, we cant use the `ioioSetup()` and `ioioLoop()` methods (found in the IOIO_Tab) to interact with hardware. We will explore these later.

```java
  // This creates and manages our IOIO object which allows us to interact with the IOIO hardware.
  new SikioManager(this).start();
```

We setup our drawing options so that we disable shape outlines and can place rectangles by their center coordinates. A lot more info about these functions and many other Processing drawing options can be found on their [reference page](http://processing.org/reference/). We also draw a red background.

```java
  noStroke(); // Disables the outline around shapes
  rectMode(CENTER); // Place rectangles by their center coordinates, (the default is the TL corner)
  
  background(255,0,0); // background will be red, format:(R,G,B) 0-255
```

*****
Finally, in our `draw()` loop, we change the color of a rectangle, based on whether the onboard LED is on or off:

```java
void draw() 
{
  //If LED is ON, draw a white rectangle.
  if (lightOn == true) 
  {
    fill(255); // Changes the fill color of future shapes we draw to white
  }
  //If LED is OFF, draw a black rectangle.
  else if (lightOn == false) 
  { 
    fill(0); // Changes the fill color of future shapes we draw to black
  }
  
  rect(width/2, height/2, 100, 100); // Draw a 100x100 pixel rectangle in the center of the screen
}
```

## The IOIO Tab

In order for us to draw stuff to the screen AND communicate with our IOIO board, we need to utilize the functions `ioioSetup()` and `ioioLoop` which allow us to interact with a IOIO object that was created by our SikioManager in our previous `setup()` function.  Think of this extra setup and loop as a separate, but related, process to our main sketch.

We put our IOIO related code in a different tab (IOIO_Tab) from our main sketch as it helps the clarity and readability of the code.  You can create a new tab by clicking on the arrow icon at the top right of the sketch window in Processing.

For our IOIO related code, we first declare a necessary global variable that gives us the ability to output a high or low voltage to a particular pin. In this case, the pin that's attached to the onboard led.

```java
DigitalOutput led;  // DigitalOutput type for the onboard led
```

Keep in mind, the global variables (and their use) will change in our various examples based on the needs of the hardware we are interacting with. We will need to call on different capabilities of the IOIO board (digital i/o, analog i/o, pwm, etc.), but the basic structure is the same.

Now, we dive into our `ioioSetup()' function. It runs once at the beginning of the program and in this case is used to tell the IOIO that we are going to use the onboard led pin, `IOIO.LED_PIN`, and configure it as a digital output.

```java
void ioioSetup(IOIO ioio) throws ConnectionLostException
{
  // We select the pin we want to use for the LED and ready that pin for use.
  led = ioio.openDigitalOutput(IOIO.LED_PIN);
}
```


Our thread starts with our class declaration and public variables:

```java
    class IOIOThread extends Thread {

      boolean running;  //is our thread running?
      String id; //in case we want to name our thread
      int wait; //how often our thread should run
      DigitalOutput led;  //DigitalOutput type for the onboard led
```

Next, we have our constructor:

```java
    //our constructor
    IOIOThread(String s, int w) {

      id = s;
      wait = w;
      running = false;
    }
```

We have to implement a start() method, since all threads have to start somewhere. Our version has a method to connect to the IOIO board, and a place for us to open the pins we want to use on our IOIO board.

```java
    //override the start method
    void start() {
      running = true; //set our running variable to true

      //try connecting to the IOIO board, handle the case where we cannot or the connection is lost
      try {
        IOIOConnect();  //this function is down below and not part of the IOIO library
      } 
      catch (ConnectionLostException e) {
      }

      //try setting our led pin to the onboard led, which has a constant 'LED_PIN' associated with it
      try {
        led = ioio.openDigitalOutput(IOIO.LED_PIN);
      } 
      catch (ConnectionLostException e) {
      }

      //don't forget this
      super.start();
    }
```

We also need to implement a run() method.  This is what happens when your thread is running.  The quickStart sketch just turns the on-board LED on and off.

```java
      //start automatically calls run for you
      void run() {

      //while our sketch is running, keep track of the lightOn boolean, and turn on or off the led accordingly
      while (running) {  

        //again, we have to catch a bad connection exception
        try {
          led.write(false); //in the world of the IOIO board, false turns the LED on, true turns it off
          lightOn = true; //change our boolean that we use in the main thread 
          try {
            sleep(500); //wait for half a second
          } 
          catch (Exception e) {
          }
        
          led.write(true); //the off stage of the blink
          lightOn = false;

          try {
            sleep(500); //wait for half a second
          } 
          catch (Exception e) {
          }
        } 
        catch (ConnectionLostException e) {
        }
      }
    }  
```

Although it's not strictly necessary, we include a quit() method to our thread.

```java
    //often we may want to quit or stop or thread, so I include this here but I'm not using it in this sketch 
    void quit() {
      running = false;
      ioio.disconnect();
      interrupt();
    }
```

Finally, we have the IOIOConnect() method that we call in the start() method of our thread, which tries to connect to the IOIO board.

```java
    //a simple little method to try connecting to the IOIO board
    void IOIOConnect() throws ConnectionLostException {

      try {
        ioio.waitForConnect();
      }
      catch (IncompatibilityException e) {
      }
    }
```

Congrats on working your way through the first Android application. Now you have a basic foundation from which to build the remaining applications in this kit.

Continue to [C1 - Tri-color LED](https://github.com/sparkfun/SIKIO/wiki/SIKIO-C1:---Tri-Color-LED).