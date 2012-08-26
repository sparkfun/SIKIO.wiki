# SIKIO C3: PWM Output

## This circuit will demonstrate how to use the pulse width modulation capabilities of the IOIO board by producing different tones on a piezo buzzer. We'll also learn how to draw a piano on screen, and listen for touch events to trigger the notes.

## Code Walkthrough

You'll notice a third tab in this sketch called 'notes' - it's simply a reference for the frequency (in Hertz) for the common notes you might want to use - there's no code to worry about.

Let's start with the changes to our IOIOThread.