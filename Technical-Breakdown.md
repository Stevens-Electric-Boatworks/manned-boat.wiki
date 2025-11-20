# Overall System Design

![](https://github.com/Stevens-Electric-Boatworks/Manned-Boat/blob/main/diagrams/overall_system_diagram_v3.png?raw=true)

## Raspberry PI
The Raspberry PI software is covered in the next section. 
* **CAN Adapter**
	* The Pi is connected to the CANOpen bus using a KVaser U100 USB to CAN Adapter
	* Due to problems getting the official KVaser drivers working on Linux, we decided to use the universal SocketCAN implementation
* **On Boat Display**
	* It is connected to the display using HDMI, and USB power comes from the Onboard Battery Pack
	* The desktop environment is i3 running Chromium in Kiosk mode
* **Sixfab Cellular Hat & GPS**
	* It connects to the Raspberry Pi over USB
	* GPS data is given through a serial USB connection as a `nema` string (commonly used for GPS)
	* Cellular data is also transferred over USB 
	* The hat only "forwards" the pins from the Raspberry Pi, but does not have to actually be connected to the GPIO pins on the Pi
  * The Pi itself is powered by an onboard battery in the compartment, with a UPS hat attached to the Pi
## Arduino & ESP32

> [!NOTE]
> The Raspberry Pi does not have ADC (Analog to Digital Converter) pins, so we have to use an Arduino to be able to measure these data points

* To measure the value of the thermistor, we have to measure the resistance of the sensor, and use the Steinhart-Hart to calculate the temperature. To measure the resistance, we use a voltage divider circuit connected to the `ADC`, `5v`/`3.3v`, `GND` pins on the Arduino's
* The Arduino's have some code on them that prints out on the serial port the temperature of the sensor that they are connected to 
* Operate typically on serial ports `/dev/ttyACM0` or `/dev/ttyACM1` with a baud rate of `115200`

## CANOpen Inmotion Controller

This motor controller communicates using the [CANOpen](https://www.csselectronics.com/pages/canopen-tutorial-simple-intro) CAN protocol. This protocol works by having a device "ask" for data, with the device then returning the data (SDO Data Frame). More specifics of this motor controller can be found by contacting Inmotion directly.

This motor controller does not have an Electronic Data Sheet (`.eds` file), so all communication must be hard-coded, and a normal `canopen` library **cannot be used**. 

There are currently plans to migrate away from this motor controller.

# Raspberry Pi Software Design


![](https://github.com/Stevens-Electric-Boatworks/Manned-Boat/blob/main/diagrams/ros_system_diagram_v3.png?raw=true)

## Robot Operating System 2 (ROS2)

We picked Robot Operating System 2 (ROS2) for a few reasons:
1) Built-in modularity in the form of nodes 
2) Industry standard tooling
3) Lots of developer features and libraries
	1) Logging, data recording, parameters, lifecycle management, etc.
4) Prior personal experience with robotics frameworks (WPILib)

For more information on ROS2, check out their [documentation](https://docs.ros.org/en/kilted/index.html). Most code is currently written in Python, but we are actively moving to C++ for our nodes. Furthermore, we are also implementing unit testing (using `gtest` and `gmock`), and working on including software-in-the-loop testing as well. 

Furthermore, all nodes have access to another package called `boat_common_lib_cpp` and `boat_data_interfaces`, which allow us to share code between all the nodes, including a universal fault library, and serial library for communication with the GPS module and temperature sensors.

### Nodes

> [!NOTE]
> While all nodes are technically able to see the data that others publish, we choose not to subscribe to them
#### `shore_comms`
* Subscribes to all data from all of the ROS2 nodes, and then publishes it over a websocket connect to the shore server
* It obtains alarms data from the `alarms_manager` node, due to needing to only send alarms that are not sticky
#### `alarms_manager`
* Runs a service which all alarms are published to 
* When an alarm is published, it compares it into an internal spreadsheet to get fault type, name, condition, etc
* If an alarm is raised, it forwards it to the `shore_comms` node, as well as also keep track
* If an alarm is sticky, it will be logged internally, but will not be sent to `shore_comms`
#### `motion_node`
* Collects data from the Sixfab GPS/Cellular hat through a USB serial port (`/dev/ttyUSB1`)
* All data from the Sixfab GPS is in the form of a [`gps nema`](https://www.gpsworld.com/what-exactly-is-gps-nmea-data/) string
* Currently, it is using a `nema` python package to handle parsing, but there are plans to make a [custom GPS parser](https://github.com/Stevens-Electric-Boatworks/Manned-Boat/issues/1)
#### `electrical_node`
* Communicates to the Arduino and ESP32 using serial USB with a baudrate of 115200
* This is because the Pi does not have an ADC, so we use the ESP and Arduino to read the temp data
	* The reason that there are two being used is because trying to read both ADC using the same raspberry pi causes problems for some reason
	* So, a second board is used so only one ADC is being used at a time
* Collects the temp data from both thermistors for the cooling loop
#### `motion_node`
* Connects to the motor controller using CAN through SocketCAN, connected via the CAN to USB adapter
* By using hardcoded indices, it obtains data from the motor through an SDO packet
* As of right now, it does not send any data to the motor controller (except requesting SDO data)
### ROSBridge

The [ROSBridge Project](https://github.com/RobotWebTools/rosbridge_suite) allows projects directly outside of the ROS ecosystem (e.g. websites) to be able to view ROS topics and call services. This is used for the internal display webserver, which uses `rosbridge` to be able to view the data for the motor controller that is published.

### ROS Bag

[ROS Bag](https://docs.ros.org/en/kilted/Tutorials/Beginner-CLI-Tools/Recording-And-Playing-Back-Data/Recording-And-Playing-Back-Data.html) is a command line utility that allows for automatic recording of ROS topics and services, and then allows them to be played back at a later date. We use ROS Bag to be able to log all of our data, and then simply run the nodes needed to send them to the shore server, and replay back data from all of the other nodes. 

This data is then saved to a folder in the home directory of the `rpi` user, which is automatically ran on startup using our startup script.

## Internet Uplink (Cell)

Obtaining an internet uplink is done by using the cellular function of the Sixfab Cell hat, and is used to communicate to the shore server using a websocket connection. This is setup automatically by the startup script (**!SOON!**).

Don't forget to renew that sim card.
## Internal Display 

The Pi is running a custom desktop environment called `i3`, which is a lightweight display server that runs Chromium in Kiosk mode (so it cannot be quit out), which then displays data from the `motor_node`.

The data is obtained from `motor_node` using `rosbridge`, to allow the website to access the ROS topics using JavaScript. 

More information on the internal display architecture, and configuration, visit the [getting started wiki page.](Getting-Started-(Boat-Deployment))