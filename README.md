# Obstacle-Avoiding Robot with Home Cleaning Properties

An Arduino-based autonomous mobile robot designed to navigate indoor environments, detect obstacles, and perform basic floor-cleaning operations using a rear-mounted broom attachment.

![Arduino Robotics](media/font_view.jpg)

<p align="center">
  <img src="media/top_view.jpg" alt="Top view of the robot" width="65%">
</p>

## Overview

This project explores the integration of embedded systems, ultrasonic sensing, motor control, and robotics for household automation.

The robot uses an HC-SR04 ultrasonic sensor to detect obstacles in its path. An Arduino microcontroller processes distance measurements and controls the robot's movement through a motor driver. A servo motor positions the ultrasonic sensor, while a broom attached to the rear of the chassis sweeps the floor as the robot moves.

## Key Features

- **Ultrasonic Obstacle Detection:** Measures the distance to nearby obstacles.
- **Autonomous Movement:** Uses Arduino-based control logic to move forward and respond to detected obstacles.
- **Servo-Controlled Sensor Positioning:** Positions the ultrasonic sensor using a servo motor.
- **Home Cleaning Mechanism:** Uses a rear-mounted broom attachment for basic floor sweeping.
- **Embedded System Integration:** Combines sensors, actuators, and motor control in a single robotic platform.

## Hardware Components

| Component | Function |
|---|---|
| Arduino | Main microcontroller |
| HC-SR04 Ultrasonic Sensor | Obstacle distance measurement |
| Servo Motor | Ultrasonic sensor positioning |
| Motor Controller | DC motor control |
| DC Motors | Robot movement |
| Wheels and Chassis | Mechanical structure |
| Broom Attachment | Floor sweeping |
| Batteries | Power supply |
| Connecting Wires | Electrical connections |

Detailed hardware information and Arduino pin assignments are available in [Hardware Documentation](hardware/components.md).

## System Architecture

The Arduino serves as the central controller, processing ultrasonic sensor measurements and coordinating the servo and motor operations.

```text
       HC-SR04 Sensor
              |
              v
       Arduino Controller
          /         \
         v           v
    Servo Motor   Motor Driver
                       |
                       v
                    DC Motors
                       |
                       v
                 Robot Movement

       Rear-mounted Broom
        Passive Sweeping
```

## Working Principle

1. The ultrasonic sensor sends ultrasonic pulses and measures the returning echo to estimate obstacle distance.
2. When the measured distance exceeds 15 cm, the robot moves forward.
3. When an obstacle is detected within the programmed 0–10 cm range, the robot stops.
4. The servo moves through predefined positions.
5. The robot performs a timed backward movement followed by a turning movement to change its direction.
6. The rear-mounted broom sweeps the floor while the robot moves.

**Implementation note:** The current control program does not take new distance measurements at each servo position. The 10–15 cm distance range is also not assigned a separate movement condition.

## Software and Tools

- Arduino IDE
- Arduino C/C++
- Arduino Servo Library
- Embedded Systems Programming

## Source Code

The Arduino implementation is available here:

[View Arduino Source Code](src/Obstacle_Avoiding_Robot_With_Home_Cleaning_Properties/Obstacle_Avoiding_Robot_With_Home_Cleaning_Properties.ino)

## Testing and Results

The robot was tested to evaluate ultrasonic obstacle detection, servo operation, and motor movement.

According to the project report, the sensor successfully detected obstacles, the servo operated as expected, and the motors provided sufficient movement for the robot's operation.

The evaluation was qualitative and did not include numerical performance benchmarks.

## Future Improvements

- Implement multi-directional obstacle measurement using the servo and ultrasonic sensor.
- Improve obstacle avoidance and navigation logic.
- Integrate an actuator for independent broom control.
- Improve sensor and motor-control performance.
- Explore a four-wheel configuration for improved stability and maneuverability.

## Project Demonstration

Watch the project demonstration:

[![Project Video](https://img.youtube.com/vi/EH0-cEbXnjc/0.jpg)](https://youtu.be/EH0-cEbXnjc)

[Watch on YouTube](https://youtu.be/EH0-cEbXnjc)

## Project Information

| Category | Details |
|---|---|
| Course | CSE461: Introduction to Robotics |
| Institution | BRAC University |
| Semester | Spring 2024 |
| Project Type | Group Project |
| Group | 02 |
| Lab Section | 08 |

## Contributors

This project was collaboratively developed by:

- Rwittik Sarker
- MD Rana Mustafa
- Yeasin Arafat
- Shuddha Sourav Prachi
- Pratima Dey Emu

## Acknowledgments

Developed as part of the CSE461 Introduction to Robotics course at BRAC University.

