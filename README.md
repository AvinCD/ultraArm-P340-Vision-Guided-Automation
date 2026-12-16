# M.I.L.O.
# Manipulation Intelligence and Logistics Operator
ultraArm P340 | Vision-Guided Robotic Automation 

`Robotics` `Computer Vision` `Industrial Automation` `Python` `YOLO11`

**Project Status: Active Development**

## Overview

This project focuses on the development of a vision-guided robotic automation system using the Elephant Robotics ultraArm P340. The system aims to integrate robotic manipulation, computer vision, suction-based gripping and conveyor automation into a unified pick-and-place solution.

## Project Objectives

- Develop reliable robotic motion and end-effector control.
- Implement automated pick-and-place operations.
- Integrate real-time object detection using YOLO11.
- Establish camera-to-robot coordinate transformation.
- Enable intelligent object sorting and conveyor synchronisation.
- Evaluate system accuracy, repeatability and operational performance.

## System Architecture

Camera → Object Detection → Coordinate Transformation → Motion Control → Robotic Manipulation

## Hardware and Software

| Component | Specification |
|---|---|
| Robotic arm | Elephant Robotics ultraArm P340 |
| End effector | Suction gripper |
| Communication | USB Serial |
| Operating system | Ubuntu Linux |
| Programming language | Python |
| Robot SDK | pymycobot |
| Object detection | YOLO11 (planned) |
| Image processing | OpenCV (planned) |
| Conveyor | Integration planned |

## Development Roadmap

- [x] Robot communication and SDK configuration
- [x] Suction gripper hardware integration
- [x] Suction ON/OFF control
- [ ] Cartesian coordinate control
- [ ] Automated pick-and-place
- [ ] Conveyor integration
- [ ] Real-time object detection
- [ ] Camera-to-robot calibration
- [ ] Vision-guided robotic manipulation
- [ ] Autonomous object sorting
- [ ] Performance evaluation

## Current Progress

### Phase 01 — Hardware and Communication

Successfully established USB serial communication with the ultraArm P340 using the pymycobot Python SDK.

### Phase 02 — End-Effector Integration

Established physical connectivity between the robot controller and suction pump. Successfully tested software-controlled suction activation and deactivation through the GPIO interface.

## Milestone v0.3.0 – Automated Pick and Place

**Status: Successfully tested on physical hardware**

The ultraArm P340 successfully performed an automated object manipulation sequence using Cartesian motion, joint control and suction actuation.

### Completed Development
- [x] Physical picking position calibration
- [x] Automated suction activation and deactivation
- [x] Object pickup and lifting
- [x] Positive 90-degree base rotation
- [x] Object release
- [x] Return to home position

### Calibrated Parameters

| Parameter | Value |
|---|---|
| Home coordinates | [235.55, 0, 130, 0] |
| Picking coordinates | [235.55, 0, 85, 0] |
| Vertical displacement | 45 mm |
| Base rotation | +90° |
| Suction activation | GPIO 0 |
| Suction deactivation | GPIO 1 |

### Next Development Phase
- [ ] Continuous pick-and-place cycles
- [ ] Reliable motion completion monitoring
- [ ] Conveyor system integration
- [ ] YOLO11 object detection
- [ ] Camera-to-robot calibration
- [ ] Autonomous vision-guided sorting

The current prototype uses predefined coordinates and timed motion sequences. Vision-based automation will be introduced in subsequent development phases.

## Future Development

The project will progressively incorporate computer vision, spatial calibration, autonomous decision-making and industrial workflow automation.

## Documentation

Technical documentation, source code, hardware configurations, experimental results and demonstration videos will be added throughout the development process.

## Acknowledgements

- Elephant Robotics
- Ultralytics
- OpenCV
