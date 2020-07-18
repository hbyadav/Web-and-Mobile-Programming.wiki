# Mobile ICP 11
## Location
When the user selects the appropriate button on the home screen (Locate Me), they are directed to a map that displays their current (or, at least, last known) location. This map is fully functional (can zoom, has marker icon, displays given address, etc.). 

Home Screen:<br> 

![Home ](https://github.com/hbyadav/Web-and-Mobile-Programming/blob/master/ICP-11/Documents/home.png)<br> 

Map Screen:<br> 
![Location](https://github.com/hbyadav/Web-and-Mobile-Programming/blob/master/ICP-11/Documents/location.png)<br> 

In the code I added, I used the Location Manager to get the user's last known location. A listener is also used in order to get the most up-to-date information. This was then used to gather the longitude and latitude values of the user and assign them to a new LatLng object for later map use. 


## Camera<br>
When the user selects the Take Picture button, they are directed to the picture activity. When the user selects to take a picture from this screen, the camera is opened. Once the picture is saved, it is displayed back on the picture page. 

Photo Screen:<br>
![Photo ](https://github.com/hbyadav/Web-and-Mobile-Programming/blob/master/ICP-11/Documents/photo.png)


As for the code, I did not see anything that needed to be added. It accomplished the task that was assigned in the lesson plan, so I did not see anything else to add. 

## Audio Recorder
After clicking the record button, the user can select to start recording. This opens a media player that records the user's microphone input. Once stopped, the user can then play back the recording. 

Record Screen:<br>
![Recording](https://github.com/hbyadav/Web-and-Mobile-Programming/blob/master/ICP-11/Documents/audioRecording.png)

<br>
In the startRecording method that I had to update, I first constructed a new MediaRecorder. I then set the audio source (microphone), output format (3GPP), output file, and audio encoding (AMR_NB) parameters. I then checked that the recorder prepare() method passed, and then started the recorder.<br>


## Storage
When the user clicks the Storage button on the main screen, they are brought to the appropriate screen. They can then enter text in the given text field to add to the "page's" file on their device. The save button saves the data to the file, while the open button reads the full data within the file.
<br>
File storage screen:<br>
![Storage](https://github.com/hbyadav/Web-and-Mobile-Programming/blob/master/ICP-11/Documents/save.png)

I used three main functions in the code for this section. First, I created a method to save data to a file. This creates a FileOutputStream object that references the Storage file on the device for the app. It then gets the text value of the string entered by the user in the text field and append it to the end of the file. A new line character is also appended to separate the entries. The file is then closed. 


Second, I created a function to read data from the file. This creates a FileInputStream object that opens the Storage file. It then uses an InputStreamReader to pull the file data. This is read by a Buffered Reader. Finally, the string version of the StringBuilder is assigned to the text of the display TextView. This view is then set to visible on the layout.

Code Screenshots:<br>
LocationActivity<br>
![location](https://github.com/hbyadav/Web-and-Mobile-Programming/blob/master/ICP-11/Documents/LocationAcivity.png)
StorageActivity<br>
![storage](https://github.com/hbyadav/Web-and-Mobile-Programming/blob/master/ICP-11/Documents/StorageActivity.png)
CameraActivity<br>
![camera](https://github.com/hbyadav/Web-and-Mobile-Programming/blob/master/ICP-11/Documents/cameraActivity.png)







