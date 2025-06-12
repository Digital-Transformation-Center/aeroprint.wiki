## Background
ModalAI provides a containerized simulation environment that allow for Hardware In The Loop (HITL) simulation. By using this tool, new features and bug fixes can be tested before real world implementation.

## Prerequisites
> - Docker is installed and running
> - Android Debug Bridge (ADB) is installed
> - [AeroPrint Installation](https://github.com/kuederleR/aeroprint/wiki/Contributing)

>[!TIP]
>Open the Passwords document to reference important IP addresses and passwords.
#### Gazebo Flight Simulator Installation
>[!TIP]
>Use Ubuntu to run the simulation either natively, or in a VM.

```bash
wget https://storage.googleapis.com/modalai_public/modal_dockers/voxl-gazebo-docker_v1_2.tgz -P ~/ \
&& docker load < ~/voxl-gazebo-docker_v1_2.tgz \
&& docker tag voxl-gazebo-docker:v1.2 voxl-gazebo-docker:latest
```

***

## Flight Simulation Instructions (HITL)
1) [Make Hardware Connections](#hardware)
2) [Make Network Connection](#network)
3) [Disable and Enable Select Starling Services](#manage-services)
4) [Terminal #1: Start VOXL PX4](#launch-voxl-px4)
5) [Terminal #2: Launch Gazebo](#launch-gazebo)
6) [Terminal #3: Launch Starling Code](#launch-starling-code)
8) [Terminal #4: Launch Host Code](#launch-host-code)
### Additional Sections
7) [Run ROS Scripts](#run-ros-scripts)
8) [Sim Responsiveness Issues](#sim-responsiveness-issues)

***

### Hardware
![connections](https://github.com/kuederleR/aeroprint/assets/85215865/ac326be7-748d-4aa3-8bc9-3a322137cdd1)

#### **(a)** Connect a USB-C cable to the VOXL2 board.
This connection allows us to access VOXL2 over a wired connection using Android Debug Bridge (ADB).
>[!NOTE]
>There is a known issue with using ADB shell and VOXL with a USB-C to C cable. You may have to use a USB-A to C cable for this connection for it to function properly.

#### **(b)** Connect the USB-to-TTL JST connector to the ESC connector on the VOXL2. 
This connection allows the flight controller to send px4 flight instructions to the Gazebo flight simulator software.
In the case of our wiring, the connection from the USB TTL cable to the JST connector should be as follows:
>[!NOTE]
>As of June 12 2025, USB-to-TTL cable in the AeroPrint kit has been unified into one cable. If you have the unified cable, you may omit the following connection guide, and simply connect the cable to your computer's USB port and the VOXL2.

|USB Cable|JST Cable|
|---|---|
|GREEN|ORANGE|
|WHITE|GREEN|
|BLACK|BLACK|
>[!WARNING]
> Do not connect the VCC (RED) connectors.
#### **(c)** Connect the Starling to power.
At this point all hardware connections are made.
>[!TIP]
>Double check all three cables are completely connected to their respective ports.

>[!TIP]
>Check that the VOXL2 board is reachable over a wired connection by typing ```adb shell``` into a new terminal window. A ModalAI header should appear and the directory should change to voxl2. After this check is completed, close out of the terminal window. 
***

### Network
Activate the AeroPrint wireless network by connecting the router to wall power over USB-C. It make take a minute for network options to become available.

#### Connect the host laptop to the AeroPrint network.
Select ```aeroprint-net-2.4G``` from the laptop's list of available networks.
#### Connect the Starling to the AeroPrint network.
The Starling should automatically connect to the AeroPrint network using ```aeroprint-net-2.4G```.
>[!TIP]
>Check that the Starling is reachable over a wireless connection by typing ```root ssh@m0054``` into a new terminal window. Alternatively, if the host cannot be resolved, replace m0054 with the Starling's IP address. A ModalAI header should appear and the directory should change to voxl2. After this check is completed, close out of the terminal window.

>[!TIP]
>A list of online and offline network clients can be reached by typing the router IP address into the search bar of a browser. Enter the network password and select "Clients" from the side bar of the page. "aeroprint-host" and "m0054" should both be connected at this stage.

***

### Manage Services
There are two services that should be running during live flight, but must be disabled during simulation:
1) voxl-px4 - We will start this manually so we can access its command line.
2) voxl-qvio-server - This will confuse the simulation (basically)

