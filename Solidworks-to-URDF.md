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

