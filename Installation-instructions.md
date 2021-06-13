## ROS 2 Foxy installieren (on Ubuntu 20.04 LTS)
https://docs.ros.org/en/foxy/Installation/Ubuntu-Install-Debians.html

## Install "rosdep"

`sudo apt install python3-rosdep` <br/>
`sudo rosdep init` <br/>
`rosdep update` <br/>

## Additional Dependencies

**Setup your computer to accept Gazebo packages from packages.osrfoundation.org:**

`sudo apt update` <br/>
`sudo apt install -y wget` <br/>
`sudo sh -c 'echo "deb http://packages.osrfoundation.org/gazebo/ubuntu-stable lsb_release -cs main" > /etc/apt/sources.list.d/gazebo-stable.list' ` <br/>
`wget https://packages.osrfoundation.org/gazebo.key -O - | sudo apt-key add -` <br/>


**Install all non-ROS dependencies of RMF packages:**

`sudo apt update && sudo apt install \` <br/>
` git cmake python3-vcstool curl \ `<br/>
` qt5-default \ `<br/>
` ignition-edifice \ `<br/>
` -y` <br/>

python3 -m pip install flask-socketio
sudo apt-get install python3-colcon*

`python3 -m pip install flask-socketio` <br/>
`sudo apt-get install python3-colcon*` <br/>


## Clone the repository

git clone https://github.com/flitzmo-hso/flitzmo_agv_control_system.git

