If you wish to contribute to this repository, there are several guidelines that you must follow. This article will lay out all of the important details for editing code or contributing new code to the repository. 

## Prerequisites
- [AeroPrint Installation](https://github.com/kuederleR/aeroprint/wiki/Installation)

## Connecting to The Repository
The easiest way to connect to this repository is to connect to git via ssh. If you do not know how to do so, follow [this guide](https://docs.github.com/en/authentication/connecting-to-github-with-ssh).

## Branches
>[!WARNING]
> You should avoid working in the same branch as another person or working in the same branch on multiple computers. If you go to push into the same branch from multiple computers, you will create conflicts in GitHub.

In this repository, the `master` branch is protected, so users will not be able to commit directly to it. To do any work, you must first have an [issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/about-issues) detailing the task, bug, or work you are doing. You can create an issue if one does not exist for what you are working on. Open the associated issue on GitHub.com/kuederleR/aeroprint, and navigate to the 'Development' section on the right side of the page. Here, you will be able to create a new branch for the issue, or find an existing branch. 

On your computer where you wish to edit code, run `git fetch origin` inside of the repository directory to update git with the latest branches.

The standard name for a branch created from an issue is <issue number>-<issue name>. To checkout the branch related to your issue, type `git checkout <branch_num>`, replacing <branch_num> with the number for the issue you are working on. Then, press `tab` to automatically fill with the rest of the branch name, and press enter. You are now switched into the proper branch. 

## Saving Your Work
There are three git commands that you should commit to memory, because these can be used every time you want to save new modifications. 
### git add
Before updating files in the repository, you will have to tell git which files you want to 'stage'. Using `git add`, you can tell git exactly which files you worked on. This command takes arguments of folder or file paths. 

To use `git add` from within the project directory, there are a few ways you can do this:
1) `git add .`
- the `.` tells git to add the whole current directory. You should rarely use this because reduces precision for tracking commits.
2) `git add <file_path`
- the `<file_path>` tells git the path (relative or absolute) of the file or directory to add.
3) `git add <file_path_1> <file_path_2>`
- multiple paths can be given to git if there are multiple files or directories you wish to stage.

### git commit
After telling git which files you worked on, you can commit them to the local repository on your computer. a commit is a tracked update that describes the most recent changes. To use this command, run `git commit -m "<your_comment>"`. The `-m` tells git that the next thing is a message, so you can add a comment to your commit. Replace `<your_comment>` with a brief description of your changes. 

### git push
After committing your changes to your local repository, you will want to reflect those changes in the git repository origin. To do this run `git push`.

## Creating ROS Scripts
Much of the code written for this project will be done in the form of python ROS nodes. There are necessary steps to follow to get your scripts to run with ROS commands. 

