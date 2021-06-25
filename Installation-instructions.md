## Preface

The following steps are designed to fundamentally set up the application. To do this, it is necessary to carry out all steps in the order shown. It is also a good idea to run the code line by line. This is primarily used to creep in errors during the installation process, but in most cases it is not absolutely necessary.
<br/>
> Note: Make sure in advance that the correct Ubuntu version has been selected on the installation page. The system was developed and tested under  the "foxy" version. <br/><br/>
> ![grafik](https://user-images.githubusercontent.com/80692622/123375955-f4d88b00-d589-11eb-9b78-188402a478cd.png)

<br/><br/>


### ROS 2 Foxy installieren (on Ubuntu 20.04 LTS)
https://docs.ros.org/en/foxy/Installation/Ubuntu-Install-Debians.html

### Install "rosdep"

```bash
sudo apt install python3-rosdep
sudo rosdep init
rosdep update
```

### Additional Dependencies

**Setup your computer to accept Gazebo packages from packages.osrfoundation.org:**

```bash
sudo apt update
sudo apt install -y wget
sudo sh -c 'echo "deb http://packages.osrfoundation.org/gazebo/ubuntu-stable `lsb_release -cs` main" > /etc/apt/sources.list.d/gazebo-stable.list'
wget https://packages.osrfoundation.org/gazebo.key -O - | sudo apt-key add -
```



**Install all non-ROS dependencies of RMF packages:**

```bash
sudo apt update && sudo apt install \
  git cmake python3-vcstool curl \
  qt5-default \
  ignition-edifice \
  -y
python3 -m pip install flask-socketio
sudo apt-get install python3-colcon*
```


### Clone the repository

### install Github
```bash
sudo apt install git
```

### creating a folder
```bash
mkdir -p ~/Flitzmo_Leitsteuerung
```

### Backend
```bash
cd ~/Flitzmo_Leitsteuerung
git clone https://github.com/flitzmo-hso/flitzmo_agv_control_system.git
```

### Frontend
```bash
cd ~/Flitzmo_Leitsteuerung
git clone https://github.com/flitzmo-hso/Leitsteuerung_Panel.git
```

### Folder structure

A certain folder structure is required to start the application in order to be able to execute the scripts.
To do this, the scripts included in the repository (startAll.sh, ...) must be placed in the "Flitzmo_Leitsteuerung" folder that has just been created. The folder structure should then look like this:

> **Flitzmo_Leitsteuerung** <br/>
> **-- flitzmo_agv_control_system**<br/>
> -------> startAll.sh <br/>
> -------> startAPI.sh <br/>
> -------> startPanel.sh <br/>
> **-- Leitsteuerung_Panel** <br/>

#### different possibilities to start the application in whole or in part

startAll.sh : starts the application with all background activities <br/>
startApi.sh : calls Gazebo, ROS, flask server and database collections <br/>
startPanel.sh : calls the React Panel and sets the session ID </br>

#### Run the scripts
- open a terminal <br/>
- Navigate to the "Flitzmo_Leisteuerung" Folder. <br/>
- Then execute the following command:

```bash
bash startAll.sh
```

Now all the dependencies required by the system are started and the panel can be called up under localhost.


### Troubleshooting:

If you want to execute a ros2 command and the command is not found, it may be necessary to initialize it first. To do this, enter the following commands in a terminal:

```bash
source /opt/ros/foxy/setup.bash 
source ~/rmf_ws/install/setup.bash 
```
