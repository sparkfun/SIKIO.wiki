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

