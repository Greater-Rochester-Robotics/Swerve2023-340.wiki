### To bring up this swerve drive follow the following steps.

1. Confirm robot is off the ground. After Loading the code on the robot, keep the robot disabled
2. Run the command [`DriveAdjustModulesManually`](https://github.com/Greater-Rochester-Robotics/SwerveBase2023/blob/main/src/main/java/frc/robot/commands/drive/util/DriveAdjustModulesManually.java) while disabled
3. Check the following:
   1. rotate the modules counterclockwise, both the `AbsAngle` and `RelEnc` should increase in value, make sure `AbsAngle` is in degrees
   2. point the all wheels forward. move drive wheels as if driving forward, expect positive distance changes and velocity
4. If checks ok, run [`DriveResetAllModulePositionsToZero`](https://github.com/Greater-Rochester-Robotics/SwerveBase2023/blob/main/src/main/java/frc/robot/commands/drive/util/DriveResetAllModulePositionsToZero.java), **wait for 10 seconds before touching *anything***
5. Enable robot, run [`DriveOneModule`](https://github.com/Greater-Rochester-Robotics/SwerveBase2023/blob/main/src/main/java/frc/robot/commands/drive/util/DriveOneModule.java) on any motor, move motors must have output for rotation to happen, Dpad gives angles to rotate to.
Check if rotation PID is tuned, tune as needed, constants in [`Constants`](https://github.com/Greater-Rochester-Robotics/SwerveBase2023/blob/main/src/main/java/frc/robot/Constants.java)
6. Now run [`DriveRobotCentric`](https://github.com/Greater-Rochester-Robotics/SwerveBase2023/blob/main/src/main/java/frc/robot/commands/drive/DriveRobotCentric.java), this can be enabled as the default command in [`RobotContainer` line 121](https://github.com/Greater-Rochester-Robotics/SwerveBase2023/blob/main/src/main/java/frc/robot/RobotContainer.java#L121), drive to test that robot drives forward, backward, left, right, etc.
7. With Robot disabled, check that gyro/imu is working, rotate robot checking to see that Gyro values on Dashboard change positive with counter clockwise rotation
8. Now try [`DriveFieldRelative`](https://github.com/Greater-Rochester-Robotics/SwerveBase2023/blob/main/src/main/java/frc/robot/commands/drive/DriveFieldRelative.java), this can be enabled on [line 121 of `RobotContainer`](https://github.com/Greater-Rochester-Robotics/SwerveBase2023/blob/main/src/main/java/frc/robot/RobotContainer.java#L121), confirm field relative drive works as expected
9. Figure out the move PIDF values you need, this will let you move from Duty cycle to Velocity PID on drive modules 
10. Test [`DriveTurnToAngleInRad`](https://github.com/Greater-Rochester-Robotics/SwerveBase2023/blob/main/src/main/java/frc/robot/commands/drive/util/DriveTurnToAngleInRad.java) keeping in mind that it takes in angles in radians, this will give a base line for rotational PID
11. Adjust the counter rotation PID for running [`DriveFieldCentricAdvanced`](https://github.com/Greater-Rochester-Robotics/SwerveBase2023/blob/main/src/main/java/frc/robot/commands/drive/DriveFieldRelativeAdvanced.java)