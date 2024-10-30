Properly formatted live flight documentation -Still need to finish 

ie: transfer from text document, format, remove unwanted material, make sure it is easy to read and edit for others 

# Documentation of flight path errors

Created July 23 2024

All modifications in this document are based off of circular flight path from May 03 2024. Original out of the box flight path is a figure 8 pattern which has been modified. To see mathematical outputs that control the flight path in the current release follow this link in the wiki to Systems Inputs and Outputs.

https://github.com/Digital-Transformation-Center/aeroprint/wiki/System-Inputs-and-Outputs-(v1.0.1)#outputs

### All modifications in this document are based off of circular flight path from May 03 2024 

Approx. setup time (From pulling supplies out of box -> Test flight) - 4+ minutes

Approx. repeat test flight (re-enter commands to terminal -> Test flight) - 3+ minutes

Approx. Documentation (document as much as possible) - 2-10 minutes

 # Order of notes (Description of each type of test flight)
				
			
 ## Bug issues
* **Issue being dealt with:**      [Short description of issues]
* **Flight inputs:**      [Inputs to GUI]
* **Description of intended path:**      [Flight path description]
* **Description of error:**       [Restate issues with more detail]
* **Modifications made or cause of error:**       [What was changed from last flight to cause error if known]
* **Remedy to fix issue:**     [Correction of code/startup/controller/environment from above error]
* **Did the problem repeat?:**      [Did the problem Repeat? (Yes/No) if yes add description]
* **New bugs?:**      [Were there any new bugs introduced on the test flight (Yes/No) If yes add description and make new issue]
* **Additional notes:**      [Space for additional notation]


 ## Upgrades
* **Upgrade desired:**				[Short description of improvements]
* **Flight inputs:**					[Inputs to GUI]
* **Description of intended path:**	[Flight path description]
* **Description of upgrade:**		[Restate improvements with more detail]
* **Modifications made:** 		[What was changed from last flight]
* **Did the upgrade work?:**		[Did the upgrade work as intended? (Yes/No) if No add description]
* **New bugs?:**		[Were there any new bugs introduced on the test flight (Yes/No) If yes add description and make new issue]
* **Additional notes:**	[Space for additional notation]


## Upgrade/Bug issues
* **Upgrade/Issue being dealt with:**			[Short description of issues]
* **Flight inputs:**					[Inputs to GUI]
* **Description of intended path:**			[Flight path description]
* **Description of error:**				[Restate issues with more detail]
* **Modifications made or cause of error:**		[What was changed from last flight to cause error if known]
* **Remedy to fix issue:**				[Correction of code/startup/controller/environment from above error]
* **Did the problem repeat?:**			[Did the problem Repeat? (Yes/No) if yes add description]
* **Did the change work?:**				[Did intended change work (Yes/No) if No add description]
* **New bugs?:**			[Were there any new bugs introduced on the test flight (Yes/No) If yes add description and make new issue]
* **Additional notes:**				[Space for additional notation]



## Repeatability
* **Description of intended path:**			[Flight path description]
* **Flight inputs:**					[Inputs to GUI]
* **Repeat the last run?:**				[Did it repeat the last run? (Yes/No) if No add description]
* **New bugs?:**			[Were there any new bugs introduced on the test flight (Yes/No) If yes add description and make new issue]
* **Additional notes:**				[Space for additional notation]


### Current issue
Error message about nodes. (None issue - WARN does not stop from running)

[custom-pc-pub-2] [WARN] [1722983592.276162776] [rcl.logging_rosout]: Publisher already registered for provided node name. 

If this is due to multiple nodes with the same name then all logs for that logger name will go out over the existing publisher. As soon as any node with that name is destructed it will unregister the publisher, preventing any further logs for that name from being published on the ros topic.





### Current known bugs
* Spins on take off
* Unpredictable flight path
* Controller/flight path combo issue (Drone shakes mid air)
* Arms but no flight
* Does not arm
* Double variables in flight path code (shakes mid-air)



### Possible new bugs: Very intermittent
* Spins on take off Drone / shakes mid-air on take off 
* Shakes mid-air but is able to complete flight path - does not shake as bad as double variable issue.






### Flight path improvement goals
* Flight speed
* Pauses in flight path
* Change radius during pauses
* Point cloud distance





# Crashes/Repairs
			
### July 22 2024
> * **Crash description:**		Multiple hard landings probably was the cause 
> * **Problem:**   			Time of flight sensor came unplugged. Would not fly path 
> * **Suggested fix:**			Re-attach disconnected part 
> * **Actual fix:**	Re-attached part but noticed we do not have a repair kit. Needed to be very careful with ribbon cables. cables start at 0 
> * **Did it work:**			Yes 
> * **Notes:**		Need to find out about getting a repair kit. ex: long thin needle nose pliers, allen wrench, screwdrivers, pick set,  			
			
### July 24 2024

