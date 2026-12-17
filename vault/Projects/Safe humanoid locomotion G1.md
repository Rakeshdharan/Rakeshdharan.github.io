---
title: Safe humanoid locomotion (Unitree G1)
status: published
featured: false
order: 5
year: 2026
context: Personal / research project · Unitree G1 (29-DOF)
domains: [Robot learning, Control]
stack: [PyTorch, Genesis, Python, 2D LiDAR, IMU]
plain: An end-to-end learned walking controller for the 29-joint Unitree G1 humanoid designed for safe, comfortable locomotion across physics simulators.
technical: End-to-end RL policy for safe and comfortable 29-DOF Unitree G1 locomotion trained in the Genesis physics engine with 2D ray-casting LiDAR and IMU observations, validated via PyTorch JIT Sim2Sim transfer.
outcome: Modular Genesis RL environment and PyTorch JIT Sim2Sim evaluation pipeline for the 29-DOF Unitree G1 humanoid.
repo: Rakeshdharan/SafeHumanoidsPolicyG1
image: https://raw.githubusercontent.com/Rakeshdharan/SafeHumanoidsPolicyG1/main/assets/resources/Screenshot.png
---

## The problem
Humanoid locomotion policies must maintain balance and comfort across full-body degrees of freedom while reacting to surroundings and transferring reliably between simulators.

## The approach
- Configured a 29-DOF Unitree G1 humanoid environment (including hands) in the **Genesis** physics engine with clean separation of robot configuration, sensors, and task logic.
- Integrated a **2D ray-casting LiDAR** sensor for environment perception alongside **IMU** orientation and velocity observations.
- Exported trained policies (`PyTorch JIT`) for modular **Sim2Sim** transfer evaluation across simulation environments.
