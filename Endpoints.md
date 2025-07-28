# Endpoints
## To be used with TXSDO and RXSDO to change / get values for the servo, some of these do not have a direct command, while others do.
A breakdown of these can be found in [endpoints.h](https://github.com/Shane-Wood-TL/CAN_Servo/blob/TX_RXSDO_and_Reboot/01_Code/can_servo/include/endpoints.h)

The data structure for these looks like the following
|Target Endpoint (1)| Data to send / receive (0-4)|
|-----|----|

Some values (if they are read only, as specified by READ) can only be acquired, while others can be read and written to (READ_WRITE).

## Endpoint IDs
| Endpoint ID | Name                                | Length | Access      |
| -- | ----------------------------------- | ------ | ----------- |
| 0  | [node_id](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#node_id-uint8_t)                 | 1      | READ        |
| 1  | [receive_all_id](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#receive_all_id-uint8_t)              | 1      | READ        |
| 2  | [version_major](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#version_major-uint8_t)            | 1      | READ        |
| 3  | [version_minor](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#version_minor-uint8_t)            | 1      | READ        |
| 4  | [motor_status](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#motor_status-uint8_t)            | 1      | READ\_WRITE |
| 5  | [motor_mode](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#motor_mode-uint8_t)               | 1      | READ\_WRITE |
| 6  | [last_current_draw](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#last_current_draw-float)       | 4      | READ        |
| 7  | [max_current_draw](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#max_current_draw-float)        | 4      | READ\_WRITE |
| 8  | [current_limit_value](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#current_limit_value-float)     | 4      | READ\_WRITE |
| 9  | [last_motor_temperature](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#last_motor_temperature-float)  | 4      | READ        |
| 10 | [max_motor_temperature](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#max_motor_temperature-float)   | 4      | READ\_WRITE |
| 11 | [motor_temperature_limit](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#motor_temperature_limit-float)  | 4      | READ\_WRITE |
| 12 | [motor_offset_value](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#motor_offset_value-float)      | 4      | READ\_WRITE |
| 13 | [target_angle](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#target_angle-float)           | 4      | READ\_WRITE |
| 14 | [target_velocity](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#target_velocity-float)          | 4      | READ\_WRITE |
| 15 | [current_angle](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#current_angle-float)           | 4      | READ        |
| 16 | [current_velocity](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#current_velocity-float)        | 4      | READ        |
| 17 | [pid_P](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#pid_p-float)                   | 4      | READ\_WRITE |
| 18 | [pid_I](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#pid_i-float)                 | 4      | READ\_WRITE |
| 19 | [pid_D](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#pid_d-float)                    | 4      | READ\_WRITE |
| 20 | [led_r](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#led_r-float)                  | 1      | READ\_WRITE |
| 21 | [led_g](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#led_g-float)                   | 1      | READ\_WRITE |
| 22 | [led_b](https://github.com/Shane-Wood-TL/CAN_Servo/wiki/CAN-Servo-API-Reference#led_b-float)                    | 1      | READ\_WRITE |

