## Tools
The tools Traffic Editor, Gazebo and RViz were used for the map displayed within the panel. 
Gazebo is used to create a 3D model for the simulation of the application, RViz contains the routes of the simulation. RViz shows an overview of all defined routes of the robot. <br/> When submitting an order, the current section to be covered is highlighted in color.  RViz forms the 2D representation of a simulation. <br/>

### Traffic Editor
![traffic editor front](https://user-images.githubusercontent.com/80650241/123212743-75818380-d4c5-11eb-8581-f8a2b7e70385.png) <br/><br/><br/>
**launch Traffic Editor from terminal**<br/>
```bash
source /opt/ros/foxy/setup.bash 
source ~/colcon_workspace/install/setup.bash 
traffic-editor
```

<br/><br/>


### rViz

![rviz](https://user-images.githubusercontent.com/80650241/123213807-c180f800-d4c6-11eb-88dd-ce01f61a7b1e.png)

<br/><br/><br/>
**launch rViz from terminal**<br/>
```bash
hier der launch befehl
```
_**//Hier kommen noch Projektbilder**_
<br/><br/>


### Gazebo 
![gazebo front](https://user-images.githubusercontent.com/80650241/123213345-31db4980-d4c6-11eb-8a40-68d88645193c.png)<br/><br/><br/>
**launch Gazebo from terminal**<br/>
```bash
hier der launch befehl
```
_**//Hier kommen noch Projektbilder**_

<br/><br/><br/>
## Map
The map was created within the RMF Traffic Editor. Here, maps can be loaded within the Traffic Editor and important orientation points can be defined on the map (e.g. walls, doors, charging points, parking points, uni / bidirectional routes).<br/>
The map can then be converted into components from RViz and Gazebo using the "building_map_generator" functionality from RMF.<br/>
More information about simulations within RMF and the use of the Traffic Editor can be found in the [RMF documentation.](https://osrf.github.io/ros2multirobotbook/traffic-editor.html)<br/>

_**//Hier kommen noch Projektbilder**_

