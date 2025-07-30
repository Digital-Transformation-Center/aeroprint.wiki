If you are a new developer on the AeroPrint project, you will want to reference this document. There is a lot to know before touching the software or the Starling, so it is important to read and understand this document thoroughly. If you have any questionds, contact [ryan.kuederle@udri.udayton.edu](mailto:ryan.kuederle@udri.udayton.edu?subject=AeroPrint%20Question:).

## What is AeroPrint?
The intent of AeroPrint is to demonstrate a real-world application of the digital thread ([Here's a useful presentation about that](https://adt.larc.nasa.gov/wp-content/uploads/sites/14/2015/03/DigitalThread_for_ERS_Annual_Tech_Meeting_Final_DistA.pdf)). By using a drone to autonomously and automatically digitize physical assets, this technology has real potential to improve the operations of [AFLCMC](https://www.aflcmc.af.mil/). The main benefit of AeroPrint as a digital thread demonstration is that it can be shown in real-time. In addition, with enough safety and usability improvements, DTC guests can use AeroPrint on their own to experience the digital thread. By integrating a 3d printer, AeroPrint can also tangibly show how modern technology can integrate physical objects with digital software.

### Technology
The star of the show for AeroPrint is the [ModalAI VOXL 2 Starling](https://docs.modalai.com/starling-2-hardware-overview/). What makes this drone special are two very important details:

1. Starling is designed from the beginning for development; it runs linux and uses open-source flight software. This means what Starling is capable of is only limited by your imagination.
2. Starling has an integrated ToF(Time-of-Flight) sensor. This sensor captures images much like a camera. However, rather than collecting data in the form of light levels, the ToF sensor collects distance measurements. Learn more about ToF [here](https://www.ti.com/lit/wp/sloa190b/sloa190b.pdf).

With these two critical features, we can develop software to achieve the goals of AeroPrint. 

### Current Status
Much of the ground work of AeroPrint has been laid. However, AeroPrint is not in a state of easy demonstration and reliability. To learn more about what the current AeroPrint release has accomplished, rever to [this page](https://digital-transformation-center.github.io/aeroprint/index.html), which serves as the official documentation for AeroPrint code. Here you can also find documentation on the important software packages of AeroPrint. 

## Getting Started
To begin development on the AeroPrint project, you will need to understand the following topics:

- Object-oriented programming in Python
    - AeroPrint is almost entirely written in python, at least where it can be.
- Robot Operating System (ROS)
    - ROS is a critical tool used in most robotics research. ROS is an open-source software packages that among many other things, manages networking and data communication between robot systems.
- The Linux Operating System
    - Development on the AeroPrint software package is done in Linux to give the development team maximum control and to enable the use of packages like ROS. 
- The ModalAI VOXL 2
    - VOXL 2 is the brain of the Starling and it's important to understand both its hardware and its software. 
- PX4
    - PX4 is an open-source research platform that handles controls of the drone. PX4 integrates with ROS to enable programmatic control of the drone.
- 3D Printing
    - To develop software to automate 3D printing, it is of course important to understand the technology. In addition, live flight often means breaking things - so you might want to print replacement parts.
- 3D data processing
    - AeroPrint would not be possible without an understanding of how the raw ToF data can be transformed into usable 3d models. 
- Git
    - Understanding version control is vital for working on AeroPrint. 

 For general development information, refer to the [Contributing page](https://github.com/Digital-Transformation-Center/aeroprint/wiki/Contributing).

## Programming in Python
If you are unfamiliar with Python programming, I recommend [this guide](https://www.w3schools.com/python/). I would point out a couple sections of that guide, but unfortunately they are all of equal importance. So, brush up on all of them.

## Robot Operating System (ROS)
This is a point where a lot of people have confusion because unless you have done robotics research before, you probably have no idea *what* ROS is, let alone how to use it. So I'll boil it down to what's important in the case of AeroPrint.

Imagine, for example, the Starling captures ToF data from its sensor. Somehow you must take this data, in some common and useful format, and send it over the network to a base computer. Then, on the base computer, you must have some way to interrupt the program operation to process the ToF data when it is made available. Think about how you might accomplish this - it will probably be pretty complex and difficult. This is why we use ROS. 

### Writing ROS Scripts
ROS implements a publisher and subscriber model (very important). To accomplish this task with ROS, we first establish a *topic*. Think of a topic as a channel with a specific data type for transmitting data. So we will create a topic by the address of `/tof` with a datatype of [`PointCloud2`](https://docs.ros.org/en/noetic/api/sensor_msgs/html/msg/PointCloud2.html). PointCloud2 is a well-documented sensor message data type bundled with ROS. ROS also includes data types for anything from boolean values to color camera images. So now, on the starling, we create an instance of a Publisher object with a topic of `/tof` and a datatype of `PointCloud2`. We also establish a Quality of Service protocol (QoS) which lets ROS know how flexible or reliable the messages need to be. So here, we would end up with this line in our Python class:
``` python
import rclpy
from rclpy.node import Node
from rclpy.qos import QoSProfile, ReliabilityPolicy, HistoryPolicy,
                        DurabilityPolicy
from sensor_msgs.msg import PointCloud2

class ToFNode(Node):
...
        # Configure QoS profile for publishing and subscribing
        qos_profile = QoSProfile(
            reliability=ReliabilityPolicy.BEST_EFFORT,
            durability=DurabilityPolicy.TRANSIENT_LOCAL,
            history=HistoryPolicy.KEEP_LAST,
            depth=1,
        )

        # Create flight publishers
        self.tof_publisher = self.create_publisher(
            PointCloud2, "/tof",
            qos_profile
        )
...

```

You'll notice here that we've created a `ToFNode` class that inherits from the ROS `Node` class in the `rclpy` python package. When ROS 2 is installed, the `rclpy` package along with the different message packages are added to the Python install. In this snippet, we create a class for a ROS 2 node with a ToF publisher as described above. Nodes in ROS allow us to break up the tasks performed by a robot to make the software modular, and in this case for publishing ToF data. 

Now we can call `tof_publisher.publish(msg)` where msg is an instance of the `PointCLoud2` class that we construct. On the host computer, we can now create a subscriber to deal with the data published by the drone. In a similar manner we implement the following code.

``` python
    ...
    self.tof_subscriber = self.create_subscription(
        PointCloud2,
        "/tof",
        self.tof_callback,
        qos_profile,
    )

    ...

def tof_callback(self, msg):
    print(msg.header.frame_id)

```

Here, in a class that inherits from `Node`, we create a subscriber to the `/tof` topic that calls the `tof_callback` function, which in this case prints the frame id from the header of the message. 

When you create ROS subscribers, you can follow a similar format. Note that the `qos_profile` shown is used by PX4 topics on the Starling, so the same should be used for any control nodes that publish to the `/fmu/...` topics.

#### Spinning
While it's clear how a publisher's `publish` function is called to publish data, it's not so clear when a subscriber will actually pickup a published message.

The ROS 2 python psackage rclpy includes a `spin` function that can be used in the following way.
``` python
class ToFNode(Node)... # The node we implemented earlier

def main(args=None):
    rclpy.init(args=args)
    node = MySubscriberNode()

    # This starts the loop and handles all callbacks
    rclpy.spin(node)

    # Optional: Cleanup after shutdown
    node.destroy_node()
    rclpy.shutdown()

```
The spin function will block and process messages, timers, and more, which includes calling appropriate callbacks when messages are received. To learn more about controlling ROS 2 nodes, visit [this page](https://docs.ros2.org/foxy/api/rclpy/api/init_shutdown.html#rclpy.create_node).

### Packaging ROS Nodes
When we construct a ROS 2 node, we don't just create a python file and run it on its own. Instead, ROS has built-in functionality for creating packages that will keep you organized, ensure dependencies are met, and make running ROS nodes much simpler. 

First, you'll have your project directory, which in the case of AeroPrint is the `aeroprint` directory created when you clone the GitHub repository. Then, inside of the project directory will be a `src` directory--and this is where all the ROS packages will live. 

In the current AeroPrint release, the main packages are `host` and `starling`. It should be self-evident here which package runs where. The layout of these packages is created by ROS from a command like the following.
``` bash
ros2 pkg create --build-type ament_python <package_name>
```

Any created package will have a subdirectory with the same name as the package. For example, if you look into the `host` package in `aeroprint/src/host`, you will see another `host` directory. This is where all the source code lives. In the source code directory, you may note that there is an empty `__init__.py` file. This is there on purpose and you can read more about it [here](https://www.geeksforgeeks.org/what-is-__init__-py-file-in-python/).

You'll also notice a few important files: `package.xml` and `setup.py`. These files you will likely touch at some point.

#### package.xml
This file contains metadata about the package like its version, the maintainer, the software license, and more. Probably most important, this file contains dependencies for the package. Using a tool called rosdep ([learn more here](https://docs.ros.org/en/foxy/Tutorials/Intermediate/Rosdep.html)), dependencies can automatically be installed with the ROS package. 

#### setup.py
This file is vital for execution of ROS nodes. This file is largely auto-generated by ROS, but changes are necessary as nodes and python packages are created. In the host package's setup.py, you'll notice a packages array. In the host source code, you'll also notice some nested python packages for things like the GUI and its various pages. These packages must be defined in `setup.py` or ROS will not know where to find them when ROS nodes are run. 

There is also a dictionary called `entry_points` with an element called `"console_scriptrs"`. This is where all the executables needed in the package are defined. For example, we can create an executable called `gui` by defining `gui = host.aeroprint_gui:main`, which will call the main function in the `ardoprint_gui.py` file in the host package. Any executable file must be defined in a similar manner. 

### Running ROS Nodes
Now that you understand how to make ROS nodes, you now need to run them. The first step to executing any ROS node is to build the executables. To do this, with the ament_python packages, we can use colcon to build the executables from the source code. In the `aeroprint/` directory, run the following command:
``` bash
colcon build
```
This will build the executables from your source code. However, your linux shell still has no idea about the executables. To add them to your terminal instance, run 
``` bash
source install/setup.bash # You will need to do this in every new terminal instance, even if a rebuild has not been done. 
```
Now you're ready to run your ROS nodes.

With ROS 2, there are two main ways of running a ROS node. The first method is for running a single node. For example, the Graphical User Interface (GUI) for AeroPrint can be run on its own:
``` bash
ros2 run host gui
```
Here, we have to tell ROS which package (host) and which executable (gui) to run. This is great for testing individual nodes. And the great thing about ROS is though nodes communicate with each other, they do not depend on each other to execute unless explicitly defined. For example, the host package contains a `mesher` node that creates a 3d mesh from point cloud data. It also contains a `pc_post_processor` node which filters and combines point cloud data from individual frames. Though the function of these nodes are interdependent, they can be run individually for testing, with some other means of publishing sample data. 

To run multiple ROS nodes in an easily repeatable way, we can use the built-in ROS launch feature. First, we create a python file within the package's launch directory. Then, if your package has not yet been setup to use launch, you'll want to configure it in the `setup.py` file. Inside the `data_files` array, you'll want to add an entry like this to simplify building launch files:
``` python
        (       
            os.path.join("share", package_name, "launch"),
            glob(os.path.join("launch", "*launch.[pxy][yma]*")),
        ),
```
Now in your launch file, you can reference the following example for configuration:
```python
from launch import LaunchDescription
from launch_ros.actions import Node

def generate_launch_description():
    return LaunchDescription([
        Node(package="host", executable="gui", name="host"), 
        Node(package="host", executable="pc-collection", name="host"), 
        Node(package="host", executable="pc-post-processor", name="host"), 
        Node(package="host", executable="mesher", name="host"), 
        Node(package="printer", executable="printer-control", name="printer")
    ])
```
Here, we define nodes to run, providing the package name, the executable name, and some name for the execution. Here you can see that executables from different packages can be included in the same launch file. 

Now, after building the packages, you can run the following command to launch multiple nodes:
```
ros2 launch <package_name> <launch_file>.py
```

## The Linux Operating System
Because AeroPrint is built upon ROS and other Linux tools, it is developed using Ubuntu 20.04. If you are unfamiliar with Ubuntu or Linux commands and operations, follow [this guide](https://ubuntu.com/tutorials/command-line-for-beginners#1-overview) which will catch you up to speed. If you proceed with development blind to Linux's operation, you will not be productive. 

## ModalAI VOXL 2 - [docs.modalai.com](docs.modalai.com)
Throughout this project, you will refer to the ModalAI documentation extensively. It is important that you fully understand what happens inside of VOXL 2 (The platform upon which Starling is built) before writing any code for it. First, you'll want to read through sections 2, 3, 4, 5, 6, 7, 8, 9, 11, and 14 of the [VOXL Developer Bootcamp](https://docs.modalai.com/voxl-developer-bootcamp/). You will also want to familiarize yourself with the [VOXL SDK](https://docs.modalai.com/voxl-sdk/)

ModalAI's docs are instrumental in ensuring that you do not break things. unfortunately, breaking things is part of software development, so if you brick the Starling (which really should not happen), there are also resources on recovering it and recalibrating. 

### Simulation
Before ever flying with new code, you must simulate the flight. Even if your code looks perfect, unexpected things happen, and craching in simulation is much less consequential than crashing the Starling. TO assist with this, we've prepared a detailed guide to simplify the process of running Hardware-in-the-loop (HITL) simulation, which can be found by accessing [this link](https://github.com/Digital-Transformation-Center/aeroprint/wiki/Simulation). 

### Live Flight
We've prepared a separate guide for live Starling flight with AeroPrint that covers the entire process, which can be found [here](https://github.com/Digital-Transformation-Center/aeroprint/wiki/Live-Flight-(Current-AeroPrint-Release)). 

## PX4
PX4 provides the foundational flight control for the Starling. Sensor data from the Modal Pipe Architecture (MPA) is fed to PX4, which in turn produces motor controls for desired movement. With ROS installed properly on Starling, PX4 topics become available to use with ROS, allowing us to control Starling and implement autonomous or programmatic flight paths. [This guide](https://docs.px4.io/main/en/getting_started/px4_basic_concepts.html) will get you up to speed on PX4's basic concepts. 

For use within ROS applications, we have developed [this guide](https://github.com/Digital-Transformation-Center/aeroprint/wiki/ROS2-PX4) which will aid both in understanding existing code and developing new code. 

## 3D Printing
While autonomous flight and data processing are really the meat of the AeroPrint software stack, the 3D printing component is important for the full digital thread experience. A ROS printer control node exists within the `printer` package which generates gcode from a mesh file, and commands the networked Prusa MK4 to begin printing. 

This code makes use of [PrusaLinkPy](https://pypi.org/project/PrusaLinkPy/) and [Slic3r](https://slic3r.org/), an open-source 3D printing toolbox which allows gcode generation to be done programmatically. 

If you are unfamiliar with the process of 3D printing, there are a plethora of online resources to help. 

## 3D Data Processing
AeroPrint processes ToF data with a multi-stage process, starting onboard the Starling. Each ToF message is simply an array of points relative to the sensor on the drone. If we directly combine all the captures together into one point cloud, it will not align with reality. So, we have implemented a middle-man ROS node which takes the raw ToF data published through ROS and re-publishes the data transformed into points with a common reference frame (each frame has an identical zero point, the starting position of Starling). Then, the combined point cloud data is filtered based on the user's input parameters (communicated by ROS). This processing is done through two ROS nodes. The first node, `pc_collection`, collects point cloud data into local files, the directory of which is specified in the Settings panel in the UI. The second node is the `pc_post_processing` node which combines the collected point cloud files and filters them. 

This results in one mass of points, which can be converted into a mesh. This process is handled by the `mesher` node, which implements tools provided by [open3d](https://www.open3d.org/) and [trimesh](https://trimesh.org/).

## Git
I recommend starting with [this guide](https://docs.github.com/en/get-started/git-basics), and googling. Git will be essential for working on this project.

## Deploying
Deploying AeroPrint in the 1.2 release is designed to be fast and easy, but it's still important to understand. 

In all **updated** branches, you should find a `deploy` folder which contains two packages (`starling` and `host`). Because all compute features of Aeroprint 1.2 are run locally on Starling, only the `starling` package in the `deploy` section is used. 

Deploying on the Starling can be as easy as one command line, buts it's important to know how we got there. First, in the `exec` folder, youll find the files:
```
Dockerfile
entrypoint.sh
px4_msgs_install.tar.gz
requirements.txt
```

`Dockerfile` is the most critical file, as it contains all the information to configure the container in which AeroPrint runs ([learn more](https://docs.docker.com/reference/dockerfile/)). Entrypoint is the script that is run when the container starts, which is configured at the end of the `Dockerfile`. The contents of this file will look something like this: 
``` bash
source /opt/ros/humble/setup.bash
source /home/aeroprint_user/external_packages/install/setup.bash

colcon build
source install/setup.bash

ros2 launch starling aeroprint.launch.py

echo "Starting the host entrypoint script..."
```
Here, we make sure to source the ROS 2 Humble install and the PX4 messages install (in external_packages). Then, we build the AeroPrint ROS packages. It's important to note that the source files for AeroPrint are not copied into the container, but mounted, So if files in `aeroprint` change on the drone and it is rebooted, the container will change. Finally, using ROS2 launch ([learn more](https://docs.ros.org/en/foxy/Tutorials/Intermediate/Launch/Launch-Main.html)), the code is executed. 

To run the container, we use Docker Compose ([learn more](https://docs.docker.com/compose/)), which is configured in the `aeroprint/deploy/starling/docker-compose-yaml` file. This file configured *how* the container will execute, including networking, mounted directories, etc. 

One important note about this file is that for AeroPrint to fly the Starling, the following settings must be present:
``` yaml
  network_mode: host
  ipc: host
```

The 'requirements.txt' file is also important, as it tells docker which Python packages are needed. If you need to install any packages with `pip` when you run your code, those packages should be added to the `requirements.txt` file. 

### Manual Execution
To run the container manually, in the `aeroprint/deploy/starling` directory, run the command 
``` bash
docker compose up
```

If you have made changes to packages (dependencies especially), you may want to rebuild the container using either:
``` bash
docker compose build # or
docker compose up --build # to run the container with a fresh build.
```

### Installation
To automatically run AeroPrint on startup, it is installed as a systemd ([learn more](https://systemd.io/)) service. In the latest versions, the service is called `aeroprint-chatter` and can be installed with the `aeroprint/deploy/starling/install.sh` file:
``` bash
bash install.sh
```

This script installs services for the necessary ROS and networking components alongside AeroPrint. 

This script only needs to be run once (so you will probably never need to run it).

However, the AeroPrint service can be managed in the following ways:
``` bash
systemctl stop aeroprint-chatter # Stop the container
systemctl restart aeroprint-chatter # Restart the container
systemctl start aeroprint-chatter # Start the container if it isn't running
systemctl disable aeroprint-chatter # Disable AeroPrint from running on boot (note this will not stop the container)
systemctl enable aeroprint-chatter # ENable AeroPrint to run on boot (note this will not start the container.)
```

## Passwords
Network, Starling, and 3D Printer login information can be found in [this sheet](https://docs.google.com/spreadsheets/d/1yFZEmc8ywkUk3hX5xoZtTVT8HxtQj8SddbJBOsPVF40/edit?usp=sharing). You must be granted explicit access to view this information. 

## Connecting to Starling
Information for connecting to the Starling's shell can be found [here](https://github.com/Digital-Transformation-Center/aeroprint/wiki/Connecting-to-the-Starling)

### Development Networking
A GL-iNet Beryl router is used in development to connect the Starling, a host computer, and the Prusa printer to the same network, while bridging internet from a host network (like the DTC WiFi). This router broadcasts an `aeroprint-net-5G` 5GHz and an `aeroprint-net-2.4G` 2.4GHz network. 

When logged into the router, you can configure things like the bridged network, clients and static IP addresses, etc. 
## Flying Starling
### Manual Flight
ModalAI has published a video to educate users on flying the Starling, which can be found [here](https://www.youtube.com/watch?v=Cpbbye3Z6co)

### Autonomous Flight
Flying with AeroPrint should be done with caution, as unexpected events will happen. First, always fly with the controller connected even if you do not intend to use it during flight. 

When the controller is connected, ensure the kill switch is not depressed, then attempt to arm the drone in manual mode to ensure proper functioning (you should know how to do this from [the video](https://www.youtube.com/watch?v=Cpbbye3Z6co)). If the drone does not arm, you may need to switch to Position Hold mode, then back to Manual mode and try again. See the FAQs section for more info. You may disarm the drone when you have ensured proper operation. This shoulod be done prior to every flight. 

Before flying autonomously, switch the controller to Position Hold mode (middle position on the mode switch). Then, center the left control stick. This setup will ensure that when there is an unexpected event, you can gain control over the Starling by simply switching control into manual mode (away position on the mode switch), and it will lower safely to the ground. 

During autonomous flight, the kill switch is a last resort, and will immediately disengage the motors, causing the drone to fall to the ground. Instead, switch the drone into manual mode to take control.

## FAQs
<details>
<summary>Why can't I arm the Starling?</summary>

This could be to several factors. 

1. First, make sure the ESC is connected to the control board (more information [here](https://github.com/Digital-Transformation-Center/aeroprint/wiki/Simulation#b-connect-the-usb-to-ttl-jst-connector-to-the-esc-connector-on-the-voxl2))
2. Next run `voxl-inspect-services` in the Starling shell. You should see a 'voxl-px4' and a `voxl-qvio-server` service that are running. If either are not running, enable and start them with systemd (learn how they were disabled [here](https://github.com/Digital-Transformation-Center/aeroprint/wiki/Simulation#manage-services))
3. If the necessary services are running and the ESC is connected, switch modes on the Starling controller, then try to arm. 
4. If all else fails, the controller may not be connecting, in which case you should follow [this guide](https://www.youtube.com/watch?v=7OwGS-kcFVg)
</details>

<details>
<summary>What ROS topics are used in AeroPrint?</summary>

Refer to the V1.2 page of [this sheet](https://docs.google.com/spreadsheets/d/1Y6oiImIveAuDBZtEma31qTKM4opTlhWl7sIRLDlsNt4/edit?usp=sharing) to see a list of ROS topics used. Note that this may be an incomplete list. 
</details>

<details>
<summary>How do I replace damaged propellers?</summary>

It's not uncommon in the event of a collision for the propellers on the Starling to be damaged. If any dents or other signs of damage are noticed, it is critical to replace the damaged propeller. 

With the AeroPrint supplies, there is a white box labeled 'AeroPrint Spare Propellers'. This box has propellers, small screwdrivers, and screws. 

First, note the direction of the propeller. There are two different propeller directions, and it is important that the replacement propellers face the right direction. Carefully unscrew the damaged propeller and discard of the propeller and the screw with which it was mounted. Then, grab a new screw (with blue loctite on the threads) and carefully screw on a new propeller until tight. 

Be very careful not to overtighten the screw, or the threads in the motor can be stripped.

If propellers are not threading properly into a motor, the motor itself may be damaged. To replace a motor, you can find a replacement [here](https://www.modalai.com/products/starling-2-replacement-parts?variant=49707605393712). You will need to solder the new motor to the speed controller in the same way the previous motor was installed. This will require disassembly of the drone. 

New propellers can be purchased oficially [here](https://www.modalai.com/products/starling-2-replacement-parts?variant=49707601822000), or for cheaper [here](https://www.amazon.com/Propellers-Accessories-Compatible-Replacement-Quick-Release/dp/B0987NWJ5N/).
</details>


