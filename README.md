# Solution to MATLAB and Simulink Challenge Project 212: Autonomous Navigation for Warehouse Robots

This repository contains the solution for the MATLAB and Simulink Challenge project focused on autonomous warehouse navigation and obstacle avoidance.

[Program link](https://github.com/mathworks/MATLAB-Simulink-Challenge-Project-Hub)

[Project description link](https://github.com/mathworks/MATLAB-Simulink-Challenge-Project-Hub/tree/main/projects/Warehouse%20Robotics%20Simulation)

---

# Project details
This project implements a complete navigation stack for a mobile robot operating within a dynamic warehouse environment. The implementation integrates global path planning, reactive local obstacle avoidance, and high-precision motor control.

### Technical Implementation:
*   **Global Path Planning:** Uses the **A* (A-Star) Algorithm** to compute the shortest collision-free path between workstations (Loading, Unloading, and Charging) based on a `binaryOccupancyMap`.
*   **Local Obstacle Avoidance:** Implements a **Vector Field Histogram (VFH)** block. This allows the robot to steer away from dynamic obstacles (like pallets or personnel) in real-time by overriding the global path when sensors detect an object.
*   **Enhanced Velocity Control (PID):** Beyond the standard challenge requirements, I have integrated **PID Controllers** for the wheel actuators. This ensures the robot maintains precise linear and angular velocities, reducing steady-state error and providing smoother motion profiles during sharp turns.
*   **Co-Simulation:** The control logic is executed in **Simulink**, communicating via **ROS** with the **Gazebo** physics engine for high-fidelity environmental simulation.

# How to run section
Follow these steps to set up and run the simulation:

### Prerequisites
You will need MATLAB (R2023b or later) and the following toolboxes:
*   **Navigation Toolbox**
*   **ROS Toolbox**
*   **Robotics System Toolbox**
*   **Control System Toolbox** (for PID tuning)
*   **Stateflow**

### Step-by-Step Instructions
1.  **Launch Gazebo:** Open your terminal and launch the warehouse world file located in the `/gazebo` directory.
2.  **Initialize ROS:** In the Simulink, use Gazebo pacer to link and perform Co-Simulation.
3.  **Setup Environment:** Run the `init_warehouse_map.m` script to load the occupancy grid and define the A* start/goal coordinates.
4.  **Run Simulink:** Open `warehouse_robot_navigation.slx` and click **Run**.
5.  **Monitor Performance:** Use the provided scopes to observe the PID error tracking and the Lidar scan in the specialized visualization block.

# Demo/Results
The simulation demonstrates the robot successfully traversing the warehouse. You will observe the A* planner generating the global path , while the VFH and PID controller manage the real-time movement and obstacle maneuvers.


