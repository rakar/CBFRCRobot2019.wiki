In order to create a cyborg project I start by using the standard WPILib tools to create a Java Timed Robot project. Then to add cyborg to the default project there are several steps: 
* Create a libs folder in the root of the project and copy the cyborg .jar file into it. Cyborg .jar files can be found on the [releases](https://github.com/rakar/cyborg/releases) page. 
* Edit Gradle build and edit the dependencies section adding the last line (referencing libs and *.jar):
```
// Defining my dependencies. In this case, WPILib (+ friends), CTRE Toolsuite (Talon SRX)
// and NavX.
dependencies {
    compile wpilib()
    compile ctre()
    compile navx()
    compile fileTree(dir: 'libs', include: ['*.jar'])
}
```
* Add your own cyborg robot class (RobotCB in this project). I generally do this within a folder/package and in this project I've used "powerup". Make the deliberate mistakes of simply typing
```java
package frc.robot.powerup;

public class RobotCB extends Cyborg {
}
```
And then using the "yellow light bulb" (twice) to add the import, add the unimplemented methods. (If you get an error such as "Unbound classpath container: 'JRE System Library [JavaSE-11]' in project" use the command "WPILIB: Set VS Code Java Home to FRC Home".)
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
* Create the following folders under your RobotCB class...
1. behaviors
2. controllers
3. data
4. mappers

Now you should build the project to see that all is right with the world. 