### ROS Node File Directory
Files containing the python script for a ROS node will need to be placed in a particular directory to function properly with ROS commands. In the [project file tree](#project-file-tree), you will see files titled `YOUR_HOST_FILE.py` and `YOUR_STARLING_FILE.py`. These represent the location of where ROS source python files should be created in the `src/host/host` and `src/starling/starling` directories, respectively. Your package is not shown, it will still follow a similar pattern.


#### Project File Tree
```
aeroprint/
├── src
    ├── host
    │   ├── host
    │   │   ├── __init__.py
    │   │   └── YOUR_HOST_FILE.py 
    │   ├── launch
    │   │   └── host_launch.py
    |   ├── setup.py
    │   └── package.xml
    └── starling
        ├── launch
        │   └── starling_launch.py
        ├── package.xml
        ├── setup.py
        └── starling
            ├── __init__.py
            └── YOUR_STARLING_FILE.py

```
*This tree depicts some of the most important files within our project directory, omitting many other important files.*

### Adding Python Files to Packages
In the [project file tree](#project-file-tree), you will see files, `src/host/setup.py` and `src/starling/setup.py`, which tell colcon how to build the host and starling packages, respectively. Whenever you create a new source file, you will have to make modify the setup.py file corresponding to the package you are editing. 

To add your file as an executable to the package, add to the `console_scripts` array in the `entrypoints` section of the setup file. Follow the format shown below, with the following substitutions:
- Replace `<node_name>` with the name you want to give the executable.
- Replace `<package_name> with the name of the package (`host` or `starling`).
- Replace `<file_name>` with the name of your file, omitting the .py extension. 
- Replace `<function>` with the name of the function in the python file that should execute. 

![image](https://github.com/kuederleR/aeroprint/assets/85215865/9f0c7b61-d08f-41e7-8467-88188e016487)

Below is an example with three executables. The first one can be run with `ros2 run host test_node`, because it is given the executable name of `test_node`. Based on the format outlined above, it is in the `host` package, uses the script, `test_node.py`, and runs the function `main()`.

![image](https://github.com/kuederleR/aeroprint/assets/85215865/ecfd0bd3-5d8c-47e2-98e4-258ed298cca3)

### Adding Dependencies to Packages
Most of the scripts we write will have dependencies, whether its `rclpy` for ROS 2, `opencv` for image processing, or anything else. Because of this, is it essential that we have a way to ensure wherever we want to build our package, all of the necessary dependencies are installed. To do this, ROS has a package manager called rosdep, which can search the `package.xml` files for dependencies. 

The `package.xml` file should contain an exhaustive list of dependencies that are not preinstalled in Ubuntu. For example, if you python file has `import cv2`, you will have to add the dependency for the package that contains `cv2`. In this case, the package is the python package called `opencv`. You will have to figure out the proper key to use for your package. For most python packages, we will use `python3-package_name>`, where `<package_name>` is the name of the package. For opencv, it is `python3-opencv`. 

There are 3 steps to adding your dependency to the package.
1) Find the key for your package
2) Decide which dependency tag is appropriate
3) Add the dependency to the package.xml file

#### Finding The Key For a Dependency
ROS provides two files listing keys for dependencies
- [Python Keys](https://raw.githubusercontent.com/ros/rosdistro/master/rosdep/python.yaml)
  - Keys for python dependencies
- [Base Keys](https://raw.githubusercontent.com/ros/rosdistro/master/rosdep/base.yaml) 
  - Keys for all other dependencies

Search (Ctrl + F) the appropriate file for the name of your dependency. For `opencv`, I will search the python keys for 'opencv', and search for a section that specifies python3. Below is what I find: 
```yaml
python3-opencv:
  debian: [python3-opencv]
  fedora: [python3-opencv]
  gentoo: ['media-libs/opencv[python]']
  nixos: [python3Packages.opencv4]
  openembedded: [opencv@meta-oe]
  opensuse: [python3-opencv]
  rhel:
    '*': [python3-opencv]
    '7': null
    '8': null
  ubuntu: [python3-opencv]
```

These files list keys, specific to certain operating systems. Always select the key specific to Ubuntu. Here, we see this key is `python3-opencv`.

#### Deciding an Appropriate Dependency Tag
ROSDep provides several options top specify where the dependency is needed:
- For dependencies only used in testing the code (e.g. gtest), use `test_depend`.
- For dependencies only used in building the code, use `build_depend`.
- For dependencies needed by headers the code exports, use `build_export_depend`.
- For dependencies only used when running the code, use `exec_depend`.
- For mixed purposes, use `depend`, which covers build, export, and execution time dependencies.

Most python packages will be needed at execution, so we will primarily be using `exec_depend`.

#### Adding The Dependency to Package.xml
Open the `package.xml` file in the package that you are working on. Add to the list of dependencies, using the key and tag you previously chose. An example is shown below, where the opencv dependency is added on line 17, based on the previous steps.

![image](https://github.com/kuederleR/aeroprint/assets/85215865/370fe956-cd53-433b-893a-5387b75407c6)

