# PX4 Commands in ROS2

## PX4 Background
### uORB Bridge to ROS2
Much like ROS, uORB is asyncronous `publish()`/`subscribe()` messaging. PX4 provides a uXRCE-DDS middleware which allows uORB topics to be ported to ROS 2. 

When [installing ROS 2](https://docs.modalai.com/ros2-installation-voxl2/) on the Modal AI Starling, a `voxl-microdds-agent` service can be configured, which ports the PX4 uORB topics to ROS 2. When this service is running, a list of topics will appear which can be used to monitor and control PX4. With the `voxl-microdds-agent` service running, running `ros2 topic echo` in the Voxl terminal will produce an output like the following:

``` bash
/fmu/in/obstacle_distance
/fmu/in/offboard_control_mode
/fmu/in/onboard_computer_status
/fmu/in/sensor_optical_flow
/fmu/in/telemetry_status
/fmu/in/trajectory_setpoint
/fmu/in/vehicle_attitude_setpoint
/fmu/in/vehicle_command
/fmu/in/vehicle_mocap_odometry
/fmu/in/vehicla_rates_setpoint
/fmu/in/vehicle_trajectory_bezier
/fmu/in/vehicle_trajectory_waypoint
/fmu/in/vehicle_visual_odometry
/fmu/out/failsafe_flags
/fmu/out/position_setpoint_triplet
/fmu/out/sensor_combined
/fmu/out/timesync_status
/fmu/out/vehicle_attitude
/fmu/out/vehicle_control_mode
/fmu/out/vehicle_gps_position
/fmu/out/vehicle_local_position
/fmu/out/vehicle_odometry
/fmu/out/vehicle_status
```

The `/fmu/out` topics can be subscribed to for PX4 telemetry. Publishing to the `/fmu/out` commands allows the drone to be controlled. To find information on a given topic, simply run 

``` bash
ros2 topic info <topic_name>
```
>[!TIP]
> This is a useful tool for exploring additional ways to work with PX4 from your ROS2 nodes.

Running this, we get something like
``` bash
voxl2:~$ ros2 topic info /fmu/in/vehicle_command
Type: px4_msgs/msg/VehicleCommand
Publisher count: 0
Subscription count: 1
```

### Heartbeat
For safety MAVLink requires a heartbeat signal at a rate `> 2Hz` to remain in offboard mode. If this heartbeat signal is broken, the drone will exit offboard mode and the flight will not continue. 
[Source](https://docs.px4.io/main/en/flight_modes/offboard.html#description)

The action performed when the heartbeat signal is lost is defined by a PX4 parameter, [`COM_OBL_RC_ACT`](https://docs.px4.io/main/en/flight_modes/offboard.html#description). This parameter, by default, is configured to switch the drone to position mode, at which point it can be manually controlled. 

The `px4-param` command can be used on Voxl to see and modify PX4 parameters. Running `px4-param show` lists the PX4 parameters, where the `COM_OBL_RC_ACT` parameter is shown to be `0`, which is the default value for position mode. 

The heartbeat signal is published via an `OffboardControlMode` message.

```python
from px4_msgs.msg import (
    OffboardControlMode
)

# https://docs.px4.io/main/en/msg_docs/OffboardControlMode.html
```

An offboard control publisher will need to be created.
``` python
self.offboard_control_mode_publisher = self.create_publisher(
    OffboardControlMode, "/fmu/in/offboard_control_mode", qos_profile # See the QoS Profile section
)
```

Typically at a rate of 1Hz or greater, a function like the following is called to publish a heartbeat.
``` python
def publish_offboard_control_heartbeat_signal(self):
    """Publish the offboard control mode."""
    msg = OffboardControlMode()
    msg.position = True
    msg.velocity = False
    msg.acceleration = False
    msg.attitude = False
    msg.body_rate = False
    msg.timestamp = int(self.get_clock().now().nanoseconds / 1000)
    self.offboard_control_mode_publisher.publish(msg)
```

The parameters of the `OffboardControlMode` topic are used set the control mode of the drone. For most operations, `position` will be set to `True`, as the position of the drone is what will be controlled.

[Source](https://docs.px4.io/main/en/flight_modes/offboard.html#ros-2-messages)

### QoS Profile

## Flight Control
To control the drone in offboard mode, it must first be commanded into offboard mode. To set offboard mode, the VehicleCommand message is used over the publisher:
``` python
# Publisher for vehicle commands
self.vehicle_command_publisher = self.create_publisher(
    VehicleCommand, "/fmu/in/vehicle_command", qos_profile
)
```


``` python
# Function for publishing vehicle commands
def publish_vehicle_command(self, command, **params) -> None:
    """Publish a vehicle command."""
    msg = VehicleCommand()
    msg.command = command
    msg.param1 = params.get("param1", 0.0)
    msg.param2 = params.get("param2", 0.0)
    msg.param3 = params.get("param3", 0.0)
    msg.param4 = params.get("param4", 0.0)
    msg.param5 = params.get("param5", 0.0)
    msg.param6 = params.get("param6", 0.0)
    msg.param7 = params.get("param7", 0.0)
    msg.target_system = 1
    msg.target_component = 1
    msg.source_system = 1
    msg.source_component = 1
    msg.from_external = True
    msg.timestamp = int(self.get_clock().now().nanoseconds / 1000)
    self.vehicle_command_publisher.publish(msg)
```

``` python
# Function to engage offboard mode
def engage_offboard_mode(self):
    """Switch to offboard mode."""
    self.publish_vehicle_command(
        VehicleCommand.VEHICLE_CMD_DO_SET_MODE, param1=1.0, param2=6.0
    )
    self.get_logger().info("Switching to offboard mode")
```

### Arming/Disarming
For arming and disarming, the same vehicle command publisher is used.

``` python 
def arm(self):
    """Send an arm command to the vehicle."""
    self.publish_vehicle_command(
        VehicleCommand.VEHICLE_CMD_COMPONENT_ARM_DISARM, param1=1.0
    )
    # Optionally set a variable to track armed
    self.get_logger().info("Arm command sent")

def disarm(self):
    """Send a disarm command to the vehicle."""
    self.publish_vehicle_command(
        VehicleCommand.VEHICLE_CMD_COMPONENT_ARM_DISARM, param1=0.0
    )
    # Optionally set a variable to track armed
    self.get_logger().info("Disarm command sent")
```

### Takeoff
To takeoff using PX4 with ROS2, the PX4 message `TrajectorySetpoint` will be used (see [Trajectory Setpoint](#trajectory-setpoint)).

The following function should be used for takeoff. This will set the drone to move to a position. The drone will follow a straight path at it's default speed to get to the defined position and yaw direction. Yaw should be in the range of -180 to 180 degrees. 
``` python
def publish_takeoff_setpoint(self, x: float, y: float, z: float, a: float):
    """Publish the trajectory setpoint."""
    msg = TrajectorySetpoint()
    msg.position = [x, y, z] # Meters
    msg.yaw = (a) * math.pi / 180.0
    msg.timestamp = int(self.get_clock().now().nanoseconds / 1000)
    self.trajectory_setpoint_publisher.publish(msg)
    # Optionally set a variable to track taken off
```

### Landing
To land the drone, the command publishing function introduced in [Flight Control](#flight-control) is used. This time, the `VEHICLE_CMD_NAV_LAND` enum is used, with all parameters defined as `0.0`. If a particular yaw angle is desired, the 

### Setpoints

### Controls Testing Guide
#### Arm and Disarm Test
Start with testing arming and disarming. Create a script that arms the drone, waits a period of time, and disarms the drone. This script will require the hearbeat signal, setting offboard mode, and the arm and disarm functions. 

#### Takeoff and Land Test

#### Orientation Issues
Px4 gets its orientation from qvio, but if ther is no qvio, the orientation will be received from IMU. So if you reset qvio and it doesn't find enoug points, orientation will continue to be defined by IMU. This is likely what is causing orientation issues. 

## Frame Conventions
ROS 2 and PX4 have different frame conventions. It is important to understand how these interoperate before writing flight paths. 

Review [PX4's guide on frame conventions](https://docs.px4.io/main/en/ros2/user_guide.html#ros-2-px4-frame-conventions).

## Useful References
### Trajectory Setpoint
The `TrajectorySetpoint` PX4 message is used to command PX4's PID position controller. For smooth flight, the setpoints need to be kinematically consistent, meaning acceleration and velocity should align properly position setpoints. The acceleration should produce the velocities at each setpoint, and the velocity should produce the position at each setpoint. 

Each message should have the following parameters:
- position (x, y, z)
- velocity (x, y, z)
- acceleration (x, y, z)
- yaw (-pi to pi)
- yawspeed (rad/s)

The trajectory setpoints should be in the NED frame of reference (see [Frame Conventions](#frame-conventions)), where positive x is forward, positive y is right, and positive z is down.

The trajectory setpoint publisher should be defined as follows:
``` python
self.trajectory_setpoint_publisher = self.create_publisher(
    TrajectorySetpoint, "/fmu/in/trajectory_setpoint", qos_profile
)
```

### Resources
- [uORB Messaging in PX4](https://docs.px4.io/main/en/middleware/uorb.html)
- [ROS 2 DDS Implementations](https://docs.ros.org/en/foxy/Installation/DDS-Implementations.html)