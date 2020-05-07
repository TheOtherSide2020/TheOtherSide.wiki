## Development Setup
1. Install Unity Engine
2. Connect the VR headset and finish the setup
3. Follow the [initial Unity project setup steps](https://wiki.etc.cmu.edu/index.php/Oculus_Rift)

## Code Structure
WIP

## Debugging
### Camera
There are three cameras running in the VR scene: 
* Menu UI
* Projection (Front view of glass)
* VR cameras in OVRCameraRig

The Projection and VR cameras could share the same Display 1 for Oculus Rift. And the Menu UI should be on a separate display. For Oculus Quest build, only VR cameras should be in Display 1.

### Headset & Controller
If the controllers are not being tracked:
* Check hands in the scene, is there an offset in the position?
* Reset the Oculus headset

## Build
### Oculus Rift
Build with VR scene as default and uncheck Projection scene to DisplayBuild folder.
<img src="https://github.com/TheOtherSide2020/TheOtherSide/blob/master/Images/DeveloperManual/buildvr.PNG" alt="drawing" width="600"/>

### Oculus Quest
Follow the instructions [here](https://www.youtube.com/watch?v=Z-9nxJT5UA4&feature=youtu.be)

## Known Issues
