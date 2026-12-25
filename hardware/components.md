# Hardware Components

This document describes the hardware components used in the Obstacle-Avoiding Robot with Home Cleaning Properties.

## Components List

| Component | Function |
|---|---|
| Arduino | Main control unit |
| HC-SR04 Ultrasonic Sensor | Measures obstacle distance |
| Servo Motor | Positions the ultrasonic sensor |
| Motor Controller | Controls DC motor movement |
| DC Motors | Drives the robot |
| Wheels | Provides mobility |
| Chassis | Supports the robot structure |
| Broom Attachment | Performs basic floor sweeping |
| Batteries | Supplies electrical power |
| Connecting Wires | Electrical connections |

## Arduino Pin Configuration

| Arduino Pin | Connection |
|---|---|
| D4 | Left motor input 1 |
| D5 | Left motor input 2 |
| D6 | Right motor input 1 |
| D7 | Right motor input 2 |
| D8 | Ultrasonic Echo |
| D9 | Ultrasonic Trigger |
| D10 | Servo signal |

*Note: The pin assignments are taken from the Arduino source code. Verify the physical wiring against the assembled circuit before reproducing the project.*
