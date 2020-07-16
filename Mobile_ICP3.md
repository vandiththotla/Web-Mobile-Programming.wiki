## Mobile_Lesson3: Developing earthquake information applications for android
### Name: Vandith Thotla
### Class ID: 40

#### Lesson Overview: 
This lesson helps in understanding some important aspects of android such as fetching JSON data from APIs, parsing the JSON data, handling errors, using the Async Task Class and some Java elements along with usage of List View.

#### Use Case Description: 
**Earthquake Info App:** Displaying the recent earthquake information

#### Programming elements:
RESTful Services, List View,Adapter,Recycling, Multi-Threading and Async Task

#### Source Code:
https://umkc.box.com/s/o74fmkqyxbyr3kvlwuh7a9br3fqkk09d

#### In Class Programming(ICP):
**Earthquake Info App:** Create a mobile application with the following requirements.

1. The main activity should be a list of earthquakes.

2. On clicking any item Earthquake, the user must be directed to the webpage of USGS which contains further information about the earthquake in the web browser. 

3. Follow all the three TODO instructions in the **QueryUtils.java** file and two more TODO instructions in the **EarthquakeActivity.java** file and **AndroidManifest.xml** to complete the functionality.

#### API endpoint: 
https://earthquake.usgs.gov/fdsnws/event/1/

Below are the output screens for the Earthquake Info Application where all the recent reported incidents are listed and each item in the list, when clicked, redirects to the USGS website (of that incident) in a browser.

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-3/Documentation/001.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-3/Documentation/002.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-3/Documentation/003.JPG?raw=true)

**To-Do 1:** Making a GET request by creating a URL from the requestUrl string.

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-3/Documentation/005.JPG?raw=true)

**To-Do 2:** Reading from the Url Connection and then store it as a string named as jsonResponse by using Buffered Reader to get the input.

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-3/Documentation/006.JPG?raw=true)

**To-Do 3:** Now Converting the obtained String into a Json Object by parsing the jsonResponse string into JSONObject, to extract the values of "mag" (magnitude), "place"(location), "time", "url" for every earthquake.
Correspondingly creating the Earthquake objects and adding each object of the earthquake to the list(i.e., earthquakes) and finally returning them.

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-3/Documentation/007.JPG?raw=true)

**To-Do 4:** To view the earthquake URI by creating a new intent (Action View) and then sending the intent to launch a new activity.

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-3/Documentation/008.JPG?raw=true)

**To-Do 5:** Finally adding the internet permissions in AndroidManifest.xml file.

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-3/Documentation/004.JPG?raw=true)



