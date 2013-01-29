# SIKIO C5: Motor Control

## This circuit shows how to control a simple motor as a digital output from the IOIO board, as well as introducing some useful programming concepts like timers.

This is the fifth circuit in the SIKIO - we will go through how to start and stop a motor from the IOIO board, how to power up a motor through a transistor as the digital pin on the IOIO cannot supply enough current for the motor to run, and how to take text input on the phone and use it as a timer in our application.

## Circuit Diagram

![C5](https://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/SIKIO/C5.png)

## Code Walkthrough

Let's start by adding a digital out and pin assignment for our motor in our IOIOThread class:

    DigitalOutput motor;
    int motorPin = 18;

Down in our `start()` method, we'll open the motor pin and start it in the off state.

    try {
      // Turn motor off here
      motor = ioio.openDigitalOutput(motorPin); //use pin 18
      motor.write(false);
    } 
    catch (ConnectionLostException e) {
    }

In our `run()` method, we're just going to check a boolean flag that we set in our main tab. If the flag is 1 (true), we'll write out to the motor (turning it on), otherwise we'll leave it alone (setting the `motor.write()` method to false), turning the motor off.

    try {
        // check timing variable status
        // if timer's still going, keep motor on, otherwise
        // turn the pin off
        if (motorOn ==1)
        {
          motor.write(true);
        }
        else
        {
          motor.write(false);
        }
      } 
    catch (ConnectionLostException e) {
      }

On to our main tab. We'll be using the APWidgets library, so our first step is to import the library into our sketch. We're also going to need a few classes from Android to help us with taking text input and using a timer.

    import apwidgets.*;
    import android.text.InputType;
    import android.view.inputmethod.EditorInfo;
    import android.text.format.Time;

Next, we'll declare our APWdiget objects and set up some global variables for the timing and our `motorOn` flag.

    APWidgetContainer widgetContainer; 
    APEditText textField;

    // Create IOIO object and declare thread
    IOIO ioio = IOIOFactory.create();
    IOIOThread thread1; 

    long endTimeMillis=0;
    long inputTime=0;
    int motorOn=0;
    long countdown=0;
    Time hitStart = new Time();
    Time now = new Time();