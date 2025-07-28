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
 
### ‎t_config: twai_timing_config_t
The CAN bus speed


#### Notes:
- compile time constant
- Defined in [can_bus_task.cpp, line 7](https://github.com/Shane-Wood-TL/CAN_Servo/blob/efb3e8d0e680e1465407573305fe75d60644f67e/01_Code/can_servo/main/tasks/can_bus_task.cpp#L7C18-L7C47)
- Will be deprecated for a macro that allows for the changing of baud rate without needing to enter a source file

<br>



### ‎motor_speed: int16_t
The current motor speed


#### Notes:
- Protected by motor_speed_mutex
- Defined in [main.cpp](https://github.com/Shane-Wood-TL/CAN_Servo/blob/TX_RXSDO_and_Reboot/01_Code/can_servo/main/main.cpp)

<br>

### ‎motor_status: uint8_t
The current motor status <br>
Current options for this are: OVERTEMP, OVERCURRENT, AWAKE, SLEEP, ERROR


#### Notes:
- Protected by motor_status_mutex
- Defined in [main.cpp](https://github.com/Shane-Wood-TL/CAN_Servo/blob/TX_RXSDO_and_Reboot/01_Code/can_servo/main/main.cpp)
- Enum for values defined in [all_includes.h](https://github.com/Shane-Wood-TL/CAN_Servo/blob/TX_RXSDO_and_Reboot/01_Code/can_servo/include/all_includes.h)

<br>

### ‎motor_mode: uint8_t
The current motor status <br>
Current options for this are: POSITION_CONTROL, VELOCITY_CONTROL


#### Notes:
- Protected by motor_status_mutex
- Defined in [main.cpp](https://github.com/Shane-Wood-TL/CAN_Servo/blob/TX_RXSDO_and_Reboot/01_Code/can_servo/main/main.cpp)
- Enum for values defined in [all_includes.h](https://github.com/Shane-Wood-TL/CAN_Servo/blob/TX_RXSDO_and_Reboot/01_Code/can_servo/include/all_includes.h)

<br>

### ‎last_current_draw: float
The last measured current draw


#### Notes:
- Protected by current_mutex
- Defined in [main.cpp](https://github.com/Shane-Wood-TL/CAN_Servo/blob/TX_RXSDO_and_Reboot/01_Code/can_servo/main/main.cpp)

<br>

### ‎max_current_draw: float
The maximum current draw detected since startup


#### Notes:
- Protected by current_mutex
- Defined in [main.cpp](https://github.com/Shane-Wood-TL/CAN_Servo/blob/TX_RXSDO_and_Reboot/01_Code/can_servo/main/main.cpp)

<br>

### ‎current_limit_value: float
The maximum current draw that is allowed


#### Notes:
- Protected by current_mutex
- Defined in [main.cpp](https://github.com/Shane-Wood-TL/CAN_Servo/blob/TX_RXSDO_and_Reboot/01_Code/can_servo/main/main.cpp)

<br>


### ‎last_motor_temperature: float
The last measured motor temperature


#### Notes:
- Protected by temperature_mutex
- Defined in [main.cpp](https://github.com/Shane-Wood-TL/CAN_Servo/blob/TX_RXSDO_and_Reboot/01_Code/can_servo/main/main.cpp)

<br>

### ‎max_motor_temperature: float
The maximum motor temperature measured since startup


#### Notes:
- Protected by temperature_mutex
- Defined in [main.cpp](https://github.com/Shane-Wood-TL/CAN_Servo/blob/TX_RXSDO_and_Reboot/01_Code/can_servo/main/main.cpp)

<br>

### ‎motor_temperature_limit: float
The maximum motor temperature that is allowed


#### Notes:
- Protected by temperature_mutex
- Defined in [main.cpp](https://github.com/Shane-Wood-TL/CAN_Servo/blob/TX_RXSDO_and_Reboot/01_Code/can_servo/main/main.cpp)

<br>

### ‎motor_offset_value: float
The motors angle offset in degrees <br>
Current + offset_value = target_value; 


#### Notes:
- Protected by motor_offset_mutex
- Defined in [main.cpp](https://github.com/Shane-Wood-TL/CAN_Servo/blob/TX_RXSDO_and_Reboot/01_Code/can_servo/main/main.cpp)

<br>

### ‎target_angle: float
The target angle that the motor will go to in position mode


#### Notes:
- Protected by target_angle_velocity_mutex
- Defined in [main.cpp](https://github.com/Shane-Wood-TL/CAN_Servo/blob/TX_RXSDO_and_Reboot/01_Code/can_servo/main/main.cpp)

<br>

### ‎target_velocity: float
The target velocity that the motor will go to in velocity mode


#### Notes:
- Protected by target_angle_velocity_mutex
- Defined in [main.cpp](https://github.com/Shane-Wood-TL/CAN_Servo/blob/TX_RXSDO_and_Reboot/01_Code/can_servo/main/main.cpp)

<br>

### ‎current_angle: float
The servo's current angle

#### Notes:
- Protected by current_angle_velocity_mutex
- Defined in [main.cpp](https://github.com/Shane-Wood-TL/CAN_Servo/blob/TX_RXSDO_and_Reboot/01_Code/can_servo/main/main.cpp)

<br>

### ‎current_velocity: float
The servo's current velocity

#### Notes:
- Protected by current_angle_velocity_mutex
- Defined in [main.cpp](https://github.com/Shane-Wood-TL/CAN_Servo/blob/TX_RXSDO_and_Reboot/01_Code/can_servo/main/main.cpp)

<br>

### ‎pid_P : float
The PID loops proportional gain

#### Notes:
- Protected by PID_values_mutex
- Defined in [main.cpp](https://github.com/Shane-Wood-TL/CAN_Servo/blob/TX_RXSDO_and_Reboot/01_Code/can_servo/main/main.cpp)

<br>

### ‎pid_I : float
The PID loops integral gain

#### Notes:
- Protected by PID_values_mutex
- Defined in [main.cpp](https://github.com/Shane-Wood-TL/CAN_Servo/blob/TX_RXSDO_and_Reboot/01_Code/can_servo/main/main.cpp)

<br>

### ‎pid_D : float
The PID loops derivative gain

#### Notes:
- Protected by PID_values_mutex
- Defined in [main.cpp](https://github.com/Shane-Wood-TL/CAN_Servo/blob/TX_RXSDO_and_Reboot/01_Code/can_servo/main/main.cpp)

<br>

### ‎led_r : float
The red value of the onboard LED

#### Notes:
- Protected by LED_RGB_values_mutex
- Defined in [main.cpp](https://github.com/Shane-Wood-TL/CAN_Servo/blob/TX_RXSDO_and_Reboot/01_Code/can_servo/main/main.cpp)

<br>

### ‎led_g : float
The green value of the onboard LED

#### Notes:
- Protected by LED_RGB_values_mutex
- Defined in [main.cpp](https://github.com/Shane-Wood-TL/CAN_Servo/blob/TX_RXSDO_and_Reboot/01_Code/can_servo/main/main.cpp)

<br>

### ‎led_b : float
The blue value of the onboard LED

#### Notes:
- Protected by LED_RGB_values_mutex
- Defined in [main.cpp](https://github.com/Shane-Wood-TL/CAN_Servo/blob/TX_RXSDO_and_Reboot/01_Code/can_servo/main/main.cpp)

<br>


