## Navigation Techniques

#### Simple Waypoints
For a simple waypoint system, we would provide some form of goal state (pose, velocity, etc.) for the robot to reach. This process is considered simple for a few reasons. Firstly, it does not consider the robots current state (for example, the robot may be traveling very quickly and will not be able to stop in time). Secondly, it does not allow for any additional guiding of the robot (for example, it assumes that the robot will get from A to B as quickly as possible, do so safely, not hit anything along the way, etc.). Thirdly, it assumes that the robot is capable of reaching the desired state (for example, it cannot turn quick enough, it can't travel to a certain height, etc.). Regardless, a simple waypoint system is usually the first step to something smarter.

[[https://raw.githubusercontent.com/qutas/info/master/Resources/waypointFlow.png|alt=Basic Waypoint Flowchart]]

Continuing on, we will break down simple waypoint tracking in relation to navigating multirotor aircraft.

Firstly, it is assumed that the process of transmitting the current goal is being taken care of in a `main()` loop, or in a timer callback of some kind. Through this process, it is assumed that there is a "global" variable that is called to send out the current goal, and by changing this variable, the the next time the current goal is sent, it will automatically send out the changed version. This is in line with how the PX4 and Robin autopilots expect a "continuous stream" of command inputs before accepting the information. For a more in-depth example of sending a single waypoint, look towards the [MAVROS Offboard Example](https://dev.px4.io/en/ros/mavros_offboard.html) or the [mavros_guider sample package](https://github.com/qutas/kinetic_sample_packages/).

Before creating any sort of waypoint/goal state list, we must first decide on what we will be trying to control. For a multirotor UAV, it is probably desirable to control the entire pose (i.e. position and orientation), thus we will require a list of poses to use as our goals. For integration with ROS, this works out quite well, as the current goal that will be transmitted will most likely be of the type `geometry_msgs/PoseStamped`, and we can simply override the our output pose goal with a pose goal from a list of `geometry_msgs/Pose` goals.

**Python**
```Python
from geometry_msgs.msg import PoseStamped
from geometry_msgs.msg import Pose

global waypoint_list
global waypoint_counter
global output_goal

...

# Main

waypoint_list = []
waypoint_counter = 0

# In a loop
    tmp_wp = Pose()
    #tmp_wp = ... # Load/Generate waypoints somehow
    waypoint_list.append(tmp_wp)

output_goal.pose = waypoint_list[waypoint_counter]

...

# In a function that checks the current state of the robot
    # If current state matches goal state
        waypoint_counter += 1
        output_goal.pose = waypoint_list[waypoint_counter]
```

**C++**
```c++
#import "geometry_msgs/PoseStamped"
#import "geometry_msgs/Pose"

#import <vector>

std::vector<geometry_msgs/Pose> waypoint_list;
uint waypoint_counter = 0;
geometry_msgs/PoseStamped output_goal;

...

# Main
# In a loop
    geometry_msgs::Pose tmp_wp;
    #tmp_wp = ... # Load/Generate waypoints somehow
    waypoint_list.push_back(tmp_wp);

output_goal.pose = waypoint_list[waypoint_counter];

...

# In a function that checks the current state of the robot
    # If current state matches goal state
        waypoint_counter++;
        output_goal.pose = waypoint_list[waypoint_counter];
```

Now that we have a method for loading/generating sending goals, we just need a method to check when we have officially reached a goal. For position, the most common way to do this is through a radius-based technique. As we cannot be certain that a robot will be exactly at `x=1.0` (as it may be at `x=0.99999`), we usually rely on calculating the distance the robot is away from the goal, and having some sort of threshold to say that "close enough is good enough".

For example, we can use the distance between the two positions, and Pythagoras's Theorem to calculate the radial distance, then compare that to some goal radius:
```
# The following are already known values: x_pos, y_pos, z_pos, x_goal, y_goal, z_goal
delta_x = x_goal - x_pos
delta_y = y_goal - y_pos
delta_z = z_goal - z_pos

r_dist = sqrt( delta_x*delta_x + delta_y*delta_y + delta_z*delta_z )

# If the radial distance is less than 5cm
if r_dist < 0.05
    # The waypoint has been reached!
```

For orientation, there are a few ways that this can be handled. For a multirotor UAV, we are most likely only interested in the Yaw rotation. In this case, we can do a similar check to make sure the difference between the current yaw and the goal yaw is low (for example, less than 10°D).

To further improve the the waypoint algorithms, there are a few small things that can be done. Firstly, it may be a good idea to ensure your robot is controlled well enough to reach your successfully (if the robot is not very precise, you may need a much larger waypoint radius). Secondly, it may be a good idea to make sure the robot remains within the waypoint for a specific amount of time (take a timestamp when the robot enters the waypoint, reset it if it leaves, and count if as reached if enough time has passed without a reset).


#### Path Following

## Grid-based Navigation
#### Navigating in a 2D Plane

#### Navigating in 3D Space

## Localization Methods