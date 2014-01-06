In this circuit we'll be reading in values from a photocell, and saving the values to a text file stored on your phone. We'll also do a simple little real-time graph of the photocell values.


##Circuit Diagram

![C6](https://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/SIKIO/C6.png)


## Code Walkthrough

Let's start with our IOIO tab.  As before, we need to set up variables for type of pin, the pin number, and the value coming in.

```java
  AnalogInput photo; // Our photocell is an AnalogInput
  int photoPin = 39; // The pin for our potentiometer
  float photoVal; // Input analog values ranging from 0 to 1
```

In our `ioioSetup()` method, we need to open our Pin:

```java
   photo = ioio.openAnalogInput(photoPin);
```

And in our `ioioLoop()` method, we need to read in the value from the photocell into our `photoVal` variable:

```java
   photoVal = photo.read();
```

Back in our main tab, our primary job is to take the value we're getting from our photocell, display it, and if we press a button, write the photocell values collected over a short period of time to text file stored locally on our phone.  You can retrieve the text file by plugging your phone in to your computer and enabling USB storage.  The file should be in a folder called Sikio within the root directory. The file will be called `sensorValues.txt`.

Our first step is to check whether we can access and write to the external storage on our Android device.  We're going to need some String variables to display two boolean variables that display the results of a `checkStorage()` method.  These go at the top of your main tab, above the `setup()` method.

```java
// These variables hold the state of storage device's availability, write access, and logging status. 
String storageAvailable, storageWritable, logStatus;
```

Inside our `setup()` method, we need to call our `checkStorage()` method, which will let us know if we've got the proper access to create and write to a text file on our device. We also create our "log" button and set `logStatus` to "ready".


```java
  //Method that checks whether local storage is accessible and writable
  checkStorage();
  
  // Create a our widget container and place our log button.
  widgetContainer = new APWidgetContainer(this);
  logButton = new APButton(10, 150, "Log Data");
  widgetContainer.addWidget(logButton);
  
  logStatus = "ready"; // Log status is in ready state until button is pressed, purely for display.

```

Down below, after our `draw()` loop, we have the actual code for the `checkStorage()` method. This function checks to see if the removable storage is available and if we can write to it.

```java
public void checkStorage() {

  // Get the readable/writable state of our media storage
  String state = Environment.getExternalStorageState();

  if (Environment.MEDIA_MOUNTED.equals(state)) 
  {
    // We can read and write to files.
    storageAvailable = storageWritable = "true";
  } 
  else if (Environment.MEDIA_MOUNTED_READ_ONLY.equals(state)) 
  {
    // We can only read files.
    storageAvailable = "true";
    storageWritable = "false";
  } 
  else 
  {
    // Something else is wrong. We can neither read nor write to a file.
    storageAvailable = storageWritable = "false";
  }
}
```

In our `draw()` loop, we're going to display the results of our `checkStorage()` method, display a button to start recording values, and draw a line that moves and corresponds to the values we're getting from our photocell.  We've also got another String that will display the status of our data logging.

```java
    void draw() {

      background(#000000);

      stroke(255);
      //draw a line that corresponds to our current sensor reading
      line(xPos, height, xPos, height - (thread1.photoVal * 1000));

      //if the line goes off the screen, start over
      if (xPos >= width) {
        xPos = 0;
      }
      else {
        xPos++;
      }


      text("Accessible: " + s1, 10, 50);
      text("Writable: " + s2, 10, 100);
      text("Status: " + s3, 10, 150);
    }
```

We're using an APWidgets button to control the start of our data logging, so all the action is in our `onClickWidget()` function. Basically, when the button is pressed, we get the root directory of our device, open up a file on it, write our sensor values to it, and close the file when we're done.

```java
    void onClickWidget(APWidget widget) {

      if (widget == start) {

        s3 = "got button press";

        try {
      
          //update status
          s3 = "recording";
       
          //get the external storage directory 
          File root = Environment.getExternalStorageDirectory();
      
          //if we can write to our storage, create a text file, and fire up a BufferedWriter to write to it
          if (root.canWrite()) {
            File sensorValues = new File(root, "sensorValues.txt");
            FileWriter writer = new FileWriter(sensorValues);
            BufferedWriter out = new BufferedWriter(writer);
        
            //just a few seconds worth
            for (int i = 0; i < 100000; i++) {

              //take 1 of every 100, don't need too many values too quickly
              if (i%100 == 0) {
                //write to our text file
                out.write(i + "   " + thread1.photoVal + "\n");
              }
            }
        
            //close our BufferedWriter
            out.close();

            //we're done!
            s3 = "done";
          }
        } 
        catch (IOException e) {
          //let us know if we couldn't log for some reason
          s3 = "execption";
        }
      }
    }
```

If everything worked correctly, you should be able to plug in your device, enable USB storage, and find a 'sensorvalues.txt' file that contains a bunch of readings from your photocell.  For a bonus challenge, try programming a stop button instead of using the for loop.

Continue to [C7 - Camera](https://github.com/sparkfun/SIKIO/wiki/SIKIO-C7:-Camera).