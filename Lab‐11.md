# Linux Bash Apache Log Menu

## Instructions:

apacheLogMenu.bash has comments that needs to be implemented.

Including functions:

* displayOnlyPages
* frequentVisitors
* suspiciousVisitors

Add these functions and employ them in the menu. Your menu also needs to display proper messages when an invalid option input is given by the user. for suspiciousVisitors function, you will need to manually create an ioc.txt file. The instructions are in the comments of the bash file. Additionally, there is demonstration in the slides.

Here are expected sample ("sample: not all of it") outputs:

<img width="582" height="277" alt="image" src="https://github.com/user-attachments/assets/0261b5ef-c9e0-4ac7-981e-b9ac339fc406" />


*** 

Your logs are now probably in "access.log.1" right now. This file is assigned as the initial file in the script. However, in order to complete suspiciousVisitors function, you will need to create new logs. Therefore:

Go over your web pages from last week and click on the links to generate some logs:

* Do this from both Windows and Ubuntu VMs to have 2 different sets of IPs in the logs.

Additionally, only from 1 device (Windows or Ubuntu), enter ioc list items:

<img width="331" height="135" alt="image" src="https://github.com/user-attachments/assets/02336ab4-9f57-42d4-aa80-009c73e9a342" />

After creating new logs, change your file from access.log.1 to access.log

In the slides, there is also explanation of how to merge access.log and access.log.1 to a single file. You do not have to do that right now. This is given in case you might want/need it.

*** 

## `Deliverables:` Upload your final scripts to GitHub and share the link. I will test the functions on my own logs. 



## `Things that will be tested:`
* Flow of the menu, new functions, invalid input.






