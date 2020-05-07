## Overview
The backend editor is a python based desktop application used to access the system to upload questions, medis for the interactive projection system.

* [CodeBase](https://github.com/TheOtherSide2020/TheOtherSide)
* GUI is coded in PYQT5 5.13.2 and QtDesigner.
* Deployment is done through pyinstaller 3.6
* This application has a video interface hence it requires K-Lite Codec pack to be installed into the machine.

* Familiarize yourself with pyqt and qt designer:
  * [First steps with Qt Designer](https://www.learnpyqt.com/courses/qt-creator/first-steps-qt-creator/)
  * [Tutorial: rapid GUI development with Qt Designer and PyQt](https://relentlesscoding.com/2017/08/25/tutorial-rapid-gui-development-with-qt-designer-and-pyqt/)

## How to make UI changes to the backend editor?
   Example 1:
         Suppose I want to change the position of the Text box “question” on the showcase screen.
  



Step 1: Go into the Editor/ShowCaseScreen.py
![](https://github.com/TheOtherSide2020/TheOtherSide/blob/master/Images/showCaseScreen.png)        

Step2: Find the Question textBrowser.
![](https://github.com/TheOtherSide2020/TheOtherSide/blob/master/Images/codeSnippet.png)        



Step 3: Change the setGeometry Function in the setupUi() function:
self.Question.setGeometry(QtCore.QRect(1130, 250, 341, 91))

We can change the following line to 
self.Question.setGeometry(QtCore.QRect(1100, 250, 341, 91))

And now out screen looks like:
![](https://github.com/TheOtherSide2020/TheOtherSide/blob/master/Images/newScreen.png)        




## How to add new templates to the backend editor?
* The UI for the backend editor is present in the ScreenUI Folder.
* You will need to install the PYQT5 5.13.2 Library and the qtdesigner library for python.
* Install the qtDesigner library in python, I used pycharm which has an easy installation process.
* The qtDesigner looks like this, it contains all labels, widgets which can be dragged and dropped to create .ui files.
![](https://github.com/TheOtherSide2020/TheOtherSide/blob/master/Images/Qt%20Designer%204_23_2020%206_16_41%20PM.png)
* Once the ui file is made you will have to convert into PYQT5 code, this can be done using the pyuic modules. * This is the screenshot of the external tool setup in pyCharm, Download the pyuic5.exe file and set up the arguments and Working Directory as given in the image below.
![](https://github.com/TheOtherSide2020/TheOtherSide/blob/master/Images/pycharm%20pyuic.png)
* This tool is used to convert .ui files to python readable .py file, which can be plugged in the python code inside the setupui function.
* For this step please refer this video: https://www.youtube.com/watch?v=c2k1eVjFOw8
* Minor changes like position and generating message boxes is more easily done directly through code.
* Each screen template code is saved in the /Editor Folder on github.
* Once the ui file is converted to py file we can create a new class and call it using command link button in Screens.py 
* within the Main function.
* For example: 
* showCaseScreen.commandLinkButton.clicked.connect(lambda: changeWindow(showCaseScreen, screen2))

## How to deploy the backend editor and create an .exe application?
* Deploy the application using pyinstaller 3.6.
* To make the installation easy download [auto-py-to-exe](https://pypi.org/project/auto-py-to-exe/) from PyPi 
* It is a GUI application in which you can enter script location and files to go along with it.
* It generates a command for the pyinstaller and creates an .exe file on clicking on convert py to exe.
* Choose the onefile option as shown in the image below then it will create a single executable with all the dependencies.
![](https://github.com/TheOtherSide2020/TheOtherSide/blob/master/Images/pyinstaller%20image.png)

## Overview of the python media modules used in backend editor?
The media modules being used are PyQt5 QtMultimedia which are standard modules to deal with images and videos.

## Overview of the graph module used in the backend editor?
Matplotlib 3.2.1 is used as the graph model for the Data collection screen.
The code will be found in dataCollectionScreen.py in the Editor folder in the github.

## Adding Scheduler (Some Relevant links)

https://medium.com/greedygame-engineering/an-elegant-way-to-run-periodic-tasks-in-python-61b7c477b679

https://pypi.org/project/schedule/


## Known issues
The data collection screen is not being deployed in the exe file.


