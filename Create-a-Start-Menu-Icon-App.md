## Prerequisites
* Make sure the you are running a branch of aeroprint that includes aeroprint.bash

***

## Install Gnome
```bash
sudo apt-get install --no-install-recommends gnome-panel
```

***

## Paste the App Details
```bash
[Desktop Entry]
Type=Application
Terminal=true
Name=aeroprint
Icon=/home/user/aeroprint/src/host/images/splash.png
Exec=/home/user/aeroprint/aeroprint.bash'
```

***

## Create the Desktop Shortcut
1. Find the file path in Computer/usr/share/applications.
2. Copy and paste aeroprint.desktop in the Desktop folder
3. Right click on the desktop application and select "Allow Launching"