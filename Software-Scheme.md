## Active Control "Nodes"
These are the nodes, or scripts, that are present in AeroPrint v1.0.0. These nodes correspond with the nodes and ROS topics outlined in the [ROS topic spreadsheet](https://docs.google.com/spreadsheets/d/1Y6oiImIveAuDBZtEma31qTKM4opTlhWl7sIRLDlsNt4/edit?usp=sharing).
|Node Name|File Path (relative to `aeroprint/`)|Purpose|
|---|---|---|
|Host/GUI|`src/host/host/aeroprint_gui.py`|Serve the main desktop user interface, output flight parameters.|
|Starling/Flight Control|`src/starling/starling/circle_flight.py`|Respond to flight parameters, perform flight, output scan timing signals.|
|Starling/Custom PC Publisher|`src/starling/starling/custom_pc_publisher.py`|Convert raw ToF data into pose-adjusted data and publish.|
|Host/PC Collection|`src/host/host/pc_collection.py`|Collect pointcloud data during scan timing sequence, save to .pcd files|
|Host/PC Post Processor|`src/host/host/pc_post_processor.py`|Filter and clean up collected pcd files, output combined and filtered pcd file.|
|Host/Mesher|`src/host/host/mesher.py`|Generate mesh from combined and filtered pcd, save mesh.|
|Printer/Printer Control|`src/printer/printer/printer_control.py`|Generate gcode from mesh and send to Prusa MK 4.|

## Dependencies
These dependencies are apt packages or are otherwise available via rosdep. See 
As this project grows, more and more packages will be required to run the application. This document is meant to keep an up-to-date list of all necessary dependencies, their versions, how to install them, and where they come from. Please refer to this document and update it when adding or managing project dependencies. 

## Python Packages
|Package Name|Version|URL|Package(s)|Use|ROSdep Package Name|Added to Package(s)|
|---|---|---|---|---|---|---|
|Ros2|Foxy|[Ros2 Foxy](https://docs.ros.org/en/foxy/Installation.html)|Host, Starling, Printer|Communication middleware|rclpy|:heavy_check_mark:|
|PyQt5|5.15.10|[PyQt5](https://pypi.org/project/PyQt5/)|Host|Graphical User Interface|python3-pyqt5|:heavy_check_mark:|
|Numpy|1.26.4|[Numpy](https://pypi.org/project/numpy/)|Host, Starling|Data operations|python3-numpy|:x:|
|Open3D|0.15.0|[Open3D](https://pypi.org/project/open3d/)|Starling, Host|3D operations|python3-open3d|:x:|
|PrusaLinkPy|2.1.0|[PrusaLinkPy](https://pypi.org/project/PrusaLinkPy/)|Printer|Printer control|N/A|:x:|
|Paramiko|3.4.1|[Paramiko](https://pypi.org/project/paramiko/)|Host|In-python SSH|python3-paramiko|:heavy_check_mark:|
|Rclpy|3.2.1|[Rclpy](https://docs.ros.org/en/rolling/p/rclpy/)|Host, Starling, Printer|Python API for ROS2|rclpy|:heavy_check_mark:|
|Std_Msgs|N/A|[std_msgs](http://wiki.ros.org/std_msgs)|Host, Starling, Printer|Primitive data types for ROS|std_msgs|:heavy_check_mark:|
|Sensor_Msgs|N/A|[sensor_msgs](http://wiki.ros.org/sensor_msgs)|Host, Starling|Sensor data types for ROS|sensor_msgs|:heavy_check_mark:|
|Geometry_Msgs|N/A|[geometry_msgs](http://wiki.ros.org/geometry_msgs)|Starling|Geometry primitives for ROS|geometry_msgs|:heavy_check_mark:|
|PX4_Msgs|N/A|[px4_msgs](https://github.com/PX4/px4_msgs)|Starling|PX4 ROS 2 message definitions|px4_msgs|:heavy_check_mark:|
|Trimesh|4.4.9|[trimesh](https://pypi.org/project/trimesh/|Host|Process and create meshes|python3-trimesh-pip|:x:|

## Control Node Imports
This is a table of packages imported by each node, as defined in the above tables.
|Node Name|Package Imports|
|---|---|
|Host/GUI|pyqt5, rclpy, std_msgs, sensor_msgs|
|Starling/Flight_Control|rclpy, std_msgs, px4_msgs|
|Starling/Custom PC Publisher|rclpy, sensor_msgs, geometry_msgs, std_msgs, open3d, numpy|
|Host/PC Collection|rclpy, sensor_msgs, std_msgs, open3d, numpy|
|Host/PC Post Processor|rclpy, std_msgs, numpy, open3d|
|Host/Mesher|rclpy, std_msgs, open3d, trimesh|

## User Interface Map and Software Process Diagram
A mapping has been made in LucidChart for both the user interface, and the internal software processes. 

[View LucidChart Diagram](https://lucid.app/documents/embedded/ea77b306-6f95-4b6d-a9c0-d4801a26de2f?invitationId=inv_483b8252-3e6d-4dbf-b198-f05aeb695d09#)
