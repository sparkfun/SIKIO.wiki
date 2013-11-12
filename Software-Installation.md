This tutorial will show you the pieces of software you must install in order to use your IOIO-OTG with Processing.

There are a handful of programs you will need to install. There might be newer versions available but it is suggested to use the versions we refer to. The reason for this is that the Android SDK (software development kit) changes often and dependencies can be severed on other pieces of software (i.e. Processing). Therefore, this document will be updated occasionally based on a few different sources, mainly [this one](http://wiki.processing.org/w/Android) from processing.org. 

Most of the installation can be applied across operating systems, although in certain areas I will explicitly define the instructions for each OS.

This process is known to work on Android phones running versions between 2.3.3 to 4.2.1. Here's a list of [verified devices](https://github.com/sparkfun/SIKIO/wiki/Verified-Android-Devices).

The entire process will take about an hour and a half depending on your download/processor speed.

With out further adieu, let's get started.


## Step 1 - Install the Android SDK (and Java if need be)

* [Download and install the Android SDK](http://developer.android.com/sdk/index.html)

Scroll towards the bottom where it says _Use an Existing IDE_ and click that. A download block/link will show up. Click it to download the latest version of the Android SDK Tools. This includes the Android SDK Manager which allows for selecting and downloading the necessary tools for making Android applications.

Once downloaded, install it to your directory of choice, I used: 

_C:\Program Files\Android\android-sdk_

It's necessary to have the Java Development Kit (or JDK) installed. When installing the Android SDK, it will check if you have it. If not, you can find it on [Oracle's website](http://www.oracle.com/technetwork/java/javase/downloads/index.html).

Mac OSX comes with one, you can check by typing `javac -version` into your terminal window.

<!-- Some of you might have a version of this already installed, however you must use JDK v1.6 (also called v6). You can find it on [Oracle's website](http://www.oracle.com/technetwork/java/javase/downloads/index.html). Alternatively, if you have Windows, here is a [direct download link](http://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/SIKIOsoftwareinstall/jdk-6u31-windows-i586.exe). -->

## Step 2 - Configuring the Android SDK

Once you have the Android SDK installed, open the Android SDK manager.

![android-sdk](http://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/SIKIOsoftwareinstall/SDK_selections.jpg)

Make sure you install the packages checked above. Or follow these instructions:

* Within 'Tools', the 'Android SDK Tools' item should be installed. If it shows that the there is a new version available, download the new version. Also, you must have at least Rev.19.
* Within 'Tools', check the boxes for latest versions of 'Android SDK Platform-tools' and 'Android SDK Build-tools'.
* Within 'Android 2.3.3 (API 10)', select 'SDK Platform' and 'Google APIs'. You must select API 10 regardless what your Android runs.
* Within 'Extras', select 'Google USB Driver' and 'Android Support Library'.

You can have other items installed, just make sure you at least have the ones shown above. Processing only uses API level 10, so even if you have a newer device, the API level used will be 10.

Also, the downloads can take some time depending on your internet connection. 

## Step 3 - Android USB driver test

Enable USB debugging on your device.

On most devices running Android 3.2 or older, you can find the option under Settings > Applications > Development.

On Android 4.0 and newer, it's in Settings > Developer options.
Note: On Android 4.2 and newer, Developer options is hidden by default. To make it available, go to Settings > About phone and tap Build number seven times. Return to the previous screen to find Developer options and turn on USB debugging.

Now, let's plug your Android device into your computer via a micro USB cable. 

As with any new USB device, you should see a notifications about driver installation when you plug your Android into your computer. (Sometimes more than one driver comes up. For example, my N1 shows up as two devices, 'Nexus One' and 'USB mass storage'. Most of the drivers will automatically install, like the mass storage device, however your Android device drivers might not be found (usually enumerates as the name of your Android).

Go to your Device Manager via the control panel and see if your computer is recognizing your device. If not, use the Device Manager to point it to the driver found here:

*[Your Android SDK install location]\Android\android-sdk\extras\google\usb_driver*

For example, mine was found here:

*C:\Program Files\Android\android-sdk\extras\google\usb_driver*

Here is what my device manager looks like after the driver has installed on my N1:

![device_manager](http://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/SIKIOsoftwareinstall/DV_installedi.jpg)

Make sure the Android has enumerated and is shown as an Android ADB interface. 

Note: On some newer Androids, you must connect your Android as a Camera (PTP) and not a Media device (MTP). This option is found in your notifications bar.

If the default google driver fails. Search the internet with your phone make and model and look for the ADB drivers. An example search could be *Samsung Nexus S ADB USB drivers*. Once you find a suitable driver, install it and open up the Device Manager to verify if your phone is now recognized.

## Step 4 - Installing Processing

You will need to install the latest version of Processing which is compatible with the latest Android SDK. **At the time of this writing, the latest known working version of Processing is 2.0.3.**

![processing](http://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/SIKIOsoftwareinstall/processing.jpg)

* [Download the latest Processing](http://processing.org/download/)

Here are the Processing installation instruction for the major OSs (from the [Processing getting started guide](http://processing.org/learning/gettingstarted/)):

On _Windows_, you'll have a .zip file. Double-click it, and drag the folder inside to a location on your hard disk. It could be Program Files or simply the desktop, but the important thing is for the processing folder to be pulled out of that .zip file. Then double-click processing.exe to start.

The _Mac OS X_ version is a disk image (.dmg) file. Drag the Processing icon to the Applications folder. If you're using someone else's machine and can't modify the Applications folder, just drag the application to the desktop. Then double-click the Processing icon to start.

The _Linux_ version is a .tar.gz file, which should be familiar to most Linux users. Download the file to your home directory, then open a terminal window, and type:

_tar xvfz processing-xxxx.tgz_

Replace xxxx with the rest of the file's name, which is the version number. This will create a folder named processing-2.0 or something similar. Then change to that directory:

_cd processing-xxxx_
and run it:

_./processing_

## Step 5 - Processing's Android Mode

When you open Processing, you should see a button in the top right that says 'Java'.

![Standard java mode](http://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/SIKIOsoftwareinstall/java_mode.jpg)

Click the button and it will open a drop down menu. Select the 'add mode' option and it will open the mode manager.

![Mode Manager](http://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/SIKIOsoftwareinstall/mode_manager.jpg)

Under the mode manager, find the android mode like above and click the 'Install' button. This will install Processing's android development mode.

Once installed, click the Java button again and switch to Android mode, you might be asked to find the Android SDK location path. When prompted, point to this location within your Android SDK directory. Here is what mine looks like:

_C:\Program Files (x86)\Android\android-sdk_

![Android mode](http://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/SIKIOsoftwareinstall/android_mode.jpg)

Your Processing window should now be in Android mode and you should see the Android label in the top right like above.

## Step 6 - Installing IOIO libraries

Locate the Processing sketchbook folder named _Processing_. It should be found in one of these locations [you can also go to _File_ -> _Preferences_ in processing and see your sketchbook location]:

On Windows:

_C:\[path to your home directories]\My Documents\Processing_

On Mac:

_/Users/Username/Documents/Processing_

On Linux:

_/home/User/sketchbook_

If you cannot find a folder in the places listed above, create one (called 'Processing'). Download the SIKIO repository, locate the _libraries_ folder, and drop it into your _sketchbook_ location. If you already have a _libraries_ folder in your Processing sketchbook, then just drop the 'IOIO' and 'ApWidgets' folders into your Processing libraries folder.

* [SIKIO Libraries And Examples](https://github.com/sparkfun/SIKIO/archive/master.zip)

Here is what mine looks like afterward:

![libs](http://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/SIKIOsoftwareinstall/processing_libraries.JPG)

Now, in processing, go to _Sketch_ -> _Import Library_ and you should see the IOIO library, apwidgets, and any others that are in your libraries folder.

 ![Importing](http://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/SIKIOsoftwareinstall/importing_libraries.jpg)

You may have to restart processing before being able to see/use the libraries. 

## Step 7 - Running your first IOIO processing project

Open Processing and go to File -> Examples...

![IOIO examples](http://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/SIKIOsoftwareinstall/examples_quickstart.jpg)

This will open the menu above on the right. Under 'Contributed Libraries -> ioio', double click the first example (SIKIO_C0_quickstart).

![Run on Device](http://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/SIKIOsoftwareinstall/run_quickstart_run.jpg)

Now connect your phone via USB to the computer and click the play button in the top left to 'Run On Device'.  Processing will build the code and attempt to load the apk file to your android. Here is what it looks like when it works.

![works](http://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/SIKIOsoftwareinstall/installing_c0_sketch.jpg)

You should also now see the application pop up on your Android. It will just look like a black screen until your IOIO is connected. Connect the IOIO to your phone with the USB cable and it should start running. You will see a blinking rectangle on the screen and the IOIO's status LED will start blinking. Here is a screenshot of what you should see on your Android device:

![App running](http://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/SIKIOsoftwareinstall/C0-screen.jpg)

If it fails installing, double check that your android device is in developer mode (step 3 for instructions). Also make sure your phone is set to allow installation of non-market apps. Go to Settings > Applications and check the box for 'Unknown Sources' which allows third party apps to be installed. 

If the app fails to run properly when the IOIO is connected, try restarting the application.  Also, in Processing, go to Android -> Sketch Permissions and make sure the INTERNET permission is checked (needed to talk to the IOIO).

Congrats, you've completed the software install and have the quickstart code working.

To start learning more about how the code works, head over the the [explanation of the quickstart code](https://github.com/sparkfun/SIKIO/wiki/SIKIO-C0:-QuickStart).