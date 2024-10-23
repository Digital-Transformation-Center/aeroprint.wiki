This page details the user inputs collected from the user, and the outputs of the AeroPrint software.

## Inputs
Inputs are fed through the flight control panel of the AeroPrint desktop User Interface, shown below:
![image](https://github.com/user-attachments/assets/86b85f1b-bc9f-417a-bdfa-1cf3eaaf8cdb)

|UI Input Title|Input Identifier|Input Type|Use|
|---|---|---|---|
|Select Dataset|select_dataset|string|Defines the name of the dataset to work within, which controls where outputs are stored, and what models the object recognition ML will be trained on.|
|Scan Title|scan_title|String|A title for the resulting scan, which will determine a directory where scan-specific outputs will be dumped.|
|Scan Radius|scan_radius|Decimal Value|Defines the radius (in m), from the center of the object, that the flight path will follow. This also affects the processing of some 3D data.|
|Object Height|object_height|Decimal Value|Defines a rough value for the height (in m) of the object being scanned. Also affects filtering of 3D data.|
|Object Starting Height|object_starting_height|Decimal Value|Defines the height (in m) of the bottom of the object, relative to ground level. This is also used for filtering of 3D data.|
|Ready|ready|Button Click|Acts as a trigger to begin the flight sequence.|
|Land|land|Button Click|An emergency feature, which erases the pre-programmed flight path created after *ready*, then lands the drone below its current position.|

### Additional Inputs
In the top left of the AeroPrint desktop software, by pressing `AeroPrint > Settings`, a simple settings menu will open. Currently, this settings page includes one important input that must be modified at least upon installation of the software. 
![image](https://github.com/user-attachments/assets/edbab47a-df23-4112-b4cc-a1554b381be2)
|UI Input Title|Input Identifier|Input Type|Use|
|---|---|---|---|
|Resources File Path|resources_file_path|String (absolute file path)|Defines the folder where all databases and subsequent files will be created on the user's computer. Users can also use the `Select Folder` button to open a graphical file browser, where they can choose a directory. |

Another variable is important (when considering the software development side) to the flight path. In the Starling/Flight Control node (see [Active Control Nodes](https://github.com/Digital-Transformation-Center/aeroprint/wiki/Software-Scheme#active-control-nodes)), there is a variable called `cycle_s`. This variable is meant to be phased out in future versions, but in version 1.0.1, sets a static time for each revolution of the Starling. In a future version, the flight path calculations won't change, but an additional calculation for `cycle_s` will be needed to determine the time necessary to complete one revolution not based on a static value, but based on a constant desired velocity during the flight.

In the Host/PC Collection node, a variable `pc_interval` is defined, which determines the interval (in seconds) over which raw point cloud data will be saved.


## Outputs
AeroPrint has many outputs, in the form of created or modified files, and in the form of physical action.
### Actions
Assuming valid inputs have been entered into the user inputs defined above, a predictable path for the Starling drone is followed after the `ready` user input is activated. TO understand this path, it is first important to have a common understanding of the Starling drone's relative axes, as these axes will be used to define paths. 
|Axis|Positive Direction From Drone's Perspective|
|---|---|
|x|Forward|
|y|Left|
|z|Up|

Based on these axes, the drone's flight path is defined as (starting after takeoff sequence, ending before landing sequence):

> [!Note]
> Before reading the strictly defined mathematics governing the drone flight, understand in plain terms what the flight looks like.
> 
> The drone will start with its camera (front) facing the object to be scanned with the drone's center approximately `flight_radius` meters away from the object's center. The drone will takeoff to the flight of its first circular path, and perform three scans. The first will be 0.2 meters above the object to capture top details. The second will be in the center of the first and third. The third will be 0.2 meters above the bottom of the object, just to ensure there is no floor collision. During each circular path, the drone will fly for a duration of $cycle\\_s$ in a constant radius around the object, with the front of the drone continuing to face the object at all times. Between each level, the drone will quickly jump to the appropriate altitude. This is the description of the flight from which these governing equations were derived, thus resulting in the v1.0.1 flight implementation. 

**For time $<cycle\\_s$:**

$$a = -\pi\rightarrow\pi$$

$a$ moves linearly from $-\pi$ to $\pi$ over the time $cycle\\_s$, and continues this pattern for every $n$ multiple of $cycle\\_s$.

**$x$, $y$, and $z$, positions:**

$$s_x = flight\\_radius\cdot(1 + \cos(a))$$

$$s_y = flight\\_radius\cdot\sin(a)$$

$$s_z = object\\_height + object\\_starting\\_height + 0.2$$

$$v_x = -flight\\_radius\cdot\sin(a)$$

$$v_y = flight\\_radius\cdot\cos(a)$$

$$v_z = 0$$

$$a_x = -flight\\_radius\cdot\cos(a)$$

$$a_y = -flight\\_radius\cdot\sin(a)$$

$$a_z = 0$$

The drone always faces towards the center of the object during flight, making its yaw:

$$yaw = \arctan(a_y/a_x)$$

For any time where $cycle\\_s$ < time < $2\cdot cycle\\_s$, All values stay the same, except:

$$s_z = (object\\_height + object\\_starting\\_height) / 2 + 0.2$$

And for any time where $cycle\\_s$ < $2\cdot$ time < $3\cdot cycle\\_s$

$$s_z = object\\_starting\\_height + 0.2$$

### Use and Safety Output
Users and objects should not be planned within 1 meter laterally of the drone's flight, and the drone should not come within 0.2m vertically of floors and ceilings. 

Thus, a safety boundary should be considered with the following formula:

$$r_{safety} = flight\\_radius + 1$$

$$z_{safety} = 0.2 + object\\_height + object\\_starting\\_height + 0.7$$

In practice $z_{safety}$ should be considered the minimum ceiling height required by the scan environment. An extra 0.5m is added on top of the theoretical safety buffer because the drone can overshoot its starting altitude, then return to it during the takeoff procedure. 

### File System Outputs
When the `ready` button is pressed, the following file tree will be created:
```
resources_file_path
|-- select_dataset
|   |-- `datasets`
|   |   |-- scan_title
|   |   |   |-- `images`
|   |   |   |   |-- Generated image files (.jpg)
|   |   |   |-- `pointclouds`
|   |   |   |   |-- Generated pcd files (.pcd)
|   |   |   |   |-- Combined pcd (combined_filtered.pcd)
|   |   |   |   |-- Output mesh (output.stl)
|   |   |-- `model`
|   |   |   |-- 'model.keras'
```
An important aspect to consider is the file storage size which will be occupied by the scan. The following calculations can be done to determine the number of files in each directory and how much storage those outputs will take. 

**Raw Pointcloud Files**

Saved to `select_dataset/datasets/scan_title/pointclouds/pointcloudXXXXXXX.pcd`

Number of files in the pointclouds directory can be calculated by $n=3\cdot cycle\\_s/pc\\_interval$. The total amount of data saved in raw data files is $d = n\cdot462.5kB$

**Combined Pointcloud File**

Because this file is dependent on the object scanned (smaller objects will have fewer points), its size cannot be exactly predicted, but typically, the file `combined_filtered.pcd`, which is saved in the `pointclouds` directory, will have a size of 500kB.

**Output Mesh**

The mesh, again depends on the size and complexity of the model, but is saved to the `pointclouds` directory with an expected size of 400kB. 

**Images**

The number of images, averaging around 180kB, is roughly calculated as $n=1.67\cdot3\cdot cycle\\_s$. This estimate is based on the frame rate of the drone's camera and the current implementation of the image exporter, which only saves every 9 frames sent. Images are saved to the `images` directory.

**Machine Learning Model**

This feature is still being fully implemented, but this section can be used for future reference.

When a user exports a model from the Model Manager page, a `model.keras` file will be saved in the `model` directory, which has a size of typically 1GB, but this size will scare linearly as more scans are added to a given database. 


