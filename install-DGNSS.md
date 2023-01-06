sudo apt install libusb-1.0-0-dev


cd ros2_ws/src/


git clone https://github.com/aussierobots/ublox_dgnss.git

cd ..


colcon build --packages-up-to ublox_dgnss

