# Problem Definition
Design a self movable machine with high rate of cleaning ,which has a long lasting battery life of around 2 hours along with good quality material.The machine should cost in range of Rs.6,000-Rs.8,000. Machine must be build in such a way that it should not exceed more then 5 kg and have atleast 0.5-1kg of storage.As soon as the machine detects the obstacles it will make necessary decisions and shall also notify when it is out of storage. Besides dumping the waste collected after storage capacity exceeds the limit, the machine shall also work in two modes(Wet,Dry).The machine should be able to clean around 10-15 sq.mtrs at a stretch within a minute.

## List the Inputs and Outputs of the system and represent black box model:
|Input|Output|
|-|-|			
|1.User Input|Automatic movement of the components/arms|
|2.Energy (Power Supply)|Collection and deposition of the waste|
|3.Motor|Movement of arms|

#![](https://user-images.githubusercontent.com/46882703/52644056-2f36b580-2f04-11e9-9581-2e28cd4c5efd.png)
![](https://user-images.githubusercontent.com/46882703/52646207-5beccc00-2f08-11e9-9415-84d5a9ec5150.PNG)
# Glass box representation of the system:
## Functions:-
1. The machine detects obstacle and makes the  necessary decisions.
* Sense
* Notification
* Make necessary decisions.

2. The machine will notify once it is out of storage.
* Sensing the level
* Notification.
* Dumping
* Gets back to the process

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

## Conceptual Design 4
![](https://user-images.githubusercontent.com/46882703/52641412-c6990a00-2efe-11e9-9bb4-cc71c89c2124.PNG)