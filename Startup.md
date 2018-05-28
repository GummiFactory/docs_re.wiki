**Note:** These are startup instructions for the GummiArmRE product. For further information, and in particular for customising the arm, see the [GummiArmCE Wiki](https://github.com/GummiArmCE/docs/wiki).

#### 1. Install ROS prerequisites and GummiArmCE packages
* See GummiArmCE Wiki [Installing page](https://github.com/GummiArmCE/docs/wiki/Installing).

#### 2. Pre-tension the tendons
* Move each joint to loosely match the start-up pose shown below:

![Startup pose](https://github.com/GummiFactory/docs_re/blob/master/images/startup/side.jpg)

* Manually rotate actuator pulleys until tendons are resonably tight
* Make sure tendons enter onto the actuator wheels as per images below:



#### 4. Connect the USB hub to your computer

#### 3. Power up
* Connect the 12V power supply (Jack connector)
* Unblock the estop button (if blocked)

#### 4. Startup Dynamixel manager and controllers
* Launch Dynamixel manager:

    `roslaunch gummi_base_template manager.launch`

* Launch Dynamixel controllers:

    `roslaunch gummi_base_template controllers.launch`

#### 5. Startup GummiArm interface node 
* The arm will go through a startup sequence, tensioning each tendon, then to resting pose. 

     `roslaunch gummi_interface gummi.launch`

#### 6. Startup HMI node 
* This node starts up a visual interface for controlling the joint angle (and co-contraction) of each joint.

    `roslaunch gummi_interface hmi.launch`