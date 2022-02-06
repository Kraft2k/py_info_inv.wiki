ssh ubuntu@192.168.0.108(109)

source .bashrc

ros2 launch rover_bringup camera_sensors.launch.py


On DeskTop:

source .bashrc

ros2 run ros2_camera_publish image_subscriber

On Rover:

*****

ros2 run sensors distance_publisher

ros2 run sensors distance_subscriber

****

ros2 run sensors distance_publisher

ros2 run hardware_control hold_distance

ros2 launch teleop_twist_joy teleop-launch.py joy_config:='ps4' joy_dev:='dev/input/js0'


