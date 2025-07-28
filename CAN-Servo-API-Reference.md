### node_id: uint8_t 
The ID that needs to be included in the TWIA message command for this motor to respond to

#### Notes:
- compile time constant
- Defined in [servo_info.h](https://github.com/Shane-Wood-TL/CAN_Servo/blob/TX_RXSDO_and_Reboot/01_Code/can_servo/include/servo_info.h)

<br>

### receive_all_id: uint8_t
All motors with this ID will respond to commands, can only get used for SET commands. Allows multiple motors settings to be changed at once, but still individually with [node_id](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#node_id-uint8_t)

#### Notes:
- compile time constant
- Defined in [servo_info.h](https://github.com/Shane-Wood-TL/CAN_Servo/blob/TX_RXSDO_and_Reboot/01_Code/can_servo/include/servo_info.h)

<br>

### version_major: uint8_t
The version X.0 of the servo firmware, where X is version_major and 0 is [version_minor](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#version_minor-uint8_t)

#### Notes:
- compile time constant
- Defined in [servo_info.h](https://github.com/Shane-Wood-TL/CAN_Servo/blob/TX_RXSDO_and_Reboot/01_Code/can_servo/include/servo_info.h)

<br>

### version_minor: uint8_t
The version 0.X of the servo firmware, where X is version_minor and 0 is [version_major](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#version_major-uint8_t)


#### Notes:
- compile time constant
- Defined in [servo_info.h](https://github.com/Shane-Wood-TL/CAN_Servo/blob/TX_RXSDO_and_Reboot/01_Code/can_servo/include/servo_info.h)

<br>

### WINDOW_SIZE: uint8_t
How many samples are taken for running average. This is used to determine overcurrent


#### Notes:
- compile time constant
- Defined in [running_average.h](https://github.com/Shane-Wood-TL/CAN_Servo/blob/TX_RXSDO_and_Reboot/01_Code/can_servo/include/supporting/running_average.h)

<br>

### ‎MAX_RAW_POSITION: uint16_t
The maximum value that can be obtained from the encoder 


#### Notes:
- compile time constant
- Defined in [read_position_task.h](https://github.com/Shane-Wood-TL/CAN_Servo/blob/TX_RXSDO_and_Reboot/01_Code/can_servo/include/tasks/read_position_task.h)
- Will be deprecated for a uint16_t so that if a larger value is detected it can be updated, along with commands to get /set this value  

<br>


### ‎MIN_RAW_POSITION: uint16_t
The minimum value that can be obtained from the encoder 


#### Notes:
- compile time constant
- Defined in [read_position_task.h](https://github.com/Shane-Wood-TL/CAN_Servo/blob/TX_RXSDO_and_Reboot/01_Code/can_servo/include/tasks/read_position_task.h)
- Will be deprecated for a uint16_t so that if a smaller value is detected it can be updated, along with commands to get /set this value  

<br>

