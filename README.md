# 🤖 Hexapod ROS

> Bio-inspired Hexapod Robot Simulation using ROS Noetic & Gazebo

<p align="center">
<img src="images/hexapod.gif" width="700">
</p>

---

## 📖 Overview

This project consists of the complete development of a **bio-inspired hexapod robot**
simulated using **ROS Noetic** and **Gazebo**.

The objective was to design a modular robot capable of performing several walking
gaits while respecting realistic robot dynamics.

The robot was entirely modeled in **URDF/Xacro**, integrated into Gazebo and
controlled through ROS.

---

## 🚀 Features

- ✅ 24 Degrees of Freedom (24 DOF)
- ✅ Complete URDF/Xacro robot model
- ✅ Gazebo simulation
- ✅ ROS Control integration
- ✅ Tripod gait
- ✅ Wave gait
- ✅ Rotation gait
- ✅ Python & C++ controllers
- ✅ Modular ROS architecture

---

## 🛠 Technologies

| Category | Technologies |
|----------|--------------|
| Robot Operating System | ROS Noetic |
| Simulation | Gazebo |
| Robot Description | URDF / Xacro |
| Programming | Python, C++ |
| OS | Ubuntu Linux |
| Version Control | Git |

---

## 📷 Demonstration

### Robot Model

<p align="center">
<img src="images/model.png" width="700">
</p>

---

### Gazebo Simulation

<p align="center">
<img src="images/gazebo.png" width="700">
</p>

---

### Walking

<p align="center">
<img src="images/walking.gif" width="700">
</p>

---

## 📂 Project Structure

```
hexapod-ros
│
├── launch/
├── urdf/
├── meshes/
├── config/
├── worlds/
├── scripts/
├── src/
├── images/
└── README.md
```

---

## ⚙ Installation

Clone the repository

```bash
git clone https://github.com/Mobenz00/hexapod-ros.git
```

Create a Catkin workspace

```bash
mkdir -p ~/catkin_ws/src
cd ~/catkin_ws/src
```

Move the package

```bash
cp -r hexapod-ros .
```

Compile

```bash
cd ..
catkin_make
```

Source

```bash
source devel/setup.bash
```

Launch

```bash
roslaunch hexapod launch.launch
```

---

## 🎯 Skills Demonstrated

- Robot Modeling
- ROS Development
- Gazebo Simulation
- Robot Locomotion
- C++ Programming
- Python Programming
- Linux
- Git
- Robotics Software Architecture

---

## 👨‍💻 Author

**Mohamed BENZOUINE**

Engineering Student – Robotics & Embedded Systems

📧 Mohamedbenzouine000@gmail.com

GitHub

https://github.com/Mobenz00
