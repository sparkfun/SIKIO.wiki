# SIKIO C4: Servo Motor Control (Pulse Width Modulation)

##This circuit shows how to control the rotation of a servo motor based on touch events on your Android phone.

This is the fourth circuit in the SIKIO - you will be reading in touch events in the form of Processing's mouse position functions, and adjusting the rotation of a servo motor (using Pulse Width Modulation output) based on the screen position of these events. Motors!

##Circuit Diagram

TODO: Insert circuit diagram

##Code Walkthrough

Let's start with the changes to our IOIOThread class. We're dealing with a servo motor, which is controlled through Pulse Width Modulation (PWM), and since we want to send a position to the motor (not receive anything) it's going to be a PWM Output. Let's add a PWMOutput variable to the top of our IOIOThread class along with the pin we're going to hook it to:

    PwmOutput servo;  // Declaring Servo PWM output on the IOIO
    int servoPin = 5; // Pin for the Servo PWM signal

Next, at the bottom of our `start()` method, we'll try opening the servo pin and setting the initial duty cycle, which determines the rate at which the voltage pulses high and low (to simulate analog output).

    // Initialize PWM pin for Servo and set initial duty cycle
    try {
      servo = ioio.openPwmOutput(servoPin, 50); // Pin 5, 50Hz (period = 20ms)
      servo.setDutyCycle(servo_duty);
    } 
    catch (ConnectionLostException e) {
    }

Now that we've connected the servo to the IOIO board, we need our `run()` method to listen for a `servo_duty` variable that we're going to set up in our main tab, so we can adjust the position of the motor while our application is running.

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

That's it for the IOIOThread tab - now we've got to set up our main tab to take touch events on the screen and translate them into positions for our servo motor. Let's start by setting some global variables at the top of our main tab:

    float servo_duty = .05; // Servo Duty Cycle, range 0.01 - 0.09
    int servo_degrees = 90; // Servo Angle in degrees, range: 0 - 180

We're not doing anything special in the `setup()` method, so let's skip down to our `draw()` loop. 