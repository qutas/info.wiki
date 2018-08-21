## Interfacing with Contrail
Contrail is a high-level navigator, allowing for a planned path to be autonomously followed.

[Contrail interfacing example](https://github.com/qutas/egh450_navigation_interface).

## Interfacing with Breadcrumb
Breadcrumb handles some of the background work required to perform navigation in a cluttered environment.

[Breadcrumb interfacing example](https://github.com/qutas/egh450_path_planning).

## Using TF2 for Frame transformations:
This guide explains how to use the concepts of the transformation library [TF2](http://wiki.ros.org/tf2). The primary resources used are the [TF Broadcaster](http://wiki.ros.org/tf2/Tutorials/Writing%20a%20tf2%20broadcaster%20%28Python%29), and the [TF Listener](http://wiki.ros.org/tf2/Tutorials/Writing%20a%20tf2%20listener%20%28Python%29).

First of, download the following 3 scripts to your computer:
- [Frame Transformations](https://github.com/qutas/info/blob/master/Scripts/tf2_broadcaster_frames.py)
- [Target Localization](https://github.com/qutas/info/blob/master/Scripts/tf2_listener.py)
- [Target Broadcaster](https://github.com/qutas/info/blob/master/Scripts/tf2_broadcaster_target.py)

Next, make you've started `roscore` and launch the UAVUSR emulator as usual.

Run the _Frame Transformations_ script. You will get a message saying "tf2_broadcaster_frames running.". The purpose of this script is two-fold, firstly, it provides the TF system with a source transformation to use, namely the transformation from the world to the UAV, named "map" and "uav" respectively. The second purpose is to output a static transformation that represents the transform from the UAV to the camera, named "uav" and "camera" respectively. With this data, a transformation chain is set up, that is, we can determine the transform between any of the 3 previously defined frames. We can use TF to provide us with the location of, say, where the camera is specifically relative to the map.

At this point, it may be good to open `rviz`, then add in the TF plugin. You should see all 3 frames displayed in the environment, looking something like:

[[https://raw.github.com/qutas/info/master/Resources/rviz_tf_example.png|alt=rviz_tf_example]]


Next, run the _Target Localization_ script. This script will do noting immediately, as it is simply waiting for a timestamp to be sent. It subscribes to the topic `/emulated_uav/target_found`, and is waiting for a timestamp that represents a time when a valid target transformation has been sent to TF.

Finally, run the _Target Broadcaster_. This script does the following:
1. Sets up the required systems, then runs `send_tf_target()`.
2. A timestamp that represents when a target has been found. This is simulated by grabbing the current time.
3. Estimates the target's location in the camera frame (target position relative to the camera). This is simulated by putting random values into the transformation.
4. The transform is sent to TF.
5. The timestamp is published to `/emulated_uav/target_found`.

This is when the magic happens! Going backwards down the chain now:
1. The timestamp is received by the _Target Localization_ script.
2. _Target Localization_ runs the function `t = tfBuffer.lookup_transform("map", "target", msg_in.data, rospy.Duration(0.5))` which does the following:
   1. From the current TF information (`tfBuffer`) ...
   2. ... lookup the transform (`lookup_transform) ...
   3. ... from the map (`"map"`) ...
   4. ... to the target (`"target"`) ...
   5. ... at a specific time (`msg_in.data`) ...
   6. ... and allow this function to wait for up to 0.5 seconds for any data required to run this calculation (`rospy.Duration(0.5)`).
   7. The output of this is `t`, which is data in the form of `geometry_msgs/TransformStamped`, which represents the current pose of the "target" in the "map" frame.
3. From here, _Target Localization_ simply extracts the `[XYZ]` location of the target, and dumps it to the screen (but this could be further used to command the UAV to fly above the target).
4. Lastly, `rviz` should briefly display the "target" transformation on the screen, although it will vanish as it was a once of measurement, which essentially can't be trusted to be correct after some amount of time.