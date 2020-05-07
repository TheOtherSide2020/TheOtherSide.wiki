## Development Setup
1. Download [Unity Engine](https://store.unity.com/)
2. Download [Phidgets Control Panel](https://www.phidgets.com/docs/Phidget_Control_Panel)
3. Connect Phidgets to the laptop/desktop
4. Download the unity package and follow the [setup steps](https://wiki.etc.cmu.edu/index.php/Phidgets)
5. For more information, go to [Phidgets programming guide](https://www.phidgets.com/docs/Phidget_Programming_Basics)

## Code Structure
WIP

## Create New Template
1. Create a new scene and add the scene into the Build Settings
<img src="https://github.com/TheOtherSide2020/TheOtherSide/blob/master/Images/DeveloperManual/addnewscene1.PNG" alt="drawing" width="600"/>

2. Create new folders for the template in Scripts and Art folders. All template-related assets should be saved into these folders.
<img src="https://github.com/TheOtherSide2020/TheOtherSide/blob/master/Images/DeveloperManual/addnewscene2.png" alt="drawing" width="600"/>

3. Copy the Gameobject structure from another existing template. Edit the name accordingly.
<img src="https://github.com/TheOtherSide2020/TheOtherSide/blob/master/Images/DeveloperManual/addnewscene3.PNG" alt="drawing" width="600"/>

4. Create controllers following the Code Structure above.  

## Build
Build with the Projection scene as the default scene in Build Settings to DisplayBuild.
<img src="https://github.com/TheOtherSide2020/TheOtherSide/blob/master/Images/DeveloperManual/build.PNG" alt="drawing" width="600"/>

## Debugging
### Phidgets
Test Phidgets in Phidgets Control Panel.
For the light sensor, read the illuminance value and change the threshold in Settings.json. The value less than the threshold will not be counted as a selection.
<img src="https://github.com/TheOtherSide2020/TheOtherSide/blob/master/Images/DeveloperManual/phidgetsdebug.png" alt="drawing" width="600"/>

### Camera
There are two cameras running in the Projection scene:
* Menu UI (Display 1)
* 2D View of Projection (Display 2)

## Settings
Settings is saved in the DisplayBuild folder. In the application, when the user edit the value in the UI and click save, the file will be updated with latest values. 
```json
{
   "sensibilityThreshold":20.0,
   "maxNumberOfSensors":6,
   "numberOfSensors":4,
   "ports":[
      0,
      1,
      2,
      3
   ],
   "projectorOffset":{
      "X":0.0,
      "Y":0.0,
      "Z":0.0
   }
}
```

## Known Issues
1. Display 2 camera is not displaying any UI components in the Game tab.
   * Known bug for Unity; will work with build
