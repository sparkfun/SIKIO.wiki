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

