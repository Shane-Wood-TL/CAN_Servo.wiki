# Setup
Below is a list of things that should be changed before flashing firmware to a board:
- receive all node id
- node id
- BAUD rate

These 3 attributes are all located in [servo_info.h](https://github.com/Shane-Wood-TL/CAN_Servo/blob/main/01_Code/can_servo/include/servo_info.h). Only uncomment one of the CAN speeds or the higher speed will be selected for the driver.
