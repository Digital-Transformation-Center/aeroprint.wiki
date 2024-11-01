This is the laptop, used for the AeroPrint project for development. This wiki page is for useful information related to the use of this laptop on this project.

## Wi-Fi Driver
Our version of this laptop shipped with a Wi-Fi card that does not have drivers built into the Ubuntu kernel. Because of this, the Wi-Fi drivers may need reinstalled when the Linux kernel is updated. To do so, follow the following instructions:
- Navigate to the rtl8852be folder in ubuntu.
  - If you do not have this folder under your user, you will have to clone it from GitHub with `git clone https://github.com/HRex39/rtl8852be.git`. You will need an ethernet connection to gain internet access for this.
- Run the following commands inside of this folder.
```bash
make clean
git pull # Optional
make
sudo make install
sudo modprobe -r 8852be 
sudo modprobe 8852be
```

aeroprint-net-2.4G router

The router provides a serial link connection. Meaning that it will connect to an already active network basiclly as a range extender but with its own network name. To have the router connect to a new network go to it's ip address 192.168.8.1 and under the Internet tab select the new network to connect to.
Network name: aeroprint-net-2.4G
Password: DTCg0Flyer5! 