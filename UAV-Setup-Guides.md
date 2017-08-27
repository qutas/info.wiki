## Basic configuration
As of time of writing, a basic configuration for an UAV with an on-board computer would use the following pieces of software to operate:
* Operating System (Linux) - ideally some version of Ubuntu for best support with ROS
* Robotic Operating System (ROS) - to allow modular and expandable software development
* An flight controller / autopilot bridge - to allow communication with some form of a low-level controller
* Navigation software - to command the flight controller on what to do
* Data collection / processing - whatever else is required for the UAV to complete it's task

With this "typical" type of setup, there can be many choices for hardware, but it usually looks something like the following:
* Airframe - any type of autopilot-supported configuration
* Autopilot - PixHawk (or MavLink compatible)
* Computer - a SoC-type device (capable of running Ubuntu)

## MAVROS First Steps
It is assumed that you have configured your autopilot, installed ROS, and set up a catkin workspace (located at ~/catkin_ws).

Interfacing the autopilot with ROS is the next big step. To do this, the MAVROS software is highly recommended.
#### Installation
On Ubuntu, MAVROS is supported and available through the official ROS repositories. There are 2 main packages, "mavros" and "mavros-extras". It is recommended that both are installed.

For example, in ROS Kinetic:
```sh
sudo apt install ros-kinetic-mavros ros-kinetic-mavros-extras
```

From here, it is recommended that you look at the [MAVROS ROS Wiki](http://wiki.ros.org/mavros) to learn about each of the different plugins that are available.

#### Configuration
First up, you must [enable the companion computer interface](https://dev.px4.io/en/ros/offboard_control.html) on your autopilot. Now, plug autopilot's Telem2 Port into the computer using a USB-Serial adapter, and find out the device name (it should look something like "/dev/ttyUSB0").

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
* px4_pluginlists.yaml: a whitelist or blacklist of plugins for MAVROS to load ([check here](https://gist.github.com/pryre/109f13a93b9ea2ba9f17b20ad6b259ef) for a good starting point)
* px4_config.yaml: a configuration file for every plugin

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

## UAV Position Control with the QUTAS Flight Stack
Due to the intricacies of using GPS enabled autopilots indoors, better results may be achieved using a ROS-based control stack to perform indoor position control of an autopilot. This provides the additional benefit being able to use a cheap flight controller rather than a complete autopilot.

There are a few major downsides however:
- Depending on your ideal autopilot choice, it may be some work to switch from the QUTAS Flight Stack
- Due to the need to run flight-critical software off-board the flight controller, the on-board computer must be powerful, or a low-latency, highly reliable communication link must exist to the ground station

[[https://raw.github.com/qutas/info/master/Resources/qutas_flight_stack.png|alt=Example_Flight_Stack]]

As an example that may represent a typical indoor flying area, you will at least need to following:
- A position measurement (or a bridge from a motion capture system. e.g. vicon\_bridge)
- An odometry estimation (using _pose\_odom\_node from the _mavel_ package)
- Some form of navigation software (a simple waypoint script for example)
- A position controller (using _mavel_)
- An autopilot bridge (_mavel_ was developed with _mavros_ in mind, but anything that accepts an attitude command could work)

[[https://raw.github.com/qutas/info/master/Resources/mavel_flowchart.png|alt=Mavel_Flowchart]]

To use the _mavel_ package, you must give it a stable steam of odometry messages, as well as some form of navigation goals. The navigation goals, or setpoints, can be either position, velocity, or acceleration. The control is performed in the frame the odometry message is given in (e.g. world frame), so ensure that the setpoints are also in this frame.

Once a stream of odometry measurements and setpoint commands has been established, then mavel will begin transmission of attitude and thrust setpoints. It is recommended that the navigation either does not send navigation goals until the UAV is armed and ready to fly (_mavel_ will send 0 attitude and thrust commands from launch to establish a steam with the autopilot).