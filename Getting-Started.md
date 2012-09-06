If you are here, you probably have a SIKIO in front of you and are eagerly waiting to get started. Good. Now please read this section, before getting started with the [software installation](https://github.com/a1ronzo/SIKIO/wiki/Software-Installation). 

## Which Androids work with the IOIO? 

Android refers to the operating system (OS) and the OS sits on, most commonly, a cell phone. However, hardware options are becoming more diverse and are not restricted to only phones. The Android OS has found its way into tablets, e-readers, TVs, and embedded devices of many sorts. The only requirement for your Android is that you have and Android OS 1.5 or greater, the device isn’t rooted or hacked, and the device must have some type of USB connector (host or accessory). 

To see which version of Android you are running goto _Settings_ -> _About Phone_ -> _Android Version_ 

## How will all of this work? An overview before we start... 

To put is simply, you will be writing Android apps, using Java libraries to control the IOIO. All of this is done in Processing and your apps will be loaded over USB from your computer, via Processing, to your Android.

[computer running processing connected to IOIO the Android over USB]

When you write your code, you will load code to your Android over USB. Once the code is loaded, an app will be installed on your phone. You can open the app and now you are ready to control the IOIO.

***

After you have loaded code onto your Android and can open your app, your Android needs to be connected to your IOIO. The IOIO is connected to the Android over USB or Bluetooth. Throughout this kit, we will be connecting the IOIO to the Android over USB, since USB is more robust. Another option is to use Bluetooth (not included in the kit) and should seamlessly work if you follow [these instructions](https://github.com/a1ronzo/SIKIO/wiki/Bluetooth). 

[conceptual pic of IOIO to Android over USB or Bluetooth]

***

The IOIO Android system allows you to control every pin on the IOIO board as you would a normal microcontroller (IO, UART, SPI, PWM, etc.). The way this works is that you will design a user interface (UI) on your Android that will control the IOIO. For example, a button that controls an LED.

[action pic of IOIO flashing LED connected over USB to Android with app running button example]

The code you would write to do this has two major parts. 

1. Code that controls your Android app and UI (user interface), like buttons, slide bars, text fields, etc. 

2. Code that links the UI to functions that control the IOIO (i.e. toggle a pin to blink and LED, etc.).

## Why are we using Processing and Android?

The Android app is simply a computer program that runs on the Android operating system. In order to program these apps and get them to run on your Android device and the IOIO, you have to write code that your Android device can understand. Normally, this involves a fairly complicated IDE called Eclipse, which is great for professional developers, but not so much for beginners.

Luckily, we found a way to use Processing instead.  Processing is a simple IDE built by Casey Reas and Ben Fry at the MIT Media Lab in order to help teach creative coding to beginners. Around version 1.5, Processing started including an Android mode, that takes a lot of the messy stuff involved in writing Android apps and puts it behind the scenes for you. It also allows us to cut down the amount of code we have to write, as well as do some neat graphics and visual tricks that would be significantly harder in regular Java. From this existing infrastructure, we added the IOIO libraries to the Processing code. Now there is an easy and complete solution to develop Android apps using your IOIO-OTG. 

If you are interested in moving beyond Processing and developing on the IOIO, the way it was originally intended, there is a bunch of information on how to do this on the [IOIO-OTG product page](https://www.sparkfun.com/products/11343).