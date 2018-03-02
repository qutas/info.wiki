## Automatic Vs. Autonomy
It should be noted that there is a separation in this article between the definitions of autonomy, which is capable of making smart decisions, and automatic, which follows a preset plan best possible. To make the step from automatic to autonomous, additional comuptations or problem solving techniques must be added using devices such as an onboard computer. During the time of writing, and "Autonomous" autopilot does not exist, however, this is more of a technicallity as outside of this article the terms are used interchangably. 

## What is a Flight Controller?
A flight controller typically referes to a sensor/chip combination capable of performing basic flight tasks, such as rotation control, stabilization, and potentially a stable hover. 

These devices usually fall in the sub-$50 category and typically feature a low-end CPU with basic integrated sensors such as:
- Accelerometer (Linear accelerations)
- Gyroscope (Rotational accelerations)

To be capable of stabilized flight, a flight controller must have at least an accelerometer and gyroscope. Some available flight controllers have additional capabilities, however, for the sake of clarity, these will be covered in the Autopilot Section.

Some common flight controller brands are:
- MultiWii
- Naze32

## What is an Autopilot?
An Autopilot typically refers to a full sensor/chip combination capable of fully automatic navigation around an environment. As it's hard to state a clear definition between the maximum capibilities of a flight controller versus its step to becoming a full autopilot, we have defined it as the capibility to perform some form of meaningful positioning in the environment.

Autopilots can sometimes be found in the ~$100 range, however, it is possible to find extremely expensive options as well, as they tend towards redundancy and safety. Typical features of an autopilot are:
- Accelerometer (Linear accelerations)
- Gyroscope (Rotational accelerations)
- Magnetometer (Alignment with True North)
- Barometer (Altitude estimation)
- Altimeter (Altitude measurement from a known source, e.g. the ground, using external devices, e.g. sonar, lidar, etc.)
- Optical Flow (Close range position and velocity estimation)
- GPS (Latitude, Longitude, and Altitude from satelite)
- Pitot Tube (Relative Airspeed)

Some common autopilots brands are:
- Pixhawk
- Ardupilot
- DJI
- Asctec

## Control Techniques
The control techniques implemented will vary between flight controllers and autopilots, however there is usually a reasonably common structure. The diagram below describes a cascading position controller, where one controller outputs a reference for the following controller to use.

[[https://raw.github.com/qutas/info/master/Resources/mc_control.png|alt=multicopter_control]]

At most of the steps in this cascade controller, [Proportional-Integral-Derivative (PID) controllers](https://en.wikipedia.org/wiki/PID_controller) are used to calculate the output based on the error of the input reference when compared to the actual state that is being controlled.

[[https://raw.github.com/qutas/info/master/Resources/pid_control.png|alt=pid_controller]]

[[https://raw.github.com/qutas/info/master/Resources/pos_control.png|alt=position_control]]

[[https://raw.github.com/qutas/info/master/Resources/att_control.png|alt=attitude_control]]

## Comparison of Common Flight Controllers & Autopilots

## Other Considerations
