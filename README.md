<p align="center">
  <img src="./assets/bonham-robotics.svg" width="960" alt="BONHAM433 · ROBOTICS LAB · Robotics / Perception / Simulation">
</p>

<p align="center">
  <b>机器人 · 自主系统 · Sim2Real</b><br>
  <b>Robotics · Autonomous Systems · Sim2Real</b><br><br>
  从机器人感知、状态估计到自主导航与运动控制，持续构建、验证真实可运行的移动机器人系统。<br>
  Building and validating real-world mobile robotics systems — from perception and state estimation to autonomous navigation and motion control.
</p>

<p align="center">
  <a href="#中文">简体中文</a> · <a href="#english">English</a>
</p>

---

<a id="中文"></a>
# 中文

## 关于我

一名专注于**移动机器人与智能车辆**的本科生开发者。我的实践横跨算法开发、机器人软件系统、仿真环境和实车部署。

我希望把想法转化为能够构建、测试、测量和复现的系统，而不只是一次性运行成功的 Demo。

## 研究与开发方向

| 方向 | 关注内容 |
| --- | --- |
| **自主导航** | 在线建图、定位、路径规划与移动机器人运动控制 |
| **机器人感知** | 单目视觉、相机几何、BEV 表征与锥桶级状态估计 |
| **仿真与 Sim2Real** | 可复现的 Gazebo 仿真环境，以及从仿真到实车的迁移验证 |
| **边缘端部署** | ROS 2 集成、嵌入式 Linux、模型部署与硬件联调 |

## 代表项目

### OriginDrive — 仿真与 Sim2Real 研究
<sub>私有研究项目 · 持续开发中</sub>

基于 **ROS 2 Humble** 与 **Gazebo Harmonic** 的智能车辆仿真与实验平台，为感知、定位、建图和规划算法提供可控、可复现的测试环境。

- OriginCar Pro 车辆模型，集成单目相机与 IMU 接口
- 可配置锥桶场景与 Ground Truth 状态发布
- 仿真工作流共用的相机标定配置
- 面向感知、状态估计、在线建图与路径规划的实验基础

### OriginDrive-Judge — 机器人考核平台
<sub>私有工程项目 · 2027 竞赛考核</sub>

面向智能车辆运动控制与导航能力评估的闭源自动化考核平台。

- 基于 Unity 的考核环境与 ROS 2 提交工作流
- 在线建图、自主导航与路径跟踪考核任务
- 图形化考官工作台，支持自动评分、排名、回放与结果导出
- 考官端与考生端分离的评测体系

### [Gazebo World Builder](https://github.com/Bonham433/gazebo-world-builder)
<sub>公开项目 · Agent Skill · MIT License</sub>

用于辅助 AI Agent 创建可运行 Gazebo 仿真环境的技能工具，覆盖环境检测、SDF 场景、URDF 模型、传感器配置及 ROS 2 launch 集成。

### AprilTag 引导的车辆对接
<sub>嵌入式机器人 · RDK X3 移植</sub>

围绕 AprilTag 视觉引导的车辆对接项目，涉及相机标定、云台与升降机构控制，以及向嵌入式计算平台迁移。

## 技术栈与兴趣

<p align="center">
  <code>C++</code> &nbsp;
  <code>Python</code> &nbsp;
  <code>ROS 2</code> &nbsp;
  <code>Gazebo</code> &nbsp;
  <code>OpenCV</code> &nbsp;
  <code>Unity</code> &nbsp;
  <code>Linux</code> &nbsp;
  <code>Git</code>
</p>

## 工程理念

- **用实验验证，而不是凭感觉下结论。** 重视可测量、可复现的结果。
- **打通完整链路。** 让算法真正连接中间件、仿真环境与实体硬件。
- **持续夯实基础。** 不只学习工具的用法，也理解其背后的原理。

---

<a id="english"></a>
# English

## About

I am an undergraduate developer focused on **mobile robotics and intelligent vehicles**. My work spans algorithm development, robotics software, simulation, and real-hardware deployment.

I enjoy turning ideas into systems that can be built, tested, measured, and reproduced — not just demos that work once.

## Areas of Focus

| Area | Interests |
| --- | --- |
| **Autonomous Navigation** | Online mapping, localization, path planning, and motion control for mobile robots |
| **Robot Perception** | Monocular vision, camera geometry, BEV representations, and cone-level state estimation |
| **Simulation & Sim2Real** | Reproducible Gazebo environments and sim-to-real validation |
| **Edge Deployment** | ROS 2 integration, embedded Linux, model deployment, and hardware bring-up |

## Selected Projects

### OriginDrive — Simulation & Sim2Real Research
<sub>Private research project · In active development</sub>

A simulation and experimentation platform for intelligent-vehicle research, built around **ROS 2 Humble** and **Gazebo Harmonic**. It provides a controllable and reproducible environment for perception, state estimation, mapping, and planning experiments.

- OriginCar Pro vehicle model with monocular camera and IMU interfaces
- Configurable cone scenes and ground-truth state publishing
- Shared camera calibration configuration across simulation workflows
- Experimental foundation for perception, online mapping, and path planning

### OriginDrive-Judge — Robotics Assessment Platform
<sub>Private engineering project · 2027 competition assessment</sub>

A closed-source assessment platform designed to evaluate autonomous driving, navigation, and motion-control capabilities.

- Unity-based examination environment with a ROS 2 submission workflow
- Online mapping, autonomous navigation, and path-tracking tasks
- Graphical examiner workstation with automated scoring, ranking, replay, and result export
- Separate examiner and student workflows

### [Gazebo World Builder](https://github.com/Bonham433/gazebo-world-builder)
<sub>Public project · Agent Skill · MIT License</sub>

An AI Agent Skill for creating runnable Gazebo simulation environments, covering environment checks, SDF worlds, URDF models, sensor configuration, and ROS 2 launch integration.

### AprilTag-Guided Car Docking
<sub>Embedded robotics · RDK X3 port</sub>

A visual-guidance vehicle docking project involving AprilTag detection, camera calibration, pan-tilt and lifting mechanism control, and migration to an embedded computing platform.

## Technical Interests

<p align="center">
  <code>C++</code> &nbsp;
  <code>Python</code> &nbsp;
  <code>ROS 2</code> &nbsp;
  <code>Gazebo</code> &nbsp;
  <code>OpenCV</code> &nbsp;
  <code>Unity</code> &nbsp;
  <code>Linux</code> &nbsp;
  <code>Git</code>
</p>

## Engineering Principles

- **Measure before claiming.** Validate systems through experiments and reproducible results.
- **Build the whole loop.** Connect algorithms to middleware, simulation, and real hardware.
- **Keep learning the fundamentals.** Understand the principles behind the tools, not only how to use them.

---

<p align="center">
  <i>在实践中学习，在验证中进步。</i><br>
  <i>Learning by building. Improving by testing.</i>
</p>
