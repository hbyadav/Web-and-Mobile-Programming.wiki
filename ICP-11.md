# Mobile ICP 11
## Location
When the user selects the appropriate button on the home screen (Locate Me), they are directed to a map that displays their current (or, at least, last known) location. This map is fully functional (can zoom, has marker icon, displays given address, etc.). 

Home Screen:<br> 

![Home](https://user-images.githubusercontent.com/39749061/87738100-3c636e00-c7a2-11ea-928d-0087583353fc.PNG)<br> 

Map Screen:<br> 
![Map](https://user-images.githubusercontent.com/39749061/87738101-3c636e00-c7a2-11ea-9fed-04e2d0a4c22d.PNG)<br> 

In the code I added, I used the Location Manager to get the user's last known location. A listener is also used in order to get the most up-to-date information. This was then used to gather the longitude and latitude values of the user and assign them to a new LatLng object for later map use. 


## Camera<br>
When the user selects the Take Picture button, they are directed to the picture activity. When the user selects to take a picture from this screen, the camera is opened. Once the picture is saved, it is displayed back on the picture page. 

Photo Screen:<br>
![photo](https://user-images.githubusercontent.com/39749061/87738103-3cfc0480-c7a2-11ea-99df-7388adb89912.PNG)

Camera Action:<br>
![camera](https://user-images.githubusercontent.com/39749061/87738095-3b324100-c7a2-11ea-8842-c450bf811db7.PNG)
<br>
Photo Return:<br>
![photo result](https://user-images.githubusercontent.com/39749061/87738102-3c636e00-c7a2-11ea-9842-934ee66ed6de.PNG)

As for the code, I did not see anything that needed to be added. It accomplished the task that was assigned in the lesson plan, so I did not see anything else to add. 

## Audio Recorder
After clicking the record button, the user can select to start recording. This opens a media player that records the user's microphone input. Once stopped, the user can then play back the recording. 

Record Screen:<br>
![record](https://user-images.githubusercontent.com/39749061/87738107-3d949b00-c7a2-11ea-9b89-3ea2652a8995.PNG)

<br>
In the startRecording method that I had to update, I first constructed a new MediaRecorder. I then set the audio source (microphone), output format (3GPP), output file, and audio encoding (AMR_NB) parameters. I then checked that the recorder prepare() method passed, and then started the recorder.<br>

Function to start recording<br>
![startRecording](https://user-images.githubusercontent.com/39749061/87738110-3e2d3180-c7a2-11ea-9444-c3af371857a3.PNG)

## Storage
When the user clicks the Storage button on the main screen, they are brought to the appropriate screen. They can then enter text in the given text field to add to the "page's" file on their device. The save button saves the data to the file, while the open button reads the full data within the file.
<br>
File storage screen:<br>
![storage](https://user-images.githubusercontent.com/39749061/87738111-3e2d3180-c7a2-11ea-89dc-973073f6e3e8.PNG)<br>
Show file contents:<br>
![saveandshow](https://user-images.githubusercontent.com/39749061/87738108-3d949b00-c7a2-11ea-9974-22409aafb986.PNG)

I used three main functions in the code for this section. First, I created a method to save data to a file. This creates a FileOutputStream object that references the Storage file on the device for the app. It then gets the text value of the string entered by the user in the text field and append it to the end of the file. A new line character is also appended to separate the entries. The file is then closed. 

<br>Save to file function<br>
![saveToFile](https://user-images.githubusercontent.com/39749061/87738109-3d949b00-c7a2-11ea-9a8f-ff5ae0d633c9.PNG)


Second, I created a function to read data from the file. This creates a FileInputStream object that opens the Storage file. It then uses an InputStreamReader to pull the file data. This is read by a Buffered Reader. Finally, the string version of the StringBuilder is assigned to the text of the display TextView. This view is then set to visible on the layout.
<br>Read from file function<br>
![readFromFile](https://user-images.githubusercontent.com/39749061/87738106-3cfc0480-c7a2-11ea-9d7c-b710c26848dd.PNG)
　