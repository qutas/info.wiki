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
There are multiple ways that we can approach the task of performing image processing, most of which boil down to the loose definition of on-board and off-board systems (in this situation, we are referring to the airborne platform). For most small to mid-sized systems (those which have payloads less than that of a person), there is likely to be a fairly large constraint on the amount of weight that can be allocated to any sort of computers or other hardware. For this reason, depending on the complexity of the image processing that must be done, it may be highly likely that the processing cannot be performed on-board.

There are some inherent dangers to performing off-board processing, to list a few:
* The need to deal with disconnections
* Added latency to the system
* The need to transfer (potentially) a lot of data over the air
Off-board processing can however come with the following benefits:
* Access to much more powerful computers
* (Most likely) No constraints to power draw 
* Much easier to perform user-reliant processing (such as the user selecting a location to inspect)
* Easier logging and data collection

Some typical approaches to systems that may work in either on-board or off-board configurations are:
* Everything on-board, including processing and logging, minimal feedback to the ground
* Mission-critical systems run on-board, usually with some form of high-bandwidth telemetry to log information to the ground when possible
* Non flight-critical systems run off-board, usually with a reliable high-bandwidth telemetry for data transfer (i.e. navigation interpretation and camera software on-board, everything else off-board)

## Development Suggestions
When developing for an image processing system, particularly for an on-board solution, it is highly suggested that most of the development is performed in a Hardware-In-The-Loop (HITL) type environment. This would involve using a high-powered computer (relatively speaking, such as a desktop computer) to develop the initial software, while making sure it is compatible with the on-board system.

The typical development of a solution of this type of integration may look like the following:
1. Set up all hardware and similar base system on both the on-board computer and a development computer
2. Pick out a final solution that will (ideally) work on both computers (or at least the on-board computer)
3. Configure the on-board computer to capture images using ROS, and make sure they are accessible on the development computer
4. Begin writing the image processing software on the development computer using the test images captured by the on-board computer
5. Periodically run the image processing software on the on-board computer to ensure compatibility and assess performance
6. Once performance criteria have been met, and the system is more-or-less outputting the intended results (e.g. not much more compiling or prototyping needs to be done, just adjusting parameters), move the software to the the on-board computer
7. Finalize that the system is working as intended

If the image processing system is complex in the design itself (e.g. has multiple processing stages), it may be possible to offload more of the processing to the development or on-board computer depending on the performance. 

Regardless of the chosen method for development, keep in mind the following two points:
* Make life as easy as possible during the development stages
* Perform stress tests to ensure chosen hardware is capable of running the developed software

## Optimizations
