If you are here, you probably have a SIKIO in front of you and are eagerly waiting to get started. Good. Now please read this section, before moving to the [software installation](https://github.com/sparkfun/SIKIO/wiki/Software-Installation). 

## Which Androids work with the IOIO? 

The only requirement for your Android is that you have an Android device with OS 2.3.3 to 4.2.1, the device isn’t rooted or hacked (although things like cyanogenmod have been known to work) , and the Android must have a USB device [type-B receptacle](http://en.wikipedia.org/wiki/Universal_Serial_Bus#Host_and_Device_interface_receptacles), which most do. Keep in mind, Android is finding its way into more than just cell phones, so these projects will also work on things like tablets and the like.

To see which version of Android you are running goto _Settings_ -> _About Phone_ -> _Android Version_ 

## How will all of this work? An overview before we start... 

The Processing/Android/IOIO system allows you design an Android application that can control any pin on the IOIO board as you would a normal microcontroller (IO, UART, SPI, PWM, etc.). A simple example would be an app that displays a button on the screen. When the button is hit, an external LED is turned off or on.

[action pic of IOIO flashing LED connected over USB to Android with app running button example]

The code you will be writing to design your Android app will be written in Processing, on your computer. Once you have written your code, it is loaded to your Android over USB with a simple click in Processing.

[computer running processing connected to Android over USB]

-> The app code you write is loaded onto your Android over USB. <-

Once the code is loaded, an app will be installed on your phone, just like any other app you would have downloaded. 

Now you can unplug your Android from your computer and connect the USB cable to the IOIO. 

[conceptual pic of IOIO to Android over USB]

-> Your app is run with your Android connected to the IOIO board. <-

After you connect your Android to the IOIO, your app can be run to control the IOIO board.

The above process is how you will develop and debug your code; write your Android app, load it to your Android over USB, disconnect the Android from your computer, connect your Android to the IOIO over USB, and then run your app. 

## What does the code look like?

When you open the example code in Processing, there will be two files.

![main code](https://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/SIKIO/codeview1.jpg)

1. The first file is the main code. Here you can write the code that controls your Android app and UI (user interface), like buttons, slide bars, text fields, etc. 

![thread code](https://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/SIKIO/codeview2.jpg)

2. The second file is the IOIO thread. This code links the UI to functions on the IOIO (i.e. toggle a pin to blink and LED, etc.).

## Getting to know the IOIO board

The IOIO-OTG board contains the following components:

1. USB connector (micro-AB, female): Used to connect to host computer, an Android device or a Bluetooth dongle.
2. Power jack (2-pin JST, female): Used for power supply to the board. Voltage between 5V-15V should be supplied.
3. GND pins (10 pins): Ground connection.
4. VIN pins (3 pins): Used for outputting the supply voltage to your circuit, or as an alternative input to the power jack.
5. 5V pins (3 pins): 5V output from the on-board regulator, which can be used in your circuit.
6. 3.3V pins (3 pins): 3.3V from the on-board regulator, which can be used in your circuit.
7. I/O pins (46 pins, numbered 1-46): General purpose I/O pins. Some have special functions, see artwork on back of PCB.
8. PWR LED (red): Lights when the IOIO is getting power.
9. STAT LED (yellow): General purpose on-board LED, under application control.
10. MCLR pin: Not normally used. Its purpose is for programming new bootloader firmware on the IOIO board.
11. BOOT pin: Not normally used. Special pin used for getting the IOIO into bootloader mode on power-up. Note that this pin is shared with the stat LED.
12. Charge current trimmer (CHG): Adjusts the amount of current supplied on the VBUS line of the USB when acting as a USB host (or when it is connected to your Android). Typically used in battery-powered application with Android to prevent the Android from draining the battery quickly. Turning in the (+) direction increases charge current.
13. Not normally used. Keep switch in A mode. Host switch: In "A" mode, the IOIO-OTG will detect whether it should act as host or as device automatically, according to whichever USB connector is plugged in (micro-A or micro-B). To support non-standard USB cables or adapters that use micro-B type, move the switch to the "H" position to force host mode.

![ioio-otg-guide](https://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/SIKIO/ioio-otg-guide.jpg)

For the full documentation on the IOIO-OTG, see the [IOIO-OTG wiki](https://github.com/ytai/ioio/wiki).

## Why are we using Processing and Android?

The Android app is simply a computer program that runs on the Android operating system. In order to program these apps and get them to run on your Android device and the IOIO, you have to write code that your Android device can understand. Normally, this involves a fairly complicated IDE called Eclipse, which is great for professional developers, but not so much for beginners.

Luckily, we found a way to use Processing instead.  Processing is a simple IDE built by Casey Reas and Ben Fry at the MIT Media Lab in order to help teach creative coding to beginners. Around version 1.5, Processing started including an Android mode, that takes a lot of the messy stuff involved in writing Android apps and puts it behind the scenes for you. It also allows us to cut down the amount of code we have to write, as well as do some neat graphics and visual tricks that would be significantly harder in regular Java. From this existing infrastructure, we added the IOIO libraries to the Processing code. Now there is an easy and complete solution to develop Android apps using your IOIO-OTG. 

If you are interested in moving beyond Processing and developing on the IOIO, the way it was originally intended, there is a bunch of information on how to do this on the [IOIO-OTG product page](https://www.sparkfun.com/products/11343).