This page of the WIKI is to document the troubleshooting process. Either additional similar pages will be created from other team members using thier own format or the page will expand to cover all bug error issues. 

## This page will not cover solutions to bugs only the messy debugging process

I am still thinking of the format and procedure for maintaining this document. Below is an example issue:

Drone spins upon take-off 
Only does it when running code with pauses. when running old build it flys fine. I am currently taking a kinematics class that can help me understand the position analysis of the drone. I will look at the code and see if anything sticks out to me. It has been a while since I have dealt with this bug as I have been working in and on simulation. With new understanding of the issue I will look at how the drone is measuring degrees. I have a feeling we have it doing -180 instead of +180 degrees in some places. It will be at the same coordinate but will take a different path to get there. 

### Simulation

This is not the best as a deliverable as the client has little to no use for this environment but as the engineer doing testing it would benifit not having the extra variables that real life could have and also risk of damage to the drone. So far broken motors and the drone bricking has changed my direction of testing and what I have been able to accomplish the last few months.

Needed a deeper understanding of ros and gazebo simulation, I went through the ros tutorial until the tutorial stopped working. There is a tutorial for building a 2-wheel ground robot but the drone simulation has been very difficult to do. It would probably be much easier to take the simulated environment from ModalAI and modify it to fit our needs. I would like to keep the original Gazebo simulation and have a separate modified one. The environment that should be simulated is our test spaces and possible demo spaces if known. This is as simple as adding walls and blocks to represent furniture and obsticales. 

The preferred simulation for flight path is a drone of similar size to be able to fly its path in a SITL environment, this would allow development to happen without being connected to the drone but all sensor data would have to be simulated which Gazebo does have availible.

Current HITL simulation is great for not having the drone do live flight but requires the user to be physiclly connected to the drone. This adds barriers to development but can be worked around. (As a busy commuter student most of my availability is on the weekend but the DTC is closed, We have taken been able to do development at home but there are issues of other team members needing access or 3D printing something in off hours) 

### Drone flight path unpredictabile
The drone has had an issue where when it takes off it does its spin at takeoff bug but at some point in the flight it starts to drift (very fast to very slow) sometimes when this problem happens it will fly straight to the ceiling or wall. This is the cause of all the replacement parts. It is also the only forseeable saftey issue, but is also intermitent and unpredictable so it has been the hardest to diagnose. I have tried to work on smaller easier to fix bugs hoping that I will find the solution along the way. 
This is higher level diagnostics -   many systems are all connected and not one thing seems to be the issue, by fixing other smaller related issues we should be able to isolate this problem. If we can get it to a point where we do "x" the drone should do "y" this is better than we do "x" and the drone could do either "y1", "y2", "a1", "b1", etc.




##space to document suspected problems and list changes made. This document is to be an addition to the issues and comments stored on each commit. This is to place for thoughts, problems, figures, and equations. As the comments to each issue are added the user is likley in the middle of a debugging issue and in my experience I would like to just see if my update works rather than focus on a well documented comment. I would like a comment to be added to each commit but at the end of the day or work session document fully all thoughts on the issue. This will hopefully streamline the process of fixing problems.   