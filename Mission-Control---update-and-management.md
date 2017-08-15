# Mission Control update process:

First things first. Here's a few things to know:
* Mission Control lives on **HOK-184vs** server machine. 
* On that machine, the actual app is located at **C:\NodeProjects\MissionControl**
* You can access that machine by requesting permission from one of the IT managers. _James Blackadar_ is a good place to start. You will need Admin rights so ask for that right out of the gate. Once you have access rights just use RemoteDesktop to log into the machine.
* Current version of MongoDB installed on that server machine is 3.4.7. Please see below for instructions on how to update MongoDB if needed. 
* Current version of Node.js is 8.3.0. Please see below for instructions on how to update Node.js if needed.
* For Mission Control to work we need to run MongoDB server in the background at all times. That can be done by setting up a service. Please see below for more details. 
* For Mission Control to work we need to launch it every time the server machine is rebooted. That is currently done with a Task Scheduler. Please see below for more information. 

## How to update MongoDB to latest version.

* You can download MongoDB for Windows Server 2008+ x64 from this link: [MongoDB Download Page](https://www.mongodb.com/download-center#community)
* Once you have it downloaded, you can place it in a Public Parking folder and then access it from the server machine like this: 
![](https://github.com/HOKGroup/HOK-Revit-Addins/blob/master/_graphics/missionControl-documentation/mongo1.JPG)

