
## Mobile Lesson5: Working with SQLite and Firebase
### Name: Vandith Thotla
### Class ID: 40

#### Lesson Overview: 
In this lesson, we are going to discuss SQLite and Firebase databases.

#### Use Case Description: 
1. Employee/Employer with SQLite
2. Signup/Signing with Firebase

#### Programming elements:
SQLite, Firebase and CRUD operations in both databases

#### Source Code:
https://umkc.box.com/s/v8urrj1lzmbo4vm4ldxhf3ilkkqdegel

#### In Class Programming(ICP):
**SQLite:**

1. Open the use case SQLite provided in the source code and understand how the control flows from source code to UI
2. Add the following functionality to the app:
* deleting employee or employer details
* Updating employee details

SQLite is a database management system, this ICP's about the basic usage of this database feature. The basic source code was given and functionalities such as Delete and Update need to be implemented. This program has 2 sides, one for Employer, another for Employee. The Employer's details contain Company name, Company description, and Founded Date, whereas the Employee details contain their name, DOB, Job Role, and joining date. 

Coming to the output screens, Here's the installed application along with the Main screen consisting of 2 buttons for Employer and Employee which redirects to their respective edit/view page

<img src="https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-5/Documentation/01.JPG?raw=true" width="25%">

<img src="https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-5/Documentation/02.JPG?raw=true" width="25%">

In the Employer (company) details, I have added these new functionalities (Update and Delete)

<img src="https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-5/Documentation/03.JPG?raw=true" width="25%">

<img src="https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-5/Documentation/04.JPG?raw=true" width="25%">

<img src="https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-5/Documentation/05.JPG?raw=true" width="25%">

In the Employee Details as well these new functionalities are added.

<img src="https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-5/Documentation/06.JPG?raw=true" width="25%">

<img src="https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-5/Documentation/07.JPG?raw=true" width="25%">

User needs to Save the details and can also update them, the search button when clicked displays the details below

<img src="https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-5/Documentation/08.JPG?raw=true" width="25%">

<img src="https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-5/Documentation/09.JPG?raw=true" width="25%">

These are the Java Classes (EmployerActivity, EmployeeActivity) with the added functionalities(update and delete).

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-5/Documentation/24.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-5/Documentation/25.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-5/Documentation/26.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-5/Documentation/27.JPG?raw=true)


**Firebase:**

1. Open the use case 'Firebase' provided in source code and understand how the control flows from source code to UI
2. Add ANY ONE OF THE following functionalities to the app:

* Log out 
* Delete feature

Firebase is a platform for web/mobile designing, in this part of ICP we are asked to add the functionalities for either logout or Delete to the given source code. I have added a logout button that redirects from the home screen to the login screen.

Coming to the output screens, Here's the installed application along with the Welcome screen consisting of 2 buttons for Sign-up and Sign-in. New users should click the Sign-Up button whereas the existing users can just login using their credentials. 

<img src="https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-5/Documentation/10.JPG?raw=true" width="25%">

<img src="https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-5/Documentation/11.JPG?raw=true" width="25%">

Here is the Sign-up screen, where the user needs to enter these details mentioned in the input fields.

<img src="https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-5/Documentation/12.JPG?raw=true" width="25%">

<img src="https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-5/Documentation/13.JPG?raw=true" width="25%">

The user can also add a profile picture by either taking a picture (which opens the camera) or can choose from the local.

<img src="https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-5/Documentation/14.JPG?raw=true" width="25%">

<img src="https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-5/Documentation/15.JPG?raw=true" width="25%">

<img src="https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-5/Documentation/16.JPG?raw=true" width="25%">

<img src="https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-5/Documentation/17.JPG?raw=true" width="25%">

Once creating an account, the credentials are saved in the firebase and the user is redirected to the login screen.

<img src="https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-5/Documentation/18.JPG?raw=true" width="25%">

<img src="https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-5/Documentation/19.JPG?raw=true" width="25%">

After successful login, this is the screen displayed where the input fields take name and number and displays above when saved. I have added a logout button here which takes back to the login screen

<img src="https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-5/Documentation/20.JPG?raw=true" width="25%">

<img src="https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-5/Documentation/21.JPG?raw=true" width="25%">

<img src="https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-5/Documentation/22.JPG?raw=true" width="25%">

<img src="https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-5/Documentation/23.JPG?raw=true" width="25%">

Java Code for the logout button.

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-5/Documentation/28.JPG?raw=true)

**OPTIONAL Work:** As the app has google-services.json from another user having an unpaid account, try to create one for yourself and update it with your console copy. Remember that for firebase package name at console UI and in your android project need to be the same and hence require extra effort.

I have changed the json file and added my firebase account to display the credentials of all the users creating an account.  

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-5/Documentation/29.JPG?raw=true)




