In this lab I was assigned to create an app that will use a database, sensor and API in Android Studio. 

My app is set up to ask you to log in, if you don't have an account you can either create one to the apps firebase database or you can use the google API to sign in with your google account. After signing into the app it will open a camera. The app was designed to be similar to Snapchat but allow for you to send the photo through your google account to someone who may not own the app. Although with the time constraints I was given I was unable to create the send to email part of the app.

![](https://github.com/Schmidty88/Android-Lab-4/blob/master/Documentation/lab4Android/MainLayout.PNG)

The above photo shows what the app would look like if the firebase code didn't crash on start up. The code does give no errors and properly connected to my firebase data but will not run.

Below I will show you the firebase app code and how it was created.

This is where all the button and textViews will be set so that they can be called latter on.

![](https://github.com/Schmidty88/Android-Lab-4/blob/master/Documentation/lab4Android/firebase.PNG)

Here we have the firebase signup this uses the onClickListener and auth firebase to run and create a username and password 

![](https://github.com/Schmidty88/Android-Lab-4/blob/master/Documentation/lab4Android/firebaseSignup.PNG)

Here is the login part this is where we will get a username and password then check the Auth to make sure it is in the database if its in the database we can login if not it will prompt the user to change their username or password

![](https://github.com/Schmidty88/Android-Lab-4/blob/master/Documentation/lab4Android/firebaselogin.PNG)

If you forget your password this will allow you to go through and reset it by entering your email and sending the email entered a password reset for the firebase database.

https://github.com/Schmidty88/Android-Lab-4/blob/master/Documentation/lab4Android/firebaseReset.PNG

Lastly I am showing all the string that were needed to create the firebase data. 

![](https://github.com/Schmidty88/Android-Lab-4/blob/master/Documentation/lab4Android/firebaseStrings.PNG)

The Google API is similar to firebase where you have to go to google and create a new app then link it to your app that you are creating. 
The image below shows the google API is being created and what it is checking for. Then below that is the Google API and Camera calling.

![](https://github.com/Schmidty88/Android-Lab-4/blob/master/Documentation/lab4Android/GoogleSignIn.PNG)

![](https://github.com/Schmidty88/Android-Lab-4/blob/master/Documentation/lab4Android/Calling.PNG)

Lastly I will show what it looks like after logging into the app with the google API or firebase login.

![](https://github.com/Schmidty88/Android-Lab-4/blob/master/Documentation/lab4Android/camera.PNG)


In conclusion this has been my app for Lab 4. 


