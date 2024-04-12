## Installing and Running ROS Scripts on VOXL
To get your code onto the Starling, first, ensure the drone is connected to WiFi in `station` mode (see [Starling Network](https://github.com/kuederleR/aeroprint/wiki/Flying-the-Starling#starling-network)), so that it has internet connection. 

Then, shell into VOXL2 (see [Connecting to Starling](https://github.com/kuederleR/aeroprint/wiki/Flying-the-Starling#connecting-to-starling)).

In the VOXL2 command line, switch to the areoprint directory by executing the following command: 
```bash
cd ~/aeroprint
```

Update your local repository with the following command:
```bash
git fetch origin
```

Then, checkout the branch to which you have pushed your code (see [Saving Your Work](https://github.com/kuederleR/aeroprint/wiki/Contributing#saving-your-work)) by executing the following command:
```bash
git checkout <your_branch> # Replace <your_branch> with the id of the branch where you pushed your code.
```

Now, pull the updated code from the repository:
```bash
git pull
```

To build and run ROS programs, follow the instructions in [Running ROS Packages](https://github.com/kuederleR/aeroprint/wiki/Running-ROS-Packages). 

To execute python files that have not been correctly packaged, run `python3 <python_script_path>`



## Paths
To control the ModalAI Starling through ROS2, we need to tell PX4 to continuously set position, velocity, and acceleration in x, y, and z axes. 

The fig8.py file in this repo has example code from ModalAI on how to do this. Click [here](https://www.desmos.com/calculator/o4hgs9o3n1) to see the path and how the different vlaues are calculated. 