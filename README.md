# Firmware

Microcontroller firmware for the PNW campus delivery robot (Mechatronics: Ian, Hunter; Electrical team).

## Scope

- Six Pololu 37D 50:1 gearmotors with 64 CPR encoders (3200 counts per output revolution), one per wheel
- Wheel speed control from `/cmd_vel`, odometry out (the simulation already uses `/cmd_vel` in, `/odom` out)
- E-stop input that cuts motor power in hardware, not only in software
- Battery voltage and current monitoring

## The contract with the robot computer

Research goal RG-D5 (in campus-delivery-robot issues) defines it: topics, message types, units, rates and
frames, signed off by Mechatronics and CS. Until then, match the simulation:
`/cmd_vel` (`geometry_msgs/Twist`, m/s and rad/s) in, `/odom` (`nav_msgs/Odometry`) and
`/joint_states` out, 50 Hz.

Board and toolchain (Teensy 4.1 with micro-ROS, or a serial bridge) are an open decision for this team.

License: Apache-2.0.
