# SIKIO C4: Servo Motor Control (Pulse Width Modulation)

##This circuit shows how to control the rotation of a servo motor based on touch events on your Android phone.

This is the fourth circuit in the SIKIO - you will be reading in touch events in the form of Processing's mouse position functions, and adjusting the rotation of a servo motor (using Pulse Width Modulation output) based on the screen position of these events. Motors!

##Circuit Diagram

![C4](https://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/SIKIO/C4.png)

##Code Walkthrough

Let's start with the changes to our IOIOThread class. We're dealing with a servo motor, which is controlled through Pulse Width Modulation (PWM), and since we want to send a position to the motor (not receive anything) it's going to be a PWM Output. Let's add a PWMOutput variable to the top of our IOIOThread class along with the pin we're going to hook it to:

```java
    PwmOutput servo;  // Declaring Servo PWM output on the IOIO
    int servoPin = 5; // Pin for the Servo PWM signal
```

Next, at the bottom of our `start()` method, we'll try opening the servo pin and setting the initial duty cycle, which determines the rate at which the voltage pulses high and low (to simulate analog output).

```java
    // Initialize PWM pin for Servo and set initial duty cycle
    try {
      servo = ioio.openPwmOutput(servoPin, 50); // Pin 5, 50Hz (period = 20ms)
      servo.setDutyCycle(servo_duty);
    } 
    catch (ConnectionLostException e) {
    }
```

Now that we've connected the servo to the IOIO board, we need our `run()` method to listen for a `servo_duty` variable that we're going to set up in our main tab, so we can adjust the position of the motor while our application is running.

```java
    // Set Servo Dutycycle every time thread is run
    void run() {
      while (running) {
        try {
          servo.setDutyCycle(servo_duty);
        } 
        catch (ConnectionLostException e) {
        }
      
        // Put thread back to sleep after running
        try {
          sleep((long)(wait));
        } 
        catch (Exception e) {
        }
      }
    }
```

That's it for the IOIOThread tab - now we've got to set up our main tab to take touch events on the screen and translate them into positions for our servo motor. Let's start by setting some global variables at the top of our main tab:

```java
    float servo_duty = .05; // Servo Duty Cycle, range 0.01 - 0.09
    int servo_degrees = 90; // Servo Angle in degrees, range: 0 - 180
```

We're not doing anything special in the `setup()` method, so let's skip down to our `draw()` loop. First, we use the reserved `mouseX` and `mouseY` keywords from Processing to give us the X and Y position of a touch event on our Android screen and draw a red rectangle around that spot.

```java
    // Draw red 100x100 square where you touched the screen
   rect(mouseX, mouseY, 100,100); 
```

In addition to drawing a rectangle, we're also going to change the duty cycle (and thus the position) of our servo motor. We're also going to do some simple math to give us a rough estimation of the position of the servo. We use the `round()` and `map()` functions to first map the duty cycle input (which ranges from 0 to .1) to the range of movement in degrees (0 to 180). We then round that number so we have a nice estimate (servo_degrees is an integer, so we're dealing nicely with floating points by rounding instead of simply truncating the value).

```java
    // Set servo duty cycle between .01 and .09 (1% to 9%) 
    //  based on where you touched the screen
    servo_duty = .01+.08*((float)mouseX/(float)width); 
  
    // Calculate rough servo position based on duty cycle
    servo_degrees = round(map(servo_duty,0,.1,0,180));
```

The rest of the code is just displaying some informational text on the screen about our application and our servo:

```java
    // Print title
    text("Sparkfun IOIO Kit, Example 4 - Servo Control",25,25);
  
    // Print screen size
    text("Screen width:  " + width,25,75);
    text("Screen height: " + height,25,100);
  
    // Print Servo information
    text("Servo Dutycycle: " + (float)round(servo_duty*1000.0)/(float)1000.0,25,125);  // 0.0xx
    text("Servo Degrees:   " + servo_degrees,25,150);
  
    // Print X,Y coordinates of where you touched the screen
    text("X: " + mouseX,25,175);
    text("Y: " + mouseY,25,200);
```

That's it! You should now be able to touch the screen on your phone, see the servo motor move, and get updated information on the motor's duty cycle and position in degrees.

Continue to [C5 - Motor](https://github.com/sparkfun/SIKIO/wiki/SIKIO-C5:-Motor-Control).