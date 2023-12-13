# Driving Movement

Starts of by setting some values.
```cpp
    leftSpeed = accelerate(deadzone(ANALOG_LEFT_Y, ANALOG_LEFT_X), leftSpeed);
    rightSpeed = accelerate(deadzone(ANALOG_RIGHT_Y, ANALOG_RIGHT_X), rightSpeed);
```

Then it checks if any up down movement is happening on the analog sticks

```cpp
    if(master.get_analog(ANALOG_LEFT_Y) != 0 || master.get_analog(ANALOG_RIGHT_Y) != 0){
```
When this is true a switch case statement is called to check if the left and right speed values are close together.
```cpp
        switch(closeEnough(leftSpeed, rightSpeed)){
```
When they are this means that the driver wants to drive in a straight line.
```cpp
            case true:
                avgSpeed = (leftSpeed + rightSpeed)/2;
                leftDrive(avgSpeed); 
                rightDrive(avgSpeed); 
                break; 
```
It averages the left and right speeds and set both left and right motor groups to that average speed. This helps the driver move in a straight line.

When the speeds are not close together this means that driver wants to be able to turn.
```cpp
            case false:
                leftDrive(leftSpeed);
                rightDrive(rightSpeed);
                break;
        }
```
This just sets the left motor group and the right motor group to the left and right speeds respectively.

And finally when the analog sticks are not moving at all.
```cpp
    } else { 
        leftMotorGroup.move(0);    
        rightMotorGroup.move(0); 
    }
```
This sets the voltages to the left and right motor groups to zero because for some reason setting the brake mode to coast does not work and this achieves the same effect.
 
# Intake Movement