> * **Crash description:**		Dropped controller on hard floor
> * **Problem:**  			Left joystick does not center up/down
> * **Suggested fix:**			Replace joystick
> * **Actual fix:**			N/A
> * **Did it work:**			N/A
> * **Notes:** 	 Part is only available from Chinese sellers. Ebay 0~ Ali .50~ Not many suppliers. Will take about 2-4 weeks shipping

### July 24 2024
> * **Crash description:** Hard fall from 9-10 feet. Unpredictable flight path issue - flew straight up to rafters in the ceiling used kill switch to shut off.
> * **Problem:**    The left side legs of the drone broke off. Clean shear break on both legs at the place were the screw mount changes to the leg. 
> * **Suggested fix:**			Re-print new legs on 3D-printer using files from ModalAI (need to locate the files)
> * **Actual fix:**	Super glued the legs back. Repair did not seem strong enough. Went to hardware store got 2-part JB-Weld and finished repair. wrapped in black tape as well 
> * **Did it work:**			Yes currently. Will need to locate files for 3D-printer
> * **Notes:** 			Temporary repair but is holding up fine for now.


### July 26 2024

> * **Crash description:** Upon start-up preparing to Demo it spun 180 degrees on take-off (known bug but usually flys the correct path) and went into the wall
> * **Problem:**    			Top plastic arch that hold gps  
> * **Suggested fix:**			Re-print new Arch on 3D-printer using files from modalAI (need to locate the files)
> * **Actual fix:**			Superglued the arch back. 
> * **Did it work:**			Yes - But installed arch backwards (documented) 
> * **Notes:** 			Temporary repair but is holding up fine for now.


### July 26 2024

> * **Crash description:**		Experimenting with flight path durability. Drone flew into object and then flew in undetermined path
> * **Problem:**    			Object got in the way of the flight path and caused a light crash. Time of flight sensor came unplugged
> * **Suggested fix:**			Plug sensor back in
> * **Actual fix:**			Plugged sensor back in
> * **Did it work:**			Yes
> * **Notes:** 	When the sensor came unplugged it was no able to find its path and flew unpredictably. During flight the drone itself is durable to strong wind and pushes to the frame


### August 14 2024
> * **Crash description:**		Drone started to wander on takeoff and had a hard landing. super-glued drone leg broke off again
> * **Problem:**    			New bugs introduced trying to clean up code
> * **Suggested fix:**			2 part epoxy instead of superglue
> * **Actual fix:**			Took drone home to do repair and let epoxy sit overnight
> * **Did it work:**			Yes
> * **Notes:** 			Will need to print out new drone legs when possible. 


### August 21 2024

> * **Crash description:**		Uncontrolled flight. crashed into rafters. would not stop. had to stop with foot
> * **Problem:**    			Unsure. tried to update code
> * **Suggested fix:**			replace motor and propellers
> * **Actual fix:**			-
> * **Did it work:**			-
> * **Notes:**			

# Start of Documentation

## July 23 2024
### 1. Bug issue
> * **Issue being dealt with:**			Try and fly one circle	
> * **Flight inputs:**					null radius=0.6 height=0.4 min_height=0.1 printer=no
> * **Description of intended path:**			Original circular path - 1 circle
> * **Description of error:**				kept increasing altitude. did not attempt flight path. 
> * **Modifications made or cause of error:**		one circle flight path. ready button may have been pressed twice
> * **Remedy to fix issue:**				will try again but only hit ready once
> * **Did the problem repeat?:**			No
> * **New bugs?:**					Yes - combo input issue
> * **Additional notes:**				N/A


### 2. Bug issue
> * **Issue being dealt with:**				combo input issue / try and fly one circle	
> * **Flight inputs:**					null radius=0.6 height=0.4 min_height=0.1 printer=no
> * **Description of intended path:**			Original circular path - 1 circle
> * **Description of error:**				Flew more than one circle
> * **Modifications made or cause of error:**		Possible error in code
> * **Remedy to fix issue:**				Will try 2 circles
> * **Did the problem repeat?:**			Yes - Flew 3 circles
> * **New bugs?:**					No
> * **Additional notes:**				N/A


### 3. Bug issue
> * **Issue being dealt with:**				Did not fly correct amount circles	
> * **Flight inputs:**					null radius=0.6 height=0.4 min_height=0.1 printer=no
> * **Description of intended path:**			Original circular path - 2 circles
> * **Description of error:**				Flew 3 circle path instead of 2 as programmed
> * **Modifications made or cause of error:**		Unknown
> * **Remedy to fix issue:**				complete restart of drone
> * **Did the problem repeat?:**			N/A - No flight / Did not arm
> * **New bugs?:**					Yes - Did not arm
> * **Additional notes:**				N/A

