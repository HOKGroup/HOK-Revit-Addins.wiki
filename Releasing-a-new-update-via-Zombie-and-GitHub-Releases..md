Currently all HOK Revit Addins can be released to users via Zombie and GitHub Releases. Zombie is an Open Source application that runs a Windows Service on user machines and pings GitHub for changes once every few hours. When a new Release is detected it attempts to install it on user machine. This process is persistent until new update successfully installs. 

There are couple of steps that need to be taken in order to release a new update. 

* Rebuild all relevant HOK Revit Addins. This means replacing all DLLs in the `%appdata%/Autodesk/Revit/XXX/Addins` location. Please make sure to also include the contents of the `Resources` folder and *.addin manifest files. Here's a link to contents of a [ZIP file](https://github.com/HOKGroup/HOK-Revit-Addins/releases/download/0.0.0.10/2019.zip). 
* Go to GitHub Releases [Releases](https://github.com/HOKGroup/HOK-Revit-Addins/releases) and create a new Release. Mark all changes with a "new", "improved" and "fixed" tags for reference.
![](https://github.com/HOKGroup/HOK-Revit-Addins/blob/master/_graphics/missionControl-documentation/Capture.PNG)