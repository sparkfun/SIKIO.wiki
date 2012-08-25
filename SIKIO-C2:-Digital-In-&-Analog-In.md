# SIKIO C2: Digital & Analog Input

## This circuit shows how to read in digital and analog inputs from your IOIO board into your Processing for Android application.  

This is the second circuit in the SIKIO - you will be reading input from both a digital pushbutton and an analog potentiometer, and using that input to change the color of two rectangles on the screen of your phone.

## Code Walkthrough

This code is fairly similar to C1, so we'll only highlight the important differences.

Let's start with our IOIOThread class. At the top of our class, we're going to have to add variables for our pushbutton (DigitalInput) and potentiometer (AnalogInput), as well as the pin numbers we're using for them on the IOIO board.  We also need variables to keep track of the values that we're getting from them:

    DigitalInput button; //our button is a DigitalInput
    AnalogInput pot; //our potentiometer is an AnalogInput
    int buttonPin = 4; //pin for our button
    int potPin = 40; // pin for our potentiometer
    float potVal; //our analog values range from 0 to 1
    boolean buttonVal; //digital in is either 0 OR 1 (true or false)


In our `start()` method, we'll try opening our input pins:

    //try opening our input pins
    button = ioio.openDigitalInput(buttonPin);
    pot = ioio.openAnalogInput(potPin);

And in our `run()` method, we'll read in from those pins:

    //while we're running, read our potentiometer and button values
    potVal = pot.read();
    buttonVal = button.read();

Back in our main tab, we're going to draw two rectangles, and change their color based on the values we get for our button and potentiometer.  We're also going to draw some text to the screen that displays the values we're getting in.

To display text in Processing, we need to use the `PFont` class.  Declare our font above the `setup()` function:

    //We're going to use text in this example, so we need a font
    PFont font;

Then, in our `setup()` method, we're going to pick which font we want by listing the available system fonts and picking the first one - you can change this to a font you like better, but this code should work across all devices.

    //pick a font - PFont.list()[0] is good because it will list the available fonts on our system as an array and just pick the first one
    font = createFont(PFont.list()[0], 32);
    textFont(font);


So, in our `draw()` loop, 