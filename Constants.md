There are many constants in our code making it more scalable and secure. The constants our contained in similar classes per file in the [`Constants`](https://github.com/SaMoTechRobotics/FTC-PowerPlay/tree/main/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/drive/opmode/TeamCode/Assets/Constants) folder.

The format for a constant file is:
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

Below are all the different categories of Constants:
* [ArmRotation](https://github.com/SaMoTechRobotics/FTC-PowerPlay/blob/main/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/drive/opmode/TeamCode/Assets/Constants/Arm/ArmRotation.java)