Below is a list, not in any particular order, with some common problems. 

## Sketch is acting buggy during development. 

If the sketch occasionally doesn't open or crashes during development (i.e. after writing and loading the apk file to your Android); make sure the app on your Android is closed before loading a new app. Goto _Settings_ or _Manage Application_ and force close the app. Then reset the IOIO by powering on and off. Now, try everything again.

Also, when you want to exit and close the app on your Android, hit the back button. To return to your home screen and keep the app running, hit the home button. Sometimes the app just needs to be closed (hit back button) and reopened. 

## Check to see if you have JDK installed

In windows, go to the Add/Remove program list and find your Java install program files. Make sure the java development kit is listed. Mine looks like this:

    Java(TM) SE Development Kit 6 Update 38 (64-bit)

If it's not there, download and install it from from [here](http://www.oracle.com/technetwork/java/javase/downloads/index.html). Do not install the JRE (Java Runtime Environment), be sure install the JDK (Java Development Kit).

## Updating Android SDK

Sometimes you won't see everything listed until you update the 'Android SDK Tools' to the most up to date revision. Also, the Google Android servers can be slow sometimes. If something doesn't download, try it again.

## Processing not detecting your Android

Unplug your Android from your computer and restart Processing. Also, make sure you see your Android device shows up as an Android ADB interface in your device manager. 