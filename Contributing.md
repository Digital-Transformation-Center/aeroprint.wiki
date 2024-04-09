# Contributing
If you wish to contribute to this repository, there are several guidelines that you must follow. This article will lay out all of the important details for editing code or contributing new code to the repository. 

## Connecting to The Repository
The easiest way to connect to this repository is to connect to git via ssh. If you do not know how to do so, follow [this guide](https://docs.github.com/en/authentication/connecting-to-github-with-ssh).

## Branches
In this repository, the `master` branch is protected, so users will not be able to commit directly to it. To do any work, you must first have an [issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/about-issues) detailing the task, bug, or work you are doing. Open the associated issue on GitHub.com/kuederleR/aeroprint, and navigate to the 'Development' section on the right side of the page. Here, you will be able to create a new branch for the issue, or find an existing branch. 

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
Files containing the python script for a ROS node will need to be placed in a particular directory to function properly with ROS commands. In the [project file tree](#project-file-tree), you will see files titled `YOUR_HOST_FILE.py` and `YOUR_STARLING_FILE.py`. These represent the location of where ROS source python files should be created in the `src/host/host` and `src/starling/starling` directories, respectively.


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


