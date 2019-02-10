# Problem Definition
Design a self movable machine with high rate of cleaning under low maintenance,which has a long lasting battery along with good quality material.The machine should cost in range of Rs.6,000-Rs.8,000. Machine must be build in such a way that it should not exceed more then 5kg and have atleast 0.5-1kg of storage.As soon as the machine detects the obstacles it will make necessary decisions and shall also notify when it is out of storage. Besides dumping the waste collected after storage capacity exceeds limit, the machine shall also work in two modes. The machine should be able to clean around 10-15 sq.mtrs at a stretch within a minute.

## List the Inputs and Outputs of the system and represent black box model:
|Input|Output|
|-|-|			
|1.Code|Automatic movement of the components/arms|
|2.Energy (Power Supply)|Collection and deposition of the waste|
|3.Motor|Movement of the components in desired motion with respect to degree of freedoms|

![](https://user-images.githubusercontent.com/46882703/52517896-7f91e700-2c68-11e9-9cb1-09a6c8804183.PNG)
![](https://user-images.githubusercontent.com/46882703/52519187-8d9e3280-2c7d-11e9-9adb-28d57cfc5332.PNG)

# Glass box representation of the system:
## Functions:-
1. The machine detects obstacle and makes the  necessary decisions.
* Sense
* Stop
* Move right/Left

2. The machine will notify once it is out of storage.
* Sensing the level
* Notify.

3.It dumps the waste collected after storage capacity exceeds limit.
* It will empty the carrier.
* Gets back to the process

4.There will be two modes of operation to collect wet and dry wastes.
* Collect the waste
* Sense

5. The machine must clean at least 10-15 sq.mtrs in a minute(approximately).
* Covers particular area.
* Stops and waits for the command.

# Morphological Chart			
|Function|Mean1|Mean2|Mean3|Mean4
|-|-|-|-|-|
|Collecting|Arms|Conveyer Belt|Shoveling|Pyramidal Mesh
|Sense|Capacitive Sensors|Moisture Sensors|Proximity Sensors|Ultrasonic Sensors|
|Notify|Buzzer|Light|Message|Switch off|
|Waits for the command|Manually|Coding|Mechanical set-up|Remote control|
|Unloading|By inclining the container|Hydraulic lifting|Conveyer Belt|Replacing the container|


## Conceptual Design 1
![](https://user-images.githubusercontent.com/46882703/52519663-d7d6e200-2c84-11e9-9dd6-f382de793980.PNG)

## Conceptual Design 2
![](https://user-images.githubusercontent.com/46882703/52519689-503da300-2c85-11e9-81fa-7c21907999d6.PNG)

## Conceptual Design 3
![](https://user-images.githubusercontent.com/46937115/52535280-43e34400-2d72-11e9-8e30-d1b1593f2457.JPG)