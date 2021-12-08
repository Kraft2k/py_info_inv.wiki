# Set Up Catkin workspace

We use catkin build instead of catkin_make. Please install the following:

sudo apt-get install python3-wstool python3-rosinstall-generator python3-catkin-lint python3-pip python3-catkin-tools

pip3 install osrf-pycommon

### Then, initialize the catkin workspace:

mkdir -p ~/catkin_ws/src

cd ~/catkin_ws

catkin init

# Dependencies installation

### Install mavros and mavlink from source:

cd ~/catkin_ws

wstool init ~/catkin_ws/src

rosinstall_generator --upstream mavros | tee /tmp/mavros.rosinstall

rosinstall_generator mavlink | tee -a /tmp/mavros.rosinstall

wstool merge -t src /tmp/mavros.rosinstall

wstool update -t src

rosdep install --from-paths src --ignore-src --rosdistro `echo $ROS_DISTRO` -y

catkin build

Add a line to end of ~/.bashrc by running the following command:

echo "source ~/catkin_ws/devel/setup.bash" >> ~/.bashrc

update global variables

source ~/.bashrc
