# rosclaw-ur-ros2-mcp

[English](./README.md) | **中文**

ROSClaw MCP Server for **Universal Robots UR5/UR5e 机械臂** via ROS2。

Part of the [ROSClaw](https://github.com/ros-claw) Embodied Intelligence Operating System。

## 概述

This MCP server enables LLM agents to control a UR5/UR5e robotic arm through the Model Context Protocol. It integrates with ROS2 (Robot Operating System 2) and supports MoveIt 2 for motion planning。

```
LLM Agent  ──MCP──►  rosclaw-ur-ros2-mcp  ──ROS2──►  UR5/UR5e
```

## SDK 信息

| 属性 | 值 |
|----------|-------|
| **SDK 名称** | Universal Robots ROS2 Driver |
| **SDK 版本** | 2.4.0+ |
| **协议** | ROS2 (Robot Operating System 2) |
| **源码仓库** | [UniversalRobots/Universal_Robots_ROS2_Driver](https://github.com/UniversalRobots/Universal_Robots_ROS2_Driver) |
| **文档** | [ROS2 Driver Docs](https://docs.universal-robots.com/Universal_Robots_ROS2_Documentation/doc/ur_robot_driver/ur_robot_driver/doc/index.html) |
| **ROS2 版本** | Humble / Jazzy |
| **许可证** | Apache-2.0 |
| **生成日期** | 2026-04-07 |

## 硬件规格

| 规格 | 值 |
|--------------|-------|
| **机器人类型** | Universal Robots UR5 / UR5e |
| **自由度** | 6 |
| **负载** | 5 kg (UR5) / 5 kg (UR5e) |
| **臂展** | 850 mm |
| **重复定位精度** | ±0.03 mm (UR5e) |
| **重量** | 20.5 kg (UR5) / 20.5 kg (UR5e) |
| **占地面积** | Ø 149 mm |
| **关节范围** | ±360° (所有关节) |
| **最大关节速度** | 3.15 rad/s (底座关节), 6.28 rad/s (腕部) |
| **协议** | ROS2 Topics & Services |
| **控制器** | UR Control Box (CB3 或 e-Series) |

### 关节配置

| 关节 | 类型 | 范围 | 最大速度 |
|-------|------|-------|-----------|
| shoulder_pan | 旋转 | ±360° | 3.15 rad/s |
| shoulder_lift | 旋转 | ±360° | 3.15 rad/s |
| elbow | 旋转 | ±360° | 3.15 rad/s |
| wrist_1 | 旋转 | ±360° | 6.28 rad/s |
| wrist_2 | 旋转 | ±360° | 6.28 rad/s |
| wrist_3 | 旋转 | ±360° | 6.28 rad/s |

## 功能特性

- **6自由度关节控制**: Direct joint position commands
- **笛卡尔控制**: 末端执行器姿态 (使用 MoveIt IK)
- **夹爪控制**: 带力控制的打开/关闭
- **Pick & Place**: 高级拾取和放置序列
- **安全保护**: 强制执行关节限制和工作空间限制
- **ROS2 集成**: 原生 rclpy 节点，订阅 `/joint_states`
- **异步设计**: 后台 ROS2 spin 线程

## 安装

```bash
# Requires ROS2 Humble or Jazzy
source /opt/ros/humble/setup.bash

# Clone
git clone https://github.com/ros-claw/rosclaw-ur-ros2-mcp.git
cd rosclaw-ur-ros2-mcp

# Install with uv (recommended)
uv venv --python /usr/bin/python3.10
source .venv/bin/activate
uv pip install -e .

# Or with pip
pip install -e .
```

### 依赖

```bash
# Install UR ROS2 driver
sudo apt install ros-humble-ur

# Launch UR5 driver (real robot)
ros2 launch ur_robot_driver ur_control.launch.py \
  ur_type:=ur5 robot_ip:=192.168.1.102

# Or simulation
ros2 launch ur_simulation_gazebo ur_sim_control.launch.py
```

## 快速开始

### 作为 MCP Server 运行

```bash
source /opt/ros/humble/setup.bash
python src/ur_mcp_server.py
```

### Claude Desktop 配置

```json
{
  "mcpServers": {
    "rosclaw-ur": {
      "command": "bash",
      "args": ["-c", "source /opt/ros/humble/setup.bash && python /path/to/rosclaw-ur-ros2-mcp/src/ur_mcp_server.py"],
      "transportType": "stdio",
      "description": "UR5 via ROS2",
      "sdk_version": "2.4.0+",
      "sdk_source": "https://github.com/UniversalRobots/Universal_Robots_ROS2_Driver"
    }
  }
}
```

## 可用工具

| 工具 | 描述 |
|------|-------------|
| `connect_ur5` | 通过 ROS2 连接 UR5 |
| `disconnect_ur5` | 断开 UR5 连接 |
| `move_to_home` | 移动到安全原位 |
| `move_joint` | 移动单个关节 |
| `move_joints` | 同时移动多个关节 |
| `move_ee_to_pose` | 移动末端执行器到笛卡尔姿态 |
| `close_gripper` | 带力控制的关闭夹爪 |
| `open_gripper` | 打开夹爪 |
| `pick_object` | 在指定位置拾取物体 |
| `place_object` | 在指定位置放置物体 |
| `stop_motion` | 停止所有机器人运动 |

## 可用资源

| 资源 | 描述 |
|----------|-------------|
| `ur5://status` | 关节位置、速度、末端执行器姿态 |
| `ur5://joints` | 关节限制和速度限制 |
| `ur5://workspace` | 工作空间 (圆柱) 限制 |
| `ur5://connection` | ROS2 连接状态 |
| `ur5://sdk_info` | SDK 元数据和版本 |

## 关节参考

| 关节 | 范围 | 最大速度 |
|-------|-------|-------------|
| shoulder_pan_joint | ±360° | 3.15 rad/s |
| shoulder_lift_joint | ±360° | 3.15 rad/s |
| elbow_joint | ±360° | 3.15 rad/s |
| wrist_1_joint | ±360° | 6.28 rad/s |
| wrist_2_joint | ±360° | 6.28 rad/s |
| wrist_3_joint | ±360° | 6.28 rad/s |

## 工作空间

```
圆柱形工作空间:
  半径: 0.0 → 0.85 m
  高度: 0.05 → 1.2 m
```

## 原位位置

```python
HOME = {
    "shoulder_pan_joint":  0.0,
    "shoulder_lift_joint": -1.57,  # -90°
    "elbow_joint":         0.0,
    "wrist_1_joint":       -1.57,
    "wrist_2_joint":       0.0,
    "wrist_3_joint":       0.0,
}
```

## 安全信息

**警告:** This MCP server controls a 20+ kg industrial robot arm. Improper use can cause:
- 严重伤害或死亡
- 设备损坏
- 财产损失

### 安全特性

| 特性 | 描述 |
|---------|-------------|
| **关节限制** | 软件强制执行 ±360° |
| **速度限制** | 底座: 3.15 rad/s, 腕部: 6.28 rad/s |
| **工作空间限制** | 圆柱: 0.85m 半径, 0.05-1.2m 高度 |
| **紧急停止** | 示教器和控制器上的物理紧急停止 |

### 安全级别

| 级别 | 颜色 | 描述 | 示例 |
|-------|-------|-------------|---------|
| **CRITICAL** | 🔴 | 立即危险 | 碰撞、过大力量 |
| **HIGH** | 🟠 | 潜在损坏 | 接近工作空间边界 |
| **MEDIUM** | 🟡 | 需要注意 | 高速运动 |
| **LOW** | 🟢 | 信息提示 | 正常运行 |

### 紧急程序

1. **立即停止**: 按下物理紧急停止按钮
2. **断电**: 如果需要，断开控制器电源
3. **复位**: 释放紧急停止并重新启动程序

## ROS2 Topics

| Topic | 类型 | 描述 |
|-------|------|-------------|
| `/joint_states` | sensor_msgs/JointState | 关节位置、速度、力矩 |
| `/tf` | tf2_msgs/TFMessage | 变换树 |
| `/joint_group_position_controller/commands` | std_msgs/Float64MultiArray | 关节命令 |

## 错误处理

### 错误代码

| 代码 | 名称 | 严重级别 | 描述 |
|------|------|----------|-------------|
| -1 | CONNECTION_FAILED | 🟠 error | ROS2 节点初始化失败 |
| -2 | INVALID_JOINT | 🟠 error | 未知关节名称 |
| -3 | JOINT_LIMIT | 🔴 critical | 位置超出限制 |
| -4 | WORKSPACE_VIOLATION | 🔴 critical | 姿态超出工作空间 |
| -5 | SPEED_LIMIT | 🟠 error | 速度超过最大值 |
| -6 | PROTECTIVE_STOP | 🔴 critical | 机器人处于保护性停止 |

### 故障排除

| 问题 | 可能原因 | 解决方案 |
|-------|---------------|----------|
| 连接失败 | ROS2 未运行 | 启动 ROS2 daemon |
| 连接失败 | Driver 未启动 | 启动 UR ROS2 driver |
| 命令被拒绝 | 保护性停止 | 释放紧急停止，解锁 |
| 命令被拒绝 | 关节限制 | 检查关节位置限制 |
| 响应缓慢 | 网络延迟 | 检查以太网连接 |

## 依赖

- Python 3.10+
- ROS2 Humble or Jazzy
- `mcp[fastmcp]` — MCP 框架
- `rclpy` — ROS2 Python 客户端库
- `geometry_msgs`, `sensor_msgs`, `std_msgs` — ROS2 消息类型
- `moveit_msgs` — MoveIt 2 (用于 IK 规划)

## 架构

```
ur_mcp_server.py
├── SDK_METADATA      — SDK 版本和源码信息
├── UR5State          — 机器人状态数据类
├── UR5ROS2Bridge     — ROS2 节点 (extends rclpy.Node)
│   ├── _joint_state_callback() — /joint_states 订阅者
│   ├── publish_joint_command() — /joint_group_position_controller 发布者
│   ├── _validate_joint_positions() — 安全检查
│   └── _validate_cartesian_pose() — 工作空间检查
└── MCP Tools         — FastMCP 工具定义
```

## 参考

- [UR ROS2 Driver GitHub](https://github.com/UniversalRobots/Universal_Robots_ROS2_Driver)
- [UR ROS2 Documentation](https://docs.universal-robots.com/Universal_Robots_ROS2_Documentation/)
- [Universal Robots Official](https://www.universal-robots.com/)
- [ROS2 Documentation](https://docs.ros.org/)
- [MCP Protocol](https://modelcontextprotocol.io/)

## 许可证

MIT License — See [LICENSE](LICENSE)

The underlying UR ROS2 Driver is licensed under Apache-2.0。

## 属于 ROSClaw 生态

- [rosclaw](https://github.com/ros-claw/rosclaw) — 核心框架（[arXiv 论文](https://arxiv.org/pdf/2604.04664)）
- [rosclaw-g1-dds-mcp](https://github.com/ros-claw/rosclaw-g1-dds-mcp) — Unitree G1 (DDS)
- [rosclaw-ur-ros2-mcp](https://github.com/ros-claw/rosclaw-ur-ros2-mcp) — UR5 机械臂 (ROS2)
- [rosclaw-gimbal-mcp](https://github.com/ros-claw/rosclaw-gimbal-mcp) — GCU 云台 (串口)
- [rosclaw-ur-rtde-mcp](https://github.com/ros-claw/rosclaw-ur-rtde-mcp) — UR5 通过 RTDE

---

**由 ROSClaw SDK-to-MCP 转换器生成**

*SDK Version: Universal Robots ROS2 Driver 2.4.0+ | Protocol: ROS2*
