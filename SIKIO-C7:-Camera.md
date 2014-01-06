In this circuit, we take a photograph with your Android's camera when an external button or on screen button is pressed. A Sikio folder is created in the root directory (if it doesn't already exist from C6) of the SD card and the image is saved to a file called image.jpg in that folder.
  

##Circuit Diagram

![C6](https://dlnmh9ip6v2uc.cloudfront.net/tutorialimages/SIKIO/C7.png)


## Code Walkthrough

The code for this sketch has a lot of moving parts: we're accessing the camera, drawing a live preview to the screen, listening for a button press through the IOIO board, acting on the button press to save a picture locally, take that file and upload it to TwitPic, and finally grab the TwitPic URL and post it as a status update to our Twitter timeline.  Whew.

Let's start with the easy stuff. Our IOIOThread class is just setup for a single pushbutton, just like we did in C2.

```java
    DigitalInput button; //our button is a DigitalInput
    int buttonPin = 4; //pin for our button
    boolean buttonVal; //digital in is either 0 OR 1 (true or false)
```

In our `start()` method we open the pin:

```java
    button = ioio.openDigitalInput(buttonPin);
```

In our `run()` method, we read from it:

```java
    buttonVal = button.read();
```

Great.  Now, on to the camera.  You'll notice there's a third tab called 'camera'.  This is a class written by Eric Pavey (AK Eric), who has a number of excellent examples of using Processing in Android mode.  This class comes from a post he did on accessing the camera, and it works great: http://www.akeric.com/blog/?p=1342 

This is a little more complex than we need to get into in depth - read the comments in the code to get a better idea of what's going on.


```java
    /*  CameraSurfaceView class courtesy ofAK Eric (Eric Pavey) http://www.akeric.com/blog/?p=1342 */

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

        //uncomment this section if your code uploads correctly but all you see is a blank/white screen
        /* try {
          cam.setPreviewDisplay(holder);
        } 
        catch (Exception e) {
        } */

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

**One important note:** Some newer cameras require a try/catch statement in order to get the camera preview working properly. There is a code chunk commented out in the `surfaceCreated(SurfaceHolder holder)` method. If you upload code to your phone and all you see is a white or blank screen, try uncommenting that code and uploading again.

On to our main tab.  We need to add a bunch of import statements to get everything we need for the camera preview and file saving to work:

```java
    //Android libraries to make the camera and saving files work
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
```

We also need some global variables for the APWidget button and Camera.

```java
    //make a widget container and 1 button
    APWidgetContainer widgetContainer; 
    APButton tweet;

    // Setup camera globals:
    CameraSurfaceView gCamSurfView;
    // This is the physical image drawn on the screen representing the camera:
    PImage gBuffer;
    Camera cam;
```

In our `setup()` method, we create the widget container which holds the button for taking pictures:

```java
  //create new container for widgets
  widgetContainer = new APWidgetContainer(this); 

  //create new button from x- and y-pos. and label. size determined by text content
  tweet = new APButton(10, 10, "Take Pic"); 

  //place buttons in container
  widgetContainer.addWidget(tweet);
```

In this sketch (after our `setup()` method) we're going to make use of the `onResume()` method of Android to start up our cameraSurfaceView class and set the orientation of our app.

```java
    void onResume() {
      super.onResume();
      println("onResume()!");
      // Set orientation here, before Processing really starts, or it can get angry:
      orientation(LANDSCAPE);

      // Create our 'CameraSurfaceView' object that works the magic:
      gCamSurfView = new CameraSurfaceView(this.getApplicationContext());
    }
```

In our `draw()` loop, all we need to do is listen for our button - if it gets pressed, then start the process of saving it and sending it to twitter.

```java
    void draw() {

      //if our physical button gets pressed, save the image
      if (thread1.buttonVal == false) {
        savePic();
      }
    }
```

When the button is pressed, the savePic() method is called to save the image locally to our Android device.  

```java
    //save image function - saves the current gBuffer to our local storage and passes the filepath url to our upload function
    public void savePic() {
      File root = Environment.getExternalStorageDirectory();
      File photo = new File(root, "image.jpg");
      gBuffer.save(root+"/image.jpg"); 
    }
```

You should now have the ability to use a pushbutton (or any physical trigger) to take a picture from your device's camera and automatically save it to your Android device.  We used a pushbutton, you should also trigger a picture from any sensor. For example, you could create a sketch to take a picture whenever the light in a room turns on by measuring the input of a photoresistor. 

If you would like to get this application working with Twitter, continue to [C8 - Camera+Twitter](https://github.com/sparkfun/SIKIO/wiki/SIKIO-C8:-Camera-Twitter). Otherwise, congratulations on completing the standard SIKIO experiments. Enjoy your continued journey through the world of Android and electronics. Feel free to share your projects with SparkFun.