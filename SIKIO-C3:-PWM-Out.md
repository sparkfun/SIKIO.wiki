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