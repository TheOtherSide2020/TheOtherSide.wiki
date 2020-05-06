## Where do I start?

1. Download the [Screens.exe](https://drive.google.com/file/d/1Ox1ZzYgd8IIyZl16JYya0vysWsvytO0c/view?usp=sharing) file.
2. Place it in the other side folder on the windows machine you are using to run the system.

**For easier use create a shortcut of the application file to the desktop.**

## Overview
The backend editor is a python based desktop application used to access the system to upload questions and  media files for the interactive projection system.

* [CodeBase](https://github.com/TheOtherSide2020/TheOtherSide)
* GUI is coded in PYQT5 and QtDesigner on python 3.7.
* Deployment is done through pyinstaller 3.6.
* This application has a video interface hence it requires [K-Lite Basic Codec pack](https://drive.google.com/drive/u/0/folders/1-irfaBOkCDZPfIpfA3DwZsLzFZxz9Pop) to be installed into the machine.

* If you want to make any code changes to templates, UI or functionality please refer to the developers manual.
* Data storage and editing behind this editor: 
  * The files that you store by saving in the editor are saved as .json files in your system.
  * These files are picked up by the front end system to display.
  * If you edit an entry remember to save it so that your changes reflect on the front end system.


## Main Menu
![](https://github.com/TheOtherSide2020/TheOtherSide/blob/master/Images/The%20Other%20Side%205_1_2020%207_49_37%20PM.png)
The first screen contains two push buttons, one is to content editor and the other to the data collection screen.

## Content Editor
![](https://github.com/TheOtherSide2020/TheOtherSide/blob/master/Images/The%20Other%20Side%205_1_2020%207_49_43%20PM.png)
Clicking on the content editor will open the template selections.

## Showcase Template
![](https://github.com/TheOtherSide2020/TheOtherSide/blob/master/Images/The%20Other%20Side%205_1_2020%207_49_48%20PM.png)
This template is used to promote an event, introduce any media, it has the ability to use image and video and project it onto the interactive projection system.

## Upload medis to Showcase Template
![](https://github.com/TheOtherSide2020/TheOtherSide/blob/master/Images/The%20Other%20Side%205_1_2020%207_50_29%20PM.png)
* After clicking on the upload or view button the following upload screen will open.
* The Upload screen requires an image file (.png, .jpeg, .jpg format only) files, click on the “+” button and it will open the file explorer and choose the image file you want to upload.
* Uploading a video is not compulsory,  but you can upload an optional video file(.mp3, .mp4, .mov, .avi format only)
## Polling Template
![](https://github.com/TheOtherSide2020/TheOtherSide/blob/master/Images/The%20Other%20Side%205_1_2020%207_50_12%20PM.png)
The polling template is used for creating polls, it only has text input, there is functionality to edit, delete and preview the existing content in this screen.
## Conversation Template
![](https://github.com/TheOtherSide2020/TheOtherSide/blob/master/Images/The%20Other%20Side%205_1_2020%207_50_19%20PM.png)
The conversation template is used to simulate a message app like environment . This screen also has the same functionality as the polling screen. 
## Data Collection
![](https://github.com/TheOtherSide2020/TheOtherSide/blob/master/Images/The%20Other%20Side%205_1_2020%207_52_01%20PM.png)
If you go back to the first screen by pressing the back icon and press the data collection screen the template selection screen will pop up again. Choose the required template button to view the results of the data collected from previous uploads to the system.