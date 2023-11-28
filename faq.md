Troubleshoot
===========

mbot arm failure
=============

**A servo stopped from being recognized by the controller manager of the dynamixel_motor stack**

1) Install the RoboPlus program from this link http://www.robotis.com/xe/download_en/147552.

2) Link the manipulator to the computer.

3) Navigate to the Expert tab, choose Dynamixel Wizard. 

4) Verify if the port is correct on the dropdown menu and choose open port. 

5) Check if all the MX actuators are under the Baud1 folder. If not, correct it by choosing the respective servo on the navigation tree and assigning it the value of 'Baud Rate' to 1 and applying the current changes.

6) Close the port and disconnect cable.

<br>

**Where can I find more information about dynamixel motors?**

Check the pdf manual on the cyton_controllers package.