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
mkdir -p ~/rmf_ws
```

### Backend
```bash
cd ~/rmf_ws
git clone https://github.com/flitzmo-hso/flitzmo_agv_control_system.git
```

### Frontend
```bash
cd ~/rmf_ws
git clone https://github.com/flitzmo-hso/Leitsteuerung_Panel.git
```

### Folder structure


--------> hier muss noch die Ordnerstruktur rein