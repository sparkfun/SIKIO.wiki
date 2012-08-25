# SIKIO C2: Digital & Analog Input

## This circuit shows how to read in digital and analog inputs from your IOIO board into your Processing for Android application.  

This is the second circuit in the SIKIO - you will be reading input from both a digital pushbutton and an analog potentiometer, and using that input to change the color of two rectangles on the screen of your phone.

## Code Walkthrough

This code is fairly similar to C1, so we'll only highlight the important differences.

Let's start with our IOIOThread class. At the top of our class, we're going to have to add variables for our pushbutton (DigitalInput) and potentiometer (AnalogInput), as well as the pin numbers we're using for them on the IOIO board.  We also need variables to keep track of the values that we're getting from them:

    DigitalInput button; //our button is a DigitalInput
    AnalogInput pot; //our potentiometer is an AnalogInput
    int buttonPin = 4; //pin for our led
    int potPin = 40; // pin for our potentiometer
    float potVal; //our analog values range from 0 to 1
    boolean buttonVal; //digital in is either 0 OR 1 (true or false)



