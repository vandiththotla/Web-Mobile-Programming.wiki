## Mobile_Lesson6: Speech to Text and Text to Speech
### Name: Vandith Thotla
### Class ID: 40

#### Lesson Overview: 
In this lesson, we are going to discuss speech to text and text to speech applications.

#### Use Case Description: 
Text to speech and speech Recognizer

#### Programming elements:
Speech to Text and Text to Speech

#### Source Code:
https://umkc.box.com/s/qtuzr2vdw5bic4t0ess48trt7yvu4bm4

#### In Class Programming(ICP):
Create a Medical AssistantApplication in the following steps.

1. Use the layout given in the second use case speech to text. 

The basic source code was all given and we are required to follow these steps in order to complete the application.

2. As soon as the app opens, it should say "hello".

So whenever the app is opened or loaded, the assistant should say/display "hello" to the user.

<img src="https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-6/Documentation/01.jpg?raw=true" width="25%">

<img src="https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-6/Documentation/02.jpg?raw=true" width="25%">


3. Then the user clicks on the mic button to say "hello"

Whenever the user clicks on the microphone button, the Google Speech-To-Text gets activated and starts converting the user voice into text. In this, when the user says back "hello", the assistant asks for the user's name.

<img src="https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-6/Documentation/03.jpg?raw=true" width="25%">

<img src="https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-6/Documentation/04.jpg?raw=true" width="25%">


4. Once the user said hello, the app should speak, "what is your name?"

The assistant acquires the user information for "hello" and in return asks for their name.

<img src="https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-6/Documentation/05.jpg?raw=true" width="25%">


5. Then the user clicks on the mic button to say, "My name is" + 'your name'.

When user Taps and Speaks his name in the format mentioned above, The Google Speech-To-Text converts it.

<img src="https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-6/Documentation/06.jpg?raw=true" width="25%">


6. Extract the name of the user and then save it as editor level.

This snippet given is helpful for us to save the name into a String.

Code snippet: 

private SharedPreferences preferences;

private SharedPreferences.Editor editor;

preferences = getSharedPreferences(PREFS,0);

editor = preferences.edit();

editor.putString(NAME,<extracted name>).apply(); //private static final String 

NAME = "name";

7. Also, show the name on the screen. 

Once the name is acquired by the assistant, it displays the user name on the screen.

<img src="https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-6/Documentation/07.jpg?raw=true" width="25%">


8. When the user asks the following questions, appropriate answers should be given: 

Implement any three of these:

I have implemented all of the questions and when asked 
 
Q: I am not feeling good. What should I do? 
A: I can understand. Please tell your symptoms in short.

<img src="https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-6/Documentation/08.jpg?raw=true" width="25%">

<img src="https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-6/Documentation/09.jpg?raw=true" width="25%">

Q: Thank you, my Medical Assistant
A: Thank you too + 'user name' + Take care

<img src="https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-6/Documentation/10.jpg?raw=true" width="25%">

<img src="https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-6/Documentation/11.jpg?raw=true" width="25%">

Q: What time is it? 
A: The time is + 'current time'

<img src="https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-6/Documentation/12.jpg?raw=true" width="25%">

Q: What medicines should I take?
A: I think you have a fever. Please take this medicine.

<img src="https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-6/Documentation/13.jpg?raw=true" width="25%">

Else if any of the input doesn't match the requirements, the following message is displayed.

<img src="https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-6/Documentation/000.jpg?raw=true" width="25%">

Here is the AndroidManifest.xml with the permission to record audio.

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-6/Documentation/14.JPG?raw=true)

The main java file with all the functionalities, from initializing the variables to print the HTML text to the screen. The onInIt function displays hello, whenever the app is loaded, whereas the startvoiceinput displays the google Speech-to-text prompt and starts recognizing the voice, and finally, the last function is to display the text on the screen.

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-6/Documentation/15.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-6/Documentation/16.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-6/Documentation/17.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-6/Documentation/18.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-6/Documentation/19.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-6/Documentation/20.JPG?raw=true)

Below, is the XML file for this application with a Microphone button and a scrollview for the text to display

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-6/Documentation/21.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-6/Documentation/22.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-6/Documentation/23.JPG?raw=true)