### 4. Bug issue
> * **Issue being dealt with:**				Did not arm / Did not fly correct amount of circles	
> * **Flight inputs:**					null radius=0.6 height=0.4 min_height=0.1 printer=no
> * **Description of intended path:**			Original circular path - 2 circles
> * **Description of error:**				Needed to press ready button multiple times 
> * **Modifications made or cause of error:**		Full restart and did a git pull, colcon build
> * **Remedy to fix issue:**				Full restart
> * **Did the problem repeat?:**			No
> * **New bugs?:**					Yes - Pressed ready button multiple times but would not arm unless it was pressed multiple times / kill switch did not work:
> * **Additional notes:**				N/A

### 5. Bug issue
> * **Issue being dealt with:**				Needed to press ready button multiple times / killswitch did not work	
> * **Flight inputs:**					null radius=0.6 height=0.4 min_height=0.1 printer=no
> * **Description of intended path:**			Original circular path - 2 circles
> * **Description of error:**				When pressing ready the drone did not arm and after it was pressed multiple times it flew intended path but killswitch did not work upon landing
> * **Modifications made or cause of error:**		Unknown
> * **Remedy to fix issue:**				Full restart
> * **Did the problem repeat?:**			No
> * **New bugs?:**					Yes - Pressed ready button multiple times but would not arm unless it was pressed multiple times / kill switch did not work
> * **Additional notes:**				N/A

### 6. Bug issue
> * **Issue being dealt with:**				Need to press ready button multiple times
> * **Flight inputs:**					null radius=0.6 height=0.4 min_height=0.1 printer=no
> * **Description of intended path:**			Original circular path - 2 circles
> * **Description of error:**				Pressed ready button multiple times but would not arm unless it was pressed multiple times / **kill switch did not work:**
> * **Modifications made or cause of error:**		Unknown
> * **Remedy to fix issue:**				Full restart
> * **Did the problem repeat?:**			Yes - pressed arm twice and had combo path problem. Kill switch worked	Note: I belive issue was caused by the combo path issue 
> * **New bugs?:**					No	
> * **Additional notes:**				N/A		

### 7. Bug issue
> * **Issue being dealt with:**				Combo flight path issue
> * **Flight inputs:**					null radius=0.6 height=0.4 min_height=0.1 printer=no
> * **Description of intended path:**			Original circular path - 2 circles
> * **Description of error:**				Drone flew 1/2 circle and started to shake needed to press ready button twice
> * **Modifications made or cause of error:**		Unknown
> * **Remedy to fix issue:**				full restart / re-read documentation on controller settings / re-read git wiki on git pull/fetch 	
> * **Note:** Was not using git fetch command correctly / 	ModalAI https://www.youtube.com/watch?v=Cpbbye3Z6co says toggle pushed down is manual flight mode, middle is position flight mode, full up is figure 8
> * **Did the problem repeat?:**			No
> * **New bugs?:**					Yes - Flew 3 circle path when last flight was 2
> * **Additional notes:**				N/A

### 8. Bug issue
> * **Issue being dealt with:**				Number of attempted circles
> * **Flight inputs:**					null radius=0.6 height=0.4 min_height=0.1 printer=no
> * **Description of intended path:**			Original circular path - 4 circles
> * **Description of error:**				Was not flying the correct number of circles which has been an intermitent issue
> * **Modifications made or cause of error:**		Changed number of circles from 2 -> 4 / was typing git commands in the wrong order. 
> * **Remedy to fix issue:**				typed all commands in the correct order
> * **Did the problem repeat?:**			No
> * **New bugs?:**					Yes - Shook while spinning similar to combo issue but flew a perfect path besides that. Will retry exactly to see if it is predictable
> * **Additional notes:**				N/A

### 9. Bug issue
> * **Issue being dealt with:**				Retrying the same exact flight path as previous run to see if new bug is predictable
> * **Flight inputs:**					N/A
> * **Description of intended path:**			Original circular path - 4 circles
> * **Description of error:**				Retrying flight path to see if drone repeats the same issue
> * **Modifications made or cause of error:**		Nothing
> * **Remedy to fix issue:**				N/A
> * **Did the problem repeat?:**			N/A
> * **New bugs?:**					N/A - Drone battery died. 4 circles is a long flight path. Retry this step again.
> * **Additional notes:**				N/A



# July 24 2024
### 10. Bug issue
> * **Issue being dealt with**				Retrying the same exact flight path as previous run to see if new bug is predictable
> * **Flight inputs**					null radius=0.6 height=0.4 min_height=0.1 printer=no
> * **Description of intended path**			Original circular path - 4 circles
> * **Description of error**				Retrying flight path to see if drone repeats the same issue
> * **Modifications made or cause of error**		Nothing
> * **Remedy to fix issue**				N/A
> * **Did the problem repeat?**			No
> * **New bugs?**					No
> * **Additional notes**				N/A


