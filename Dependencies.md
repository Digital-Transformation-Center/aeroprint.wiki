# Dependencies
This project uses a variety of external dependencies. It is important to understand what all these repositories do and how and where to install them. Some files are built to simplify the installation of dependencies, so it is also imperative to understand which files control dependencies.

## General Install File
In the main directory, the ```aeroprint_setup.bash``` script automates the process of installing some general dependencies for this project. Dependencies installed by this file include: 
- git
  - git will be installed in case it is not already.
- Aeroprint Repository
  - If the script does not find the ```aeroprint``` directory in your ```home``` directory, it will clone the repository using git.
- ROS 2 Foxy
  - If the script does not find ROS 2 foxy properly installed on the system, it will install it using the installation instructions in the [ROS 2 Foxy docs](https://docs.ros.org/en/foxy/Installation/Ubuntu-Install-Debians.html).
- Pip
  - Pip will be an essential package for managing python packages.

## Package Dependencies
This project is broken down into packages. Each folder within the ```aeroprint/src/``` directory is a package. The ```package.xml``` file located in these packages will be used to identify dependencies within the package. When running ```colcon build```, common packages will be installed and sourced for use. See [Managing Dependencies With rosdep](https://docs.ros.org/en/foxy/Tutorials/Intermediate/Rosdep.html) for more information on how to add dependencies to packages. 

