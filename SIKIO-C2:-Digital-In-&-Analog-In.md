# SIKIO C2: Digital & Analog Input

## This circuit shows how to read in digital and analog inputs from your IOIO board into your Processing for Android application.  

This is the second circuit in the SIKIO - you will be reading input from both a digital pushbutton and an analog potentiometer, and using that input to change the color of two rectangles on the screen of your phone. 


##Circuit Diagram

![C2](https://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/SIKIO/C2.png)


## Code Walkthrough

This code is fairly similar to C1, so we'll only highlight the important differences.

Let's start with our hardware/IOIO tab. At the top of the tab, we're going to have to add variables for our pushbutton (DigitalInput) and potentiometer (AnalogInput), as well as the pin numbers we're using for them on the IOIO board.  We also need variables to keep track of the values that we're getting from them:

```java
// Declare the IO pins for the button and potentiometer.
DigitalInput button; // Our button is a DigitalInput
AnalogInput pot; // Our potentiometer is an AnalogInput

// Variables to store pin numbers
int buttonPin = 7;
int potPin = 40;

// Variables to store analog and digital values
float potVal; // Our analog values range between 0 and 1
boolean buttonVal; // Digital is either 0 OR 1 (true or false)
```

In our `ioioSetup()` method, we'll try opening our input pins:

```java
// Opening our input pins
button = ioio.openDigitalInput(buttonPin);
pot = ioio.openAnalogInput(potPin);
```

And in our `ioioLoop()` method, we'll read in the values from our potentiometer and button:

```java
potVal = pot.read(); // Reads number between 0 and 1
buttonVal = button.read(); // Button value is either 0 or 1
```

Back in our main tab, we're going to draw two rectangles, and change their color based on the values we get for our button and potentiometer.  We're also going to draw some text to the screen that displays the values we're getting in.

To display text in Processing, we need to use the `PFont` class.  Declare our font above the `setup()` function:

```java
    //We're going to use text in this example, so we need a font
    PFont font;
```

Then, in our `setup()` method, we're going to pick which font we want by listing the available system fonts and picking the first one - you can change this to a font you like better, but this code should work across all devices.

```java
    //pick a font - PFont.list()[0] is good because it will list the available fonts on our system as an array and just pick the first one
    font = createFont(PFont.list()[0], 32);
    textFont(font);
```

Down below, in our `draw()` loop, we need to draw two rectangles that change color based on our circuit, as well as display those values on the screen in text.

```java
  background(0,0,0); // Set background to black.
  
  // Set our rectangles' fill color to correspond to the value of our potentiometer
  // Scale it up from 0-1 to 0-255
  fill(potVal * 255);
  
  // Draw a sqaure with that fill slightly left of center
  rect(width/2-50, height/2, 100, 100); 
  
  // Now set our fill color to white or black, based on our button state.
  if(buttonVal == true) 
  {
   // Button is pressed 
   fill(255); // Fill white
   s = "1";
  }
  else if(buttonVal == false) 
  {
   // Button is not pressed 
   fill(0); // Fill black
   s = "0";
  }
  
  // Draw another square next to our first one showing the button state
  rect(width/2+50, height/2, 100, 100);
  
  //Put some text at the top displaying our potentionmeter and button values.
  fill(255);
  text(potVal, 10, 50); 
  text(s, 190, 50);
```

You should now be able to see two rectangles and some text on your screen after you load up your sketch.  Try turning the potentiometer and pushing the button and watch how the rectangles change color.  For a bonus, try making the colors in RGB instead of greyscale. 

Continue to [C3 - Buzzer](https://github.com/sparkfun/SIKIO/wiki/SIKIO-C3:-PWM-Out).