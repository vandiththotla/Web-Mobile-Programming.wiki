## Web_Lesson5: Angular
### Name: Vandith Thotla
### Class ID: 40

#### Lesson Overview: 

In this lesson, we are going to discuss the importance of Angular and elements of Angular (components, string interpolation, property binding, event, and two-way data binding, NgModules, and directives)

#### Use Case Description: 

Memory Game: Whenever matching tiles are selected, the user will get a congratulations message. Otherwise, the user will get a chance to try next time.

#### Programming elements:

Angular (components, string interpolation, property binding, event, and two-way data binding, NgModules, and directives)

#### Source Code:

https://umkc.box.com/s/dezpuoxt3sdzl5ug1tlswlu4mbapv94l

Note: Install Node.js and Angular CLI before the class/executing the source code

#### In Class Programming (ICP):

(There is no limit on details and creativity. You can add as many details as you can and create an attractive and interactive web page. The below images are only for reference.)

The Overall front-end design of the ICP-5 is as follows where I've combined a ToDo list with a Countdown Timer for a User-Entered Event. 

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/ICP-5/Documentation/1.JPG?raw=true)

**1. To-do application:**
Develop a basic to-do list application using Angular (not AngularJS)elements which are discussed and used in Use Case

In the To-Do application, when a user enters a task, it is then displayed in the To-Do list with selective options such as 'Completed' and 'Delete' Task (means we can either toggle the task to completed or we can just delete the task itself). 

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/ICP-5/Documentation/2.JPG?raw=true)

**2. Countdown Timer:**
Develop a basic countdown timer application using Angular (not AngularJS)elements which are discussed and used in Use Case. The objective of Countdown Timer is to provide a continuously decrementing display of the months, days, hours, minutes, and seconds to a user-entered event.

In the Countdown Timer (for a user-entered event), here a user selects a particular date and time from the calendar displayed on click and then the timer starts for the specified event.

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/ICP-5/Documentation/3.JPG?raw=true)

If possible, combine both the To-do and Countdown Timer in a single application.

Ans: As I have combined both the questions, below is the code for both of them.

First, I have installed nodejs and angular as mentioned in the class, then created a new project, then a new component 'icp5'. To make angular select this component as default, I have made changes (in index.html & app.component.html) and can be viewed in my ICP-5 source code.

Below is the HTML file where I have given 2 separate forms for timer and to-do in this single file and performs asspecified.  

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/ICP-5/Documentation/4.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/ICP-5/Documentation/5.JPG?raw=true)

Here is the TypeScript file where functions have been declared for each operation such as 
* **saveTodo** (to save the name given in the input as task of To-Do), 
* **saveTimer** (to display the timer for the selected event), 
* **getCountDown** (calculations made here for the timer), 
* **removeTodo** (to delete a To-do task) and 
* **toggleTodoComplete** (toggles the status to completed).

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/ICP-5/Documentation/6.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/ICP-5/Documentation/7.JPG?raw=true)

Below is the CSS File for this ICP.

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/ICP-5/Documentation/8.JPG?raw=true)