### 11. Bug issue
> * **Issue being dealt with**				Changing flight path to 2 circles and increase rate
> * **Flight inputs**					null radius=0.6 height=0.4 min_height=0.1 printer=no
> * **Description of intended path**			Original circular path - 2 circles
> * **Description of error**				Want to lowered the number of circles to 2 to save battery also I want to change the speed
> * **Modifications made or cause of error**		Changed number of circles from 4 -> 2 
> * **Remedy to fix issue**				Just retrying everything with new stuff added
> * **Did the problem repeat?**			No
> * **New bugs?**					Yes - Unpredictable flight path - shot up in the air and when attempting to land it hit the ground twice hard. 2 legs are broken from previous test. 								Legs need repaired or replaced. Will go to  hardware store and get 2 part epoxy for nylon. Also need to email modal AI about replacements 
> * **Additional notes**				N/A

	--------------------------------------------------------------------------------------------------------------------------------------------------------		July 25 2024
12.
			---Bug issue---
> * **Issue being dealt with**				Flight repeatability
> * **Flight inputs**					null radius=0.6 height=0.4 min_height=0.1 printer=no
> * **Description of intended path**			Original circular path - 2 circles / rate changed
> * **Description of error**				Flight path keeps having issues
> * **Modifications made or cause of error**		Original circular path - 2 circles / faster speed
> * **Remedy to fix issue**				Repeat of last failed flight that broke the legs
> * **Did the problem repeat?**			No
> * **New bugs?**					Yes - flew 3 circle path
> * **Additional notes**				N/A



			--------Practice for demo / No changes, just running same code over and over-------- 
13.
			---Bug issue---
> * **Issue being dealt with**				Fly around a person safely
> * **Flight inputs**					null radius=1.1 height=1.6 min_height=0.1 printer=no
> * **Description of intended path**			Flies original 3 circle path around a person safely
> * **Description of error**				Make sure the drone can fly around someone with out hitting them or a wall
> * **Modifications made or cause of error**		Changed branch to deployed.v1.0.0
> * **Remedy to fix issue**				1.6 meters is high enough to scan a 6 foot tall person
> * **Did the problem repeat?**			No
> * **New bugs?**					No - does 180 degree spiral upon takeoff flys good path besides that
> * **Additional notes**				N/A


	--------------------------------------------------------------------------------------------------------------------------------------------------------		July 26 2024
				-------Demo day------

	Could not get to fly during demo. The rest of the demonstration went fine. We were able to show off new features and orginaztion 

	Crashed drone on test flight right before demo. The top section of plastic arch snapped in half after losing control.
	
	-----Demo no flight issue----- 
	Problem for flight during demo could be a network issue. The area we demonstrating had never been tested before. (Drone battery died the night before demo so we did not test)
		During demo failure we quickly moved the drone to another room without unplugging the router and was able to arm and take-off. Tried to demo a second time before the rest of the team finished presenting but was unable to fly in demo space. 
		
		-----repair-----	
	Superglued to plastic arch - repair seems to be good enough 
	

	-----------------------------------------------------------------------------------------------------------------------------------------------		July 29 2024 - August 02 2024
	
	No arm issue continued - faulty re-installation of plastic top arch. Installed backward and plugged into wrong terminal. Caused no arm with GUI or controller but everything seemed fine in VOXL
	re-installed plastic top arch correctly and preformed test flight everything seemed fine no issue to report
					
	
	
	
	
	--------------------------------------------------------------------------------------------------------------------------------------------------------		August 06 2024
14.
			---Bug issue---
> * **Issue being dealt with**				flight repeatability after faulty repair
> * **Flight inputs**					null radius=0.5 height=0.3 min_height=0.0 printer=no
> * **Description of intended path**			Original circular path - 2 circles
> * **Description of error**				Repeat a clean test flight after faulty repair.
> * **Modifications made or cause of error**		After installing the top plastic arch that holds most of the recivers backwards there was a no arm issue in voxl and the controller. That has been fixed
> * **Remedy to fix issue**				Hardware installed incorrectly. re-installed correctly
> * **Did the problem repeat?**			No
> * **New bugs?**				No
> * **Additional notes**				N/A

15.
			---Bug issue---
> * **Issue being dealt with**				flight repeatability test
> * **Flight inputs**					null radius=0.5 height=0.3 min_height=0.0 printer=no
> * **Description of intended path**			Original circular path - 2 circles
> * **Description of error**				Repeat a clean test flight.
> * **Modifications made or cause of error**		N/A
> * **Remedy to fix issue**				Hardware installed incorrectly. re-installed correctly
> * **Did the problem repeat?**			No
> * **New bugs?**					Yes - drone was shaking mid-air but not like usual. It was able to complete the flight path correctly
> * **Additional notes**				N/A

16.
			---Upgrade---
> * **Upgrade desired**				Changed cycles_s from 20->10
> * **Flight inputs**					null radius=0.5 height=0.3 min_height=0.0 printer=no
> * **Description of intended path**			Original circular path - 2 circles (faster or slower)
> * **Description of upgrade**				working on the cycles_s variable to see if raising or lowering it will make the drone fly noticeably faster or slower
> * **Modifications made** 				cycles_s changed from 20 -> 10 
> * **Did the upgrade work?**				No - possible code push pull issue
> * **New bugs?**					Yes - drone shaking midair like last test flight.
> * **Additional notes**				N/A
			