>[!WARNING]
> These services will need re-enabled before attempting live flight.

These services may already be disabled. If they are, you may proceed to [Launch Gazebo](#launch-gazebo). If you are not sure, run ```voxl-inspect-services``` in the VOXL shell, and verify that they are `Disabled` and `Not Running`. If this is not the case, run the following commands.

>[!IMPORTANT]
> Run ```adb shell``` to run the following commands on VOXL 2.
```bash
systemctl disable voxl-px4 \
&& systemctl disable voxl-qvio-server \
&& sync
```
Configure the microDDS service for PX4 and the VOXL mpa to ros2 script.
```bash
voxl-configure-microdds # Select enable \
&& voxl-configure-mpa-to-ros2
```
Then, reboot the Starling.
>[!IMPORTANT]
> Run ```exit``` in VOXL 2 command line to return to host.

Reboot VOXL 2 from the host.
```bash
adb reboot
```

***

>[!IMPORTANT]
>The current AeroPrint release essentially runs a single simulation across four separate terminal tabs. The setup for each of these terminals are detailed in the following four sections. These terminals:
> 1) Track flight commands from the Starling flight controller over PX4.
> 2) Run the Gazebo flight simulator software.
> 3) Send flight instructions to the Starling from the host computer via the AeroPrint GUI over the AeroPrint network.
> 4) Receive Starling flight instructions from the host computer over the AeroPrint network.

***

### Launch VOXL PX4
This terminal tab tracks flight commands from the Starling flight controller over PX4.
>[!IMPORTANT]
>Open your **first** terminal tab or window, and enter the VOXL shell with ```adb shell```.

Run
```bash
voxl-px4-hitl
```

***

### Launch Gazebo
This terminal tab runs the Gazebo flight simulator container. 
>[!IMPORTANT]
>Open your **second** terminal tab or window, and run xhost on the host computer (Do not enter VOXL).

Run
``` bash
xhost + \
&& docker run --rm -it --net=host --privileged -e DISPLAY=$DISPLAY -v /dev/input:/dev/input:rw -v \
/tmp/.X11-unix:/tmp/.X11-unix:ro voxl-gazebo-docker ./run_gazebo.bash
```

***

### Launch Starling Code
This terminal tab runs the Starling launch code over the VOXL command line. The Starling launch code receives flight instructions from the host computer over the AeroPrint network.
>[!IMPORTANT]
>Open your **third** terminal tab or window, and enter the VOXL shell with ```adb shell```.

Run
```bash
cd ~/aeroprint/
```
Then,
```bash
source install/setup.bash
```
Finally,
```bash
ros2 launch starling starling_launch.py
```

***

### Launch Host Code
This terminal tab runs the AeroPrint GUI on the host computer. The AeroPrint GUI sends flight instructions from the host computer to the Starling over the AeroPrint network
>[!IMPORTANT]
>Open your **fourth** terminal tab or window. You **DO NOT** need to enter the VOXL shell with ```adb shell```.

Run
```bash
cd ~/aeroprint/
```
Then,
```bash
source install/setup.bash
```
Finally,
```bash
ros2 launch host host_launch.py
```

***

### Run ROS Scripts
You may now run a ROS script for VOXL, as if you were going to perform live flight. This script must be run within the VOXL shell over ```adb shell```.
```
ros2 run voxl_offboard_figure8 voxl_offboard_figure8
```
>[!TIP]
> While PX4 HITL is running, the drone will publish to some of the PX4 ROS topics. You can view their outputs with 
> `ros2 topic echo <topic_name>`. If you want to echo a particular field, you can use grep in the following way:
> `ros2 topic echo /fmu/out/vehicle_odometry | grep -A 3 "position:"`

***

### Sim Responsiveness Issues
If you run a script to fly and nothing happens, you may need to do the following:
Enter the shell tab in which the ```voxl-px4-hitl``` and type the command:
```
qshell commander mode manual
```
>[!IMPORTANT]
> Other useful px4 commands include:
> - `qshell commander arm` to arm the drone
> - `qshell commander disarm` to disarm
> - `qshell commander takeoff` to takeoff
> - `qshell commander land` to land

Sometimes arming, then taking off, then landing will provide a good reset to fix the simulation.