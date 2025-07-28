# CAN Protocol

## Overview

|CMD ID   | Name       | Direction     | Signals (Length)  | 
|---------|------------|---------------|-------------------|
|0x000    | GET_INFO   | Servo -> Host | [version_major](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#version_major-uint8_t) (1) <br> [version_minor](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#version_minor-uint8_t) (1) <br> [node_id](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#node_id-uint8_t) (1) <br> [receive_all_id](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#receive_all_id-uint8_t) (1)|
|0x001    | REBOOT     | Host -> Servo |None |
|0x002    | SET_MODE   | Host -> Servo | [motor_mode](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#motor_mode-uint8_t) (1) <br> [motor_status](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#motor_status-uint8_t)(1)|
|0x004    | GET_MODE   | Servo -> Host | [motor_mode](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#motor_mode-uint8_t) (1) <br> [motor_status](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#motor_status-uint8_t)(1)| |
|0x006    | GET_POSITION_VELOCITY| Servo -> Host | [current_angle](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#current_angle-float) (4) <br> [current_velocity](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#current_velocity-float) (4)|
|0x008    | GET_CURRENT_DRAW | Servo -> Host | [last_current_draw](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#last_current_draw-float) (4)|
|0x00A    | GET_TEMPERATURE| Servo -> Host | [last_motor_temperature](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#last_motor_temperature-float) (4) |
|0x00C    | SET_GOAL_POSITION_VELOCITY | Host -> Servo | If in Position control: [target_angle](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#target_angle-float) (4) <br> If in Velocity Control: [target_velocity](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#target_velocity-float) (4) |
|0x00E    | SET_OFFSET| Host -> Servo | [motor_offset_value](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#motor_offset_value-float) (4)|
|0x010    | SET_CURRENT_LIMIT | Host -> Servo | [current_limit_value](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#current_limit_value-float) (4)|
|0x012    | SET_TEMPERATURE_LIMIT | Host -> Servo | [motor_temperature_limit](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#motor_temperature_limit-float) (4) |
|0x014    | SET_LED_COMMAND | Host -> Servo | [led_r](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#led_r-float) (1) <br> [led_g](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#led_g-float) (1) <br> [led_b](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#led_b-float) (1) |
|0x016    | SET_PID_COMMAND | Host -> Servo | pid_message_type (1) <br> If PID_MESSAGE_P: [pid_P](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#pid_p-float) (4) <br> If PID_MESSAGE_I: [pid_I](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#pid_i-float) (4) <br> If PID_MESSAGE_D: [pid_D](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#pid_d-float) (4) <br>|
|0x018    | RXSDO | Host -> Servo | [Endpoint_ID](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/Endpoints#endpoint-ids) (1) <br> Values(0 to 4)|
|0x01E    | TXSDO | Servo -> Host | [Endpoint_ID](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/Endpoints#endpoint-ids) (1) <br> Values(0 to 4)|




---

# Messages
## GET_INFO
- Command ID: 0x000
- Direction: Servo -> Host

| Start Byte  | Name       | Type     | Description  | 
|---------|------------|---------------|-------------------|
| 0 | [version_major](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#version_major-uint8_t) | uint8_t | Major number of current firmware version X.0 |
|1|[version_minor](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#version_minor-uint8_t)|uint8_t|Minor number of current firmware version 0.X|
|2|[node_id](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#node_id-uint8_t)|uint8_t|The servo's own ID|
|3|[receive_all_id](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#receive_all_id-uint8_t)|uint8_t|The servo's alternate ID|

---

## REBOOT  
- Command ID: 0x001  
- Direction: Host -> Servo  

| Start Byte | Name | Type | Description |
|------------|------|------|-------------|
| *None*     | *None* | *None* | No data payload |

---

## SET_MODE  
- Command ID: 0x002  
- Direction: Host -> Servo  

| Start Byte | Name        | Type     | Description                                |
|------------|-------------|----------|--------------------------------------------|
| 0          | [motor_mode](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#motor_mode-uint8_t)  | uint8_t  | Motor control mode: POSITION_CONTROL, VELOCITY_CONTROL|
| 1          | [motor_status](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#motor_status-uint8_t)| uint8_t  | Current motor status: OVERTEMP, OVERCURRENT, AWAKE, SLEEP, ERROR     |

---

## GET_MODE  
- Command ID: 0x004  
- Direction: Servo -> Host  

| Start Byte | Name        | Type     | Description                                |
|------------|-------------|----------|--------------------------------------------|
| 0          | [motor_mode](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#motor_mode-uint8_t) | uint8_t  | Motor control mode: POSITION_CONTROL, VELOCITY_CONTROL                   |
| 1          | [motor_status](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#motor_status-uint8_t)| uint8_t  | Current motor status: OVERTEMP, OVERCURRENT, AWAKE, SLEEP, ERROR                               |

---

## GET_POSITION_VELOCITY  
- Command ID: 0x006  
- Direction: Servo -> Host  

| Start Byte | Name             | Type     | Description                      |
|------------|------------------|----------|----------------------------------|
| 0          | [current_angle](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#current_angle-float)    | float32  | Current angle in degrees |
| 4          | [current_velocity](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#current_velocity-float) | float32  | Current velocity                 |

---

## GET_CURRENT_DRAW  
- Command ID: 0x008  
- Direction: Servo -> Host  

| Start Byte | Name             | Type     | Description              |
|------------|------------------|----------|--------------------------|
| 0          | [last_current_draw](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#last_current_draw-float)| float32  | Most recent current draw |

---

## GET_TEMPERATURE  
- Command ID: 0x00A  
- Direction: Servo -> Host  

| Start Byte | Name                  | Type     | Description                     |
|------------|-----------------------|----------|---------------------------------|
| 0          | [last_motor_temperature](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#last_motor_temperature-float)| float32  | Most recent motor temperature |

---

## SET_GOAL_POSITION_VELOCITY  
- Command ID: 0x00C  
- Direction: Host -> Servo  

| Start Byte | Name           | Type     | Description                                 |
|------------|----------------|----------|---------------------------------------------|
| 0          | [target_angle](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#target_angle-float)   | float32  | Desired position (only in position mode)    |
| 0          | [target_velocity](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#target_velocity-float)| float32  | Desired velocity (only in velocity mode)    |

---

## SET_OFFSET  
- Command ID: 0x00E  
- Direction: Host -> Servo  

| Start Byte | Name              | Type     | Description               |
|------------|-------------------|----------|---------------------------|
| 0          | [motor_offset_value](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#motor_offset_value-float)| float32  | Offset to calibrate motor output angle  |

---

## SET_CURRENT_LIMIT  
- Command ID: 0x010  
- Direction: Host -> Servo  

| Start Byte | Name               | Type     | Description             |
|------------|--------------------|----------|-------------------------|
| 0          | [current_limit_value](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#current_limit_value-float)| float32  | Max allowable current   |

---

## SET_TEMPERATURE_LIMIT  
- Command ID: 0x012  
- Direction: Host -> Servo  

| Start Byte | Name                   | Type     | Description                    |
|------------|------------------------|----------|--------------------------------|
| 0          | [motor_temperature_limit](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#motor_temperature_limit-float)| float32  | Max allowable motor temperature |

---

## SET_LED_COMMAND  
- Command ID: 0x014  
- Direction: Host -> Servo  

| Start Byte | Name  | Type    | Description             |
|------------|-------|---------|-------------------------|
| 0          | [led_r](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#led_r-float) | uint8_t | Red intensity (0–255)   |
| 1          | [led_g](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#led_g-float) | uint8_t | Green intensity (0–255) |
| 2          | [led_b](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#led_b-float) | uint8_t | Blue intensity (0–255)  |

---

## SET_PID_COMMAND  
- Command ID: 0x016  
- Direction: Host -> Servo  

| Start Byte | Name              | Type     | Description                                  |
|------------|-------------------|----------|----------------------------------------------|
| 0          | pid_message_type  | uint8_t  | Type of PID setting (P, I, or D), PID_MESSAGE_P, PID_MESSAGE_I, PID_MESSAGE_D          |
| 1          | [pid_P](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#pid_p-float) / [pid_I](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#pid_i-float) / [pid_D](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#pid_d-float) | float32 | Value of respective PID gain (based on type) |

---

## RXSDO  
- Command ID: 0x018  
- Direction: Host -> Servo  

| Start Byte | Name        | Type             | Description                            |
|------------|-------------|------------------|----------------------------------------|
| 0          | [Endpoint_ID](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/Endpoints#endpoint-ids) | uint8_t          | Target endpoint ID                     |
| 1–4        | Values      | uint8_t[0–4]     | Optional payload values (0 to 4 bytes) |

---

## TXSDO  
- Command ID: 0x01E  
- Direction: Servo -> Host  

| Start Byte | Name        | Type             | Description                            |
|------------|-------------|------------------|----------------------------------------|
| 0          | [Endpoint_ID](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/Endpoints#endpoint-ids)| uint8_t          | Source endpoint ID                     |
| 1–4        | Values      | uint8_t[0–4]     | Optional payload values (0 to 4 bytes) |

