# Multi-Sensor Data Fusion and Trajectory Tracking for Unmanned Ground Vehicle (UGV)

Autonomous ground vehicle platform integrating camera, LiDAR, and GPS sensors for real-time perception, lane following, and obstacle avoidance — developed as a multidisciplinary capstone project at SRM Institute of Science and Technology.

---

## Demo

📹 *Add demo video link here (YouTube / Google Drive)*  
📸 *Add photos of the physical UGV platform here*

---

## Overview

This project implements a full autonomy stack for an Unmanned Ground Vehicle, combining multi-sensor data fusion with trajectory tracking algorithms to enable reliable navigation in real-world environments.

The system addresses a core limitation of single-sensor approaches: no one sensor provides complete environmental coverage. By fusing camera, LiDAR, and GPS data, the vehicle achieves more accurate localization, robust object detection with depth estimation, and adaptive lane following — all in real time.

---

## Key Capabilities

- **Sensor Fusion:** Camera and GPS data fused for improved localization; LiDAR point clouds projected into 2D image space and associated with camera-detected objects to provide depth estimation  
- **Object Detection:** Real-time detection using YOLOv8 with LiDAR-camera fusion for accurate depth-aware obstacle identification  
- **Lane Following:** Autonomous lane detection and steering angle computation via Python \+ OpenCV; control signals dispatched through ROS over serial communication  
- **Object Avoidance:** Dynamic path planning with real-time re-routing around detected obstacles while maintaining trajectory continuity  
- **Data Logging:** Automated CSV logging of visual features (corner detection via Shi-Tomasi), mean color/grayscale values, and GPS coordinates per frame

---

## System Architecture

┌─────────────────────────────────────────────────────┐

│                   Sensor Layer                      │

│   Camera (OpenCV)   LiDAR (Point Cloud)   GPS/GNSS  │

└────────────┬────────────────┬────────────────┬──────┘

             │                │                │

             ▼                ▼                ▼

┌─────────────────────────────────────────────────────┐

│                  Fusion Layer                       │

│  Shi-Tomasi Corner Detection | LiDAR-to-2D Proj.   │

│  Object-Depth Association    | GPS Feature Merge    │

└────────────────────────┬────────────────────────────┘

                         │

                         ▼

┌─────────────────────────────────────────────────────┐

│               Perception & Planning                 │

│   YOLOv8 Object Detection   Lane Detection (Python) │

│   Trajectory Tracking       Dynamic Path Planning   │

└────────────────────────┬────────────────────────────┘

                         │

                         ▼

┌─────────────────────────────────────────────────────┐

│                  Control Layer                      │

│        ROS | Serial Communication | Arduino         │

│           Steering Angle Computation                │

└─────────────────────────────────────────────────────┘

---

## Tech Stack

| Layer | Tools / Libraries |
| :---- | :---- |
| Computing Platform | Jetson Orin Nano |
| Middleware | ROS / ROS2 |
| Computer Vision | Python, OpenCV, YOLOv8 |
| Sensor Interfaces | LiDAR driver, Camera, Arduino (GPS serial) |
| Data Logging | CSV (features \+ GPS coordinates) |
| Simulation | Gazebo, RViz |
| Languages | Python, C++ |

---

## Results

**Sensor Fusion**

- Fusing camera and GPS data significantly improved vehicle localization accuracy by compensating for the individual limitations of each sensor  
- Multi-sensor integration increased system redundancy and robustness against individual sensor failures

**Lane Following**

- Developed lane detection algorithm demonstrated reliable tracking across varying road and lighting conditions  
- Steering angle computation via lane geometry reduced lane departure incidents and improved driving stability  
- Algorithm showed adaptability to changes in lane markings, road curvature, and environmental conditions

**Object Avoidance**

- Real-time obstacle detection and avoidance reduced collision risk during autonomous navigation  
- Dynamic path re-planning enabled smooth continuous motion through complex environments

---

## Repository Structure

ugv-multisensor-fusion/

├── src/

│   ├── fusion/

│   │   ├── camera\_gps\_fusion.py       \# Camera \+ GPS feature logging

│   │   ├── lidar\_camera\_fusion.py     \# LiDAR point cloud → 2D projection

│   │   └── depth\_association.py       \# Object-depth association

│   ├── perception/

│   │   ├── lane\_detection.py          \# Lane detection \+ steering angle

│   │   ├── object\_detection.py        \# YOLOv8 inference pipeline

│   │   └── obstacle\_avoidance.py      \# Dynamic path planning

│   ├── control/

│   │   └── ros\_serial\_bridge.py       \# ROS ↔ Arduino serial interface

│   └── utils/

│       └── data\_logger.py             \# CSV feature \+ GPS logging

├── config/

│   └── sensor\_params.yaml

├── launch/

│   └── ugv\_full\_stack.launch

├── docs/

│   ├── architecture.png

│   └── final\_report.pdf

├── requirements.txt

└── README.md

---

## Setup

### Prerequisites

- Jetson Orin Nano with JetPack SDK  
- ROS / ROS2 installed  
- Python 3.8+

### Installation

git clone https://github.com/YOUR\_USERNAME/ugv-multisensor-fusion.git

cd ugv-multisensor-fusion

pip install \-r requirements.txt

### Requirements

opencv-python

ultralytics        \# YOLOv8

numpy

pyserial           \# Arduino GPS serial

rclpy              \# ROS2 Python client

### Launch Full Stack

\# Source ROS workspace

source /opt/ros/humble/setup.bash

source install/setup.bash

\# Launch full autonomy stack

ros2 launch launch/ugv\_full\_stack.launch

---

## Acknowledgments

Developed under the guidance of:

- Dr. K. Sivanathan, PhD — Department of Mechatronics Engineering, SRMIST  
- Dr. C. Bharathiraja, PhD — Department of Electrical and Electronics Engineering, SRMIST

Submitted in partial fulfillment of the B.Tech in Mechatronics Engineering, SRM Institute of Science and Technology, May 2024\.

---

## References

- Yenkanchi, S. *Multi Sensor Data Fusion for Autonomous Vehicles.* University of Windsor, 2016\.  
- Moshiri, B. et al. "Multi-sensor data fusion used in intelligent autonomous navigation." 1999\.  
- Cao, J. et al. "Trajectory tracking control algorithm for autonomous vehicle considering cornering characteristics." *IEEE Access* 8 (2020).  
- Aguiar, A.P. & Hespanha, J.P. "Trajectory-tracking and path-following of underactuated autonomous vehicles." *IEEE TAC* 52.8 (2007).

