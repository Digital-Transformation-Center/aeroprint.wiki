The AeroPrint project requires the installation of a large number of packages. Many of these are operating-system-specific. Because of this, it is best to develop within an Ubuntu 20.04 container or virtual machine. For more information on this, see [Setting Up Ubuntu](#setting-up-ubuntu).

## Installing AeroPrint Tools
A script has been created to install all the necessary tools to get started on AeroPrint development. In aUbuntu 20.04 terminal, paste and execute the following script:
```bash
sudo apt install curl &&\
sudo curl -sSL https://github.com/kuederleR/aeroprint/raw/master/aeroprint_setup.bash | sh
```

## Prerequisites
- None!

This will:
- Install or update Git
- Clone the AeroPrint repository
- Install ROS 2 Foxy
- Install RosDep
- Source ROS Foxy in bash
- Source the AeroPrint environment in bash
- Install pip

Where this script is meant to install packages, it will skip install if the package is already installed (such as ROS, pip, etc.).

## Setting Up Ubuntu