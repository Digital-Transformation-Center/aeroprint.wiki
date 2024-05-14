## Preflight Check
Before flying the ModalAI Starling, there are a few crucial checks that you should do to ensure the drone's necessary services are enabled and running.

### Checking Services
In the VOXL command line (See [ADB Shell](#adb-shell) and [SSH](#ssh)), enter the following command:
```bash
voxl-inspect-services
```

You should see an output like the following:
```yaml
voxl2:/$ voxl-inspect-services
Scanning services...

 Service Name             |  Enabled  |   Running   |  CPU Usage
-------------------------------------------------------------------
 docker-autorun           | Disabled  | Not Running |  
 modallink-relink         | Disabled  | Not Running |  
 voxl-camera-server       |  Enabled  |   Running   |    49.2%
 voxl-cpu-monitor         |  Enabled  |   Running   |     0.6%
 voxl-dfs-server          | Disabled  | Not Running |  
 voxl-feature-tracker     | Disabled  | Not Running |  
 voxl-flow-server         | Disabled  | Not Running |  
 voxl-imu-server          |  Enabled  |   Running   |     0.1%
 voxl-lepton-server       | Disabled  | Not Running |  
 voxl-mavcam-manager      |  Enabled  |   Running   |     0.0%
 voxl-mavlink-server      |  Enabled  |   Running   |     0.2%
 voxl-microdds-agent      |  Enabled  |   Running   |     0.0%
 voxl-modem               | Disabled  | Not Running |  
 voxl-neopixel-manager    | Disabled  | Not Running |  
 voxl-open-vins-server    | Disabled  | Not Running |  
 voxl-portal              |  Enabled  |   Running   |     0.1%
 voxl-px4-imu-server      | Disabled  | Not Running |  
 voxl-px4                 | Disabled  | Not Running |  
 voxl-qvio-server         | Disabled  | Not Running |  
 voxl-rangefinder-server  | Disabled  | Not Running |  
 voxl-remote-id           | Disabled  | Not Running |  
 voxl-softap              | Disabled  | Not Running |  
 voxl-static-ip           | Disabled  | Not Running |  
 voxl-streamer            |  Enabled  |   Running   |     0.1%
 voxl-tag-detector        | Disabled  | Not Running |  
 voxl-tflite-server       | Disabled  | Not Running |  
 voxl-time-sync           | Disabled  | Not Running |  
 voxl-uvc-server          | Disabled  | Not Running |  
 voxl-vision-hub          |  Enabled  |   Running   |     1.8%
 voxl-wait-for-fs         |  Enabled  |  Completed  |  

```

Some of these services may have been disabled for operations like simulation. Verify the following services are **Enabled** and **Runnng**:

// TODO

### Starling Network
Ensure the Starling and host computer are on the same network. The Starling's network connection mode can be inspected and changed while connected via [ADB](#adb-shell), using the following command:
```bash
voxl-wifi

```
Follow the prompts.

VOXL has two available Wi-Fi modes: 
- Station
    - VOXL connects to an existing Wi-Fi network.
- SoftAP
    - VOXL creates its own network, which you can connect to from other devices.

## Connecting to Starling
There are two ways to access the Starling's command line.
### 1) SSH
To use SSH to access the Starling, your computer and the starling must be on the same network. See [Starling Network](#starling-network). Then, in the host computer's command line, enter the command:
```bash
ssh root@m0054
```
Alternatively, if the host cannot be resolved, replace `m0054` with the IP address of Starling.
The root password for Starling is `oelinux123`

### ADB Shell
The Android Debug Bridge allows us to access VOXL2 over a serial connection. Connect a USB cable from the host computer to the USB-C port on the back of VOXL2.
>[!NOTE]
> There is a known issue with using ADB shell and VOXL with a USB-C to C cable. You may have to use a USB-A to C cable for this connection for it to function properly.

Then, in the host computer's Ubuntu command line, enter the command:
```bash
adb shell
```
>[!TIP]
> If the `adb` command is not recognized, you will have to install it via `sudo apt-get -y install android-tools-adb`.


