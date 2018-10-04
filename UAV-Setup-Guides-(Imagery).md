## Connecting a Camera Interface
If utilizing a low-cost on-board camera, will most likely be presented with either a standard USB camera, or a Raspberry Pi Camera. It is recommended that you use [video_stream_opencv](http://wiki.ros.org/video_stream_opencv) and [raspicam_node](https://github.com/UbiquityRobotics/raspicam_node) respectively, however some alternative options are listed in the [Imagery & Cameras - Useful Applications](Imagery-&-Cameras#useful-applications) section.

Regardless of the choice, the most convenient option going forward to preparing your subsystem will be to start by creating a launch file, as it will allow you to launch a camera interface, your image processing nodes, and also perform any interfacing between them, all in one step.

Firstly, create a new file somewhere easily accessible:
```sh
mkdir -p ~/catkin_ws/launch
nano ~/catkin_ws/launch/img_subsystem.launch
```
Now, copy in the appropriate launch file example ([video_stream_opencv](http://wiki.ros.org/video_stream_opencv#Usage) or [raspicam_node](https://github.com/UbiquityRobotics/raspicam_node/blob/indigo/launch/camerav2_1280x960_10fps.launch)). Save and exit.

You should now be able to open two terminals:
1. Run: `roslaunch ~/catkin_ws/launch/img_subsystem.launch`
2. Run `rqt`, add in an image view plugin, and select the image topic from your camera node.

## Camera Calibration
Performing a camera calibration is a fairly critical task to ensure that any calculations that are performed using your imagery are as correct as they could possibly be. For a standard monocular camera, check the [Monocular Camera Calibration](http://wiki.ros.org/camera_calibration/Tutorials/MonocularCalibration) tutorial.

## Image Processing
[Image processor example](https://github.com/qutas/egh450_image_processor).

## Target Estimation
[Target pose estimation using SolvePnP](https://github.com/qutas/egh450_target_solvepnp).