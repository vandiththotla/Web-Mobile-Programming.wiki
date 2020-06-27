## Web_Lesson6: REST APIs with Angular
### Name: Vandith Thotla
### Class ID: 40

#### Lesson Overview: 

In this lesson, we are going to discuss routers, services, HTTP and RESTfulAPIsin Angular

#### Use Case Description: 

**Wikipedia Viewer:** A sample webpage which will extract data from Wikipedia and display it to the user based on the request with the help of REST calls

#### Programming elements:

Angular(routers, services, HTTP and RESTfulAPIs)

#### Source Code:
https://umkc.box.com/s/cmh40z248ddutkfedrhtpsvefxn9tt33

#### In Class Programming (ICP):

1. Create an application in Angular which displays nearby restaurants (Hint: Use Foursquare API)

2. Create an application in Angular which displays recipes (Hint: Use EDAMAM API)

If possible, combine both the APIs in a single application. (Given starter code has both together. Change the UI if you are going to use this code)

Note: You must use the Angular (not the AngularJS)

Below is the output/ frontend design for this ICP which is for Food Lovers who want to search for recipes or want to visit a nearby restaurant based on their favorite food. In this ICP, the user to satisfy his/her cravings can search their favorite food with a location and the result will be recipes list and also nearby restaurants list.
 
![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/ICP-6/Documentation/1.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/ICP-6/Documentation/2.JPG?raw=true)

As mentioned in the Lesson Plan, I have combined both the questions into a single application. The source code is already given and I have written logics to acquire the information from APIs (EDAMAM and FOURSQUARE) and also designed my HTML file accordingly. 

Below is the HTML file for the program where 2 input tags given to enter the details (Food name and Location) and 2 div tags for recipe and restaurant lists. 

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/ICP-6/Documentation/3.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/ICP-6/Documentation/4.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/ICP-6/Documentation/5.JPG?raw=true)

The TypeScript file consists of the Get HTTP commands which are used to acquire our necessary information by API urls.

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/ICP-6/Documentation/6.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/ICP-6/Documentation/7.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/ICP-6/Documentation/8.JPG?raw=true)

The CSS file here has all my required styles

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/ICP-6/Documentation/9.JPG?raw=true)

Below are my API keys which I got from EDAMAM and FOURSQUARE APIs

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/ICP-6/Documentation/10.JPG?raw=true)


