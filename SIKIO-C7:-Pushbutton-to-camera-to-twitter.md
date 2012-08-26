# SIKIO C7: Pushbutton to Camera to Twitter
## Congrats! You've made it to the last circuit in the SIKIO. This circuit will show you how to send a picture from your phone to twitter, all with the push of a (physical) button.

Before any of this will work, you'll need to follow some steps to get proper OAuth credentials from Twitter as well as an API Key from Twitpic.  You'll also need to get the Twitter4j library for Android.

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
8. Import twitter4j-core.jar & twitter4j-media-support-android.jar (you can drag them straight onto your sketch)
9. Make sure your twitter app has read and write permissions. You can do this from your dev.twitter.com applications page.
10. Make sure your Processing for Android sketch has Camera, Internet, and Write External Storage permsissions, and that your phone has a wifi connection.

Got it?  Good.

## Code Walkthrough

 