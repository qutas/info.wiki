## What is OpenCV?
The [Open Computer Vision (OpenCV)](http://opencv.org/) library is a huge community effort to provide a single consolidated source of tools and functions to perform all sorts of image processing techniques on images and other data. 

## OpenCV & ROS
OpenCV is developed to be a stand-alone solution, but this doesn't really help with integrating with an existing ROS environment. Fortunately ROS provides a selection of packages that will allow us to do just that; [vision_opencv](http://wiki.ros.org/vision_opencv). This package also provides a great range of tutorials that will assist with setting up some basic functionality between ROS and OpenCV.

Additionally, as of time of writing, it is important to note that there is no official OpenCV package in Ubuntu, and as such the most examples online will suggest to download and compile OpenCV yourself.

**THIS IS NOT NECESSARY!**

The ROS repositories include a per-compiled package for OpenCV that will automatically be installed when the vision_opencv package is installed.

**Manually installing OpenCV for use with ROS will cause issues!**

So, make sure you use the pre-packaged solution, and follow the tutorials in the vision_opencv package for setting up your OpenCV environment.

## On-Board vs. Off-Board

## Optimizations