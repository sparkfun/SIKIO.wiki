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

The full example code is in the examples folder of this repo.