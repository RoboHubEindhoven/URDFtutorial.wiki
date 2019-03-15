# Intro
Sometimes the robot you are building from pre-built parts like in our project we are using a universal robot 3 as the arm of our robot. For these situations, it is really easy if you didn't have to build a fully new URDF. In this tutorial, you will be explained how to put URDFs together in a way that you can easily change different parts of your robot.
## Prerequisites:
You should have installed ROS. 

## What you need for this tutorial:
Because we are using the UR3 arm you will need to download the ur-description. Do that by launching:
```
sudo apt-get install ros-kinetic-ur-description
```
to install the needed package just git clone:
```
git clone https://github.com/RoboHubEindhoven/URDFtutorial.git 
```


## Steps:
- First, try to run:
```
roslaunch urdf_tutorial_adding robot_des.launch
```
If everything is installed correctly you should be able to see this.:
![visualization in rviz](https://github.com/RoboHubEindhoven/URDFtutorial/blob/master/Pictures%20for%20URDF%20tutorial/rvis_urdf_tutorial_adding.png)

You shouldn't be able to move the arm around you need Moveit! for that to also move the arm see [this ros assignment](https://github.com/RoboHubEindhoven/ur3_ros_assignment_2). Here is a package where you can actually move the arm.

If you cant see the robot, make sure you added "RobotModel" in the display tab in rviz. Also put the fixed frame on world.
- To get an URDF you build, in SolidWorks or wrote in a text file, visualized in rviz. You need to build a launch file that starts rviz and uses your URDF as the robot_description. You can copy the [robot_des.launch](https://github.com/RoboHubEindhoven/URDFtutorial/blob/master/urdf_tutorial_adding/launch/robot_des.launch) from this tutorial to make your own launch file. Just turn this line:
```
<param name="robot_description" command="$(find xacro)/xacro '$(find urdf_tutorial_adding)/urdf/arm_with_gripper.urdf.xacro'" />
```
into:
```
<param name="robot_description" command="$(find xacro)/xacro '$(find <your_package>)/urdf/<your_file_name>.urdf.xacro'" />
```
The file name can be either be .urdf or .urdf.xacro, but when the file isn't using xacro just use:
```
<param name="robot_description" textfile="$(find <your_package>)/urdf/<your_file_name>.urdf" />
```

- When you are adding different URDFs together you need a main URDF and you need to add the xacro's. The [arm with gripper URDF](https://github.com/RoboHubEindhoven/URDFtutorial/blob/master/urdf_tutorial_adding/urdf/arm_with_gripper.urdf.xacro) is a combining URDF. It includes the urdf of the base, arm and the gripper. It also adds a world link to use as the fixed frame.
- To use a URDF in the combination URDF you will need to modify the URDF a little bit. 
