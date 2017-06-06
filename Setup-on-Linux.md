This page is a guide for importing the project into linux, and uploading it to the robot afterwards. As of now, we have not found a way to control or enable the robot from linux.

First download the project, under `Clone or download` [on the main page](https://github.com/dk-robotics/frc2017) of the project.

# Eclipse
We would recommend to use eclipse for the IDE, as it is the easiest to get up and running.

Follow this guide https://wpilib.screenstepslive.com/s/4485/m/13503/l/599679-installing-eclipse-c-java

> NOTE: after installing WPILib, remember to set your 4 digit team number, (Window -> Preferences -> WPILib Preferencen -> Team Number). (Svendborg HTX team number for 2017 is 6678)

# Intellij / Other IDEs
If you want to use another IDE than Eclipse.
> NOTE: You will not be able to upload to the robot, without the WPILib plugin for Eclipse

1. Import the project into your IDE
2. Add the libraries from the `libs/` folder, to your project