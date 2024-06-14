1) Power on the designated AeroPrint router and wait for it to boot (about 1 minute).
2) Power on the Starling by connecting the battery.
3) Connect the host laptop to ```aeroprint-net-5G``` or the 2.4GHz network with a similar naming scheme. 
4) Place the Starling in position. The drone will fly circles around a fixed point. Assume this fixed point is the center of the object being scanned. Place the Starling with its front facing this point, and note the approximate distance from the center of Starling to the center of the object. 
5) Open Terminal.
6) Navigate to the `aeroprint` directory with the command 
``` bash
cd ~/aeroprint
```
7) Checkout the branch, `deployed-v1.0.0` with the command
```bash
git checkout deployed-v1.0.0
```
8) build the 