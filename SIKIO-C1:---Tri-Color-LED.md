# SIKIO Circuit 1
### Hardware Concept: Digital Output
### Software Concept: Basic Communication

This is the first circuit in the SIKIO Kit (after the quickstart circuit).  It allows control of a tri-color LED from several buttons inside your Processing-for-Android sketch through use of the fantastic APWidgets library. 

##Circuit Diagram

![C1](https://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/SIKIO/C1.png)

## Code Walkthrough

First off, you'll need to import the APWidgets Library in addition to our IOIO Library.  

To go 'Sketch'-> 'Import Library' and select APWidgets.  You should see something like:

`import apwidgets.*;`

At the top of your sketch.

We're going to have three buttons, one each for the red, green, and blue components of our LED.  We need to declare these buttons (along with a container to put them in) at the top of our sketch:

```java
    //make a widget container and 3 buttons, one for each color
    APWidgetContainer widgetContainer; 
    APButton redButton;
    APButton greenButton;
    APButton blueButton;
```

We're also going to use 3 boolean (true/false) variables to keep track of which components of the LED are on or off:

`boolean redOn, greenOn, blueOn = false;`

Inside our `setup` function, we'll instantiate our widget container and buttons:

```java
    //create new container for widgets
    widgetContainer = new APWidgetContainer(this); 

    //create new buttons with x, y, and a label - the size determined by text content
    redButton = new APButton(10, 10, "Red"); 
    greenButton = new APButton(70, 10, "Green");
    blueButton = new APButton(150, 10, "Blue"); 

    //place buttons in container
    widgetContainer.addWidget(redButton);
    widgetContainer.addWidget(greenButton);
    widgetContainer.addWidget(blueButton);`
```

Down below our `setup()`and `draw()` methods, we're going to create a listener that lets us know when any of our buttons have been pressed.

```java
//onClickWidget is called when a widget (button in this case) is clicked/touched
void onClickWidget(APWidget widget) {

  // Check if the red button was pressed
  if (widget == redButton) 
    { 
      redOn = !redOn;
      if (redOn == true) 
      { 
        redVal = 255;
      }
      if (redOn == false) 
      { 
        redVal = 0;
      }
    }
```

When a button is pressed, we first check to see which one it is. We'll use red (code above) as the example. If the button is pressed, it changes status from off to on or vice versa depending on it's current status. If the red LED is turned on, we set `redVal` to 255 so that when we draw the background later, it will have a full red component. If the red LED is turned off, the variable will be set to 0 and the background won't have a red component.

We make the same checks for the green and blue buttons, then based on our new values, we set the background color of the Android device's screen with the following line:

```java
background(redVal, greenVal, blueVal);
```

In the `draw()` loop, we simply display the values above that are being used for the background:

```java
void draw() 
{
  text(redVal, 10, 150);
  text(greenVal, 70, 150);
  text(blueVal, 150, 150);
}
```

That's it for our main sketch tab - now we need to make some changes in our IOIO tab (the basics of the IOIO tab are more fully explained on the C0 - Quickstart circuit wiki page).

Since we're now dealing with Digital Output (our LED), we'll need to define 3 digital output pins, one each for the red, green, and blue leads of our LED.

`DigitalOutput redLed, greenLed, blueLed;`

We also need to tell our program what pin numbers of the IOIO-OTG that we want to use:

```java
     int redPin = 3;
     int greenPin = 2;
     int bluePin = 1;
```

Next, in our `ioioSetup()` method, we need to establish a connection to our pins.  We surround this with a try /catch block in case we can't connect successfully to our IOIO board.

```java
     try {      
          //set up our digitalOuts on the correct pins
          redLed = ioio.openDigitalOutput(redPin);
          greenLed = ioio.openDigitalOutput(greenPin);
          blueLed = ioio.openDigitalOutput(bluePin);
      
         } 
     catch (ConnectionLostException e) {
         }
```

Finally, in our `run()` method, we try to write out to our LED pins based on the boolean variables we set up in our other tab:

```java
     try {
            //turn the pins on or off based on the boolean associated with them
            redLed.write(redOn);
            greenLed.write(greenOn);
            blueLed.write(blueOn);
         } 
     catch (ConnectionLostException e) {
         }
```


Now you should be able to control each pin of your LED with the push of a button!  Try turning on red and blue together to get a nice shade of purple. 

Continue to [C2 - Button and Potentiometer](https://github.com/sparkfun/SIKIO/wiki/SIKIO-C2:-Digital-In-&-Analog-In).