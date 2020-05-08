## Overview

The front-end display application is built with Unity in DisplayBuild folder. It will read content instances created with a backend editor and display the content through projection on the glass wall display. 

The application works with two displays:
1. The laptop/desktop screen inside the room is displayed with a template selection menu. 
2. The projector is connected with the laptop/desktop as the second interactive interface to the public.

[WIP] Press 2 to switch between the two cameras.

## Template Selection
![](https://github.com/TheOtherSide2020/TheOtherSide/blob/master/Images/FE_TemplateSelection-1.PNG)
All the templates will be displayed in the panel. Click any button will lead to a preview of list of content. 

## Template Content Preview
![](https://github.com/TheOtherSide2020/TheOtherSide/blob/master/Images/FE_Preview-2.PNG)
All content instances will be listed in the left panel. Click anyone will preview the content into the bubbles. The refresh button on the right of the list title will get the latest instance list from the local machine.
When an instance is previewed, click the “Display” button to send it to the glass wall display. A green dot will indicate which instance is currently displaying.

## Setting Panel
![](https://github.com/TheOtherSide2020/TheOtherSide/blob/master/Images/FE_Settings-3.PNG)
Open by clicking on “Settings” button
The settings will be saved as a json file (Settings.json) in the DisplayBuild folder.
### Phidgets Settings
* Light Sensor Threshold: The threshold value that will be considered as a “touch”
* Number of Sensors: number of light sensors connected to the hub
* Port Positions: On the hub, which port is each sensor connected to
### Projection Settings
* X axis offset
* Y axis offset
* Z axis offset

