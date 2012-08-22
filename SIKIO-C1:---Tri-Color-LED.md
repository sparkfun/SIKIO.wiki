# SIKIO Circuit 1
## Digital Output and Intro to APWidgets

This is the first circuit in the SIKIO Kit (after the quickstart circuit).  It allows control of a tri-color LED from several buttons inside your Processing-for-Android sketch through use of the fantastic APWidgets library, which you can download and install from [http://code.google.com/p/apwidgets/downloads/list](http://code.google.com/p/apwidgets/downloads/list). 


## Code Walkthrough

First off, you'll need to import the APWidgets Library in addition to our IOIO Library.  

To go 'Sketch'-> 'Import Library' and select APWidgets.  You should see something like:

`import apwidgets.*;`

At the top of your sketch.

We're going to have three buttons, one each for the red, green, and blue components of our LED.  We need to declare these buttons (along with a container to put them in) at the top of our sketch:

    `//make a widget container and 3 buttons, one for each color
    APWidgetContainer widgetContainer; 
    APButton redButton;
    APButton greenButton;
    APButton blueButton;`


We're also going to use 3 boolean (true/false) variables to keep track of which components of the LED are on or off:

`boolean redOn, greenOn, blueOn = false;`

Inside our `setup` function, we'll instantiate our widget container and buttons:

    `  //create new container for widgets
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

      `//onClickWidget is called when a widget is clicked/touched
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
    }`


The full example code is in the examples folder of this repo.