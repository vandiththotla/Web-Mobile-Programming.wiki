## Mobile_Lesson1: Developing simple login applications for Android
### Name: Vandith Thotla
### Class ID: 40

#### Lesson Overview: 
Android is a mobile platform/OS that uses a modified version of the Linux kernel. It was initially developed by Android Inc., a firm later purchased by Google. It allows developers to write managed code in the Java language, controlling the device via Google-developed Java libraries. Today, we will learn how to create, build, run and debug 
a program in Android Studio.

#### Use Case Description: 
Hello World program for Android OS

#### Programming elements:
Basics of Android (Activity)

#### Source Code:
https://umkc.box.com/s/gdhkllxu7dxu8nwgimqg1l3h42n2oyd8

#### In Class Programming(ICP):
#### Simple Login: 
Create a basic login application

Understand the starter code given for text view, button view and make a simple login application with the following requirements.

a. The main activity should look as below (make suitable changes to the login app!).

b. Create the 'LOGIN' button in login screen

c. When clicked on 'LOGIN' button, the screen should navigate to welcome screen if the login credentials are valid otherwise app should display an appropriate message to the user  

d. Create the 'LOGOUT' button in welcome screen

e. When clicked on 'LOGOUT' button, the screen should navigate to login screen

**(The basic starter code has already given in the class)**

An Android Application for a simple login page, using Android Studio as the platform where the user needs to enter a valid username and password in order to get redirected to the welcome screen. 

First I have downloaded the source code and implemented the functionalities for both screens i.e., for the login screen and the welcome screen by using 2 java classes.

The 2 java classes are mentioned below, in the first class (MainActivity.java), I have initialized few variables including a flag and the variables are assigned with the values from the id's in the XML file. Then the 'if' loops indicate that if the username and password entered by the user and fetched through the XML file matches with the given values then I'm toggling the flag.
If the flag isn't toggled then an appropriate text message is displayed else it redirects to the Welcome Page.

![](https://raw.githubusercontent.com/thotla-vandith/Web-Mobile-Programming/master/Mobile%20ICP-1/Documentation/1.JPG)

![](https://raw.githubusercontent.com/thotla-vandith/Web-Mobile-Programming/master/Mobile%20ICP-1/Documentation/2.JPG)

In this java class (WelcomePage.java) which is much similar to the first one has a logout button referred from the XML file and redirects to the login screen when clicked.

![](https://raw.githubusercontent.com/thotla-vandith/Web-Mobile-Programming/master/Mobile%20ICP-1/Documentation/3.JPG)

In the AndroidManifest XML file below we need to mention all the activities which are functioning including the MainActivity (I have added the welcomepage activity in here). The INTERNET permissions here ensures for a social login to the application. And also made changes to the logo and label.

![](https://raw.githubusercontent.com/thotla-vandith/Web-Mobile-Programming/master/Mobile%20ICP-1/Documentation/4.JPG)

**Output:**

I have created a virtual device (Pixel 3 Mobile) as I don't have a physical android device.
The apk file is been added to the virtual device as shown below after the application is build and run successfully.

![](https://raw.githubusercontent.com/thotla-vandith/Web-Mobile-Programming/master/Mobile%20ICP-1/Documentation/5.JPG)

Below is the login screen with all the required specifications.

![](https://raw.githubusercontent.com/thotla-vandith/Web-Mobile-Programming/master/Mobile%20ICP-1/Documentation/6.JPG)

![](https://raw.githubusercontent.com/thotla-vandith/Web-Mobile-Programming/master/Mobile%20ICP-1/Documentation/7.JPG)

Here is the welcome page and is displayed when user enters the valid credentials.

![](https://raw.githubusercontent.com/thotla-vandith/Web-Mobile-Programming/master/Mobile%20ICP-1/Documentation/8.JPG)

When the logout button above ( in the welcome page) is clicked, it is then redirected to the login page.

![](https://raw.githubusercontent.com/thotla-vandith/Web-Mobile-Programming/master/Mobile%20ICP-1/Documentation/9.JPG)

Whenever the user enters invalid credentials then a text message is appeared indicating an incorrect username or password.

![](https://raw.githubusercontent.com/thotla-vandith/Web-Mobile-Programming/master/Mobile%20ICP-1/Documentation/10.JPG)

Here are the XML files for this application where the UI has been designed, also made this application into a constraint layout. A background image is also be added from the local.

![](https://raw.githubusercontent.com/thotla-vandith/Web-Mobile-Programming/master/Mobile%20ICP-1/Documentation/11.JPG)

![](https://raw.githubusercontent.com/thotla-vandith/Web-Mobile-Programming/master/Mobile%20ICP-1/Documentation/12.JPG)

![](https://raw.githubusercontent.com/thotla-vandith/Web-Mobile-Programming/master/Mobile%20ICP-1/Documentation/13.JPG)

![](https://raw.githubusercontent.com/thotla-vandith/Web-Mobile-Programming/master/Mobile%20ICP-1/Documentation/14.JPG)

![](https://raw.githubusercontent.com/thotla-vandith/Web-Mobile-Programming/master/Mobile%20ICP-1/Documentation/15.JPG)

![](https://raw.githubusercontent.com/thotla-vandith/Web-Mobile-Programming/master/Mobile%20ICP-1/Documentation/16.JPG)