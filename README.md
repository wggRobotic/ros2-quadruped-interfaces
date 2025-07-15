# ROS2 Quadruped Interfaces

Custom messages and services for quadruped robot control and communication.

## Available Interfaces

### Services

- **CheckFloat.srv** - Float value validation
  - Request: `float32 input`
  - Response: `bool result`

## Build

```bash
cd ~/ros2_ws
colcon build --packages-select quadruped_interfaces
source install/setup.bash
```