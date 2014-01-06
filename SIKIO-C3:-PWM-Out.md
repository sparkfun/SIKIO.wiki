This circuit will demonstrate how to use the pulse width modulation capabilities of the IOIO-OTG board by producing different tones on a piezo buzzer. 

We'll also learn how to draw a piano on screen, and listen for touch events to trigger the notes.

##Circuit Diagram

![C3](https://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/SIKIO/C3.png)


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

Nothing new happens in our `setup()` method, so let's skip to the `draw()` loop.  This is where we need to draw our piano.  What we do is draw the white keys first, as rectangles, then draw the black keys on top, so we don't have to worry about draw weird shapes.

```java
    //draw white keys
    fill(255);
    stroke(155);
    rect(50, 10, 50, height); //c
    rect(100, 10, 50, height); //d
    rect(150, 10, 50, height); //e
    rect(200, 10, 50, height); //f
    rect(250, 10, 50, height); //g
    rect(300, 10, 50, height); //a
    rect(350, 10, 50, height); //b
    rect(400, 10, 50, height); //c

    //draw black keys
    fill(0);
    rect(75, 10, 50, 300); //c#
    rect(125, 10, 50, 300); //d#
    rect(225, 10, 50, 300); //f#
    rect(275, 10, 50, 300); //g#
    rect(325, 10, 50, 300); //Bb
```

Easy, right?  Now we need two more functions to complete our app - a function that plays tones from the Piezo, and a function that detects when and where we're pressing on the screen.  

Let's start with our `playTone()` function. Because we can only set the tone when we open the PWM pin, our playtone function takes a frequency as an argument, opens the pin at the given frequency, delays the thread to sustain the note, and then closes the PWM pin so we can open it again at another frequency.

```java
    //a little function to open the piezo pin at the correct frequency and play a tone, 
    //the length of which is determined by the value we pass to the sleep() function

    void playTone(int freq) {

      try {
        thread1.piezo = ioio.openPwmOutput(thread1.piezoPin, freq);
        thread1.piezo.setDutyCycle(.5);
      } 
      catch (ConnectionLostException e) {
      }
      try {
        thread1.sleep(100); 
      } 
      catch (InterruptedException e) {
      }
      thread1.piezo.close();
    }
```

Finally, we need to detect when and where your finger touches the screen, so we know which note to play and when to play it.  For this we use the Android `surfaceTouchEvent()` class.  We listen for a touch event, get which type of touch event it is (we want ACTION_DOWN), grab the X position on screen of where the action was and play the tone that corresponds to that X coordinate.  

```java
    public boolean surfaceTouchEvent(MotionEvent event) {  

      //there was a touch event - what kind
      int action = event.getAction();
  
      //get the X position of where the touch was, so we know which note to play
      int pos = (int)event.getX();

      //the the action was a touch down on the screen, play a note based on the positon of the touch
      if (action == MotionEvent.ACTION_DOWN) {

        if (pos < 100) {
          playTone(523);  //C    
        }  

        if (pos >= 100 && pos < 150) {
          playTone(587); //D
        }

        if (pos >= 150 && pos < 200) {
          playTone(659); //E   
        }

        if (pos >= 200 && pos < 250) {
          playTone(698); //F    
        }

        if (pos >= 250 && pos < 300) {
          playTone(784); //G     
        }

        if (pos >= 300 && pos < 350) {
          playTone(880); //A     
        }

        if (pos >= 350 && pos < 400) {
          playTone(988); //B     
        }

        if (pos > 400) {
          playTone(1047); //C   
        }
      }

      // if you want the variables for motionX/motionY, mouseX/mouseY etc.
      // to work properly, you'll need to call super.surfaceTouchEvent().
      return super.surfaceTouchEvent(event);
    }
```

If everything is working correctly, you should have a touch-sensitive piezo piano application!  For an extra challenge, get the black keys working as well. Hint: use the values in the Notes tab, and you'll also have to grab the Y position of each touch event.

Continue to [C4 - Servo](https://github.com/sparkfun/SIKIO/wiki/SIKIO-C4:-Servo).