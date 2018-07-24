# Tutorial for Youbot Example
Here you will find the instructions to run the Youboy example of [Chapter 2](). You will be able to design the AI of the robot designing your own Behavior Tree (BT) via a Graphical User Interface (GUI).

![scenario_youbot](https://user-images.githubusercontent.com/8132627/42953697-49d08736-8b7b-11e8-81e4-6bdb39328743.png)

Below you can find the instructions according to your operating system.

## Installation in Windows
------------
1) Install Dependencies:

Download and install [Cmake for Windows](https://cmake.org/download/) <br/>
Download and install [QT5 for Windows](https://www.qt.io/download-qt-for-application-development) (the open source version is free)  <br/>
Download and install [python3 for Windows](http://docs.python-guide.org/en/latest/starting/install3/win/)<br/>
Download [vrep **version 3.2.3**](http://www.coppeliarobotics.com/previousversions.html)

2) Download the repository:

`git clone https://github.com/btirai/youbot.git`

3) Build the Software:

Run CMake, set the project (youbot) root folder and the desired build folder (your choice). Configure and generate project solution for your favorite IDE (e.g. Visual Studio 13). Then open the solution from your IDE and build the project.


## Run in Windows
------------

In a terminal, go to the build directory of the project and then run the following commands:

Alternatively, run the executable behavior_tree_editor.exe from File Explorer



## Installation in Unix
------------
1) Install Dependencies:

`sudo apt-get install build-essential libgl1-mesa-dev python3-tk qtdeclarative5-dev`
 Download and extract [vrep **version 3.2.3**](http://www.coppeliarobotics.com/previousversions.html)


2) Download the repository:

`git clone https://github.com/btirai/youbot.git`

3) Build the Software:

Run in a terminal the following commands:

`cd youbot` <br/>
`mkdir build` <br/>
`cd build` <br/>
`cmake ..` <br/>
`make`

## Run in Unix
------------

Open a terminal, go to the vrep directory extracted. Run the following command

`sh vrep.sh`


Open another terminal, go to the build folder of youbot.

`cd bt_editor`

`./behavior_tree_editor`






## Verify your installation
------------
-In the BT editor: File->Load  <br/>
-Browse in the folder youbot (the one you retrieved in step 2)  <br/>
-Select the file youbottree.xml  <br/>
-A BT should appear in the editor, as in the picture below: <br/>

![screenwindows](https://user-images.githubusercontent.com/8132627/38174356-7277665a-35cc-11e8-8fd3-99feb36598e1.jpg)


-Press the Play <img src="https://user-images.githubusercontent.com/8132627/38174387-df1de3a6-35cc-11e8-9a4f-c3ff40bffe83.png" width="15" height="15"> icon. <br/>
-Enjoy


## Create your own Behavior Tree
------------

Right Click in the editor to add a node. 

Some nodes have a text field to fill for "Object" and other for "Location". 
Example of available objects are:
* greenRectangle
* yellowRectangle
* blueRectangle

Example of available locations are:
* goalLocation
* location1
* location2
* location3

You can add new objects in the scene in VREP, make sure you put in the text field in the BT the name as it appears in the VREP's Scene Hierarchy (on the left)

The nodes have the following meanings:

|Name| Type|Description|
|---|---|---|
|IsRobotCloseTo (Object)|Condition| Returns Success if the robot is close to the object defined in the text field is close to the robot (closer than 0.2 m).
|IsObjectGrasped (Object) |Condition| Returns Success if the object defined in the text field is grasped.
|IsObjectAt (Object, Location)|Condition| Returns Success if the object is at location (e.g. IsObjectAt (greenRectangle, goalLocation)).
|IsPathToObjectCollisionFree (Object)|Condition| Returns Success if the robot is close to the object defined in the text field.
|MoveCloseTo (Object)|Action| Moves the robot close to the object defined in the text field.
|GraspObject (Object)|Action| Grasps the object defined in the text field.
|PutInFront(Object)|Action| Drops the currently grasped object.
|PutAside(Object)|Action| Place on the side the currently grasped object.

{: .tablelines}



Press Play to run the BT
Enjoy

NOTE: A BT must have the root node. It cannot have loose nodes (non-connected nodes).
