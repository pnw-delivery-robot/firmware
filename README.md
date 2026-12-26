# Firmware

Microcontroller firmware for the PNW campus delivery robot (Mechatronics: Ian, Hunter; Electrical team).

## Scope

The cart has two driven wheels and two casters (decision D-013 in campus-delivery-robot), so there is no custom
motor board and no microcontroller in the drive path:

- Two goBILDA 5204 Yellow Jacket 71.2:1 gearmotors with encoders (D-030), 12 V
- A RoboClaw 2x30A runs the speed loop itself, over USB from the Raspberry Pi 5 (D-013, D-015)
- The E-stop cuts motor power in hardware, not only in software

What this repo holds: the RoboClaw's settings as a file, the bench tests and their results, and any small firmware
the team still needs, such as for power monitoring.

## Open before anyone drives near people

- The RoboClaw can stop the motors when the computer goes quiet, but its ROS 2 driver never turns that on. Set it, then
  test it: wheels off the ground, pull the USB cable while driving, and the wheels must stop.
- An E-stop that cuts motor power also removes motor braking, so the cart may roll on a ramp. Test how it is held.

## The contract with the robot computer

Research goal RG-D5 (in campus-delivery-robot issues) defines it: topics, message types, units, rates and
frames, signed off by Mechatronics and CS. Until then, match the simulation:
`/cmd_vel` (`geometry_msgs/Twist`, m/s and rad/s) in, `/odom` (`nav_msgs/Odometry`) and
`/joint_states` out, 50 Hz.

License: Apache-2.0.
