For use in a complex system, it is critical that the on-board computer is compatible across all subsystems. Most importantly, it is critical to work out the load that any systems that will use the on-board computer. For this reason, it is highly suggested that a trade study, or at least an educated consideration, is performed.

It is highly suggested that you pick an on-board computer that is capable of installing ROS (i.e. it can run Ubuntu). For this reason, a popular pick may be a Raspberry Pi 2/3 (while you can install ROS on the default OS, NOOBS, it is rather tricky, and compatibility is rough when compared to the Ubuntu method). With this said, there are still many other options, such as the Odroid U3 (or similar if this is unavaliable), as well as many other Socket on Chip (SoC) ARM-based processors.

## Comparison of On-Board Computers

## Operating Systems

## Real-Time OS vs. Soft Real-Time OS vs. Everything Else

## Other Considerations
A major issue with most of SoC computers is the use of SD cards as file systems. This can cause a fair amount of issues as SD cards have quite a long read/write time. If possible such devices should be avoided in favor of systems that implement in-build Flash Memory or use eMMC chips (a sort of high-speed SD card).