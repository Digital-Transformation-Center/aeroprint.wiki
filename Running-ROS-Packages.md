When you have [created scripts](https://github.com/kuederleR/aeroprint/wiki/Contributing#creating-ros-scripts) to run, you will, of course, want to run them. There are two primary methods for running ROS scripts.
1) Launch multiple scripts by using `ros2 launch`
2) Run a single script with `ros2 run`

## Prerequisites
- [Contributing to AeroPrint](https://github.com/kuederleR/aeroprint/wiki/Contributing)
## Install Dependencies
>[!NOTE]
> You will have to do this step every time the dependencies in `package.xml` files are changed.

ROS provides an easy way to ensure the correct dependencies are kept consistent when a ROS package is used across multiple computers. To install the necessary dependencies, run the comand:
```bash
rosdep install --from-paths src --ignore-src -r
```

## Build The Package

>[!NOTE]
> You will have to do this step every time you modify dependencies or change source code. If you do not, the changes you have made will not take effect.

In a bash terminal, in the `aeroprint/` directory, run `colcon build`. The output should look like the following: 
```bash
colcon build
# Starting >>> host    
# Starting >>> starling
# Finished <<< host [0.75s]                                        
# Finished <<< starling [0.95s]          
# 
# Summary: 2 packages finished [1.35s]
```

If you are doing this for the first time, it will create three folders, `install/`, `log/`, and `build`. Sometimes, the build may fail due to old files in these folders. It is safe to remove these directories and rerun `colcon build` if you have issues. To remove the build directories, run in the aeroprint directory
```bash
rm -rf install/ log/ build/ # Recursively (-r) force (-f) remove (rm) the directories.
```

### Source the ROS and Package Environments
To source the ROS environment in Ubuntu, run the following in a bash terminal:
```bash
source /opt/ros/foxy/setup.bash
```

To source the package environment, in the `aeroprint/` directory, run the following in a bash terminal:
```bash
source install/setup.bash
```

>[!TIP]
> If you don't want to have to source these every time you run ROS in a new terminal, execute the following to add them to your bash terminal.
> ```bash
> echo "source /opt/ros/foxy/setup.bash" > ~/.bashrc \
> && echo "source ~/aeroprint/install/setup.bash" > ~/.bashrc
> ```
> This will automatically source both scripts every time you open a new terminal window. 

## 1) Launch With ROS Launch
See ROS Launch Files // TODO Create this

Use the following command to launch with ROS launch:
```bash
ros2 launch <package_name> <launch_file>
```
Replace `<package_name>` with the name of the package and `<launch_file>' with with the launch file name.

Example, to launch `starling_launch.py` in the `starling` package, run 
```bash
ros2 launch starling starling_launch.py
```

## 2) Run With ROS Run
To run a single script in a ROS package, run the following command:
```bash
ros2 run <packge_name> <executable_name>
```
Replace `<package_name>` with the name of the package. Replace `<executable_name>` with the name given to the executable (see [Adding Python Files to Packages](https://github.com/kuederleR/aeroprint/wiki/Contributing#adding-python-files-to-packages)).

>[!TIP]
> To see a list of available executables in a ROS package, use the following command:
> ```bash
> ros2 pkg executables <package_name>
> ```
> Replace `<package_name>` with the name of the package.

Example, to run the `test_node` executable in the `host` package, run
```bash
ros2 run host test_node
```