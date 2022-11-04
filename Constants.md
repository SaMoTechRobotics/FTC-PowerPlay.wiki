## Overview
There are many constants in our code making it more scalable and secure. The constants our contained in similar classes per file in the [`Constants`](https://github.com/SaMoTechRobotics/FTC-PowerPlay/tree/main/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/drive/opmode/TeamCode/Assets/Constants) folder. These constants are global meaning once the robot is powered on and connected, they can be used. These constants also can be used in any file without importing due to being in the same package.

## Format
```java
package org.firstinspires.ftc.teamcode;

import com.acmerobotics.dashboard.config.Config;

@Config //optional if you want to edit variables in FTC Dashboard
/**
 * Descriptive comment that describes what constants are for and format they follow, ex: "all constants are in inches"
 */
public class ConstantsName {
   public static double constant1 = 0.0; //variable that can be changed in FTC Dashboard

   public final static int constant2 = 1.0; //finalized variable the cannot be changed in FTC Dashboard
}
```
## Current Constants
Below are all the different constants we have currently:
* **Arm**
  * [`ArmRotation`](https://github.com/SaMoTechRobotics/FTC-PowerPlay/blob/main/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/drive/opmode/TeamCode/Assets/Constants/Arm/ArmRotation.java) All constants related to the rotation of the arm
* **Chassis**
  * [`ChassisSpeed`](https://github.com/SaMoTechRobotics/FTC-PowerPlay/blob/main/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/drive/opmode/TeamCode/Assets/Constants/Chassis/ChassisSpeed.java) All speeds for chassis
  * [`ChassisInfo`](https://github.com/SaMoTechRobotics/FTC-PowerPlay/blob/main/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/drive/opmode/TeamCode/Assets/Constants/Chassis/ChassisInfo.java) Info related to chassis, mainly for roadrunner and mainly dimensions
* **Claw**
  * [`ClawPosition`](https://github.com/SaMoTechRobotics/FTC-PowerPlay/blob/main/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/drive/opmode/TeamCode/Assets/Constants/Claw/ClawPosition.java) Positions of claw servo when open and closed
* **Slide**
  * [`SlideHeight`](https://github.com/SaMoTechRobotics/FTC-PowerPlay/blob/main/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/drive/opmode/TeamCode/Assets/Constants/Slide/SlideHeight.java) All the heights of the slide, ex: low pole, high pole
  * [`SlideSpeed`](https://github.com/SaMoTechRobotics/FTC-PowerPlay/blob/main/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/drive/opmode/TeamCode/Assets/Constants/Slide/SlideSpeed.java) Speeds of the slide
