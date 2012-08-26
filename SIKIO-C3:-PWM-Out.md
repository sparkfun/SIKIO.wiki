# SIKIO C3: PWM Output

## This circuit will demonstrate how to use the pulse width modulation capabilities of the IOIO board by producing different tones on a piezo buzzer. 

We'll also learn how to draw a piano on screen, and listen for touch events to trigger the notes.

## Code Walkthrough

You'll notice a third tab in this sketch called 'notes' - it's simply a reference for the frequency (in Hertz) for the common notes you might want to use - there's no code to worry about.

Let's start with the changes to our IOIOThread.  Like with C2, we need to define the type of i/o pin we want (in this case we want a PWM pin), as well as the pin number.  We also have to give our PWM pin a starting frequency. 

    PwmOutput piezo; //Piezo buzzers are pulse-modulated output
    int piezoPin = 11; // pin for our piezo buzzer
    int freq = 523; //our beginning frequency

In our `start()` method, we're going to do three things: open our pin with our starting frequency, set the duty cycle of our pin (the rate at which the pin is pulsing), and we're also going to close the pin we just opened. Wait, what? Why would we do that? Because we don't want a tone to start up when we launch our app - we want you to trigger the notes by pressing on the virtual piano.

    try {

      //open and close the piezo pin just to give us a connection and set the duty cycle
      piezo = ioio.openPwmOutput(piezoPin, freq);
      piezo.setDutyCycle(.5);
    } 
    catch (ConnectionLostException e) {
    }
    
    //close it so we don't get a tone when opening the app
    piezo.close();

And that's it for our IOIOThread - we don't add anything to our `run()` method, because all the pin operation will be done by other functions in our main tab.

Nothing new happens in our `setup()` method, so let's skip to the `draw()` loop.  This is where we need to draw our piano.  What we do is draw the white keys first, as rectangles, then draw the black keys on top, so we don't have to worry about draw weird shapes.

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

Easy, right?  Now we need two more functions to complete our app - a function that plays tones from the Piezo, and a function that detects when and where we're pressing on the screen.  

Let's start with our `playTone()` function. Because we can only set the tone when we open the PWM pin, our playtone function takes a frequency as an argument, opens the pin at the given frequency, delays the thread to sustain the note, and then closes the PWM pin so we can open it again at another frequency.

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