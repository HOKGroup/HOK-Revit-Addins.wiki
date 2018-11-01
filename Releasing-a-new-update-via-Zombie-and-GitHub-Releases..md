Currently all HOK Revit Addins can be released to users via Zombie and GitHub Releases. Zombie is an Open Source application that runs a Windows Service on user machines and pings GitHub for changes once every few hours. When a new Release is detected it attempts to install it on user machine. This process is persistent until new update successfully installs. 

There are couple of steps that need to be taken in order to release a new update. 

* Rebuild all relevant HOK Revit Addins. This means replacing all DLLs in the `%appdata%/Autodesk/Revit/XXX/Addins` location. Please make sure to also include the contents of the `Resources` folder and *.addin manifest files. Here's a link to contents of a [ZIP file](https://github.com/HOKGroup/HOK-Revit-Addins/releases/download/0.0.0.10/2019.zip). 
* Go to GitHub Releases [Releases](https://github.com/HOKGroup/HOK-Revit-Addins/releases) and create a new Release. Mark all changes with a "new", "improved" and "fixed" tags for reference.

![](https://github.com/HOKGroup/HOK-Revit-Addins/blob/master/_graphics/missionControl-documentation/Capture.PNG)

* Assign a new **Tag** to the release. Make sure that the tag version is **higher** than that of the previous release. Zombie uses Semantic version numbering to analyze these tags in order to figure out which version is higher. 
* ZIP and upload DLLs and manifest files discussed in previous point. Make sure that ZIPs are named after the version of Revit that they correspond to. That will make it easier to sort out later. 2019.zip is for Revit 2019 plugins etc. 
* Check **"this is a pre-release"** checkbox. For now, we only need to publish this as a pre-release. We will use Zombie next to create a new settings file, and change the status of the release. Your release should look like this: 

![](https://github.com/HOKGroup/HOK-Revit-Addins/blob/master/_graphics/missionControl-documentation/release.PNG)