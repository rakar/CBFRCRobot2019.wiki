Once you have created an "empty" cyborg project, it is time to start filling it in. My sense is that the code should be "built" out of existing components, but when necessary, just create new components. There are always times when you need to simply write some custom single use code, but when possible try to think toward creating new components, instead of single use code. 

One of the core concepts of cyborg is to "define" the robot and it's behavior, and then simply let it run. To accomplish this virtually all of the code runs from cyborgInit(). Some of the definitions do sit in the main robot class. 
You may want to start be defining some common constants such as: 
```java
        // joystick ports
        private final int driveStickID = 0;
        private final int operStickID = 1;
        private final int buttonBoxID = 2;
```

Next you will need to define CBDeviceID objects for all of the active robot devices the software will interact with. This will include virtually every entity the software will work with from joystick axes to Smart Dashboard selectors to motor controllers to sensors to the PDB itself. They are not initialized here. We are simply enumerating the objects we'll use to reference them. 

```java
// #region Device List...
        public static CBDeviceID
        // modules
        pdbID,

        // driver controls
        driveRotAxisID, driveFwdAxisID, launchButtonID,

        // drivetrain Motors
        lsMC1ID, lsMC2ID, rsMC3ID, rsMC4ID,

        // dt Encoders
        lsEncID, rsEncID,

        // launch Motors
        frsMC5ID,

        // pneumatic splenoids
        launcherReadySol0ID, launcherLaunchSol1ID,

        // servos
        loadServ0ID
        ;
        // #endregion
```
The last standard set of class level definitions is to define a few special data classes. The first two data classes are used as interfaces between sections of the cyborg code. The first, derived from CBRequestData, is the boarder between the Mappers that collect data from input devices and sensors, and the behaviors that decide what the robot should do. The second, derived from CBControlData, is the boarder between those behaviors and the controllers that drive the hardware. The last data class, derived from CBLogicData, is used to house data used by the behaviors. You will need to create custom classes but can start with the cyborg classes:
```java
        public static CBRequestData requestData;
        public static CBControlData controlData;
        public static CBLogicData logicData;
```

cyborgInit() will need to perform a number of standard functions in order to operate. Instead of adding all of that code inside of cyborgInit() itself, it is cleaner to organized the basic functions into other methods. Regardless of the robot you are implementing the structure of this call can be largely the same. 
```java
        @Override
        public void cyborgInit() {

                // data init
                requestData = new RequestData();
                controlData = new ControlData();
                logicData = new CBLogicData();

                defineDevices();

                addMappers();
                addControllers();
                addBehaviors();
        }
```
 


