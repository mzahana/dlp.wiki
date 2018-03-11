The DLP package provides ROS interface for a multi-quadrotor simulation environment in Gazebo. The quadrotor flight control is based on [PX4 firmware](https://github.com/PX4/Firmware), which is easily interfaced to ROS using [MAVROS](http://wiki.ros.org/mavros). This package is tested with **ROS Kinetic** on **Ubuntu 16.04LTS**.

**NOTE**: For multi-drone simulation, a good PC is needed as the simulation requires a lot of resources.

# Setup
**NOTE**: It is assumed that the DLP package is not installed as it is included in the following steps.

* Install [ROS Kinetic](http://wiki.ros.org/kinetic/Installation/Ubuntu) on Ubuntu 16.04
* Install package building tools
```bash
sudo apt-get install python-catkin-tools python-rosinstall-generator -y
```
* Install MAVROS using ```apt-get``` as described [here](https://github.com/mavlink/mavros/blob/master/mavros/README.md#installation). Follow the [binary installation](https://github.com/mavlink/mavros/blob/master/mavros/README.md#binary-installation-deb) procedure. Basically, you execute the following steps
```bash
sudo apt-get install ros-kinetic-mavros ros-kinetic-mavros-extras
```
 install GeographicLib datasets by running the ```install_geographiclib_datasets.sh``` script
```bash
wget https://raw.githubusercontent.com/mavlink/mavros/master/mavros/scripts/install_geographiclib_datasets.sh
```
and run the script:
```bash
sudo bash ./install_geographiclib_datasets.sh
```
* Install [PX4 environment](https://dev.px4.io/en/setup/dev_env_linux.html). Use the script mentioned in **Gazebo with ROS** section. This step will prepare the PX4 simulation environment and will create ```~/catkin_ws/```.

* Clone the DLP package inside ```~/catkin_ws/src/``` folder.
```bash
cd ~/catkin_ws/src
git clone https://github.com/mzahana/dlp.git
cd cd ~/catkin_ws/
```
* Install the GLPK library as mentioned  in the [stand-alone](https://github.com/mzahana/dlp/wiki/Stand-alone-Setup) setup page of this Wiki.

* Compile your ```catkin_ws```
```bash
cd ~/catkin_ws/
catkin build
```

Done!
