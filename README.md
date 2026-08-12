# Humanoid Robot – Walking Motion Algorithm

## Task

This task focuses on developing an algorithm that describes how the walking motion will be executed in a humanoid robot.

## Objective

The objective is to coordinate the movement of four servo motors to produce a stable walking motion.

## Walking Motion

The walking motion is performed by alternating the movement of the left and right legs.

The robot moves one leg forward while the opposite leg moves backward to maintain balance. The movement is then reversed, allowing the robot to continue walking.

## Algorithm

1. Start the robot.
2. Initialize the four servo motors.
3. Set all motors to the initial standing position.
4. Move the left leg forward.
5. Move the right leg backward to maintain balance.
6. Return the left leg to the neutral position.
7. Move the right leg forward.
8. Move the left leg backward to maintain balance.
9. Return the right leg to the neutral position.
10. Repeat the sequence to continue walking.
11. Synchronize the four servo motors to maintain balance.
12. Stop the motion and return the motors to the neutral position.

## Conclusion

The proposed algorithm coordinates the four servo motors by alternating the movement of the left and right legs. This sequence allows the humanoid robot to perform a basic walking motion while maintaining balance.
