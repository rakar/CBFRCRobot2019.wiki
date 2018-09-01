In order to create a cyborg project I start by using the standard WPILib tools to create a Java Iterative Robot project. Then to add cyborg to the default iterative project there are several steps: 
* Create a libs folder in the root of the project and copy the cyborg .jar file into it. 
* Edit Gradle build and edit the dependencies section adding the last line (referencing libs and *.jar):
```
// Defining my dependencies. In this case, WPILib (+ friends), CTRE Toolsuite (Talon SRX)
// and NavX.
dependencies {
    compile wpilib()
    compile ctre()
    compile navx()
    compile fileTree(dir: "libs", include: ['*.jar'])
}
```
* Add your own cyborg robot class (RobotCB in this project). I generally do this within a folder/package and in this project I've used "powerup". I also like the idea of prefixing all of the class names of the competition specific code with something (SW for Steamworks, SH for Stronghold, etc.) This approach allows for the creation of alternate robots/implementations in the same project. To switch the implementation/robot simply change the class Robot extends. 

I do this by making the deliberate mistakes of simply typing
```java
package frc.robot.powerup;

public class RobotCB extends Cyborg {
}
```
And then using the "yellow light bulb" (twice) to do the rest (add the import, add the unimplemented methods). 
```java
package frc.robot.powerup;

import org.montclairrobotics.cyborg.Cyborg;

public class RobotCB extends Cyborg {

    @Override
    public void cyborgAutonomousInit() {

    }

    @Override
    public void cyborgDisabledInit() {

    }

    @Override
    public void cyborgInit() {

    }

    @Override
    public void cyborgTeleopInit() {

    }

    @Override
    public void cyborgTestInit() {

    }
}
```
* Finally, take the scary leap of faith and replace the Robot class with:
```java
package frc.robot;
public class Robot extends RobotCB {
}
```

