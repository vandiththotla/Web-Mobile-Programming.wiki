## Web_Lesson7: MEAN Stack
### Name: Vandith Thotla
### Class ID: 40

#### Lesson Overview: 
In this lesson, we are going to discuss MongoDB, Express.js, NodeJS, and MEAN stack.

#### Use Case Description: 
#### Library Management System: 
The user can add and view the books from the collection of books in the library.

#### Programming elements:
MongoDB, Express.js, Node.jsand MEAN stack

#### Source Code:
https://umkc.box.com/s/krfazbaxrjs08uqvh8gclejxgpauku22

#### Instructions to execute Source Code: 
LibraryManagementSystem

Step1: Start the Mongo Server(Refer Installation PPT)

Step2: Install node modules (command: 'npm install')

Step3: Start node server (command: 'npm run start')

Step4: Navigate to localhost (http://localhost:3000/) to display and interact with the application

#### In Class Programming(ICP):

In the above use case, implement update and delete functionality (user should able to update the book details and delete the book from the database)

Note: Change the UI if you are going to use the given code

*BASIC SOURCE CODE HAS BEEN GIVEN IN THE CLASS AND APPROPRIATE CHANGES HAVE BEEN MADE*

The front-end (User Interface) of this ICP, about Library Management System, running on localhost using Angular. In this, the user has an interface where they can give details for the books. After creating/ entering new book details, they can either edit the book details or can delete it completely.

The main page below consists few of the main details of the book and are displayed as a table.

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/ICP-7/Documentation/01.JPG?raw=true)

Here a book consists of the following details:
* ISBN
* Author name
* Book name / Topic
* Description for the book
* Book Edition
* Publisher Name
* Year of Publish

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/ICP-7/Documentation/02.JPG?raw=true)

Complete details of the book can be displayed when the user clicks on an individual book from the main screen, with Book Name as the heading, Description as the subtitle, and the rest of the details below.

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/ICP-7/Documentation/03.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/ICP-7/Documentation/04.JPG?raw=true)

The user can also edit the details 

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/ICP-7/Documentation/05.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/ICP-7/Documentation/06.JPG?raw=true)

The book.component is the main screen that displays the main details of the book. The user can either create another book or can view the complete details of the book.

Below is the HTML file for book.component with a header, a button to create a new book, and a table to view existing books.

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/ICP-7/Documentation/07.JPG?raw=true)

This is the TypeScript file for book.component

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/ICP-7/Documentation/08.JPG?raw=true)

The book-create.component is the part where the user can enter details for the book to be created. The user can only save the details when all the fields are given.

Below is the HTML file for book-create.component with a header, a button to go back to the main screen, the form tag where inputs can be given and lastly a save button.

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/ICP-7/Documentation/09.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/ICP-7/Documentation/10.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/ICP-7/Documentation/11.JPG?raw=true)

This is the TypeScript file for book-create.component

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/ICP-7/Documentation/12.JPG?raw=true)

The book-detail.component is the part where the user can view the details for the book. The user can edit the details or can delete the book.

Below is the HTML file for book-detail.component with a header, a button to go back to the main screen, the dl tag where the details are displayed.

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/ICP-7/Documentation/13.JPG?raw=true)

This is the TypeScript file for book-detail.component

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/ICP-7/Documentation/14.JPG?raw=true)

The book-edit.component is the same as the create part where the user can edit the details for the book.

Below is the HTML file for book-edit.component with a header, a button to go back to the main screen, the form tag where the change in details are entered and a save button.

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/ICP-7/Documentation/15.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/ICP-7/Documentation/16.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/ICP-7/Documentation/17.JPG?raw=true)

This is the TypeScript file for book-edit.component

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/ICP-7/Documentation/18.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/ICP-7/Documentation/19.JPG?raw=true)

Below is the default HTML (index.html) which is redirected to the component using app-root and the background image is applied. 

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/ICP-7/Documentation/20.JPG?raw=true)

book.js in the routes folder already has the all functions where I have just added Update and Delete.  

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/ICP-7/Documentation/21.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/ICP-7/Documentation/22.JPG?raw=true)

Book.js from the Models folder has the book schema. As I have added an extra field 'Edition', I added it to the Schema here.

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/ICP-7/Documentation/23.JPG?raw=true)

MongoDB used here as the Database to store the details given for each book.

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/ICP-7/Documentation/24.JPG?raw=true)

Below are all the CSS (Cascading Style Sheets) for book.component, book-create.component, book-detail-component, and book-detail.component.

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/ICP-7/Documentation/25.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/ICP-7/Documentation/26.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/ICP-7/Documentation/27.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/ICP-7/Documentation/28.JPG?raw=true)