# Software Configuration Guide

## Non-Standard Baud Rates for Pixhawk Variants
Users of PixHawk and PixRacer should refer [here](http://dev.px4.io/offboard-control.html#2-enable-the-companion-computer-interface) before following this guide.

If anything goes wrong, remember that you can always reset your safely firmware through QGCS (use the latest stable build)!

This guide assumes that you have already cloned the px4 firmware repository, and have at least compiled the code for the PixHawk (if you have jMavSim running, you are way past this point).

Please ensure you can successfully [build the firmware](http://dev.px4.io/starting-building.html#nuttx--pixhawk-based-boards) before continuing.

For the purposes of stability, we will be working using the most recent stable release (v1.6.5). To do this, navigate to the px4 firmware directory (most likely: `~/src/Firmware`) and run the command:

```sh
git checkout v1.6.5
```

You should get a message that says something like this if successful:
```sh
M    Tools/jMAVSim
M    Tools/sitl_gazebo
M    mavlink/include/mavlink/v1.0
M    mavlink/include/mavlink/v2.0
M    src/drivers/gps/devices
M    src/lib/DriverFramework
M    src/lib/ecl
Note: checking out 'v1.6.5'.

...

HEAD is now at f160743... Join us on Slack README badge
```

From here, you should clean our build directories, and recompile the code to make sure everything is working as expected (there may be some warnings about submodules, just follow the instructions that are provided in the warnings):
```sh
make clean
make px4fmu-v2_default
```

If there are no errors, and the code compiles successfully, then it is time to move on. The specific file that needs to be changed is under `./ROMFS/px4fmu_common/init.d/rcS`.

Open this file in a text editor, and navigate to line 194. Change the line from:
```sh
set MAVLINK_F default
```

To:
```sh
set MAVLINK_F "-d /dev/ttyS1 -b 921600 -m onboard -r 80000 -x"
```

This is all you should have to change to get the port running at full speed. From here, recompile the code (it should be a lot quicker this time):
```sh
make px4fmu-v2_default
```

Now plug in your px4 (and if you're on a VM, remember to enable passthrough mode), and run:
```sh
make px4fmu-v2_default upload
```

And you should be left with the messages:
```sh
Erase  : [====================] 100.0%
Program: [====================] 100.0%
Verify : [====================] 100.0%
Rebooting.

[100%] Built target upload
```

Now you will have to open up QGCS, and redo the autopilot calibrations.

You should also be able to connect the PixFalcon to MavROS using the USB serial adapter you have previously made (but remember to change the baud rate in the launch file to 921600)!