17.
			---Upgrade/Bug issue---
> * **Upgrade/Issue being dealt with**			Wanted to change cycle_s variable to make drone fly faster
> * **Flight inputs**					null radius=0.5 height=0.3 min_height=0.0 printer=no
> * **Description of intended path**			Original circular path - 2 circles. faster than normal
> * **Description of error**				Changed cycle_s variable to make drone fly faster. migh have had a git issue on the last run
> * **Modifications made or cause of error**		Nothing
> * **Remedy to fix issue**				Did all the git commands again
> * **Did the problem repeat?**			No
> * **Did change work?**				Yes
> * **New bugs?**					No
> * **Additional notes**				Flew intended path at desired speed. Next step is to introduce stops in the fligh path


18.
			---Repeatability---
> * **Description of intended path**			Original circular path - 2 circles. faster than normal
> * **Flight inputs**					null radius=0.5 height=0.3 min_height=0.0 printer=no
> * **Repeat the last run?**				Yes
> * **New bugs?**					No
> * **Additional notes**				N/A


19.
			---Upgrade---
> * **Upgrade desired**				First new attempt at making the drone pause mid-flight
> * **Flight inputs**					null radius=0.5 height=0.3 min_height=0.0 printer=no
> * **Description of intended path**			Original circular path - 2 circles. faster than normal with 5 second pauses every 45 degrees
> * **Description of upgrade**				Using Chatgpt to assist - have the drone make multiple pauses midflight
> * **Modifications made** 				method for stop intervals
> * **Did the upgrade work?**				Yes
> * **New bugs?**					Yes - Strange behavior during take off and landing. seemed to slightly loose control then it did correct path. Will look over code for corrections
> * **Additional notes**				This code has been ready to go for a while but we kept having bug issues that made it not repeat


20.
			---Repeatability---
> * **Description of intended path**			Original circular path - 2 circles. faster than normal with pauses
> * **Flight inputs**					null radius=0.5 height=0.3 min_height=0.0 printer=no
> * **Repeat the last run?**				No - Armed but did not take off
> * **New bugs?**					Yes - armed but did not take off
> * **Additional notes**				One project member mentioned finding a variable that does something twice. Will try and do a full drone restart to see if the problem happens again. It appears to 							show as warning in voxl after entering ros2 launch starling starling_launch.py



21.
			---Repeatability---
> * **Description of intended path**			Original circular path - 2 circles. faster than normal with pauses
> * **Flight inputs**					null radius=0.5 height=0.3 min_height=0.0 printer=no
> * **Repeat the last run?**				No - Armed but did not attempt flight. Same as last test flight
> * **New bugs?**					Hit ready button twice. unpredictable flight path
> * **Additional notes**				Will look over new code and not be lazy and insert only the additional lines added.



22.
			---Repeatability---
> * **Description of intended path**			Original circular path - 2 circles. faster than normal with pauses
> * **Flight inputs**					null radius=0.5 height=0.3 min_height=0.0 printer=no
> * **Repeat the last run?**				No - Armed but did not attempt flight. Same as last test flight
> * **New bugs?**					Hit ready button twice. unpredictable flight path
> * **Additional notes**				Will revert back to last good code. run that. then re-run this code



23.
			---Repeatability---
> * **Description of intended path**			Original circular path - 2 circles. faster than normal --expected to run fine
> * **Flight inputs**					null radius=0.5 height=0.3 min_height=0.0 printer=no
> * **Repeat the last run?**				Yes - repeated last good fast run
> * **New bugs?**					No
> * **Additional notes**				reverting back to quick 2 circle path. Will also copy the warnings from voxl --as expected ran fine



24.
			---Repeatability---
> * **Description of intended path**			Original circular path - 2 circles. faster than normal with pauses --expected to run fine
> * **Flight inputs**					null radius=0.5 height=0.3 min_height=0.0 printer=no
> * **Repeat the last run?**				No - Armed but did not attempt flight. 
> * **New bugs?**					Did not fly
> * **Additional notes**				error somewhere in new code. will do as suggested above and look over it and make changes correctly


			---Left for day with broken code---
			---Change back for working flight---
--------------------------------------------------------------------------------------------------------------------------------------------------------		August 07 2024
			
					
25.
			---Repeatability---
> * **Description of intended path**			Original circular path - 2 circles. faster than normal
> * **Flight inputs**					null radius=0.4 height=0.3 min_height=0.0 printer=no
> * **Repeat the last run?**				Yes - ran as expected from previous build
> * **New bugs?**					No
> * **Additional notes**				N/A
				

26.
			---Upgrade---
> * **Upgrade desired**				Flight path with pauses - did not just copy large sections of code
> * **Flight inputs**					null radius=0.4 height=0.3 min_height=0.0 printer=no
> * **Description of intended path**			Original circular path - 2 circles. faster than normal with pauses
> * **Description of upgrade**				Changed init_circle method to include number of pauses per circle and the duration of those pauses
> * **Modifications made** 				Changed init_circle method with help from chatgpt
> * **Did the upgrade work?**				Yes
> * **New bugs?**					Yes - when it takes off it is the center of the circle
> * **Additional notes**				Upon takeoff the drone moves to whatever the radius is set as and flys a circle around its takeoff point - not what we want

