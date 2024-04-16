## Dev Container
### Prerequisites
- [Visual Studio Code](https://code.visualstudio.com/download) is installed
- [Docker Desktop](https://docs.docker.com/engine/install/) is installed and running


The easiest way to work on and test code for this project is through the use of a Visual Studio Code development Container. If you open this project in VS Code, it should automatically prompt you to `Reopen in Container`. 

![image](https://github.com/kuederleR/aeroprint/assets/85215865/61203fbf-ef3f-4345-8ec7-cf47a06e172b)

If you do not have the VS Code Dev Containers extension installed, you may first be prompted to install it, which you should. 

Reopening this project in the Dev Container will run a Docker container that has many necessary features preinstalled, such as:
- Ubuntu 20.04
- ROS 2 Foxy
- Python 3
- RosDep
- Colcon build tools

When you reopen the project in the container, you can build packages using [normal build procedure](https://github.com/kuederleR/aeroprint/wiki/Running-ROS-Packages#build-the-package), but with the latest version of the container, you will need to use `sudo` for package building: `sudo colcon build`.
