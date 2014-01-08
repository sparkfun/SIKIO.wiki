This circuit will demonstrate how to use the pulse width modulation capabilities of the IOIO-OTG board by producing different tones on a piezo buzzer. 

We'll also learn how to draw a piano on screen, and listen for touch events to trigger the notes.

##Circuit Diagram

![C3](https://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/SIKIO/C3_Schematic-white.jpg)


## Code Walkthrough

Let's start with the changes to our IOIO tab.  Like with C2, we need to define the type of I/O pin we want (in this case we want a PWM pin), as well as the pin number. 

```java
PwmOutput piezo; // Piezo buzzers are pulse-modulated output
int piezoPin = 11; // Pin for our piezo speaker
```

In our `ioioSetup()` method, we're going to do three things: open our pin with our starting frequency (`freq`,this is set in our main tab), set the duty cycle of our pin (the rate at which the pin is pulsing), and we're also going to close the pin we just opened. Wait, what? Why would we do that? Because we don't want a tone to start up when we launch our app - we want you to trigger the notes by pressing on the virtual piano.

```java
  piezo = ioio.openPwmOutput(piezoPin, freq); 
  piezo.setDutyCycle(.5);
  piezo.close(); // To stop from the piezo from making sound on startup

```

In our `ioioLoop`, we check if a on screen piano key has been pressed by checking the `playTone` variable. If so we use our PWM output pin to output the frequency corresponding to that key press so we can play that tone for a 100 milliseconds:

```java
  // If a 'piano' key has been pressed, play that note for 100 ms
  if (playTone == true) 
  {
    try 
    {
      piezo = ioio.openPwmOutput(piezoPin, freq);
      piezo.setDutyCycle(.5);
      Thread.sleep(100);
    } 
    catch (InterruptedException e) 
    {
    }
    piezo.close(); // Turn off signal to piezo speaker
    playTone = false; // Set to false so note doesn't continuously play, and waits for another screen press
  }
```

Nothing new happens in our `setup()` method, so let's skip to the `draw()` loop.  This is where we need to draw our piano.  What we do is draw the white keys first, as rectangles, then draw the black keys on top, so we don't have to worry about drawing weird shapes.

```java
  // Set background to black.
  background(0, 0, 0);

  // Draw the white keys.
  fill(255);
  stroke(155);
  rect(50, 10, 50, height); // c
  rect(100, 10, 50, height); // d
  rect(150, 10, 50, height); // e
  rect(200, 10, 50, height); // f
  rect(250, 10, 50, height); // g
  rect(300, 10, 50, height); // a
  rect(350, 10, 50, height); // b
  rect(400, 10, 50, height); // c

  // Draw the black keys, for looks, no current functional implementation.
  fill(0);
  rect(75, 10, 50, 300); // c#
  rect(125, 10, 50, 300); // d#
  rect(225, 10, 50, 300); // f#
  rect(275, 10, 50, 300); // g#
  rect(325, 10, 50, 300); // a#
```

Easy, right?  Now we need one more functions to complete our app - a function that detects when and where we're pressing on the screen so we know which note to play and when to play it. 

For this we use the Android `surfaceTouchEvent()` class.  We listen for a touch event, get which type of touch event it is (we want ACTION_DOWN), grab the X position on screen of where the action was, set `playTone` status variable to be true if we pressed a key as well as saving the frequency for that key in the variable `freq`.  

```java
// This is called when there is a touch event.
public boolean surfaceTouchEvent(MotionEvent event) {  

  // There was a touch event - what kind?
  int action = event.getAction();

  // Get the X position of where the touch was, so we know which note to play.
  int pos = (int)event.getX();

  // If the action was a touch on the screen, play a note based on the positon of the touch.
  if (action == MotionEvent.ACTION_DOWN) {

    // Checks if you hit left most key
    // If so set the frequency of the tone to be played as well as the status variable to tell it to play a note
    if (pos < 100) {
      freq = 523;
      playTone = true; 
    }  

    if (pos >= 100 && pos < 150) {
      freq = 587;
      playTone = true; 
    }

    if (pos >= 150 && pos < 200) {
      freq = 659;
      playTone = true; 
    }

    if (pos >= 200 && pos < 250) {
      freq = 698;
      playTone = true; 
    }

    if (pos >= 250 && pos < 300) {
      freq = 784;
      playTone = true; 
    }

    if (pos >= 300 && pos < 350) {
      freq = 880;
      playTone = true; 
    }

    if (pos >= 350 && pos < 400) {
      freq = 988;
      playTone = true; 
    }
    if (pos > 400) {
      freq = 1047;
      playTone = true; 
    }
  }

  // If you want the variables for motionX/motionY, mouseX/mouseY etc.
  // to work properly, you'll need to call super.surfaceTouchEvent().
  return super.surfaceTouchEvent(event);
}
```

If everything is working correctly, you should have a touch-sensitive piezo piano application!  For an extra challenge, get the black keys working as well. Hint: you'll also have to grab the Y position of each touch event.

Continue to [C4 - Servo](https://github.com/sparkfun/SIKIO/wiki/SIKIO-C4:-Servo-Motor-Control).