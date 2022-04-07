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
* Autopilot - PixHawk (running the [PX4](https://px4.io) firmware)
* Computer - a SoC-type device (capable of running Ubuntu)

## First Steps
#### Understand the Tools (and Using ROS)
1. Understand [what is ROS](ROS#what-is-ros).
2. Understand [why we use ROS](ROS#why-use-ros).
3. Take note of what [useful resources](ROS#useful-resources) are available.
4. Take note of the general [ROS wiki tutorials](http://wiki.ros.org/ROS/Tutorials).

#### A Flying Prototype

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
6. Install and plan out development for any additional software:
   1. Common Setup: Follow the steps listed in the [QUTAS Flight Stack](UAV-Setup-Guides-(2021)#the-qutas-flight-stack) guide below.
   2. Autopilot & Navigation: Follow the steps listed in the [Autopilot & Flight Control](UAV-Setup-Guides-(2021)#autopilot--flight-control) guide below.
   3. Imagery Processing:
     - See the [Image Processing - ROS Interfaces](Imagery-&-Cameras#ros-interfaces) page for information on configuring your camera and loggind data.
	 - Follow the steps listed in the [On-Board Image Processing](UAV-Setup-Guides-(2021)#on-board-image-processing) guide below.
   4. Payload & Deployment: Follow the steps listed in the [Payload & Deployment](UAV-Setup-Guides-(2021)#payload--deployment) guide below.
   5. Operator Interfaces: Follow the steps listed in the [Operator Interfaces](UAV-Setup-Guides-(2021)#operator-interfaces) guide below.

</details>

---

#### Moving Past a Prototype (to Automate the System)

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
     - Example in the [uavasr_emulator package example](https://github.com/qutas/uavasr_emulator/blob/master/launch/emulator.launch)).
     - Run it with: `roslaunch uavasr_emulator emulator.launch`.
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

## The QUTAS Flight Stack

---

<details><summary>Click here to see more</summary>

#### QFS Packages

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
- Installed and configured `wstool` and `rosdep`:
```
sudo apt-get install python3-wstool python3-rosdep
sudo rosdep init
rosdep update
```
- Setup any additional access programs (i.e. SSH) if [remote access](General-Computing#Remote-Access) is needed.

#### Setup
First we need to prepare the workspace:
```sh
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
```

Next, make sure you have all the prerequisite packages installed:
```sh
rosdep install --from-paths src --ignore-src -r -y
```

Next, compile your workspace:
```
catkin_make
source ~/catkin_ws/devel/setup.bash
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
The PX4 firmware is used to perform a majority of the on-board flight control tasks. This guide has been written and tested with [Version 1.11.2](https://github.com/PX4/PX4-Autopilot/releases/tag/v1.11.2). Information on configuring PX4 autopilots can be [found here](http://docs.px4.io/en/config/).

Install QGroundControl in your local machine using [these instructions](https://docs.qgroundcontrol.com/master/en/getting_started/download_and_install.html#download-and-install). This guide has been written and tested with [Version 4.1.3](https://github.com/mavlink/qgroundcontrol/releases/tag/v4.1.3). 

General process to setup PX4 for the flight envirionment is as follows. Open QGroundControl, connect your FCU using a USB cable and flash the latest stable firmware. Calibrate (or recalibrate) your vehicle sensors using QGroundControl. Once you have flashed the new firmware you will need to run through the necessary calibration steps for your UAV and the px4 firmware. Connect the UAV to QGroundControl to perform the following calibration steps.

Then a number of flight controller parameters need to be edited within the QGroundControl software in order to enable VICON based localisation:
```
EKF2_EV_DELAY = 50  // Default 175
EKF2_AID_MASK = 24  // Enable Bits 3 and 4 (Vision Position and Vision Yaw Fusion) and Disable GPS Fusion
EKF2_HGT_MODE = 3   // Disable Barometric Height and Enable Vision Height
RTL_RETURN_ALT = 2  // These edit the failsafe mode to prevent crashing into the ceiling
RTL_DESCEND_ALT = 2
```

Finally, configure the flight controller to accept input from the on-board computer using the `TELEM2` port ([further details](https://docs.px4.io/master/en/companion_computer/pixhawk_companion.html)):
```
MAV_1_CONFIG = TELEM 2 // MAV_1_CONFIG is often used to map the TELEM 2 port to the correct settings
MAV_1_MODE = Onboard   // Sets the expected input type to be from an "onboard" system
SER_TEL2_BAUD = 921600 // A baudrate 921600 or higher recommended for on-board applications 
```

Remember to connect your on-board computer to the flight controller using a [USB to UART Adaptor](https://docs.px4.io/master/en/companion_computer/pixhawk_companion.html#hardware-setup)! 

#### MAVROS First Steps
It is assumed that you have configured your autopilot, installed ROS, and set up a catkin workspace (located at ~/catkin_ws).

Interfacing the autopilot with ROS is the next big step. To do this, the MAVROS software is highly recommended.

###### Installation

---

<details><summary>Installation Steps</summary>

On Ubuntu, MAVROS is supported and available through the official ROS repositories. There are 2 main packages, "mavros" and "mavros-extras". It is recommended that both are installed. Run the following commands ([reference material](https://github.com/mavlink/mavros/blob/master/mavros/README.md#binary-installation-deb)):

```
sudo apt install ros-noetic-mavros ros-noetic-mavros-extras
```

To finish the installation, a set of geographic datasets may need to be installed (this may cause MAVROS will not start):

```sh
roscat mavros install_geographiclib_datasets.sh | sudo bash
```

</details>

---

Make sure to follow the instructions on [accessing serial adpaters in linux](General-Computing#serial-adapters). Now, with the telemetry connection established, and find out the device name on the computer that it is plugged into (it will most likely be something like: `/dev/ttyUSB0`). Note this down, as it will be used in the next step!

Before continuing, it is recommended that you look at the [MAVROS page on the ROS Wiki](http://wiki.ros.org/mavros) to learn about each of the different plugins that are available.

#### Position Control with the QUTAS Flight Stack and MAVROS
Due to the intricacies of using GPS enabled autopilots indoors, better results may be achieved using a ROS-based control stack to perform indoor position control of an autopilot.

The `qutas_lab_450`, `spar`, and `mavros` packages come with a selection of launch files that you can use to connect straight to the UAV. It is recommended you copy these to a local directory so you can edit them freely without having to worry about your setup getting erased when you perform an update. The following commands will create an area to keep your personal launch files, and copy in the template ones.

To get the base position control software ready for configuration, run:
```sh
mkdir -p ~/catkin_ws/launch

roscp qutas_lab_450 px4_flight_control.launch ~/catkin_ws/launch/control.launch
roscp mavros px4_pluginlists.yaml ./
roscp mavros px4_config.yaml ./
```

The three files that have been copied into your launch directory do the following:
* control.launch: is the generic launch file that loads `spar` and `mavros` (and some other useful ones!)
* px4_pluginlists.yaml: a whitelist or blacklist of plugins for MAVROS to load (see the [list of plugins](http://wiki.ros.org/mavros/Plugins) for more information)
* px4_config.yaml: a configuration file for all plugins


From here, you will need to edit the stock `control.launch` file to specify your UAV:
```sh
nano ~/catkin_ws/launch/control.launch
```
Then change the following lines to the appropriate values for "uav_name" and the home file directory ("uavusrgX"):
```xml
<arg name="uav_name" default="uav" />
```
Next, you must tell the launch file where to look to find the `pluginlists` and `config` files. Open the launch file, and look for the lines:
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

With the launch files configured, you can run the control programs with the following command:
```sh
roslaunch ~/catkin_ws/launch/control.launch
```

As MAVROS starts, it will spit out a lot of messages. The last message that will be displayed before the autopilot is connected will say something along the lines of:
```
MAVROS started. MY ID 1.240, TARGET ID 1.1
```
If you get more messages after that, then your configuration worked! If not, the you may have got your serial port or baud rate incorrect.

Spar will also output some messages to tell you that it is connected and ready to fly (they have a preceeding `[Spar]` label on them),

#### First Automated Flight
It is recommended that before attempting the first flight, you detach the propellers and manually move the UAV around the flight area to ensure the navigation and position control is operating as expected. It may be useful to view the feedback data from the flight controller (`/mavros/local_position/pose`) in _rviz_ to ensure the UAV thinks it is in the correct location. It may also be good to visualise feedback from `spar` as well!

To get the environment running, in separate terminals, run the following commands (remember to configure [Distributed ROS](ROS#Distributed-ROS) first)...

...On the on-board computer:
```sh
roslaunch qutas_lab_450 environment.launch
```
```sh
roslaunch ~/catkin_ws/launch/control.launch
```
You should have feedback of the system connecting

...On the GCS:
```sh
rosrun spar_node takeoff_and_land
```

Here is a rough checklist to ensure the system is running as expected:
- The backend (`qutas_lab_450 environment.launch`) displays that _vrpn\_client\_ros_ has located and is tracking the UAV.
- MAVROS (`~/catkin_ws/launch/control.launch`) has successfully connected to the UAV, and it is ready to be controlled:
	- `CON: Got HEARTBEAT, connected. FCU: PX4 Autopilot`
- Spar has connected to MAVROS and the autopilot (`qutas_lab_450 takeoff_test.launch`):
  - `[Spar] Recieved pose...`
  - `[Spar] Recieved mav_state...`
- You can also start RVIZ and RQT to check any data displayed looks correct

Once you have verified that the system is running as expected, use the MAVROS GUI in _rqt_ to do the arming procedure:
1. Set the flight mode to "OFFBOARD" (and ensure that the autopilot accepts the mode change in the MAVROS terminal).
2. Send the "ARM" command.

You should now see reported actions from `mavros` confirming arming, and `spar` confirming take-over of control:
- `[Spar] Started action server!`
- `[Spar] flight action: Accepted`

You UAV should now perform a takeoff, and with any luck, will fly up and hover at the 1-metre waypoint for a few seconds, then land. You _may_ have to manually disarm the UAV once it has landed.

#### Custom Flight Paths

Once you have performed a successful take-off test, the system should be ready to perform some autonomous navigation. Spar provides two example scripts to test waypoint navigation.

To make copies of them for editing:
```sh
cd ~/catkin_ws
roscp spar_node demo_wp ./
roscp spar_node demo_wp_roi ./
```

The first file is a simple 4-waypoint test. The second file is a 4-waypoint test with a _Region of Interest_ (ROI) interrupt (see comments for more details).

Go through these files, understand them, and edit them as you wish. Note, these files will not perform a take-off as well. It is possible for you to integrate this functionality (see the `spar` `takeoff` script).

To run the files:
```
cd ~/catkin_ws
./demo_wp
```
...or:
```sh
cd ~/catkin_ws
./demo_wp_roi
```

</details>

---

## Path-Planning & Navigation

---

<details><summary>Click here to see more</summary>

#### Interfacing with Spar

Spar acts as a a sort of [daemon](https://en.wikipedia.org/wiki/Daemon_(computing)) to handle the path-planning and navigation integration with the flight controller. It presents a [ROS action](http://wiki.ros.org/actionlib) that allows high-level control of the mission planning routines (_e.g._ "take-off", "go to", "stop", and "land").

There are multiple tools provided as part of the `spar_node` package for command-line use (see the `spar_node` [readme](https://github.com/qutas/spar/blob/main/spar_node/README.md#usage). You can test the opreation of these tools in simulation using the [UAVASR Emulator](https://github.com/qutas/uavasr_emulator), and some of the pre-configured examples in the `spar` package (this assumes you are already familiar with running ROS nodes):
- Terminal #1 (start ROS):
```sh
roscore
```
- Terminal #2 (start simulation -- close and reopen this node to reset the simulation):
```sh
roslaunch spar_node spar_uavasr.launch
```
- Terminal #3 (vizualisation -- optional):
```sh
rviz
```
Note: make sure you add a [Pose plugin](http://wiki.ros.org/rviz/DisplayTypes/Pose) to view the current pose of UAV. You should set the pose topic to be `/uavasr/pose`.

You can then run the following in a new terminal to command a take-off:
- Terminal #4:
```
rosrun spar_node takeoff
```
After take-off, the drone will be commanded to maintain a position hold at the take-off location. You can get it to move around the room by using the `goto` command:
- Terminal #4:
```
rosrun spar_node goto 3 2 1
```
You should now see the drone move to the location: `[x=3,y=2,z=1]`. You can use the command `rosrun spar_node goto --help` to see more options for this command. Also, check the `spar_node` [readme](https://github.com/qutas/spar/blob/main/spar_node/README.md#usage) for information on the other commands you can run.

You test your own navigation script with the following minimal example:
```Python
#!/usr/bin/env python3

import sys

import rospy
import actionlib
from actionlib_msgs.msg import GoalStatus
from spar_msgs.msg import FlightMotionAction, FlightMotionGoal

def send_wp(spar_client, x, y, z, yaw):
	goal = FlightMotionGoal()
	goal.motion = FlightMotionGoal.MOTION_GOTO
	goal.position.x = x
	goal.position.y = y
	goal.position.z = z
	goal.yaw = yaw
	goal.velocity_vertical = 1.0
	goal.velocity_horizontal = 1.0
	goal.yawrate = 1.0
	goal.wait_for_convergence = True	# Wait for our takeoff "waypoint" to be reached
	goal.position_radius = 0.2
	goal.yaw_range = 0.2

	spar_client.send_goal(goal)
	 # If shutdown is issued, cancel current mission before rospy is shutdown
	rospy.on_shutdown(lambda : spar_client.cancel_goal())
	# Wait for the result of the goal
	spar_client.wait_for_result()

	# Output some feedback for our motion
	return spar_client.get_state() == GoalStatus.SUCCEEDED

def main():
	# Initialise ROS
	rospy.init_node('nav_test', anonymous=True)
	# Get our action namespace (where to send flight commands to)
	action_ns = rospy.get_param("~action_topic", 'spar/flight')

	# Create our action client
	spar_client = actionlib.SimpleActionClient(action_ns, FlightMotionAction)
	rospy.loginfo("Waiting for spar...")
	spar_client.wait_for_server()

	# This will lock the thread until it is "done"
	# Make sure "ros is ok" in case we hit CTRL-C while waiting above
	if not rospy.is_shutdown():
		# Send the flight command
		rospy.loginfo("Sending preset waypoint...")
		success = send_wp(spar_client, -1.0, -1.0, 1.0, 0.0)

		# If we had an error, print and stop sending
		if success:
			rospy.loginfo("Waypoint reached!")
		else:
			rospy.logerr("Waypoint failed!")

if __name__ == '__main__':
	try:
		main()
	except rospy.ROSInterruptException:
		pass
```

Spar is bundled with two 'starting point' examples for creating your own flight guidance system. It is recommended that after testing and understanding the example above, you read through and test these examples:
- [demo_wp](https://github.com/qutas/spar/blob/main/spar_node/scripts/demo_wp):
  - Performs a preset '4-waypoint' task from with a range of configurable settings (waypoint radius, movement speed, etc.)
  - Terminal #4:
```
rosrun spar_node demo_wp
```
- [demo_wp_roi](https://github.com/qutas/spar/blob/main/spar_node/scripts/demo_wp_roi):
  - Performs a preset '4-waypoint' task, with additional code to perform a diversion and continuation if a geometry_msgs/PoseStamped message is recieved.
  - Terminal #4:
```
rosrun spar_node demo_wp_roi
```

If you have followed the previous steps in "Custom Flight Paths" section of [Autopilot & Flight Control](https://github.com/qutas/info/wiki/UAV-Setup-Guides-(2021)#autopilot--flight-control), you will be able to start modifying these examples imidiately. Either one should provide a suitable starting point for more advanced mission planning. However, be aware that is slightly complex to monitor an action while also monitoring another input stream (_e.g._ for a notification to stop at the current location). The second example, `demo_wp_roi`, implements the additional steps required to do this, and is suitable for more complex tasks such as stopping and resuming a mission.

#### Interfacing with Breadcrumb
Breadcrumb handles some of the background work required to perform navigation in a cluttered environment by offering a [ROS service](http://wiki.ros.org/Services) that will calculate an [A* flight plan](https://en.wikipedia.org/wiki/A*_search_algorithm).

A minimum example is shown below. Before continuing, make sure you have [downloaded breadcrumb](https://github.com/qutas/breadcrumb#download--compile), and are [running it successfully](https://github.com/qutas/breadcrumb#running-breadcrumb) (you will have to also start the `uavusr_emulator`, or something similar, to provide an occupancy grid for breadcrumb to use).
```sh
#!/usr/bin/env python3

import rospy

from breadcrumb.srv import RequestPath
from breadcrumb.srv import RequestPathRequest

if __name__ == '__main__':
	# Setup ROS
	rospy.init_node('path_planner', anonymous=True)

	# Wait to connect with Breadcrumb
	# Code will error if you try to connect to a service
	# that does not exist
	rospy.wait_for_service('/breadcrumb/request_path')
	srvc_bc = rospy.ServiceProxy('/breadcrumb/request_path', RequestPath)

	# Set up a path request for breadcrumb
	req = RequestPathRequest()
	req.start.x = -1.5
	req.start.y = -1.5
	req.start.z = 1.0
	req.end.x = 1.5
	req.end.y = 1.5
	req.end.z = 1.0

	res = srvc_bc(req)

	# Breadcrumb will return a vector of poses if a solution was found
	# If no solution was found (i.e. no solution, or request bad
	# start/end), then breadcrumb returns and empty vector
	if len(res.path.poses) > 0:
		# Loop through the solution returned from breadcrumb
		for i in range(len(res.path.poses) - 1):
			rospy.loginfo("    [%0.2f;%0.2f;%0.2f]",
						  res.path.poses[i].position.x,
						  res.path.poses[i].position.y,
						  res.path.poses[i].position.z)
	else:
		rospy.logerr("solution not found")
```

A more in-depth example (for multiple waypoints) is as follows:
```python
#!/usr/bin/env python3

import rospy

from breadcrumb.srv import RequestPath
from breadcrumb.srv import RequestPathRequest

if __name__ == '__main__':
	# Setup ROS
	rospy.init_node('path_planner', anonymous=True)

	# List of waypoints (XYZ-Yaw)
	waypoints = [[-1.0,-1.0,0.0,0.0],
				 [ 1.5,-1.0,0.0,0.0],
				 [ 1.5, 1.5,0.0,0.0]]

	# Wait to connect with Breadcrumb
	# Code will error if you try to connect to a service
	# that does not exist
	rospy.wait_for_service('/breadcrumb/request_path')
	srvc_bc = rospy.ServiceProxy('/breadcrumb/request_path', RequestPath)

	# Loop through the list of waypoints
	for i in range(len(waypoints)-1):
		# Set up a path request for breadcrumb
		req = RequestPathRequest()
		req.start.x = waypoints[i][0]
		req.start.y = waypoints[i][1]
		req.start.z = waypoints[i][2]
		req.end.x = waypoints[i+1][0]
		req.end.y = waypoints[i+1][1]
		req.end.z = waypoints[i+1][2]

		res = srvc_bc(req)

		# Breadcrumb will return a vector of poses if a solution was found
		# If no solution was found (i.e. no solution, or request bad
		# start/end), then breadcrumb returns and empty vector
		# XXX: You could also use res.path_sparse (see breadcrumb docs)
		if len(res.path.poses) > 0:
			# Print the path to the screen
			rospy.loginfo("Segment %i:", i+1)
			rospy.loginfo("[%0.2f;%0.2f;%0.2f] => [%0.2f;%0.2f;%0.2f]",
						  req.start.x,req.start.y,req.start.z,
						  req.end.x,req.end.y,req.end.z)

			# Loop through the solution returned from breadcrumb
			for i in range(len(res.path.poses) - 1):
				rospy.loginfo("    [%0.2f;%0.2f;%0.2f]",
							  res.path.poses[i].position.x,
							  res.path.poses[i].position.y,
							  res.path.poses[i].position.z)
		else:
			rospy.logerr("solution not found")
```

Typical implementations of breadcrumb are as an "off-line path-planner", meaning that the system is to be run prior to starting the flight component of a mission (rather than "on-line", which would provide planning live during the mission). While either method is possible, it is typically much easier to do as much planning in advance as possible. A common approach is to defile a "high-level waypoint list", as in the example above, then use breadcrumb to refine these into a longer "low-level waypoint list". This lower-level list can then be used in the guidance examples above to command the system during flight.

#### Using TF2 for Frame transformations:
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

</details>

---

## On-board Image Processing

---

<details><summary>Click here to see more</summary>

#### Connecting a Camera Interface
If utilizing a low-cost on-board camera, will most likely be presented with either a standard USB camera, or a Raspberry Pi Camera. It is recommended that you use [video_stream_opencv](http://wiki.ros.org/video_stream_opencv) and [raspicam_node](https://github.com/fervanegas/raspicam_node) respectively, however some alternative options are listed in the [Imagery & Cameras - Useful Applications](Imagery-&-Cameras#useful-applications) section.

Regardless of the choice, the most convenient option going forward to preparing your subsystem will be to start by creating a launch file, as it will allow you to launch a camera interface, your image processing nodes, and also perform any interfacing between them, all in one step.

Firstly, create a new file somewhere easily accessible:
```sh
mkdir -p ~/catkin_ws/launch
nano ~/catkin_ws/launch/img_subsystem.launch
```
Now, copy in the appropriate launch file example from ([video_stream_opencv](http://wiki.ros.org/video_stream_opencv#Usage) or [raspicam_node](https://github.com/fervanegas/raspicam_node/blob/indigo/launch/camerav2_1280x960_10fps.launch)). Save and exit.

You should now be able to open two terminals:
1. Run: `roslaunch ~/catkin_ws/launch/img_subsystem.launch`
2. Run `rqt`, add in an image view plugin, and select the image topic from your camera node.

#### Camera Calibration
Performing a camera calibration is a fairly critical task to ensure that any calculations that are performed using your imagery are as correct as they could possibly be. For a standard monocular camera, check the [Monocular Camera Calibration](http://wiki.ros.org/camera_calibration/Tutorials/MonocularCalibration) tutorial.

---
**Note:** If you are calibrating a Raspberry Pi camera that is running `raspicam_node`, you will need to use a slightly different process as the raw image stream is disabled by default. Refer to [these instructions on the node's README](https://github.com/fervanegas/raspicam_node#calibration) for further information.

**Remember to set the board size and square size correctly when running the above instructions (specifically the `--size 8x6` and `--square 0.074` parts in the commands on their README)!**

---

Once the camera calibration has been completed, remember to "commit" the final results. This _should_ instruct your camera node to save them internally, such that they are automatically loaded when the camera node starts. Restarting your camera node should give a message that looks like:

```
[ INFO] [...]: Camera calibration file /home/piros/.ros/camera_info/camera_v2_460x380.yaml loaded!
```

#### Image Processing
A simple image processing script for Python is provided below:
```Python
#!/usr/bin/env python3

import sys
import rospy
import cv2
from std_msgs.msg import String
from sensor_msgs.msg import CompressedImage
from cv_bridge import CvBridge, CvBridgeError

class ImageProcessor():
	def __init__(self):
		# Set up the CV Bridge
		self.bridge = CvBridge()

		# Set up the subscriber (input) and publisher (output)
		self.sub_img = rospy.Subscriber('/raspicam_node/image/compressed', CompressedImage, self.callback_img)
		self.pub_img = rospy.Publisher('~image_raw/compressed', CompressedImage, queue_size=1)

		# Make sure we clean up all our code before exitting
		rospy.on_shutdown(self.shutdown)

	def shutdown(self):
		# Unregister anything that needs it here
		self.sub_img.unregister()

	def callback_img(self, msg_in):
		# Convert ROS image to CV image
		try:
			cv_image = self.bridge.compressed_imgmsg_to_cv2( msg_in, "bgr8" )
		except CvBridgeError as e:
			rospy.logerr(e)

		# ===================
		# Do processing here!
		# ===================
		gray = cv2.cvtColor(cv_image, cv2.COLOR_BGR2GRAY)

		cv2.circle(gray, (200, 200), 20, (0,255,0), thickness=2)
		# ===================

		# Convert CV image to ROS image and publish
		try:
			self.pub_img.publish( self.bridge.cv2_to_compressed_imgmsg( gray ) )
		except CvBridgeError as e:
			rospy.logerr(e)

if __name__ == '__main__':
	# Initialize
	rospy.init_node('egh450_image_processor', anonymous=True)

	ip = ImageProcessor()
	rospy.loginfo("[IMG] Processing images...")

	# Loop here until quit
	rospy.spin()
```

Once you have this running, you may want to look into the following tutorials for further information:
- Cascade Classifiers:
  - [Understanding Cascade Classifiers](https://docs.opencv.org/3.4/db/d28/tutorial_cascade_classifier.html)
  - [Training Cascade Classifiers](https://docs.opencv.org/3.4/dc/d88/tutorial_traincascade.html)
  - Code Snippet:
```
classifier = cv2.CascadeClassifier("~/cascade.xml")

def process_cascade(classifier, image):
    # "objects" is a list of tupples in the form: (x,y,w,h), e.g.:
    #     objects = process_cascade(classifier, image)
    #     for (x,y,w,h) in sign:
    #         image = cv2.rectangle(image,(x,y),(x+w,y+h),(255,0,0),2)

    gray = cv2.cvtColor(cv_image, cv2.COLOR_BGR2GRAY)
    objects = classifier.detectMultiScale(gray, 1.01, 1, minSize=(100,100))
    return objects
```

###### Extended Example (Full Node with Cascade Classifier)
[Image processor example](https://github.com/qutas/egh450_image_processor).

#### Target Estimation
[Target pose estimation using SolvePnP](https://github.com/qutas/egh450_target_solvepnp).

#### Skipping Images to Avoid Processing Lag
If you are experiencing lag with your processed images, it is possible that you are experiencing a buffer backlog. To avoid processing older messages, make the following changes to the [image processor example](UAV-Setup-Guides-(Imagery)#image-processing) above:
```Python

class ImageProcessor():
	def __init__(self):
		self.time_finished_processing = rospy.Time(0)
		# ...

	def callback_img(self, msg_in):
		if msg_in.header.stamp > self.time_finished_processing:
			# Convert ROS image to CV image
			try:
				cv_image = self.bridge.compressed_imgmsg_to_cv2( msg_in, "bgr8" )
			except CvBridgeError as e:
				print(e)

			# Rest of processing steps ...

			# Place the following below last line of code of this function (before changes)
			self.time_finished_processing = rospy.Time.now()
```
By adding this additional check on the timestamp of the image, the processor should discard images that were received during the processing steps. Thus, you should always end up processing the latest image (within some small margin).

</details>

---

## Payload & Deployment

---

<details><summary>Click here to see more</summary>

#### Test Node for Payload Actuation

Payload actuation can be achieved in a number of ways, although it is typically convenient to utilise existing on-board computational devices if possible (e.g. the on-board computer or the flight controller) as this reduces the amount of additional components and unnecessary weight.

Interfacing with a Raspberry Pi can be achieved by utilising the GPIO pins directly using a library like [RPi.GPIO](https://sourceforge.net/p/raspberry-gpio-python/wiki/Examples/). Once you have a working actuator, extending the functions of the GPIO so that it can be interfaced with other subsystems is then the more difficult part. However, ROS can be used to simplify this process.

---

**Note:** ROS does not work when run as a super user (e.g. using `sudo`). Running a ROS script with `sudo` may cause damage to your software setup! If your system is configured correctly, you should not need to use `sudo` to access the GPIO and run the following script. If you _must_ use `sudo`, then your system is not properly configured!

---

Interfacing with other subsystems can be achieved using a simple ROS node:
```py
#!/usr/bin/env python3
import rospy
import RPi.GPIO as GPIO
from std_msgs.msg import Bool

sub_a = None
chan_list = [11,12] # Set the channels you want to use (see RPi.GPIO docs!)

def callback_a(msg_in):
	# A bool message contains one field called "data" which can be true or false
	# http://docs.ros.org/melodic/api/std_msgs/html/msg/Bool.html
	# XXX: The following "GPIO.output" should be replaced to meet the needs of your actuators!
	if msg_in.data:
		rospy.loginfo("Setting output high!")
		GPIO.output(chan_list, GPIO.HIGH)
	else:
		rospy.loginfo("Setting output low!")
		GPIO.output(chan_list, GPIO.LOW)

def shutdown():
	# Clean up our ROS subscriber if they were set, avoids error messages in logs
	if sub is not None:
		sub_a.unregister()

	# XXX: Could perform some failsafe actions here!

	# Close down our GPIO
	GPIO.cleanup()

if __name__ == '__main__':
	# Setup the ROS backend for this node
	rospy.init_node('actuator_controller', anonymous=True)

	# Setup the GPIO
        GPIO.setup(chan_list, GPIO.OUT)

	# Setup the publisher for a single actuator (use additional subscribers for extra actuators)
	sub_a = rospy.Subscriber('/actuator_control/actuator_a', Bool, callback_a)

	# Make sure we clean up all our code before exiting
	rospy.on_shutdown(shutdown)

	# Loop forever
	rospy.spin()
```

Running that script will allow you to then send commands to the actuator:
```
rostopic pub /actuator_control/actuator_a std_msgs/Bool '{data: True}'
```

</details>

---

## Operator Interfaces

---

<details><summary>Click here to see more</summary>

#### Audible Alerts from the GCS
Many options exist for making audible noises, with a common option to use speech synthesizers like [espeak](http://espeak.sourceforge.net/) to read out text to the operator.

---

<details><summary>Click here to show code examples</summary>

To install espeak (and the Python bindings):
```sh
sudo apt install espeak python-espeak
```

To test the synthesizer in the command line:
```
espeak "Hello World!"
```

---

**Note:** If you experience errors with the above command, try running it with:
```
PA_ALSA_PLUGHW=1 espeak "Hello World!"
```

---

To use the python bindings:
```py
from espeak import espeak

espeak.synth("Hello World!")

# This loop is only needed to stop the script exiting
# This can be omitted if your program will not exit
# immediately after the synth
while espeak.is_playing():
	pass
```

---

**Note:** If you experience errors with the above command, try running it with (for example, if you saved the script as "speech.py"):
```
PA_ALSA_PLUGHW=1 python speech.py
```

---

ROS Integration example:
```py
import rospy
from std_msgs.msg import String

from espeak import espeak

def callback(msg_in):
	text = "I heard %s" % msg_in.data
	espeak.synth(text)
	rospy.loginfo(text)

if __name__ == "__main__":
	rospy.init_node('synth')
	pub = rospy.Subscriber("chatter", String, callback)

	try:
		rospy.spin()
	except rospy.ROSInterrupyException:
		pass
```

</details>

---

#### Displaying Custom Markers in RVIZ
In `rviz`, the plugin `Marker` allows you to set a specific marker in the world display, and is useful for all sorts of feedback to the operator. The `Marker` plugin listens for a [visualization_msgs/Marker](http://docs.ros.org/api/visualization_msgs/html/msg/Marker.html) message, and will display it accordingly.

---

<details><summary>Click here to show a code example of placing a marker in the "map" frame of reference</summary>

To publish a simple marker to rviz using Python:
```py
#!/usr/bin/env python3

import rospy
from visualization_msgs.msg import Marker

if __name__ == "__main__":
	rospy.init_node('node_name')
	pub = rospy.Publisher("tile_marker", Marker, queue_size=10, latch=True)

	# Set up the message header
	msg_out = Marker()
	msg_out.header.frame_id = "map"
	msg_out.header.stamp = rospy.Time.now()

	# Namespace allows you to manage
	# adding and modifying multiple markers
	msg_out.ns = "my_marker"
	# ID is the ID of this specific marker
	msg_out.id = 0
	# Type can be most primitive shapes
	# and some custom ones (see rviz guide
	# for more information)
	msg_out.type = Marker.CUBE
	# Action is to add / create a new marker
	msg_out.action = Marker.ADD
	# Lifetime set to Time(0) will make it
	# last forever
	msg_out.lifetime = rospy.Time(0)
	# Frame Locked will ensure our marker
	# moves around relative to the frame_id
	# if this is applicable
	msg_out.frame_locked = True

	# Place the marker at [1.0,1.0,0.0]
	# with no rotation
	msg_out.pose.position.x = 1.0
	msg_out.pose.position.y = 1.0
	msg_out.pose.position.z = 0.0
	msg_out.pose.orientation.w = 1.0
	msg_out.pose.orientation.x = 0.0
	msg_out.pose.orientation.y = 0.0
	msg_out.pose.orientation.z = 0.0

	# Make a square tile marker with
	# size 0.1x0.1m square and 0.02m high
	msg_out.scale.x = 0.1
	msg_out.scale.y = 0.1
	msg_out.scale.z = 0.02

	# Make the tile a nice opaque blue
	msg_out.color.r = 0.0
	msg_out.color.g = 0.2
	msg_out.color.b = 0.8
	msg_out.color.a = 1.0

	# Publish the marker
	pub.publish(msg_out)

	try:
		rospy.spin()
	except rospy.ROSInterrupyException:
		pass
```

To view the marker, simply run the python node, then in rviz, set the marker topic to `/tile_marker`.

</details>

---

<details><summary>Click here to show a code example of placing a marker using TF2</summary>

Instead of placing a marker at a point on the map, you could pick a frame of reference in TF2 and have rviz render the marker as though it was "attached" to that frame.

First, we will inject a "fake" target location into TF2 by adding a __static transformation__:
```sh
rosrun tf2_ros static_transform_publisher 1 1 0 0 0 0 map fake_target
```
The format for this command is "rosrun tf2_ros static_transform_publisher" to run the node, then "X Y Z Rx Ry Rz" where these are the location of the target and the roll, pitch, and yaw rotations, and finally "map" and "fake_target" are the __frame IDs__ to put into TF2. So, this command would place a frame of reference called "fake_target" at the location (1,1,0) with 0 rotation relative to the "map" frame.

At this point you could check the location of the fake target in rviz using the "TF Plugin" to see how this marker is placed, and to try moving it around by changing the input variables. For a real mission, a real estimate of the target would be used instead of creating a fake target frame of reference (i.e. it would be added to TF by the image processing system).

The second step is to place a marker that is attached to this frame of reference. Run the following Python code as a ROS node:
```py

import rospy
from visualization_msgs.msg import Marker

if __name__ == "__main__":
	rospy.init_node('node_name')
	pub = rospy.Publisher("tile_marker", Marker, queue_size=10, latch=True)

	# Set up the message header
	msg_out = Marker()
	msg_out.header.frame_id = "fake_target"
	msg_out.header.stamp = rospy.Time.now()
	msg_out.ns = "my_marker"
	msg_out.id = 0
	msg_out.type = Marker.CUBE
	msg_out.action = Marker.ADD
	msg_out.lifetime = rospy.Time(0)
	msg_out.frame_locked = True

	# Place the at the center of the frame of reference with no rotation
	msg_out.pose.position.x = 0.0
	msg_out.pose.position.y = 0.0
	msg_out.pose.position.z = 0.0
	msg_out.pose.orientation.w = 1.0
	msg_out.pose.orientation.x = 0.0
	msg_out.pose.orientation.y = 0.0
	msg_out.pose.orientation.z = 0.0

	msg_out.scale.x = 0.1
	msg_out.scale.y = 0.1
	msg_out.scale.z = 0.02
	msg_out.color.r = 0.0
	msg_out.color.g = 0.2
	msg_out.color.b = 0.8
	msg_out.color.a = 1.0

	# Publish the marker
	pub.publish(msg_out)

	try:
		rospy.spin()
	except rospy.ROSInterrupyException:
		pass
```

Viewing the marker in rviz is then the same as the previous example. Changing the variables in the first command (i.e. moving the frame of reference) will cause the marker to also move without needing to restart the node.

</details>

---

</details>

---
