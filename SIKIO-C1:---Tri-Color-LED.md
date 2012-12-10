# SIKIO Circuit 1
### Hardware Concept: Digital Output 
### Software Concept: APWidgets Import, Basic Communication

This is the first circuit in the SIKIO Kit (after the quickstart circuit).  It allows control of a tri-color LED from several buttons inside your Processing-for-Android sketch through use of the fantastic APWidgets library, which you can download and install from [http://code.google.com/p/apwidgets/downloads/list](http://code.google.com/p/apwidgets/downloads/list). 

##Circuit Diagram

![C1](https://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/SIKIO/C1.png)

## Code Walkthrough

First off, you'll need to import the APWidgets Library in addition to our IOIO Library.  

To go 'Sketch'-> 'Import Library' and select APWidgets.  You should see something like:

`import apwidgets.*;`

At the top of your sketch.

We're going to have three buttons, one each for the red, green, and blue components of our LED.  We need to declare these buttons (along with a container to put them in) at the top of our sketch:

    //make a widget container and 3 buttons, one for each color
    APWidgetContainer widgetContainer; 
    APButton redButton;
    APButton greenButton;
    APButton blueButton;


We're also going to use 3 boolean (true/false) variables to keep track of which components of the LED are on or off:

`boolean redOn, greenOn, blueOn = false;`

Inside our `setup` function, we'll instantiate our widget container and buttons:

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

Down below our `setup()`and `draw()` methods, we're going to create a listener that lets us know when any of our buttons have been pressed.

      //onClickWidget is called when a widget is clicked/touched
      void onClickWidget(APWidget widget) {

      //each button toggles the boolean associated with that button's led color
      //in the ioio thread, we switch the LED on or off based on the status of that boolean
  
      if (widget == redButton) { 
          redOn = !redOn;
      }
  
      if(widget == greenButton) {
        greenOn = !greenOn; 
      }
  
      if(widget == blueButton) {
        blueOn = !blueOn;
      }
    }


That's it for our main sketch tab - now we need to make some changes in our IOIOThread tab (the IOIOThread is explained more fully on the C0 - Quickstart circuit wiki page).

Since we're now dealing with Digital Output (our LED), we'll need to define 3 digital output pins, one each for the red, green, and blue leads of our LED.

`DigitalOutput redLed, greenLed, blueLed; //define our digitalOuts`

We also need to tell our program what pin numbers we want to use:

     //what pin numbers we want to use
     int redPin = 4;
     int greenPin = 5;
     int bluePin = 6;


Next, in our `start()` method, we need to establish a connection to our pins.  We surround this with a try /catch block in case we can't connect successfully to our IOIO board.

     try {      
          //set up our digitalOuts on the correct pins
          redLed = ioio.openDigitalOutput(redPin);
          greenLed = ioio.openDigitalOutput(greenPin);
          blueLed = ioio.openDigitalOutput(bluePin);
      
         } 
     catch (ConnectionLostException e) {
         }


Finally, in our `run()` method, we try to write out to our LED pins based on the boolean variables we set up in our other tab:

     try {
            //turn the pins on or off based on the boolean associated with them
            redLed.write(redOn);
            greenLed.write(greenOn);
            blueLed.write(blueOn);
         } 
     catch (ConnectionLostException e) {
         }



Now you should be able to control each pin of your LED with the push of a button!  Try turning on red and blue together to get a nice shade of purple. 

The full example code is in the examples folder of this repo.