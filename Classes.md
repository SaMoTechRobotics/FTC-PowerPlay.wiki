## Overview
To make a solid structure to our code and make it less repetitive and less prone to bugs, we use classes for each part of the robot.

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