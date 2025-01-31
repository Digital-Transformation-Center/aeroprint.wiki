TODO: Make detailed instructions for new users: signing in, running, information, link to page fixing common errors.

# AeroPrint new user guide
For developing please look at current issues and refer to the other Wiki pages to get started.

## Preflight checklist:

- Drone:
>  Make sure battery is fully charged and installed into the drone correctly.
>  Make sure there are no loose/broken parts IE: propeller blades, usb drive, legs.

- Controller:
> Make sure the controller is set to off-board mode and kill switch is off. The controller will connect to the drone when both are on.
> Note: One of the joysticks on the controller does not center. It is very difficult to fly manually.

- WIFI:
> Ensure the laptop is connected to the 2.4g AeroPrint network using the AeroPrint router

- 3D Printer:
> Make sure printer is on and connected to the network 

## Use of desktop app:
-TODO: Need to add instructions

## Through the terminal: 
### If no development has been done follow these instructions. If there have been any changes or problems with flight read the documentation below.

For a more detailed view follow this link [for current AeroPrint release](https://github.com/Digital-Transformation-Center/aeroprint/wiki/Live-Flight-(Current-AeroPrint-Release))

1. Open the terminal. You need two tabs open. In the first type ssh root@m0054. The system will prompt for yes or no. Type "y". Now the system will ask for a password. The password is oelinux123. Now in that same terminal tab type cd ~/aeroprint/ and press enter. now type source install/setup.bash and press enter. Finally in this tab type ros2 launch starling starling_launch.py and press enter. That terminal will start running part of the program. 

2. Now move to the second terminal tab. type cd ~/aeroprint/ and press enter, then type source install/setup.bash and press enter. Finally type ros2 launch host host_launch.py and the AeroPrint GUI will open. 

3. In the GUI type in the name of the object you would like to scan and enter the flight parameters. 
Note: there are limits for the size of the flight path. If you would like to send the scan to the printer check the box for printing. 

## Expected flight path:
- The drone will take off and the fly 3 circles around an object while facing it at different levels and land in the same spot it started. 

- Make sure there is enough distance between people/objects and the drone. Previously it has taken an unexpected flight path and will need an emergency shut off.

### Emergency shut off: 
- Kill switch on the controller (large button on left side marked SWA)
- land button on GUI

### If none of these stop the flight DO NOT ATTEMPT TO STOP THE DRONE. Maintain a clear distance until it is safe to handle. 

### Putting the drone away. 
- Make sure to charge the controller and drone battery after flight
- Note any damage or issues if applicable.


## Links for more detailed documentation and quick reference by users
[Issues with laptop](https://github.com/Digital-Transformation-Center/aeroprint/wiki/HP-ProBook-445-G9)

[Current AeroPrint release ](https://github.com/Digital-Transformation-Center/aeroprint/wiki/Live-Flight-(Current-AeroPrint-Release)) detailed instructions.

[Current issues](https://github.com/Digital-Transformation-Center/aeroprint/wiki/Flight-Path-Bugs-Errors) with development

[Debugging scripts](https://github.com/Digital-Transformation-Center/aeroprint/wiki/Debugging) with errors

[Flight log documentation](https://github.com/Digital-Transformation-Center/aeroprint/wiki/Live-Flight-Troubleshooting-(Living-Document))

[Additional links](https://github.com/Digital-Transformation-Center/aeroprint/wiki/Links) to manufacturer documentation