27.
			---Repeatability---
> * **Description of intended path**			Flight path with pauses
> * **Flight inputs**					null radius=0.4 height=0.3 min_height=0.0 printer=no
> * **Repeat the last run?**				Yes
> * **New bugs?**					No - it repeated the same bug as before
> * **Additional notes**				N/A


28.
			---Repeatability---
> * **Description of intended path**			Flight path with pauses
> * **Flight inputs**					null radius=0.7 height=1.0 min_height=0.0 printer=no
> * **Repeat the last run?**				No - had dual possible dual signal issue
> * **New bugs?**					Yes - dual input issue
> * **Additional notes**				N/A


29.
			---Repeatability---
> * **Description of intended path**			Flight path with pauses
> * **Flight inputs**					null radius=0.7 height=1.0 min_height=0.0 printer=no
> * **Repeat the last run?**				No - did not arm
> * **New bugs?**					After the last test flight the drone has failed to arm
> * **Additional notes**				N/A

--------------------------------------------------------------------------------------------------------------------------------------------------------		August 08 2024

30.
			---Repeatability---
> * **Description of intended path**			Flight path with pauses
> * **Flight inputs**					null radius=0.5 height=0.3 min_height=0.0 printer=no
> * **Repeat the last run?**				Yes 
> * **New bugs?**					No
> * **Additional notes**				Many repeated test runs were done today but not documented fully just wanted to make sure new flight path is repeatable and safe to scan a person


31.
			---Repeatability---
> * **Description of intended path**			Flight path with pauses
> * **Flight inputs**					null radius=0.5 height=0.3 min_height=0.0 printer=no
> * **Repeat the last run?**				Yes 
> * **New bugs?**					No
> * **Additional notes**				Experimented with pushing the drone - Can handle pushes mid-flight but I the prop is touched it will crash


32.
			---Repeatability---
> * **Description of intended path			Flight path with pauses
> * **Flight inputs					null radius=1.2 height=1.0 min_height=0.0 printer=no
> * **Repeat the last run?				Yes 
> * **New bugs?					No
> * **Additional notes				Experimented with wind - Used 2-20" box fans on high facing the drone. The drone wobbled mid-flight but stayed on path.


33.
			---Upgrade---
> * **Upgrade desired**				Changed number of circles from 2 -> 4
> * **Flight inputs**					null radius=1.2 height=1.0 min_height=0.0 printer=no
> * **Description of intended path**			Flies 4 circles instead of 2 for scanning a person
> * **Description of upgrade**				Increased number of circles for scanning a tall object like a person.
> * **Modifications made** 				Changed num_circles variable from 2 -> 4
> * **Did the upgrade work?**				Yes
> * **New bugs?**					No - Just the same bug that was introduced with the paused flight update
> * **Additional notes**				4 circles takes up a lot of battery - for testing keep circles at 2 for battery life

34.
			---Repeatability---
> * **Description of intended path**			Flight path with pauses
> * **Flight inputs**					null radius=1.6 height=1.0 min_height=0.0 printer=no
> * **Repeat the last run?**				Yes 
> * **New bugs?**					No
> * **Additional notes**				This seems repeatable enough to fly around someone except the bug where radius=0 then it fly's out to user set radius at takeoff and landing


35.
			---Upgrade---
> * **Upgrade desired**				Changed number of circles from 4 -> 2
> * **Flight inputs**					null radius=0.4 height=0.3 min_height=0.0 printer=no
> * **Description of intended path**			Flies 2 circles instead of 4 to save battery life
> * **Description of upgrade**				Decreased number of circles to save on battery after good 4 circle tests.
> * **Modifications made** 				Changed num_circles variable from 4 -> 2
> * **Did the upgrade work?**				No - Ran code for 4 circles. Probably need to do colcon build for each update
> * **New bugs?**					No
> * **Additional notes**				For testing keep circles at 2 for battery life



36.
			---Repeatability---
> * **Description of intended path**			2 circle flight path with pauses
> * **Flight inputs**					null radius=0.4 height=0.3 min_height=0.0 printer=no
> * **Repeat the last run?**				Yes - it flew 2 circles
> * **New bugs?**					Yes - second circle had dual input issue and aborted flight
> * **Additional notes**				N/A


37.
			---Repeatability---
> * **Description of intended path**			2 circle flight path with pauses
> * **Flight inputs**					null radius=0.4 height=0.3 min_height=0.0 printer=no
> * **Repeat the last run?**				Yes - it flew 2 circles
> * **New bugs?**					No
> * **Additional notes**				There may be some issue with how the code is getting updated to the drone. most updates the drone has some error and then it gets fixed during 							repeatability tests. This may be from not doing a colcon build or a full drone restart. 


