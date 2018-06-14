# In Windows: Solidworks 2018
* Download and install SolidWorks 

* Download and install the “SolidWorks to URDF Exporter” under the following [link](http://wiki.ros.org/sw_urdf_exporter).

* Open SolidWorks and open your own assembly of your robot, gripper, base, world, etc. 
* Or you can use our [gripper] for this tutorial. 

* Hide all unnecessary parts and hide them by right clicking on the part in the 3D assembly and then click on Hide components 

![Hide the components by right clicking on them and choose the "Hide Components" icon](https://github.com/RoboHubEindhoven/URDFtutorial/blob/master/Pictures%20for%20URDF%20tutorial/URDF001-hide%20objects.png)

* Open a part (do these steps for each part) by right clicking on it in the 3D view and choose OPEN PART 
* Add an origin to the part by adding a "Coordinate System" under “Reference Geometry”

![Under "Reference Geometry" click on "Coordinate System"](https://github.com/RoboHubEindhoven/URDFtutorial/blob/master/Pictures%20for%20URDF%20tutorial/URDF002-add%20reference%20plane.png)

* Select the x and y-axis for the new coordinate system (click on the x and y-axis) 

![At the feature manager, choose the x- and y-axis for the coordinate system to add](https://github.com/RoboHubEindhoven/URDFtutorial/blob/master/Pictures%20for%20URDF%20tutorial/URDF003-chose%20reference%20coordinates.png)

* Save the part as URDF: File->Export as URDF 

![At "File" choose "Export as URDF"](https://github.com/RoboHubEindhoven/URDFtutorial/blob/master/Pictures%20for%20URDF%20tutorial/URDF004-export%20as%20urdf.png)

* Click on "Finish" after choosing the path where to save the file

![Choose the save path and click on "Finish" to save the URDF](https://github.com/RoboHubEindhoven/URDFtutorial/blob/master/Pictures%20for%20URDF%20tutorial/URDF005-urdf%20link%20exporter.png)

* Repeat these steps for each part (this will prevent some issues later on)
* After every part is done, go back to the assembly and change its position to the initial position you want the assembly to have (like the gripper totally opened)
* Add an axis for each joint used for a rotation
* Go to “Reference Geometry” and choose axis

![Under "Reference Geometry" choose "Axis"](https://github.com/RoboHubEindhoven/URDFtutorial/blob/master/Pictures%20for%20URDF%20tutorial/URDF006-add%20joint%20axis.png)

* Then click on the axis at the joint you want to create an axis for and click OK

![Select thejoint where an axis should be made](https://github.com/RoboHubEindhoven/URDFtutorial/blob/master/Pictures%20for%20URDF%20tutorial/URDF007-chose%20joint%20axis.png)

* Add coordinate systems to the assembly as an origin for each part at the same position you previously placed the origin at the single part and give it the exact same name (you can see the origin from the part and based on that place the origin in the assembly)

![View of the origin from the single parts](https://github.com/RoboHubEindhoven/URDFtutorial/blob/master/Pictures%20for%20URDF%20tutorial/URDF008-chose%20joint%20origins.png)

* Place the new origins for each part in the assembly
* Export the assembly as URDF

![Go to File: Export as URDF](https://github.com/RoboHubEindhoven/URDFtutorial/blob/master/Pictures%20for%20URDF%20tutorial/URDF009-export%20assembly.png)

* At the left side the property manager will show the properties for the URDF

![Property manager where the joints can be adjusted](https://github.com/RoboHubEindhoven/URDFtutorial/blob/master/Pictures%20for%20URDF%20tutorial/URDF010-urdf%20property%20manager.png)

* First select the global origin of the system (origin of the base plate) and then select the part under “Link Components” corresponding to the origin
* Select the numbers of child links for this part
* Then select the child and redo these steps for each child of the base plate and for each child of the child links
* For rotating parts, chose for the “Joint Types” “continuous” and for not moving parts, chose “fixed”

![In the property manager, change "Joint Types"  if needed](https://github.com/RoboHubEindhoven/URDFtutorial/blob/master/Pictures%20for%20URDF%20tutorial/URDF011-add%20joints%20at%20urdf%20exporter.png)

* Export the file, check if everything is correct and chose a name and path for the file

**The file name is not allowed to contain capital letters or spaces and the file ending can be deleted**

# In Linux:
* Copy the generated URDF folder to the src folder of the catkin workspace
* Change the following line in the file package.xml from this folder

```
 <maintainer email="me2email.com" />
```

Change it to:

```
 <maintainer email="me@email.com" />
```

* You can choose this adress or fill in your own email adress

In the terminal  do:

```
cd ~/catkin_ws
catkin_make
```

* Now the catkin make should be able to be done without any problems
* After the catkin make, go to the launch folder and open display.launch in a text editor and change the word "robots" to "urdf" in the following line:

```
textfile="$(find assembly_gripper_urx)/robots/assembly_gripper_urx.urdf" />
```

Into:

```
textfile="$(find assembly_gripper_urx)/urdf/assembly_gripper_urx.urdf" />
```

In the terminal  do:

```
cd ~/catkin_ws
catkin_make
```

* Now open the display.launch file with the following command in the terminal:

```
roslaunch assembly_gripper_urx display.launch
```

**HINT:**
It can occur that some joint names are not unique, then possibly something went wrong with the naming of the joints or similar and some names of the joints need to be changed

* When RViz opens, you need to select the base_link as Fixed Frame and add the robot model

![The gripper in RViz](https://github.com/RoboHubEindhoven/URDFtutorial/blob/master/Pictures%20for%20URDF%20tutorial/URDF012-import%20to%20rviz.png)

* Close RViz and run the MoveIt! setup assistant that gets installed with MoveIt!. More information about the setup assistant can be found [here](http://docs.ros.org/hydro/api/moveit_setup_assistant/html/doc/tutorial.html).

* Start the setup assistant with the following command:

```
roslaunch moveit_setup_assistant setup_assistant.launch
```

![MoveIt! setup assistant](https://github.com/RoboHubEindhoven/URDFtutorial/blob/master/Pictures%20for%20URDF%20tutorial/URDF013-moveit%20setup%20assistant.png)

* Then follow the instructions of the setup assistant website
* When finished with the setup assistant, you can launch the demo.launch file after you made again a catkin_make with:

```
cd ~/catkin_ws
catkin_make
```

* Now the gripper can be used within MoveIt!.

![The gripper within MoveIt!](https://github.com/RoboHubEindhoven/URDFtutorial/blob/master/Pictures%20for%20URDF%20tutorial/URDF014-move%20gripper.png)




