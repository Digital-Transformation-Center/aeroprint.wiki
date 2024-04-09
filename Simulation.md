# Simulation
ModalAI provides a containerized simulation environment that allow for Hardware In The Loop (HITL) simulation.

## Prerequisites
> - Docker is installed and running
> - Android Debug Bridge (ADB) is installed

## Simulating ROS Flight
### Hardware
First, plug the USB to TTL JST connector into the ESC connector on the VOXL2. In the case of our wiring, the connection from the USB TTL cable to the JST connector should be as follows:
|USB Cable|JST Cable|
|---|---|
|GREEN|ORANGE|
|WHITE|GREEN|
|BLACK|BLACK|

>[!WARNING]
> Do not connect the VCC (RED) connectors.

### Simulation Installation
>[!TIP]
>Use Ubuntu to run the simulation either natively, or in a VM.

```bash
wget https://storage.googleapis.com/modalai_public/modal_dockers/voxl-gazebo-docker_v1_2.tgz -P ~/ \
&& docker load < ~/voxl-gazebo-docker_v1_2.tgz \
&& docker tag voxl-gazebo-docker:v1.2 voxl-gazebo-docker:latest
```

### Running the Simulation
First, run the Gazebo container with the following: 
``` bash
xhost + \
&& docker run --rm -it --net=host --privileged -e DISPLAY=$DISPLAY -v /dev/input:/dev/input:rw -v \
/tmp/.X11-unix:/tmp/.X11-unix:ro voxl-gazebo-docker ./run_gazebo.bash
```

There are two services that should be running during live flight, but must be disabled during simulation. To disable these on the Starling, run the following commands.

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
Then, start the PX4 HITL driver on Starling.
```bash
voxl-px4-hitl
```
Configure the microDDS service for PX4 and the VOXL mpa to ros2 script.
```bash
voxl-configure-microdds # Select enable \
&& voxl-configure-mpa-to-ros2
```
Now, in a new terminal, either ```adb shell``` or ```ssh``` into the starling, and run the ROS script as you would normally.
```
    voxl2:/$ ros2 run voxl_offboard_figure8 voxl_offboard_figure8
```