38.
			---Bug issue---
> * **Issue being dealt with**				modified code to remove extra variables and altitude adjustments
> * **Flight inputs**					null radius=0.4 height=0.3 min_height=0.0 printer=no
> * **Description of intended path**			2 circle flight path with pauses
> * **Description of error**				found issues with the code and just want to clean it up
> * **Modifications made or cause of error**		None - these are old issues that are finally being dealt with
> * **Remedy to fix issue**				Changed preset radius, min_height , max_height to 0. Also removed extra additions to min/max altitudes
> * **Did the problem repeat?**			N/A - Drone battery died
> * **New bugs?**					N/A - Drone battery died
> * **Additional notes**				Need to request second battery


--------------------------------------------------------------------------------------------------------------------------------------------------------		August 14 2024

39.
			---Bug issue---
> * **Issue being dealt with**				modified code to remove extra variables and altitude adjustments
> * **Flight inputs**					null radius=0.4 height=0.3 min_height=0.0 printer=no
> * **Description of intended path**			2 circle flight path with pauses
> * **Description of error**				found issues with the code and just want to clean it up
> * **Modifications made or cause of error**		None - these are old issues that are finally being dealt with
> * **Remedy to fix issue**				Changed preset radius, min_height , max_height to 0. Also removed extra additions to min/max altitudes
> * **Did the problem repeat?**			No
> * **New bugs?**					Yes - second circle was to close to the ground and was touching
> * **Additional notes**				First test flight after being off almost a week


40.
			---Repeatability---
> * **Description of intended path**			2 circle flight path with pauses
> * **Flight inputs**					null radius=0.4 height=0.3 min_height=0.0 printer=no
> * **Repeat the last run?**				Yes
> * **New bugs?**					Yes - very similar to last flight. I will change the min height variable back to what it was
> * **Additional notes**				Cleaning up code 


41.
			---Bug issue---
> * **Issue being dealt with**				Drone flies to close to the ground on the last circle
> * **Flight inputs**					null radius=0.4 height=0.3 min_height=0.0 printer=no
> * **Description of intended path**			2 circle flight path with pauses
> * **Description of error**				After trying to clean up some code the drone flies to close to the ground
> * **Modifications made or cause of error**		multiple variables - 
> * **Remedy to fix issue**				unknown
> * **Did the problem repeat?**			Yes
> * **New bugs?**					Yes - Flies to close to the ground on last circle. when taking off it wanders but goes to correct flight path mostly
> * **Additional notes**				There were multiple test flights done on this issue. I thought it was user error at first so I did not document. I will make sure with future updates to 								save the good builds before making > * **Additional changes**
--------------------------------------------------------------------------------------------------------------------------------------------------------		August 15 2024

				Only dealt with minor bugs and issues. new code does not allow drone to arm. trying to figure this out. will need to make sure correct services are on and off
				code does not seem to be being pushed to the drone correctly. I made a mistake inside px4 and added my email. - I was out of town for about a week and messed up
				
				
-------------------------------------------------------------------------------------------------------------------------------------------------		August 16 2024				

				Continuation of no arm bug. Seems to be intermittent. I switched branches to deployed-v1.0.0 as a known good branch. ran through the whole start up process including 					colcon build in both px4 and in the directory. Then switched back to my main branch. Then did a code update to change flight speed and drone received it. This problem 					seems to come and go somehow. Earlier when I was learning how to run the drone by myself I would do a colcon build but it seemed to be redundant. I am not sure what 					changed. This could be the same issue we had during the demo on 07/26/2024
				
				I reverted the code back to the original since I was unsure where the problem was. I will now re-introduce my updates to the flight path with pauses. 
				For the future I will try and only update one thing at a time even it makes the initial process slower. Introducing new bugs and errors takes much time and 					frustration. Also Known good code will be saved more often so I do not have to revert back to the original circle path every time an issue like this occurs.
				
				
				Once back to the flight path with pauses it flies fine. Unsure of what the issue was. 


42.
			---Repeatability---
> * **Description of intended path**			3 circle flight path with pauses
> * **Flight inputs**					null radius=0.4 height=0.5 min_height=0.2 printer=no
> * **Repeat the last run?**				Yes
> * **New bugs?**					No
> * **Additional notes**				Ran into no arm issue and it seemed to be on multiple branches. 
						unsure of problem.  possible guesses: Router not working right, user error, broken code. 


-------------------------------------------------------------------------------------------------------------------------------------------------		August 19 2024	
						First day of Fall 2024 semester. I will be working usually only on Wednsday and Friday ~10 hours per week


43.
			---Upgrade/Bug issue---
