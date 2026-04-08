# Tools Usage Guide: Universal Robots UR5/UR5e (ROS2)

## Movement Control

### `move_to_home()`
Move robot to home configuration (all joints at 0).

**Safety**: Ensure path is clear.

---

### `move_ee_to_pose(x, y, z, rx, ry, rz, speed=0.5)`
Move end-effector to target pose.

**Parameters**:
- `x, y, z`: Position in meters (relative to base)
- `rx, ry, rz`: Orientation in radians (RPY)
- `speed`: 0.0 to 1.0 (normalized)

**Workspace Limits**:
- Reach: 850mm from base center
- Height: 0 to 850mm

---

### `get_joint_states()`
Get current joint positions and velocities.

**Returns**: JointState message with positions (radians).

---

### `get_ee_pose()`
Get current end-effector pose.

**Returns**: Pose with position (m) and orientation (quaternion).

---

## Gripper Control

### `open_gripper()`
Open the end-effector gripper.

---

### `close_gripper(force=10)`
Close gripper with specified force.

**Parameters**:
- `force`: 1-50 Newtons

---

## Best Practices

1. **Plan paths** - Avoid obstacles in workspace
2. **Check reach** - Verify target is within 850mm
3. **Use waypoints** - For complex motions
4. **Monitor force** - Collaborative mode will stop on contact
