See the functions in detail in `motors.cpp` or see the header file `motors.hpp`.

# leftDrive

```cpp
void leftDrive(int32_t speed){
    leftMotorGroup.move(speed);
}
```
Takes in an int32 and sets all of the left motors to move at that speed.

# rightDrive

```cpp
void rightDrive(int32_t speed){
    rightMotorGroup.move(speed);
}
```
Same as the leftDrive function, but it moves the right motors at a given speed.

# accelerate
```cpp
int32_t accelerate(int32_t newSpeed, int32_t oldSpeed){
    if(newSpeed == oldSpeed){
        return newSpeed;
    } else if(oldSpeed < newSpeed){
        return oldSpeed + drivers[driverIndex].acclerationInterval;
    } else if(oldSpeed > newSpeed){
        return oldSpeed - drivers[driverIndex].acclerationInterval;
    }
}
```
Smooths out the movement by incrementally increasing the speed variable to the desired value.  
Without this the robot is jerky and hard to control.



