# In Windows: Solidworks 2018
-Download and install SolidWorks 

-Download and install the “SolidWorks to URDF Exporter” under the following [link](http://wiki.ros.org/sw_urdf_exporter).

-Open SolidWorks and open your own assembly of your robot, gripper, base, world, etc. 
Or you can use our [gripper] for this tutorial. 

-Hide all unnecessary parts and hide them by right clicking on the part in the 3D assembly and then click on Hide components 
![Hide the components by right clicking on them and choose the "Hide Components" icon](URDFtutorial/Pictures for URDF tutorial/URDF001-hide objects.png)
-Open a part (do these steps for each part) by right clicking on it in the 3D view and choose OPEN PART 
-Add an origin to the part by adding a "Coordinate System" under “Reference Geometry”
-Select the x and y-axis for the new coordinate system (click on the x and y-axis) 
-Save the part as URDF: File->Export as URDF 