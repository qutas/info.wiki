## QUTAS Flight Stack
The QUTAS Flight Stack (QFS) is comprised of the following software:

###### Base Packages (qfs_base)

- [breadcrumb](https://github.com/qutas/breadcrumb)
- [contrail](https://github.com/qutas/contrail)*
- [contrail_msgs](https://github.com/qutas/contrail)*
- [rqt_contrail_commander](https://github.com/qutas/contrail)*
- [rqt_contrail_planner](https://github.com/qutas/contrail)*
- [mavel](https://github.com/qutas/mavel)
- [pid\_controller\_lib](https://github.com/qutas/pid_controller_lib)
- [tinyspline\_ros](https://github.com/qutas/tinyspline_ros)
- [qutas\_lab\_450](https://github.com/qutas/qutas_lab_450)

*These packages are included as part of the `contrail` meta-package.

###### Visualization Packages (qfs_viz)

- [rqt\_generic\_hud](https://github.com/qutas/rqt_generic_hud)
- [rqt\_robin\_gcs](https://github.com/qutas/rqt_robin_gcs)
- [rqt\_mavros\_gui](https://github.com/qutas/rqt_mavros_gui)
- [rqt\_eydropper](https://github.com/qutas/rqt_eydropper)
- [rqt\_quaternion\_view](https://github.com/qutas/rqt_quaternion_view)

###### Flight Control Packages (qfs_fc)

- [robin](https://github.com/qutas/robin)
- [robin\_gazebo](https://github.com/qutas/robin_gazebo)

###### Simulator Packages (qfs_sim)

- [uavusr\_emulator](https://github.com/qutas/uavusr_emulator)
- [uavtaq\_emulator](https://github.com/qutas/uavtaq_emulator)

###### Extension Packages (qfs_extra)

- [marker\_localization](https://github.com/qutas/marker_localization)
- [teleop\_offboard\_attitude](https://github.com/qutas/teleop_offboard_attitude)

###### Example Packages (qfs_example)

- [egh450\_path\_planning](https://github.com/qutas/egh450_path_planning)
- [egh450\_target\_solvepnp](https://github.com/qutas/egh450_target_solvepnp)
- [egh450\_robin\_servo_control](https://github.com/qutas/egh450_robin_servo_control)
- [egh450\_image\_processor](https://github.com/qutas/egh450_image_processor)
- [egh450\_navigation\_interface](https://github.com/qutas/egh450_navigation_interface)

###### All Packages (qfs_all)
Combines all of the previous packages into one.

#### Prerequisites
Before continuing, make sure you have done the following steps:
- Installed ROS correctly and are able to run `roscore` successfully (refer [here](http://wiki.ros.org/ROS/Installation)).
- Correctly set up and initialized your [catkin workspace](ROS#the-catkin-workspace).
- Installed `wstool`:
```
sudo apt-get install python-wstool
```
- Installed the QFS supporting packages:

---

<details><summary>ROS Melodic</summary>

```
sudo apt install ros-melodic-robot ros-melodic-geometry2 ros-melodic-video-stream-opencv ros-melodic-image-transport-plugins ros-melodic-mavros-msgs ros-melodic-joy python-matplotlib
```

</details>

<details><summary>ROS Kinetic</summary>

```
sudo apt install ros-kinetic-robot ros-kinetic-geometry2 ros-kinetic-video-stream-opencv ros-kinetic-image-transport-plugins ros-kinetic-mavros-msgs ros-kinetic-joy python-matplotlib
```

</details>

---

#### Setup
First we need to prepare the workspace:
```sh
mkdir -p ~/catkin_ws
cd ~/catkin_ws

wstool init src
```

Next, we download the QFS definitions as listed in the headings above. If you are returning to add more packages, you would start at this step). To add the Base Packages (`qfs_base`) to the workspace (repeat for all desired package groups):
```sh
cd ~/catkin_ws/
QFS_PACKAGE=qfs_base
curl https://raw.githubusercontent.com/qutas/info/master/Stack/$QFS_PACKAGE.rosinstall > /tmp/$QFS_PACKAGE.rosinstall
wstool merge -t src /tmp/$QFS_PACKAGE.rosinstall
```

#### Downloading & Updating the Workspace 
Once you are happy with the added packages, we update and rebuild the workspace:
```sh
cd ~/catkin_ws/
wstool update -t src
catkin_make
```

Finally, if you have added any `rqt` packages that do not show up in the plugin list, you may need start `rqt` _once_ with this command instead:
```sh
rqt --force-discover
```

With the flight stack set up, you should check out some of the links in the package listing for more information. If you are here for the first time, or just want to try out a demonstration, it is recommended that you take a look at one of the simulator packages.

---
**Note:** The steps that you have completed will have downloaded and updated the packages to their latest versions, and also compiled the packages. You will not have to repeat these steps when looking at the individual packages, and can simply jump straight to the "how to run" examples.

---
