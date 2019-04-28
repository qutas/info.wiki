## QUTAS Flight Stack
The QUTAS Flight Stack (QFS) is comprised of the following software:

###### Base Packages (qfs_base)

- [breadcrumb](https://github.com/qutas/breadcrumb)
- [contrail](https://github.com/qutas/contrail)
- [mavel](https://github.com/qutas/mavel)
- [pid\_controller\_lib](https://github.com/qutas/pid_controller_lib)
- [tinyspline\_ros](https://github.com/qutas/tinyspline_ros)
- [qutas\_lab\_450](https://github.com/qutas/qutas_lab_450)

###### Visualization Packages (qfs_viz)

- [rqt\_generic\_hud](https://github.com/qutas/rqt_generic_hud)
- [rqt\_robin\_gcs](https://github.com/qutas/rqt_robin_gcs)
- [rqt\_mavros\_gui](https://github.com/qutas/rqt_mavros_gui)
- [rqt\_eydropper](https://github.com/qutas/rqt_eydropper)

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

#### Prerequisites
Before continuing, make sure you have done the following steps:
- Installed ROS correctly and are able to run `roscore` successfully (refer [here](http://wiki.ros.org/ROS/Installation)).
- Set up a catkin workspace (refer [here](http://wiki.ros.org/catkin/Tutorials/create_a_workspace)).
- Installed `wstool`:
```
sudo apt-get install python-wstool
```
- Installed the QFS supporting packages:
```
sudo apt-get install ros-kinetic-robot ros-kinetic-geometry2 ros-kinetic-mavros-msgs
```
- Correctly set up your [catkin workspace](http://wiki.ros.org/catkin/Tutorials/create_a_workspace). Running the command `echo $ROS_PACKAGE_PATH` should output the text below:
```
/home/USERNAME/catkin_ws/src:/opt/ros/kinetic/share
```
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

#### Using the QFS after setup
The catkin setup neglects to mention some steps to automation, specifically, the fact that you must tell ROS where your packages are each time you open a new terminal. You can which packages ROS can see by opening a new terminal an running the command:
```
echo $ROS_PACKAGE_PATH
```
In the output shown, you should see the directory that is your catkin workspace. If you do not, it is because the process of adding your catkin workspace is not automated. To automate the process, run the following command:
```
echo "source ~/catkin_ws/devel/setup.bash" >> ~/.bashrc
```
Open a new terminal, then run the `echo` command from before. Now your catkin workspace should be listed. If you have set up the catkin workspace to be added automatically using this method, all the included packages should be found automatically each time you open a new terminal.
