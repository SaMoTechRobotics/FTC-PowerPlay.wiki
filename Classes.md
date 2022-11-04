## Overview
To structure our code and make it less repetitive and thus less prone to bugs, we use classes for each part of the robot. For example, instead of repeating generic methods for the Chassis in every file, we make a class called `Chassis` which is global and has all of the methods. The benefit to this global class means that we can edit the code more efficiently and spare risky issues due to repetition.

## Format
```java
package org.firstinspires.ftc.teamcode;

import ***; //import anything needed for particular class, often import hardware such as DcMotor

/**
 * Descriptive comment that describes what class is
 */
public class ClassName {
   public DcMotor ClassMotor; //variables for the class, often has hardware such as seen here. Also not initialized with value typically

   public ClassName(params){ //params is any parameters class needs, often hardware
       ClassMotor = params; //Init stuff, called when class is created 
   }

   public final void ClassMethod { //method for class, follow this format, return type is either void or whatever type you return
   }

   ... //more methods
}

```

## Current Classes
Below are all the classes we have as of now:

### [`Chassis`](https://github.com/SaMoTechRobotics/FTC-PowerPlay/tree/main/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/drive/opmode/TeamCode/Assets/Classes/Chassis.java)

### [`Slide`](https://github.com/SaMoTechRobotics/FTC-PowerPlay/tree/main/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/drive/opmode/TeamCode/Assets/Classes/Slide.java)

### [`Arm`](https://github.com/SaMoTechRobotics/FTC-PowerPlay/tree/main/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/drive/opmode/TeamCode/Assets/Classes/Arm.java)

### [`Claw`](https://github.com/SaMoTechRobotics/FTC-PowerPlay/tree/main/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/drive/opmode/TeamCode/Assets/Classes/Claw.java)
