# Simulation
ModalAI provides a containerized simulation environment that allow for Hardware In The Loop (HITL) simulation.

## Prerequisites
> - Docker is installed and running
> - Android Debug Bridge (ADB) is installed
- [AeroPrint Installation](https://github.com/kuederleR/aeroprint/wiki/Contributing)

## Simulating ROS Flight
1) [Make hardware connections](#hardware)
2) [Install](#simulation-installation) (If not done already)
3) [Disable services](#disable-services)
4) [Launch Gazebo](#launch-gazebo)
5) [Start VOXL drivers](#start-voxl-drivers)
6) [Run ROS script](#run-ros)
### Hardware
![connections](https://github.com/kuederleR/aeroprint/assets/85215865/ac326be7-748d-4aa3-8bc9-3a322137cdd1)

Connect a USB-C cable **(a)** to the VOXL2 to use VOXL shell with ADB.

First, plug the USB to TTL JST connector **(b)** into the ESC connector on the VOXL2. In the case of our wiring, the connection from the USB TTL cable to the JST connector should be as follows:
|USB Cable|JST Cable|
|---|---|
|GREEN|ORANGE|
|WHITE|GREEN|
|BLACK|BLACK|

>[!WARNING]
> Do not connect the VCC (RED) connectors.

Connect the Starling to power **(C)**

### Simulation Installation
>[!TIP]
>Use Ubuntu to run the simulation either natively, or in a VM.

```bash
wget https://storage.googleapis.com/modalai_public/modal_dockers/voxl-gazebo-docker_v1_2.tgz -P ~/ \
&& docker load < ~/voxl-gazebo-docker_v1_2.tgz \
&& docker tag voxl-gazebo-docker:v1.2 voxl-gazebo-docker:latest
```

### Running the Simulation
#### Disable Services
There are two services that should be running during live flight, but must be disabled during simulation:
1) voxl-px4 - We will start this manually so we can access its command line.
2) voxl-qvio-server - This will confuse the simulation (basically)

These services may already be disabled. If they are, you may proceed to [Launch Gazebo](#launch-gazebo). If you are not sure, run ```voxl-inspect-services``` in the VOXL shell, and verify that there are `Disabled` and `Not Running`. If this is not the case:

To disable these on the Starling, run the following commands.

>[!WARNING]
> These services will need re-enabled before attempting live flight.

>[!IMPORTANT]
> Run ```adb shell``` to run the following commands on VOXL 2.
```bash
systemctl disable voxl-px4 \
&& systemctl disable voxl-qvio-server \
&& sync
```

Then, reboot the Starling.
>[!IMPORTANT]
> Run ```exit``` in VOXL 2 command line to return to host.

Reboot VOXL 2 from the host.
```bash
adb reboot
```

#### Launch Gazebo
Run the Gazebo container with the following: 
``` bash
xhost + \
&& docker run --rm -it --net=host --privileged -e DISPLAY=$DISPLAY -v /dev/input:/dev/input:rw -v \
/tmp/.X11-unix:/tmp/.X11-unix:ro voxl-gazebo-docker ./run_gazebo.bash
```

#### Start VOXL Drivers
Then, start the PX4 HITL driver on Starling.

>[!TIP]
> Open a new terminal tab or window, and enter the VOXL shell with ```adb shell```.

```bash
voxl-px4-hitl
```

>[!TIP]
> Open a new Terminal tab or window for the following.
> Run `adb shell` to enter the VOXL shell.

Configure the microDDS service for PX4 and the VOXL mpa to ros2 script.
```bash
voxl-configure-microdds # Select enable \
&& voxl-configure-mpa-to-ros2
```

#### Sim Responsiveness Issues
>[!IMPORTANT]
> If you run a script to fly and nothing happens, you may need to do the following:
> Enter the shell tab in which the ```voxl-px4-hitl``` and type the command:
> ```
> qshell commander mode manual
> ```
> Other useful px4 commands include:
> - `qshell commander arm` to arm the drone
> - `qshell commander disarm` to disarm
> - `qshell commander takeoff` to takeoff
> - `qshell commander land` to land
> 
> Sometimes arming, then taking off, then landing will provide a good reset to fix the simulation.


#### Run Ros
You may now run a ROS script for VOXL, as if you were going to perform live flight. This script must be run within the VOXL shell.
```
ros2 run voxl_offboard_figure8 voxl_offboard_figure8
```

>[!TIP]
> While PX4 HITL is running, the drone will publish to some of the PX4 ROS topics. You can view their outputs with 
> `ros2 topic echo <topic_name>`. If you want to echo a particular field, you can use grep in the following way:
> `ros2 topic echo /fmu/out/vehicle_odometry | grep -A 3 "position:"`

