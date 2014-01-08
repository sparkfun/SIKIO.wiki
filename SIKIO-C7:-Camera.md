In this circuit, we take a photograph with your Android's camera when an external button or on screen button is pressed. A Sikio folder is created in the root directory (if it doesn't already exist from C6) of the SD card and the image is saved to a file called image.jpg in that folder.
  

##Circuit Diagram

![C7](https://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/SIKIO/C7_Schematic-white.jpg)

## Code Walkthrough

The code for this sketch has a lot of moving parts: we're accessing the camera, drawing a live preview to the screen, listening for a button press through the IOIO board, and acting on the button press to save a picture locally. Whew.

Let's start with the easy stuff. Our IOIO tab is just setup for a single pushbutton, just like we did in C2.

```java
DigitalInput button; // Declare button as DigitalInput
int buttonPin = 8; // Use pin 8 for our button
boolean buttonVal; // Button value is digital, either 0 OR 1 (true or false)
```

In our `ioioSetup()` method, we open the pin:

```java
  button = ioio.openDigitalInput(buttonPin);
```

In our `ioioLoop()` method, we read from it and put the value into the variable `buttonVal`:

```java
    buttonVal = button.read();
```

Great.  Now, on to the camera.  You'll notice there's a third tab called 'Camera'.  This is a class written by Eric Pavey (AK Eric), who has a number of excellent examples of using Processing in Android mode.  This class comes from a post he did on accessing the camera, and it works great: http://www.akeric.com/blog/?p=1342 

This is a lot more complex than we need to get into in depth. There is no real need to understand this code if you just want to make another application that takes a photograph like we do here. If you really want, feel free to dig in and read the comments in the following code to get a better idea of what's going on. Check out Eric Pavey's site as well for additional resources.


```java
/*  CameraSurfaceView class courtesy of AK Eric (Eric Pavey) http://www.akeric.com/blog/?p=1342 */

class CameraSurfaceView extends SurfaceView implements SurfaceHolder.Callback, Camera.PreviewCallback {
  // Object that accesses the camera, and updates our image data
  // Using ideas pulled from 'Android Wireless Application Development', page 340

  SurfaceHolder mHolder;
  Camera cam = null;
  Camera.Size prevSize;
  Boolean inPreview = false;

  // SurfaceView Constructor:  : ---------------------------------------------------
  CameraSurfaceView(Context context) {
    super(context);
    // Processing PApplets come with their own SurfaceView object which can be accessed
    // directly via its object name, 'surfaceView', or via the below function:
    // mHolder = surfaceView.getHolder();
    mHolder = getSurfaceHolder();
    // Add this object as a callback:
    mHolder.addCallback(this);
  }

  // SurfaceHolder.Callback stuff: ------------------------------------------------------
  void surfaceCreated (SurfaceHolder holder) {
    // When the SurfaceHolder is created, create our camera, and register our
    // camera's preview callback, which will fire on each frame of preview:
    cam = Camera.open();
    cam.setPreviewCallback(this);
    
   
   // Try commenting this section if your code uploads correctly but all you see is a blank/white screen
   try {
      cam.setPreviewDisplay(holder);
    } 
    catch (Exception e) {
    }
    // end of section to comment

    Camera.Parameters parameters = cam.getParameters();
    // Find our preview size, and init our global PImage:
    prevSize = parameters.getPreviewSize();
    gBuffer = createImage(prevSize.width, prevSize.height, RGB);
  }  

  void surfaceChanged(SurfaceHolder holder, int format, int w, int h) {
    // Start our camera previewing:
    cam.startPreview();
    inPreview = true;
    
  }

  void surfaceDestroyed (SurfaceHolder holder) {
    // Give the cam back to the phone:
    cam.stopPreview();
    cam.release();
    cam = null;
    inPreview = false;
  }

  //  Camera.PreviewCallback stuff: ------------------------------------------------------
  void onPreviewFrame(byte[] data, Camera cam) {
    // This is called every frame of the preview.  Update our global PImage.
    gBuffer.loadPixels();
    // Decode our camera byte data into RGB data:
    decodeYUV420SP(gBuffer.pixels, data, prevSize.width, prevSize.height);
    gBuffer.updatePixels();
    // Draw to screen:
    image(gBuffer, 0, 0);
  }

  //  Byte decoder : ---------------------------------------------------------------------
  void decodeYUV420SP(int[] rgb, byte[] yuv420sp, int width, int height) {
    // Pulled directly from:
    // http://ketai.googlecode.com/svn/trunk/ketai/src/edu/uic/ketai/inputService/KetaiCamera.java
    final int frameSize = width * height;

    for (int j = 0, yp = 0; j < height; j++) {       
      int uvp = frameSize + (j >> 1) * width, u = 0, v = 0;
      for (int i = 0; i < width; i++, yp++) {
        int y = (0xff & ((int) yuv420sp[yp])) - 16;
        if (y < 0)
          y = 0;
        if ((i & 1) == 0) {
          v = (0xff & yuv420sp[uvp++]) - 128;
          u = (0xff & yuv420sp[uvp++]) - 128;
        }

        int y1192 = 1192 * y;
        int r = (y1192 + 1634 * v);
        int g = (y1192 - 833 * v - 400 * u);
        int b = (y1192 + 2066 * u);

        if (r < 0)
          r = 0;
        else if (r > 262143)
          r = 262143;
        if (g < 0)
          g = 0;
        else if (g > 262143)
          g = 262143;
        if (b < 0)
          b = 0;
        else if (b > 262143)
          b = 262143;

        rgb[yp] = 0xff000000 | ((r << 6) & 0xff0000) | ((g >> 2) & 0xff00) | ((b >> 10) & 0xff);
      }
    }
  }
}
```

**One important note:** Some newer cameras require a try/catch statement in order to get the camera preview working properly. There is a code chunk that is uncommented out in the `surfaceCreated(SurfaceHolder holder)` method. If you upload code to your phone and all you see is a white or blank screen or it just fails to work, try commenting that code and uploading again.

On to our main tab.  We need to add a bunch of import statements to get everything we need for the camera preview and file saving to work:

```java
// Android libraries for using the camera and saving files.
import android.content.Context;
import android.hardware.Camera;
import android.hardware.Camera.PreviewCallback;
import android.view.SurfaceHolder;
import android.view.SurfaceHolder.Callback;
import android.view.SurfaceView;
import android.view.Surface;
import android.os.*;
import java.io.File;
import java.io.FileOutputStream;
import android.content.Intent;
import android.net.Uri;
```

We also need some global variables for the APWidget button and Camera.

```java
// Make a widget container and the 'take picture' button
APWidgetContainer widgetContainer; 
APButton photoButton;

// Camera globals:
CameraSurfaceView gCamSurfView;
PImage gBuffer; // Physical image drawn on screen representing the camera
Camera cam;
```

In our `setup()` method, we create the widget container which holds the button for taking pictures:

```java
  // Create new container for the button
  widgetContainer = new APWidgetContainer(this); 

  // Create new button at x and y pos with label. Size determined by text content
  photoButton = new APButton(10, 10, "Take Pic"); 

  // Place buttons in container
  widgetContainer.addWidget(photoButton);
```

In this sketch (after our `setup()` method) we're going to make use of the `onResume()` method of Android to start up our cameraSurfaceView class needed for getting access to the camera and displaying it on screen.

```java
void onResume() 
{
  super.onResume();
  
  // Create our 'CameraSurfaceView' object that works the magic:
  gCamSurfView = new CameraSurfaceView(this.getApplicationContext());
}
```

In our `draw()` loop, all we need to do is listen for our button - if it gets pressed, then start the process of saving it and sending it to twitter.

```java
void draw() 
{
  // If our physical button gets pressed, save the image
  if (buttonVal == false) 
  {
    savePic();
  }
}

```

When the button is pressed, the savePic() method is called to save the image locally to our Android device.  

```java
// Save image function - saves the current gBuffer to our local storage
public void savePic() 
{
  // Create a Sikio folder if it's not present
  File folder = new File("/sdcard/Sikio/");
  folder.mkdirs();
  
  // Delete old image if present
  File photo = new File("/sdcard/Sikio/image.jpg");
  photo.delete();

  // Get the SD card's root directory
  String root = Environment.getExternalStorageDirectory().getPath();

  // Save the image to the Sikio folder
  gBuffer.save(root + "/Sikio/image.jpg");
  
  // Update the Android's file system so that the file will be shown 
  // when the Android is plugged back into the computer (without restarting the device)
  sendBroadcast(new Intent(Intent.ACTION_MEDIA_MOUNTED, Uri.parse("file://" + root + "/Sikio/")));
}
```

You should now have the ability to use a pushbutton (or any physical trigger) and onscreen button to take a picture from your device's camera and automatically save it to your Android device.  We used a pushbutton, but you could also trigger a picture from any sensor. For example, you could create a sketch to take a picture whenever the light in a room turns on by measuring the input of a photoresistor. 

If you would like to get this application working with Twitter, continue to [C8 - Camera+Twitter](https://github.com/sparkfun/SIKIO/wiki/SIKIO-C8:-Camera-Twitter). 

Otherwise, congratulations on completing the standard SIKIO experiments! Enjoy your continued journey through the world of Android and electronics. Feel free to share your projects with SparkFun.