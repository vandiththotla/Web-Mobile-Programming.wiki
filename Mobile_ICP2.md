## Mobile_Lesson2: Developing food ordering applications for android
### Name: Vandith Thotla
### Class ID: 40

#### Lesson Overview: 
In this lesson, we are going to discuss some basics of Android by working on layouts, views, and intents thereby getting familiarized with the management system. Some elements of Java language are also revisited through ICP.

#### Use Case Description: 
**My Coffee:** Coffee ordering app

#### Programming elements:
Basics of Android (Layouts, Views and Intents)

#### Source Code:
https://umkc.box.com/s/ozrztfw97yhvtf549cdlihjsjbhj3n2a

#### In Class Programming(ICP):
**My Pizza:**
Pizza ordering app

1. Understand the starter code given for ordering coffee and make a simple mobile application to order a pizza with the following requirements. 

a. The main activity should look as below (make suitable changes for the pizza ordering app!). 

b. Add two more options for the toppings. 

c. Create the 'ORDER' and 'SUMMARY' buttons beside each other.

d. When clicked on the 'SUMMARY' button, the summary should display in a new activity in a List View

e. When clicked on 'GO TO ORDER' button, the screen should navigate back to the order screen

f. When clicked on 'ORDER' button, an option to send an email with the summary of the order should be displayed as follows

**Note:** Use Image, Button, Spinner, Checkbox, Radio Views, and Relative/Linear Layouts for completing the task. And include an appropriate icon for the app

An Android Application to order a pizza, using Android Studio as the platform.
First I have downloaded the source code and implemented the functionalities for 3 screens i this application i.e., for the home screen, the main ordering menu and the summary page by using 3 java classes and XML files each.

Below are the output screens for the pizza ordering application.

We can see the installed application with a customized icon and label.

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-2/Documentation/01.jpg?raw=true)

The Starting page for the application with a title and 'Order here' button which redirects to the 2nd screen (Ordering Menu).

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-2/Documentation/02.JPG?raw=true)

The following images are for the ordering a pizza, and 3 buttons below to order, view summary and contact us. 

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-2/Documentation/03.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-2/Documentation/04.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-2/Documentation/05.JPG?raw=true)

Below is the summary page which acquires all the information from what the customer has entered and is displayed here. Also 2 buttons to order or to edit the menu.

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-2/Documentation/06.JPG?raw=true)

When we order the pizza, this application composes a mail to a given mail recipient by acquiring all the summary details.

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-2/Documentation/07.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-2/Documentation/08.JPG?raw=true)

The Contact button in the ordering menu will copy the phone number to the clipboard of the phone app.

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-2/Documentation/09.JPG?raw=true)

I have added a popup message when the customer name is empty or selects less than 1 pizza or selects more than 15 pizzas.

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-2/Documentation/10.png?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-2/Documentation/11.png?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-2/Documentation/12.png?raw=true)

The manifest file consists of the label and icon and all the activities are mentioned as well.

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-2/Documentation/13.JPG?raw=true)

The 3 java classes are mentioned below, in the first class (StartingPage.java), it just consists of a function which takes you to the ordering menu (which is called when the button is clicked). The second class (OrderingMenuPage.java) has all the functionalities from the base price to the spinner class functions. In the third class(SummaryPage.java), the summaryTxt is appended and has a function which takes back to the ordering menu.

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-2/Documentation/14.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-2/Documentation/15.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-2/Documentation/16.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-2/Documentation/17.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-2/Documentation/18.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-2/Documentation/19.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-2/Documentation/20.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-2/Documentation/21.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-2/Documentation/22.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-2/Documentation/23.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-2/Documentation/24.JPG?raw=true)

These 3 XML files corresponding to the 3 screens with a relative layout has all the elements required.

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-2/Documentation/25.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-2/Documentation/26.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-2/Documentation/27.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-2/Documentation/28.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-2/Documentation/29.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-2/Documentation/30.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-2/Documentation/31.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-2/Documentation/32.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-2/Documentation/33.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-2/Documentation/34.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-2/Documentation/35.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-2/Documentation/36.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-2/Documentation/37.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-2/Documentation/38.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-2/Documentation/39.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-2/Documentation/40.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-2/Documentation/41.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-2/Documentation/42.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-2/Documentation/43.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-2/Documentation/44.JPG?raw=true)
