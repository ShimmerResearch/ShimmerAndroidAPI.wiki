We have begun BLE support for our devices. The first step has been to give existing Shimmer3 devices BLE capabilities. As such we have started building functionality to support this. Users are free to try this but note that this BLE functionality is released as a [Pre-Alpha Release](https://shimmersensing.com/wp-content/uploads/2022/04/Shimmer-Support-Policy_27.04.2022.pdf). 

# Prerequisites 
A Shimmer3 with a RN4678 radio and the appropriate [firmware](https://github.com/ShimmerResearch/shimmer3/releases). 

# Getting Started
A good starting point would be the shimmer3BLEBasicExample. 

# Known Issues
* Note that currently BLE support does not require pairing the Shimmer3 device, however this may change in further revisions of the firmware. 
* Currently for BLE there is a reliability problem with connecting to a Shimmer3 device which has been switched on/power cycled, this is being investigated.