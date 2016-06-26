# Autonomous Modes #

This table lists how the robot can cross each defense. The possibility of it going back for another boulder is also listed.

|Defense|Vision Tracking|Encoders|2 Ball Auto|
|:-------:|:---------------:|:--------:|:-------:|
|Low Bar|No|Yes|Yes|
|Cheval De Friese|Maybe|Yes|No|
|Ramparts|Yes|Yes|No|
|Moat|Yes|Yes|No|
|Rock Wall|Yes|Yes|No|
|Rough Terrain|Yes|Yes|No|

### Selecting Autonomous #
We will be using the SendableChooser class to display a chooser in the Java SmartDashboard. When the robot first boots up, it should display the chooser in the dashboard. When the match starts, it will take whichever values were selected and load up the corresponding autonomous.
    

# Teleoperated Controls #
### Left Joystick #

|Button OR Axis|Function|
|:------------:|:------:|
|Y-Axis|Left Wheels on Drivetrain|
|Trigger|Gear Shift for Drivetrain|


### Right Joystick #

|Button OR Axis|Function|
|:------------:|:------:|
|Y-Axis|Right Wheels on Drivetrain|

### Auxiliary Joystick #

|Button OR Axis|Function|
|:------------:|:------:|