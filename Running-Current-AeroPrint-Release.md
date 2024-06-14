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


> [!important]
> Read and understand the below notes before operating
#### Some **IMPORTANT** Additional Notes on This Release
- Flight can sometimes be unpredictable. Keep your finger over the kill switch on the remote (button on left bumper) in case you may need to kill the motors. The `Land` button in the UI is an emergency feature, designed to be less extreme than the kill switch. This button will attempt to land the drone in its current position.
- The `Land` button can also be used as a reset button, as it clears flight paths.
- Hitting the **kill switch** does not cancel flight set points. If you release the kill switch while the drone is processing a flight path, the drone will attempt to return to that path. It is best practice to hit the `Land` button before releasing the kill switch to clear flight commands.
- If the drone does not take off when you press `Ready` ***do not*** spam the `Ready` button, as this will queue up more flight set points and can create a dangerous situation if the drone does take off. Hit the `Land` button to clear flight commands, then toggle the mode switch (switch on remote left bumper) away from its current position and back to the middle. Then proceed with pressing `Ready` again. This method has been proven to work, though the exact reason it works is unknown.
