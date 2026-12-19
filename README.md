# AutoLog 4.0 — Autonomous Warehouse Mobile Robot Simulation

**Tech Stack:** Ubuntu 22.04 LTS | ROS 2 Humble | Gazebo | RViz2 | Cartographer SLAM | Nav2 | Python

## Project Overview
AutoLog 4.0 is an end-to-end Autonomous Mobile Robot (AMR) simulation built in ROS 2 Humble using a differential-drive **TurtleBot3 Waffle Pi** digital twin inside an indoor warehouse environment.

### 1. Phase 1 — 3D Digital Twin & LiDAR Simulation (Gazebo)
Deployed the TurtleBot3 Waffle Pi inside a Gazebo 3D physics world equipped with 360° 2D LiDAR (`/scan`), wheel odometry (`/odom`), and TF2 coordinate frames.

![Phase 1 Gazebo](Phase1_Gazebo_Warehouse_Simulation.png.png)

### 2. Phase 2 — 2D Occupancy Grid Mapping (Cartographer SLAM)
Teleoperated the robot (`teleop_keyboard` publishing `/cmd_vel`) while running **ROS 2 Cartographer** in RViz2 to fuse LaserScan and odometry data, exporting static 2D floor maps (`autolog_map.pgm` & `autolog_map.yaml`).

### 3. Phase 3 — Autonomous Navigation (Nav2 & AMCL)
Configured the **ROS 2 Nav2** stack with **AMCL** particle-filter localization (`2D Pose Estimate`) and Global/Local Costmaps to compute and execute collision-free paths to target goal poses (`Nav2 Goal`).

![Phase 3 Nav2](Phase3_Nav2_Autonomous_Navigation.png.jpeg)

## Author
**Harshad Ashokbhai Prajapati** — B.E. Robotics & Automation Engineering, GEC Gandhinagar  
LinkedIn: https://linkedin.com

