**Note:** These are startup instructions for the GummiArmRE product
* Please connect with a GummiFactory representative for your first startup
* For further information, and in particular for customising the arm, see the [GummiArmCE Wiki](https://github.com/GummiArmCE/docs/wiki).

#### 0. (Install only) install ROS prerequisites and GummiArmCE packages
* GummiArmRE is currently supported on Ubuntu 16.04, and ROS Kinetic Kame
* See GummiArmCE Wiki [Installing page](https://github.com/GummiArmCE/docs/wiki/Installing).
* **Important:** get your clone-specific configuration for both your *base* and end-effector (*ee*) by checking out the respective branch, e.g. for Ilmarinen:

    `git checkout --track origin/ilmarinen`

* Add the current user to the `dialout` group (allowing it to access the U2D2 adapter), then log out and in again for the changes to take effect:

    `sudo usermod -a -G dialout $USER`

#### 1. Position joints and pre-tension the tendons
* Move each joint to loosely (± 15 degrees) match the start-up pose shown below:

    ![Startup pose](https://github.com/GummiFactory/docs_re/blob/master/images/startup/side.jpg)

* Manually rotate uni-directional actuator pulleys until tendons are resonably tight
* Make sure the uni-directional tendons enter onto the actuator wheels as per images below:
    * Shoulder yaw

        <img src="https://github.com/GummiFactory/docs/blob/master/images/startup/shoulder_yaw.jpg" width="300">
   
     * Shoulder pitch

        <img src="https://github.com/GummiFactory/docs/blob/master/images/startup/shoulder_pitch_top.jpg" width="300">
        <img src="https://github.com/GummiFactory/docs/blob/master/images/startup/shoulder_pitch_bottom.jpg" width="300">
    
    * Shoulder roll

        <img src="https://github.com/GummiFactory/docs/blob/master/images/startup/shoulder_roll_left.jpg" width="300">
        <img src="https://github.com/GummiFactory/docs/blob/master/images/startup/shoulder_roll_right.jpg" width="300">

#### 2. Power up 
* Power and connect the USB hub to your computer
* Connect the 12V power supply for the arm (Jack connector)
* Unblock the estop button (if blocked)

#### 3. Startup Dynamixel manager and controllers
* Launch Dynamixel manager:

    `roslaunch gummi_base_template manager.launch`

* Launch Dynamixel controllers:

    `roslaunch gummi_base_template controllers.launch`

#### 4. Startup GummiArm interface node 
* The arm will go through a startup sequence, tensioning each tendon, then to resting pose. 

     `roslaunch gummi_interface gummi.launch`

* **Important:** Push the estop button if the arm does not startup as expected.

#### 5. (Optional) startup HMI node 
* This node starts up a visual interface for controlling the joint angles (and co-contractions)

    `roslaunch gummi_interface hmi.launch`