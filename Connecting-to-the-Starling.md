## Starling Network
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

## SSH Connection (Wireless)
To use SSH to access the Starling, your computer and the starling must be on the same network. See [Starling Network](#starling-network). Then, in the host computer's command line, enter the command:
```bash
ssh root@m0054
```
Alternatively, if the host cannot be resolved, replace `m0054` with the IP address of Starling.
The root password for Starling is `oelinux123`

## ADB Shell Connection (Wired)
The Android Debug Bridge allows us to access VOXL2 over a serial connection. Connect a USB cable from the host computer to the USB-C port on the back of VOXL2.
>[!NOTE]
> There is a known issue with using ADB shell and VOXL with a USB-C to C cable. You may have to use a USB-A to C cable for this connection for it to function properly.

Then, in the host computer's Ubuntu command line, enter the command:
```bash
adb shell
```
>[!TIP]
> If the `adb` command is not recognized, you will have to install it via `sudo apt-get -y install android-tools-adb`.


