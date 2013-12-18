To proceed with the quickstart circuit you must successfully complete the [Software Installation Guide](https://github.com/sparkfun/SIKIO/wiki/Software-Installation).

The quickstart will go through the simplest example, the classic blink sketch. If all is working correctly, this example will blink the onboard LED on the IOIO board (no wiring required, though your IOIO board does need to be powered).

We will also explain the foundational knowledge you'll need for creating a sample Android application that interacts with electronics with the IOIO-OTG. The following projects will start introducing new hardware and Android concepts increasing in complexity as we go along.

## Circuit Diagram

You do not need to build a circuit, you will be using the on-board LED. If you want to look at the schematic for the IOIO-OTG, go [here](https://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/SIKIO/IOIO-OTG-v20-sch.pdf). 

## Code Walkthrough

All of our sketches in the SIKIO consist of two main tabs. One tab, which we'll call our 'Main' tab, contains our setup() and draw() functions, and code that affects the Processing-in-Android aspects of each circuit (what appears on your phone screen).  The other tab, called 'IOIOThread', will deal with all the functions that affect the IOIO board - connecting to the board, opening hardware pins, and Digital and Analog I/O.

Before we get to writing code, we need to do some set up. 

First, import the IOIO library into your sketch.  You should see something like:

```java
    //Import IOIO library - this is from the link in the install section of your SIKIO guide
    import ioio.lib.util.android.*;
    import ioio.lib.spi.*;
    import ioio.lib.util.*;
    import ioio.lib.impl.*;
    import ioio.lib.api.*;
    import ioio.lib.api.exception.*;
```

At the top of your sketch.

Next, go to the 'Android' menu, and select 'Sketch Permissions'.  You need to enable 'INTERNET' permissions for all of your IOIO sketches in order for the IOIO board to be able to communicate with your phone. Check the 'INTERNET' box and hit 'OK'. 

How we can start adding code.  *Note* - this guide does not include the complete code, only the most relevant parts for you to pay attention to.  The complete code can be found in the examples folder in the code section.

We need to set up a few things in our Main tab, below our import statements and above our setup function.

First off, we need to create an instance of our IOIO object, which will act as our way of communicating with the functions in the IOIO library.

```java
IOIO ioio = IOIOFactory.create(); //create a IOIO instance
```

Next, we need to create an instance of our IOIOThread class (more on what this is down below).

```java
IOIOThread thread1; //create a thread for our IOIO code
```

We set up a global variable for the status of the LED:

```java
    //boolean to turn the light on or off
    boolean lightOn = false;
```

In our `setup()` method, we need to instantiate and start our IOIOThread that we created above:

```java
    //instantiate our thread, with a thread id of 'thread1' and a wait time of 100 milliseconds
    thread1 = new IOIOThread("thread1", 100);
    //start our thread
    thread1.start();
```

We also do some setup for how we want our Processing code to behave:

```java
    noStroke(); // no outline on shapes
    fill(0); // fill shapes with black
    rectMode(CENTER); // this sets all rectangles to draw from the center point
```

Finally, in our `draw()` loop, we change the color of a rectangle, based on whether the onboard LED is on or off:

```java
    void draw() {
      background(255,0,0); // set background to red, format (R,G,B)
      rect(width/2, height/2, 100, 100); //draw a 100x100 pixel rectangle in the center of the screen


      // if the light is on, draw a black rectangle
      if (lightOn == true) {
        fill(0); // draw black
      }

      // if the light is off, draw a white rectangle
      else if (lightOn == false) { 
        fill(255); // draw white
      }
    }
```

## The IOIOThread Class

In order for us to draw stuff to the screen AND communicate with our IOIO board, we need something called a 'thread'.  Think of it as a separate, but related, process to our main sketch.  

There's a great introduction to using threads in Processing by Dan Shiffman located here: [http://wiki.processing.org/w/Threading](http://wiki.processing.org/w/Threading), and much of the code we use for our thread is based off of his examples (Thanks Dan!).

For the circuits in the SIKIO, we use a thread that has a few things specific to working with the IOIO board, so we call our thread a IOIOThread. We put our IOIOThread in a different tab from our main sketch as it helps the clarity and readability of the code.  You can create a new tab by clicking on the arrow icon at the top right of the sketch window in Processing.

The IOIOThread class 'extends' the normal Java thread class, meaning it borrows and extends the capabilities of the Thread class.  As such, it implements the start() and run() methods of it's parent class. 

The IOIOThread changes slightly from circuit to circuit, as we need to call on different capabilities of the IOIO board (digital i/o, analog i/o, pwm, etc.), but the basic structure is the same.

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