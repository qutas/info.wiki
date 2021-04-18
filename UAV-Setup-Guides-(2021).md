**Build a drone in a day!** (_Disclaimer: may take more than a day_)

## Basic configuration
As of time of writing, a basic configuration for an UAV with an on-board computer would use the following pieces of software to operate:
* Operating System (Linux) - ideally some version of Ubuntu for best support with ROS
* Robotic Operating System (ROS) - to allow modular and expandable software development
* An flight controller / autopilot bridge - to allow communication with some form of a low-level controller
* Navigation software - to command the flight controller on what to do
* Data collection / processing - whatever else is required for the UAV to complete it's task

With this "typical" type of setup, there can be many choices for hardware, but it usually looks something like the following:
* Airframe - any type of autopilot-supported configuration
* Autopilot - PixHawk (or MavLink compatible, such as the Naze32 running the [robin](https://www.github.com/qutas/robin) firmware)
* Computer - a SoC-type device (capable of running Ubuntu)

## First Steps
#### Understand ROS:
1. [What is ROS](ROS#what-is-ros)?
2. [Why use ROS](ROS#why-use-ros)?
3. [Useful Resources](ROS#useful-resources).
4. [ROS Wiki Tutorials](http://wiki.ros.org/ROS/Tutorials).

#### Prepare Your Environment

---

<details><summary>Click here to show reference material regarding ROS and initial UAV setup</summary>

1. [Installing ROS (Noetic)](http://wiki.ros.org/noetic/Installation/Ubuntu).
2. [Set up your workspace](http://wiki.ros.org/catkin/Tutorials/create_a_workspace).
3. [Creating a ROS package](http://wiki.ros.org/ROS/Tutorials/CreatingPackage).
4. [Understand how to compile your workspace](http://wiki.ros.org/ROS/Tutorials/BuildingPackages).
5. Learn how to use `git` in 5 steps:
   1. Sign up for a [Github account](https://github.com/join).
   2. [Create a new remote repository](https://help.github.com/articles/create-a-repo/).
   3. [Add your new package to the repository](https://help.github.com/articles/adding-an-existing-project-to-github-using-the-command-line/).
   4. [Cloning a repository elsewhere and updating local copites](https://help.github.com/articles/fetching-a-remote/).
   5. [More on git commands](https://classic.scottr.org/presentations/git-in-5-minutes/).
6. Install any additional software:
   1. Autopilot, GCS, & Navigation:
      - `mavros` and `mavros_extras`: Follow the steps listed in the [QUTAS Flight Environment guide](UAV-Setup-Guides-(Autopilot)#installation).
   2. Imagery Processing: See the [Image Processing - ROS Interfaces](Imagery-&-Cameras#ros-interfaces) page.
   3. Microcontrollers: See the [ROS Wiki - rosserial](http://wiki.ros.org/rosserial) page.

</details>

---

#### Working with ROS & Automating Your Environment

---

<details><summary>Click here to show reference material further information that may assist system development</summary>

1. Understand ROS [Messages](http://wiki.ros.org/Messages), [Topics](http://wiki.ros.org/Topics), and [Services](http://wiki.ros.org/Services):
   - A Message is like a mailed letter, with a specific set of internal variables. For example, the message [std\_msgs/Header](http://docs.ros.org/api/std_msgs/html/msg/Header.html) contains the following data variables:
     - `uint32 seq`
     - `time stamp`
     - `string frame_id`
   - A Topic is like a shared mailbox for ROS Node to send messages to (Publish messages) and receive messages from (Subscribe to messages).
   - A Service is like a private mailbox where you can send out a letter (a Service Request), have something happen, then get a return letter with a result (a Service Response).
2. Read up about [ROS Names](http://wiki.ros.org/Names):
   - If a node's name is `test_node`, and it's namespace is `/robot`:
     - Publishing the global topic `/foo/bar` will create the topic: `/foo/bar`
     - Publishing the relative topic `foo/bar` will create the topic: `/robot/foo/bar`
     - Publishing the private topic `~foo/bar` will create the topic: `/robot/test_node/foo/bar`
    - By private topics, it ensures that unrelated topics won't conflict. For example, two different nodes can have the topic name `~feedback`, which will be resolved as the separate topics: `/node_1/feedback` and `/node_2/feedback`.
3. Understand how to use [roslaunch](http://wiki.ros.org/roslaunch), mainly how to:
   - Create a launch file and run it.
     - Example in the [uavusr_emulator package example](https://github.com/qutas/uavusr_emulator/blob/master/launch/emulator.launch)).
     - Run it with: `roslaunch uavusr_emulator emulator.launch`.
   - Use use the [remap tag](http://wiki.ros.org/roslaunch/XML/remap) to change topic names and link nodes together without editing node source code.
   - Use a single Launch file to start multiple ROS Nodes.
4. Understand how ROS [Parameters](http://wiki.ros.org/Parameter%20Server) work:
   - Parameter client examples for [Python](http://wiki.ros.org/rospy/Overview/Parameter%20Server) and [C++](http://wiki.ros.org/roscpp/Overview/Parameter%20Server).
   - Use [Parameters](http://wiki.ros.org/roslaunch/XML/rosparam) in a ROS Launch file.
   - Further reading on [Dynamic Reconfigure](http://wiki.ros.org/dynamic_reconfigure).
5. Read up on [rosbag](http://wiki.ros.org/rosbag/Commandline) and recording data in ROS:
   - Record data with `rosbag record /topic/example`, with useful flags:
     - `-a`: record all topics (use care if there is raw images being captured)
     - `-d`: record for a specific duration
     - `--node`: Record all topics from a specific node
   - Replay data with `rosbag play filename.bag`:
     - `-s`: start the replay at a specific time in the recording
     - `-d`: only replay data for a specific duration of time
     - `-l`: loop the replay after it's finished (can be used with `-s` and `-d` to replay a recording segment on loop)
     - `--clock`: output clock data (use with the `use_sim_time` parameter to use the timestamps captured in the bag file)
6. Visualization and Feedback of data in ROS:
   - [rostopic](http://wiki.ros.org/rostopic) - Allows you to list available topics, display message data, and perform various diagnostic tasks through the command line.
   - [rqt](http://wiki.ros.org/rqt) - A plugin-based panel display for interfacing and with nodes and message data.
   - [rviz](http://wiki.ros.org/rviz) - A utility to perform 3D visualization of geometric data.

</details>

---

## The Software Guides

---

<details><summary>Click here to see more</summary>

#### The QUTAS Flight Stack


The QUTAS Flight Stack (QFS) is comprised of the following software:

###### Base Packages

- [breadcrumb](https://github.com/qutas/breadcrumb)
- [spar](https://github.com/qutas/spar)
- [qutas\_lab\_450](https://github.com/qutas/qutas_lab_450)

###### Visualization Packages

- [rqt\_generic\_hud](https://github.com/qutas/rqt_generic_hud)
- [rqt\_mavros\_gui](https://github.com/qutas/rqt_mavros_gui)
- [rqt\_eydropper](https://github.com/qutas/rqt_eydropper)
- [rqt\_quaternion\_view](https://github.com/qutas/rqt_quaternion_view)


###### Simulator Packages

- [uavasr\_emulator](https://github.com/qutas/uavasr_emulator)

###### Example Packages

- [egh450\_target\_solvepnp](https://github.com/qutas/egh450_target_solvepnp)
- [egh450\_image\_processor](https://github.com/qutas/egh450_image_processor)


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

<details><summary>ROS Noetic</summary>

```
sudo apt install ros-noetic-robot ros-noetic-geometry2 ros-noetic-video-stream-opencv ros-noetic-image-transport-plugins ros-noetic-mavros-msgs ros-noetic-joy python-matplotlib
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

Next, we download the QFS definitions:
```sh
cd ~/catkin_ws/
QFS_PACKAGE=qfs_noetic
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

</details>

---

## Autopilot & Flight Control

---

<details><summary>Click here to see more</summary>

#### QUTAS Lab Backend
To perform the most of the back-end setup and ROS integration, the [QUTAS Lab 450](https://github.com/qutas/qutas_lab_450) is used. The main component is launched with the following command:
```sh
roslaunch qutas_lab_450 environment.launch
```

Provided that the VICON server is running, and that objects are loaded into the VICON Tracker, the tracking information should automatically be added into ROS.

#### Preparing the Flight Controller
Some initial steps are required before continuing with the rest of this guide. It is recommended that you take the time to understand the flight controller and how to configure it.

###### PX4
Information on configuring PX4 autopilots can be [found here](http://docs.px4.io/en/config/).

Install QGroundControl in your local machine using [these instructions](https://docs.qgroundcontrol.com/master/en/getting_started/download_and_install.html#download-and-install).

Open QGroundControl, connect your FCU using a USB cable and flash the supported [firmware v1.9.2](https://github.com/PX4/PX4-Autopilot/releases/tag/v1.9.2) following [these instructions](https://docs.px4.io/master/en/config/firmware.html#installing-px4-master-beta-or-custom-firmware).

Recalibrate your vehicle sensors using QGroundControl.

Once you have flashed the new firmware you will need to run through the necessary calibration steps for your UAV and the px4 firmware. Connect the UAV to QGroundControl to perform the following calibration steps.

Then a number of flight controller parameters need to be edited within the QGroundControl software in order to enable VICON based localisation:
```
EKF2_EV_DELAY = 50 // Default 175
EKF2_AID_MASK = 24 // Enable Bits 3 and 4 (Vision Position and Vision Yaw Fusion) and Disable GPS Fusion
EKF2_HGT_MODE = 3 // Disable Barometric Height and Enable Vision Height
RTL_RETURN_ALT = 2 //These edit the failsafe mode to prevent crashing into the ceiling
RTL_DESCEND_ALT = 2
```

#### MAVROS First Steps
It is assumed that you have configured your autopilot, installed ROS, and set up a catkin workspace (located at ~/catkin_ws).

Interfacing the autopilot with ROS is the next big step. To do this, the MAVROS software is highly recommended.
###### Installation

Only follow these steps if MAVROS is not already installed and configured on your device (or you are getting errors regarding "geographiclib datasets").

---

<details><summary>Installation Steps</summary>

On Ubuntu, MAVROS is supported and available through the official ROS repositories. There are 2 main packages, "mavros" and "mavros-extras". It is recommended that both are installed. As a reference, the follow instructions are taken from the [Binary Installation](https://github.com/mavlink/mavros/blob/master/mavros/README.md#binary-installation-deb), run:

```
sudo apt ros-noetic-mavros ros-noetic-mavros-extras
```

To finish the installation, a set of geographic datasets may need to be installed (this may cause MAVROS will not start):

```sh
roscat mavros install_geographiclib_datasets.sh | sudo bash
```

</details>

---

Make sure to follow the instrucitons on [accessing serial adpaters in linux](https://github.com/qutas/info/wiki/General-Computing#serial-adapters).


###### Software Configuration
Before continuing, it is recommended that you look at the [MAVROS page on the ROS Wiki](http://wiki.ros.org/mavros) to learn about each of the different plugins that are available.

To get MAVROS up and running, we first establish a connecting between the flight controller the computer running MAVROS:
- If using wireless telemetry, simply plug the telemetry devices into the flight controller and GCS (assuming that they are configured with the correct baud rate).
- If using doing a pass-through using an on-board computer:
  - If using a PX4-based autopiliot, you must [enable the companion computer interface](https://dev.px4.io/en/ros/offboard_control.html) on your autopilot.

Now, with the telemetry connection established, and find out the device name on the computer that it is plugged into (it will most likely be something like: `/dev/ttyUSB0`).

MAVROS comes with a selection of launch files that you can use to connect straight to the UAV. It is recommended you copy these to a local directory so you can edit them freely without having to worry about your setup getting erased when you perform an update. The following commands will create an area to keep your personal launch files, and copy in the template MAVROS ones.
```sh
mkdir -p ~/catkin_ws/launch
cd ~/catkin_ws/launch

roscp mavros px4.launch ./
roscp mavros px4_pluginlists.yaml ./
roscp mavros px4_config.yaml ./
```

The three files that have been copied into your launch directory do the following:
* px4.launch: is the generic launch file
* px4_pluginlists.yaml: a whitelist or blacklist of plugins for MAVROS to load ([check here](https://gist.github.com/pryre/109f13a93b9ea2ba9f17b20ad6b259ef) for a good whitelist for most systems)
* px4_config.yaml: a configuration file for all plugins

You will need to change a few things before you can actually launch MAVROS. First off, you have to tell the launch file where to look to find the `pluginlists` and `config` files. Open the launch file, and look for the lines:
```xml
<arg name="pluginlists_yaml" value="$(find mavros)/launch/px4_pluginlists.yaml" />
<arg name="config_yaml" value="$(find mavros)/launch/px4_config.yaml" />
```
These must be changed to the directory where your local copies are. For example:
```xml
<arg name="pluginlists_yaml" value="/home/USERNAME/catkin_ws/launch/px4_pluginlists.yaml" />
<arg name="config_yaml" value="/home/USERNAME/catkin_ws/launch/px4_config.yaml" />
```

Secondly, you will need to tell MAVROS what port and baud rate to use. Look for the line:
```xml
<arg name="fcu_url" default="/dev/ttyACM0:57600" />
```
And change it to match your setup. For example:
```xml
<arg name="fcu_url" default="/dev/ttyUSB0:115200" />
```
Or:
```xml
<arg name="fcu_url" default="/dev/ttyUSB0:921600" />
```

With the launch files configured, you can run MAVROS with the following command:
```sh
roslaunch ~/catkin_ws/launch/px4.launch
```
As MAVROS starts, it will spit out a lot of messages. The last message that will be displayed before the autopilot is connected will say something along the lines of:
```
MAVROS started. MY ID 1.240, TARGET ID 1.1
```
If you get more messages after that, then your configuration worked! If not, the you may have got your serial port or baud rate incorrect.

#### UAV Position Control with the QUTAS Flight Stack
Due to the intricacies of using GPS enabled autopilots indoors, better results may be achieved using a ROS-based control stack to perform indoor position control of an autopilot.

An example of the launch file is provided in the `qutas_lab_450` package. To get the example running:
```sh
mkdir -p ~/catkin_ws/launch

roscp qutas_lab_450 px4_flight_control.launch ~/catkin_ws/launch/control.launch
```

From here, you will need to edit the newly created `control.launch` file to specify your UAV:
```sh
nano ~/catkin_ws/launch/control.launch
```
Then change the following lines to the appropriate values for "uav_name" and the home file directory ("uavusrgX"):
```xml
<arg name="uav_name" default="uav" />
```

This file will start the position control node (`spar`) as well as `mavros` and some other useful nodes.

To launch the system, run:
```sh
roslaunch ~/catkin_ws/launch/control.launch
```

#### First Flight
It is recommended that before attempting the first flight, you detach the propellers and manually move the UAV around the flight area to ensure the navigation and position control is operating as expected. It may be useful to view the feedback data from mavel/contrail in _rviz_ to ensure the UAV is being guided to the correct location, then move the UAV to that location and ensure that the waypoint, etc., is registered as being reached by contrail.

---
**Note:** Before continuing, the takeoff test waypoints in the `qutas_lab_450` are OK for your flight area:
- Takeoff: a single waypoint at location `[0.0,0.0,1.0]` with heading `[0.0]`.
- Landing: a single waypoint at location `[0.0,0.0,-0.2]` with heading `[0.0]` (the negative Z value is to ensure a nice landing).

---

To get the environment running, in separate terminals, run the following commands:
```sh
roslaunch qutas_lab_450 environment.launch
```
```sh
roslaunch ~/catkin_ws/launch/px4.launch
```
```sh
roslaunch ~/catkin_ws/launch/control.launch
```
```sh
roslaunch qutas_lab_450 takeoff_test.launch
```

Here is a rough checklist to ensure the system is running as expected:
- The backend (`qutas_lab_450 environment.launch`) displays that _vicon\_bridge_ has located and is tracking the UAV.
- MAVROS (`~/catkin_ws/launch/px4.launch`) has successfully connected to the UAV, and it is ready to be controlled.
- The flight plan (`qutas_lab_450 takeoff_test.launch`) loads in and runs a basic takeoff/landing waypoint flight.
- Mavel (`~/catkin_ws/launch/control.launch`) displays that it has received a path and is only waiting for the UAV to be armed.
- RVIZ and RQT are running as expected, and any data displayed looks correct

Once you have verified that the system is running as expected, use the MAVROS GUI in _rqt_ to do the arming procedure:
1. Set the flight mode to "OFFBOARD" (and ensure that the autopilot accepts the mode change in the MAVROS terminal).
2. Send the "ARM" command.

You UAV should now perform a takeoff, and with any luck, will fly up and hover at the 1-metre waypoint, then land. You will have to manually disarm the UAV once it has landed.

#### Custom Flight Paths

Once you have performed a successful take-off test, the system should be ready to perform some autonomous navigation.

---

<details><summary>Preparing a Custom Flight Path</summary>

The first step is to copy across the launch file for that will perform your guidance:

```sh
cd ~/catkin_ws/launch

roscp qutas_lab_450 takeoff_test.launch ./guidance.launch
```

This will give you a new launch file in your catkin workspace launch directory that you can use to run missions. Running the following command will repeat the take-off test above:

```sh
roslaunch ~/catkin_ws/launch/guidance.launch
```

To load a different path plan, change the line:
```
<rosparam command="load" file="$(find qutas_lab_450)/config/takeoff_test.yaml"/>
```
To:
```
<rosparam command="load" file="/PATH/TO/PLAN.yaml"/>
```

</details>

---

## Tuning the Position Controller
When using _mavel_ to perform position control...TODO!

## Controlling Axillary PWM Channels with MAVROS
Please find an example node for PWM overrides [here](https://github.com/qutas/egh450_robin_servo_control).

## UAV Position Control with the PX4 Firmware
_TODO_

#### Temporary Resources
* [External Position Estimation](https://dev.px4.io/en/ros/external_position_estimation.html)
* [MAVROS Mocap Pose Plugin](http://wiki.ros.org/mavros_extras#mocap_pose_estimate)
* [Offboard Control](https://dev.px4.io/en/ros/offboard_control.html)
* [MAVROS Offboard Example](https://dev.px4.io/en/ros/mavros_offboard.html)
* [QUTAS Sample Code for MAVROS Offboard](https://github.com/qutas/kinetic_sample_packages/tree/master/kinetic_sample_mavros_guider)

#### Making Sure Indoor PX4-Based UAVs do not Fly into the Roof if Something Goes Wrong
By default, the PX4 Firmware failsafes are set to "Return to Launch" in the case of most emergencies. With the default parameters, this also means that the UAV will attempt to fly up to 30m, and navigate back to [0,0,30] before attempting a landing procedure.

The ideal is to have the failsafe in any condition to land immediately.
[Failsafe Settings](https://docs.qgroundcontrol.com/en/SetupView/Safety.html)

If you are performing any type of navigation, you should be able to use the custom mode "AUTO.LAND" to request an immediate landing.

---
**Note:** Due to the constantly changing firmware, you should ensure you have some sort of plan in case of an emergency (i.e. manual override). There are many different parameters that control "AUTO" modes, so ensure you have set any that may relate to the modes you are trying to work with.

---

</details>

---

## Path-Planning & Navigation
[These guides will be released shortly]

## On-board Image Processing
[These guides will be released shortly]

## Payload & Deployment
[These guides will be released shortly]

## Operator Interfaces
[These guides will be released shortly]
