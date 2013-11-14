This tutorial will guide you through the installation process in order to create Android applications with Processing that interact with your IOIO-OTG and other electronic hardware..

There are a handful of programs you will need to install including the Android SDK, the Processing development environment, and the Java Development Kit. We have created bundles for Windows and Mac that include these programs to make this installation process as convenient as possible. There might be newer versions available then what is included in our download but it is suggested to use the versions we include. The reason for this is that the Android SDK (software development kit) changes often and dependencies can be severed on other pieces of software (i.e. Processing).

We will provide installation instructions for both Windows (XP/7/8) and Mac OSX.

This process is known to work on Android phones running versions between 2.3.3 to 4.2.1. Here's a list of [verified devices](https://github.com/sparkfun/SIKIO/wiki/Verified-Android-Devices).

The entire process can take up to an hour and a half, however it all depends on your download/processor speed.

With out further adieu, let's get started.


## Step 1 - Download the Software Bundle

* [Download for Windows]()
* [Download for Mac OSX]()

These downloads are rather large, so while you're waiting, feel free to check out the manual included the kit. You can use this time to download applications with QR codes and play with the circuits. Later once you have this software you're downloading installed, you can begin tinkering with the code.

Once the download is complete, unzip the bundle to any folder on your computer.

## Step 2 - Installing the Java Development Kit

**Windows:**
The bundle included the JDK installer (jdk-7u45-windows-i586.exe). Install the JDK with the included exe.

**Mac:**
The Mac OS includes the JDK by default so it does not need to be installed and a JDK installer was not included in the Mac bundle. If you want, you can check this by typing `javac -version` into your terminal window.

## Step 3 - Preparing the Android SDK

Extract the Android SDK zip from the bundle. Place the Android folder wherever you want but make sure you remember it's location.

For Windows, I placed my Android folder in the Program Files directory. Later, when we install Android mode in Processing, we will have to point to the android-sdk folder that resides within the Android folder.

## Step 4 - Setting up the Processing Development Environment.

Extract the Processing application from the zip file in the bundle. Place it where you please. Once again, remember where you placed it.

Start the program with the processing.exe file within the directory for Windows or the processing.dmg file for Mac.

With Processing running, you should see a button in the top right that says 'Java'.

![Standard java mode](http://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/SIKIOsoftwareinstall/java_mode.jpg)

Click the button and it will open a drop down menu. Select the 'add mode' option and it will open the mode manager.

![Mode Manager](http://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/SIKIOsoftwareinstall/mode_manager.jpg)

Under the mode manager, find the android mode like above and click the 'Install' button. This will install Processing's android development mode.

Once installed, click the Java button again and switch to Android mode, you might be asked to find the Android SDK location path. When prompted, point to this location within your Android SDK directory (specifically the android-sdk folder inside the Android folder). Here is what my path looks like:

_C:\Program Files (x86)\Android\android-sdk_

![Android mode](http://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/SIKIOsoftwareinstall/android_mode.jpg)

Your Processing window should now be in Android mode and you should see the Android label in the top right like above.

## Step 5 - Installing the IOIO libraries

Locate the Processing sketchbook folder named _Processing_. It should be found in one of these locations [you can also go to _File_ -> _Preferences_ in processing and see your sketchbook location]:

**Windows:**
_C:\[path to your home directories]\My Documents\Processing_

**Mac:**
_/Users/Username/Documents/Processing_

If the folder doesn't exist, create it. Within this Processing sketchbook folder, create a folder called 'libraries' if it does not exist.

Open the SIKIO-master.zip included in the bundle and extract the 'ioio' and 'apwidgets' folders into the libraries folder. This will allow Processing to use code that can interact with the IOIO-OTG hardware.

You have to restart Processing before being able to use the libraries.

Here is what mine looks like after restarting:

![libs](http://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/SIKIOsoftwareinstall/processing_libraries.JPG)

Now, in processing, go to _Sketch_ -> _Import Library_ and you should see the IOIO library, apwidgets, and any others that are in your libraries folder.

 ![Importing](http://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/SIKIOsoftwareinstall/importing_libraries.jpg)
