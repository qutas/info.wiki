## Image Formats


## Cameras

#### Calibration in ROS (Monocular)
[How to Calibrate a Monocular Camera](http://wiki.ros.org/camera_calibration/Tutorials/MonocularCalibration)

## Useful Applications
#### guvcview
guvcview is a standardized camera interfacing application and is a great first step in making sure a uvc camera is functioning correctly.

#### ROS Interfaces
##### OpenCV
[OpenCV](http://wiki.ros.org/vision_opencv) is an all-in-one general purpose image processing library.
```
sudo apt install ros-kinetic-vision-opencv
```

##### Image Transport
[Image Transport](http://wiki.ros.org/image_transport/) allows for smart and convenient handling of image streams and compressed images.
```
sudo apt install ros-kinetic-image-transport ros-kinetic-image-transport-plugins
```

##### Image Visualization
The [RQT Image View Plugin](http://wiki.ros.org/rqt_image_view) allows for image streams to be viewed in RQT.
```
sudo apt install ros-kinetic-rqt-image-view
```

##### Camera Interfaces
TODO: Put this in a comparison table
- [uvc_camera](http://wiki.ros.org/uvc_camera) - Unsupported
- [libuvc_camera](http://wiki.ros.org/libuvc_camera) - Unsupported
- [usb_cam](http://wiki.ros.org/usb_cam) - Supports the widest range of cameras
- [cv_camera](http://wiki.ros.org/cv_camera)
- [video_stream_opencv](http://wiki.ros.org/video_stream_opencv) - **This is the best general purpose one to date**
- [raspicam_node](https://github.com/UbiquityRobotics/raspicam_node) - **This is the only option for interfacing with the Raspberry Pi Camera**