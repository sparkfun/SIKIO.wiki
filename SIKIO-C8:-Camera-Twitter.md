# SIKIO C8: Pushbutton to Camera to Twitter
## Congrats! You've made it past the last circuit in the SIKIO. This circuit will show you how to send a picture from your phone to twitter, all with the push of a (physical) button.

Before any of this will work, you'll need to follow some steps to get proper OAuth credentials from Twitter as well as an API Key from Twitpic.  You'll also need to get the Twitter4j library for Android (http://twitter4j.org/en/index.html#introduction).

Here's what you do (From http://blog.blprnt.com/blog/blprnt/updated-quick-tutorial-processing-twitter)

We need FOUR things to authenticate our sketch: A consumer key & secret, and an access token & secret. You can get all 4 of these things from the twitter developer page.
 
1. Visit https://dev.twitter.com/ and login with your twitter username and password
2. Click on the ‘Create an app’ button at the bottom right
3. Fill out the form that follows – you can use temporary values (like “My awesome test application”) for the first three fields.
4. Once you’ve agreed to the developer terms, you’ll arrive at a page which shows the first two of the four things that we need: the Consumer key and the Consumer secret. Copy and paste these somewhere so you have them ready to access.
5. To get the next two values that we need, click on the button that says ‘Recreate my access token’. Copy and paste those two values (Access token and Access token secret) so that we have all four in the same place.
6. For our sketch, we also need an API key from TwitPic so we can post pictures. To get one, go to http://dev.twitpic.com, click on 'register', and fill out the form to get your API Key.  Save this with the rest of your special stuff at the top of your sketch in the comments, like so (don't use these, they won't work):
 
Consumer key  n432m5b34nm534bn634b5hjg53hjbrhj  
Consumer secret  hs8fwh8f9n8f9y389ry389wnyr89   
Access token  ufn9wnuf903unf832nur89nu3  
Access token secret 1647b26nt87y9nr89nf78d9s8e7f7  
Twitpic API key n3ft6r12t17t637t67tft4fn78t  

And a few last things:
 
7. Download twitter4j-android-2.2.6 from http://twitter4j.org/en/index.html#introduction
8. Import twitter4j-core.jar & twitter4j-media-support-android.jar (you can drag them straight onto your Processing for Android sketch)
9. Make sure your twitter app has read and write permissions. You can do this from your dev.twitter.com applications page.
10. Make sure your Processing for Android sketch has Camera, Internet, and Write External Storage permsissions, and that your phone has a wifi connection.

Got it?  Good.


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

We also need some global variables for our Twitter object, APWidgets button, and Camera.

```java
    //our twitter object
    Twitter twitter;

    //make a widget container and 1 button
    APWidgetContainer widgetContainer; 
    APButton tweet;

    // Setup camera globals:
    CameraSurfaceView gCamSurfView;
    // This is the physical image drawn on the screen representing the camera:
    PImage gBuffer;
    Camera cam;
```

We also need to setup our authentication for twitter, using the info we generated earlier.

```java
    //we need two configuration builders, one for twitter and one for twitpic
    ConfigurationBuilder cb = new ConfigurationBuilder();
    ConfigurationBuilder cb2 = new ConfigurationBuilder();
    String CONS_KEY = "*************************";
    String CONS_SECRET = "*************************************";
    String ACCESS_TOKEN = "*****************************************";
    String ACCESS_SECRET = "****************************************";
    String TWITPIC_KEY = "************************************";
    ImageUpload upload;
```

In our `setup()` method, we're going to fill our ConfigurationBuilders with our info:

```java
    //do our authentications
    cb.setOAuthConsumerKey(CONS_KEY);
    cb.setOAuthConsumerSecret(CONS_SECRET);
    cb.setOAuthAccessToken(ACCESS_TOKEN);
    cb.setOAuthAccessTokenSecret(ACCESS_SECRET);
    cb.setMediaProviderAPIKey(TWITPIC_KEY);

    //build our twitter auth
    twitter = new TwitterFactory(cb.build()).getInstance();

    //do it again for twitpic
    cb2.setOAuthConsumerKey(CONS_KEY);
    cb2.setOAuthConsumerSecret(CONS_SECRET);
    cb2.setOAuthAccessToken(ACCESS_TOKEN);
    cb2.setOAuthAccessTokenSecret(ACCESS_SECRET);
    cb2.setMediaProviderAPIKey(TWITPIC_KEY);

    //build it for twitpic
    upload = new ImageUploadFactory(cb2.build()).getInstance(MediaProvider.TWITPIC); //Use ImageUploadFactory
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

Our first step in sending the pic to twitter is saving the image locally to our Android device.  

```java
    //save image function - saves the current gBuffer to our local storage and passes the filepath url to our upload function
    public void savePic() {
      File root = Environment.getExternalStorageDirectory();
      File photo = new File(root, "image.jpg");
      gBuffer.save(root+"/image.jpg"); 
      try {
        uploadPic(photo);
      } 
      catch (TwitterException te) {
      }
    }
```

Once the image is saved, we call our `uploadPic` function, which sends the photo to TwitPic, grabs the URL it got saved to, and uses that URL in a status update to Twitter.

```java
    //takes local image file on our device and uploads it to TwitPic, then calls our update status funtion which takes the pic and posts it to twitter
    public void uploadPic(File file) throws TwitterException {
      String url = null;
      if (file != null) {
        url = upload.upload(file);
        updateStatus(url);
      }
    }
```

And the last piece is the `updateStatus` function which actually takes the url and posts it to your twitter timeline:

```java
    //take the url of the twitpic image we just uploaded and puts it into a new twitter status update
    public void updateStatus(String url) {

      try {
        Status status = twitter.updateStatus("new pic " + url);
      } 
      catch (TwitterException te) {
      }
    }
```

You should now have the ability to use a pushbutton (or any physical trigger) to take a picture from your device's camera and automatically upload it to twitter.  We used a pushbutton, you should also trigger a picture from any sensor - try setting a threshold on your photocell. 