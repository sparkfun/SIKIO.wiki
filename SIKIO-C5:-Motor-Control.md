This circuit shows how to control a simple motor as a digital output from the IOIO board, as well as introducing some useful Android programming concepts like timers.

This is the fifth circuit in the SIKIO - we will go through how to start and stop a motor from the IOIO board, how to power up a motor using transistor as the digital pin on the IOIO cannot supply enough current for the motor to run, and how to take text input on the phone and use it as a timer in our application.

## Circuit Diagram

![C5](https://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/SIKIO/C5_Schematic-white.jpg)

## Code Walkthrough

Let's start by adding a digital out and pin assignment for our motor in our IOIO tab:

```java
DigitalOutput motor; // Declare motor as digital output
int motorPin = 18; // Use pin 18
```

Down in our `ioioSetup()` method, we'll open the motor pin and start it in the off state.

```java
  // Ready pin and turn motor off here
  motor = ioio.openDigitalOutput(motorPin);
  motor.write(false);
```
In our `ioioLoop()` method, we're just going to check a boolean flag that we set in our main tab. If the flag is 1 (true), we'll write out to the motor (turning or leaving it on), otherwise we'll turn the motor off.

```java
    // motorOn will be equal to 1 if timer is still counting down, so keep motor running
    if (motorOn ==1)
    {
      motor.write(true);
    }
    else
    {
      motor.write(false);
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
// Needed for text field
APWidgetContainer widgetContainer; 
APEditText textField;

int motorOn = 0; // Keeps track of whether motor should be turned on, 1 if so

// Variables to help keep track timer
long endTimeMillis = 0; // When the timer should end
long inputTime = 0; // When the timer was started
long countdown = 0; // How long timer has left before stopping
Time hitStart = new Time(); // Used to get time at button press
Time now = new Time(); // Used to get current time and figure out how much time remains
```

In our `setup()` method, we need to initialize our APWidget container and objects. This includes some functions specific to the APEditText widget that allows us to type text into a box and process the entered text (numbers) in our application.

```java
  // Set up text field to allow user to input numbers and press done  
  widgetContainer = new APWidgetContainer(this); // Create new container for widgets
  textField = new APEditText(20, 75, displayWidth/3, 100); // Create a textfield from x- and y-pos., width and height
  widgetContainer.addWidget(textField); // Place textField in container
  textField.setInputType(InputType.TYPE_CLASS_NUMBER); // Use numeric inputs
  textField.setImeOptions(EditorInfo.IME_ACTION_DONE);
  textField.setCloseImeOnDone(true);
  textSize(30);
```

Now we're ready for our `draw()` loop. First, we're going to set our 'now' timer to the current system time. We then check if the motor is on -- if it is, we use the `countdown` variable that gets the value we enter in text field and use some math to create a countdown timer. When the timer equals zero, we shut off the motor and set the countdown timer to zero.

```java
  now.setToNow(); // Get current time
  
  // If the motor is running, calculate time left on timer, if none is left, set motorOn variable to 0 so motor will turn off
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

We also have a few lines to display some text and the countdown on screen:

```java
  // Display Countdown and associated text on screen
  text("Enter Seconds to Turn on Motor:",20,50);
  text("Countdown:",20,230);
  text(int(countdown), 20, 270);
```

Outside our `draw()` loop, we have an `onClickWidget()` method. This is where we capture the entered value and send it to our timer setup in the draw loop. This is also the place where we set the `motorOn` flag to 1.

```java
// When text field is entered and done is hit, find input time, and calculate the end time for the timer, turn motor variable on
void onClickWidget(APWidget widget) 
{
  if (widget == textField) 
  {
    inputTime = int(textField.getText());
    inputTime = inputTime * 1000; // Convert sec to ms
    hitStart.setToNow();
    motorOn = 1;
    endTimeMillis = hitStart.toMillis(false) + inputTime;
  }
}
```

Congratulations! You should have a motor that turns on for the number of seconds you enter into the text field.

Continue to [C6 - Photoresistor](https://github.com/sparkfun/SIKIO/wiki/SIKIO-C6:-Analog-In-&-Data-Logging).