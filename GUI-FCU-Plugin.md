The GUI_FCU_Plugin class is a Python class designed to enable integration of a GUI or other piece of software with the existing ROS flight node installed on the Starling drone in AeroPrint v1.2.

## Usage
You will need to integrate your software with the existing ROS packages (host and starling) to access this module. Once you have done so, you can import:
```python 
from host.gui_fcu_plugin import GUI_FCU_Plugin
```

In your GUI python module, initialize the plugin, and add callback functions, for example:
```python
def __init__(self)
    self.ros_node = GUI_FCU_Plugin()
    self.ros_node.set_heartbeat_alive_callback("heartbeat_alive", self)
    self.ros_node.set_heartbeat_dead_callback("heartbeat_dead", self)
```
