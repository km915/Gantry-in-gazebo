# Gantry Robot Teleop - ROS2 & Gazebo Ignition

A simple XY gantry robot simulation in Gazebo Ignition controlled via keyboard teleop using ROS2.

## Overview

This project implements a 2-axis gantry robot that can move in X and Y directions using prismatic joints. The robot is controlled using keyboard inputs through the `turtle_teleop_key` package, and the simulation runs in Gazebo Ignition 6.

### Features

- **XY Motion**: Red cube end-effector moves in a 2D plane
- **Keyboard Control**: Arrow keys for intuitive movement
- **Realistic Physics**: Prismatic joints with force-based control
- **Instant Stop**: Robot stops immediately when keys are released
- **Visual Structure**: Color-coded components (gray base, green Y-carriage, red end-effector)

## System Requirements

- **OS**: Ubuntu 22.04 (or compatible)
- **ROS2**: Humble Hawksbill
- **Gazebo**: Ignition Gazebo 6 (Fortress)
- **Additional Tools**: xterm, turtlesim

## Installation

### 1. Install Dependencies

```bash
# Install ROS2 Humble (if not already installed)
# Follow instructions at: https://docs.ros.org/en/humble/Installation.html

# Install Gazebo Ignition
sudo apt update
sudo apt install ignition-fortress -y

# Install required ROS2 packages
sudo apt install ros-humble-ros-gz-bridge ros-humble-ros-gz-sim -y
sudo apt install ros-humble-turtlesim -y
sudo apt install xterm -y
```

### 2. Create Workspace and Clone Package


# Copy the gantry_robot folder to ~/bab_ws/src/


### 3. Build the Workspace

```bash
cd ~/bab_ws
colcon build --packages-select gantry_robot
source install/setup.bash
```

## Package Structure

```
bab_ws/
└── src/
    └── gantry_robot/
        ├── CMakeLists.txt
        ├── package.xml
        ├── README.md
        ├── launch/
        │   └── gantry_teleop.launch.py
        ├── models/
        │   └── simple_gantry/
        │       ├── model.config
        │       └── model.sdf
        ├── src/
        │   └── teleop_controller.cpp
        └── worlds/
            └── gantry_world.sdf
```

### Key Files

- **model.sdf**: Gantry robot model definition with prismatic joints
- **gantry_world.sdf**: Gazebo world file containing the environment
- **teleop_controller.cpp**: ROS2 node that converts keyboard input to joint forces
- **gantry_teleop.launch.py**: Launch file that starts all necessary nodes

## Usage

### Running the Simulation

```bash
# Source the workspace (do this in every new terminal)
cd ~/bab_ws
source install/setup.bash

# Launch the simulation
ros2 launch gantry_robot gantry_teleop.launch.py
```

This command will:
1. Start Gazebo Ignition with the gantry world
2. Launch the teleop controller node
3. Open an xterm window with turtle_teleop_key
4. Set up ROS-Gazebo bridges for communication

### Controls

**Focus on the xterm window** and use the arrow keys:

- **Up Arrow (↑)**: Move forward along Y-axis
- **Down Arrow (↓)**: Move backward along Y-axis
- **Left Arrow (←)**: Move left along X-axis
- **Right Arrow (→)**: Move right along X-axis

**Important**: The robot only moves while you're pressing a key. It stops immediately when you release the key.

### Stopping the Simulation

Press `Ctrl+C` in the terminal where you launched the simulation to stop all nodes.

## Architecture

### Components

1. **Gazebo Ignition**: Physics simulation environment
2. **Gantry Model**: SDF model with two prismatic joints (X and Y axes)
3. **Teleop Controller**: ROS2 node that processes keyboard input
4. **ROS-Gazebo Bridge**: Connects ROS2 topics to Gazebo topics
5. **Turtle Teleop**: Keyboard input interface

### Data Flow

```
Keyboard Input → turtle_teleop_key → /turtle1/cmd_vel (Twist)
                                            ↓
                                   teleop_controller
                                            ↓
                    /model/simple_gantry/joint/*/cmd_force (Float64)
                                            ↓
                                    ros_gz_bridge
                                            ↓
                                  Gazebo Joint Forces
```

### Topics

#### Published by teleop_controller:
- `/model/simple_gantry/joint/x_joint/cmd_force` (std_msgs/Float64)
- `/model/simple_gantry/joint/y_joint/cmd_force` (std_msgs/Float64)

#### Subscribed by teleop_controller:
- `/turtle1/cmd_vel` (geometry_msgs/Twist)

#### Bridged Topics:
- Joint state feedback from Gazebo to ROS2
- Force commands from ROS2 to Gazebo

## Troubleshooting

### Gazebo doesn't open

**Issue**: Launch file runs but Gazebo window doesn't appear

**Solution**: 
```bash
# Check if Ignition Gazebo is installed
ign gazebo --version

# If not installed:
sudo apt install ignition-fortress
```


### Model not found error

**Issue**: Error message about model.config not found

**Solution**: Rebuild the workspace:
```bash
cd ~/bab_ws
colcon build --packages-select gantry_robot --symlink-install
source install/setup.bash
```

### Build errors

**Issue**: Compilation fails

**Solution**: Ensure all dependencies are installed:
```bash
sudo apt install ros-humble-rclcpp ros-humble-std-msgs \
  ros-humble-geometry-msgs ros-humble-sensor-msgs \
  ros-humble-ros-gz-bridge ros-humble-ros-gz-sim
```

## Advanced Usage

### Viewing Topics

```bash
# List all active topics
ros2 topic list

# Monitor joint force commands
ros2 topic echo /model/simple_gantry/joint/x_joint/cmd_force

# Monitor joint states
ros2 topic echo /world/gantry_world/model/simple_gantry/joint_state
```

### Checking Node Status

```bash
# List all running nodes
ros2 node list

# Get info about teleop_controller
ros2 node info /teleop_controller
```

### Debugging

```bash
# Check Gazebo topics
ign topic -l

# Monitor Gazebo messages
ign topic -e -t /model/simple_gantry/joint/x_joint/cmd_force
```

## Customization

### Adjusting Movement Speed

Edit `src/teleop_controller.cpp` and change:
```cpp
force_magnitude_ = 100.0;  // Increase for faster movement
```

### Changing Joint Limits

Edit `models/simple_gantry/model.sdf` in the joint definitions:
```xml
<limit>
  <lower>-1.3</lower>  <!-- Adjust range -->
  <upper>1.3</upper>
</limit>
```

### Rotating the Gantry

Edit `worlds/gantry_world.sdf`:
```xml
<pose>0 0 0 0 0 1.5708</pose>  <!-- Last value is rotation in radians -->
```

## Technical Details

### Joint Control Method

The gantry uses **force-based control** rather than position control:
- More realistic physics simulation
- Smooth acceleration and deceleration
- Better response to collisions

### Stop Mechanism

The controller implements a timeout-based stop:
- If no command received for 200ms, forces are set to zero
- Provides instant stopping feel while maintaining smooth physics

## References

- [ROS2 Humble Documentation](https://docs.ros.org/en/humble/)
- [Gazebo Ignition Documentation](https://gazebosim.org/docs/fortress)
- [ROS-Gazebo Bridge](https://github.com/gazebosim/ros_gz)

## License

This project is provided as-is for educational purposes.

## Author

Created as part of a robotics simulation project using ROS2 and Gazebo Ignition.

---

**Note**: Remember to source your workspace (`source ~/bab_ws/install/setup.bash`) in every new terminal before running any commands!
