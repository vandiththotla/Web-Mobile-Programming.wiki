## Mobile_Lesson4: Accessing the hardware components of the Androidsystem
### Name: Vandith Thotla
### Class ID: 40

#### Lesson Overview: 
In this lesson, we will learn how to access the different components of the Android system such as the camera, location, and sensors. These can be incorporated in any apps to add more features in addition to apps that are built entirely on these components.

#### Use Case Description: 
**Android Hardware:** Maps, Camera, Audio, Storage

#### Programming elements:
Accessing the different hardware components of the Android system(location, camera, microphone, Accelerometer, Gyroscope)

#### Source Code:
https://umkc.box.com/s/ueml3igkextm23r9ranufk44cjk9p5ie

#### In Class Programming(ICP):

Basic source code was already provided in the link above.

In this application, we are accessing the Hardware elements of an Android phone, i.e., GPS, Camera, Microphone, and Storage. So these are the four elements to be implemented in this ICP. The output screens for the installed APK and the Main Menu with 4 buttons to perform four of these activities can be seen below.

<img src="https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-4/Documentation/01.jpg?raw=true" width="25%">

<img src="https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-4/Documentation/02.jpg?raw=true" width="25%">

Here are the AndroidManifest XML and the MainActivity Java class where all permissions are given in the manifest also the API key for the location is mentioned while the java file consists of the 4 functions for onClick for the 4 respective buttons in the activity_main XML file. 

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-4/Documentation/16.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-4/Documentation/17.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-4/Documentation/18.JPG?raw=true)


**1. Google Maps:**

a. Modify the LocationActivityclass to display the user's current location with a marker on the map

b. Hint: Use Location service and Geocoder classes to complete the task

c. Reference: https://developers.google.com/maps/documentation/android-api/current-place-tutorial

When the user clicks the button "WHERE AM I?" they will be redirected to this screen displaying their current location with a marker.

<img src="https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-4/Documentation/03.jpg?raw=true" width="25%">

Here is the Java file (GmapsActivity) to display the current location by using permissions mentioned in the manifest i.e., ACCESS_FINE_LOCATION and ACCESS_COARSE_LOCATION. 

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-4/Documentation/19.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-4/Documentation/20.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-4/Documentation/21.JPG?raw=true)


**2. Camera:**
Modify the CameraActivityclass to capture the image

When the user clicks the button "CAPTURE THE MOMENT !", they will be redirected to this screen and when the button Open Cameras is clicked will open the camera app and can capture image. The captured image will also be displayed below the open camera button.
 
<img src="https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-4/Documentation/04.jpg?raw=true" width="25%">

<img src="https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-4/Documentation/05.jpg?raw=true" width="25%">

<img src="https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-4/Documentation/06.jpg?raw=true" width="25%">

<img src="https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-4/Documentation/07.jpg?raw=true" width="25%">

Here is the Java file for camera (CamActivity), where the intent ACTION_IMAGE_CAPTURE is required to take photos.

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-4/Documentation/22.JPG?raw=true)


**3. Audio (microphone):** Modify the AudioRecordingActivityclass to record and reply the audio

When the user clicks the button "WANNA SING A SONG ?", they will be redirected to this screen consisting of four buttons. The first one to Start recording, second to stop the recording, third to play the recorded audio, and fourth to stop the playing audio.

<img src="https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-4/Documentation/08.jpg?raw=true" width="25%">

<img src="https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-4/Documentation/09.jpg?raw=true" width="25%">

<img src="https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-4/Documentation/10.jpg?raw=true" width="25%">

Here is the Java file for Audio Recording (AudioRecActivity), where the intent RECORD_AUDIO is used to access the microphone. We save the audio and to make it unique, timestamp is mentioned in the audio file name.

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-4/Documentation/23.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-4/Documentation/24.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-4/Documentation/25.JPG?raw=true)


**4. Storage:** Modify the StorageActivityclass to store and display the stored text

When the user clicks the button "KEEP NOTES !", they will be redirected to this screen where user can keep notes. Here the user needs to enter and save a text and then load it to display below. The user can add notes which will be appended to the previous text.

<img src="https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-4/Documentation/11.jpg?raw=true" width="25%">

<img src="https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-4/Documentation/12.jpg?raw=true" width="25%">

<img src="https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-4/Documentation/13.jpg?raw=true" width="25%">

<img src="https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-4/Documentation/14.jpg?raw=true" width="25%">

<img src="https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-4/Documentation/15.jpg?raw=true" width="25%">

Here is the Java file for Storage (NotesActivity), where the method saveInfo used to save the text and is called onClick and loadInfo to display it onClick.

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-4/Documentation/26.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-4/Documentation/27.JPG?raw=true)

**XML Files:**

Below are all the XML files for this ICP i.e., activity_main, activity_gmaps, activity_cam, activity_audiorec, and activity_notes. All the XML files are in Relative layout.

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-4/Documentation/27.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-4/Documentation/27.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-4/Documentation/27.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-4/Documentation/27.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-4/Documentation/27.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-4/Documentation/27.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-4/Documentation/27.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-4/Documentation/27.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-4/Documentation/27.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-4/Documentation/27.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-4/Documentation/27.JPG?raw=true)

![](https://github.com/thotla-vandith/Web-Mobile-Programming/blob/master/Mobile%20ICP-4/Documentation/27.JPG?raw=true)