> * **Upgrade/Issue being dealt with**			drone to start flight at edge of circle instead of center
> * **Flight inputs**					null radius=0.4 height=0.5 min_height=0.2 printer=no
> * **Description of intended path**			original flight path with pauses. flight to start at edge of the circle
> * **Description of error**				Currently the drone has been starting at the center of the circle then going to the edge
> * **Modifications made or cause of error**		changed x variable in start locations to self.radius from 0.0
> * **Remedy to fix issue**				Tried to change initial x- variable
> * **Did the problem repeat?**			Yes - still starts at center of circle
> * **Did the change work?**				No - similar path as before
> * **New bugs?**					Spins in even stranger directions on takeoff but flies path just fine
> * **Additional notes**				N/A


44.
-------------------------------------------------------------------------------------------------------------------------------------------------		August 21 2024	
						--- Start working on flight path spinning issues ---
						
				---Bug issue---
> * **Issue being delt with**				drone spins and starts at center and needs corrected
> * **Flight inputs**					null radius=0.4 height=0.5 min_height=0.2 printer=no
> * **Description of intended path**			original 2 circle path with pauses
> * **Description of error**				The drone does a weird spinning thing and starts with radius of 0.0
> * **Modifications made or cause of error**		N/A
> * **Remedy to fix issue**				Change changed all radius variable in cirle.py and aeroprint_gui.py to 0.0 also commented out a second arm command in cirlce.py
> * **Did the problem repeat?**			N/A
> * **New bugs?**					Yes - uncontrolled flight. stripped threads from motor. replacement ordered
> * **Additional notes**				Drone crashed into rafters. killswitch and land button did not work. bend multiple propellers and stripped threads from motor. new one ordered
					
-------------------------------------------------------------------------------------------------------------------------------------------------		August 28 2024	
						Was out of town for the weekend

45.
			---Upgrade/Bug issue---
> * **Upgrade/Issue being dealt with**			drone spins and starts at center and needs corrected
> * **Flight inputs**					null radius=0.4 height=0.5 min_height=0.2 printer=no
> * **Description of intended path**			original 2 circle path with pauses
> * **Description of error**				The drone does a weird spinning thing and starts with radius of 0.0
> * **Modifications made or cause of error**		N/A
> * **Remedy to fix issue**				Redefined the angle variable a
> * **Did the problem repeat?**			Yes but did not spin as much
> * **Did the change work?**				No but flight path improved
> * **New bugs?**					No
> * **Additional notes**				


46.
			---Upgrade/Bug issue---
> * **Upgrade/Issue being dealt with**			drone spins and starts at center and needs corrected
> * **Flight inputs**					null radius=0.4 height=0.5 min_height=0.2 printer=no
> * **Description of intended path**			original 2 circle path with pauses
> * **Description of error**				The drone does a weird spinning thing and starts with radius of 0.0
> * **Modifications made or cause of error**		Changed x values for radius from either x or 0.00 to self.radius
> * **Remedy to fix issue**				Keep messing with takeoff variables
> * **Did the problem repeat?**			Yes
> * **Did the change work?**				No - made flight path worse
> * **New bugs?**					Yes - Flew from center to radius then straight across circle to the point 180 degrees away. then started path. Landing was similar
> * **Additional notes**				N/A


47.
			---Upgrade/Bug issue---
> * **Upgrade/Issue being dealt with**			drone spins and starts at center and needs corrected
> * **Flight inputs**					null radius=0.4 height=0.5 min_height=0.2 printer=no
> * **Description of intended path**			original 2 circle path with pauses
> * **Description of error**				The drone does a weird spinning thing and starts with radius of 0.0
> * **Modifications made or cause of error**		Changed x values for radius from self.radius to 0.0 or x and uncommented self.publish_takeoff_setpoint(self.radius, 0.0, self.end_altitude)
> * **Remedy to fix issue**				Keep messing with takeoff variables
> * **Did the problem repeat?**			Yes
> * **Did the change work?**				No - similar flight issue
> * **New bugs?**					Yes - Flew from center to radius then straight across circle to the point 180 degrees away. then started path. Landing was similar**
> * **Additional notes**				N/A


-------------------------------------------------------------------------------------------------------------------------------------------------		September 04 2024	



				Drone bricked up Fiday August 30 2024 I did not come in due to it not running and the lengthy process to unbrick, upload new software, and calibrate all sensors. Today 					September 4 2024 The drone is still bricked but I am reading all code to see startup procedure and where this problem has come from. There is a learning curve to ros 					and px4 currently. A few lines have been changed and documented in vscode. I will document all changes once I am able to fly again.
				
				Had a long conversation with Chatgpt. I will switch to SITL Gazebo simulation to try out new code before a real test flight. I also worked on modifying the flight path 					so that it is more dynamic and adjusts its radius.
				
--------------------------------------------------------------------------------------------------------------------------------------------------	September 00 2024		
				 

48.

49.

50.

51.

52.

53.

54.

55.

56.

57.

58.

59.

60.

61.

62.

63.

64.

65.

66.

67.

68.

69.

70.

71.

72.

73.

74.

75.

76.

77.

78.

79.

80.

81.

82.

83.

84.

85.

86.

87.

88.

89.

90.

91.

92.

93.

94.

95.

96.

97.

98.

99.

100.



