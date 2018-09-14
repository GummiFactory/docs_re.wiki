Initial conditions: Unscrew and separate the pulleys from the joint actuators in question. 

**Warning:** If this is the first time you start the robot up, please unscrew all pulleys for all antagonist joints before launching the below script.

**Note:** The below steps assume you have the servo motors connected, powered and with controllers launched ok. See steps 1-4 here: https://github.com/GummiArmCE/docs/wiki/Running

1. Launch the script for configuring joints. This will simply set all direct-drive joints to zero degrees, and all servos for antagonist joints to zero degrees:

    `roslaunch gummi_interface configure.launch`

2. All actuation servos for antagonist joints should now be powered, and all servos used as encoders should have torque off (no whining sound when moving arm).

3. TODO

[[https://github.com/GummiFactory/docs_re/blob/master/images/configuration/threading_tendons.JPG|alt=threading tendons]]

[[https://github.com/GummiFactory/docs_re/blob/master/images/configuration/back_tendon.JPG|alt=back tendon]]

[[https://github.com/GummiFactory/docs_re/blob/master/images/configuration/back_tendon_fit.JPG|alt=back tendon fitted]]

[[https://github.com/GummiFactory/docs_re/blob/master/images/configuration/front_tendon.JPG|alt=front tendon]]

[[https://github.com/GummiFactory/docs_re/blob/master/images/configuration/both_tendons.JPG|alt=both tendons]]