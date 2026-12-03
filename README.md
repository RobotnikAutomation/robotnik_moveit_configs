# Robotnik MoveIt configurations

This repository contains MoveIt 2 configuration packages for the standard
Robotnik mobile platforms:

| Robot | ROS package |
| --- | --- |
| RB-Kairos Plus | `rbkairos_moveit_config` |
| RB-Robout Plus | `rbrobout_moveit_config` |
| RB-Theron Plus | `rbtheron_moveit_config` |
| RB-Vogui Plus | `rbvogui_moveit_config` |

Each package includes the robot description and semantic model, joint limits,
kinematics and planner settings, controller mappings, and launch files for
MoveIt, RViz, and the demo configuration. These configurations depend on the
matching `robotnik_description` model package.

## Build and launch

From the ROS 2 workspace root, build the selected configuration and its
dependencies, then source the workspace:

```bash
colcon build --packages-up-to rbkairos_moveit_config
source install/setup.bash
```

Start its interactive demo (MoveIt and RViz):

```bash
ros2 launch rbkairos_moveit_config demo.launch.py
```

Replace `rbkairos_moveit_config` with `rbrobout_moveit_config`,
`rbtheron_moveit_config`, or `rbvogui_moveit_config` to use another supported
platform. The same package also provides `move_group.launch.py`,
`moveit_rviz.launch.py`, `rsp.launch.py`, `spawn_controllers.launch.py`,
`static_virtual_joint_tfs.launch.py`, `warehouse_db.launch.py`, and
`setup_assistant.launch.py` for composing or configuring the stack.

The demo launch uses the configured demo controllers; connect the matching
robot hardware and controller stack before using a configuration for real
motion.