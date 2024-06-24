> [!WARNING]
> Read and understand the below notes before operating
>- Flight can sometimes be unpredictable. Keep your finger over the kill switch on the remote (button on left bumper) in case you may need to kill the motors. The `Land` button in the UI is an emergency feature, designed to be less extreme than the kill switch. This button will attempt to land the drone in its current position.
>- The `Land` button can also be used as a reset button, as it clears flight paths.
>- Hitting the **kill switch** does not cancel flight set points. If you release the kill switch while the drone is processing a flight path, the drone will attempt to return to that path. It is best practice to hit the `Land` button before releasing the kill switch to clear flight commands.
>- If the drone does not take off when you press `Ready` ***do not*** spam the `Ready` button, as this will queue up more flight set points and can create a dangerous situation if the drone does take off. Hit the `Land` button to clear flight commands, then toggle the mode switch (switch on remote left bumper) away from its current position and back to the middle. Then proceed with pressing `Ready` again. This method has been proven to work, though the exact reason it works is unknown.

## Prerequisites
> - Android Debug Bridge (ADB) is installed
> - [AeroPrint Installation](https://github.com/kuederleR/aeroprint/wiki/Contributing)

***

## Live Flight Instructions
1) [Make Hardware Connections](#hardware)
2) [Make Network Connection](#network)
3) [Disable and Enable Select Starling Services](#manage-services)
4) [Terminal #1: Launch Starling Code](#launch-starling-code)
5) [Terminal #2: Launch Host Code](#launch-host-code)

***

### Hardware
#### **(a)** Connect the onboard JST connector to the ESC connector on the VOXL2. 
This connection allows the flight controller to send px4 flight instructions
#### **(b)** Connect the Starling to power.
Slot the battery into the battery cage on the underbelly of the drone. Connect the battery's XT60 cable to the Starling's XT60 port and tuck behind the 3D printed bracket. Tuck the miscellaneous battery cable into the space next to the XT60 cable connection.
At this point all hardware connections are made.
>[!TIP]
>Double check that both the JST and XT60 cables are completely connected to their respective ports.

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
There are two services that should be running during live flight, but may be disabled from simulation:
1) voxl-px4
2) voxl-qvio-server

These services may already be enabled. If they are, you may proceed to the next section. If you are not sure, run ```voxl-inspect-services``` in the VOXL shell, and verify that they are `Enabled` and `Running`. If this is not the case, run the following commands.

>[!IMPORTANT]
> Run ```ssh root@m0054``` to run the following commands on VOXL 2.
```bash
systemctl enable voxl-px4 \
&& systemctl enable voxl-qvio-server \
&& sync
```

Reboot VOXL 2 from the host by running ```reboot```

>[!TIP]
>Running ```voxl-inspect-services``` in the VOXL command line should output:
>You should see an output like the following:
>```yaml
>voxl2:/$ voxl-inspect-services
>Scanning services...
>
> Service Name             |  Enabled  |   Running   |  CPU Usage
>-------------------------------------------------------------------
> docker-autorun           | Disabled  | Not Running |  
> modallink-relink         | Disabled  | Not Running |  
> voxl-camera-server       |  Enabled  |   Running   |    49.2%
> voxl-cpu-monitor         |  Enabled  |   Running   |     0.6%
> voxl-dfs-server          | Disabled  | Not Running |  
> voxl-feature-tracker     | Disabled  | Not Running |  
> voxl-flow-server         | Disabled  | Not Running |  
> voxl-imu-server          |  Enabled  |   Running   |     0.1%
> voxl-lepton-server       | Disabled  | Not Running |  
> voxl-mavcam-manager      |  Enabled  |   Running   |     0.0%
> voxl-mavlink-server      |  Enabled  |   Running   |     0.2%
> voxl-microdds-agent      |  Enabled  |   Running   |     0.0%
> voxl-modem               | Disabled  | Not Running |  
> voxl-neopixel-manager    | Disabled  | Not Running |  
> voxl-open-vins-server    | Disabled  | Not Running |  
> voxl-portal              |  Enabled  |   Running   |     0.1%
> voxl-px4-imu-server      | Disabled  | Not Running |  
> voxl-px4                 | Disabled  | Not Running |  
> voxl-qvio-server         | Disabled  | Not Running |  
> voxl-rangefinder-server  | Disabled  | Not Running |  
> voxl-remote-id           | Disabled  | Not Running |  
> voxl-softap              | Disabled  | Not Running |  
> voxl-static-ip           | Disabled  | Not Running |  
> voxl-streamer            |  Enabled  |   Running   |     0.1%
> voxl-tag-detector        | Disabled  | Not Running |  
> voxl-tflite-server       | Disabled  | Not Running |  
> voxl-time-sync           | Disabled  | Not Running |  
> voxl-uvc-server          | Disabled  | Not Running |  
> voxl-vision-hub          |  Enabled  |   Running   |     1.8%
> voxl-wait-for-fs         |  Enabled  |  Completed  |  
>
>```
>
>Some of these services may have been disabled for operations like simulation. Verify the following services are **Enabled** and **Running**:

***

### Launch Starling Code
This terminal tab runs the Starling launch code over the VOXL command line. The Starling launch code receives flight instructions from the host computer over the AeroPrint network.
>[!IMPORTANT]
>Open your **first** terminal tab or window, and enter the VOXL shell with ```ssh root@m0054```.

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
>Open your **second** terminal tab or window. You **DO NOT** need to enter the VOXL shell with ```ssh root@m0054```.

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













1) Power on the designated AeroPrint router and wait for it to boot (about 1 minute).
2) Power on the Starling by connecting the battery.
3) Connect the host laptop to ```aeroprint-net-5G``` or the 2.4GHz network with a similar naming scheme. 
4) Place the Starling in position. The drone will fly circles around a fixed point. Assume this fixed point is the center of the object being scanned. Place the Starling with its front facing this point, and note the approximate distance from the center of Starling to the center of the object. 
5) Open Terminal.
6) Navigate to the `aeroprint` directory with the command 
``` bash
cd ~/aeroprint
```
7) Checkout the branch, `deployed-v1.0.0` with the command
``` bash
git checkout deployed-v1.0.0
```
8) Build the executable files with the command
``` bash
colcon build
```
9) Then source the aeroprint build with 
``` bash
source install/setup.bash
```
10) And to start the software on the host machine, run
``` bash
ros2 launch host host_launch.py
```
You should see a splash screen and the user interface will launch.
11) Connect to the Starling/s shell with the command
``` bash
ssh root@192.168.191
```
When prompted for a password, enter `oelinux123` -- you will not be able to see anything typing until you press enter. 
Note, the ip address is set statically on the router. If you change this configuration, you will likely need to use a different ip address. 
12) Enter the command in the voxl shell to move to the aeroprint directory
``` bash
cd ~/aeroprint
```
13) Checkout the branch `deployed-v1.0.0` with the command
``` bash
git checkout deployed-v1.0.0
```
14) Build the executable files with the command
``` bash
colcon build
```
15) Source the install
``` bash
source install/setup.bash
```
16) Launch The flight control script
``` bash
ros2 launch starling starling_launch.py
```
17) Enter flight parameters in the UI on the host computer. Note that these parameters are in meters and are only sent to the flight controller when new data is entered. So if you restart the flight control script, you will have to change the values in the UI and change them back to update the flight controller. Then press ready to fly.
