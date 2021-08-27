## What is ROS?
The Robotic Operating System (ROS) is a management solution for real-time robotic software. ROS provides simple and robust interfaces for communication between software, while allowing for the complete logging of the system. Most popular software packages, such as OpenCV, Mavlink, Python, and MatLab, have a ROS compatible component to allow for easy integration. Additionally, there is a huge amount of user packages available on the community network.

## Why use ROS?
The primary usefulness of ROS is in the libraries available as part of the ROS environment, and how simple they make it to develop modular and interchangeable software. The idea behind developing software in this way is that it allows us to develop both tools that are useful for multiple use cases, as well as tools that are very good at solving a specific problem with as little complexity in the specific node, which aids in development, debugging, and understanding for others. For the most systems, there is no noticeable delay within the system, and if best conventions are followed, a highly dynamic system can be developed without many losses in performance.

The use of different Nodes to handle different problems also allows ease of splitting and integrating intermediate software or data visualizations without any additional programming. It also allows use to collect and analyze data after the experiment and replay the results in "real-time", which allows accurate testing of different methods on real data with no additional effort.

[[https://raw.github.com/qutas/info/master/Resources/ros_concepts1.png|alt=ros_concepts]]

Another major advantage of ROS is that it provides access as a Distributed Network. Each and any node can be ran on different hardware, but will still communicate as if it were all on the same computer, if the network is properly configured. For this reason, a navigation controller and user interface can be ran on a GCS, while the flight control software is ran on-board with the image processing, while the images are post-processed on a second GCS and made available over a web interface. This drastically simplifies the work needed to write interfaces such as sockets and data streams to pass information between the separate systems.

## Useful Resources
For more information, please check: http://wiki.ros.org/

In the installation guide of ROS, it recommends that you install the full desktop stack for the best functionality. It may be more convenient however to install a baseline version, for example if you only need to run ROS on an on-board computer.

For more information on the different meta-packages ROS offers, please check: http://www.ros.org/reps/rep-0142.html#robot-metapackage

## ROS Commands & Tools
This section will briefly outline some of the more standard commands and tools available through ROS, and how they can be used.

Unless specifically stated, most of the following tools can be run from any directory, as they will automatically locate the necessary folders/packages within your environment.

<details><summary>Click for further details.</summary>

### roscore
The _roscore_ is the launches the ROS master interface, which organizes all running Nodes, and will handle service requests, among other things. It must be run to start the ROS environment (with the only exception being that the _roslaunch_ tool will start a _roscore_ in the background if one is not running already).

For more information, check the [ROS Wiki](http://wiki.ros.org/roscore).

#### Usage:
```sh
$ roscore
```

### rosrun
The _rosrun_ command will automatically search for, and allow you to launch programs and Nodes from, specific packages. As long as you have your ROS installation sourced (most likely done automatically with your _.bashrc_ file), as well as any catkin workspaces, etc., _rosrun_ will be able to find packages, and launch programs, scripts, etc., from within them.

Many packages will offer helper tools and scripts that can be run with _rosrun_. It is also a good way to quickly test software during development.

For more information, check the [ROS Wiki](http://wiki.ros.org/rosbash#rosrun).

#### Usage:
```sh
$ rosrun package_name program_name
```

### roscd / roscp / rosed 
These tools can be used to perform specific functions on packages and files within your environment without the need to directly locate them in your filesystem.

#### Usage - roscd:
Used to change directory into a package:
```sh
$ roscd package_name
```

#### Usage - rosed:
Directly edit a file from a package (you need to have the $EDITOR bash variable set to your text editor of choice first):
```sh
$ rosed package_name file_name.launch
```

#### Usage - roscp:
Copy a file from a package to somewhere else (acts very similar to the standard _cp_ command in Linux):
To copy a file to your current directory:
```sh
$ roscp package_name file_name.launch ./
```
To copy a file somewhere else, and rename it if desired (multiple examples):
```sh
$ roscp package_name file_name.launch /home/user/file_name.launch
$ roscp package_name file_name.launch ~/catkin_ws/launch/new_name.launch
```

For more information, check the [ROS Wiki](http://wiki.ros.org/rosbash).

### roslaunch
The _roslaunch_ package allows you to run a launch script to assist with automation, setting Node parameters, as well as many other features. It is extremely helpful when configuring a project that requires many different Nodes to be run, and will manage all of them through a single terminal.

Most packages will provide example launch files which can be used to test or simply as a base to create your own launch files. It is highly recommended that you copy these files to a local directory before you modify them, as any updates to your system (for that package) may overwrite changes to the files.

For more information, check the [ROS Wiki](http://wiki.ros.org/roslaunch).

#### Usage:
There are two different ways to run launch files; from a package, or with a file path.

From a package:
```sh
$ roslaunch package_name name.launch
```

With a file path (multiple examples):
```sh
$ roslaunch /home/user/file.launch
$ roslaunch ~/catkin_ws/launch/file.launch
$ roslaunch /usr/share/ros/launch/file.launch
```

### rostopic / rosservice
These packages give access to a collection of tools to perform checks on topics, transferred data, generating fake data, run services from the command line (great for say, remotely arming a UAV, or commanding a mission to begin), as well as a lot of other diagnostic information.

For more information on _rostopic_, check the [ROS Wiki](http://wiki.ros.org/rostopic).

For more information on _rosservice_, check the [ROS Wiki](http://wiki.ros.org/rosservice).

### rqt / rviz
These packages can allow for assembling a nice GUI, or easy visualization of data. both programs allow you to add in additional plugins to enhance the experience.

For more information on _rqt_, check the [ROS Wiki](http://wiki.ros.org/rqt).

For more information on _rviz_, check the [ROS Wiki](http://wiki.ros.org/rviz).

</details>

## The Catkin Workspace
The catkin workspace is an area for you to download, develop, compile, and test ROS nodes. Instructions on the primary setup can be [found here](http://wiki.ros.org/catkin/Tutorials/create_a_workspace), you should follow these steps before continuing.

The catkin setup neglects to mention some steps to automation, specifically, the fact that you must tell ROS where your packages are each time you open a new terminal. You can which packages ROS can see by opening a new terminal an running the command:
```
echo $ROS_PACKAGE_PATH
```
In the output shown, you should see the directory that is your catkin workspace. If you do not, it is because the process of adding your catkin workspace is not automated. To automate the process, run the following command:
```
echo "source ~/catkin_ws/devel/setup.bash" >> ~/.bashrc
```
Open a new terminal, then run the `echo` command from before. Now your catkin workspace should be listed. If you have set up the catkin workspace to be added automatically using this method, all the included packages should be found automatically each time you open a new terminal.

## Writing ROS Nodes
As previously described, ROS Nodes are simply individual programs that use ROS to communicate behind the scenes. This section will be a brief overview and breakdown of a basic Node written in both C++ and Python. In the C++ case, there are multiple ways in which this type of node could be constructed, but for the purposes of similarity, we will look at a class-based subscriber/publisher. 

For more information on the programming in ROS, and the other sorts of things that are possible, please refer to the [ROS Wiki](http://wiki.ros.org/ROS/Tutorials/).

The source files for the following examples can be found in the [kinetic\_sample\_packages](https://gitgub.com/qutas/kinetic_sample_packages) repository. Before going to check these out, make sure you are familiar with the ROS package structure.

### ROS Node Example
Below, we have the source code for the most basic _main_ of a Node (comments have been removed for brevity). We will also include the class in the same file (where as in the source examples, they are included from a separate class file).

<details><summary>Click for further details.</summary>

Both examples have been kept as similar as possible, and as such, only the python code will be explained in depth. It assumes that you are familiar with proper python layout.

#### Python Node
```Python
#!/usr/bin/env python
import rospy
```
...
```Python
if __name__ == '__main__':
	rospy.init_node('spinner_py', anonymous=True)

	sp = Spinner()

	try:
		rospy.spin()
	except rospy.ROSInterruptException:
		sp.shutdown()
```

#### C++ Node
```C++
#include <ros/ros.h>
```
...
```C++
int main(int argc, char** argv) {
	ros::init(argc, argv, "spinner_cpp");

	Spinner sp;

	ros::spin();

	return 0;
}
```

#### Node Explanation
```Python
rospy.init_node('spinner_py', anonymous=True)
```
This creates initializes the actual ROS node, and allows for communications with the _roscore_. This should be called before your node attempts to set up any publishers, subscribers (etc.). In C++, you must call this before calling any other ROS interfaces.

```Python
sp = Spinner()
```
This creates an object of the class _Spinner_ (this is discussed below). In a Node of this complexity, this object will run all the functionality of our node.

```Python
try:
	rospy.spin()
except rospy.ROSInterruptException:
	sp.shutdown()
```
The use of the `spin()` function tells the underlying Node to listen for any incoming messages and act on them accordingly. This effectively runs an infinite loop (`while(True)`), but allows ROS to handle anything else it needs to do in the background. Without this, the callbacks in the `Spinner` class that are triggered when new messages arrive will never be called.

The `rospy.spin()` function will lock the thread until something causes the Node to quit. In our case, we wait for the `rospy.ROSInterruptException`, which is usually a "CTRL+C" key-press from the user, in which case, we should shutdown the the class, and allow the Node to exit.

In the C++ example, we only need to call `ros::spin();`, as the class destructors will handle the shutdown sequence automatically.

</details>

### Spinner Class
In the previous code, the `Spinner` class was used to handle all of the actual functionality of our Node. For the purposes of this example, our Node will perform 2 different functions to demonstrate the capabilities of ROS. This goes back to the previous discussion that a Node can have as many publishers and subscribers as it needs to.

<details><summary>Click for further details.</summary>

First off, we will create a timer to publish a message (a `std_msgs/Empty`) at a set interval. The reason for doing this over other methods that we can (reasonably) reliably have a function that executes every so often, and it also runs on the callback queue (i.e. as long as we do `rospy.spin()`, then the timer will run without interrupting our callbacks).

Secondly, we will create a subscriber and publisher to listen for a specific type of message (a `geometry_msgs/TransformStamped`), and the re-publish the data as a different message type (a 'geometry_msgs/PoseStamped'). 

#### Python Spinner Class
```Python
from std_msgs.msg import Empty
from geometry_msgs.msg import TransformStamped
from geometry_msgs.msg import PoseStamped
```
...
```Python
class Spinner():
	def __init__(self):
		self.timer = rospy.Timer(rospy.Duration(1.0), self.callback_ping)
		self.pub_ping = rospy.Publisher('/ping', Empty, queue_size=10)

		self.sub_transform = rospy.Subscriber("/transform", TransformStamped, self.callback_transform)
		self.pub_pose = rospy.Publisher('/pose', PoseStamped, queue_size=10)

	def shutdown(self):
		self.sub_ping.unregister()
		self.timer.shutdown()

	def callback_ping(self, timer_ev):
		msg_out = Empty()
		self.pub_ping.publish(msg_out)

	def callback_transform(self, msg_in):
		msg_out = PoseStamped()
		
		msg_out.header = msg_in.header
		msg_out.pose.position.x = msg_in.transform.translation.x
		msg_out.pose.position.y = msg_in.transform.translation.y
		msg_out.pose.position.z = msg_in.transform.translation.z
		msg_out.pose.orientation.x = msg_in.transform.rotation.x
		msg_out.pose.orientation.y = msg_in.transform.rotation.y
		msg_out.pose.orientation.z = msg_in.transform.rotation.z
		msg_out.pose.orientation.w = msg_in.transform.rotation.w
		
		self.pub_pose.publish(msg_out)
```
#### C++ Spinner Class
```C++
#include <std_msgs/Empty.h>
#include <geometry_msgs/TransformStamped.h>
#include <geometry_msgs/PoseStamped.h>
```
...
```C++
class Spinner {
	private:
		ros::NodeHandle nh_;
		ros::Timer timer_;
		ros::Publisher pub_ping_;
		ros::Subscriber sub_transform_;
		ros::Publisher pub_pose_;

	public:
		Spinner() :
			nh_("~") {

			timer_ = nh_.createTimer(ros::Duration(1.0), &Spinner::callback_ping, this );
			pub_ping_ = nh_.advertise<std_msgs::Empty>("/ping", 10);
			
			sub_transform_ = nh_.subscribe<geometry_msgs::TransformStamped>( "/transform", 10, &Spinner::callback_transform, this );
			pub_pose_ = nh_.advertise<geometry_msgs::PoseStamped>("/pose", 10);
		}

		~Spinner() {
		}

		void callback_ping(const ros::TimerEvent& e) {
			std_msgs::Empty msg_out;
			pub_ping_.publish(msg_out);
		}

		void callback_transform(const geometry_msgs::TransformStamped::ConstPtr& msg_in) {
			geometry_msgs::PoseStamped msg_out;

			msg_out.header = msg_in->header;
			msg_out.pose.position.x = msg_in->transform.translation.x;
			msg_out.pose.position.y = msg_in->transform.translation.y;
			msg_out.pose.position.z = msg_in->transform.translation.z;
			msg_out.pose.orientation.x = msg_in->transform.rotation.x;
			msg_out.pose.orientation.y = msg_in->transform.rotation.y;
			msg_out.pose.orientation.z = msg_in->transform.rotation.z;
			msg_out.pose.orientation.w = msg_in->transform.rotation.w;

			pub_pose_.publish(msg_out);
		}
};
```

#### Spinner Class Explanation
```Python
def __init__(self):
	self.timer = rospy.Timer(rospy.Duration(1.0), self.callback_ping)
	self.pub_ping = rospy.Publisher('/ping', Empty, queue_size=10)

	self.sub_transform = rospy.Subscriber("/transform", TransformStamped, self.callback_transform)
	self.pub_pose = rospy.Publisher('/pose', PoseStamped, queue_size=10)
```
As previously stated, this Node will be doing two tasks simultaneously; sending out a ping at a set rate, and transforming data from one type to another. The two groupings of functions above represent this respectively

The first two objects created are for the timer. Firstly, we set up a the timer to run the function `callback_ping` with a update rate of `rospy.Duration(1.0)` (once per second). Secondly, we set up a publisher so we can send a `Empty` message on the topic `"/ping"` when we want to.

The second two objects created are for the data conversion. Firstly we set up a subscriber to listen for `TransformedStamped` messages on the topic `"/transform"`, and run the `self.callback_transform` function whenever one is received. Secondly, we set up a publisher so we can send a `PoseStamped` message on the topic `"/pose"` when we want to.

Note that both of the functionalities that have been set up in this class rely on the `rospy.spin()` function that is being run in the _main_ loop. Without this, this class will do nothing, as it is never told to activate the timer, or to check for new data from the subscriber.

```Python
def shutdown(self):
	self.sub_ping.unregister()
	self.timer.shutdown()
```
In Python, we need to be self-conscious of the subscribers and timers we create, as Python will note clean up for us afterwards. To ensure nice functionality from our class, we need to remember to unregister and shutdown the subscribers and timers (the Spinner shutdown function is called from the _main_ when we want to quit the Node).

```Python
def callback_ping(self, timer_ev):
	msg_out = Empty()
	self.pub_ping.publish(msg_out)
```
When the timer decides that it is time to run the function, we simply create the output message, and then publish it directly. We could make use of the `timer_ev` variable, which contains information about when the timer was called, how long since the last timer, etc., but for this purpose, it is ignored.

```Python
def callback_transform(self, msg_in):
	msg_out = PoseStamped()
	
	msg_out.header = msg_in.header
	msg_out.pose.position.x = msg_in.transform.translation.x
	msg_out.pose.position.y = msg_in.transform.translation.y
	msg_out.pose.position.z = msg_in.transform.translation.z
	msg_out.pose.orientation.x = msg_in.transform.rotation.x
	msg_out.pose.orientation.y = msg_in.transform.rotation.y
	msg_out.pose.orientation.z = msg_in.transform.rotation.z
	msg_out.pose.orientation.w = msg_in.transform.rotation.w
		
	self.pub_pose.publish(msg_out)
```
When the subscriber gets called, we are provided with the `msg_in` variable. This contains all the data that was received across the topic. This variable is a simple structure of the type `TransformStamped` (as an example, [check here](http://docs.ros.org/api/geometry_msgs/html/msg/TransformStamped.html) for the message definition). 

As previously described, the purpose of this callback is convert the message from one type to another. When new data is received, we create an output message, copy across the relevant data from the input to the output, then publish the new message.

</details>

## Distributed ROS
A key idea behind ROS is that it always runs assuming it was on a distributed network. When this is not the case, all information in ROS points towards "localhost", _i.e._ the local or single computer. What this means is that when we want to run ROS over a network using multiple systems, all we need to do is change some of these assumptions.

<details><summary>Click for further details.</summary>

There are 2 main environment variables (ones that you set through the terminal/bash/ssh/etc.) that must be set:
* **ROS_MASTER_URI**: information on where the ROS master is located, and how it should be contacted.
* **ROS_IP**: Information on the device that is sending data (and where to connect to for other nodes).

In short, these are the commands needed for each variable. They will need to be set for each and every terminal session that is opened (as the environment is flushed on each new session). For example, the addresses "192.168.1.XXX" and "192.168.1.YYY" refer to the master and slave addresses respectively.

This variable need to be set on the master:
```
export ROS_IP=192.168.1.XXX
```
These variables need to be set on the slave:
```
export ROS_IP=192.168.1.YYY
export ROS_MASTER_URI=http://192.168.1.XXX:11311
```

### Common Issues
Here are some common issues you may face when trying to configure and use Distributed ROS. Here we use "node_A" and "node_B" as an example of 2 nodes running on separate PCs. We assume that "node_A" is working as expected, with issues arising when trying to run "node_B".

<details><summary>Click for further details.</summary>

#### "ERROR: Unable to communicate with master!" when running "node_B":
* Most likely the ROS_MASTER_URI has not been correctly set
* Ensure you typed "http" and not "https"
* Make sure you have added the port (:11311) to the end
* If you are using a hostname, make sure you can 'ping', test using IP address instead.

#### "Couldn't find an AF_INET address for ..." error message in "node_A":
* Most likely "node_B" that is publishing or subscribing to "node_A" has not configured ROS_IP correctly
* Make sure ROS_IP matches the IP address of the computer the "node_B" is running on with: `echo $ROS_IP`
* If you are running nodes in a Virtual Machine, you may have to use "Bridged Networking" for ROS distributed to work correctly.

#### "Couldn't find an AF_INET address for ..." error message in "node_B":
* If your environment doesn't support using a hostname (i.e. you can't ping the other PC just using it's hostname), then you will have to set the do the do the following on each PC: `export ROS_HOSTNAME="$(hostname -I)"`

</details>

### Automation
To save some time when using a device that always connects to a separate ROS master, you could add the following commands to the ".bashrc" file.

<details><summary>Click for further details.</summary>

The following `ROS_...` commands will automatically fill in the variable with your IP address (as long as you are connected to a network when it is run opened), and you'll need to replace the IP address in the `ROS_MASTER_URI` with the IP of the master: 
```bash
export ROS_IP=$(hostname -I)
export ROS_MASTER_URI=http://192.168.1.YYY:11311
```

Furthermore, for a device that sometimes needs to be set up with Distributed ROS, you could add a bash function to your ".bashrc" file. This will allow you to run the command "disros" to automatically configure the ROS master. Running "disros" without any arguments will configure the terminal to be set up as the ROS master. Running the command "disros 192.168.1.YYY" will configure the terminal to connect to a ROS master on the IP: 192.168.1.YYY.
```bash
disros() {
  # Setup for distributed ROS
  export ROS_IP="$(hostname -I | cut -d' ' -f1)"
  echo "Identifying as: $ROS_IP"
  
  if [ "$#" -eq 1 ]
  then
    export ROS_MASTER_URI="http://$1:11311"
    echo "Connecting to: $ROS_MASTER_URI"
  fi
}
```

</details>

</details>

## ROS Tools
ROS offers various tools that allow you to probe different statistics within the system.

### Mapping Nodes and Topics
Understanding the architecture of the ROS network is critical to ensuring things are running smoothly or to know where to look when something needs to be debugged.

The simplest way to map specific topics is to use the `rostopic` tool:
- Listing available topics: `rostopic list`
- Seeing connected nodes: `rostopic info /topic` 

The tool `rqt` provides a visualisation plugin called `rqt_graph`. This can be used to visually see all of the nodes and topics running in your system, as well how they are all interconnected. The `rqt_graph` tool can be accessed via:
- The plugin menu: `Plugins > Visualisation > Graph`
- From the command line: `rosrun rqt_graph rqt_graph`

### Measuring Latency
Measuring and tuning the latency in the system is critical to ensuring processes will operate as you have designed them. A key example of a process where this would be possible is the image processing pipeline, as it is often critical that the image processing process is completed in a minimal, or at least known, amount of time.

#### Message Rate and Bandwidth
Measuring the throughput of messages be done with two key tools:
- Message Rate (messages per second): `rostopic hz /topic`
- Topic Bandwidth (data transfer rate required): `rostopic bw /topic`

#### Message Latency
Measuring the latency of a message is critical for understanding how long a process or pipeline will take. This can be done with any "stamped" message (_e.g._ [geometry_msgs/PoseStamped](http://docs.ros.org/api/geometry_msgs/html/msg/PoseStamped.html), [sensor_msgs/CompressedImage](https://docs.ros.org/en/api/sensor_msgs/html/msg/CompressedImage.html) , _etc._).

Note that it is common practice to "carry-on" the same timestamp throughout an entire pipeline, as this allows a message later on to be traced back to data collected at a specific moment in time. For example, if target detection is occurring, then it is often useful to know when image was taken, and have that timestamp carried through to the detected target pose. This way the real-world position can be interpolated from previous positioning data). If you are not doing this, then your results from the following methods may not be accurate.

Measuring latency can be done with the command:
```
rostopic delay /topic
```

It is important to note that the place where you are monitoring the latency will have an impact on the measurement. The key point is that you should perform the measurement at the "end-point" where you actually concerned about.

For example, if you are concerned about the latency of messages running on a single computer (_e.g._ you want to measure your image processing pipeline that runs on a dedicated on-board computer), you should **run the above command from a terminal on that computer**. Performing this type of measurement would tell you how long between, for example, image capture and the output signal from the processing pipeline. Conversely, if you are interested in an average latency between, say, images being captured and when they are finally processed on a monitoring computer or ground station, then you would run the above command from a terminal on the monitoring computer.

One way to approach this problem is to map out the node graph (see: [Mapping Nodes and Topics](ROS#mapping-nodes-and-topics)) with the full system running. Firstly, mark the topics you wish to assess. Next, circle the node that you would be interested in knowing the 'received latency' of (that is, delayed the message is when it reaches that node). Lastly, run the above command on the same computer where that node is running.
