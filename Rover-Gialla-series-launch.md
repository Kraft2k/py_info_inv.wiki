ssh ubuntu@192.168.0.108(109)

source .bashrc

ros2 launch rover_bringup camera_sensors.launch.py

ros2 run sensors distance_publisher



On DeskTop:

source .bashrc

ros2 run ros2_camera_publish image_subscriber