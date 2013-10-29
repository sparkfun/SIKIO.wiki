# SIKIO C5: Motor Control

## This circuit shows how to control a simple motor as a digital output from the IOIO board, as well as introducing some useful programming concepts like timers.

This is the fifth circuit in the SIKIO - we will go through how to start and stop a motor from the IOIO board, how to power up a motor through a transistor as the digital pin on the IOIO cannot supply enough current for the motor to run, and how to take text input on the phone and use it as a timer in our application.

## Circuit Diagram

![C5](https://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/SIKIO/C5.png)

## Code Walkthrough

Let's start by adding a digital out and pin assignment for our motor in our IOIOThread class:

```java
    DigitalOutput motor;
    int motorPin = 18;
```

Down in our `start()` method, we'll open the motor pin and start it in the off state.
```java
    try {
      // Turn motor off here
      motor = ioio.openDigitalOutput(motorPin); //use pin 18
      motor.write(false);
    } 
    catch (ConnectionLostException e) {
    }
```
In our `run()` method, we're just going to check a boolean flag that we set in our main tab. If the flag is 1 (true), we'll write out to the motor (turning it on), otherwise we'll leave it alone (setting the `motor.write()` method to false), turning the motor off.

```java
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
```

On to our main tab. We'll be using the APWidgets library, so our first step is to import the library into our sketch. We're also going to need a few classes from Android to help us with taking text input and using a timer.

```java
    import apwidgets.*;
    import android.text.InputType;
    import android.view.inputmethod.EditorInfo;
    import android.text.format.Time;
```

Next, we'll declare our APWdiget objects and set up some global variables for the timing and our `motorOn` flag.

```java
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
```

In our `setup()` method, we need to initialize our APWidget container and objects. This includes some functions specific to the APEditText widget that allows us to type text into a box and process the entered text in our application.

```java
    widgetContainer = new APWidgetContainer(this); //create new container for widgets
    textField = new APEditText(20, 75, displayWidth/3, 100); //create a textfield from x- and y-pos., width and height
    widgetContainer.addWidget(textField); //place textField in container
    textField.setInputType(InputType.TYPE_CLASS_NUMBER);
    textField.setImeOptions(EditorInfo.IME_ACTION_DONE);
    textField.setCloseImeOnDone(true);
    textSize(30);
```

Now we're ready for our `draw()` loop. First, we're going to set our 'now' timer to the current system time. We then check if the motor is on -- if it is, we use the `countdown` variable that gets the value we enter in text field and some math to create a countdown timer. When the timer equals zero, we shut off the motor and set the countdown timer to zero.

```java
    now.setToNow();
  
    if(motorOn==1)
    {
      countdown = (endTimeMillis - now.toMillis(false))/1000;
      if (countdown <=0)
      {
        motorOn=0;
        countdown=0;
      }
    }
```

Outside our `draw()` loop, we have an `onClickWidget()` method. This is where we capture the entered value and send it to our timer setup in the draw loop. This is also the place where we set the `motorOn` flag to 1.

```java
    if (widget == textField) {
      inputTime = int(textField.getText());
      inputTime = inputTime * 1000; //convert sec to ms
      hitStart.setToNow();
      motorOn=1;
      endTimeMillis = hitStart.toMillis(false) + inputTime;
    }
```

Congratulations! You should have a motor that turns on for the number of seconds you enter into the text field.

Continue to [C6 - Photoresistor](https://github.com/sparkfun/SIKIO/wiki/SIKIO-C6:-Analog-In-&-Data-Logging).